First of all, Qt5 uses `QOpenGLWidget` instead of `QGLWidget` which was common up to Qt4.
Since we are forced to use one or the other, we need to take Qt's own OpenGL context management into account.
However, 'context management' in terms of Qt is exaggerated, because Qt switches contexts whenever it thinks it should be done.
Turns out, `QOpenGLWidget` is simply not designed for offscreen rendering as it is done in Voreen.
To encounter related difficulties and problems, we needed to design our own context management and 'wrap it around' Qt.
Since this leads to a quite deep integration in terms of code, not only Qt-based applications but also other, e. g. GLUT-based projects use our context management.
The following subsections explain how it's done internally and what needs to be considered when writing new code.

![Voreen-GL](https://github.com/user-attachments/assets/63e9904b-0f71-4d75-b904-ac9098b04c89)

## Technical Details
The context management is done using the `GLContextManager` and `GLContextBase`.
In fact, these two classes are never used directly, therefore technical details will be reduced to a minimum.
However, it should be mentioned that the every class managing it's own context such as `GLCanvas` needs to derive `GLContextBase`, automatically enabling registration and removal from the `GLContextManager` via con- and destruction.

The interface `GLContextBase` offers just two methods:
```c++
void activate(); // Activates the actual associated OpenGL context.
bool isActive(); // Determines, whether the associated OpenGL context is currently active.
``` 

These two are specialized for each API being used with Voreen like Qt and GLUT.

The singleton `GLContextManager` holds a stack containing instances of `GLContextBase` which can be manipulated using
```c++
void pushContext(GLContextBase*); // Pushes a context on the stack which will be activated directly, in case it wasn't before.
void popContext(); // Pops the top context from the stack activating the following top context.
```

Additionally, the `GLContextManager` provides a dedicated main context which acts like a fallback or 'default' context.
As per contract, the first context being registered at the `GLContextManager` will be defined as main context.

## Usage
As mentioned above, you will probably never get in touch with these technical classes.

Instead, the classes `GLContextStateGuard` and `GLConditionalContextStateGuard` exist.
These use the `GLContextManager` internally and are easy to use. 

Assuming you come across a context sensitive code block, you need to ensure the correct context is active right before (!) and after (!) the block like:
```c++
// any context A active
doSomethingUsingContextB(); // Needs context B to be active.
// context A active again
```
You can solve the problem using one single instance of `GLContextStateGuard` like:
```c++
{
    GLContextStateGuard guard(contextB); // Activates context B.
    doSomeThingUsingContextB();
} // As soon as scope ends, the previously active context is restored.
```
The moment the guard is instantiated, it records the currently active context to be able to restore it afterwards.
Since a stack is used internally, nested instantiation is also possible.
If no context is passed to the constructor, the main context will be activated automatically.

However, there might be cases the guard is bound to a condition. As an example, voreentool uses the `NetworkEvaluator` which needs the main context to be active but voreentool does not initialize any OpenGL related data at all.
The problem becomes clearer regarding the following situation:
```c++
if(condition) {
    GLContextStateGuard guard;
    // Scope ends here, the guard has no effect on the following code.
}
// a lot of code
```

This is solved by using `GLConditionalContextStateGuard` as follows:
```c++
GLConditionalContextStateGuard guard(condition);
// a lot of code
```

Otherwise, `GLConditionalContextStateGuard` behaves exactly like `GLContextStateGuard`.

## Qt specific

In Qt-based projects we use global context sharing. Back in Qt4, we were able to implement sharing between Canvases on our own. This ability has been removed with the new `QOpenGLWidget` in Qt5.
This is achieved by setting up some prerequisites currently being:
```c++
QCoreApplication::setAttribute(Qt::AA_ShareOpenGLContexts, true); // This enables global context sharing between all instances of QOpenGLWidget.
QSurfaceFormat::setDefaultFormat(tgt::QtCanvas::getSurfaceFormat(tgt::GLCanvas::RGBADD)); // This sets the default format used by the globally shared context.
```
Those prerequisites can be set up by calling:
```c++
VoreenApplicationQt::setupPrerequisites();
```
just before (!) instantiating `QApplication`. When instancing `VoreenApplicationQt` a check is performed, testing if prerequisites have been set up.

Any application based on `VoreenApplicationQt` will create an instance of `QtMainGLContext`. This is the main context used for resource-initialization (at least those being shareable) and offscreen-rendering.
The `NetworkEvaluator` will ensure the main context is active during evaluation.

Global sharing is used for one particular reason: If not enabled, Qt will destroy and recreate the OpenGL context associated with a `QtCanvas` from time to time, which makes it impossible to manage contexts properly.
When enabled, the context is created as soon as the widget behind the `QtCanvas` gets shown the first time.
Since this time most certainly is too late or even not defined, but the context needs to be available as soon as the `QtCanvas` is instantiated, we need to execute the following code within the constructor:
```c++
GLContextStateGuard guard; // Needed to restore the correct context afterwards.
create(); // Creates the internal window handle needed for context creation.
QResizeEvent event(this->size(), this->size()); // Create a resize event not changing anything.
resizeEvent(&event); // This creates and initializes the context and related data.
```

Also, DO NOT set the parent of the `QtCanvas` in the base constructor since the code above will not work properly in case the parent was not visible and set beforehand.
Instead, the parent can be set safely somewhere right after the code above.

However, there is one more situation when a context might be recreated internally, which we need to avoid at all costs!
In some situation, e.g. when reparenting a `QtCanvas`, the Show event will be triggered leading to context recreation.
Therefore, `QtCanvas` needs to bypass `QOpenGLWidget` and pass the event directly to `QWidget` instead.
This is achieved by adding the following event filter to `QtCanvas::event`:
```c++
switch(event->type()) {
 ...
case QEvent::Show:
    return QWidget::event(event);
 ...
}
```

## Remarks
Whenever you come across context sensitive code, meaning you can't guarantee the correct context is active and you can't tell if a change in context would lead to unexpected behavior afterwards, use an instance of `GLContextStateGuard`.
It's better to use one instance more than less, because the context will only be switched if it actually changed.

Debugging also is made possible by the `GLContextManager`. Simply pass a unique title to the constructor of `GLCanvas`. Each time a guard is used, it will be logged together with the name of the related canvas.


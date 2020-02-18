# Application

### [Usage](https://github.com/da772/BlackJack/wiki/ExampleApplication)

### Functions
```Java

public Application(final String title, final int width, final int height)
  @param title - title of window to start
  @param width - width of window to start
  @param height - height of window to start

public void Run()

public void Shutdown()

protected void OnEvent(Event event)

public void CloseApplication()

protected void OnUpdate(float deltaTime)

protected void OnShutdown()

protected boolean MouseScrolledEvent(MouseScrolledEvent e)

protected boolean MouseMoveEvent(MouseMovedEvent e)

protected boolean MouseButtonEvent(MouseButtonEvent e)

protected boolean KeyEvent (KeyEvent e)

```
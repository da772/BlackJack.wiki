# Handling events
Applications by default have the window events routed to their OnEvent function. The parameter passed, Event, can be casted to many different event types which gives full control of all the events received. 

### TestingApp.java
```Java
        // On Event
	protected void OnEvent(Event event) {
		cam.OnEvent(event); // pass the events to the camera
                
                if (event instanceof Events.KeyPressedEvent) {
                    Events.KeyPressedEvent keyEvent = (Events.KeyPressedEvent) event; // Cast the event 
                    if (keyEvent.GetKeyCode() == KeyCodes.Key_F) { // Check if the key pressed is a F
                        System.out.println("We pressed the letter F!");
                    }
                }
	};
```
<p align="center">
<a href="https://github.com/da772/BlackJack/wiki/ExampleScene" >Previous</a> |<a href="https://github.com/da772/BlackJack/wiki/ExampleActor" > Next</a>
</p>
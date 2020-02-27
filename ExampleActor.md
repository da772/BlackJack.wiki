# Creating an Actor
To run an application first create it in the main function, then call Init(), which initializes the values, Run() which is the main application loop, and Shutdown() which cleans up the process.

### TestScene.java
```Java
@Override
public void OnBegin() {
    Actor myActor = new Actor("myActor", this) // Creates new actor called my actor on this scene
    {
        @Override
        public void OnBegin() {
        // Called when created
        }

        @Override
        public void OnUpdate() {
        // Called every frame
        }

        @Override
        public void OnEnd() {
        // Called when destroyed
        }
    };
}
```
# Destroying an Actor
### TestScene.java
```Java
@Override
public void OnBegin() {
   Actor myActor = new Actor("myActor"); // Creates new actor called my actor on this scene
   Actor.Remove("myActor", this);
}
```

# Adding/Removing Components
Actors can also have components which add additional functionality to the actors. For example, actors can have a mesh component which displays an object on the screen.

### TestScene.java
```Java
@Override
public void OnBegin() {
    Actor myActor = new Actor("myActor"); // Creates new actor called my actor on this scene
    myActor.AddComponent(new Component("myComponent"));
    myActor.RemoveComponent("myComponent");
}
```
<p align="center">
<a href="https://github.com/da772/BlackJack/wiki/ExampleScene" >Previous</a> |<a href="https://github.com/da772/BlackJack/wiki/ExampleComponent" > Next</a>
</p>
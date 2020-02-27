# Creating a Component
Components are used to add additional functionality to actors. Therefore, components need to be added onto an actor in order to function.

### TestScene.java
```Java
@Override
public void OnBegin() {
   Actor myActor = new Actor("myActor"); // Creates new actor called my actor on this scene
   Component myComponent = new Component("myComponent") // Creates new component
   {
        @Override
        public void OnBegin() {
        // Called after owning actor's begin
        }
        @Override
        public void OnEnd() {
        // Called before owning actor's end
        }
    };
    myActor.AddComponent(myComponent); 

}
```
# Destroying a Component
### TestScene.java
```Java
@Override
public void OnBegin() {
   Actor myActor = new Actor("myActor"); // Creates new actor called my actor on this scene
   Component myComponent = new Component("myComponent");
   myActor.RemoveComponent("myComponent"); 
}
```

<p align="center">
<a href="https://github.com/da772/BlackJack/wiki/ExampleScene" >Previous</a> |<a href="https://github.com/da772/BlackJack/wiki/ExampleComponent" > Next</a>
</p>
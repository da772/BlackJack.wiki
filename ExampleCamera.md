# Create Camera
Before selecting a camera, you must select which type of camera you want to create, either Orthographic or Perspective. To create a camera you should create a camera controller which will create a camera for you.

### TestApplication.java ( or any other custom application class)
```Java
        CameraController camera
        @Override
	protected void OnInit() {
		System.out.println(title+" Init!");
                camera = new CameraController.Orthographic(16.f/9.f); // The orthographic camera controller
                                                                      // takes in an aspect ratio
	}
```
<p align="center">
<a href="https://github.com/da772/BlackJack/wiki/ExampleEntryPoint" >Previous</a> |<a href="https://github.com/da772/BlackJack/wiki/ExampleScene" > Next</a>
</p>
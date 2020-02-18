# Entry Point
To run an application edit the Main.java class inside of the Engine package to create an application of your custom class. 
```Java
package engine;

import application.TestingApp;

/**
 * 
 * Entry point
 * 		- Change TestingApp to the final app
 *
 */
public class Main {

	public static void main(String[] args) {
		Application app = new TestingApp(); // Replace TestingApp with your application
		app.Init();
		app.Run();
		app.Shutdown();
	}

}


```
[Previous](https://github.com/da772/BlackJack/wiki/ExampleApplication) | [Next](https://github.com/da772/BlackJack/wiki/ExampleCamera)
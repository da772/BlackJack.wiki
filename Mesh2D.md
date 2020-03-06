# Creating 2D Meshes
2D meshes are flat 3D planes which give them a 2 dimensional look. The meshes can be seen from the front and back, but the sides are too narrow to show anything. This gives the meshes the appearance of a flat 2D plane while still having 3 dimensions. This third dimension, along with the ability to be affected by a camera is what separates 2D meshes from GUI elements. 2D meshes are components which are attached to actors. When creating a large amount of the same mesh instanced 2D meshes can be used which greatly help with performance.

### Elements
* [Mesh2DQuad](#creating-a-2d-mesh-quad)
* [Instanced Mesh2DQuad](#reating-an-instanced-2d-mesh-quad)

# Creating a 2D Mesh Quad
### TestScene.java
```Java
@Override
public void OnBegin() {
   Actor myActor = new Actor("myActor"); // Creates new actor called my actor on this scene, takes in identifier string
   // Create a blank white quad that is 25% of the screen size in the middle of the screen
  Mesh2DQuad myQuad = new Mesh2DQuad(
             "testMesh", // Unique Identifier
             new Transform(), // Transform
             ShaderLib.Shader_2DQuad, // Shader
             "Image/blankTexture.png", // Texture
             new Vector4f(1f), // Color
             cam.GetCamera()); // Camera
   myActor.AddComponent(myQuad );
}
```

# Creating an Instanced 2D Mesh Quad
### TestScene.java
```Java
@Override
public void OnBegin() {
   Actor myActor = new Actor("myActor"); // Creates new actor called my actor on this scene, takes in identifier string
   // Create a blank white quad that is 25% of the screen size in the middle of the screen
  Mesh2DInstancedQuad myInstancedQuad = new Mesh2DInstancedQuad("mesh2DInstanced", // Unique identifier
		new Transform(), // Transform
		ShaderLib.Shader_2DQuadInstanced, // Shader
		"Images/blankTexture.png", // Texture
		new Vector4f(1f), // Color
		20, // Amount to render
		new Vector3f(0,0,0), // Offset of each item rendered
		cam.GetCamera());// Camera
   myActor.AddComponent(myInstancedQuad);
}
```


<p align="center">
<a href="https://github.com/da772/BlackJack/wiki/ExampleGUI" >Previous</a> |<a href="https://github.com/da772/BlackJack/wiki/ExampleAudio" > Next</a>
</p>
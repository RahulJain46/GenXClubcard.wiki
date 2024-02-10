Single responsibility principle - 
One class or method should have single responsibility to operate .

Advantage -
When programmers need to add features or new behavior, they frequently integrate everything within the current class. When something needs to be changed later, due to the complexity of the code, the update process becomes extremely time consuming and tedious. The Single Responsibility Principle helps us create simple classes that perform just one task. This helps in making modifications or adding extensions to the existing code much easier.

OCP : open closed principle 
A software artifact should be open for extension but closed for modification.
Example - 
We will make a parent class, Shape, which is an abstract class and has a volume() function, that is extended by its sub-classes, Cuboid, Cylinder, and Cone. These derived classes have their own volume() functions according to the shape. Then we have the VolumeCalculator class that only performs one task: adding the volume of all the boxes using the sumVolume() function.



#### Principle 1
>[!Tip] Identify the aspects of your application that vary and separate them from what stays the same.

Take the parts that vary (by updating due to new functionality requirements) and encapsulate them, so that later you can alter or extend the parts that vary without affecting those that don't.

Say you have a piece of code that is constantly changing with every new requirement, consider pulling it out!


#### Principle 2
>[!Tip] Program to an interface, not an implementation.

This might sound strange, but consider the example of ducks in a duck simulation. Originally, the implementation for a behaviour, such as flying or quacking, was hardcoded into the duck class itself. By extracting this behaviour into an entirely separate behaviour class, the behaviour implementation is no longer coupled to the duck class itself.

Then, by "programming to an interface" rather than just an implementation, the reference/declared type of the behaviour attribute inside the duck class can be of the interface or abstract class, allowing us to set that behaviour attribute to any concrete class that implements the interface or abstract class, providing immense dynamic functionality during runtime.

Just to clarify, "programming to an interface" refers to the concept "interface" rather than the Java construct `interface`, meaning an "interface" could refer to an `interface` or `abstract class`.

Furthermore, when you instantiate a new duck object, you pass into its constructor the initial behaviour you want it to have!

Below is an example of this principle in action:
```Java
// Here we program to an implementation, meaning our code is static
Dog d = new Dog();
d.bark();

// However, we can create an interface Animal with two concrete classes Dog and Cat
Animal animal = new Dog();
animal.makeNoise();

// Still, this requires us to know that we want a dog, so we can go further
// We now don't even know what object we have, but only care that it implements makeNoise()
animal = getAnimal();
animal.makeNoise();
```


#### Principle 3
>[!Tip] Favour composition over inheritance.

Inheritance is an `IS-A` relationship - a `RubberDuck` *is a* `Duck` - and composition is a `HAS-A` relationship - a `Duck` *has a* `FlyBehaviour`.

As you have seen through projects, coursework, and the book, composition gives us much more *flexibility*, and it lets you *change behaviour at runtime*, provided the class you are composing with implements the correct interface.


#### Principle 4
>[!Tip] Classes should be open for extension, but closed for modification.

Your goal is to design classes so that they can easily be extended to incorporate new functionality without modifying the existing code.


#### Principle 5 - Dependency Inversion Principle
>[!Tip] Depend upon abstractions. Do not depend upon concrete classes.

This sounds very similar to principle 2: Program to an interface, not an implementation, and you would be right. However, this principle takes it a step further. It suggests that our high-level components shouldn't depend on our low-level components; rather, they should both depend on abstractions.

In the pizza store example, the `PizzaStore` shouldn't depend on the concrete pizzas, but it should depend on a `Pizza` interface (an abstraction), which all concrete pizzas implement (depend on).

Oh, and the term "inversion" means that you might have to invert the way you think about OO design.

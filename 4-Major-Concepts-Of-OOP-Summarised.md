_**Abstraction**_ aims to hide complexity from the users and show them only the relevant information. For example, if you want to drive a car, you don’t need to know about its internal workings.
- Hides the underlying complexity of data
- Helps avoid repetitive code
- Presents only the signature of internal functionality
- Gives flexibility to programmers to change the implementation of the abstract behavior
- Partial abstraction can be achieved with abstract classes
- Total abstraction can be achieved with interfaces

_**Encapsulation**_ allows us to protect the data stored in a class from system-wide access. It binds data and its related methods together within a class.
- Restricts direct access to data members (fields) of a class.
- Fields are set to private
- Each field has a getter and setter method
- Getter methods return the field
- Setter methods let us change the value of the field

_**Polymorphism**_ refers to the ability to perform a certain action in different ways. In Java, polymorphism can take two forms: method overloading and method overriding. 
- Different methods of the same name can be called from the object.
- All Java objects can be considered polymorphic (at the minimum, they are of their own type and instances of the Object class).
- Example of static polymorphism in Java is method overloading.
- Example of dynamic polymorphism in Java is method overriding.

_**Inheritance**_ makes it possible to create a child class that inherits the fields and methods of the parent class. The child class can override the values and methods of the parent class and add new data and functionality to its parent.
- A class (child class) can extend another class (parent class) by inheriting its features.
- Implements the DRY (Don’t Repeat Yourself) programming principle.
- Improves code reusability.
- Multilevel inheritance is allowed in Java (a child class can have its own child class as well).
- Multiple inheritances are not allowed in Java (a class can’t extend more than one class).
## Chapter 1 - Breaking the Surface: Dive In, a Quick Dip
- In Java everything goes in a class. This enforces encapsulation and consistent structure.
- The main() method is where your program starts running. JVM's entry point.
- If Java were a purely interpreted language, where - at  runtime - the virtual machine had to translate straight-from-a-text-editor source code, a Java  program would run at a ludicrously glacial pace.
	- Source (.java) -> Bytecode (.class) -> Executed by JVM.
	- The JVM can JIT-compile it to native machine code on demand.
- Each statement must end in a  semicolon. Semicolons end thoughts.
- Classes and methods must be defined within a pair of curly braces. **Scope**.
- The key to a loop is the conditional test.
- Notice the difference between the assignment operator  (a single equals sign) and the equals operator (two equals signs).
- Java is an object-oriented (OO) language.
	- Core pillars: 
		1. Encapsulation - hiding data inside objects.
		2. Inheritance - sharing behavior across classes.
		3. Polymorphism 
		4. Abstraction

## Chapter 2 - A Trip to Objectville: Classes and Objects
- "Sometimes the thing he loved most about OO was that he didn’t have to touch code he’d already tested and delivered." **Code reuse - extend existing classes without modifying them.**
- Overriding means that a subclass redefines one of its inherited methods when it needs to change or extend the behavior of that method.
- Object = State + behavior
	- Things an object knows - Instance variables.
	- Things an object can do - Methods.
- They represent an object’s state (the data) and can have unique values for each object of that type. **Every object is unique in memory.**
- Think of instance as another way of saying object.
- A class is a blueprint for an object (**template**). It tells the JVM how to make that object.
- The dot operator (.) gives  you access to an object’s state and behavior.
- A real Java application is nothing but objects talking to other objects.
- Each time an object is created in Java, it goes into an area of memory known as **Heap**.
- Java allocates memory space on the heap according to how much that particular object needs.
- When the JVM can “see” that an object  can never be used again (referenced), that object  becomes eligible for garbage collection.
- A class can inherit instance variables and methods from a more abstract superclass.
- You can  put all of your application files into a .jar (Java ARchive).

## Chapter 3 - Know Your Variables: Primitives and References
- Java cares about type. (**Statically typed*)
- Variables must have a type
- Variable naming rules: It must start with a letter, underscore (\_), or dollar sign ($). You can’t start a name with a number. Cannot be a **reserved keyword.**
- Conventions: 
	- Variables: camelCase.
	- Constants: ALL_CAPS.
- Object reference variables hold bits that represent a way to access an object.
	- A reference doesn’t hold the object itself — it points to it.
- Objects live on the heap, which is managed dynamically by the JVM.
- Reference variable value = bits representing how to reach an object. 
	- JVM abstracts real memory addresses.
- All references sizes are the same for a given JVM.
- “Take the bits in c, make a  copy of them, and stick that copy into d.”
- Both reference c and d refer to the same object. - Copying references does **not** duplicate the object.
- Assigning null makes a variable a null reference.
- Arrays give you fast random access using index position to get to any element in the array.
- In an array of type int (int[]),  each element can hold an int.
- Array are objects.
- Variables come in two flavors: primitive and  reference.

## Chapter 4 - How Objects Behave: Methods Use Instance Variables
- A class is the blueprint for an object.
- Methods take parameters, callers send arguments.
- Methods that return a value must return a value of the declared type. 
- Methods can have multiple parameters.
- **Java is pass-by-value.** Value means bits inside the variable. (primitives = actual value; references = bits memory address).
- You might want to call a method with  a non-void return type, even though you don’t care  about the return value.
- **Encapsulation**: Mark instance variables private. Mark getters and setters public.
- Object: Encapsulation puts a force-field around my instance variables, so nobody can set  them to something inappropriate.
- Instance variables always get a default value.
- Instance variables are declared  inside a class but not within a method. (int → 0, boolean → false, object references → null)
- Local variables do NOT get a default value!
- The **== operator** is used only to compare the **bits** in two variables.
- Use the equals() method to see if two different objects are equal.

## Chapter 5 - Extra-Strength Methods: Writing a Program
- The act of thinking through (and writing) the test code helps clarify your thoughts about what the method itself needs to do.
- **Test-Driven Development (TDD)** - Tests reveal what your code _should_ do before you decide how it does it.
- The enhanced for loop is an easy way to loop over an array or collection. Without index management.
- A while loop has only the boolean test; it doesn’t have a built-in initialization or iteration expression.
- Use the cast operator to force a larger primitive into a smaller one.

## Chapter 6 - Using the Java Library: Get to Know the Java API
- A regular array has to know its size at the time it’s created. (**fixed-length**)
- To put an object in a regular array,  you must assign it to a specific location (**index**).
- ArrayList grows and shrinks dynamically as needed, you can specify an index using the  add(anInt, anObject) method, or you can just keep saying add(anObject) and the ArrayList will keep growing to make room for the new thing.
- Using the \<TypeGoesHere\> syntax, we can declare and create an ArrayList that knows  (and restricts) the types of objects (references) it can hold. (**generics** - enforces type safety).
- “And” and “Or” Operators ( &&, || ). Not and Not equals ( ! and != ),
- Use parentheses to clarify boolean expressions. Operator precedence can be confusing.
- && **short-circuits**,  the expression will be true only if both sides of the && are true.
- When used in boolean expressions, the & and | operators act like their && and || counterparts, except that they force the JVM to always check both sides of the  expression.
- Every class in the Java belongs to a package.
	- Benefits: Organization, namespace control (name collisions), security.
- A class has a full name, which is a combination of the **package name** and the **class name**.
- Too many imports don’t slow down your program.
- **java.lang is automatically imported.**
- The API docs are the best reference for getting more details about what’s in a package, and what the classes and interfaces in the package provide (e.g., in terms of methods and functionality).
- LTS - Long Term Support.

 ## Chapter 7 - Better Living in Objectville: Inheritance and Polymorphism
- `class Square extends Shape {}`. Read this as “Square inherits from Shape”. **Superclass - subclass relationship.**
- **Code reuse:** remove duplicate methods in subclasses. **One place to maintain logic.**
- Overriding just means that a subclass redefines one of its inherited methods when it needs  to change or extend the behavior.
- An inheritance relationship means that the subclass inherits the members of the superclass.
- When you call a method on an object reference, you’re calling the most specific version of the method for that object type.
- When you want to  know if one thing should extend another, apply the **IS-A test**. *If class B extends class A, class B IS-A class A*.
- **Inheritance works one way**
- **Access levels** controls visibility and are crucial to having well-designed, robust Java code.
	- **Rules**: **public**: visible everywhere. **protected**: visible in the same package or by subclasses. **default**: visible only in same package. **private**: visible only inside class.
- public members are inherited; private members are not inherited.
- Using **super** to access the superclass version.
- Don’t use inheritance _just to reuse code_ — that’s what _composition_ is for.
- **Polymorphism: reference type ≠ object type**
	- With polymorphism, the reference type can be a superclass of the actual object type. Anything that extends the reference variable type can be assigned to the reference variable. *This allows flexible code.*
- You can have polymorphic arguments and return types.
- **Classes that cannot be subclassed rules:**
	1. **Non-public classes** → only extendable within the same package.
	2. **Final classes.**
	3. **Classes with private constructors.**
- If you want to protect a specific  method from being overridden, mark  the method with the final modifier. **Final = fixed behavior.**
- The compiler looks at the reference to decide whether you can call a method on that reference.
- But at runtime, the JVM does not look at the reference type but at the object on the heap. **Compile-time checks references, runtime checks objects.**
- **Method overloading**: same name, different parameters. Return type alone doesn’t distinguish overloads.

## Chapter 8 - Serious Polymorphism: Interfaces and Abstract Classes
- **Abstract classes prevent direct instantiation.** By marking the class as abstract, the compiler will stop any code, anywhere, from ever creating an instance of that type.
- You can still use abstract classes as reference types (**Polymorphism**).
- Making a class abstract use the keyword abstract before the class  declaration.
- An abstract class has virtually no use, no value, no  purpose in life, unless it is **extended**.
- An abstract class can have both abstract and non-abstract methods. (implemented and unimplemented methods).
- Abstract methods must be implemented by the first concrete subclass.
- If you declare an abstract method, you MUST mark the class abstract as well.
- The purpose of an abstract method is that even though you haven’t put in any actual method code, you’ve still defined part of the protocol for a group of subtypes (subclasses).
- **Every class in Java extends class Object.** (implicitly or explicitly)
- Any class that doesn’t explicitly extend another  class, implicitly extends Object. Top of its inheritance tree.
- Object is a non-abstract class:
	1. Universal polymorphic type: Any object can be treated as an Object.
	2. Provider of default method code for all classes.
- With type-safety, Java guarantees that you won’t ask the wrong object to do something you meant to ask of another object type.
- Without generics, an ArrayList\<Object\> can store anything, but everything comes back as Object. Compiler cannot assume the object that comes out is of any type other than Object.
- The compiler checks method calls based on the class reference type.
- **Polymorphism means  “many forms.”**
- Use instanceof operator to check before casting or you can get a ClassCastException at runtime.
- Multiple inheritance has a problem known as The Deadly Diamond of Death. Interfaces solve this problem.
- A Java **interface** is like a pure abstract class. (**contract**)
- Another class might implement the same interface, yet come from a completely different inheritance tree.
- You can treat all implementers of an interface uniformly.
- Use an abstract class when you want to define  a template for a group of subclasses, and you have at least some implementation code that all subclasses could use.
- The keyword super lets you invoke a superclass version of an overridden method, from within the subclass.
- You can call methods on an object only if the methods are in the class (or interface)  used as the reference variable type, regardless of the actual object type.
- ArrayList\<Dog\> and Generics: \<Dog\> tells the compiler this list only holds Dogs objects, making type safety and removes need for casting.
- Generics = type safety + no casting.

## Chapter 9 - Life and Death of an Object: Constructors and Garbage Collection
- You don't destroy object - you abandon them. In Java never manually free memory, when no reference point to an object, the JVM's garbage collector reclaims it.
- **Garbage collector:** Finds and removes unreachable objects to free heap space. *Lazy but reliable.*
- **Heap:** Where objects live.
- **Stack:** Where method call and local variables live.
- Instance variables: live inside the object. Exist as long as the object lives.
- Local variables = stack variables. Live only as long as the method is executing.
- When you call a method, the method lands on the top of a call stack.
- Stack frame is pushed onto the stack, and it holds the state of the method including which line of code is executing, and the values of all local variables.
- If the local variable is a reference to an object, only the variable (the reference) goes on the  stack.
- Reference variable value is not the whole object, but merely a remote control to the object.
- A constructor has the code that runs when you instantiate an object.
- What separates a method from a constructor is the return type. Methods must have a return type, but constructors cannot have a return type. Must have the same name as the class.
- If you write a constructor that takes arguments and you still want a no-arg constructor,  you’ll have to build the no-arg constructor yourself. **Define one constructor -> loose the default.**
- You can overload constructors.
- An argument list includes the order and type of arguments.
- All the constructors in an object’s inheritance tree (superclass constructors) run before the subclass's.
	- Starts the whole constructor chain reaction. Superclass parts of the object must be built first.
- **super()** → calls superclass constructor.
- **this()** → calls another constructor in the same class.
- Both must be the first statement in a constructor. Compile puts in a call to super() if you don't.
- Every constructor can have a call to super() or this(), but never both!
- If you use the dot operator on a null reference, you’ll get a **NullPointerException** at runtime.

## Chapter 10 - Numbers Matter: Numbers and Statics
- A static method don't depend on instance variables. (No object needed).
- Static variables are shared by the whole class. One copy per class, not per object.
- Static fields and blocks are initialized when the class is loaded, before any object is made or method is called. **Static comes first.**
- Private constructors are used to restrict instantiation. (Example Math class)
- Usually instance variable state are used to affect the behavior of the method.
- Static variable: a value shared by all instances of a class. (Single copy)
- 
- Static initializer: This code runs as soon as the class is loaded, before any static method is called and even before any static variable can be used.
- Final keyword:
	- A final variable: Value can't change after set.
	- A final method: Can't be overridden.
	- A final class: Can't be extended.
- A typical reason for making a class final is for security and immutability.
- Assigning a value to a final instance variable must be either at the time it is declared or in the constructor.
- **Autoboxing / Unboxing**: Java converts between primitives and wrapper objects automatically.
- Generics only work with objects.
- (You can add both ints and Integers to an  ArrayList\<Integer\>.) And the compiler automatically unwraps (unboxes) the Integer object so you can assign the int value directly to a primitive without having to call the intValue() method on the Integer object.

## Chapter 11 - Data Structures: Collections and Generics
- The compiler can infer generic types automatically.
- Over time, Java has evolved to remove unnecessary code duplication from its syntax.
- Prefer interface types over implementation types.
- It’s usually safer to pass the interface type (i.e., List, Set, Map) instead of concrete classes line ArrayList or HashSet that are implementations.
- **Program to the interface, not the implementation.**
- Remember, the toString() method is defined in class Object, so every class in Java inherits the method.
- Override toString() for readable output, default shows only memory IDs.
- With generics, you prevent adding the wrong type and catch errors at compile time.
- E -> Element type (List\<E\>). Element you want this collection to hold and return.
- That’s why the add() method for ArrayList won’t let you add anything except objects of a reference type that’s compatible with the type of “E.” So if you make an ArrayList\<String\> , the add() method suddenly becomes add(String o).
- **In generics, “extends” means  “extends or implements”.
- With interfaces like Comparator, we only have to implement a **Single Abstract Method (SAM)**.
- **SAM Interfaces = Functional Interfaces.**
- Interfaces with only one abstract method can be implemented with a **lambda** expression.
- **List** - When **sequence matters.** **Allow duplicates.** You can have more than one element referencing the same object.
- **Set** - When uniqueness matters. **Don't allow duplicates.**
- **Map** - When finding something by key matters. **Key-Value pairs**. Can't have duplicate keys.
- **Reference equality** (\==): Compares memory address. (bits comparison)
- **Object equality** (equals()): Logical equivalence.
- If two objects are equal, they _must_ share the same hashCode().
- **Equal objects -> same hash code. | Same hash code -> not necessarily equal.**
- HashSet detects duplicates checking objects hash code -> find bucket. If bucket already has entries, call equals() to confirm equality. Uses the hash code as a kind of label on the “bucket”
- In other words, if the hash codes are different, the HashSet assumes there’s no way the objects can be equal!
- But two objects with the same hash code might not be equal.
- If two objects have the same hash code value, they are NOT required to be equal.
- If you override equals(), you MUST override hashCode().
- The point is that hash codes can be the same  without necessarily guaranteeing that the objects  are equal, because the “hashing algorithm” used  in the hashCode() method might happen to return the same value for multiple objects.
- **TreeSet** like a HashSet but keeps elements sorted. **Ordered uniqueness.** 

## Chapter 12 - What, Not How: Lambdas and Streams
- Instead of writing a manual *for loop*, you can use the built-in forEach() from **Iterable.**
- The **Streams API** is a set of operations we can perform on a collection.
- **Streams API** - declarative data processing. Streams let you express operations on data instead of manually iterating.
- **Streams and lambda expressions** were introduced in **Java 8.**
- **Streams don't store or modify data.**
- **Intermediate Operations** - Every intermediate operation acts on a Stream and returns a Stream. **Lazy evaluated!**
- **Terminal Operations** - Produce a result. **Eager evaluated!**
- Set of instructions for the operations to perform on the Collection data.
- Streams are like recipes: nothing’s going to happen until someone actually cooks them (terminal operations).
- **Stream pipeline = source + intermediate + terminal.**
- But once a terminal operation has been called on a stream, you can’t reuse any parts of that stream; you have to create a new one.
- A lambda expression implements a Functional Interface.
- Functional Interfaces have a Single Abstract Method (SAM). - Examples: Runnable, Comparator\<T\>, Predicate\<T\>, Function\<T,R\>.
- The number of parameters the lambda expression needs is dependent upon the number of parameters  the Functional Interface’s method takes.
- But as of Java 8, interfaces  can also contain default and static methods.
- **Optional** - safer null handling. Represents a value that can be empty. Force callers to handle absence explicitly.

## Chapter 13 - Risky Behavior: Exception Handling
- A **try/catch** block tells the compiler that you know an exceptional thing could happen in the method you’re calling, and that you’re prepared to handle it. (Acknowledge and handle problems).
- Exceptions are objects, what you catch is an object.
- Thrown objects extend Throwable. (Exception or Error)
- Methods that can throw checked exceptions must declare them. `void readFile() throws IOException { ... }`
- A **try/catch** is for handling exceptional situations, not flaws in your code.
- **RuntimeExceptions are not checked by the compiler.**
- Exceptions that are not subclasses of RuntimeException are checked for by the compiler.
- Checked vs Unchecked exception:
	- **Check**: Must handle or declare. **External conditions.** Examples: IOException, SQLException.
	- **Unchecked** (Runtime): No Compiler check. Logic error. Examples: NullPointerException, IndexOutOfBoundsException.
- If a method can throw a checked exception: You must handle (try/catch) or declare it (throws). 
- **A finally block always run.** Is where you put code that must run regardless of an exception. **Even runs if there’s a return** in try or catch.
- If the try block fails (an exception), flow control immediately moves to the catch block.
- Multiple catch blocks: orders matters, from most specific -> most general. Same hierarchy level can appear in any order.
- You can catch a superclass exception to handle multiple types together.
- When a method throws an exception, that method is popped off the stack immediately, and the  exception is thrown to the next method down the  stack—the caller.
- **Handle or Declare. It’s the law.**

## Chapter 14 - A Very Graphic Story: GUI and Inner Classes
- In Java, the process of getting and handling a user event is called **event-handling.**
- **Event source fires → listener catches → handler runs.**
- The compiler decides which methods you can call based on the reference type, not the object type. **Declared type defines visible behavior.**
- To listen for an event, you **register a listener** on an event source.
- An **event source** is the thing (button, check box, etc.) that “fires” an event.
- An inner class gets a special pass to use the outer class’s stuff.
- **Inner classes have full access to outer class members**, even the  private ones.
- **Inner class object is bound to an outer class instance on the heap.**
- Inner classes let you implement listener interfaces multiple times. One outer class can have several inner classes, each implementing the same interface differently.

## Chapter 15 - Work on Your Swing: Using Swing
_No highlights

## Chapter 16 - Saving Objects (and Text): Serialization and File I/O
- Java can turn an object (and all objects it references) into a **byte stream.**
- **Serialization saves the entire object graph** - all objects referenced by instance variables,  starting with the object being serialized.
- To be serialized, an object must implement the Serializable interface.. Make it savable.
- Either the entire object graph is serialized correctly or serialization fails.
- **Skipping variables with** **transient**.
- Deserialization is a lot like serialization in  reverse. Transient fields are restored as null (objects) or default values (0, false, etc.).
- **Deserialization = bringing objects back to life**.
- The constructor **does not run** during deserialization!
- If the object has a non-serializable class somewhere up its inheritance tree, the constructor for that non-serializable class will run along with any constructors above that (even if they’re serializable).
- Each serialized object carries a class version ID.
- On deserialization, JVM compares the saved version with the current class version.
- If the two numbers don’t match, the  JVM assumes the class is not compatible with the previously serialized object, and you’ll get an exception during deserialization. The solution is to put a serialVersionUID in your class.
- **Try-with-Resources (TWR) — automatic cleanup**. The compiler makes a finally block for you.
- Only classes that implement *Autocloseable* can be used in TWR statements!

## Chapter 17 - Make a Connection: Networking and Threads
_No highlights found in this range._

## Chapter 18 - Dealing with Concurrency Issues
- **Concurrency makes code non-deterministic.**  Results can vary run to run.
- Race condition - When multiple threads modify the same data simultaneously, result can vary run to run.
- **Synchronization - The key to controlling access.**
- Synchronize ensures that only one thread at a time can run a specific block or method.
- Use the **synchronized keyword** on a method, or with an object, to  lock an object so only one thread can use it at a time.
- Every Java object has one lock with one key.
- A thread holds that key while inside a synchronized block or method. Other threads trying to access synchronized code on the same object must wait.
- The goal of synchronization is to protect critical data. 
- Race conditions is where two or more threads are changing the same data at the same time. 
- A synchronized method has a certain  amount of overhead and limits parallelism.
- Second, a synchronized method can slow your program  down because synchronization restricts concurrency.
- A good rule of thumb is to synchronize only the bare  minimum that should be synchronized. 
- Databases or other application servers often have a locking mechanism somewhat like  synchronization. 
- Deadlocks - Happen when threads hold locks and wait on each other indefinitely.
- Atomic operations are indivisible, can't be interrupted.
- There are few types of atomic variables, e.g., AtomicInteger, AtomicLong,  AtomicBoolean, and AtomicReference. 
- Immutable object can be safely shared between threads.
- Java 16 introduced **records**, which are immutable data carriers:
- **final references ≠ immutable objects** - declaring a field final prevents the reference from changing, but not the data inside the object.
- Thread-safe collections: modifying a collection while another thread reads it can cause ConcurrentModificationException. So, use concurrent data structures (from java.util.concurrent).
- **Concurrent programming is all about trade-offs.** 
- Prefer immutability when possible. 
- Synchronize or use atomics for shared mutable data.
- Race conditions cause unpredictable behavior.

## Appendix A - Final Code Kitchen

- Packages group related classes and prevent class name conflicts.
- Classes, methods, or fields with default (package-private) access are visible only within the same package.
- Every time you create a String literal, the JVM stores it in the **String Pool.** 
- This is safe because Strings are immutable - they can't change once created.
- For heavy String manipulation, use StringBuilder to avoid creating unnecessary String objects.
- **Immutability makes reuse possible.** 
- **Immutable objects** can be reused, cached, or shared across threads without synchronization
- **Varargs** - allows a method to accept a variable number of arguments.
- Only one varargs parameter per method.
- The varargs parameter must be the last parameter. 
- **Annotations** can be applied to classes and methods, to variables (local and instance) and parameters, and even some other places in the code. 
- Some annotations include elements (parameters).
- Libraries like **Lombok** use annotations (e.g., @Data) to auto-generate getters, setters, constructors, and more.
- Parallel streams split work across threads for large data sets. Combine results after parallel processing. 
- You should measure the performance with and without parallel before using it.
- **Enumerations** - predefined constant sets. Represent a fixed list of valid values.
- If you’re using Java 10 or higher, you can use var to let the compiler infer variable types. **(Type inference)**
- Works only for local variables.
- Don’t use var with the diamond operator.
- Records - immutable data carriers. Classes for storing immutable data.
- Automatically generate: constructors, accessors, equals(), hashCode(), toString().
- All fields are final and records have no setters.
- Immutable objects are safer to use in concurrent  applications. 
- A record’s instance variables are final. 

## Appendix B - Extra Topics
_No highlights found in this range._


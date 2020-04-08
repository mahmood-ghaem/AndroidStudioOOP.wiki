# Welcome to second section

1. Open the package we created in the article 1 in Android Studio.

2. In MyPerson.java Generate Constructor and select 3 variables

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/QNyMWRN/1.png)

* This is constructor overloading 

  ```java
    public MyPerson()
    {
        firstName = "Mahmood";
        lastName = "Ghaemmaghami";
        nationalID = 123456
   }

    public MyPerson(String firstName, String lastName, Integer nationalID)
    {
        this.firstName = firstName;
        this.lastName = lastName;
        this.nationalID = nationalID;
    }
  ```
3. Change OnCreate method in MainActivity.java to :

```java
        MyPerson myPerson = new MyPerson("Mahmood","Ghaemmaghami",123456);

        Log.i("info","My Full Name is : " + myPerson.getFirstName()
                + " "+
                myPerson.getLastName());
```
* In this case we call second constructor at myPerson object creation.

4. Change MyPerson.java to :

```java
    public MyPerson()
    {
        System.out.println("info: this is first constructor");
    }

    public MyPerson(String firstName, String lastName, Integer nationalID)
    {
        this();
        System.out.println("info: this is second constructor");
        this.firstName = firstName;
        this.lastName = lastName;
        this.nationalID = nationalID;
    }
```
5. After run out put is like this:

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/vJc6hZM/5.png)

* We can use this(); to run first constructor to prevent rewriting code
* The this(); keyword must be in first line of another constructor.
* We can use parameters in this(); to call constructor with parameters.
* The “this” keyword before variables means the class we are in.

## Method Overloading

Method Overloading is a feature that allows a class to have more than one method having the same name, if their argument lists are different. It is similar to constructor overloading that allows a class to have more than one constructor having different argument lists.
 > Three ways to overload a method
 > * Number of parameters.
 > * Data type of parameters.
 > * Sequence of Data type of parameters.

I changed MyPerson.java to discuss about static keyword:

```java
public class MyPerson
{
    protected EyeColor eyeColor;
    private String firstName;//object variable
    private String lastName;
    private Integer nationalID;

    //inline initialization
    public static String NATIONALITY;//class variable

    //block initialization
    static {
        NATIONALITY = "Dutch";
    }

    public MyPerson()
    {
        String str = "first";//local variable
        System.out.println("info: this is " + str + " constructor");
    }
```

## Static Variables and Methods

A static variable is common to all the instances (or objects) of the class because it is a class level variable. In other words you can say that only a single copy of static variable is created and shared among all the instances of the class. Memory allocation for such variables only happens once when the class is loaded in the memory.
* A static variable is actually a feature for the class not for object that instanced of class.
* A static variable is common to all objects in that class.
* A static variable has only one cell in memory.
* Not every object needs an independent memory for this feature.
* We can use static variables without creating any objects like myPerson.NATIONALITY
* A non-static attribute is created for each object takes space in memory.
* Java programmer usually use upper case letters to determine static variables.
* With the constructor, static variables cannot be initialized.
* We can initialize static variables inline or in static block.
* Static Methods can access class variables(static variables) without using object(instance) of the class, however non-static methods and non-static variables can only be accessed using objects.
* Static methods can be accessed directly in static and non-static methods.
* We cannot use “this” keyword in static methods.

6. I want set NATIONALITY variable to unchangeable. We can use “final” keyword in declaration.

```java
   //inline initialization
    public static final String NATIONALITY;//class variable
```

7. In project panel right click on package folder inside mylib > New > Java Class

8. Change Kind to Enum and set Name > Ok

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/7SmYbt2/8.png)

9. Write these code inside EyeColor.java

```java
public enum EyeColor
{
    BLACK,
    BLUE,
    GREEN
}
```
## Java Enums

An enum is a special "class" that represents a group of constants (unchangeable variables, like final variables).

To create an enum, use the enum keyword (instead of class or interface), and separate the constants with a comma. Note that they should be in uppercase letters.

Enum is short for "enumerations", which means "specifically listed". You can access enum constants with the dot syntax. Use enums when you have values that you know aren't going to change.

10. We can define enums like variables in class.

```java
public class MyPerson
{
    protected EyeColor eyeColor;
.
.
.
```

11. Change second constructor of MyPerson.java to : 

```java
   /**
     * in this constructor you can pass 3 parameters and create person object
     *
     * @param firstName  this is first name
     * @param lastName   this is last name
     * @param nationalID this ia national id
     */
    public MyPerson(String firstName, String lastName, Integer nationalID)
    {
        this();
        System.out.println("info: this is second constructor");
        this.firstName = firstName;
        this.lastName = lastName;
        this.nationalID = nationalID;
    }
```
12. Go to Tools menu > Generate JavaDoc…

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/s61N4Bg/12.png)

13. You can create document for your code. Set output directory > Ok. 

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/mRQSYz4/13.png)

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/KyMKJWK/14.png)

14. Inside MyPerson.java (Alt+Insert) > select toString() > select 3 first variables

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/X4CJPpk/15.png)

15. IDE automaticaly generate toString() method in MyPerson.java

```java
    @Override
    public String toString()
    {
        return "MyPerson{" +
                "eyeColor=" + eyeColor +
                ", firstName='" + firstName + '\'' +
                ", lastName='" + lastName + '\'' +
                '}';
    }
```

16. We can change this method like:

```java
    @Override
    public String toString()
    {
        return firstName + " " + lastName + " with "
                + eyeColor + " eyes.";
    }
```
17. Add this code in OnCreate method in MainActivity.java

```java
        MyPerson myPerson = new MyPerson("Mahmood",
                "Ghaemmaghami",123456);
        Log.i("info",myPerson.toString());
```
* Output is:
     >I/info: Mahmood Ghaemmaghami with null eyes.

* I forgot to set value for eyeColor you can create a new constructor with eyeColor parameter or set in MyPerson() constructor by default.
* If you remember, in the previous article, when we called the toString() method on object, the output was different.why?where was toString();
* To answer these questions, we need to look at the issue of Inheritance.

18. Left side of this method [public String toString()], there is an icon click that or press ctrl and click on toString().

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/vDz85FQ/26.png)

* This is object.class in java Where the toString() method is built.
* In java all classes we create, extend of object.class and they inherit it.
* When we created toString() method this is Overriding a method from parent class in child class.

## Java Inheritance

In Java, it is possible to inherit attributes and methods from one class to another. To inherit from a class, use the extends keyword.Inheritance support reuseability to prevent duplicate code writing.
* Subclass (child) - the class that inherits from another class. The subclass can add its own fields and methods in addition to the parnt fields and methods.
* Superclass (parent) - the class being inherited from.
* A class has one and only one direct superclass
* A subclass inherits all the members but constructors are not members, so they are not inherited by subclasses, but the constructor of the superclass can be invoked from the subclass.
* A subclass does not inherit the private members of its parent class.

**Super Keyword**

The super keyword refers to the objects of immediate parent class.we can call no private methods and variables from superclass in subclass with super keyword.
* super(); means constructor in superclass thas is without parameter.
* super.variable means variable in superclass.
* super.method(); means call a method in superclass.

**Protected Keyword**

The protected keyword is an access modifier used for attributes, methods and constructors, making them accessible in the same package and subclasses.

19. In mylib project right click on pakage folder > New > Java Class > set Name and Superclass

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/SPTyZF3/21.png)

20. Inside the Student class block press (Alt+Enter) > Generate > Constructor > select second constructor

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/mCJ006p/22.png)

21. Now your Student class must be like this : 

```java
public class Student extends MyPerson
{
    public Student(String firstName, String lastName, Integer nationalID, EyeColor eyeColor)
    {
        super(firstName, lastName, nationalID);
    }
}
```
22. Change your code to :
```java
public class Student extends MyPerson
{
    public Student(String firstName, String lastName, Integer nationalID, EyeColor eyeColor)
    {
        super(firstName, lastName, nationalID);
        super.eyeColor = eyeColor;
    }
}
```
23. In MyPerson class change eyeColor to protected.

24. In MainActivity OnCreate method type this line:

```java
   Student student = new Student();
```
* This line has error because in Student class we don’t have no parameter constructor.
* If we don’t create any constructor in a class by default java automaticaly makes no parameter constructor.

25. Insert this code in MainActivity OnCreate method

```java
Student student = new Student("Mahmood","Ghaemmaghami",
        123456, EyeColor.BLACK);
Log.i("info",student.toString());

```
* Output is:
     >I/info: Mahmood Ghaemmaghami with BLACK eyes.

26. Press Ctrl on keyboard and click toString(). as you can see we did not declare toString method in Student class but we can access to a method in superclass from an object of subclass.

27. Type this code inside MyPerson class:

```java
public void writeLog()
{
    System.out.println("info: this is writeLog method in MyPerson class.");
}

```
28. Type this code inside Student class:

```java
    @Override
    public void writeLog()
    {
        System.out.println("info: this is writeLog method in Student class.");
    }

```
29. Type this code inside MainActivity OnCreate method

```java
Student student = new Student("Mahmood","Ghaemmaghami",
        123456, EyeColor.BLACK);
student.writeLog();
```
* Output:
     >I/System.out: info: this is first constructor
     >I/System.out: info: this is second constructor
     >I/System.out: info: this is writeLog method in Student class.

## Method Overriding

Declaring a method in sub class which is already present in parent class is known as method overriding. Overriding is done so that a child class can give its own implementation to a method which is already provided by the parent class. In this case the method in parent class is called overridden method and the method in child class is called overriding method.
* The main advantage of method overriding is that the class can give its own specific implementation to a inherited method without even modifying the parent class code.
* This is helpful when a class has several child classes, so if a child class needs to use the parent class method, it can use it and the other classes that want to have different implementation can use overriding feature to make changes without touching the parent class code.
* The argument list of overriding method (method of child class) must match the Overridden method(the method of parent class). The data types of the arguments and their sequence should exactly match.
* Access Modifier of the overriding method (method of subclass) cannot be more restrictive than the overridden method of parent class. For e.g. if the Access Modifier of parent class method is public then the overriding method (child class method ) cannot have private, protected and default Access modifier,because all of these three access modifiers are more restrictive than public.
* private, static and final methods cannot be overridden as they are local to the class. However static methods can be re-declared in the sub class, in this case the sub-class method would act differently and will have nothing to do with the same static method of parent class.
* Binding of overridden methods happen at runtime which is known as dynamic binding.

## UML Class Diagram

![Object Oriented Programming in Android Studio - Java](https://i.ibb.co/nD18ryh/25.png)

Class diagrams show the static structure of a system, including classes, their attributes and behaviors, and the relationships between each class. A class is represented by a rectangle that contains three compartments stacked vertically—the top compartment contains the class’s name and is mandatory, but the bottom two compartments give details about the class attributes and class operations or behaviors.

30. You can implement all the classes shown in the diagram above in Android Studio.

31. In MyPerson class set to comment MyPerson() constructor.then you have to make constructor in its child.

32. Make another class called Tesies :

```java
package nl.company.department.mylib;
public class Thesis
{
    private int id;
    private String name;
    private String subject;
    public int getId()
    {
        return id;
    }
    public void setId(int id)
    {
        this.id = id;
    }
    public String getName()
    {
        return name;
    }
    public void setName(String name)
    {
        this.name = name;
    }
    public String getSubject()
    {
        return subject;
    }
    public void setSubject(String subject)
    {
        this.subject = subject;
    }
}

```
33. Change Graduate class to : 

```java
package nl.company.department.mylib;

public class Graduate extends Student
{
    private Thesis thesis;

    public Graduate(String firstName, String lastName, Integer nationalID, EyeColor eyeColor)
    {
        super(firstName, lastName, nationalID, eyeColor);
        this.thesis = new Thesis();
        thesis.setId(1);
        thesis.setName("Artificial intelligence");
        thesis.setSubject("What is Artificial Intelligence?");
    }

    public String getThesis()
    {
        return "Thesis ID is : " + thesis.getId() +
                " Thesis Name is : " + thesis.getName() +
                " Thesis Subject is : " + thesis.getSubject();
    }
}

```
* Now in Graduate class we have a parameter kind of Thesis class.
* Graduate HAS A Thesis and Graduate IS A Student.

34.	Add this code to MainActivity OnCreate method : 

```java
Graduate graduate = new Graduate("GrFirstName","GrLastName",
        123456,EyeColor.GREEN);
Log.i("info:",graduate.getThesis());

```
35. Uotput is :
     >I/info:: Thesis ID is : 1 Thesis Name is : Artificial intelligence Thesis Subject is : What is Artificial Intelligence?

## Java Composition

Java composition is achieved by using instance variables that refers to other objects.for example every graduate object HAS A thesis object. And this relationship is different from the relationship between a graduate and a student (IS A).
* If there is no IS A relationship between the two objects, do not use inheritance.
* Prefer Composition when in doubt.
* A class can inherit only one class, but a large number of classes can be used in Composition.

In the following articles, I will discuss other issues of the object-oriented programming in Android Studio.

In this article, I used the resources of the[www.beginnersbook.com ](www.beginnersbook.com ), [www.w3schools.com](www.w3schools.com) and [www.javacup.ir](https://javacup.ir/).

Special thanks to Mr. [Sadegh Ali Akbari](aliakbary@asta.ir) for teaching me useful materials with his educational videos.

I will be happy to know your comments and questions.


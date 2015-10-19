Welcome to the princple-of-oop wiki!
# There are four basic principle of oop.
* Encapsulation 
* Abstraction
* Inheritance
* Polymarphsim

## Encapsulation.

 In encapsulation the variable of aclass will be hidden form other classes, and can be accesses only through the methods of their current class, therefore it is also known as data hiding.

## To achieve encapsulation in java as:
* Declare the variables of a class as private.
* Provide a public setter and getter  methods to modify and access the variables.

##Getter and setter.

Getter is term for a method that get the value of a variable. A setter is used to set the value of a variable. A getter are used to  get the value.If you don't want all your variables are not public, because then anyone can update them without you knowing. Getter and setter are used to control the access.

## Exampele.
 
class Dummy

{

    private String name;

    public void Dummy() {}

    public void Dummy(String name) {

        this.name = name;
    }

    public String getName() {

        return this.name;
    }

    public void setName(String name) {

        this.name = name;
    }
}

## Abstraction.
 
Abstraction is a process of hiding the implementation detail term from the user, only the functionality will be provided to the user. In other words user will have the information on what the object does instead of how it does it.Another way, it shows only important things to the user and hides the internal details for example sending sms, you just type the text and send the message. You don't know the internal processing about the message delivery.
## Example:

public abstract Animal

{
   public void eat(Food food)
   {
 
   }

   public void sleep(int hours)
   {
        try
	{
	
		Thread.sleep ( 1000 * 60 * 60 * hours);
	}
	catch (InterruptedException ie) { /* ignore */ } 
   }

   public abstract void makeNoise();
}


## Inheritance.
The idea of inheritance is simple but powerful: When you want to create a new class and there is already a class that includes some of the code that you want, you can derive your new class from the existing class. In doing this, you can reuse the fields and methods of the existing class without having to write (and debug!) them yourself.

A subclass inherits all the members (fields, methods, and nested classes) from its superclass. Constructors are not members, so they are not inherited by subclasses, but the constructor of the superclass can be invoked from the subclass.
### Extand keyword:

Extends is the keyword used to inherit the properties of a class. Below given is the syntax of extends keywod:

class Super{

.....
.....

}

class Sub extends Super{
.....
.....

}

## Polymorphisim.
Polymorphism is the ability of an object to take on many forms. The most common use of polymorphism in OOP occurs when a parent class reference is used to refer to a child class object.

Object o = new Object(); 
Object o = new String();
Object o = new Integer();
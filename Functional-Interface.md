A functional interface is an interface that contains only one abstract method. 

* They can have only one functionality to offer
* Lambda expressions are used to implement functional interface methods
* There can be number of default methods

## With Class Implementation
Lets say we have an interface `Greet` and it has only one abstract method `hello`. So this is how we will approach usually. 

<pre>
//1. Define the interface
interface Greet{
	void hello();
}


//2. Implement the class
class UserGreetings implements Greet{

	@Override
	public void hello() {

		System.out.println("Hello user");
	}
}


//3. Create object of the class and call the method
public class OldWay {

	public static void main(String[] args) {
	
		UserGreetings usergreet = new UserGreetings();
		usergreet.hello();
	}
}
</pre>



## With Anonymous Class
But if we look at the code, it's just one abstract method. So do we really need a class to implement it? We can do better. 
<pre>
interface Greet {
       void hello();
}


public class OldWay {

       public static void main(String[] args) {

              Greet greet;

              greet = new Greet() {

                     @Override
                     public void hello() {
                            System.out.println("hello");       
                     }
              };

              greet.hello();
       }
}
</pre>

In this example we don't have a class defined specifically but we do have a class. During run time the `new Greet()` will create a temp class usually `OldWay$Greet.class` and tie the method `hello()`. This is called anonymous class because we don't have a class defined, there's no name.

## Functional Interface
Java 8 offers this feature called Functional Interface where we can annotate the interface as @FunctionalInterface and then we don't have to create class for method implementation. We can use Lambda expression.

<pre>
@FunctionalInterface
public interface Greeting {
	void hello();
}
</pre>

<pre>
public class FunctionalDemo {

       public static void main(String[] args) {
              
              Greeting greet = () -> {
                     System.out.println("Hello");
              };
              
              greet.hello();
       }
}
</pre>
Lambda expression is the new way to provide method implementation as an expression.

* Lambda expression basically a function which can be created without belonging to any class
* This can take parameters and return values
* Though its similar to functions but it doesn't require a `name`
* We directly implement the body of the function
* Lambda expressions are really useful to implement functional interfaces.

## Zero parameter
<pre>
@FunctionalInterface
public interface Greeting {
	void hello();
}
</pre>

<pre>
public class LambdaDemo {

     public static void main(String[] args) {
      
          Greeting greet = () -> System.out.println("Hello");
          greet.hello();
          
     }
}
</pre>

Since there's one line, curly braces are not used. If we want to have a block of code then we can use curly braces
<pre>
Greeting greet = () -> {
	System.out.println("Hello");
        System.out.println("Hi");
  };
</pre>


Lambda expression is the new way to provide method implementation as an expression.

* Lambda expression basically a function which can be created without belonging to any class
* This can take parameters and return values
* Though its similar to functions but it doesn't require a `name`
* We directly implement the body of the function
* Lambda expressions are really useful to implement functional interfaces.

## Syntax

lambda operator -> body


## No parameter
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

## With parameters
The lambda expressions can have single or multiple parameters
<pre>
@FunctionalInterface
public interface Greeting {
	void hello(String user);
}
</pre>

<pre>
public class LambdaDemo {

     public static void main(String[] args) {
          
          Greeting greet = (username) -> System.out.println("Hello " +username);
          greet.hello("Biswajit");
          
     }
}
</pre>

## Return type

<pre>
@FunctionalInterface
public interface Calc {

	int add(int a, int b);
}
</pre>

<pre>
public class Calculator {

     public static void main(String args[]) {
          
          Calc calc = (a,b) ->{
               return a+b;
          };
          
          System.out.println(calc.add(2, 3));
     }
}
</pre>
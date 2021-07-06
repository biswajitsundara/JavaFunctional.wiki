Method reference is used to refer method of functional interface. 
* It is compact and easy form of lambda expression
* This is represented by `::`

## Syntax
`classname::methodname`

## Calling built in methods
Let's call the built in method println().

<pre>
public class MethReference {

      public static void main(String[] args) {

            List&lt;String&gt; personList = new ArrayList&lt;&gt;();

            // Add Elements
            personList.add("vicky");
            personList.add("poonam");
            personList.add("sachin");

            // Method reference to String type
            personList.forEach(System.out::println);

      }
}
</pre>

## Custom methods
<pre>
class StringFormatter {
     static void uppercase(String str) {
          System.out.println(str.toUpperCase());
     }
}


public class MethReference {

     public static void main(String[] args) {

          List&lt;String&gt; personList = new ArrayList&lt;&gt;();

          // Add Elements
          personList.add("vicky");
          personList.add("poonam");
          personList.add("sachin");

          // Method reference to String type
          personList.forEach(StringFormatter::uppercase);

     }
}
</pre>

## Using Functional Interface
<pre>
interface printable{
	void printdoc();
}
</pre>

<pre>
class Printer{
     static void printName() {
	System.out.println("Hello");
     }
}
</pre>
<pre>
public class MethReference {

     public static void main(String[] args) {

          List&lt;String&gt; personList = new ArrayList&lt;&gt;();

          // Add Elements
          personList.add("vicky");
          personList.add("poonam");
          personList.add("sachin");

          
          printable print = Printer::printName;
          print.printdoc();
          
     }
}
----------- OUTPUT --------------------
Hello
</pre>

## Convert ArrayList -> HashMap

<pre>
public class MethRefUseCase {

      public static void main(String[] args) {
            
        ArrayList&lt;String&gt; fruits = new ArrayList&lt;&gt;();
        fruits.add("Banana");
        fruits.add("Guava");
        fruits.add("Pineapple");
        fruits.add("Apple");
  

        System.out.println("Elements in ArrayList are : "+ fruits);
  

        HashMap&lt;String, Integer&gt; res = fruits.stream()
                                       .collect(Collectors.toMap(
                                        Function.identity(), String::length,
                                        (e1, e2) -> e1, HashMap::new));
  

        System.out.println("Elements in HashMap are : "+ res);
      }
}
</pre>
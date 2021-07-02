Predicate is a functional interface, which accepts an argument and returns a boolean
* This is a functional interface
* It has the abstract method `test(T t);`

## UseCases
* Lets say we want to validate number is even or not, or if the string is in upper case or lowercase
* This is used in the streams filter to filter out objects

## The Interface
<pre>
@FunctionalInterface
public interface Predicate&lt;T&gt; {

    /**
     * Evaluates this predicate on the given argument.
     *
     * @param t the input argument
     * @return {@code true} if the input argument matches the predicate,
     * otherwise {@code false}
     */
    boolean test(T t);
}

//There are some default, static methods as well
</pre>

## Example
<pre>
public class PredicateDemo {

    public static void main(String[] args) {

        Predicate&lt;Integer&gt;  predicate = (a) -&gt; {
            return a%2 == 0;
        };

        //We can write in one line also
        Predicate&lt;String&gt; predicate1 = str -&gt; str.isEmpty();

        System.out.println(predicate.test(21));
        System.out.println(predicate1.test(""));
    }
}
</pre>

## Bi Predicate
This is same as predicate however the only difference is it accepts two arguments and returns a boolean

<pre>
public class BiPredicateDemo {

      public static void main(String[] args) {

            BiPredicate<Integer,Integer>  biPredicate = (a,b) -> {
                  return (a+b)%2 == 0;
            };
            
            System.out.println(biPredicate.test(2,2));
      }
}
</pre>
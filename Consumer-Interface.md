Consumer interface is a java functional interface that takes an argument but doesn't return anything.

* As the name indicates, it consumes (takes the input)
* This is a functional interface
* It has the `accept(T t)` method.

## The Interface
<pre>
@FunctionalInterface
public interface Consumer&lt;T&gt; {

    /**
     * Performs this operation on the given argument.
     * @param t the input argument
     */
    void accept(T t);


    /**
     * The default method
     */
    default Consumer&lt;T&gt; andThen(Consumer&lt;? super T&gt; after) {
        Objects.requireNonNull(after);
        return (T t) -&gt; { accept(t); after.accept(t); };
    }
}
</pre>

## UseCases
Lets say we want to log something then we can pass the text to the consumer method and that will log into the file. It doesn't have to return anything.

## Example
<pre>
public class ConsumerDemo {

    public static void main(String args[]) {
        Consumer&lt;String&gt; consumer = (text) -&gt;{
            System.out.println(text);
        };
        
        consumer.accept("Biswajit");
    }  
}
</pre>

## Bi Consumer
This is same as the consumer interface however the only difference is it accepts two arguments instead of one.
<pre>
public class BiConsumerDemo {

      public static void main(String[] args) {
            
            BiConsumer&lt;Integer,Integer&gt; biconsume = (a,b) -&gt;{
                  System.out.println(a+b);
            };
            
            biconsume.accept(2, 3);
      }
}
</pre>
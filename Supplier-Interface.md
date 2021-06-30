Supplier is a functional interface that takes no argument but returns a result.
* As the name indicates it always supplies (returns)
* This is a functional interface
* It has only one method that is `get()`


## UseCases
* We can use this when we would like to return some constant mock response
* If we would like to return the current time always then we can use this.
* If we want to supply some random user names /data then this can be used.

## The interface
<pre>
public interface Supplier&lt;T&gt;{

    /**
     * Gets a result.
     *
     * @return a result
     */
    T get();
}
</pre>

## Example
This will return some random user name every time.
<pre>
public class SupplierDemo {

    public static void main(String[] args) {

        Supplier<String> suppl = () ->{
            String[] names = {"Biswajit","Amir","Karan","Sahrukh"};

            int x = (int)(Math.random()*3);
            return names[x];
        };

        System.out.println(suppl.get());
        System.out.println(suppl.get());
        System.out.println(suppl.get());
    }
}
</pre>
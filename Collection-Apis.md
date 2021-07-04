There are some enhancements to the collections API.

## Arrays.asList()
* This takes and existing array and returns fixed sized list
* If we make any changes to the array then it will reflect on the list
* This acts as a bridge between array based and collection based apis.
* We can use this to create an array list instead of using `ArrayList`

<b> Example </b>
<pre>
public class Demo1 {

     public static void main(String[] args) {
          
          List&lt;String&gt; actress = new ArrayList&lt;String&gt;();
          actress.add("Kareena");
          actress.add("Deepika");
          actress.forEach(actrs->System.out.println(actrs));
          
          //Instead we can create an list using the array of elements
          List&lt;String&gt; actors = Arrays.asList("Amitabh", "Hrithik", "Ranveer", "Sharukh");
          actors.forEach(actor->System.out.println(actor));

     }

}
</pre>

<b>Example</b>
<pre>
public class ArraysAsListDemo {

     public static void main(String[] args) {
          
          String[] fruits = new String[] {"Mango", "Apple","Pineapple"};
          
          List&lt;String&gt; fruitList = Arrays.asList(fruits);
          
          fruits[1] =  "watermelon";
          
          fruitList.forEach(fruit-> System.out.println(fruit));

     }
}
----------- OUTPUT --------------
Mango
watermelon
Pineapple
</pre>
Please note that watermelon gets printed as the array is changed. 
* So basically there's a connection that stays between the Array and the ArrayList. 
* If we use ArrayList here `List<String> fruitList = new ArrayList<>(Arrays.asList(fruits));` 
* Then even if we change the array, the changes will not reflect in the ArrayList

## Remove If
This will remove elements based on a `condition` from a list collection. 
* The condition is a predicate using which it will filter the list. 
* Please note, this method will not work for `Arrays.asList()` it works for `ArrayList`
<pre>
public class RemoveIfDemo {

      public static void main(String[] args) {

            List&lt;String&gt; employees = new ArrayList&lt;&gt;();

            employees.add("Alex");
            employees.add("Brian");
            employees.add("Piyush");
            employees.add("Charles");

            Predicate&lt;String&gt; condition = employee -&gt; employee.startsWith("P");

            employees.removeIf(condition);

            System.out.println(employees);
      }
}
</pre>

## Replace All
Replaces each element of the array by applying the operator.

<pre>
public class ReplaceAllDemo {

      public static void main(String[] args) {

            List&lt;String&gt; employees = new ArrayList&lt;&gt;();

            employees.add("Alex");
            employees.add("Brian");
            employees.add("Piyush");
            employees.add("Charles");

            UnaryOperator&lt;String&gt; operator = t -&gt; "Mr ".concat(t);
            
            employees.replaceAll(operator);

            System.out.println(employees);
      }
}
</pre>

## For Each
The for each method iterates over the collection and applies the action on each element. 

<pre>
public class ForEachDemo {

     public static void main(String[] args) {
          
          List&lt;String&gt; employees = new ArrayList&lt;&gt;();

          employees.add("Alex");
          employees.add("Brian");
          employees.add("Piyush");
          employees.add("Charles");
          
          Consumer&lt;String&gt; action = e -&gt; System.out.println(e);
          employees.forEach(action);

          employees.stream().forEachOrdered(action);

     }
}
</pre>
The `forEachOrdered` is applicable only for streams and it processes the elements as per the order in the streams.

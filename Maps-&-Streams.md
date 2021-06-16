Java maps are widely used in our coding and using with streams we can reduce the boiler plate code significantly.

## Basics
* Map is an interface that helps in storing values in form of &lt;key,value&gt; pairs
* HashMap, TreeMap classes implement the map interface
* HashMap, TreeMap contain only unique keys.
* HashMap, TreeMap are non synchronized.
* HashMap maintains no order but TreeMap maintains ascending order

## Create a Map
<pre>
public static Map&lt;Integer,String&gt; getEmployees(){

	Map&lt;Integer,String&gt; employees = new HashMap&lt;Integer,String&gt;();
	employees.put(1, "Ajay");
	employees.put(3, "Akshay");
	employees.put(6, "Govinda");
	employees.put(2, "Chunky");

	return employees;
}
</pre>

## Access Map (Old Approach)
<pre>
public static void printEmployees() {

      Map<Integer, String> employees = getEmployees();
      for(Map.Entry m : employees.entrySet()){    
          System.out.println(m.getKey()+" "+m.getValue());    
      }  
}
</pre>
## Access Map (New Approach)
<pre>
public static void displayEmployees() {

     getEmployees().forEach((key,value) ->{
     System.out.println("Key= " +key +" Value= " +value);
     });
}
</pre>

## Find Employee Id
Pass the employee name to the method and then iterate over the map and return the key of the entry where name matches.
<pre>
public static Integer findEmployeeId(String empname) {

     Integer key = getEmployees().entrySet()
                                 .stream()
				 .filter(employee -> empname.contains(employee.getValue()))
				 .map(e-> e.getKey())
				 .findFirst()
				 .get();

     return key;

}
</pre>
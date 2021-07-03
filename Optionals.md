Java optionals help us in writing neat code without using too many null checks.

* This makes the code easier to read and understand
* This helps in avoiding null pointer exception
* Using Optionals instead of null check indicates that not getting the value is an option
* Optional is a class `public final class Optional<T>`

## Default value
In web applications registered users will have usernames but for non registered users the username will be blank/null. Every time we will have to check if the username is null before performing an action. Instead we can assign username as `guest` as a default value if it's null.
<pre>
class User{
      
      private String username;
      
      public User(String username){
            
            this.username = Optional.ofNullable(username).orElse("Guest");
      }
      
      public void greet(){
            System.out.println("Hello " +username);
      }
}
public class DefaultValue {

      public static void main(String[] args) {
            
            User user1 = new User("Biswajit");
            user1.greet();
            
            User user2 = new User(null);
            user2.greet();
      }

}

----------- OUTPUT ---------------
Hello Biswajit
Hello Guest
</pre>

## Check with isEmpty / isPresent
We can handle the null checks more gracefully using optionals. 
<pre>
public class OptionalNullChecks {

      public static void main(String[] args) {

            String userName = "Mark Dowson";

            Optional&lt;String&gt; uname = Optional.ofNullable(userName);
            System.out.println(uname.isEmpty());     //false
            System.out.println(uname.isPresent());   //true
            
            
            String userName1 = null;

            Optional&lt;String&gt; uname1 = Optional.ofNullable(userName1);
            System.out.println(uname1.isEmpty());    //true
            System.out.println(uname1.isPresent());  //false
      }

}
</pre>

## Getting the value
We can fetch the value from optional object using `get` method.
<pre>
public class GetOptionalValues {

       public static void main(String[] args) {
              
              String uemail1= "bharat@gmail.com";
              String uemail2 = null;
              
              Optional<String> email1 = Optional.of(uemail1);
              System.out.println(email1.get());
              
              
              String email2 = Optional.ofNullable(uemail2).orElseGet(()-> "john@email.com");
              System.out.println(email2);
       }

}
</pre>


There are many more examples: https://www.baeldung.com/java-optional
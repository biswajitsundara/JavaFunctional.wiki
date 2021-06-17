Using the Base64 encoder/decoder we can maintain the login credentials, secret keys. 

## Encoding/Decoding Strings

<pre>
package encodeDecode;

import java.util.Base64;

public class EncodingDecodingExample {

     public static void main(String[] args) {
                
         //Get encoder
         Base64.Encoder encoder = Base64.getEncoder();  
         String username = "root";
                
        // Encoding string  
        String str = encoder.encodeToString(username.getBytes());  
        System.out.println("Encoded string: "+str);  
                
        // Getting decoder  
        Base64.Decoder decoder = Base64.getDecoder();  
                
        // Decoding string  
        String dStr = new String(decoder.decode(str));  
        System.out.println("Decoded string: "+dStr);  

        
     }

}

</pre>

## OutPut
<pre>
Encoded string: cm9vdA==
Decoded string: root
</pre>
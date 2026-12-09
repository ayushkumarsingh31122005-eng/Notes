## Taking Input from two two source file and then do add them and then show in different file 
```

import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.SequenceInputStream;

class Test {
    public static void main(String... args) throws Exception {

        FileInputStream fis1 = new FileInputStream(
            "C:/Learining/java_Abdul_Abir/First_java/IOStream/one.txt"
        );

        FileInputStream fis2 = new FileInputStream(
            "C:/Learining/java_Abdul_Abir/First_java/IOStream/two.txt"
        );
        FileOutputStream fos = new FileOutputStream("C:/Learining/java_Abdul_Abir/First_java/IOStream/final.txt");
          SequenceInputStream sis = new SequenceInputStream(fis1,fis2);
          int b;

        while(((b=sis.read()) !=-1)){
          fos.write(b);
        }
          sis.close();
          fis1.close();
          fis2.close();
          fos.close();
    }
}

```
## Using ByteArray Input Stream 
```
import java.io.*;

// public  package java_Abdul_Abir.First_java;

class Test {
    public static void main(String[] args) throws Exception
     {
      byte b[] = {'a','b','c','d','e','f','g','h','i','j'};

      ByteArrayInputStream bis = new ByteArrayInputStream(b);
      String str = new String(bis.readAllBytes());
        System.out.println(str); 
          bis.close();
    }
  
}
```
## Taking Input and then printint it over terminal 
```
import java.io.*;

// public  package java_Abdul_Abir.First_java;

class Test {
    public static void main(String[] args) throws Exception
     {
      // byte b[] = {'a','b','c','d','e','f','g','h','i','j'};

      ByteArrayOutputStream bos = new ByteArrayOutputStream(20);
          bos.write('a');
          bos.write('b');
          bos.write('c');
          bos.write('d');
          byte b [] = bos.toByteArray();
          for(byte x: b)
            System.out.println((char)x);
          bos.close();
    }
  
}
```
## Now storing this value in another file 
```
import java.io.*;

// public  package java_Abdul_Abir.First_java;

class Test {
    public static void main(String[] args) throws Exception
     {
      // byte b[] = {'a','b','c','d','e','f','g','h','i','j'};

      ByteArrayOutputStream bos = new ByteArrayOutputStream(20);
          bos.write('a');
          bos.write('b');
          bos.write('c');
          bos.write('d');
          bos.writeTo(new FileOutputStream("C:/Learining/java_Abdul_Abir/First_java/IOStream/final.txt"));
          bos.close();
    }
  
}
```
## Using CharArray 
```
import java.io.*;

// public  package java_Abdul_Abir.First_java;

class Test {
    public static void main(String[] args) throws Exception
     {
      char b[] = {'a','b','c','d','f','g','h','i','j'};
      CharArrayReader cr = new CharArrayReader(b);
      int x ; 
      while((x= cr.read())!=-1)
      {
        System.out.println((char)x);
      }
    }
  
}
```
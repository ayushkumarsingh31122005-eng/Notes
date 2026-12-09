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
## Buffered Stream  using BufferedInput Stream 
```
import java.io.*;
public class Test {

  public static  void main(String args[])throws Exception{
    FileInputStream fis = new FileInputStream("c:/Learining/java_Abdul_Abir/First_java/IOStream/new.txt");

    BufferedInputStream bis = new BufferedInputStream(fis);
    System.out.println("File " +bis.read());
    System.out.println("File " +bis.read());
    System.out.println("File " +bis.read());
    bis.mark(10);
    System.out.println("File " +bis.read());
    System.out.println("File " +bis.read());
    // System.out.println("Buffer "+bis.markSupported());
  }
}
```
## using  BufferedReader :
```
import java.io.*;
public class Test {

  public static  void main(String args[])throws Exception{
    FileReader fis = new FileReader("c:/Learining/java_Abdul_Abir/First_java/IOStream/new.txt");

    BufferedReader bis = new BufferedReader(fis);
    System.out.print((char)bis.read());
    System.out.print((char)bis.read());
    System.out.print((char)bis.read());
    bis.mark(10);
    System.out.print((char)bis.read());
    System.out.print((char)bis.read());
    bis.reset();
    System.out.print((char)bis.read());
    System.out.print((char)bis.read());
    // System.out.println("Buffer "+bis.markSupported());
  }
}
```
## Piped Stream 
```
import  java.io.*;
// import java.util.function.Consumer;

// Producer Class:
class producer extends Thread{
  OutputStream os; 

  // Constructor 
  public  producer (OutputStream o){
    this.os = o;
  }
  // behaviour 
  public  void run(){
    int count = 1; 
    while(true){
      try{

        os.write(count);
        os.flush();
        System.out.println("Producer"+count);
        System.out.flush();
        Thread.sleep(10);
        count++;
      }catch (Exception e){};
    }
  }
}

// Counsumer 
class Consumer extends  Thread{
  InputStream is ; 
  //Construcot 
  public  Consumer(InputStream s){
    this.is = s;
  }
  // Behaviour 
  public  void run(){
    int x ; 
    while(true){
      try{
       x = is.read();
        System.out.println("Consumer "+x);
        System.out.flush();
      }catch(Exception e){}
    }
  }
}

// Main class
public class PipedDemo{

  public  static void main(String ... args)throws Exception{
    PipedInputStream pis = new PipedInputStream(); 
    PipedOutputStream pos = new PipedOutputStream();

     pos.connect(pis);

    producer p =new  producer(pos);
    Consumer c = new Consumer(pis);
    p.start();
    c.start();
  }
}
```
## RandomAccess Files 
```
import java.io.*;
public  class RandomAccessDemo {
 
   public  static  void main(String ... args) throws Exception
   {
      RandomAccessFile rf = new RandomAccessFile("c:/Learining/java_Abdul_Abir/First_java/IOStream/RandomFile.txt","rw");

      System.out.println((char)rf.read());
      System.out.println((char)rf.read());
      System.out.println((char)rf.read());
      rf.write('d');
   }
 }
```
## Random Access File 
```
import java.io.*;
public  class RandomAccessDemo {
 
   public  static  void main(String ... args) throws Exception
   {
      RandomAccessFile rf = new RandomAccessFile("c:/Learining/java_Abdul_Abir/First_java/IOStream/RandomFile.txt","rw");

      System.out.println((char)rf.read());
      System.out.println((char)rf.read());
      System.out.println((char)rf.read());
      rf.write('d');
      rf.skipBytes(3);
      System.out.println((char)rf.read());
      rf.seek(3);
      System.out.println((char)rf.read());
      System.out.println((char)rf.getFilePointer());
      rf.seek(rf.getFilePointer()+2);
   }
 }
```
## File Class 
 ```
 import  java.io.*;

public  class FileHandeling {

  public  static void main(String ... args){
    File f = new File("c:/Learining/java_Abdul_Abir/First_java/IOStream");
    System.out.println(f.isDirectory());
    String list[] = f.list();
    for(String x:list){
      System.out.println(x);
    }
  }
  
}
 ```
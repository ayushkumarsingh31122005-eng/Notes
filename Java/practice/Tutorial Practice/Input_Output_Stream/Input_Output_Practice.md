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

 ## PIPed Input and Piped Output Stream !
 ```
 import java.io.*; 
class producer  extends Thread{

  private  final PipedOutputStream output; 
  producer(PipedOutputStream output){
    this.output = output;
  }
  @Override 
  public  void run(){
    // Closing output Signals end-of-stream to the consumer. 
    try(PipedOutputStream out = output){
      for(int i = 1; i<=10;i++){
        out.write(i);
        out.flush();

        System.out.println("Producer Produced : "+i);
      }

    }catch(IOException e){
      e.printStackTrace();
    }
  }
}

class consumer extends  Thread{
  private  final PipedInputStream input; 
  consumer(PipedInputStream input){
    this.input = input ; 
  }
  @Override 
  public void run(){
    try(PipedInputStream in= input){
      int value; 
      while((value = in.read()) !=-1){
        System.out.println("Consumer Consumed : "+value);
      }
    }catch(IOException e){
      e.printStackTrace();
    }
  }
}

public class Test {

  public static void main(String ... args)throws IOException , InterruptedException{

    PipedInputStream pis = new  PipedInputStream();
    PipedOutputStream pos = new PipedOutputStream();
    pis.connect(pos);
    producer pocd = new producer(pos);
    consumer cod = new  consumer(pis);

    pocd.start();
    cod.start();

    pocd.join();
    cod.join();
  }
}
 ```
 ## writing data to file in context to java Serilization

```
import  java.io.*;

class Student {
  
  int rollno;
  String name; 
  String dept; 
}
public  class Test {

  int rollno;
  String name; 
  String dept; 
  public static void main(String[] args)throws Exception {
    
    FileOutputStream fos = new FileOutputStream("C:\\Learining\\java_Abdul_Abir\\First_java\\IOStream\\serilization.txt");
    PrintStream ps = new PrintStream(fos);


    Student s = new Student();
    s.rollno =10 ; 
    s.name = "JOHN";
    s.dept = "CSE";

    ps.println(s.rollno);
    ps.println(s.name);
    ps.println(s.dept);
    ps.close();
    fos.close();
  }
}
```
## Writing  data in java Serilization
```
import  java.io.*;

class Student {
  
  int rollno;
  String name; 
  String dept; 
}
public  class Test {

  int rollno;
  String name; 
  String dept; 
  public static void main(String[] args)throws Exception {
    
    FileInputStream fis = new FileInputStream("C:\\Learining\\java_Abdul_Abir\\First_java\\IOStream\\serilization.txt");
    BufferedReader br = new BufferedReader(new InputStreamReader(fis));


    Student s = new Student();
    s.rollno = Integer.parseInt(br.readLine());
    s.name = br.readLine();
   s.dept = br.readLine();
   System.out.println("RollNO : "+s.rollno);
   System.out.println("Dept Name : "+s.dept);
   System.out.println("Name : "+s.name);
  }
}
```
 # Data Stream
 ## Data Output stram 
 ```
 import  java.io.*;

class Student {
  
  int rollno;
  String name; 
  String dept; 
  float avg; 
}
public  class Test {


  public static void main(String[] args)throws Exception {
    
    FileOutputStream fos = new FileOutputStream("C:\\Learining\\java_Abdul_Abir\\First_java\\IOStream\\serilization.txt");
    DataOutputStream dos = new DataOutputStream(fos);

    Student s = new Student();
    s.rollno = 10; 
    s.name = "JOHN";
    s.dept = "CSE";
    s.avg =89.90f;

    dos.writeInt(s.rollno);
    dos.writeUTF(s.name);
    dos.writeUTF(s.dept);
    dos.writeFloat(s.avg);

    // only if we take input in this order then only it will be printed otherwise it will give some error !

    dos.close();
    fos.close();
  }
}
 ```
  ## Data Input stream !

```
import  java.io.*;

class Student {
  
  int rollno;
  String name; 
  String dept; 
  float avg; 
}
public  class Test {


  public static void main(String[] args)throws Exception {
    
    FileInputStream fis = new FileInputStream("C:\\Learining\\java_Abdul_Abir\\First_java\\IOStream\\serilization.txt");
    DataInputStream dis = new DataInputStream(fis);

    Student s = new Student();
   

    s.rollno = dis.readInt();
    s.name = dis.readUTF();
    s.dept = dis.readUTF();
    s.avg = dis.readFloat();

    System.out.println("Roll-No : "+s.rollno);
    System.out.println("Name "+s.name);
    System.out.println("Average :"+s.avg);
    System.out.println("Dept "+s.dept);
    dis.close();
    fis.close();
  }
}
```
# Object Stream 
## Object output stream 
```
import  java.io.*;

class Student implements  Serializable{
  private  int rollNo;
  private  String name;
  private  float avg; 
  private  String dept;
  public  static  int data = 10 ; 
   public   transient int t; 

   public  Student(){

   }
   public Student(int r, String n, float f, String d){
    rollNo =r; 
    name = n; 
    avg = f;
    dept = d; 
    data = 500;
    t = 500;
  }
  public  String toString(){
    return  "\n Student Details"+
            "\n Roll "+rollNo+
            "\n Name : "+name+
            "\n Average "+avg+
            "\n Dept : "+dept+
            "\n Data "+data+
            "\n Tansient "+t+"\n";
  }
}

public class Test {

  public static void main(String[] args)throws Exception {
    FileOutputStream fos = new FileOutputStream("C:\\Learining\\java_Abdul_Abir\\First_java\\IOStream\\ObjectStream.txt");
    ObjectOutputStream oos = new ObjectOutputStream(fos);
    Student s = new Student(10,"jon",89.9f,"CSE");

    oos.writeObject(s);
    fos.close();
    oos.close();
  }
}
```
## Student Challenge :  Store some data in a file using data stream and then read it using data stream only !
```
import  java.io.*;

public class Test {

  
  public static void main(String args[])throws Exception{
    float list[] = {10.5f,2.9f,6.4f,3.7f};

    FileOutputStream fos = new FileOutputStream("C:\\Learining\\java_Abdul_Abir\\First_java\\IOStream\\studentChallenge.txt");
    DataOutputStream dos = new DataOutputStream(fos); 
    dos.writeInt(list.length);

    for(float f: list){
      dos.writeFloat(f);
    }
    dos.close();
    fos.close();
    FileInputStream fis= new FileInputStream("C:\\Learining\\java_Abdul_Abir\\First_java\\IOStream\\studentChallenge.txt");
    DataInputStream dis = new DataInputStream(fis);
    int length = dis.readInt();
    float data;
    for(int i = 0 ; i<length;i++){
      data  = dis.readFloat();
      System.out.println(data);
    }
    fis.close();
    dis.close();
  }
}
```
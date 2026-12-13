# Genreal Idea of Generic
```
// package java_Abdul_Abir.Generic;

public class intro<T> {

  T data []  = (T[]) new Object[3];

  public  static  void main(String ... args ){
    intro<String> gd = new intro();
      gd.data [0] = "hi";
      gd.data[2] = "Bye";
      // gd.data[2] = new Integer(10);

      String str = gd.data[0];
    }
  }
```

### Intoduction to  generic (making a data generic class and then storing some valuse from another main method of other main class)
```
// package java_Abdul_Abir.Generic;

 class Data<T> {

  private  T obj;

  public  void setData(T v){
    obj =v;
  }
  public  T geTData(){
    return  obj;
    }

  }



public class intro{
  public  static void main(String ... args){
    Data<Integer> d = new Data<>();
    d.setData(100);
    System.out.println(d.geTData());
  }
}
```
### storing some values to the  Array Generic class ..
```
@SuppressWarnings("uncheckd")
class MyArray <T> {
 T A[] =(T[]) new Object[10];
 int length = 0 ; 

 public void append(T v){
  A[length++] = v; 
 }
 public  void display(){
  for(int i= 0 ; i<A.length;i++){
    System.out.println(A[i]);
  }
 }
}



class intro {
   public  static  void main(String ...args){
    MyArray<Integer> ma = new MyArray<>();

    ma.append(1);
    ma.append(9);
    ma.append(8);
    ma.append(7);
    ma.append(6);
    ma.append(5);
    ma.append(4);
    ma.append(3);
    ma.append(2);
    ma.append(10);
    ma.display();
   }
  
}
```
## How to define a Generic class 
```
/**
 * intro
 */
 class GenericDemo <T>{
@SuppressWarnings("unchecked")
T[] data = (T[]) new  Object[3];
  
}

public  class intro {

  public static void main(String[] args) {
    GenericDemo<String> gd = new GenericDemo<>();

    gd.data[0] = "hi";
    gd.data[1] = "Hello";
    gd.data[2] = "bye";

  }
}
```
## Creating an Generic class and making it's object and then using 
```
class Data<T> {
  private  T obj;

  public  void setData(T v){
    obj = v;
  }
  public T getData(){
    return  obj;
  }
}

public class intro {

  public static void main(String...args){
    Data<Integer> d = new Data<>();
    d.setData(10);
    System.out.println(d.getData());

    Data<String> s= new Data<>();
    s.setData("Hi There !");
    System.out.println(s.getData());
  }
}
```
## 3. Example 2: Generic Array Wrapper (MyArray<T>)
* The Problem Statement
Data<T> could only hold one object. Now we want to build MyArray<T>, a generic class capable of holding multiple objects of any single type using an internal array, supporting two operations:


```
class MyArray<T>{
  @SuppressWarnings("Unchecked")
  T A[] = (T[]) new Object[10];
  int length =0;

  public void append(T v){
    A[length++] = v;
  }

  public  void display(){
    for(int i = 0 ; i<length; i++){
      System.out.println(A[i]);
    }
  }
}


public class intro {

  public static void main(String[] args) {
    MyArray <Integer> ma = new MyArray<>();
    ma.append(10);
    ma.append(20);
    ma.append(30);
    ma.append(40);
    ma.display();

    MyArray<String> maStr = new MyArray<>();
    maStr.append("hi");
    maStr.append("hi");
    maStr.append("hi");
    maStr.append("hi");
    maStr.display();
  }
}
```
## Can a Generic Class Have More Than One Type Parameter?
* Yes. A generic class is not restricted to a single type parameter <T>. You can declare any number of type parameters separated by commas inside the angle brackets (e.g., <T, K> or <K, V>).
```
import javax.xml.crypto.dsig.keyinfo.KeyValue;

class keyValuePair<k,v>{
  private  k key; 
  private  v value;

  public keyValuePair(k key,v value){
    this.key = key;
    this.value = value;
  }
  public k getKey(){
    return key;
  }
  public v getValue(){
    return  value;
  }
}

public class intro {

  public static void main(String[] args) {
    keyValuePair<Integer , String> entry = new keyValuePair<>(1, "Admin");
    System.out.println("Key : "+entry.getKey());
    System.out.println("Value : "+entry.getValue());
  }
}
```
## Generic Methods 
```
public class intro {

  // Generic method 
  static <E> void show(E[] list){
    for(E x: list){
      System.out.println(x);
    }
  }

  public static void main(String[] args) {
    // calling Generic method 
    String[] words = {"hi","hello","go"};
    show(words);
    Integer [] numbers = {1,2,3,4};
    show(numbers);
  }
}
```
## Generic methods with variable arguments 
```
public class intro {

  // Generic method 
  static <E> void show(E ... list){
    for(E x: list){
      System.out.println(x);
    }
  }

  public static void main(String[] args) {
    // calling Generic method 
    show(1,2,3);
    show("hi","here","Good Bye");
  }
}
```
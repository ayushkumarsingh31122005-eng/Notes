# Implementing LinkedLis
```
import  java.util.*;

public  class intro {

  static  void show(int n){
    System.out.print(n+" ");
  }

  public static void main(String[] args) {
    LinkedList<Integer> l1 = new LinkedList<>();
    LinkedList<Integer> l2 = new LinkedList<>(List.of(1,2,3,4,5,6,7,8,9));
    l1.add(10);
    l1.add(0,5);
    l1.addAll(l2);
    l1.add(5,7);
    l1.set(6,9);
    l1.addFirst(20);
    l1.addLast(100);
    l1.forEach(n->show(n));
  }
}
```

# Implementing " Array Deque"
```
import  java.util.*;

public class intro {

  public  static void main(String ... args){
    ArrayDeque<Integer> dq = new ArrayDeque<>();
    dq.offerLast(10);
    dq.offerLast(20);
    dq.offerLast(300);
    dq.offerLast(105);

    dq.pollFirst();
    dq.forEach((x)->System.out.print(x+ " "));
    System.out.println();
    dq.offerFirst(500);
    dq.offerFirst(600);
    dq.offerFirst(700);
    dq.forEach((x)->System.out.print(x+ " "));
  }
}
```
# Implementing priority Qeue;
```
 import  java.util.*;

 public class intro {
 
  public  static  void main(String...args){
    PriorityQueue<Integer> pq1 = new PriorityQueue<>();

    pq1.add(10);
    pq1.add(20);
    pq1.add(30);
    pq1.add(40);
    pq1.add(50);
    pq1.add(3);

    System.out.println(pq1.peek());

    pq1.forEach((x)->System.out.print(x+" "));
    pq1.poll();
    System.out.println("\n After Deletion !");
    pq1.forEach((x)->System.out.print( x+" "));
  }
 }
```
# Implementing "HashSet"
```
import  java.util.*;

public class intro {

  public static void main(String[] args) {
    HashSet<Integer> hs = new HashSet<>(20,0.25f);

    hs.add(10);
    hs.add(20);
    hs.add(30);
    hs.add(40);
    hs.add(10);

    System.out.print(hs+" ");
  }
}
```
# Implementing TreeSet
```
import  java.util.*;

public  class intro {

  public static void main(String...args){

    TreeSet<Integer> ts = new TreeSet<>(List.of(10,80,90,20,30,50,60,70,10));
    ts.add(45);
    System.out.println(ts.ceiling(55));
    System.out.println(ts);
  }
}
```
# Implementing Comparable Interface 
```
// public package java_Abdul_Abir.Generic;

import  java.util.*;


class Point implements  Comparable{
  int x ; 
  int y; 

  // Constructor for the attributes 
  public  Point(int x , int y){
    this.x = x;
    this.y = y;
  }

  public  String toString(){
    return  "x : "+this.x+" , y : "+this.y;
  }
   // Writing Comparable 
  public  int compareTo(Object o){
    Point p = (Point)o;
    if(this.x<p.x){
      return  -1;
    }else if(this.x>p.x){
      return 1;
    }else{
      if(this.y<p.y){
        return -1;
      }else if(this.y>p.y){
        return 1;
      }else{
        return 0;
      }
    }
  }
}
class intro {

  public static void main(String...args){
    TreeSet<Point> ts = new TreeSet<>();
    ts.add(new  Point(1,1));
    ts.add(new Point(2, 4));
    ts.add(new Point(3, 3));

    System.out.println(ts);
  }
}
```
# Implementing Tree Map
```
import java.util.Map.*;
import  java.util.*;


class intro {

  public static void main(String...args){
    TreeMap<Integer,String> tm = new TreeMap<>(Map.of(0,"A",1,"B",2,"C",3,"D"));
    tm.put(4,"E");
    tm.put(5, "F");

    Entry<Integer,String> e = tm.firstEntry();
    System.out.println(e.getKey()+" "+e.getValue());
    System.out.println(tm);
    System.out.println(tm.get(3));
  }
  
}
```
# Implementing "Hash Map"
```
import java.util.Map.*;
import  java.util.*;


class intro {

  public static void main(String...args){
    HashMap<Integer,String> tm = new HashMap<>(Map.of(0,"A",1,"B",2,"C",3,"D"));
    tm.put(4,"E");
    tm.put(5, "F");

    tm.get(3);
  }
  
}
```
# Implementing LinkedHashMap
```
import  java.util.*;



class intro {
 public static void main(String ... args){
  LinkedHashMap<Integer,String> lhm = new LinkedHashMap<>(5,.75f,true){

    // removing Least Accessed 
    protected boolean removeEldestEntry(Map.Entry e){
      return  size()>5;
    }
  };

  lhm.put(1,"A");
  lhm.put(2,"b");
  lhm.put(3,"c");
  lhm.put(4,"d");
  lhm.put(5,"e");
  lhm.put(6,"f");
  String s = lhm.get(2);
  s = lhm.get(5);
  s = lhm.get(1);
  lhm.put(6,"F");
  lhm.forEach((k,v)->System.out.println(k+" "+v));
 }
  
}
```
# Implementing Hashtable (As non Generic)
```
import java.util.Enumeration;
import java.util.Hashtable;

public class intro {

  public static void main(String ... args){
    Hashtable ht = new Hashtable<>();
    ht.put(1, "A");
    ht.put(2, "A");
    ht.put(3, "A");
    ht.put(4, "A");
    ht.put(5, "A");
    
    String str = (String)ht.get(3);
    Enumeration e = ht.keys();
    while (e.hasMoreElements()) {
      System.out.println(e.nextElement());
    }
  }
}
```
# Implementing Hashtable as Generic
```
import java.util.Enumeration;
import java.util.Hashtable;

public class intro {

  public static void main(String ... args){
    Hashtable<Integer , String> ht = new Hashtable<>();
    ht.put(1, "A");
    ht.put(2, "A");
    ht.put(3, "A");
    ht.put(4, "A");
    ht.put(5, "A");
    
    ht.compute(2, (k,v)-> v+"z");
    System.out.println(ht);
  }
}
```
# Implementing Properties Class and Storing the data into txt file
```
import java.io.FileOutputStream;
import java.util.Enumeration;
import java.util.Hashtable;
import java.util.Properties;

public class intro {

  public static void main(String ... args)throws Exception{
   Properties p = new Properties();
   p.setProperty("Brand", "Dell");
   p.setProperty("Processros", "i7");
   p.setProperty("OS", "Windows10");
   p.setProperty("Model", "Latitude");
   p.store(new FileOutputStream("/c:/Learining/java_Abdul_Abir/First_java/IOStream/two.txt"), "Laptop");
  }
}
```
# mplementing Properties Class and Storing the data into xml file
```
import java.io.FileOutputStream;
import java.util.Enumeration;
import java.util.Hashtable;
import java.util.Properties;

public class intro {

  public static void main(String ... args)throws Exception{
   Properties p = new Properties();
   p.setProperty("Brand", "Dell");
   p.setProperty("Processros", "i7");
   p.setProperty("OS", "Windows10");
   p.setProperty("Model", "Latitude");
   p.store(new FileOutputStream("/c:/Learining/java_Abdul_Abir/First_java/IOStream/MyData.xml"), "Laptop");
  }
}
```
* We cann also read all these properties in our java Program.
---
 # Implementing some Arrays class methods 
 ```
 import java.util.Arrays;

public  class intro {

  public static  void main(String...args){
    int arr1 []  = {1,2,3,4,5,6,7};
    int arr2 []  = {1,2,3,4,5,6,7};

    // Making the copy of one array 
    int c [] = Arrays.copyOf(arr2, 5);
    // Filling the array c with a single el
    // Arrays.fill(c, 10);
    Arrays.sort(c);
    System.out.println(Arrays.binarySearch(c, 3)); // Returns the index of the target el.
    
  }
}
 ```
 # Definingi our own Comparator class and using this in sorting 
 ```
 import java.util.Arrays;
import java.util.Comparator;

class My implements  Comparator<Integer>{
  public int compare(Integer i1,Integer i2){
    if(i1<i2){
      return 1;
    }
    if(i1>i2){
      return  -1;
    }
    return  0;
  }
}
public  class intro {

  public static  void main(String...args){
    Integer a []  = {1,2,3,4,5,6,7};

    Arrays.sort(a , new My());
    for(Integer x:a)
      System.out.println(x);
  }
}


 ```
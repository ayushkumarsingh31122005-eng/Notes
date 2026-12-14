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

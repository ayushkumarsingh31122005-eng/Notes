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

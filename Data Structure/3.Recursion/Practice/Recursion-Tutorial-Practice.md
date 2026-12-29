# Infinite Recursion
```
public class Recursion {
static  void func(){
  System.out.println(1);
  func();
 } 
 
 public  static void main(String args []){
  func();
 }
}

```
# Print Name 5 times using Recursion 

```
public  class Recursion {

 static  void func(int i ,int  n){
     if(i>n) return ; // Base condition
     System.out.println("Singh");
     func(i+1,n);
 }
  public static void main(String args []){
    func(1,5);
  }
}
```
#### Time complexity is : O(N);

# Q. Print numbers between using Recursion..
```
import java.util.Scanner;

public class Recursion{
  static void func(int i ,int n){
    if(i>n)return ;

    System.out.println(i);
    func(i+1,n);
  }
  public  static void main(String args []){
    Scanner sc = new Scanner(System.in);
    int a = sc.nextInt();
    int n = sc.nextInt();
    func(a, n);
  }
}
```
# Q. Printing Numbers in reverse order..
```
import java.util.Scanner;

public class Recursion{
  static void func(int i ,int n){
    if(i<n)return ;

    System.out.println(i);
    func(i-1,n);
  }
  public  static void main(String args []){
    Scanner sc = new Scanner(System.in);
    int a = sc.nextInt();
    int n = sc.nextInt();
    func(a, n);
  }
}
```
# Printing Numbers using 1 to N using backTracking...
```
import  java.util.*;

public class Recursion{
  
  static void func(int i , int n){
    if(i<n) return ; 
    func(i-1,n); // writing function one step above of printing will print the numbers in same order using   Back tracking..

    System.out.println(i);
  }
  public static void main(String args []){
    Scanner sc = new Scanner(System.in);
    System.out.println("Enter the ending term and starting term");
    int i = sc.nextInt();
    int n = sc.nextInt();
    func(i, n);
  }
}
```

# Printing the Numbers in Oposite order (by BackTracking);
```
// Print from N to 1 (By Backtracking..)
public  class Recursion {

  static  void func(int i , int n ){
    if(i==n+1)return ;
    func(i+1, n);
    System.out.println(i);
  }
  public  static  void main(String args []){
    func(1,3);
  }
}
```
# Printing sum upto 'N' Numbers.. (By Parametrized way )
```
 public class Recursion{
  static void fun(int i , double sum){
    if(i<1){
      System.out.println(sum);
      return ;

    }
    fun(i-1,sum+i);
  }

  public static void main(String args []){
    int n = 10;
    fun(n,0);
  }
 }
```
# Printing sum upto 'N' numbers (By Function way);
```

public  class Recursion {

  static int  fun(int n){
    if(n==0){
      return  0;
    }
    return (int)(n+ fun(n-1));
  }
   public static void  main(String args []){
    int n =3 ; 
    System.out.println(fun(n));
   }
}
```
# Printing  Factorial of N (By Function way);
```
/**
 * Recursion
 */
public class Recursion {

  static int func(int n){
    if(n<=0) {
      return 1 ;
      
    }
    return  n*func(n-1);
  }
  public static void main(String args []){
    int n = 10; 
    System.out.println(func(n));
  }
}
```
# Apna College Recursion 

## Problem 1. :- Print numbers from  n to 1 (Decreasing order );
```
 public  static void  problem1(int n){
   if(n==1){
    System.out.print(n);
    return ;
   }
   System.out.print(n+" ");
   problem1(n-1);
   
  }
```
## Problem 2: - Print numbers 1 to n(Increasing order );
```
 public  static void  problem2(int n){
   
    if(n==1){
      System.out.print(n+ " ");
      return ;
    }
    problem2(n-1);
   System.out.print(n+" ");
   
  }
```
## Calculate the sum of First n Natural Num 
```
public  static  int sumOfFirstNaturalNum(int n){
    int sum = 0 ; 
    if(n==1){
      return 1;
    }
     sum = n+ sumOfFirstNaturalNum(n-1);
     return  sum;
  }
```
## Calculate the n^th term of Fabonacci  series;
```
ublic  static  void fibonacciNormal(int n){
    int firstTerm = 0 ;
     int secondTerm = 1;
     int nextTerm; 
     for(int i = 0; i<=n; i++){
       
       System.out.print(firstTerm +" ");
       nextTerm  = firstTerm+secondTerm;
        firstTerm = secondTerm;
        secondTerm = nextTerm;

     }
  }
 ```
 # Finding the n^th Term of the Fabonacci :
 ```
  public  static  long fib(int n){
    if(n== 0 || n == 1){
      return  n;
    }
    long fnm1 = fib(n-1);
    long fnm2 = fib(n-2);
    long fn = fnm1+fnm2;
    return  fn;
  }
```

## Check weather the Arraya is sorted ?
```
 public static boolean isSorted(int arr[], int i){
    if(i == arr.length-1){
      return  true;
    }
    if(arr[i]>arr[i+1]){
      return  false;
    }
    return  isSorted(arr, i+1);
  }
  
```
## Find the index of First Occurence of el in Array 
```
 public  static  int firstOccurence(int arr[],int x,int i){
   
    if(i==arr.length){
      return -1;
    }
    if(arr[i]==x){
      return  i;
    }
     
   
    return firstOccurence(arr,x, i+1);
  }
```

## Find the index of Last Occurence of el in Array 
```
public  static  int LastOccurence(int arr[] , int key, int i){
    if(i==arr.length){
      return -1;
    }
    int isFound = LastOccurence(arr, key, i+1);

    if(isFound ==-1 && arr[i]==key){
      return i;
    }
    return isFound;
  }

```

# Checking ODD or EVEN  in Binary 
```
public  class Main {

   public static  void OddOrEven(int n){
      int bitMask = 1; 
      if((n&bitMask)==0){
         System.out.println("EVen Number ");
      }else{
         System.out.println("Odd Number");
      }
   }
   public static  void  main(String ... args){
      OddOrEven(5);
      OddOrEven(10);
   }
}
```
# Finding i^th Bit of a Number 
```
   public static int getIthBit(int n, int i){
      int bitMask = 1<<i;
      if((n&bitMask)==0){
         return 0;
      }else{
         return 1;
      }
   }
```
# Setting i^th Bit of a Number 
```
public static int setIthBit(int n , int i ){
      int bitMask = 1<<i;
      int newNum = (n|bitMask);
      return newNum;
      }
```
# Clearing i^th Bit
```

   public static int clearIthBit(int n , int i){
      int bitMask = ~(1<<i);
      int newBitNum = n&bitMask;
      return newBitNum;
   }
```
# Updating i^th Bit
```
  public static int UpdateIntBit(int n , int i, int newBit){
      // if(newBit ==0){
      //    return clearIthBit(n, i);
      // }else{
      //    return  setIthBit(n, i);
      // }
   
      // Another Approach
      n = clearIthBit(n, i);
      int bitMask = newBit<<i;
      return n|bitMask;
   }

```
# Clear Range of Bits
```
 public static int clearRangeOfBits(int n , int i ,int j){
      int a = ~(0)<<j+1;
      int b = (1<<i)-1;
      int x = a|b;
       return x&n;
   }

```
# Checking a Num is Pow of 2 or Not!

```
 public static boolean NumIsPowOf2OrNot(int n){
      return  (n&(n-1))==0;
   }
```
# Count the Set Bits in a Number. 
```
package DSA;

public class bit {
  public static  int findSetCountOfOne(int n){
    int count = 0; 
    while (n>0) {
      if((n&1)!=0){ // for checking LSB
        count++;
      }
     n= n>>1;
    }
    return  count;
  }

  public static void main(String ... args){
   System.out.println( findSetCountOfOne(16));
  }
}

```

# Fast Exponentiation 
```
package DSA;
import  java.util.*;
public class bit {
  
  public static  int fastExponentiation(int x  , int y){
    int half;
    int result=1; 
    if(y==0) return  1;
    if(y%2==0){
      half =(int) Math.pow(x, y/2);
      result = (int)Math.pow(half,2);
    }else if(y%2==1){
      half = (int )Math.pow(x,y/2);
      result =(int) (x* Math.pow(half, 2));
    }
    return  result;
  }


  // Another method for fastExpo 
  public  static  int fastExpo(int a, int n){
    int ans  = 1; 
    while(n>0){
      if((n&1)!=0){ // checking LSB
        ans = ans*a;
      }
      a = a*a; 
      n = n>>1;
    }
    return  ans;
  }
  public  static void main(String...args){
    System.out.println(fastExpo(3, 5));
  }
}

```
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
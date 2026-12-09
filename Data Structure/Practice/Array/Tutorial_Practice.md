# Binay Search In Array 
```
 Linear Search 
public class Binary_Search_One
 {
  
  public  static  int binary_Search(int numbers[], int key){
    int start =0 ; 
    int end = numbers.length-1; 
    while (start<=end) {
      int mid = (start+end)/2;
      // Comparision
      if(numbers[mid]==key)return mid; // key is mid 
      else if(numbers[mid]<key){//right
        start = mid+1; 
      }
      else{// left
        end = mid-1;
      }
    }
    return -1;
  }
  
  public  static  void main(String args []){
    int num []= {1,2,3,4,5,6,8,14,35,65,311,345,654,787};
    int key = 654;
    System.out.println(binary_Search(num, key));
  }


}
```
## Reversing an Array and reducing it's Space Complexity 
```

// Linear Search 
public class Arry_Practice
 {
  public static  void reverseArray(int []arr ){
    int first = 0 , last = arr.length-1; 
    while (first<last) {
      // on using BitWise XOR operation
      arr[first]= arr[first]^arr[last];
      arr[last]= arr[first]^arr[last];
      arr[first]=arr[first]^arr[last];
      // on using normal method of temporary variable
      // int tem = arr[first];
      // arr[first]=arr[last];
      // arr[last]=tem;
      first++;
      last--;

    }
    
  }
  public  static  void main(String args []){
    int num []= {1,2,3,4,5,6,8,14,35,65,311,345,654,787};
   for(int i = 0 ; i<num.length;i++){
    System.out.print(num[i]+" ");
   }
   System.out.println();
  }


}
```
## Printing SubArrays 
```
public class Array_Practice {

    public static void print_subArray(int arr[]) {

        for(int i = 0; i < arr.length; i++) {

            int start = i;

            for(int j = i; j < arr.length; j++) {

                int end = j;

                for(int k = start; k <= end; k++) {
                    System.out.print(arr[k] + " ");
                }

                System.out.println();
            }

            System.out.println();
        }
    }

    public static void main(String args[]) {

        int num[] = {1, 2, 3, 4, 5, 6};

        print_subArray(num);
    }
}
```
## Max Sum of The sub Array 
```
public class Array_Practice {

    public static void print_subArray(int arr[]) {
       int currSum = 0 ; 
       int maxSum  = Integer.MIN_VALUE;
        for(int i = 0; i < arr.length; i++) {

            int start = i;

            for(int j = i; j < arr.length; j++) {

                int end = j;
                currSum = 0 ; 
                for(int k = start; k <= end; k++) {
                    currSum +=arr[k];
                }
                  System.out.println(currSum);
                  if(maxSum<currSum)maxSum = currSum;
                }
    
              
            }
            System.out.println("Max sum : "+maxSum);
        }



    public static void main(String args[]) {

        int num[] = {1,-2,6,-1,3};

        print_subArray(num);
    }
}
```
## Finding maximum of the SubArray using Prefix sum 
```
public class Array_Practice {

  public  static void printSubArray(int arr[]){
    int currentSum = 0 ;
    int max_Sum = Integer.MIN_VALUE; 
    int prefix [] = new int [arr.length];
     prefix[0] = arr[0];
      // Calculating prefix 
      for(int i = 1; i<arr.length; i++){
        prefix[i] = prefix[i-1]+arr[i];
      }

    for(int i = 0 ; i<arr.length; i++){
       int start = i; 
       for(int j = i; j<arr.length;j++){
         int end = j;
         currentSum = 0 ; 
        //  for(int k =start;k<=end; k++){
        //   currentSum += arr[k];
        //  }
        currentSum = start== 0 ? prefix[end]:prefix[end]-prefix[start-1];
        if(currentSum>max_Sum)max_Sum = currentSum;
      }
    }
    System.out.println("max sum = "+max_Sum);
  }
    public static void main(String[] args) {
      int arr [] = {1,3,4};
      printSubArray(arr);
    }
}
```


# Kadan's Algo
```
 public  static  void Kadanes(int numbers[]){
    int ms = Integer.MIN_VALUE;
    int cs = 0; 
    for(int i = 0 ; i<numbers.length; i++){
      cs = cs+numbers[i];
      if(cs<0){
        cs = 0;
      }
      ms = Math.max(cs, ms);

    }
    System.out.println("Our  max subArray sum is : " +ms);
  }
```
# Very Important !
 ## Rain water Trapped Problem 
 ```
 // Rain watter Trapped Problem 

public  class Array_Practice {
 
  public  static  int trappedRainwater(int height []){
    // calculate left max boudary == array 
    int leftMax [] = new int[height.length];
     leftMax [0]= height[0];
     for(int i=1; i<height.length; i++){
      leftMax[i] = Math.max(height[i], leftMax[i-1]);
     }

     // calculate right max boduaray -- array 
     int rightMax [] = new int[height.length];
     rightMax[height.length-1] = height[height.length-1];
     for(int i = height.length-2; i>=0; i--){
        rightMax[i]= Math.max(height[i], rightMax[i+1]);
     }

     int trappedWater = 0 ; 
     // loop 
     for(int i =0; i<height.length; i++){
      // water level  = min(leftmax boud , right max boud)
      int waterLavel = Math.min(leftMax[i],rightMax[i]);
      // trapped water  = water level - height[i];
      trappedWater +=waterLavel - height[i];
     }
     int vol_OF_trappedwater = trappedWater*1; 
     return  vol_OF_trappedwater;
  }
  public static  void main(String args[]){
   int  height []  = {4,2,0,6,3,2,5};
  
    int volOfWater =  trappedRainwater(height);
    System.out.println(volOfWater);
  }
}
 ```
 ## Buy and sell Stock problem ..
 ```
 
import  java.util.*;
public  class Array_Practice {
 
 public  static  int buyAndSellStock(int prices[]){
  int byPrice = Integer.MAX_VALUE;
  int maxProfit = 0 ; 
  for(int i = 0 ; i<prices.length; i++){
    if(byPrice<prices[i]){
      //profit case 
      int profit = prices[i]-byPrice;
      maxProfit = Math.max(maxProfit, profit);
    }else{
      // case would be loos , if we don't buy the stock 
      byPrice = prices[i];
    }
  }
  return  maxProfit;
 }
  public static  void main(String args[]){
   int  stock []  = {7,1,5,3,6,4};
   System.out.println(buyAndSellStock(stock));;
  
  }
}
 ```

# HOme work Questions 
## Q1.
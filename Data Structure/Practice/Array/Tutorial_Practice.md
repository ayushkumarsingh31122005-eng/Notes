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

# SORTING 
## 1. Bubble- Sort
[View ChatGPT Link](https://chatgpt.com/s/w_6b1b8407319081919e85a6af28953a33)
```
// Implementing Prefix sum 
public class Array_Practice {

    public  static  void bubble_Sort(int arr[]){
      for(int turn = 0 ;turn<arr.length-1;turn++){
          for(int j = 0 ; j<arr.length-1-turn;j++){
            if(arr[j]>arr[j+1]){
               arr[j]= arr[j]^arr[j+1];
               arr[j+1]=arr[j]^arr[j+1];
               arr[j] = arr[j]^arr[j+1];
            }
          }
      }
    }

    public  static  void print_sorted_Arr(int arr[]){
      for(int i = 0 ;i<arr.length; i++){
        System.out.print(arr[i]+" ");
      }
      System.out.println();
    }
    public  static  void main(String...args){
      int arr[] = {2,1,3,5,4};
      bubble_Sort(arr);
      print_sorted_Arr(arr);
    }
}
```
## IF i have been given  sorted array with Bubble sort 
```
// Implementing Prefix sum 
public class Array_Practice {

    public  static  void bubble_Sort(int arr[]){
      for(int turn = 0 ;turn<arr.length-1;turn++){
            boolean swapped = false; 
          for(int j = 0 ; j<arr.length-1-turn;j++){
            if(arr[j]>arr[j+1]){
               arr[j]= arr[j]^arr[j+1];
               arr[j+1]=arr[j]^arr[j+1];
               arr[j] = arr[j]^arr[j+1];
               swapped = true;
            }
          }
          if(swapped == false){
            System.out.println("THe array is alwready sorted ");

          }
          break;
      }
    }

    public  static  void print_sorted_Arr(int arr[]){
      for(int i = 0 ;i<arr.length; i++){
        System.out.print(arr[i]+" ");
      }
      System.out.println();
    }
    public  static  void main(String...args){
      int arr[] = {1,2,3,4,5};
      bubble_Sort(arr);
      print_sorted_Arr(arr);
    }
}
```
* it's best case time complexity : O(n);
## 2. Selection SOrt 
```
 public  static  void selection_Sort(int arr[]){
      for(int i = 0 ; i<arr.length-1;i++){
        int min_pos = i;

        for(int j = i+1;j<arr.length;j++){
            if(arr[min_pos]>arr[j]){
              min_pos = j;
            }
        }
        // swap  USing XOR OPeration
        // We can also sort using third temp var.
        if(min_pos !=i){
        
          arr[min_pos] = arr[min_pos]^arr[i];
          arr[i] = arr[min_pos]^arr[i];
          arr[min_pos]= arr[min_pos]^arr[i];
        }
      }
    }
```
## 3. Insertion Sroting

```
 
    public  static  void insertion_Sort(int arr[]){
      for(int i =1; i<arr.length; i++){
        int cur = arr[i]; 
        int prev = i-1; 
        // FInding out currect position to insert
        while (prev>=0 && arr[prev]>cur) {
          arr[prev+1]=arr[prev];
          prev--;
        }
        //Insert 
        arr[prev+1]=cur;
      }
    }
```
## 4. Counting sort 
```
public  static  void counting_sort(int arr[]){
      int largest = Integer.MIN_VALUE;
      // For finding largest in array 
      for(int i=0;i<arr.length;i++){
        largest = Math.max(largest,arr[i]);
      }
      // creating counting arr 
      int count[] = new  int [largest+1]; // Here largest+1 is because we want to add 0 also 
      for(int i = 0 ; i<arr.length; i++){
        count[arr[i]]++;
      }

      // sorting 
       int j = 0 ; 
       for(int i = 0 ; i<count.length; i++){
        while (count[i]>0){
          arr[j]=i;
          j++;
          count[i]--;
        }
       }
    }
```

# Spiral Matrix (IMp);

```
public class intro {

  public static  void printSpiral(int matrix[][]){
    int start_row = 0;
    int start_col = 0; 
    int end_row=matrix.length-1;
    int end_col = matrix[0].length-1;

    while(start_col<=end_col && start_row<=end_row){
      // for top 
      for(int i = start_col; i<=end_col;i++){
        System.out.print(matrix[start_col][i]+" ");
      }

      // right 
      for(int i = start_row+1;i<=end_row;i++){
        System.out.print(matrix[i][end_col]+" ");
      }
      //Bottom
      for(int i = end_col-1;i>=start_col;i--){
        if( start_row == end_row){
          break;
        }
        System.out.print(matrix[end_row][i]+" ");
      }
      //left
      for(int i =end_row-1;i>=start_row+1;i--){
        if(start_col == end_col){
          break ;
        }
        System.out.print(matrix[i][start_col]);
      }
      start_col++;
      start_row++;
      end_col--;
      end_row--;
    }
  }
  public static void main(String ... args){
    int matrix [] []  ={
      {1,2,3,4},
      {5,6,7,8},
      {9,10,11,12},
      {13,14,15,16}
    };
    printSpiral(matrix);
  }
}
```
# sum of diagonal el of Matrix (imp)
```
 public static  int digonal_Sum(int matrix[][]){
    int sum= 0;
    // Brute force approach ! (TC = O(n^2))
    // for(int i = 0;i<matrix.length;i++){
    //   for(int j = 0; j<matrix[i].length;j++){
    //     if( i == j){
    //        sum += matrix[i][j];
    //     }
    //     else if(i+j == matrix.length-1){
    //       sum += matrix[i][j];
    //     }
    //   }
    // }

    // # it's tc = O(n)
    for(int i = 0 ; i<matrix.length; i++){
      // primary diagonal 
      sum += matrix[i][i];
      //Secondary diagonal 
      if(i != matrix.length-1-i){ // since (i+j = n-1; => i = n -j-1) // where n = matrix.lenth 

        sum +=matrix[i][matrix.length-i-1];
      }
    }
    return  sum;
  }
```
# Search on sorted matrix 
![alt text](../../imgs/staircase-search.png)
```
 public  static  boolean stirCaseSearch(int matrix [][] , int k){
    int row = 0 ; 
    int col = matrix.length-1; 

    while (row<=matrix.length-1 && col>=0) {
        if(matrix[row][col] == k){
          System.out.println("found at key " +"("+row+","+col+" )");
          return true;
        }
        else if(k<matrix[row][col]){
          col--;
        }else{
          row++;
        }
    }
    System.out.println("Key not found in matrix ");
    return false;
  }
 
``` 
* another method 
```
 public  static boolean opp(int matrix [][], int key){
    int row = matrix.length-1;
    int col = 0;

    while (row>=0 && col<= matrix.length-1) {
        if(matrix[row][col]== key){
          System.out.println("The key found  at ("+row+" , "+col+")");
          return true;
        }else if(matrix[row][col]<key){
          col++;
        }else{
          row --;
        }
    }
    System.out.println("Key not found");
    return  false;
  }
```
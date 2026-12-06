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
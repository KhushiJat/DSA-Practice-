
# Sliding Window Pattern

**Definition:** Sliding Window is used to solve problems involving contiguous subarrays or substrings by moving two pointers instead of repeatedly calculating values.

## 1. Types

| Type | Usage |
|---|---|
| Fixed Window | Window size K remains constant. |
| Variable Window | Window expands or shrinks based on a condition. |

## 2. Where is it used?

- Maximum sum subarray of size K.
- Average of subarrays of size K.
- Longest substring without repeating characters.
- Minimum size subarray sum.
- Find all anagrams in a string.
- Maximum consecutive ones.
- Minimum window substring.

## 3. Time & Space Complexity

| Type | Time | Space |
|---|---|---|
| Fixed Window | O(n) | O(1) |
| Variable Window | O(n) | O(1) |
| Window with HashMap/HashSet | O(n) | O(k) |

## 4. How to identify?

Look for keywords:

- Contiguous subarray / substring.
- Consecutive elements.
- Maximum / minimum sum of size K.
- Longest / shortest substring.

## 5. Remember

- Fixed Window → Window size stays constant.
- Variable Window → Window size changes.
- Two pointers → `left` and `right`.
- Each element is processed efficiently.
- Usually improves brute-force O(n²) to O(n).

## (1) Find Averages of Sub Arrays -

https://leetcode.com/problems/maximum-average-subarray-i/

Given an array, find the average of all contiguous subarrays of size K in it.

Array: [1, 3, 2, 6, -1, 4, 1, 8, 2], K=5

# Brute force Algorithm -


public class Main {
    public static void main(String[] args) {

        int[] arr = {1, 3, 2, 6, -1, 4, 1, 8, 2};
        int k = 5;

        for (int i = 0; i <= arr.length - k; i++) {

            int sum = 0;

            for (int j = i; j < i + k; j++) {
                sum += arr[j];
            }

            double average = (double) sum / k;

            System.out.println(average);
        }
    }
}

# Time complexity: 
Since for every element of the input array, we are calculating the sum of its next K elements, the time complexity of the above algorithm will be O(N*K) where N is the number of elements in the input array.

## Sliding Window -

public double[] findAvgOfSubarrays(int[] arr, int k) 
{
// Create an array to store the avg of all windows
double[] ans = new double[arr.length-k+1];
// Stores the sum of curr window
int sum=0;
// Starting index of window
int start=0;
// Index to store averages in answer array
int index=0;
// Traverse the array using end pointer
for(int end=0; end<arr.length; end++){
// Add current element to window sum
sum += arr[end];
// Check whether window size has reached k
if(end > k-1) {
// Calculate avg & store it in answer array
ans[index++] = (double) sum/k;
// Remove the element which is going out of window
sum -= arr[start];
// Move the starting pointer forward
start++;
}
}
// Return the array containing all window avg
return ans;
}

## Time Complexity : O(N)

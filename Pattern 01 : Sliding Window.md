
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

# Time complexity: 
Since for every element of the input array, we are calculating the sum of its next K elements, the time complexity of the above algorithm will be O(N*K) where N is the number of elements in the input array.


## Sliding Window Approach

**Approach:** Maintain a running sum of the current window. Add the new element and remove the element going out of the window.

### Java Code

```java
public double[] findAvgOfSubarrays(int[] arr, int k) {

    // Store averages of all windows
    double[] ans = new double[arr.length - k + 1];

    // Sum of current window
    int sum = 0;

    // Starting index of window
    int start = 0;

    // Index for answer array
    int index = 0;

    // Traverse using end pointer
    for (int end = 0; end < arr.length; end++) {

        // Add current element
        sum += arr[end];

        // Check if window size reaches k
        if (end >= k - 1) {

            // Calculate and store average
            ans[index++] = (double) sum / k;

            // Remove outgoing element
            sum -= arr[start];

            // Slide window forward
            start++;
        }
    }

    return ans;
}
```

### Complexity Analysis

- **Time Complexity:** O(N) – Each element is added and removed once.
- **Space Complexity:** O(N-K+1) – To store the output array.
- **Auxiliary Space:** O(1) – Only a few variables are used.

### Remember

- Add the new element to the sum.
- When window size becomes K, calculate average.
- Remove the outgoing element.
- Move the start pointer forward.



## 2. Maximum Sum Subarray of Size K (Easy)

**Problem:** Given an array of positive numbers and a positive number K, find the maximum sum of any contiguous subarray of size K.

**LeetCode:** https://leetcode.com/problems/largest-subarray-length-k/

### Brute Force Approach

Calculate the sum of every possible subarray of size K and return the maximum sum.

### Java Code

```java
public int maxSubarrayOfSizeK(int[] arr, int k) {

    int maxSum = 0;
    int windowSum = 0;

    // Traverse all possible starting positions
    for (int i = 0; i <= arr.length - k; i++) {

        // Calculate current window sum
        windowSum = 0;

        for (int j = i; j < i + k; j++) {
            windowSum += arr[j];
        }

        // Update maximum sum
        maxSum = Math.max(maxSum, windowSum);
    }

    return maxSum;
}
```

### Example

```java
int[] arr = {2, 1, 5, 1, 3, 2};
int k = 3;

// Output: 9
// Subarray: [5, 1, 3]
```

### Complexity Analysis

- **Time Complexity:** O(N * K) – For every starting position, we calculate the sum of K elements.
- **Auxiliary Space:** O(1) – Only a few variables are used.

### Remember

- Outer loop → Selects the starting index.
- Inner loop → Calculates sum of K elements.
- Math.max() → Finds the maximum sum.
- Sliding Window can optimize this approach to O(N).

## Sliding Window Approach 

**Approach:** Maintain a running sum of the current window. Add the next element and subtract the element going out of the window.

### Java Code

```java
public int maxSubarrayOfSizeK(int[] arr, int k) {

    int maxSum = 0;
    int windowSum = 0;
    int windowStart = 0;

    // Traverse the array
    for (int windowEnd = 0; windowEnd < arr.length; windowEnd++) {

        // Add the next element
        windowSum += arr[windowEnd];

        // Check if window size reaches K
        if (windowEnd >= k - 1) {

            // Update maximum sum
            maxSum = Math.max(maxSum, windowSum);

            // Remove the outgoing element
            windowSum -= arr[windowStart];

            // Slide the window forward
            windowStart++;
        }
    }

    return maxSum;
}
```

### Example

```java
int[] arr1 = {2, 1, 5, 1, 3, 2};
System.out.println(maxSubarrayOfSizeK(arr1, 3));
// Output: 9

int[] arr2 = {2, 3, 4, 1, 5};
System.out.println(maxSubarrayOfSizeK(arr2, 2));
// Output: 7
```

### Complexity Analysis

- **Time Complexity:** O(N) – Each element is added and removed at most once.
- **Auxiliary Space:** O(1) – Only a few variables are used.

### Remember

- Add the next element to windowSum.
- When window size reaches K, update maxSum.
- Subtract the outgoing element.
- Increment windowStart to slide the window.
- Optimizes Brute Force from O(N * K) to O(N).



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



## 3. Smallest Subarray with a Given Sum (Easy)

**LeetCode:** https://leetcode.com/problems/minimum-size-subarray-sum/

**Problem:** Given an array of positive numbers and a positive number `S`, find the length of the smallest contiguous subarray whose sum is greater than or equal to `S`.

Return `0` if no such subarray exists.

### Approach – Variable Size Sliding Window

1. Add elements to the window until the sum becomes greater than or equal to S.
2. Store the minimum window length.
3. Shrink the window from the beginning while the sum is greater than or equal to S.
4. Subtract the outgoing element and move `windowStart` forward.
5. Return the minimum length, or 0 if no valid window exists.

### Java Code

```java
public int smallestSubarrayWithGivenSum(int[] arr, int s) {

    int windowSum = 0;
    int minLength = Integer.MAX_VALUE;
    int windowStart = 0;

    // Traverse the array
    for (int windowEnd = 0; windowEnd < arr.length; windowEnd++) {

        // Add the next element
        windowSum += arr[windowEnd];

        // Shrink the window while sum >= S
        while (windowSum >= s) {

            // Update minimum window length
            minLength = Math.min(
                minLength, windowEnd - windowStart + 1
            );

            // Remove the outgoing element
            windowSum -= arr[windowStart];

            // Shrink the window
            windowStart++;
        }
    }

    // Return 0 if no valid subarray exists
    return minLength == Integer.MAX_VALUE ? 0 : minLength;
}
```

### Example

```java
int[] arr1 = {2, 1, 5, 2, 3, 2};
System.out.println(smallestSubarrayWithGivenSum(arr1, 7));
// Output: 2

int[] arr2 = {2, 1, 5, 2, 8};
System.out.println(smallestSubarrayWithGivenSum(arr2, 7));
// Output: 1

int[] arr3 = {3, 4, 1, 1, 6};
System.out.println(smallestSubarrayWithGivenSum(arr3, 8));
// Output: 3
```

### Complexity Analysis

- **Time Complexity:** O(N) – Each element is added and removed at most once.
- **Auxiliary Space:** O(1) – Only a few variables are used.

### Remember

- This is a **Variable Size Sliding Window**.
- Expand window using `windowEnd`.
- Shrink window using `windowStart`.
- Use `while` loop to find the smallest valid window.
- `Math.min()` updates the minimum length.



## 4. Longest Substring with K Distinct Characters (Medium)

**LeetCode:** https://leetcode.com/problems/longest-substring-with-at-most-k-distinct-characters/

**Problem:** Given a string, find the length of the longest substring containing no more than `K` distinct characters.

### Approach – Variable Size Sliding Window + HashMap

1. Use `windowStart` and `windowEnd` to maintain the sliding window.
2. Store each character's frequency in a HashMap.
3. Expand the window by adding characters.
4. If distinct characters become greater than K, shrink the window.
5. Remove characters from HashMap when their frequency becomes zero.
6. Update the maximum window length.

### Java Code

```java
import java.util.HashMap;
import java.util.Map;

public class Main {

    public static int longestSubstringWithKDistinct(String str, int k) {

        // Starting index of the sliding window
        int windowStart = 0;

        // Stores the maximum substring length
        int maxLength = 0;

        // Stores character frequency
        Map<Character, Integer> charFrequency = new HashMap<>();

        // Expand the window using windowEnd
        for (int windowEnd = 0; windowEnd < str.length(); windowEnd++) {

            // Get the current character
            char endChar = str.charAt(windowEnd);

            // Add character to HashMap and update frequency
            charFrequency.put(
                endChar,
                charFrequency.getOrDefault(endChar, 0) + 1
            );

            // Shrink window if distinct characters exceed K
            while (charFrequency.size() > k) {

                // Get the character going out of the window
                char startChar = str.charAt(windowStart);

                // Decrease its frequency
                charFrequency.put(
                    startChar,
                    charFrequency.get(startChar) - 1
                );

                // Remove character if its frequency becomes zero
                if (charFrequency.get(startChar) == 0) {
                    charFrequency.remove(startChar);
                }

                // Move windowStart forward
                windowStart++;
            }

            // Calculate current window length
            int currentLength = windowEnd - windowStart + 1;

            // Update maximum substring length
            maxLength = Math.max(maxLength, currentLength);
        }

        // Return the longest valid substring length
        return maxLength;
    }

    public static void main(String[] args) {

        System.out.println(longestSubstringWithKDistinct("araaci", 2));
        // Output: 4 ("araa")

        System.out.println(longestSubstringWithKDistinct("araaci", 1));
        // Output: 2 ("aa")

        System.out.println(longestSubstringWithKDistinct("cbbebi", 3));
        // Output: 5 ("cbbeb" or "bbebi")
    }
}
```

### Complexity Analysis

- **Time Complexity:** O(N) – Each character is added and removed from the HashMap at most once (average-case HashMap operations).
- **Auxiliary Space:** O(K) – HashMap stores at most K+1 distinct characters temporarily.

### Remember

- Pattern: Variable Size Sliding Window + HashMap.
- `windowEnd` → Expands the window.
- `windowStart` → Shrinks the window.
- HashMap → Stores character frequencies.
- `while (map.size() > k)` → Shrinks invalid window.
- Remove character when frequency becomes zero.
- `Math.max()` → Finds the longest valid substring.

**Important:** This problem asks for *at most K distinct characters*, not exactly K.



## 5. Fruits Into Baskets (Medium)

**LeetCode:** https://leetcode.com/problems/fruit-into-baskets/

**Problem:** Given an array where each element represents a fruit tree, we have two baskets. Each basket can contain only one type of fruit.

Find the maximum number of fruits we can collect from a contiguous subarray containing at most two distinct fruit types.

### Approach – Variable Size Sliding Window + HashMap

This problem is similar to **Longest Substring with K Distinct Characters**, where K = 2.

1. Use two pointers: `windowStart` and `windowEnd`.
2. Use a HashMap to store fruit frequencies.
3. Expand the window by adding fruits.
4. If the HashMap contains more than 2 distinct fruits, shrink the window.
5. Remove a fruit from the HashMap when its frequency becomes zero.
6. Update the maximum number of fruits.

### Java Code

```java
import java.util.HashMap;
import java.util.Map;

public class Main {

    public static int totalFruit(int[] fruits) {

        // Starting index of the sliding window
        int windowStart = 0;

        // Stores maximum number of fruits collected
        int maxFruits = 0;

        // Stores fruit frequency
        Map<Integer, Integer> fruitMap = new HashMap<>();

        // Expand the window using windowEnd
        for (int windowEnd = 0; windowEnd < fruits.length; windowEnd++) {

            // Get the current fruit
            int endFruit = fruits[windowEnd];

            // Add fruit and update its frequency
            fruitMap.put(
                endFruit,
                fruitMap.getOrDefault(endFruit, 0) + 1
            );

            // Shrink window if more than 2 fruit types exist
            while (fruitMap.size() > 2) {

                // Get the fruit going out of the window
                int startFruit = fruits[windowStart];

                // Decrease its frequency
                fruitMap.put(
                    startFruit,
                    fruitMap.get(startFruit) - 1
                );

                // Remove fruit if frequency becomes zero
                if (fruitMap.get(startFruit) == 0) {
                    fruitMap.remove(startFruit);
                }

                // Move windowStart forward
                windowStart++;
            }

            // Calculate current window length
            int currentLength = windowEnd - windowStart + 1;

            // Update maximum fruits collected
            maxFruits = Math.max(maxFruits, currentLength);
        }

        // Return maximum fruits
        return maxFruits;
    }

    public static void main(String[] args) {

        System.out.println(totalFruit(
            new int[]{3, 3, 3, 1, 2, 1, 1, 2, 3, 3, 4}
        )); // Output: 5

        System.out.println(totalFruit(
            new int[]{1, 2, 1}
        )); // Output: 3

        System.out.println(totalFruit(
            new int[]{0, 1, 2, 2}
        )); // Output: 3

        System.out.println(totalFruit(
            new int[]{1, 2, 3, 2, 2}
        )); // Output: 4
    }
}
```

### Complexity Analysis

- **Time Complexity:** O(N) – Each fruit is added and removed at most once.
- **Auxiliary Space:** O(1) – HashMap stores at most 3 distinct fruit types temporarily.

### Remember

- Pattern: Variable Size Sliding Window + HashMap.
- This is the same as **Longest Substring with K Distinct Characters**.
- Here, K = 2.
- `windowEnd` → Expands the window.
- `windowStart` → Shrinks the window.
- `fruitMap.size() > 2` → Shrink the window.
- `Math.max()` → Finds maximum fruits collected.



## 6. Longest Substring with At Most Two Distinct Characters (Medium)

**LeetCode:** https://leetcode.com/problems/longest-substring-with-at-most-two-distinct-characters/

**Problem:** Given a string, find the length of the longest substring containing at most two distinct characters.

### Approach – Variable Size Sliding Window + HashMap

1. Use two pointers: `windowStart` and `windowEnd`.
2. Store character frequencies in a HashMap.
3. Expand the window by adding characters.
4. If distinct characters become greater than 2, shrink the window.
5. Remove characters whose frequency becomes zero.
6. Update the maximum substring length.

### Java Code

```java
import java.util.HashMap;
import java.util.Map;

public class Main {

    public static int lengthOfLongestSubstringTwoDistinct(String s) {

        // Starting index of the sliding window
        int windowStart = 0;

        // Stores maximum substring length
        int maxLength = 0;

        // Stores character frequencies
        Map<Character, Integer> charFreq = new HashMap<>();

        // Expand the window using windowEnd
        for (int windowEnd = 0; windowEnd < s.length(); windowEnd++) {

            // Get the current character
            char endChar = s.charAt(windowEnd);

            // Add character and update its frequency
            charFreq.put(
                endChar,
                charFreq.getOrDefault(endChar, 0) + 1
            );

            // Shrink window if distinct characters exceed 2
            while (charFreq.size() > 2) {

                // Get the character going out
                char startChar = s.charAt(windowStart);

                // Decrease its frequency
                charFreq.put(
                    startChar,
                    charFreq.get(startChar) - 1
                );

                // Remove character if frequency becomes zero
                if (charFreq.get(startChar) == 0) {
                    charFreq.remove(startChar);
                }

                // Move windowStart forward
                windowStart++;
            }

            // Calculate current window length
            int currentLength = windowEnd - windowStart + 1;

            // Update maximum substring length
            maxLength = Math.max(maxLength, currentLength);
        }

        // Return longest valid substring length
        return maxLength;
    }

    public static void main(String[] args) {

        System.out.println(
            lengthOfLongestSubstringTwoDistinct("eceba")
        ); // Output: 3 ("ece")

        System.out.println(
            lengthOfLongestSubstringTwoDistinct("ccaabbb")
        ); // Output: 5 ("aabbb")
    }
}
```

### Complexity Analysis

- **Time Complexity:** O(N) – Each character is added and removed at most once.
- **Auxiliary Space:** O(1) – HashMap stores at most 3 distinct characters temporarily (constant space for a fixed character set).

### Remember

- Pattern: Variable Size Sliding Window + HashMap.
- Maximum distinct characters = 2.
- `windowEnd` → Expands the window.
- `windowStart` → Shrinks the window.
- `charFreq.size() > 2` → Shrink the window.
- `Math.max()` → Finds the longest substring.



## 7. No-repeat Substring (Hard)

**Problem:** [LeetCode - Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)

### Problem Statement

Given a string, find the **length of the longest substring** that contains **no repeating characters**.

### Approach: Sliding Window + HashMap

- Use a `HashMap` to store each character's **last seen index**.
- Expand the window by moving `windowEnd`.
- If a character repeats inside the current window, move `windowStart` just after its previous index.
- Use `Math.max()` to update the longest substring length.
- Use `Math.max(windowStart, previousIndex + 1)` so that `windowStart` never moves backward.

### Java Solution

```java
import java.util.HashMap;
import java.util.Map;

public class NoRepeatSubstring {

    public static int nonRepeatSubstring(String str) {

        int windowStart = 0; // Starting index of the sliding window
        int maxLength = 0;   // Stores the longest substring length

        // Stores each character and its most recent index
        Map<Character, Integer> charIndexMap = new HashMap<>();

        // Expand the window one character at a time
        for (int windowEnd = 0; windowEnd < str.length(); windowEnd++) {

            char endChar = str.charAt(windowEnd); // Current character

            // Check if this character has appeared before
            if (charIndexMap.containsKey(endChar)) {

                // Move windowStart only if the previous occurrence
                // is inside the current window
                windowStart = Math.max(
                    windowStart,
                    charIndexMap.get(endChar) + 1
                );
            }

            // Update the character's latest index
            charIndexMap.put(endChar, windowEnd);

            // Calculate the current window length
            int windowLength = windowEnd - windowStart + 1;

            // Update the maximum length found so far
            maxLength = Math.max(maxLength, windowLength);
        }

        return maxLength; // Return the longest substring length
    }

    public static void main(String[] args) {

        System.out.println(nonRepeatSubstring("aabccbb")); // 3
        System.out.println(nonRepeatSubstring("abbbb"));   // 2
        System.out.println(nonRepeatSubstring("abccde"));  // 3
    }
}
```

### Output

```text
3
2
3
```

### Example Explanation

**Input:** `"aabccbb"`

- Longest substring without repeating characters is `"abc"`.
- Length = `3`.

**Input:** `"abbbb"`

- Longest substring without repeating characters is `"ab"`.
- Length = `2`.

**Input:** `"abccde"`

- Longest substring without repeating characters is `"abc"` or `"cde"`.
- Length = `3`.

### Complexity Analysis

- **Time Complexity:** `O(N)` — Each character is processed once, and HashMap operations take O(1) average time.
- **Space Complexity:** `O(K)` — Where K is the number of distinct characters stored in the HashMap. For a fixed character set, this is `O(1)`.

### Remember

- Use a **HashMap** to store the last seen index of each character.
- When a character repeats, move `windowStart` to `previousIndex + 1`.
- Always use `Math.max()` to prevent `windowStart` from moving backward.
- The current window must always contain **unique characters**.
- This is a **variable-size sliding window** problem.



## 8. Longest Substring with Same Letters after Replacement (Hard)

**Problem:** [LeetCode - Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)

### Problem Statement

Given a string containing lowercase letters only, you are allowed to replace at most `K` letters with any other letter.

Find the **length of the longest substring** that can contain the same letter after replacement.

### Approach: Sliding Window + HashMap

- Use a `HashMap` to store the frequency of each character in the current window.
- Expand the window by moving `windowEnd`.
- Track the maximum frequency of a single character using `maxRepeatLetterCount`.
- Calculate how many characters need to be replaced:

  `windowSize - maxRepeatLetterCount`

- If the number of replacements is greater than `K`, shrink the window from the left.
- Update `maxLength` with the current window size.

**Important:** We do not decrease `maxRepeatLetterCount` when shrinking the window. It stores the highest frequency seen so far. This keeps the algorithm efficient and does not affect the correctness of the maximum length returned.

### Java Solution

```java
import java.util.HashMap;
import java.util.Map;

public class CharacterReplacement {

    public static int lengthOfLongestSubstring(String str, int k) {

        int windowStart = 0;             // Starting index of the window
        int maxLength = 0;               // Longest valid window length
        int maxRepeatLetterCount = 0;    // Highest character frequency seen

        // Stores the frequency of each character in the window
        Map<Character, Integer> charFrequency = new HashMap<>();

        // Expand the sliding window one character at a time
        for (int windowEnd = 0; windowEnd < str.length(); windowEnd++) {

            char endChar = str.charAt(windowEnd); // Current character

            // Increase the frequency of the current character
            charFrequency.put(
                endChar,
                charFrequency.getOrDefault(endChar, 0) + 1
            );

            // Update the highest frequency of any character seen so far
            maxRepeatLetterCount = Math.max(
                maxRepeatLetterCount,
                charFrequency.get(endChar)
            );

            // Calculate the current window size
            int windowSize = windowEnd - windowStart + 1;

            // Check how many characters need to be replaced
            int replacementsNeeded = windowSize - maxRepeatLetterCount;

            // If replacements exceed k, shrink the window
            if (replacementsNeeded > k) {

                char startChar = str.charAt(windowStart); // Leftmost character

                // Decrease its frequency because it leaves the window
                charFrequency.put(
                    startChar,
                    charFrequency.get(startChar) - 1
                );

                windowStart++; // Move the window's starting position
            }

            // Update the longest window length
            maxLength = Math.max(
                maxLength,
                windowEnd - windowStart + 1
            );
        }

        return maxLength; // Return the longest substring length
    }

    public static void main(String[] args) {

        System.out.println(lengthOfLongestSubstring("aabccbb", 2)); // 5
        System.out.println(lengthOfLongestSubstring("abbcb", 1));   // 4
        System.out.println(lengthOfLongestSubstring("abccde", 1));  // 3
    }
}
```

### Output

```text
5
4
3
```

### Example Explanation

**Input:** `"aabccbb", k = 2`

- Replace the two `'c'` characters with `'b'`.
- The longest substring becomes `"bbbbb"`.
- Length = `5`.

**Input:** `"abbcb", k = 1`

- Replace `'c'` with `'b'`.
- The longest substring becomes `"bbbb"`.
- Length = `4`.

**Input:** `"abccde", k = 1`

- Replace `'b'` or `'d'` with `'c'`.
- The longest substring becomes `"ccc"`.
- Length = `3`.

### Complexity Analysis

- **Time Complexity:** `O(N)` — Each character is processed once. HashMap operations take O(1) average time.
- **Space Complexity:** `O(1)` — The string contains only 26 lowercase English letters, so the HashMap stores at most 26 character entries.

### Remember

- Use a **HashMap** to count character frequencies.
- `maxRepeatLetterCount` stores the highest character frequency seen so far.
- Characters to replace = `windowSize - maxRepeatLetterCount`.
- If replacements needed are greater than `K`, shrink the window.
- Do not decrease `maxRepeatLetterCount` while shrinking.
- This is a **variable-size sliding window** problem.

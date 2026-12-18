
# Pattern 02: Two Pointers

## 1. Introduction to Two Pointers

The **Two Pointers** pattern is a problem-solving technique in which we use two variables (pointers) to traverse an array, string, or linked list.

These two pointers usually start at different positions and move through the data based on certain conditions.

Instead of using nested loops to check every possible pair, we move the pointers intelligently to reduce unnecessary comparisons and improve efficiency.

The two pointers can move:
- Towards each other (from opposite ends).
- In the same direction (one pointer follows another).
- At different speeds (fast and slow pointers).

## 2. Where Do We Use the Two Pointers Pattern?

We commonly use this pattern when:

1. We need to find a pair of elements that satisfy a given condition.
2. We need to search for two numbers whose sum equals a target.
3. We need to reverse an array or string.
4. We need to remove duplicates from a sorted array.
5. We need to find palindromes in a string.
6. We need to partition an array based on certain conditions.
7. We need to compare elements from opposite ends of an array.
8. We need to detect cycles in a linked list using fast and slow pointers.

## 3. Types of Two Pointers

There are three common ways to use two pointers:

### A. Opposite Direction Pointers

- One pointer starts at the beginning.
- The other pointer starts at the end.
- Both pointers move towards each other.
- Stop when the pointers meet or cross.

**Example:** Two Sum in a Sorted Array, Reverse an Array, Valid Palindrome.

```java
int left = 0;
int right = arr.length - 1;

while (left < right) {

    // Check the elements at both pointers

    if (arr[left] + arr[right] == target) {
        // Pair found
        break;
    } 
    else if (arr[left] + arr[right] < target) {
        left++; // Move left pointer forward
    } 
    else {
        right--; // Move right pointer backward
    }
}
```

### B. Same Direction Pointers

- Both pointers start from the beginning.
- One pointer usually explores the array.
- The other pointer tracks a position where an element should be placed.
- They move at different times depending on the condition.

**Example:** Remove Duplicates from Sorted Array, Move Zeros, Remove Element.

```java
int slow = 0;

for (int fast = 0; fast < arr.length; fast++) {

    // Check whether the current element should be kept

    if (arr[fast] != target) {
        arr[slow] = arr[fast];
        slow++;
    }
}
```

### C. Fast and Slow Pointers

- Both pointers start at the same position.
- The slow pointer moves one step at a time.
- The fast pointer moves two steps at a time.
- Their different speeds help identify cycles or middle positions.

**Example:** Linked List Cycle, Middle of Linked List, Happy Number.

```java
ListNode slow = head;
ListNode fast = head;

while (fast != null && fast.next != null) {

    slow = slow.next;       // Move one step
    fast = fast.next.next;  // Move two steps

    if (slow == fast) {
        // Cycle detected
        break;
    }
}
```

## 4. Why Do We Use Two Pointers?

The main reason is to **reduce time complexity and avoid unnecessary nested loops**.

For example:

- Brute Force: Check every possible pair using two loops → `O(N²)`.
- Two Pointers: Move two pointers intelligently → Often `O(N)`.

This makes the Two Pointers pattern especially useful for large arrays and strings.

## 5. Time and Space Complexity

| Operation | Typical Complexity |
|---|---|
| Traversing with two pointers | `O(N)` |
| Searching a pair in a sorted array | `O(N)` |
| Reversing an array | `O(N)` |
| Removing duplicates in-place | `O(N)` |
| Extra space | Often `O(1)` |

**Note:** Complexity depends on the problem. Some Two Pointers solutions may require sorting first, which takes `O(N log N)` time.

## 6. How to Identify a Two Pointers Problem?

Look for these clues in a problem statement:

- Find a pair that satisfies a condition.
- Find two numbers whose sum equals a target.
- Array or string is sorted.
- Reverse or compare elements from both ends.
- Remove duplicates or unwanted elements in-place.
- Find a palindrome.
- Detect a cycle in a linked list.
- Optimize a brute-force solution that uses nested loops.

## 7. Two Pointers vs Sliding Window

| Sliding Window | Two Pointers |
|---|---|
| Maintains a continuous window | Uses two positions to solve a problem |
| Usually works with contiguous subarrays or substrings | Can work with pairs, arrays, strings, and linked lists |
| Window expands and shrinks | Pointers move according to problem conditions |
| Often uses a window size or window condition | Uses pointer positions and comparisons |
| Example: Longest Substring Without Repeating Characters | Example: Two Sum in a Sorted Array |

**Important:** Sliding Window is closely related to Two Pointers. Many sliding-window solutions use two pointers, but not every Two Pointers problem is a sliding-window problem.

## 8. Remember

- Two Pointers means solving a problem using two indices or references.
- Identify where both pointers should start.
- Decide when and how each pointer should move.
- Use opposite directions for pair searching and comparisons.
- Use the same direction for in-place modifications and filtering.
- Use fast and slow pointers for cycle detection and middle-element problems.
- Always check boundary conditions to avoid index errors.
- Two Pointers can often reduce an `O(N²)` brute-force solution to `O(N)`.

**Main Goal:** Solve array, string, and linked-list problems efficiently by moving two pointers intelligently.

## Problems -


# 1. Pair with Target Sum (Easy)

**LeetCode:** https://leetcode.com/problems/two-sum/

> Given an array of numbers and a target sum, find two different indices whose values add up to the target. Return the indices of the pair.

**Note:** The Two Pointers approach requires the array to be sorted. LeetCode Two Sum allows an unsorted array, so the HashMap approach is suitable for the original problem.

---

## Brute Force Solution

We use two nested loops to check every possible pair.

- The outer loop selects the first number.
- The inner loop selects the second number.
- If their sum equals the target, return their indices.
- We use `j = i + 1` to avoid using the same element twice.

### Java Code

```java
public class Main {

    public static int[] pairWithTargetSum(int[] nums, int target) {

        // Select the first number from the array
        for (int i = 0; i < nums.length; i++) {

            // Select the second number after the first number
            for (int j = i + 1; j < nums.length; j++) {

                // Check whether the two numbers add up to target
                if (nums[i] + nums[j] == target) {

                    // Return the indices of the matching pair
                    return new int[]{i, j};
                }
            }
        }

        // Return -1, -1 if no pair is found
        return new int[]{-1, -1};
    }

    public static void main(String[] args) {

        // First example
        int[] nums1 = {1, 2, 3, 4, 6};
        int[] result1 = pairWithTargetSum(nums1, 6);

        // Print the result
        System.out.println(result1[0] + ", " + result1[1]);
    }
}
```

### Output

```text
1, 3
```

### Complexity Analysis

- **Time Complexity:** O(N²) — Two nested loops check all possible pairs.
- **Space Complexity:** O(1) — No extra data structure is used.

---

## Two Pointers Solution (Best for Sorted Arrays)

Since the array is sorted, we can use two pointers:

- `left` starts at the beginning.
- `right` starts at the end.
- Calculate the sum of the two pointed numbers.

**Three possible conditions:**

1. If `sum == target`, return both indices.
2. If `sum < target`, move `left` forward to get a larger sum.
3. If `sum > target`, move `right` backward to get a smaller sum.

### Java Code

```java
public class Main {

    public static int[] pairWithTargetSum(int[] nums, int target) {

        // Initialize the left pointer at the first index
        int left = 0;

        // Initialize the right pointer at the last index
        int right = nums.length - 1;

        // Continue until both pointers meet
        while (left < right) {

            // Calculate the sum of the two pointed numbers
            int currentSum = nums[left] + nums[right];

            // Check whether the current sum equals the target
            if (currentSum == target) {

                // Return the indices of the matching pair
                return new int[]{left, right};
            }

            // If the sum is smaller, we need a larger sum
            else if (currentSum < target) {

                // Move the left pointer one step forward
                left++;
            }

            // If the sum is greater, we need a smaller sum
            else {

                // Move the right pointer one step backward
                right--;
            }
        }

        // Return -1, -1 if no pair is found
        return new int[]{-1, -1};
    }

    public static void main(String[] args) {

        // First example: sorted array
        int[] nums1 = {1, 2, 3, 4, 6};
        int[] result1 = pairWithTargetSum(nums1, 6);

        // Print the first result
        System.out.println(result1[0] + ", " + result1[1]);

        // Second example: sorted array
        int[] nums2 = {2, 5, 9, 11};
        int[] result2 = pairWithTargetSum(nums2, 11);

        // Print the second result
        System.out.println(result2[0] + ", " + result2[1]);
    }
}
```

### Output

```text
1, 3
0, 2
```

### Example Explanation

**Example 1:**

```text
nums = [1, 2, 3, 4, 6]
target = 6
```

- `left = 0`, `right = 4` → 1 + 6 = 7 (too large), move right.
- `left = 0`, `right = 3` → 1 + 4 = 5 (too small), move left.
- `left = 1`, `right = 3` → 2 + 4 = 6 (target found).

**Answer:** `[1, 3]`

### Complexity Analysis

- **Time Complexity:** O(N) — Each pointer moves through the array at most once.
- **Space Complexity:** O(1) — Only two pointers and a few variables are used.

---

## HashMap Solution (Works for Unsorted Arrays)

We can also solve Two Sum using a HashMap.

For every number `X`, calculate the required number:

```text
Y = target - X
```

We perform two steps:

1. Check whether `Y` already exists in the HashMap.
2. If it does not exist, store the current number and its index.

If the required number is found, return its stored index and the current index.

### Java Code

```java
import java.util.HashMap;

public class Main {

    public static int[] pairWithTargetSum(int[] nums, int target) {

        // Create a HashMap to store number and its index
        HashMap<Integer, Integer> map = new HashMap<>();

        // Traverse the array one element at a time
        for (int i = 0; i < nums.length; i++) {

            // Get the current number
            int currentNum = nums[i];

            // Calculate the number needed to reach the target
            int requiredNum = target - currentNum;

            // Check whether the required number exists in the map
            if (map.containsKey(requiredNum)) {

                // Return the stored index and current index
                return new int[]{map.get(requiredNum), i};
            }

            // Store the current number and its index
            map.put(currentNum, i);
        }

        // Return -1, -1 if no pair is found
        return new int[]{-1, -1};
    }

    public static void main(String[] args) {

        // Example 1: sorted array
        int[] nums1 = {1, 2, 3, 4, 6};
        int[] result1 = pairWithTargetSum(nums1, 6);

        // Print the result
        System.out.println(result1[0] + ", " + result1[1]);

        // Example 2: unsorted array
        int[] nums2 = {3, 2, 4};
        int[] result2 = pairWithTargetSum(nums2, 6);

        // Print the result
        System.out.println(result2[0] + ", " + result2[1]);

        // Example 3: duplicate numbers
        int[] nums3 = {3, 3};
        int[] result3 = pairWithTargetSum(nums3, 6);

        // Print the result
        System.out.println(result3[0] + ", " + result3[1]);
    }
}
```

### Output

```text
1, 3
1, 2
0, 1
```

### Complexity Analysis

- **Time Complexity:** O(N) average — HashMap lookup and insertion take O(1) average time per element.
- **Space Complexity:** O(N) — In the worst case, the HashMap stores all N elements.

---

## Comparison of All Approaches

| Approach | Array Requirement | Time Complexity | Space Complexity |
|---|---|---|---|
| Brute Force | Any array | O(N²) | O(1) |
| Two Pointers | Sorted array | O(N) | O(1) |
| HashMap | Any array | O(N) average | O(N) |

---

## Remember

- **Brute Force:** Check every possible pair using two loops.
- **Two Pointers:** Use one pointer at the beginning and another at the end of a sorted array.
- If the sum is too small, move the left pointer forward.
- If the sum is too large, move the right pointer backward.
- **HashMap:** Store previously visited numbers and their indices to find the required complement.
- Two Pointers is efficient when the input is already sorted.
- HashMap is useful when the array is unsorted and the original indices must be returned.
- Do not use the same index twice.



# 2. Remove Duplicates from Sorted Array (Easy)

**LeetCode:** https://leetcode.com/problems/remove-duplicates-from-sorted-array/

> Given a sorted array of numbers, remove all duplicates in-place so that each element appears only once. Return the number of unique elements.

**Important:** We must modify the original array without using extra space. The first `k` elements should contain the unique numbers in sorted order.

---

## Two Pointers Solution

We use two pointers:

- `i` → Iterates through the array and checks each number.
- `nextNonDuplicate` → Keeps track of the position where the next unique number should be placed.

### Approach

1. Start both pointers at index `1`.
2. Compare the current number `nums[i]` with the previous unique number `nums[nextNonDuplicate - 1]`.
3. If they are different:
   - Copy the current number to `nums[nextNonDuplicate]`.
   - Increment `nextNonDuplicate`.
4. Increment `i` to check the next element.
5. Return `nextNonDuplicate`, which represents the number of unique elements.

### Java Code

```java
public class Main {

    public static int removeDuplicates(int[] nums) {

        // Handle an empty array
        if (nums.length == 0) {
            return 0;
        }

        // Pointer to iterate through the array
        int i = 1;

        // Position where the next unique number should be placed
        int nextNonDuplicate = 1;

        // Traverse the array from the second element
        while (i < nums.length) {

            // Compare current number with the previous unique number
            if (nums[nextNonDuplicate - 1] != nums[i]) {

                // Copy the new unique number to its correct position
                nums[nextNonDuplicate] = nums[i];

                // Move the unique-number position forward
                nextNonDuplicate++;
            }

            // Move to the next element
            i++;
        }

        // Return the count of unique elements
        return nextNonDuplicate;
    }

    public static void main(String[] args) {

        // First example
        int[] nums1 = {2, 3, 3, 3, 6, 9, 9};

        // Remove duplicates and get the unique element count
        int k1 = removeDuplicates(nums1);

        // Print the number of unique elements
        System.out.println("Length: " + k1);

        // Print only the first k1 elements
        for (int i = 0; i < k1; i++) {
            System.out.print(nums1[i] + " ");
        }

        System.out.println();

        // Second example
        int[] nums2 = {2, 2, 2, 11};

        // Remove duplicates and get the unique element count
        int k2 = removeDuplicates(nums2);

        // Print the number of unique elements
        System.out.println("Length: " + k2);

        // Print only the first k2 elements
        for (int i = 0; i < k2; i++) {
            System.out.print(nums2[i] + " ");
        }
    }
}
```

### Output

```text
Length: 4
2 3 6 9
Length: 2
2 11
```

---

## Example Explanation

**Example 1:**

```text
Input: nums = [2, 3, 3, 3, 6, 9, 9]
```

Initially:

```text
i = 1
nextNonDuplicate = 1
```

| Current number | Previous unique number | Action |
|---|---|---|
| 3 | 2 | Different → Place 3 |
| 3 | 3 | Same → Skip |
| 3 | 3 | Same → Skip |
| 6 | 3 | Different → Place 6 |
| 9 | 6 | Different → Place 9 |
| 9 | 9 | Same → Skip |

After processing:

```text
Original array: [2, 3, 3, 3, 6, 9, 9]

Modified array: [2, 3, 6, 9, 6, 9, 9]

Unique elements: [2, 3, 6, 9]

Returned length: 4
```

**Note:** Only the first `k` elements matter. Values beyond that position do not need to be removed or changed.

---

## Complexity Analysis

- **Time Complexity:** O(N) — We traverse the array only once.
- **Space Complexity:** O(1) — We modify the original array using only two pointers. No extra data structure is required.

---

## Remember

- This problem uses the **Same Direction Two Pointers** technique.
- The input array must be sorted so duplicates appear next to each other.
- `i` checks every element.
- `nextNonDuplicate` tracks where to place the next unique element.
- Copy an element only when it is different from the previous unique element.
- Return the count of unique elements, not the modified array.
- Only the first `k` elements of the modified array are important.
- No extra array or HashSet is required.




# 3. Remove Element (Easy)

**LeetCode:** https://leetcode.com/problems/remove-element/

> Given an unsorted array of numbers and a target `key`, remove all occurrences of `key` in-place and return the new length of the array.

**Important:** We must modify the original array without using extra space. The first `k` elements should contain all the numbers that are not equal to `key`.

---

## Two Pointers Solution

We use the **Same Direction Two Pointers** technique.

- `i` → Iterates through the entire array.
- `nextElement` → Tracks the position where the next element that is not equal to `key` should be placed.

### Approach

1. Initialize `nextElement = 0`.
2. Traverse the array using `i`.
3. If the current element is not equal to `key`:
   - Copy it to `arr[nextElement]`.
   - Increment `nextElement`.
4. If the current element equals `key`, skip it.
5. Return `nextElement` as the new length.

### Java Code

```java
public class Main {

    public static int removeElement(int[] arr, int key) {

        // Pointer to the position of the next element
        // that is not equal to the key
        int nextElement = 0;

        // Traverse the entire array
        for (int i = 0; i < arr.length; i++) {

            // Check whether the current element is not equal to key
            if (arr[i] != key) {

                // Copy the valid element to the next available position
                arr[nextElement] = arr[i];

                // Move the position pointer forward
                nextElement++;
            }
        }

        // Return the count of elements that are not equal to key
        return nextElement;
    }

    public static void main(String[] args) {

        // First example
        int[] arr1 = {3, 2, 3, 6, 3, 10, 9, 3};

        // Remove all occurrences of 3
        int k1 = removeElement(arr1, 3);

        // Print the new length
        System.out.println("Length: " + k1);

        // Print only the first k1 elements
        for (int i = 0; i < k1; i++) {
            System.out.print(arr1[i] + " ");
        }

        System.out.println();

        // Second example
        int[] arr2 = {2, 11, 2, 2, 1};

        // Remove all occurrences of 2
        int k2 = removeElement(arr2, 2);

        // Print the new length
        System.out.println("Length: " + k2);

        // Print only the first k2 elements
        for (int i = 0; i < k2; i++) {
            System.out.print(arr2[i] + " ");
        }
    }
}
```

### Output

```text
Length: 4
2 6 10 9
Length: 2
11 1
```

---

## Example Explanation

**Example 1:**

```text
Input: arr = [3, 2, 3, 6, 3, 10, 9, 3]
key = 3
```

Initially:

```text
nextElement = 0
```

We traverse the array and copy only elements that are not equal to `3`.

| Current element | Action | Updated valid portion |
|---|---|---|
| 3 | Skip | [] |
| 2 | Place at index 0 | [2] |
| 3 | Skip | [2] |
| 6 | Place at index 1 | [2, 6] |
| 3 | Skip | [2, 6] |
| 10 | Place at index 2 | [2, 6, 10] |
| 9 | Place at index 3 | [2, 6, 10, 9] |
| 3 | Skip | [2, 6, 10, 9] |

Final result:

```text
Original array: [3, 2, 3, 6, 3, 10, 9, 3]

Modified array: [2, 6, 10, 9, 3, 10, 9, 3]

Valid elements: [2, 6, 10, 9]

Returned length: 4
```

**Note:** Only the first `k` elements are important. The remaining positions can contain any values.

---

## Complexity Analysis

- **Time Complexity:** O(N) — We traverse the array only once.
- **Space Complexity:** O(1) — We modify the original array using one position pointer. No extra array or data structure is used.

---

## Remember

- This problem uses the **Same Direction Two Pointers** technique.
- The array does not need to be sorted.
- `i` checks every element.
- `nextElement` tracks where to place the next valid element.
- If `arr[i] != key`, copy the element and increment `nextElement`.
- If `arr[i] == key`, simply skip it.
- Return the count of remaining elements.
- Only the first `k` elements of the modified array matter.
- The solution works in O(N) time and O(1) extra space.




# 4. Squaring a Sorted Array (Easy)

**LeetCode:** https://leetcode.com/problems/squares-of-a-sorted-array/

> Given a sorted array of numbers, return a new array containing the squares of all numbers, also sorted in non-decreasing order.

**Important:** The input array can contain negative numbers. Squaring negative numbers makes them positive, so simply squaring elements from left to right may not produce a sorted array.

---

## 1. Two Pointers Solution

We use the **Opposite Direction Two Pointers** technique.

Since the array is sorted, the largest square will always be at one of the two ends:

- The left pointer may point to a large negative number.
- The right pointer may point to a large positive number.

### Approach

1. Create a new array `squares` of the same length.
2. Initialize `left = 0` and `right = n - 1`.
3. Initialize `highestSquareIndex = n - 1` to fill the result array from right to left.
4. Calculate the squares of the numbers at both pointers.
5. Compare the two squares:
   - If the left square is larger, place it at `highestSquareIndex` and move `left` forward.
   - Otherwise, place the right square and move `right` backward.
6. Decrease `highestSquareIndex` after every placement.
7. Return the sorted squares array.

### Java Code

```java
import java.util.Arrays;

public class Main {

    public static int[] makeSquares(int[] arr) {

        // Get the length of the input array
        int n = arr.length;

        // Create a new array to store the sorted squares
        int[] squares = new int[n];

        // Initialize the left pointer at the beginning
        int left = 0;

        // Initialize the right pointer at the end
        int right = n - 1;

        // Start filling the result array from the last index
        int highestSquareIndex = n - 1;

        // Continue until the two pointers cross
        while (left <= right) {

            // Calculate the square of the left element
            int leftSquare = arr[left] * arr[left];

            // Calculate the square of the right element
            int rightSquare = arr[right] * arr[right];

            // Check whether the left square is larger
            if (leftSquare > rightSquare) {

                // Place the larger square at the current highest index
                squares[highestSquareIndex] = leftSquare;

                // Move the left pointer forward
                left++;
            } else {

                // Place the larger or equal square at the current highest index
                squares[highestSquareIndex] = rightSquare;

                // Move the right pointer backward
                right--;
            }

            // Move to the previous position in the result array
            highestSquareIndex--;
        }

        // Return the array containing sorted squares
        return squares;
    }

    public static void main(String[] args) {

        // First example
        int[] arr1 = {-2, -1, 0, 2, 3};

        // Generate the sorted squares
        int[] result1 = makeSquares(arr1);

        // Print the result
        System.out.println(Arrays.toString(result1));

        // Second example
        int[] arr2 = {-3, -1, 0, 1, 2};

        // Generate the sorted squares
        int[] result2 = makeSquares(arr2);

        // Print the result
        System.out.println(Arrays.toString(result2));
    }
}
```

### Output

```text
[0, 1, 4, 4, 9]
[0, 1, 1, 4, 9]
```

---

## 2. Example Explanation

**Example 1:**

```text
Input: arr = [-2, -1, 0, 2, 3]
```

Initially:

```text
left = 0
right = 4
highestSquareIndex = 4
```

We compare the squares at both ends.

| Left value | Right value | Larger square | Position filled |
|---|---|---|---|
| -2 → 4 | 3 → 9 | 9 | 4 |
| -2 → 4 | 2 → 4 | 4 | 3 |
| -2 → 4 | 0 → 0 | 4 | 2 |
| -1 → 1 | 0 → 0 | 1 | 1 |
| 0 → 0 | 0 → 0 | 0 | 0 |

Final result:

```text
Original array: [-2, -1, 0, 2, 3]

Sorted squares: [0, 1, 4, 4, 9]
```

**Why do we fill from right to left?**

At every step, we find the largest remaining square. Therefore, we place it at the last available position in the result array.

This automatically produces the sorted result without sorting again.

---

## 3. Complexity Analysis

- **Time Complexity:** O(N) — We visit each element only once using two pointers.
- **Space Complexity:** O(N) — We create a new array of size N to store the sorted squares.

---

## 4. Remember

- This problem uses the **Opposite Direction Two Pointers** technique.
- Negative numbers can produce large squares.
- The largest square is always at one of the two ends of the sorted input array.
- Compare the squares at `left` and `right`.
- Place the larger square at the end of the result array.
- Fill the result array from right to left.
- Move the pointer from which the larger square was selected.
- The solution takes O(N) time and O(N) extra space.




## 5. Triplet Sum to Zero (Medium)

[LeetCode – 3Sum](https://leetcode.com/problems/3sum/)

> Given an array of unsorted numbers, find all unique triplets in it that add up to zero.

### Approach: Sorting + Two Pointers

This problem follows the **Two Pointers** pattern and is similar to **Pair with Target Sum**.

The main difference is that we need to find three numbers instead of two, and the input array is not sorted.

We can solve this problem in these steps:

1. First, sort the array so that duplicate numbers are next to each other.
2. Iterate through the array and consider each number as the first number of a triplet (`X`).
3. Find two other numbers (`Y` and `Z`) such that:

   `X + Y + Z = 0`

4. This means we need to find a pair whose sum is equal to `-X`.
5. Use two pointers to find that pair:
   - `start` begins just after `X`.
   - `end` begins at the last index.
6. If the sum is zero, store the triplet and move both pointers.
7. Skip duplicate numbers to make sure every triplet is unique.

### Java Solution

```java
import java.util.*; // Imports utility classes, including Arrays and List.

public class Main { // Defines the Main class.

    public static List<List<Integer>> searchTriplets(int[] arr) { // Finds all unique triplets whose sum is zero.

        Arrays.sort(arr); // Sorts the array so duplicate numbers become adjacent.

        List<List<Integer>> triplets = new ArrayList<>(); // Stores all unique triplets.

        for (int i = 0; i < arr.length; i++) { // Selects each number as the first number of a triplet.

            if (i > 0 && arr[i] == arr[i - 1]) { // Checks whether the current number is a duplicate.
                continue; // Skips duplicate numbers to avoid repeated triplets.
            }

            searchPair(arr, -arr[i], i + 1, triplets); // Searches for two numbers whose sum is the negative of arr[i].
        }

        return triplets; // Returns all unique triplets.
    }

    private static void searchPair(int[] arr, int targetSum, int start, List<List<Integer>> triplets) { // Finds a pair with the required sum.

        int end = arr.length - 1; // Starts the second pointer at the last index.

        while (start < end) { // Continues while the two pointers have not crossed.

            int currentSum = arr[start] + arr[end]; // Calculates the sum of the two pointer values.

            if (currentSum == targetSum) { // Checks whether the pair has the required sum.

                triplets.add(Arrays.asList(-targetSum, arr[start], arr[end])); // Stores the triplet whose total is zero.

                start++; // Moves the left pointer forward.
                end--; // Moves the right pointer backward.

                while (start < end && arr[start] == arr[start - 1]) { // Checks for duplicate values at the left pointer.
                    start++; // Skips duplicate left-side values.
                }

                while (start < end && arr[end] == arr[end + 1]) { // Checks for duplicate values at the right pointer.
                    end--; // Skips duplicate right-side values.
                }

            } else if (currentSum < targetSum) { // Checks whether the current pair sum is too small.

                start++; // Moves left forward to increase the sum.

            } else { // Runs when the current pair sum is too large.

                end--; // Moves right backward to decrease the sum.
            }
        }
    }

    public static void main(String[] args) { // Main method: program execution starts here.

        int[] arr1 = {-3, 0, 1, 2, -1, 1, -2}; // Creates the first unsorted input array.

        System.out.println(searchTriplets(arr1)); // Finds and prints all unique triplets for the first array.

        int[] arr2 = {-5, 2, -1, -2, 3}; // Creates the second unsorted input array.

        System.out.println(searchTriplets(arr2)); // Finds and prints all unique triplets for the second array.
    }
}
```

### Output

```text
[[-3, 1, 2], [-2, 0, 2], [-2, 1, 1], [-1, 0, 1]]
[[-5, 2, 3], [-2, -1, 3]]
```

### Example Explanation

**Example 1:**

Input:

```text
[-3, 0, 1, 2, -1, 1, -2]
```

After sorting:

```text
[-3, -2, -1, 0, 1, 1, 2]
```

We find these unique triplets:

| Triplet | Sum |
|---|---:|
| [-3, 1, 2] | 0 |
| [-2, 0, 2] | 0 |
| [-2, 1, 1] | 0 |
| [-1, 0, 1] | 0 |

Output:

```text
[[-3, 1, 2], [-2, 0, 2], [-2, 1, 1], [-1, 0, 1]]
```

**Example 2:**

Input:

```text
[-5, 2, -1, -2, 3]
```

After sorting:

```text
[-5, -2, -1, 2, 3]
```

The unique triplets are:

- `[-5, 2, 3]` → `-5 + 2 + 3 = 0`
- `[-2, -1, 3]` → `-2 + (-1) + 3 = 0`

Output:

```text
[[-5, 2, 3], [-2, -1, 3]]
```

### Complexity Analysis

**Time Complexity: O(N²)**

- Sorting the array takes `O(N log N)`.
- The outer loop runs `N` times.
- For each iteration, the two-pointer search takes `O(N)`.
- Therefore, total time complexity is:

  `O(N log N + N²) = O(N²)`

**Space Complexity: O(N)**

- The sorting implementation may require additional space.
- The output list is not included in the auxiliary space analysis.
- The triplets stored in the output list require additional space.

### Remember

- Sort the array before applying Two Pointers.
- Fix one number and search for the other two.
- Use `targetSum = -arr[i]` to convert the problem into Pair with Target Sum.
- Move `start` forward when the pair sum is too small.
- Move `end` backward when the pair sum is too large.
- Skip duplicates at all three positions to avoid repeated triplets.
- The overall time complexity is **O(N²)**.




## 6. Triplet Sum Close to Target (Medium)

[LeetCode – 3Sum Closest](https://leetcode.com/problems/3sum-closest/)

> Given an array of unsorted numbers and a `targetSum`, find a triplet whose sum is as close to the target as possible. Return the sum of that triplet. If multiple triplets have the same closest difference, return the smaller sum.

### Approach: Sorting + Two Pointers

This problem is similar to **Triplet Sum to Zero**.

Instead of finding triplets whose sum is exactly zero, we need to find a triplet whose sum is closest to the given `targetSum`.

We can solve this problem in these steps:

1. First, sort the array.
2. Initialize `closestSum` with the sum of the first three elements.
3. Iterate through the array, fixing one number at a time.
4. Use two pointers:
   - `start = i + 1`
   - `end = arr.length - 1`
5. Calculate the current triplet sum.
6. Update `closestSum` if the current sum is closer to the target.
7. If two sums have the same difference, choose the smaller sum.
8. If the current sum is smaller than the target, move `start` forward to increase the sum.
9. If the current sum is larger than the target, move `end` backward to decrease the sum.
10. If the exact target is found, return it immediately.

### Java Solution

```java
import java.util.*; // Imports utility classes, including Arrays.

public class Main { // Defines the Main class.

    public static int tripletSumCloseToTarget(int[] arr, int targetSum) { // Finds the triplet sum closest to the target.

        if (arr.length < 3) { // Checks whether the array contains fewer than three elements.
            throw new IllegalArgumentException("Array must contain at least three elements."); // Reports invalid input.
        }

        Arrays.sort(arr); // Sorts the array so the two-pointer technique can be used.

        int closestSum = arr[0] + arr[1] + arr[2]; // Initializes the closest sum using the first three elements.

        for (int i = 0; i < arr.length - 2; i++) { // Fixes one number and searches for the other two.

            int start = i + 1; // Initializes the left pointer after the fixed number.

            int end = arr.length - 1; // Initializes the right pointer at the last index.

            while (start < end) { // Continues while the two pointers have not crossed.

                int currentSum = arr[i] + arr[start] + arr[end]; // Calculates the sum of the current triplet.

                int currentDifference = Math.abs(targetSum - currentSum); // Calculates the absolute difference from the target.

                int closestDifference = Math.abs(targetSum - closestSum); // Calculates the current best absolute difference.

                if (currentDifference < closestDifference) { // Checks whether the current triplet is closer to the target.

                    closestSum = currentSum; // Updates the closest sum.

                } else if (currentDifference == closestDifference && currentSum < closestSum) { // Checks whether both are equally close but the current sum is smaller.

                    closestSum = currentSum; // Chooses the smaller sum as required by the tie-break rule.
                }

                if (currentSum == targetSum) { // Checks whether an exact target sum has been found.

                    return currentSum; // Returns immediately because no sum can be closer.
                }

                if (currentSum < targetSum) { // Checks whether the current sum is smaller than the target.

                    start++; // Moves the left pointer forward to increase the sum.

                } else { // Runs when the current sum is greater than the target.

                    end--; // Moves the right pointer backward to decrease the sum.
                }
            }
        }

        return closestSum; // Returns the closest triplet sum found.
    }

    public static void main(String[] args) { // Main method: program execution starts here.

        int[] arr1 = {-2, 0, 1, 2}; // Creates the first input array.

        System.out.println(tripletSumCloseToTarget(arr1, 2)); // Finds and prints the closest sum to target 2.

        int[] arr2 = {-3, -1, 1, 2}; // Creates the second input array.

        System.out.println(tripletSumCloseToTarget(arr2, 1)); // Finds and prints the closest sum to target 1.

        int[] arr3 = {1, 0, 1, 1}; // Creates the third input array.

        System.out.println(tripletSumCloseToTarget(arr3, 100)); // Finds and prints the closest sum to target 100.

        int[] arr4 = {-1, 2, 1, -4}; // Creates the fourth input array.

        System.out.println(tripletSumCloseToTarget(arr4, 1)); // Finds and prints the closest sum to target 1.
    }
}
```

### Output

```text
1
0
3
2
```

### Example Explanation

**Example 1:**

Input:

```text
arr = [-2, 0, 1, 2]
targetSum = 2
```

Possible triplets:

| Triplet | Sum | Difference from target |
|---|---:|---:|
| [-2, 0, 2] | 0 | 2 |
| [-2, 1, 2] | 1 | 1 |
| [0, 1, 2] | 3 | 1 |

Both `1` and `3` are equally close to target `2`.

Since we must return the smaller sum, the answer is:

```text
1
```

**Example 2:**

Input:

```text
arr = [-3, -1, 1, 2]
targetSum = 1
```

The closest triplet is:

```text
[-3, 1, 2]
```

Its sum is:

```text
-3 + 1 + 2 = 0
```

Output:

```text
0
```

**Example 3:**

Input:

```text
arr = [1, 0, 1, 1]
targetSum = 100
```

After sorting:

```text
[0, 1, 1, 1]
```

The largest possible triplet sum is:

```text
1 + 1 + 1 = 3
```

Output:

```text
3
```

**Example 4:**

Input:

```text
arr = [-1, 2, 1, -4]
targetSum = 1
```

After sorting:

```text
[-4, -1, 1, 2]
```

The closest triplet is:

```text
[-1, 1, 2]
```

Its sum is:

```text
-1 + 1 + 2 = 2
```

Output:

```text
2
```

### Complexity Analysis

**Time Complexity: O(N²)**

- Sorting the array takes `O(N log N)`.
- The outer loop runs approximately `N` times.
- For each iteration, the two-pointer search takes `O(N)`.
- Therefore, total time complexity is:

  `O(N log N + N²) = O(N²)`

**Space Complexity: O(N)**

- Sorting may require additional space depending on the sorting implementation.
- The algorithm itself uses only a constant amount of extra space.
- No additional data structure is required.

### Remember

- Sort the array before using Two Pointers.
- Fix one number and search for the other two.
- Track the closest triplet sum instead of searching only for an exact sum.
- Use `Math.abs()` to compare differences.
- If two sums are equally close, choose the smaller sum.
- Move `start` forward when the sum is too small.
- Move `end` backward when the sum is too large.
- Return immediately when an exact target sum is found.
- Overall time complexity is **O(N²)**.



## 7. Triplets with Smaller Sum (Medium)

[LeetCode – 3Sum Smaller](https://leetcode.com/problems/3sum-smaller/)

> Given an array of unsorted numbers and a target sum, count all triplets whose sum is smaller than the target. The three numbers must come from three different indices.

### Approach: Sorting + Two Pointers

This problem is similar to **Triplet Sum to Zero**.

The difference is that instead of finding triplets whose sum equals zero, we need to find triplets whose sum is smaller than the given target.

We can solve this problem in these steps:

1. First, sort the array.
2. Iterate through the array and select one number as the first number of the triplet.
3. Calculate the remaining target:

   `targetSum = target - arr[i]`

4. Use two pointers:
   - `start = i + 1`
   - `end = arr.length - 1`
5. Calculate the sum of the two pointer values.
6. If `arr[start] + arr[end] < targetSum`, then every number between `start` and `end` can also form a valid pair with `arr[start]`.
7. Therefore, add `end - start` to the count and move `start` forward.
8. Otherwise, move `end` backward to find a smaller pair sum.

### Java Solution 1: Count All Valid Triplets

```java
import java.util.*; // Imports utility classes, including Arrays.

public class Main { // Defines the Main class.

    public static int tripletWithSmallerSum(int[] arr, int target) { // Counts triplets whose sum is smaller than the target.

        Arrays.sort(arr); // Sorts the array in ascending order.

        int count = 0; // Stores the total number of valid triplets.

        for (int i = 0; i < arr.length - 2; i++) { // Selects each number as the first number of a triplet.

            count += searchPair(arr, target - arr[i], i); // Counts valid pairs for the current first number.
        }

        return count; // Returns the total number of valid triplets.
    }

    private static int searchPair(int[] arr, int targetSum, int first) { // Counts pairs whose sum is smaller than targetSum.

        int count = 0; // Stores the number of valid pairs for the fixed first number.

        int start = first + 1; // Initializes the left pointer after the first number.

        int end = arr.length - 1; // Initializes the right pointer at the last index.

        while (start < end) { // Continues while the two pointers have not crossed.

            if (arr[start] + arr[end] < targetSum) { // Checks whether the current pair creates a valid triplet.

                count += end - start; // Counts all pairs using arr[start] and any element from start+1 through end.

                start++; // Moves the left pointer forward to search for more valid pairs.

            } else { // Runs when the current pair sum is greater than or equal to targetSum.

                end--; // Moves the right pointer backward to find a smaller pair sum.
            }
        }

        return count; // Returns the number of valid pairs for this first number.
    }

    public static void main(String[] args) { // Main method: program execution starts here.

        int[] arr1 = {-1, 0, 2, 3}; // Creates the first input array.

        System.out.println(tripletWithSmallerSum(arr1, 3)); // Counts triplets whose sum is smaller than 3.

        int[] arr2 = {-1, 4, 2, 1, 3}; // Creates the second input array.

        System.out.println(tripletWithSmallerSum(arr2, 5)); // Counts triplets whose sum is smaller than 5.

        int[] arr3 = {-2, 0, 1, 3}; // Creates the third input array.

        System.out.println(tripletWithSmallerSum(arr3, 2)); // Counts triplets whose sum is smaller than 2.

        int[] arr4 = {}; // Creates an empty array.

        System.out.println(tripletWithSmallerSum(arr4, 0)); // Prints zero because there are not enough elements.

        int[] arr5 = {0}; // Creates an array containing only one element.

        System.out.println(tripletWithSmallerSum(arr5, 0)); // Prints zero because a triplet cannot be formed.
    }
}
```

### Output

```text
2
4
2
0
0
```

### Example Explanation

**Example 1:**

Input:

```text
arr = [-1, 0, 2, 3]
target = 3
```

After sorting:

```text
[-1, 0, 2, 3]
```

Valid triplets:

- `[-1, 0, 2]` → Sum = 1
- `[-1, 0, 3]` → Sum = 2

Both sums are smaller than 3.

Output:

```text
2
```

**Example 2:**

Input:

```text
arr = [-1, 4, 2, 1, 3]
target = 5
```

After sorting:

```text
[-1, 1, 2, 3, 4]
```

Valid triplets:

- `[-1, 1, 2]` → Sum = 2
- `[-1, 1, 3]` → Sum = 3
- `[-1, 1, 4]` → Sum = 4
- `[-1, 2, 3]` → Sum = 4

Output:

```text
4
```

**Example 3:**

Input:

```text
arr = [-2, 0, 1, 3]
target = 2
```

Valid triplets:

- `[-2, 0, 1]` → Sum = -1
- `[-2, 0, 3]` → Sum = 1

Output:

```text
2
```

### Complexity Analysis: Counting Triplets

**Time Complexity: O(N²)**

- Sorting takes `O(N log N)`.
- The outer loop runs `N` times.
- For each iteration, the two-pointer search takes `O(N)`.
- Therefore:

  `O(N log N + N²) = O(N²)`

**Space Complexity: O(N)**

- Sorting may require additional space depending on the sorting implementation.
- The algorithm itself uses only constant extra space.
- No additional collection is needed.

---

### Approach 2: Return the List of All Valid Triplets

Instead of returning only the count, we can store every valid triplet in a list.

The main difference is:

- When a valid pair is found, we know that every element between `start + 1` and `end` can form a valid triplet with `arr[first]` and `arr[start]`.
- Therefore, we use another loop to add all these triplets to the result list.

### Java Solution 2: Return All Valid Triplets

```java
import java.util.*; // Imports utility classes, including Arrays and List.

public class Main { // Defines the Main class.

    public static List<List<Integer>> tripletWithSmallerSum(int[] arr, int target) { // Returns all triplets whose sum is smaller than target.

        Arrays.sort(arr); // Sorts the array in ascending order.

        List<List<Integer>> triplets = new ArrayList<>(); // Creates a list to store all valid triplets.

        for (int i = 0; i < arr.length - 2; i++) { // Selects each number as the first number of a triplet.

            searchPair(arr, target - arr[i], i, triplets); // Finds and stores valid pairs for the current first number.
        }

        return triplets; // Returns the list containing all valid triplets.
    }

    private static void searchPair(int[] arr, int targetSum, int first, List<List<Integer>> triplets) { // Finds valid pairs and stores their triplets.

        int start = first + 1; // Initializes the left pointer after the first number.

        int end = arr.length - 1; // Initializes the right pointer at the last index.

        while (start < end) { // Continues while the two pointers have not crossed.

            if (arr[start] + arr[end] < targetSum) { // Checks whether the current pair creates a valid triplet.

                for (int i = end; i > start; i--) { // Visits every possible third element between start and end.

                    triplets.add(Arrays.asList(arr[first], arr[start], arr[i])); // Stores one valid triplet in the result list.
                }

                start++; // Moves the left pointer forward to find more valid triplets.

            } else { // Runs when the current pair sum is greater than or equal to targetSum.

                end--; // Moves the right pointer backward to find a smaller pair sum.
            }
        }
    }

    public static void main(String[] args) { // Main method: program execution starts here.

        int[] arr1 = {-1, 0, 2, 3}; // Creates the first input array.

        System.out.println(tripletWithSmallerSum(arr1, 3)); // Prints all valid triplets for target 3.

        int[] arr2 = {-1, 4, 2, 1, 3}; // Creates the second input array.

        System.out.println(tripletWithSmallerSum(arr2, 5)); // Prints all valid triplets for target 5.
    }
}
```

### Output

```text
[[-1, 0, 3], [-1, 0, 2]]
[[-1, 1, 4], [-1, 1, 3], [-1, 1, 2], [-1, 2, 3]]
```

**Note:** The order of triplets may differ from the order shown in the problem statement. The returned triplets are still valid.

### Example Explanation

Input:

```text
arr = [-1, 0, 2, 3]
target = 3
```

After sorting:

```text
[-1, 0, 2, 3]
```

Fix the first number:

```text
first = -1
```

The remaining target is:

```text
targetSum = 3 - (-1) = 4
```

Now:

```text
arr[start] = 0
arr[end] = 3
```

Since:

```text
0 + 3 < 4
```

Every number from `start + 1` through `end` can form a valid pair with `0`.

Therefore, we store:

```text
[-1, 0, 3]
[-1, 0, 2]
```

Output:

```text
[[-1, 0, 3], [-1, 0, 2]]
```

### Complexity Analysis: Returning Triplets

**Time Complexity: O(N³)**

- Sorting takes `O(N log N)`.
- The outer loop runs `O(N)` times.
- The two-pointer loop takes `O(N)` iterations.
- The inner loop can take another `O(N)` iterations when many triplets are valid.
- Therefore:

  `O(N log N + N³) = O(N³)`

**Space Complexity: O(N + K)**

- Sorting may require `O(N)` additional space depending on the sorting implementation.
- The result list stores `K` triplets.
- Each triplet contains three numbers, so output space is `O(K)`.

Here, `K` is the total number of valid triplets and can be `O(N³)`.

### Remember

- Sort the array before applying Two Pointers.
- Fix one number and search for the other two.
- Calculate the remaining target using `target - arr[first]`.
- If the pair sum is smaller than the remaining target, add `end - start` to the count.
- This works because every element between `start` and `end` forms a valid pair with `arr[start]`.
- To return all triplets, use an additional loop to store each valid combination.
- Counting triplets takes **O(N²)** time.
- Returning all triplets takes **O(N³)** time in the worst case.
- The three indices are different because the two pointers always start after the fixed index and remain distinct.




## 8. Subarrays with Product Less than a Target (Medium)

[LeetCode – Subarray Product Less Than K](https://leetcode.com/problems/subarray-product-less-than-k/)

> Given an array of positive numbers and a target, find all contiguous subarrays whose product is less than the target.

### Approach: Sliding Window + Two Pointers

This problem follows both the **Sliding Window** and **Two Pointers** patterns.

We need to find all contiguous subarrays whose product is smaller than the given target.

We can solve this problem in these steps:

1. Initialize `start = 0` and `product = 1`.
2. Use the `end` pointer to expand the window by including one element at a time.
3. Multiply the current product by `arr[end]`.
4. If the product becomes greater than or equal to the target, shrink the window from the left.
5. Keep moving `start` forward and divide the product by the outgoing element until the product becomes smaller than the target.
6. Now every subarray ending at `end` and starting between `start` and `end` has a product smaller than the target.
7. Generate these subarrays and add them to the result list.

**Important observation:**

Because all array elements are positive, removing an element from the left cannot increase the product.

For every valid window, we can generate all valid subarrays ending at the current `end` index.

### Java Solution

```java
import java.util.*; // Imports utility classes, including List and ArrayList.

public class Main { // Defines the Main class.

    public static List<List<Integer>> findSubarrays(int[] arr, int target) { // Finds all contiguous subarrays with product smaller than target.

        List<List<Integer>> result = new ArrayList<>(); // Stores all valid subarrays.

        if (target <= 1) { // Checks whether the target is 1 or smaller.
            return result; // Returns an empty list because all array elements are positive integers.
        }

        int product = 1; // Stores the product of the current sliding window.

        int start = 0; // Initializes the starting index of the sliding window.

        for (int end = 0; end < arr.length; end++) { // Expands the window by moving the end pointer.

            product *= arr[end]; // Includes the current element in the window product.

            while (product >= target && start <= end) { // Shrinks the window while its product is not smaller than target.

                product /= arr[start]; // Removes the leftmost element from the current product.

                start++; // Moves the start pointer forward.
            }

            List<Integer> tempList = new ArrayList<>(); // Temporarily stores each subarray ending at the current end index.

            for (int i = end; i >= start; i--) { // Moves backward from end to start to generate valid subarrays.

                tempList.add(0, arr[i]); // Adds the current element at the beginning to maintain original order.

                result.add(new ArrayList<>(tempList)); // Adds a separate copy of the current subarray to the result.
            }
        }

        return result; // Returns all valid contiguous subarrays.
    }

    public static void main(String[] args) { // Main method: program execution starts here.

        int[] arr1 = {2, 5, 3, 10}; // Creates the first input array.

        System.out.println(findSubarrays(arr1, 30)); // Finds subarrays whose product is smaller than 30.

        int[] arr2 = {8, 2, 6, 5}; // Creates the second input array.

        System.out.println(findSubarrays(arr2, 50)); // Finds subarrays whose product is smaller than 50.

        int[] arr3 = {10, 5, 2, 6}; // Creates the third input array.

        System.out.println(findSubarrays(arr3, 100)); // Finds subarrays whose product is smaller than 100.
    }
}
```

### Output

```text
[[2], [5], [2, 5], [3], [5, 3], [10]]
[[8], [2], [8, 2], [6], [2, 6], [5], [6, 5]]
[[10], [5], [10, 5], [2], [5, 2], [6], [2, 6], [5, 2, 6]]
```

### Example Explanation

**Example 1:**

Input:

```text
arr = [2, 5, 3, 10]
target = 30
```

Valid subarrays:

| Subarray | Product |
|---|---:|
| [2] | 2 |
| [5] | 5 |
| [2, 5] | 10 |
| [3] | 3 |
| [5, 3] | 15 |
| [10] | 10 |

All products are smaller than 30.

Output:

```text
[[2], [5], [2, 5], [3], [5, 3], [10]]
```

**Example 2:**

Input:

```text
arr = [8, 2, 6, 5]
target = 50
```

Valid subarrays:

- `[8]` → Product = 8
- `[2]` → Product = 2
- `[8, 2]` → Product = 16
- `[6]` → Product = 6
- `[2, 6]` → Product = 12
- `[5]` → Product = 5
- `[6, 5]` → Product = 30

Output:

```text
[[8], [2], [8, 2], [6], [2, 6], [5], [6, 5]]
```

**Example 3:**

Input:

```text
arr = [10, 5, 2, 6]
target = 100
```

Valid subarrays:

```text
[10]
[5]
[10, 5]
[2]
[5, 2]
[6]
[2, 6]
[5, 2, 6]
```

Output:

```text
[[10], [5], [10, 5], [2], [5, 2], [6], [2, 6], [5, 2, 6]]
```

### Complexity Analysis

**Time Complexity: O(N³)**

- The outer `for` loop runs `N` times.
- The sliding window expands and shrinks in total `O(N)` time.
- For each position, generating subarrays can take up to `O(N)` iterations.
- Copying each generated subarray can take up to `O(N)` time.
- Therefore, generating and copying all subarrays takes up to `O(N³)` time in the worst case.

**Space Complexity: O(N³)**

- The result list stores all valid subarrays.
- In the worst case, there can be `O(N²)` subarrays.
- Each subarray can contain up to `O(N)` elements.
- Therefore, the output can require `O(N³)` space.
- The temporary list requires `O(N)` space.
- Ignoring the output list, auxiliary space is `O(N)`.

### Remember

- This problem combines Sliding Window and Two Pointers.
- The array must contain positive numbers for this sliding-window approach.
- Expand the window using `end`.
- Shrink the window using `start` whenever `product >= target`.
- Every subarray ending at `end` and starting from `start` through `end` is valid.
- Use a new copy of the temporary list when adding each subarray to the result.
- Time complexity is **O(N³)** when returning all subarrays.
- Auxiliary space is **O(N)**, excluding the output list.



## 9. Dutch National Flag Problem (Medium)

[LeetCode – Sort Colors](https://leetcode.com/problems/sort-colors/)

> Given an array containing `0`s, `1`s, and `2`s, sort the array in-place. We cannot count the numbers and recreate the array.

### Approach: Three Pointers

The Dutch National Flag problem is based on the three colors of the Netherlands flag: red, white, and blue.

Since our array contains three different numbers (`0`, `1`, and `2`), we can solve this problem using three pointers.

We use:

- `low`: Points to the position where the next `0` should be placed.
- `high`: Points to the position where the next `2` should be placed.
- `i`: Scans the array from left to right.

We maintain these conditions:

- All elements before `low` are `0`.
- All elements from `low` to `i - 1` are `1`.
- All elements after `high` are `2`.
- Elements from `i` to `high` are not processed yet.

### Algorithm

1. Initialize `low = 0`, `high = arr.length - 1`, and `i = 0`.
2. Continue while `i <= high`.
3. If `arr[i] == 0`:
   - Swap `arr[i]` with `arr[low]`.
   - Increment both `low` and `i`.
4. If `arr[i] == 1`:
   - Increment `i` because `1` is already in the correct middle section.
5. If `arr[i] == 2`:
   - Swap `arr[i]` with `arr[high]`.
   - Decrement `high`.
   - Do not increment `i`, because the swapped-in element has not been checked yet.
6. Return the sorted array.

### Java Solution

```java
import java.util.*; // Imports utility classes, including Arrays.

public class Main { // Defines the Main class.

    public static int[] dutchFlagSort(int[] arr) { // Sorts an array containing only 0, 1, and 2.

        int low = 0; // Points to the position where the next 0 should be placed.

        int high = arr.length - 1; // Points to the position where the next 2 should be placed.

        int i = 0; // Scans the array from left to right.

        while (i <= high) { // Continues until all elements have been processed.

            if (arr[i] == 0) { // Checks whether the current element is 0.

                int temp = arr[i]; // Temporarily stores the current element.

                arr[i] = arr[low]; // Moves the element at low to the current position.

                arr[low] = temp; // Places 0 at the low position.

                low++; // Moves low forward because the 0 is now in its correct position.

                i++; // Moves i forward because the current position is processed.

            } else if (arr[i] == 1) { // Checks whether the current element is 1.

                i++; // Leaves 1 in the middle section and moves to the next element.

            } else { // Runs when the current element is 2.

                int temp = arr[i]; // Temporarily stores the current element.

                arr[i] = arr[high]; // Moves the element at high to the current position.

                arr[high] = temp; // Places 2 at the high position.

                high--; // Moves high backward because 2 is now in its correct position.

                // Do not increment i here because the swapped-in element must be checked.
            }
        }

        return arr; // Returns the sorted array.
    }

    public static void main(String[] args) { // Main method: program execution starts here.

        int[] arr1 = {1, 0, 2, 1, 0}; // Creates the first input array.

        System.out.println(Arrays.toString(dutchFlagSort(arr1))); // Sorts and prints the first array.

        int[] arr2 = {2, 2, 0, 1, 2, 0}; // Creates the second input array.

        System.out.println(Arrays.toString(dutchFlagSort(arr2))); // Sorts and prints the second array.
    }
}
```

### Output

```text
[0, 0, 1, 1, 2]
[0, 0, 1, 2, 2, 2]
```

### Example Explanation

**Example 1:**

Input:

```text
[1, 0, 2, 1, 0]
```

Initially:

```text
low = 0
i = 0
high = 4
```

We process the array:

| Current element | Operation | Array |
|---|---|---|
| 1 | Move `i` forward | [1, 0, 2, 1, 0] |
| 0 | Swap with `low` | [0, 1, 2, 1, 0] |
| 2 | Swap with `high` | [0, 1, 0, 1, 2] |
| 0 | Swap with `low` | [0, 0, 1, 1, 2] |
| 1 | Move `i` forward | [0, 0, 1, 1, 2] |

Final output:

```text
[0, 0, 1, 1, 2]
```

**Example 2:**

Input:

```text
[2, 2, 0, 1, 2, 0]
```

After applying the Dutch National Flag algorithm:

```text
[0, 0, 1, 2, 2, 2]
```

### Complexity Analysis

**Time Complexity: O(N)**

- The `while` loop processes each element.
- Every iteration moves at least one pointer forward or backward.
- Each element is processed at most a constant number of times.
- Therefore, the overall time complexity is `O(N)`.

**Space Complexity: O(1)**

- Sorting is performed directly inside the original array.
- Only three pointers and one temporary variable are used.
- No additional array or collection is created.

### Remember

- Use three pointers: `low`, `high`, and `i`.
- Move all `0`s to the beginning.
- Keep all `1`s in the middle.
- Move all `2`s to the end.
- For `0`, swap with `low` and increment both `low` and `i`.
- For `1`, increment only `i`.
- For `2`, swap with `high` and decrement only `high`.
- **Important:** Do not increment `i` after swapping a `2`, because the incoming element still needs to be checked.
- The algorithm sorts the array in one pass.
- Time Complexity: **O(N)**.
- Space Complexity: **O(1)**.




## 10. Quadruple Sum to Target (Medium)

[LeetCode – 4Sum](https://leetcode.com/problems/4sum/)

> Given an array of unsorted numbers and a `targetSum`, find all unique quadruplets whose sum is equal to the target.

### Approach: Sorting + Two Pointers

This problem is similar to **Triplet Sum to Zero**, but instead of finding three numbers, we need to find four numbers whose sum equals the target.

We can solve this problem in these steps:

1. First, sort the array so that duplicate numbers become adjacent.
2. Use the first loop to select the first number (`arr[i]`).
3. Use the second loop to select the second number (`arr[j]`).
4. Use two pointers to find the remaining two numbers:
   - `start = j + 1`
   - `end = arr.length - 1`
5. Calculate the sum of all four numbers.
6. If the sum equals the target, store the quadruplet and move both pointers.
7. Skip duplicate values at all four positions to avoid repeated quadruplets.
8. If the sum is smaller than the target, move `start` forward.
9. If the sum is greater than the target, move `end` backward.

### Java Solution

```java
import java.util.*; // Imports utility classes, including Arrays and List.

public class Main { // Defines the Main class.

    public static List<List<Integer>> searchQuads(int[] arr, int target) { // Finds all unique quadruplets with the target sum.

        Arrays.sort(arr); // Sorts the array in ascending order.

        List<List<Integer>> quads = new ArrayList<>(); // Stores all unique quadruplets.

        for (int i = 0; i < arr.length - 3; i++) { // Selects the first number of each quadruplet.

            if (i > 0 && arr[i] == arr[i - 1]) { // Checks whether the first number is a duplicate.
                continue; // Skips duplicate first numbers.
            }

            for (int j = i + 1; j < arr.length - 2; j++) { // Selects the second number of each quadruplet.

                if (j > i + 1 && arr[j] == arr[j - 1]) { // Checks whether the second number is a duplicate.
                    continue; // Skips duplicate second numbers.
                }

                searchPairs(arr, target, i, j, quads); // Searches for the remaining two numbers using Two Pointers.
            }
        }

        return quads; // Returns all unique quadruplets.
    }

    private static void searchPairs(int[] arr, int targetSum, int first, int second, List<List<Integer>> quads) { // Finds the last two numbers.

        int start = second + 1; // Initializes the left pointer after the second fixed number.

        int end = arr.length - 1; // Initializes the right pointer at the last index.

        while (start < end) { // Continues while the two pointers have not crossed.

            int sum = arr[first] + arr[second] + arr[start] + arr[end]; // Calculates the sum of all four numbers.

            if (sum == targetSum) { // Checks whether the quadruplet sum equals the target.

                quads.add(Arrays.asList(arr[first], arr[second], arr[start], arr[end])); // Stores the valid quadruplet.

                start++; // Moves the left pointer forward.

                end--; // Moves the right pointer backward.

                while (start < end && arr[start] == arr[start - 1]) { // Checks for duplicate values at the left pointer.
                    start++; // Skips duplicate left-side values.
                }

                while (start < end && arr[end] == arr[end + 1]) { // Checks for duplicate values at the right pointer.
                    end--; // Skips duplicate right-side values.
                }

            } else if (sum < targetSum) { // Checks whether the current sum is smaller than the target.

                start++; // Moves the left pointer forward to increase the sum.

            } else { // Runs when the current sum is greater than the target.

                end--; // Moves the right pointer backward to decrease the sum.
            }
        }
    }

    public static void main(String[] args) { // Main method: program execution starts here.

        int[] arr1 = {4, 1, 2, -1, 1, -3}; // Creates the first input array.

        System.out.println(searchQuads(arr1, 1)); // Finds and prints quadruplets whose sum equals 1.

        int[] arr2 = {2, 0, -1, 1, -2, 2}; // Creates the second input array.

        System.out.println(searchQuads(arr2, 2)); // Finds and prints quadruplets whose sum equals 2.
    }
}
```

### Output

```text
[[-3, -1, 1, 4], [-3, 1, 1, 2]]
[[-2, 0, 2, 2], [-1, 0, 1, 2]]
```

### Example Explanation

**Example 1:**

Input:

```text
arr = [4, 1, 2, -1, 1, -3]
target = 1
```

After sorting:

```text
[-3, -1, 1, 1, 2, 4]
```

Valid quadruplets:

| Quadruplet | Sum |
|---|---:|
| [-3, -1, 1, 4] | 1 |
| [-3, 1, 1, 2] | 1 |

Output:

```text
[[-3, -1, 1, 4], [-3, 1, 1, 2]]
```

**Example 2:**

Input:

```text
arr = [2, 0, -1, 1, -2, 2]
target = 2
```

After sorting:

```text
[-2, -1, 0, 1, 2, 2]
```

Valid quadruplets:

- `[-2, 0, 2, 2]` → Sum = 2
- `[-1, 0, 1, 2]` → Sum = 2

Output:

```text
[[-2, 0, 2, 2], [-1, 0, 1, 2]]
```

### Complexity Analysis

**Time Complexity: O(N³)**

- Sorting the array takes `O(N log N)`.
- The first loop runs approximately `N` times.
- The second loop runs approximately `N` times.
- For each pair of fixed numbers, the two-pointer search takes `O(N)`.
- Therefore, total time complexity is:

  `O(N log N + N³) = O(N³)`

**Space Complexity: O(N)**

- Sorting may require additional space depending on the sorting implementation.
- The algorithm uses only a constant amount of extra space apart from sorting.
- The output list is not included in this auxiliary space calculation.

### Remember

- Sort the array before using Two Pointers.
- Use two loops to fix the first two numbers.
- Use two pointers to find the remaining two numbers.
- Skip duplicate values at the first and second positions.
- After finding a valid quadruplet, move both pointers.
- Skip duplicate values at the `start` and `end` positions.
- Move `start` forward when the sum is too small.
- Move `end` backward when the sum is too large.
- Time Complexity: **O(N³)**.
- Auxiliary Space: **O(N)** for sorting, excluding the output list.




## 11. Comparing Strings containing Backspaces (Medium)

[LeetCode: Backspace String Compare](https://leetcode.com/problems/backspace-string-compare/)

### Problem Statement

Given two strings containing backspaces (identified by the character `#`), check if the two strings are equal after applying all backspaces.

A backspace (`#`) removes the character immediately before it. If there is no character before it, the backspace is ignored.

### Approach: Two Pointers (Moving from Right to Left)

We can compare both strings efficiently without creating new strings.

We use two pointers:
- `pointerOne` points to the last character of the first string.
- `pointerTwo` points to the last character of the second string.

We move from right to left because a backspace removes the character before it.

To find the next valid character:
1. If we find `#`, increase the backspace count.
2. If we find a normal character while the backspace count is greater than zero, skip that character and decrease the count.
3. Otherwise, we have found a valid character to compare.

We repeat this process for both strings.

### Algorithm

1. Initialize two pointers at the last positions of both strings.
2. Use a helper method `getNextChar()` to find the next valid character in each string.
3. If both pointers go below zero, both strings are equal.
4. If only one pointer goes below zero, the strings are different.
5. If the characters are different, return `false`.
6. If they are equal, move both pointers one position to the left.
7. Continue until the strings are completely compared.

### Java Solution

```java
public class Main {

    // This method finds the next valid character after applying backspaces
    public static int getNextChar(String str, int index) {

        // Count how many characters must be skipped because of backspaces
        int backspaceCount = 0;

        // Move from right to left through the string
        while (index >= 0) {

            // If the current character is '#', we found a backspace
            if (str.charAt(index) == '#') {

                // Increase the number of characters that must be skipped
                backspaceCount++;

            } else if (backspaceCount > 0) {

                // Skip this normal character because a backspace removes it
                backspaceCount--;

            } else {

                // Found a valid character that should not be removed
                break;
            }

            // Move to the previous character
            index--;
        }

        // Return the index of the next valid character
        // It returns -1 if no valid character remains
        return index;
    }

    // This method checks whether two strings are equal after backspaces
    public static boolean backspaceCompare(String str1, String str2) {

        // Pointer for the last character of the first string
        int pointerOne = str1.length() - 1;

        // Pointer for the last character of the second string
        int pointerTwo = str2.length() - 1;

        // Continue while at least one pointer has characters remaining
        while (pointerOne >= 0 || pointerTwo >= 0) {

            // Find the next valid character in the first string
            int i = getNextChar(str1, pointerOne);

            // Find the next valid character in the second string
            int j = getNextChar(str2, pointerTwo);

            // If both strings have no valid characters left, they are equal
            if (i < 0 && j < 0) {
                return true;
            }

            // If only one string has a valid character left, they are different
            if (i < 0 || j < 0) {
                return false;
            }

            // Compare the two valid characters
            if (str1.charAt(i) != str2.charAt(j)) {
                return false;
            }

            // Move the first pointer before its compared character
            pointerOne = i - 1;

            // Move the second pointer before its compared character
            pointerTwo = j - 1;
        }

        // If all characters matched, the strings are equal
        return true;
    }

    public static void main(String[] args) {

        // Example 1
        System.out.println(backspaceCompare("xy#z", "xzz#")); 
        // Output: true

        // Example 2
        System.out.println(backspaceCompare("xy#z", "xyz#")); 
        // Output: false

        // Example 3
        System.out.println(backspaceCompare("xp#", "xyz##")); 
        // Output: true

        // Example 4
        System.out.println(backspaceCompare("xywrrmp", "xywrrmu#p")); 
        // Output: true
    }
}
```

### Output

```text
true
false
true
true
```

### Example Explanation

**Example 1:**

```java
str1 = "xy#z"
str2 = "xzz#"
```

After applying backspaces:

- `xy#z` becomes `xz` because `#` removes `y`.
- `xzz#` becomes `xz` because `#` removes the last `z`.

Both strings become `"xz"`.

Output: `true`

**Example 2:**

```java
str1 = "xy#z"
str2 = "xyz#"
```

After applying backspaces:

- `xy#z` becomes `"xz"`.
- `xyz#` becomes `"xy"`.

The resulting strings are different.

Output: `false`

**Example 3:**

```java
str1 = "xp#"
str2 = "xyz##"
```

After applying backspaces:

- `xp#` becomes `"x"`.
- `xyz##` becomes `"x"` because the two backspaces remove `z` and `y`.

Both strings become `"x"`.

Output: `true`

**Example 4:**

```java
str1 = "xywrrmp"
str2 = "xywrrmu#p"
```

After applying backspaces:

- `xywrrmp` remains `"xywrrmp"`.
- `xywrrmu#p` becomes `"xywrrmp"` because `#` removes `u`.

Both strings are equal.

Output: `true`

### Complexity Analysis

Let:
- `M` = length of the first string.
- `N` = length of the second string.

**Time Complexity: O(M + N)**

- The first pointer moves through the first string at most once.
- The second pointer moves through the second string at most once.
- The helper method skips characters without revisiting them.

Therefore, the total time complexity is `O(M + N)`.

**Space Complexity: O(1)**

- We use only two pointers and a backspace counter.
- We do not create additional strings or data structures.

Therefore, the algorithm uses constant extra space.

### Remember

- Use two pointers to compare strings from right to left.
- A `#` removes the character immediately before it.
- Use a backspace counter to skip characters that have been deleted.
- The helper method `getNextChar()` finds the next valid character.
- If both pointers reach the beginning without finding a mismatch, return `true`.
- If one string has characters remaining while the other does not, return `false`.
- **Time Complexity:** `O(M + N)`
- **Space Complexity:** `O(1)`




## 12. Minimum Window Sort (Medium)

[LeetCode: Shortest Subarray to be Removed to Make Array Sorted](https://leetcode.com/problems/shortest-subarray-to-be-removed-to-make-array-sorted/)

### Problem Statement

Given an array, find the length of the smallest subarray which, when sorted in ascending order, will make the whole array sorted.

### Approach: Two Pointers

We can solve this problem using two pointers and by finding the minimum and maximum values in the unsorted subarray.

The main idea is to find the smallest section of the array that is out of sorting order and then expand that section if necessary.

We use two pointers:

- `low` starts from the beginning of the array.
- `high` starts from the end of the array.

First, we find the first element from the beginning that is smaller than its previous element. Similarly, we find the first element from the end that is greater than its previous element.

These two positions give us the initial candidate subarray.

However, sorting only this subarray might not be enough. We must also check whether its minimum and maximum values require us to include more elements from the left or right.

### Algorithm

1. Initialize `low = 0` and `high = arr.length - 1`.
2. Move `low` forward while the elements are in ascending order.
3. If `low` reaches the last index, the array is already sorted. Return `0`.
4. Move `high` backward while the elements are in ascending order.
5. Find the minimum and maximum values between `low` and `high`.
6. Extend `low` toward the beginning while the previous element is greater than the subarray minimum.
7. Extend `high` toward the end while the next element is smaller than the subarray maximum.
8. Return `high - low + 1`, which is the length of the smallest subarray that needs sorting.

### Java Solution

```java
public class Main {

    // Finds the length of the smallest subarray that needs sorting
    public static int shortestWindowSort(int[] arr) {

        // Initialize the left pointer at the beginning
        int low = 0;

        // Initialize the right pointer at the end
        int high = arr.length - 1;

        // Find the first element from the beginning that is out of order
        while (low < arr.length - 1 && arr[low] <= arr[low + 1]) {

            // Move the left pointer forward
            low++;
        }

        // If the entire array is already sorted, no sorting is required
        if (low == arr.length - 1) {
            return 0;
        }

        // Find the first element from the end that is out of order
        while (high > 0 && arr[high] >= arr[high - 1]) {

            // Move the right pointer backward
            high--;
        }

        // Initialize the maximum value of the candidate subarray
        int subArrayMax = Integer.MIN_VALUE;

        // Initialize the minimum value of the candidate subarray
        int subArrayMin = Integer.MAX_VALUE;

        // Find the minimum and maximum values inside the candidate subarray
        for (int k = low; k <= high; k++) {

            // Update the maximum value
            subArrayMax = Math.max(subArrayMax, arr[k]);

            // Update the minimum value
            subArrayMin = Math.min(subArrayMin, arr[k]);
        }

        // Extend the left boundary if previous elements are greater than the minimum
        while (low > 0 && arr[low - 1] > subArrayMin) {

            // Include the previous element in the subarray
            low--;
        }

        // Extend the right boundary if next elements are smaller than the maximum
        while (high < arr.length - 1 && arr[high + 1] < subArrayMax) {

            // Include the next element in the subarray
            high++;
        }

        // Return the length of the subarray that needs sorting
        return high - low + 1;
    }

    public static void main(String[] args) {

        // Example 1
        int[] arr1 = {1, 2, 5, 3, 7, 10, 9, 12};
        System.out.println(shortestWindowSort(arr1));
        // Output: 5

        // Example 2
        int[] arr2 = {1, 3, 2, 0, -1, 7, 10};
        System.out.println(shortestWindowSort(arr2));
        // Output: 5

        // Example 3
        int[] arr3 = {1, 2, 3};
        System.out.println(shortestWindowSort(arr3));
        // Output: 0

        // Example 4
        int[] arr4 = {3, 2, 1};
        System.out.println(shortestWindowSort(arr4));
        // Output: 3
    }
}
```

### Output

```text
5
5
0
3
```

### Example Explanation

**Example 1:**

```java
arr = [1, 2, 5, 3, 7, 10, 9, 12]
```

- From the beginning, the first out-of-order element is `3`.
- From the end, the first out-of-order element is `10`.
- The initial candidate subarray is `[5, 3, 7, 10, 9]`.
- Its minimum is `3` and its maximum is `10`.
- No additional elements need to be included.

Sorting this subarray gives:

```text
[1, 2, 3, 5, 7, 9, 10, 12]
```

Output: `5`

**Example 2:**

```java
arr = [1, 3, 2, 0, -1, 7, 10]
```

- The first out-of-order element from the beginning is `2`.
- The first out-of-order element from the end is `0`.
- The initial candidate subarray is `[2, 0, -1]`.
- Its minimum is `-1` and its maximum is `2`.
- The element `3` before the subarray is greater than `-1`, so we extend the left boundary.
- The element `1` is also greater than `-1`, so we extend the left boundary again.

The final subarray is:

```text
[1, 3, 2, 0, -1]
```

Sorting it gives:

```text
[-1, 0, 1, 2, 3, 7, 10]
```

Output: `5`

**Example 3:**

```java
arr = [1, 2, 3]
```

The array is already sorted, so no subarray needs sorting.

Output: `0`

**Example 4:**

```java
arr = [3, 2, 1]
```

The entire array is out of sorting order.

Sorting the whole array gives:

```text
[1, 2, 3]
```

Output: `3`

### Complexity Analysis

**Time Complexity: O(N)**

- Finding the first out-of-order element from the beginning takes O(N).
- Finding the first out-of-order element from the end takes O(N).
- Finding the minimum and maximum values in the candidate subarray takes O(N).
- Extending the boundaries takes O(N) in the worst case.

Therefore, the overall time complexity is **O(N)**.

**Space Complexity: O(1)**

- We use only a few variables and two pointers.
- We do not create another array or use any additional data structure.

Therefore, the algorithm uses constant extra space.

### Remember

- Use two pointers: `low` and `high`.
- Find the first out-of-order elements from both ends.
- Calculate the minimum and maximum values inside the candidate subarray.
- Extend the left boundary if an earlier element is greater than the subarray minimum.
- Extend the right boundary if a later element is smaller than the subarray maximum.
- If the array is already sorted, return `0`.
- **Time Complexity:** `O(N)`
- **Space Complexity:** `O(1)`

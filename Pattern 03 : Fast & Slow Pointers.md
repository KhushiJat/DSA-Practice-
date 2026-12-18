
# Pattern 03: Fast & Slow Pointers

## What is the Fast & Slow Pointers Pattern?

The **Fast & Slow Pointers** pattern is an algorithm technique that uses two pointers to traverse a data structure at different speeds.

It is also known as the **Tortoise and Hare Algorithm**.

In this approach:
- **Slow Pointer:** Moves one step at a time.
- **Fast Pointer:** Moves two steps at a time.

Both pointers usually start from the same position and move through the data structure.

The difference in their speeds helps us solve problems related to cycles, middle elements, and repeated sequences efficiently.

---

## How Does It Work?

Imagine two runners moving on a circular track:

- One runner moves slowly.
- The other runner moves twice as fast.

If the track contains a cycle, the faster runner will eventually catch up with the slower runner.

The same concept is used in programming.

### Example: Cycle Detection

Consider a linked list:

`1 → 2 → 3 → 4 → 5 → 3 ...`

Here, the last node points back to the node containing `3`, creating a cycle.

We initialize two pointers:

- `slow` moves one node at a time.
- `fast` moves two nodes at a time.

Since both pointers are moving inside a cycle at different speeds, the fast pointer will eventually meet the slow pointer.

If they meet, a cycle exists.

If the fast pointer reaches `null`, the linked list does not contain a cycle.

### Basic Java Implementation

```java
ListNode slow = head;
ListNode fast = head;

while (fast != null && fast.next != null) {

    // Move slow pointer by one node
    slow = slow.next;

    // Move fast pointer by two nodes
    fast = fast.next.next;

    // If both pointers meet, a cycle exists
    if (slow == fast) {
        return true;
    }
}

// Fast pointer reached the end, so no cycle exists
return false;
```

---

## Where Is the Fast & Slow Pointers Pattern Used?

This pattern is useful in problems involving linked lists, arrays, and sequences.

### 1. Detecting a Cycle in a Linked List

**Problem:** Determine whether a linked list contains a cycle.

**How it helps:**
- Slow pointer moves one step.
- Fast pointer moves two steps.
- If both pointers meet, a cycle exists.

**LeetCode:** [Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/)

### 2. Finding the Middle of a Linked List

**Problem:** Find the middle node of a linked list.

**How it helps:**
- Slow pointer moves one step.
- Fast pointer moves two steps.
- When fast reaches the end, slow is at the middle.

**LeetCode:** [Middle of the Linked List](https://leetcode.com/problems/middle-of-the-linked-list/)

### 3. Finding the Beginning of a Cycle

**Problem:** Find the node where a cycle begins in a linked list.

**How it helps:**
- First, use fast and slow pointers to detect a cycle.
- After they meet, move one pointer back to the head.
- Move both pointers one step at a time.
- Their next meeting point is the beginning of the cycle.

**LeetCode:** [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/)

### 4. Checking Whether a Linked List Is a Palindrome

**Problem:** Determine whether a linked list reads the same forward and backward.

**How it helps:**
- Find the middle using fast and slow pointers.
- Reverse the second half of the linked list.
- Compare both halves.
- Restore the list if required.

**LeetCode:** [Palindrome Linked List](https://leetcode.com/problems/palindrome-linked-list/)

### 5. Finding Happy Numbers

**Problem:** Determine whether repeatedly replacing a number with the sum of the squares of its digits eventually reaches `1`.

**How it helps:**
- Treat each transformed number as the next element in a sequence.
- Use slow and fast pointers to detect a cycle.
- If the sequence reaches `1`, the number is happy.
- If a cycle forms without reaching `1`, it is not happy.

**LeetCode:** [Happy Number](https://leetcode.com/problems/happy-number/)

### 6. Finding a Duplicate Number

**Problem:** Find the duplicate number in an array containing `n + 1` integers, where each integer is between `1` and `n`.

**How it helps:**
- Treat each array value as the next index.
- This creates a linked-list-like sequence.
- Use fast and slow pointers to detect a cycle.
- Find the cycle's starting point to identify the duplicate.

**LeetCode:** [Find the Duplicate Number](https://leetcode.com/problems/find-the-duplicate-number/)

---

## Advantages of Fast & Slow Pointers

1. **Efficient:** Many problems can be solved in linear time, `O(N)`.
2. **Memory Efficient:** Usually requires only two pointers, so extra space is `O(1)`.
3. **Cycle Detection:** Helps identify cycles without using a HashSet.
4. **Finding Middle Elements:** Finds the middle of a linked list in one traversal.
5. **Useful for Sequences:** Can detect repeating patterns in number sequences.

---

## Time and Space Complexity

| Operation | Time Complexity | Space Complexity |
|---|---|---|
| Cycle Detection | O(N) | O(1) |
| Finding Middle Node | O(N) | O(1) |
| Finding Cycle Start | O(N) | O(1) |
| Palindrome Linked List | O(N) | O(1) |
| Happy Number | Depends on sequence length | O(1) |
| Find Duplicate Number | O(N) | O(1) |

---

## Important Things to Remember

- Fast and slow pointers move at different speeds.
- Slow usually moves one step at a time.
- Fast usually moves two steps at a time.
- If both pointers meet, a cycle may exist.
- If fast reaches `null`, there is no cycle in a linked list.
- This pattern can find the middle of a linked list efficiently.
- It often avoids using extra data structures such as HashSet.
- Always check whether `fast` and `fast.next` are `null` before moving fast two steps.

### Key Takeaway

The Fast & Slow Pointers pattern is mainly used to solve problems involving **cycles, middle elements, and repeated sequences**.

Instead of storing visited elements in an additional data structure, we can often solve the problem using two pointers moving at different speeds.

**Typical Complexity:**
- Time: `O(N)`
- Extra Space: `O(1)`




# 1. LinkedList Cycle (Easy)

[LeetCode: Linked List Cycle](https://leetcode.com/problems/linked-list-cycle/)

## Problem Statement

Given the head of a **Singly Linked List**, write a function to determine whether the Linked List contains a cycle.

A cycle exists when a node's `next` pointer points back to a previous node instead of pointing to `null`.

## Approach: Fast & Slow Pointers (Tortoise and Hare Algorithm)

We can solve this problem using two pointers that move at different speeds.

- **Slow Pointer:** Moves one node at a time.
- **Fast Pointer:** Moves two nodes at a time.

Imagine two racers running on a circular track. One racer runs faster than the other. Eventually, the faster racer will catch up with the slower racer.

We use the same concept to detect a cycle in a linked list.

### How Does It Work?

There are two possible situations:

**1. Linked List does not contain a cycle**

- The fast pointer moves two nodes at a time.
- The slow pointer moves one node at a time.
- Eventually, the fast pointer reaches `null`.
- This means the linked list does not contain a cycle.

**2. Linked List contains a cycle**

- Both pointers eventually enter the cycle.
- The fast pointer moves faster than the slow pointer.
- Eventually, the fast pointer catches up with the slow pointer.
- When both pointers meet, a cycle exists.

### Algorithm

1. Initialize both `slow` and `fast` pointers at the head.
2. Continue while `fast != null` and `fast.next != null`.
3. Move the slow pointer one step forward.
4. Move the fast pointer two steps forward.
5. If both pointers point to the same node, return `true`.
6. If the fast pointer reaches the end, return `false`.

## Java Solution

```java
public class Main {

    // Node class represents each node of the linked list
    static class Node {

        int value; // Stores the value of the current node

        Node next; // Stores the reference to the next node

        // Constructor initializes a node with a value and next reference
        Node(int value) {
            this.value = value; // Assign the given value to the node
            this.next = null; // Initially, the node does not point to another node
        }
    }

    // Checks whether the linked list contains a cycle
    public static boolean hasCycle(Node head) {

        Node slow = head; // Slow pointer starts from the head

        Node fast = head; // Fast pointer also starts from the head

        // Continue while the fast pointer and its next node exist
        while (fast != null && fast.next != null) {

            slow = slow.next; // Move slow pointer one step forward

            fast = fast.next.next; // Move fast pointer two steps forward

            // Check whether both pointers point to the same node
            if (slow == fast) {

                return true; // A cycle has been detected
            }
        }

        return false; // Fast pointer reached the end, so no cycle exists
    }

    public static void main(String[] args) {

        // Create six nodes for the linked list
        Node head = new Node(1);

        head.next = new Node(2); // Connect node 1 to node 2

        head.next.next = new Node(3); // Connect node 2 to node 3

        head.next.next.next = new Node(4); // Connect node 3 to node 4

        head.next.next.next.next = new Node(5); // Connect node 4 to node 5

        head.next.next.next.next.next = new Node(6); // Connect node 5 to node 6

        // Example 1: Linked list without a cycle
        System.out.println("LinkedList has cycle: " + hasCycle(head));
        // Output: false

        // Example 2: Connect node 6 back to node 3 to create a cycle
        head.next.next.next.next.next.next = head.next.next;

        System.out.println("LinkedList has cycle: " + hasCycle(head));
        // Output: true

        // Example 3: Connect node 6 back to node 4
        head.next.next.next.next.next.next = head.next.next.next;

        System.out.println("LinkedList has cycle: " + hasCycle(head));
        // Output: true
    }
}
```

### Output

```text
LinkedList has cycle: false
LinkedList has cycle: true
LinkedList has cycle: true
```

### Example Explanation

**Example 1: No Cycle**

```text
1 → 2 → 3 → 4 → 5 → 6 → null
```

The fast pointer eventually reaches `null`.

Therefore, no cycle exists.

Output: `false`

**Example 2: Cycle starts at node 3**

```text
1 → 2 → 3 → 4 → 5 → 6
        ↑           |
        |___________|
```

Node 6 points back to node 3.

The fast pointer eventually meets the slow pointer inside the cycle.

Output: `true`

**Example 3: Cycle starts at node 4**

```text
1 → 2 → 3 → 4 → 5 → 6
            ↑       |
            |_______|
```

Node 6 points back to node 4.

Both pointers eventually meet.

Output: `true`

### Complexity Analysis

**Time Complexity: O(N)**

- The fast pointer moves two steps at a time.
- The slow pointer moves one step at a time.
- If a cycle exists, the two pointers eventually meet.
- If no cycle exists, the fast pointer reaches the end.

Therefore, the algorithm takes O(N) time, where N is the number of nodes.

**Space Complexity: O(1)**

- We use only two pointers.
- No additional data structure is required.

Therefore, the algorithm uses constant extra space.

### Remember

- Use two pointers: `slow` and `fast`.
- Slow moves one step.
- Fast moves two steps.
- If both pointers meet, a cycle exists.
- If fast reaches `null`, no cycle exists.
- Always check `fast != null && fast.next != null` before moving fast two steps.

**Time Complexity:** O(N)

**Space Complexity:** O(1)

---

# 2. Find the Length of a LinkedList Cycle (Easy)

## Problem Statement

Given the head of a Linked List containing a cycle, find the length of that cycle.

For example:

```text
1 → 2 → 3 → 4 → 5 → 6
        ↑           |
        |___________|
```

Here, the cycle starts at node 3 and ends at node 6.

The cycle contains:

`3 → 4 → 5 → 6 → 3`

Therefore, the cycle length is `4`.

## Approach: Fast & Slow Pointers

We can solve this problem in two steps.

**Step 1: Detect the Cycle**

- Initialize slow and fast pointers at the head.
- Move slow one step and fast two steps.
- When both pointers meet, we know a cycle exists.

**Step 2: Calculate the Cycle Length**

- Store the meeting node in a variable.
- Start another pointer from that node.
- Move it one step at a time around the cycle.
- Increase the cycle length after every move.
- Stop when the pointer reaches the original meeting node again.

The number of steps taken gives us the length of the cycle.

### Algorithm

1. Initialize `slow` and `fast` at the head.
2. Move slow one step and fast two steps.
3. If both pointers meet, a cycle exists.
4. Call `calculateCycleLength()` using the meeting node.
5. Initialize a counter `cycleLength = 0`.
6. Move another pointer around the cycle.
7. Increase the counter after every move.
8. Stop when the pointer reaches the starting node again.
9. Return the cycle length.
10. If no cycle exists, return `0`.

## Java Solution

```java
public class Main {

    // Node class represents each node of the linked list
    static class Node {

        int value; // Stores the value of the current node

        Node next; // Stores the reference to the next node

        // Constructor initializes a node with a value
        Node(int value) {
            this.value = value; // Assign the given value to the node
            this.next = null; // Initially, the next reference is null
        }
    }

    // Finds the length of the cycle in the linked list
    public static int findCycleLength(Node head) {

        Node slow = head; // Slow pointer starts from the head

        Node fast = head; // Fast pointer starts from the head

        // Move the pointers until they meet or the list ends
        while (fast != null && fast.next != null) {

            slow = slow.next; // Move slow pointer one step forward

            fast = fast.next.next; // Move fast pointer two steps forward

            // Check whether both pointers have met
            if (slow == fast) {

                // A cycle is found, so calculate its length
                return calculateCycleLength(slow);
            }
        }

        return 0; // Return 0 if the linked list does not contain a cycle
    }

    // Calculates the length of a cycle starting from the meeting node
    public static int calculateCycleLength(Node slow) {

        Node current = slow; // Start another pointer from the meeting node

        int cycleLength = 0; // Stores the total number of nodes in the cycle

        // Traverse the entire cycle at least once
        do {

            current = current.next; // Move to the next node

            cycleLength++; // Increase the cycle length by one

        } while (current != slow); // Stop when we reach the starting node again

        return cycleLength; // Return the total number of nodes in the cycle
    }

    public static void main(String[] args) {

        // Create six nodes for the linked list
        Node head = new Node(1);

        head.next = new Node(2); // Connect node 1 to node 2

        head.next.next = new Node(3); // Connect node 2 to node 3

        head.next.next.next = new Node(4); // Connect node 3 to node 4

        head.next.next.next.next = new Node(5); // Connect node 4 to node 5

        head.next.next.next.next.next = new Node(6); // Connect node 5 to node 6

        // Example 1: No cycle exists
        System.out.println("LinkedList has cycle length: " + findCycleLength(head));
        // Output: 0

        // Example 2: Connect node 6 back to node 3
        head.next.next.next.next.next.next = head.next.next;

        System.out.println("LinkedList has cycle length: " + findCycleLength(head));
        // Output: 4

        // Example 3: Connect node 6 back to node 4
        head.next.next.next.next.next.next = head.next.next.next;

        System.out.println("LinkedList has cycle length: " + findCycleLength(head));
        // Output: 3
    }
}
```

### Output

```text
LinkedList has cycle length: 0
LinkedList has cycle length: 4
LinkedList has cycle length: 3
```

### Example Explanation

**Example 1: No Cycle**

```text
1 → 2 → 3 → 4 → 5 → 6 → null
```

The fast pointer reaches `null`.

No cycle exists, so the method returns `0`.

Output: `0`

**Example 2: Cycle starts at node 3**

```text
1 → 2 → 3 → 4 → 5 → 6
        ↑           |
        |___________|
```

The cycle contains:

```text
3 → 4 → 5 → 6 → 3
```

Counting the nodes:

- Node 3 = 1
- Node 4 = 2
- Node 5 = 3
- Node 6 = 4

Output: `4`

**Example 3: Cycle starts at node 4**

```text
1 → 2 → 3 → 4 → 5 → 6
            ↑       |
            |_______|
```

The cycle contains:

```text
4 → 5 → 6 → 4
```

There are three nodes in the cycle.

Output: `3`

### Complexity Analysis

**Time Complexity: O(N)**

- Detecting the cycle takes O(N) time.
- Calculating the cycle length takes O(C) time, where C is the number of nodes in the cycle.
- Since C cannot exceed N, the overall time complexity is O(N).

**Space Complexity: O(1)**

- We use only slow, fast, and current pointers.
- We use one integer variable to count the cycle length.
- No additional data structure is required.

Therefore, the algorithm uses constant extra space.

### Remember

- First detect the cycle using fast and slow pointers.
- When both pointers meet, a cycle exists.
- Start another pointer from the meeting node.
- Move it around the cycle until it reaches the same node again.
- Count every move to calculate the cycle length.
- If no cycle exists, return `0`.

**Time Complexity:** O(N)

**Space Complexity:** O(1)

---

## Important Difference Between Both Problems

| Problem | What do we find? | Main technique |
|---|---|---|
| LinkedList Cycle | Whether a cycle exists | Detect when slow and fast meet |
| Cycle Length | Number of nodes in the cycle | Detect cycle, then count one complete traversal |

### Pattern Takeaway

The Fast & Slow Pointers pattern allows us to detect cycles and calculate cycle lengths without storing visited nodes in a HashSet.

Both problems can be solved efficiently with:

- **Time Complexity:** O(N)
- **Space Complexity:** O(1)




# 2. Start of LinkedList Cycle (Medium)

[LeetCode: Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/)

## Problem Statement

Given the head of a **Singly Linked List** that contains a cycle, write a function to find the **starting node of the cycle**.

A cycle exists when a node's `next` pointer points back to a previous node instead of pointing to `null`.

Our task is to return the node where the cycle begins.

## Approach: Fast & Slow Pointers

We can solve this problem using the Fast & Slow Pointers pattern in three steps.

### Step 1: Detect the Cycle

- Initialize two pointers: `slow` and `fast`.
- Both pointers start from the head.
- Move `slow` one step at a time.
- Move `fast` two steps at a time.
- When both pointers meet, we know a cycle exists.

### Step 2: Calculate the Cycle Length

- After the pointers meet, use another pointer to traverse the cycle.
- Count the number of nodes until we reach the same meeting node again.
- Let the cycle length be `K`.

### Step 3: Find the Starting Node of the Cycle

Now we use two new pointers:

- `pointer1` starts at the head.
- `pointer2` also starts at the head.

Move `pointer2` forward by `K` nodes.

Now both pointers are separated by exactly the cycle length.

Move both pointers one step at a time.

When they meet, that node is the starting node of the cycle.

### Why Does This Work?

Suppose:

- The distance from the head to the cycle start is `D`.
- The cycle length is `K`.

We move the second pointer `K` nodes ahead of the first pointer.

Both pointers then move at the same speed.

Because they are separated by exactly one complete cycle, they meet at the cycle's starting node.

This allows us to find the cycle start without using extra memory.

## Algorithm

1. Initialize `slow` and `fast` pointers at the head.
2. Move slow one step and fast two steps.
3. When both pointers meet, calculate the cycle length.
4. Initialize `pointer1` and `pointer2` at the head.
5. Move `pointer2` ahead by the cycle length.
6. Move both pointers one step at a time.
7. When both pointers meet, return that node.
8. If no cycle exists, return `null`.

## Java Solution

```java
public class Main {

    // Node class represents each node of the linked list
    static class Node {

        int value; // Stores the value of the current node

        Node next; // Stores the reference to the next node

        // Constructor initializes a node with a value
        Node(int value) {
            this.value = value; // Assign the given value to the node
            this.next = null; // Initially, the next reference is null
        }
    }

    // Finds and returns the starting node of the cycle
    public static Node findCycleStart(Node head) {

        int cycleLength = 0; // Stores the total number of nodes in the cycle

        Node slow = head; // Slow pointer starts from the head

        Node fast = head; // Fast pointer starts from the head

        // Move pointers until they meet or the linked list ends
        while (fast != null && fast.next != null) {

            slow = slow.next; // Move slow pointer one step forward

            fast = fast.next.next; // Move fast pointer two steps forward

            // Check whether both pointers have met
            if (slow == fast) {

                // A cycle is found, so calculate its length
                cycleLength = calculateCycleLength(slow);

                // No need to continue cycle detection
                break;
            }
        }

        // Find and return the starting node using the cycle length
        return findStart(head, cycleLength);
    }

    // Calculates the number of nodes in the cycle
    public static int calculateCycleLength(Node slow) {

        Node current = slow; // Start traversing from the meeting node

        int cycleLength = 0; // Initialize the cycle length counter

        // Traverse the cycle at least once
        do {

            current = current.next; // Move to the next node

            cycleLength++; // Increase the cycle length by one

        } while (current != slow); // Stop when we return to the meeting node

        return cycleLength; // Return the total cycle length
    }

    // Finds the starting node of the cycle using its length
    public static Node findStart(Node head, int cycleLength) {

        Node pointer1 = head; // First pointer starts from the head

        Node pointer2 = head; // Second pointer also starts from the head

        // Move the second pointer ahead by the cycle length
        while (cycleLength > 0) {

            pointer2 = pointer2.next; // Move the second pointer one step

            cycleLength--; // Decrease the remaining distance
        }

        // Move both pointers at the same speed until they meet
        while (pointer1 != pointer2) {

            pointer1 = pointer1.next; // Move the first pointer one step

            pointer2 = pointer2.next; // Move the second pointer one step
        }

        // Their meeting node is the beginning of the cycle
        return pointer1;
    }

    public static void main(String[] args) {

        // Create six nodes for the linked list
        Node head = new Node(1);

        head.next = new Node(2); // Connect node 1 to node 2

        head.next.next = new Node(3); // Connect node 2 to node 3

        head.next.next.next = new Node(4); // Connect node 3 to node 4

        head.next.next.next.next = new Node(5); // Connect node 4 to node 5

        head.next.next.next.next.next = new Node(6); // Connect node 5 to node 6

        // Example 1: Connect node 6 back to node 3
        head.next.next.next.next.next.next = head.next.next;

        Node cycleStart1 = findCycleStart(head); // Find the starting node of the cycle

        System.out.println("LinkedList cycle start: " + cycleStart1.value);
        // Output: 3

        // Example 2: Connect node 6 back to node 4
        head.next.next.next.next.next.next = head.next.next.next;

        Node cycleStart2 = findCycleStart(head); // Find the starting node of the cycle

        System.out.println("LinkedList cycle start: " + cycleStart2.value);
        // Output: 4

        // Example 3: Connect node 6 back to node 1
        head.next.next.next.next.next.next = head;

        Node cycleStart3 = findCycleStart(head); // Find the starting node of the cycle

        System.out.println("LinkedList cycle start: " + cycleStart3.value);
        // Output: 1
    }
}
```

## Output

```text
LinkedList cycle start: 3
LinkedList cycle start: 4
LinkedList cycle start: 1
```

## Example Explanation

### Example 1: Cycle starts at node 3

```text
1 → 2 → 3 → 4 → 5 → 6
        ↑           |
        |___________|
```

- The cycle starts at node `3`.
- The cycle contains `3 → 4 → 5 → 6`.
- Cycle length = `4`.
- Move `pointer2` four nodes ahead of `pointer1`.
- Move both pointers one step at a time.
- They meet at node `3`.

Output: `3`

### Example 2: Cycle starts at node 4

```text
1 → 2 → 3 → 4 → 5 → 6
            ↑       |
            |_______|
```

- The cycle starts at node `4`.
- The cycle contains `4 → 5 → 6`.
- Cycle length = `3`.
- Move `pointer2` three nodes ahead.
- Move both pointers one step at a time.
- They meet at node `4`.

Output: `4`

### Example 3: Cycle starts at node 1

```text
1 → 2 → 3 → 4 → 5 → 6
↑                       |
|_______________________|
```

- Node `6` points back to node `1`.
- The entire linked list is part of the cycle.
- Cycle length = `6`.
- Move `pointer2` six nodes ahead.
- Both pointers meet at node `1`.

Output: `1`

## Complexity Analysis

### Time Complexity: O(N)

- Detecting the cycle takes O(N).
- Calculating the cycle length takes O(N) in the worst case.
- Finding the starting node takes O(N) in the worst case.

Therefore, the overall time complexity is **O(N)**.

### Space Complexity: O(1)

- We use only a few pointers and integer variables.
- No additional array, HashSet, or other data structure is required.

Therefore, the algorithm uses constant extra space.

## Remember

- First detect the cycle using fast and slow pointers.
- Calculate the cycle length after the pointers meet.
- Move the second pointer ahead by the cycle length.
- Move both pointers one step at a time.
- Their meeting node is the starting node of the cycle.
- Return the actual node, not just its value.

**Time Complexity:** O(N)

**Space Complexity:** O(1)

---

## Difference Between the Three Linked List Cycle Problems

| Problem | What do we find? |
|---|---|
| LinkedList Cycle | Whether a cycle exists |
| Find Cycle Length | Number of nodes in the cycle |
| Start of LinkedList Cycle | The node where the cycle begins |

### Pattern Takeaway

The Fast & Slow Pointers pattern can solve all three cycle-related problems efficiently.

Instead of storing visited nodes, we use pointer movement and the mathematical relationship between the cycle length and the distance from the head to the cycle start.

**Time Complexity:** O(N)

**Space Complexity:** O(1)




# 3. Happy Number (Medium)

[LeetCode: Happy Number](https://leetcode.com/problems/happy-number/)

## Problem Statement

Any number is called a **Happy Number** if repeatedly replacing it with the sum of the squares of its digits eventually leads to the number `1`.

If a number never reaches `1`, it is not a happy number. Instead, the sequence gets stuck in a cycle of numbers that does not include `1`.

### Examples

**Example 1:**

```text
23 → 13 → 10 → 1
```

Since the sequence reaches `1`, `23` is a happy number.

**Example 2:**

```text
12 → 5 → 25 → 29 → 85 → 89 → 145
   → 42 → 20 → 4 → 16 → 37 → 58 → 89 ...
```

The sequence repeats `89`, creating a cycle that does not include `1`.

Therefore, `12` is not a happy number.

---

## Approach: Fast & Slow Pointers

We can solve this problem using the **Fast & Slow Pointers** pattern.

The main idea is to treat each transformed number as the next element in a sequence.

We use two pointers:

- **Slow Pointer:** Moves one step at a time by calculating the sum of the squares of the digits once.
- **Fast Pointer:** Moves two steps at a time by calculating the sum twice.

If both pointers meet, a cycle has been detected.

Now we check whether the meeting number is `1`:

- If `slow == 1`, the number is happy.
- Otherwise, the number is not happy.

### How Does It Work?

Consider the number `23`.

The sequence is:

```text
23 → 13 → 10 → 1 → 1 → 1 ...
```

Both pointers eventually meet at `1`.

Therefore, `23` is a happy number.

Now consider `12`.

The sequence eventually becomes:

```text
89 → 145 → 42 → 20 → 4
↑                   ↓
58 ← 37 ← 16 ←  ...
```

The sequence enters a cycle that does not contain `1`.

Both pointers eventually meet at a number other than `1`.

Therefore, `12` is not a happy number.

---

## Algorithm

1. Initialize `slow` and `fast` with the given number.
2. Move the slow pointer one step by calculating the square sum of its digits.
3. Move the fast pointer two steps by calculating the square sum twice.
4. Continue until both pointers meet.
5. If both pointers meet at `1`, return `true`.
6. Otherwise, return `false`.

### Helper Method: findSquareSum()

This method calculates the sum of the squares of all digits of a number.

For example:

```text
num = 23

2² + 3²
= 4 + 9
= 13
```

---

## Java Solution

```java
public class Main {

    // Finds the sum of the squares of all digits of a number
    public static int findSquareSum(int num) {

        int sum = 0; // Stores the sum of the squares of the digits

        // Continue until all digits have been processed
        while (num > 0) {

            int digit = num % 10; // Extract the last digit of the number

            sum += digit * digit; // Add the square of the digit to the sum

            num = num / 10; // Remove the last digit from the number
        }

        return sum; // Return the calculated square sum
    }

    // Checks whether the given number is a happy number
    public static boolean findHappyNumber(int num) {

        int slow = num; // Slow pointer starts from the given number

        int fast = num; // Fast pointer also starts from the given number

        // Continue until both pointers meet
        while (true) {

            // Move the slow pointer one step forward
            slow = findSquareSum(slow);

            // Move the fast pointer two steps forward
            fast = findSquareSum(findSquareSum(fast));

            // Check whether both pointers have met
            if (slow == fast) {

                // A cycle has been detected, so stop the loop
                break;
            }
        }

        // If the cycle contains 1, the number is happy
        return slow == 1;
    }

    public static void main(String[] args) {

        // Example 1: 23 is a happy number
        System.out.println("Is 23 a happy number? " + findHappyNumber(23));
        // Output: true

        // Example 2: 12 is not a happy number
        System.out.println("Is 12 a happy number? " + findHappyNumber(12));
        // Output: false

        // Example 3: 19 is a happy number
        System.out.println("Is 19 a happy number? " + findHappyNumber(19));
        // Output: true

        // Example 4: 2 is not a happy number
        System.out.println("Is 2 a happy number? " + findHappyNumber(2));
        // Output: false
    }
}
```

---

## Output

```text
Is 23 a happy number? true
Is 12 a happy number? false
Is 19 a happy number? true
Is 2 a happy number? false
```

---

## Example Explanation

### Example 1: Number 23

```java
num = 23;
```

Calculate the square sum repeatedly:

1. \(2^2 + 3^2 = 4 + 9 = 13\)
2. \(1^2 + 3^2 = 1 + 9 = 10\)
3. \(1^2 + 0^2 = 1\)

The sequence becomes:

```text
23 → 13 → 10 → 1
```

The sequence reaches `1`.

Output: `true`

### Example 2: Number 12

```java
num = 12;
```

Calculate the square sum repeatedly:

1. \(1^2 + 2^2 = 5\)
2. \(5^2 = 25\)
3. \(2^2 + 5^2 = 29\)
4. \(2^2 + 9^2 = 85\)
5. \(8^2 + 5^2 = 89\)
6. \(8^2 + 9^2 = 145\)
7. \(1^2 + 4^2 + 5^2 = 42\)
8. \(4^2 + 2^2 = 20\)
9. \(2^2 + 0^2 = 4\)
10. \(4^2 = 16\)
11. \(1^2 + 6^2 = 37\)
12. \(3^2 + 7^2 = 58\)
13. \(5^2 + 8^2 = 89\)

The sequence becomes:

```text
12 → 5 → 25 → 29 → 85 → 89 → 145
   → 42 → 20 → 4 → 16 → 37 → 58 → 89 ...
```

The number `89` appears again, so the sequence enters a cycle.

It never reaches `1`.

Output: `false`

### Example 3: Number 19

```java
num = 19;
```

Calculate the square sum repeatedly:

1. \(1^2 + 9^2 = 82\)
2. \(8^2 + 2^2 = 68\)
3. \(6^2 + 8^2 = 100\)
4. \(1^2 + 0^2 + 0^2 = 1\)

The sequence becomes:

```text
19 → 82 → 68 → 100 → 1
```

The sequence reaches `1`.

Output: `true`

### Example 4: Number 2

```java
num = 2;
```

The sequence eventually enters the cycle that does not contain `1`.

Therefore, `2` is not a happy number.

Output: `false`

---

## Complexity Analysis

**Time Complexity: O(log N)**

Let `N` be the input number.

- Finding the square sum of the digits takes O(log N) because a number has O(log N) digits.
- The fast and slow pointers detect a cycle in the resulting sequence.
- After the first transformation, the numbers become bounded by a small value relative to the original input.

Therefore, the overall time complexity is **O(log N)**.

**Space Complexity: O(1)**

- We use only two pointers: `slow` and `fast`.
- The helper method uses a few integer variables.
- We do not use a HashSet or any additional data structure.

Therefore, the algorithm uses constant extra space.

---

## Remember

- A happy number eventually reaches `1`.
- Each transformation replaces a number with the sum of the squares of its digits.
- Use slow and fast pointers to detect a cycle.
- Slow moves one transformation at a time.
- Fast moves two transformations at a time.
- If both pointers meet at `1`, the number is happy.
- If they meet at another number, the number is not happy.
- A HashSet is not required for cycle detection.

**Time Complexity:** O(log N)

**Space Complexity:** O(1)

---

## Pattern Takeaway

The Fast & Slow Pointers pattern is not limited to linked lists.

It can also detect cycles in a sequence of numbers.

In this problem, every number produces another number through the square-sum operation. This creates a sequence where a cycle can occur.

Instead of storing previously visited numbers in a HashSet, we use two pointers moving at different speeds to detect that cycle efficiently.




### 4. Middle of the LinkedList (Easy)

[LeetCode Problem](https://leetcode.com/problems/middle-of-the-linked-list/)

> Given the head of a singly linked list, return the middle node of the linked list.
>
> If the total number of nodes is even, return the second middle node.

### Approach: Fast & Slow Pointers

We can solve this problem in one traversal using the **Fast & Slow Pointers** technique.

Instead of counting all the nodes first and then traversing the list again, we use two pointers:

- **Slow Pointer:** Moves one node at a time.
- **Fast Pointer:** Moves two nodes at a time.

Since the fast pointer moves twice as fast as the slow pointer, when the fast pointer reaches the end of the linked list, the slow pointer will be at the middle node.

This approach also handles an even number of nodes correctly because the slow pointer stops at the second middle node.

### How It Works

Consider the following linked list:

```text
1 -> 2 -> 3 -> 4 -> 5 -> null
```

Initially:

```text
slow = 1
fast = 1
```

Both pointers start at the head.

**Iteration 1:**
- Slow moves from node 1 to node 2.
- Fast moves from node 1 to node 3.

**Iteration 2:**
- Slow moves from node 2 to node 3.
- Fast moves from node 3 to node 5.

Now, `fast.next` is null, so the loop stops.

The slow pointer is at node 3, which is the middle node.

### Algorithm

1. Initialize both `slow` and `fast` pointers to the head.
2. Run a loop while `fast` and `fast.next` are not null.
3. Move the slow pointer one node forward.
4. Move the fast pointer two nodes forward.
5. When the loop ends, return the slow pointer.

### Java Solution

```java
public class Main {

    // Represents a node in the singly linked list
    static class Node {
        int value; // Stores the value of the node
        Node next; // Points to the next node

        // Constructor to initialize a node
        Node(int value) {
            this.value = value;
            this.next = null;
        }
    }

    // Finds and returns the middle node using fast and slow pointers
    public static Node findMiddleOfLinkedList(Node head) {

        Node slow = head; // Slow pointer moves one node at a time
        Node fast = head; // Fast pointer moves two nodes at a time

        // Continue while the fast pointer can move two steps
        while (fast != null && fast.next != null) {

            slow = slow.next; // Move slow pointer one step forward

            fast = fast.next.next; // Move fast pointer two steps forward
        }

        return slow; // Slow pointer is now at the middle node
    }

    // Main method to test the solution
    public static void main(String[] args) {

        // Create a linked list with five nodes
        Node head = new Node(1);
        head.next = new Node(2);
        head.next.next = new Node(3);
        head.next.next.next = new Node(4);
        head.next.next.next.next = new Node(5);

        // Find the middle node of the five-node list
        System.out.println(
            "Middle Node: " + findMiddleOfLinkedList(head).value
        ); // Output: 3

        // Add a sixth node to make the list even
        head.next.next.next.next.next = new Node(6);

        // Find the middle node of the six-node list
        System.out.println(
            "Middle Node: " + findMiddleOfLinkedList(head).value
        ); // Output: 4

        // Add a seventh node to make the list odd again
        head.next.next.next.next.next.next = new Node(7);

        // Find the middle node of the seven-node list
        System.out.println(
            "Middle Node: " + findMiddleOfLinkedList(head).value
        ); // Output: 4
    }
}
```

### Output

```text
Middle Node: 3
Middle Node: 4
Middle Node: 4
```

### Example Walkthrough

**Example 1: Odd number of nodes**

```text
1 -> 2 -> 3 -> 4 -> 5 -> null
```

| Iteration | Slow Pointer | Fast Pointer |
|---|---:|---:|
| Initial | 1 | 1 |
| 1 | 2 | 3 |
| 2 | 3 | 5 |

The fast pointer reaches the last node. The slow pointer is at node `3`.

**Result:** `3`

**Example 2: Even number of nodes**

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> null
```

| Iteration | Slow Pointer | Fast Pointer |
|---|---:|---:|
| Initial | 1 | 1 |
| 1 | 2 | 3 |
| 2 | 3 | 5 |
| 3 | 4 | null |

The fast pointer reaches null. The slow pointer is at node `4`, which is the second middle node.

**Result:** `4`

**Example 3: Seven nodes**

```text
1 -> 2 -> 3 -> 4 -> 5 -> 6 -> 7 -> null
```

The slow pointer stops at node `4`.

**Result:** `4`

### Complexity Analysis

**Time Complexity: O(N)**

- The fast pointer moves two nodes at a time.
- It takes approximately N/2 iterations for the fast pointer to reach the end.
- Therefore, the algorithm runs in linear time: O(N).

**Space Complexity: O(1)**

- We use only two pointers, `slow` and `fast`.
- No additional data structures are required.
- Therefore, the extra space complexity is constant: O(1).

### Remember

- Use two pointers when you need to find the middle of a linked list in one traversal.
- The slow pointer moves one step at a time.
- The fast pointer moves two steps at a time.
- When the fast pointer reaches the end, the slow pointer is at the middle.
- For an even number of nodes, this implementation returns the **second middle node**.
- Always check `fast != null && fast.next != null` before moving the fast pointer two steps.

### Pattern Takeaway

The Fast & Slow Pointers technique allows us to find the middle of a linked list in a single traversal without calculating its length first.

**Key idea:** When one pointer moves twice as fast as another, the slower pointer reaches the halfway point when the faster pointer reaches the end.



### 5. Palindrome LinkedList (Medium)

[LeetCode Problem](https://leetcode.com/problems/palindrome-linked-list/)

> Given the head of a singly linked list, check whether the linked list is a palindrome or not.
>
> The algorithm should use constant space, run in O(N) time, and restore the linked list to its original form after execution.

### Examples

**Example 1:**

```text
Input:  2 -> 4 -> 6 -> 4 -> 2 -> null
Output: true
```

**Example 2:**

```text
Input:  2 -> 4 -> 6 -> 4 -> 2 -> 2 -> null
Output: false
```

### Approach: Fast & Slow Pointers + Reversing the Second Half

A palindrome linked list contains the same sequence of values when read from left to right and right to left.

For example:

```text
2 -> 4 -> 6 -> 4 -> 2
```

The values are the same in both directions, so it is a palindrome.

Since a singly linked list cannot be traversed backward, we can solve this problem by reversing its second half.

We use the following steps:

1. Find the middle of the linked list using fast and slow pointers.
2. Reverse the second half of the linked list.
3. Compare the first half with the reversed second half.
4. Reverse the second half again to restore the original linked list.
5. Return whether the linked list is a palindrome.

### How It Works

Consider the following linked list:

```text
2 -> 4 -> 6 -> 4 -> 2 -> null
```

**Step 1: Find the middle**

Use two pointers:

- Slow pointer moves one node at a time.
- Fast pointer moves two nodes at a time.

When the fast pointer reaches the end, the slow pointer reaches node `4`, the first node of the second half.

**Step 2: Reverse the second half**

Before reversing:

```text
First half:  2 -> 4 -> 6
Second half: 4 -> 2
```

After reversing the second half:

```text
First half:           2 -> 4 -> 6
Reversed second half: 2 -> 4
```

**Step 3: Compare both halves**

Compare the node values:

```text
First half:           2 -> 4
Reversed second half: 2 -> 4
```

Both halves match, so the linked list is a palindrome.

**Step 4: Restore the original linked list**

Reverse the second half again:

```text
2 -> 4 -> 6 -> 4 -> 2 -> null
```

The linked list is now back in its original form.

### Algorithm

1. If the linked list is empty or contains only one node, return `true`.
2. Initialize `slow` and `fast` pointers at the head.
3. Move `slow` one step and `fast` two steps until the fast pointer reaches the end.
4. Reverse the second half starting from `slow`.
5. Store the head of the reversed second half so it can be restored later.
6. Compare the first half and reversed second half node by node.
7. If any values differ, mark the list as not a palindrome.
8. Reverse the second half again to restore the original linked list.
9. Return the comparison result.

### Java Solution

```java
public class Main {

    // Represents a node in the singly linked list
    static class Node {
        int value; // Stores the value of the node
        Node next; // Points to the next node

        // Constructor to initialize a node
        Node(int value) {
            this.value = value;
            this.next = null;
        }
    }

    // Checks whether the linked list is a palindrome
    public static boolean isPalindromicLinkedList(Node head) {

        // An empty list or a single-node list is always a palindrome
        if (head == null || head.next == null) {
            return true;
        }

        Node slow = head; // Slow pointer moves one node at a time
        Node fast = head; // Fast pointer moves two nodes at a time

        // Find the middle of the linked list
        while (fast != null && fast.next != null) {
            slow = slow.next; // Move slow pointer one step forward
            fast = fast.next.next; // Move fast pointer two steps forward
        }

        // Reverse the second half of the linked list
        Node headSecondHalf = reverse(slow);

        // Save the head of the reversed half for restoring the list
        Node copyHeadSecondHalf = headSecondHalf;

        // Assume the linked list is a palindrome initially
        boolean isPalindrome = true;

        // Compare the first half with the reversed second half
        Node current = head; // Starts comparison from the beginning

        while (headSecondHalf != null) {

            // If corresponding node values do not match
            if (current.value != headSecondHalf.value) {

                isPalindrome = false; // Mark the list as not a palindrome
                break; // Stop comparison because a mismatch was found
            }

            current = current.next; // Move to the next node in the first half
            headSecondHalf = headSecondHalf.next; // Move to the next node in the reversed half
        }

        // Reverse the second half again to restore the original linked list
        reverse(copyHeadSecondHalf);

        // Return the result after restoring the linked list
        return isPalindrome;
    }

    // Reverses a linked list and returns the new head
    public static Node reverse(Node head) {

        Node prev = null; // Stores the previous node
        Node current = head; // Starts from the given head node

        // Continue until all nodes have been reversed
        while (current != null) {

            Node next = current.next; // Save the next node before changing the link

            current.next = prev; // Reverse the current node's link

            prev = current; // Move prev one step forward
            current = next; // Move current to the saved next node
        }

        return prev; // New head of the reversed linked list
    }

    // Main method to test the solution
    public static void main(String[] args) {

        // Create the first linked list: 2 -> 4 -> 6 -> 4 -> 2
        Node head = new Node(2);
        head.next = new Node(4);
        head.next.next = new Node(6);
        head.next.next.next = new Node(4);
        head.next.next.next.next = new Node(2);

        // Check whether the first linked list is a palindrome
        System.out.println(
            "Is palindrome: " + isPalindromicLinkedList(head)
        ); // Output: true

        // Add another node to create: 2 -> 4 -> 6 -> 4 -> 2 -> 2
        head.next.next.next.next.next = new Node(2);

        // Check whether the updated linked list is a palindrome
        System.out.println(
            "Is palindrome: " + isPalindromicLinkedList(head)
        ); // Output: false
    }
}
```

### Output

```text
Is palindrome: true
Is palindrome: false
```

### Example Walkthrough

**Example 1: Palindrome linked list**

```text
2 -> 4 -> 6 -> 4 -> 2 -> null
```

After finding the middle and reversing the second half:

```text
First half:           2 -> 4 -> 6
Reversed second half: 2 -> 4
```

Comparison:

| First Half | Reversed Second Half | Match |
|---:|---:|---|
| 2 | 2 | Yes |
| 4 | 4 | Yes |

All corresponding values match.

**Result:** `true`

**Example 2: Not a palindrome**

```text
2 -> 4 -> 6 -> 4 -> 2 -> 2 -> null
```

After finding the middle and reversing the second half:

```text
First half:           2 -> 4 -> 6
Reversed second half: 2 -> 4 -> 2
```

Comparison:

| First Half | Reversed Second Half | Match |
|---:|---:|---|
| 2 | 2 | Yes |
| 4 | 4 | Yes |
| 6 | 2 | No |

A mismatch is found, so the linked list is not a palindrome.

**Result:** `false`

The second half is still reversed back before returning the result, even when a mismatch is found.

### Complexity Analysis

**Time Complexity: O(N)**

- Finding the middle takes O(N) time.
- Reversing the second half takes O(N) time.
- Comparing both halves takes O(N) time.
- Restoring the second half takes O(N) time.

These operations are performed sequentially, so the overall time complexity is O(N).

**Space Complexity: O(1)**

- We use only a fixed number of pointers and a boolean variable.
- We reverse the existing linked list nodes instead of creating another list.
- No additional data structure or recursion is used.

Therefore, the extra space complexity is O(1).

### Remember

- Use fast and slow pointers to find the middle of the linked list.
- Reverse the second half to compare values in forward order.
- Compare the first half with the reversed second half.
- Store the head of the reversed half so you can restore it later.
- Always restore the linked list, even when a mismatch is found.
- Reversing links modifies the original list temporarily, so restoring it is important.
- This approach achieves O(N) time and O(1) extra space.

### Pattern Takeaway

The Fast & Slow Pointers technique helps us find the middle of a linked list efficiently.

By combining it with linked list reversal, we can solve palindrome checking without using an additional array or stack.

**Key idea:** Find the middle, reverse the second half, compare both halves, and restore the original linked list.



### 6. Rearrange a LinkedList (Medium)

[LeetCode Problem](https://leetcode.com/problems/reorder-list/)

> Given the head of a singly linked list, rearrange the nodes so that the nodes from the second half are inserted alternately into the first half in reverse order.
>
> The linked list should be modified in-place without using any extra space.

### Examples

**Example 1:**

```text
Input:  2 -> 4 -> 6 -> 8 -> 10 -> 12 -> null
Output: 2 -> 12 -> 4 -> 10 -> 6 -> 8 -> null
```

**Example 2:**

```text
Input:  2 -> 4 -> 6 -> 8 -> 10 -> null
Output: 2 -> 10 -> 4 -> 8 -> 6 -> null
```

### Approach: Fast & Slow Pointers + Reversing a LinkedList

This problem is similar to the **Palindrome LinkedList** problem.

We can solve it by dividing the linked list into two halves, reversing the second half, and merging both halves alternately.

We follow three main steps:

1. Find the middle of the linked list using fast and slow pointers.
2. Reverse the second half of the linked list.
3. Merge the first half and reversed second half alternately.

This approach modifies the existing nodes instead of creating a new linked list.

### How It Works

Consider the following linked list:

```text
2 -> 4 -> 6 -> 8 -> 10 -> 12 -> null
```

**Step 1: Find the middle**

Use fast and slow pointers to find the middle node.

```text
First half:  2 -> 4 -> 6
Second half: 8 -> 10 -> 12
```

**Step 2: Reverse the second half**

Reverse the second half of the linked list:

```text
Before: 8 -> 10 -> 12 -> null

After:  12 -> 10 -> 8 -> null
```

Now we have:

```text
First half:           2 -> 4 -> 6
Reversed second half: 12 -> 10 -> 8
```

**Step 3: Merge both halves alternately**

Take one node from the first half, followed by one node from the reversed second half.

```text
2 -> 12 -> 4 -> 10 -> 6 -> 8 -> null
```

The rearrangement is complete.

### Algorithm

1. If the linked list is empty or contains only one node, return without making changes.
2. Initialize `slow` and `fast` pointers at the head.
3. Move `slow` one step and `fast` two steps until the fast pointer reaches the end.
4. Reverse the second half starting from `slow`.
5. Initialize two pointers:
   - `first` at the head of the original list.
   - `second` at the head of the reversed second half.
6. While both pointers are not null:
   - Save the next node of the first half.
   - Connect the first node to the second node.
   - Move the first pointer to its saved next node.
   - Save the next node of the second half.
   - Connect the second node to the first node.
   - Move the second pointer to its saved next node.
7. Set the remaining next pointer to null to terminate the rearranged list.

### Java Solution

```java
public class Main {

    // Represents a node in the singly linked list
    static class Node {
        int value; // Stores the value of the node
        Node next; // Points to the next node

        // Constructor to initialize a node
        Node(int value) {
            this.value = value;
            this.next = null;
        }
    }

    // Rearranges the linked list in the required order
    public static void reorder(Node head) {

        // An empty list or a single-node list needs no rearrangement
        if (head == null || head.next == null) {
            return;
        }

        Node slow = head; // Slow pointer moves one node at a time
        Node fast = head; // Fast pointer moves two nodes at a time

        // Find the middle of the linked list
        while (fast != null && fast.next != null) {
            slow = slow.next; // Move slow pointer one step forward
            fast = fast.next.next; // Move fast pointer two steps forward
        }

        // Reverse the second half of the linked list
        Node second = reverse(slow);

        // Start traversing the first half from the head
        Node first = head;

        // Merge both halves alternately
        while (second.next != null) {

            Node temp1 = first.next; // Save the next node of the first half
            Node temp2 = second.next; // Save the next node of the second half

            first.next = second; // Connect the first node to the second node
            second.next = temp1; // Connect the second node to the next first-half node

            first = temp1; // Move to the next node in the first half
            second = temp2; // Move to the next node in the second half
        }
    }

    // Reverses a linked list and returns its new head
    public static Node reverse(Node head) {

        Node prev = null; // Stores the previous node
        Node current = head; // Starts from the given head node

        // Continue until all nodes have been reversed
        while (current != null) {

            Node next = current.next; // Save the next node before changing the link

            current.next = prev; // Reverse the current node's link

            prev = current; // Move prev one step forward
            current = next; // Move current to the saved next node
        }

        return prev; // Return the new head of the reversed list
    }

    // Prints all nodes of the linked list
    public static void printList(Node head) {

        Node current = head; // Start traversing from the head

        // Visit every node until the end of the list
        while (current != null) {

            System.out.print(current.value + " "); // Print the current node value

            current = current.next; // Move to the next node
        }

        System.out.println("null"); // Mark the end of the linked list
    }

    // Main method to test the solution
    public static void main(String[] args) {

        // Create the first linked list: 2 -> 4 -> 6 -> 8 -> 10 -> 12
        Node head1 = new Node(2);
        head1.next = new Node(4);
        head1.next.next = new Node(6);
        head1.next.next.next = new Node(8);
        head1.next.next.next.next = new Node(10);
        head1.next.next.next.next.next = new Node(12);

        // Rearrange the first linked list
        reorder(head1);

        // Print the rearranged first linked list
        printList(head1); // Output: 2 12 4 10 6 8 null

        // Create the second linked list: 2 -> 4 -> 6 -> 8 -> 10
        Node head2 = new Node(2);
        head2.next = new Node(4);
        head2.next.next = new Node(6);
        head2.next.next.next = new Node(8);
        head2.next.next.next.next = new Node(10);

        // Rearrange the second linked list
        reorder(head2);

        // Print the rearranged second linked list
        printList(head2); // Output: 2 10 4 8 6 null
    }
}
```

### Output

```text
2 12 4 10 6 8 null
2 10 4 8 6 null
```

### Example Walkthrough

**Example 1: Even number of nodes**

```text
Input:
2 -> 4 -> 6 -> 8 -> 10 -> 12 -> null
```

After finding the middle and reversing the second half:

```text
First half:           2 -> 4 -> 6
Reversed second half: 12 -> 10 -> 8
```

Merge alternately:

| Step | First Half Node | Second Half Node | Result |
|---|---:|---:|---|
| 1 | 2 | 12 | 2 -> 12 |
| 2 | 4 | 10 | 2 -> 12 -> 4 -> 10 |
| 3 | 6 | 8 | 2 -> 12 -> 4 -> 10 -> 6 -> 8 |

**Result:**

```text
2 -> 12 -> 4 -> 10 -> 6 -> 8 -> null
```

**Example 2: Odd number of nodes**

```text
Input:
2 -> 4 -> 6 -> 8 -> 10 -> null
```

After finding the middle and reversing the second half:

```text
First half:           2 -> 4 -> 6
Reversed second half: 10 -> 8 -> 6
```

The middle node is shared between the two portions in this implementation. The merge loop uses `second.next != null` so that the shared middle node is not inserted twice.

**Result:**

```text
2 -> 10 -> 4 -> 8 -> 6 -> null
```

### Complexity Analysis

**Time Complexity: O(N)**

- Finding the middle takes O(N) time.
- Reversing the second half takes O(N) time.
- Merging both halves takes O(N) time.

All operations are performed sequentially, so the overall time complexity is O(N).

**Space Complexity: O(1)**

- We use only a fixed number of pointers.
- No additional linked list, array, or stack is created.
- The existing nodes are rearranged in-place.

Therefore, the extra space complexity is O(1).

### Remember

- First, find the middle using fast and slow pointers.
- Reverse the second half of the linked list.
- Merge both halves by alternating nodes.
- Save the next pointers before changing links to avoid losing the remaining nodes.
- Handle odd and even linked lists correctly.
- Use existing nodes instead of creating new ones.
- This approach modifies the linked list in-place with O(N) time and O(1) extra space.

### Pattern Takeaway

The Fast & Slow Pointers technique helps us find the middle of a linked list efficiently.

Combining it with linked list reversal allows us to rearrange nodes without using additional space.

**Key idea:** Find the middle, reverse the second half, and merge both halves alternately.



### 7. Cycle in a Circular Array (Hard)

[LeetCode Problem](https://leetcode.com/problems/circular-array-loop/)

> Given an array containing positive and negative numbers, determine whether the array contains a cycle.
>
> - If a number is positive, move forward by that many indices.
> - If a number is negative, move backward by that many indices.
> - The array is circular, so moving beyond either end wraps around to the other end.
> - A valid cycle must contain more than one element.
> - All movements in a valid cycle must follow the same direction. A cycle cannot contain both forward and backward movements.

### Examples

**Example 1:**

```text
Input:  [1, 2, -1, 2, 2]
Output: true

Explanation:
0 -> 1 -> 3 -> 0
```

**Example 2:**

```text
Input:  [2, 2, -1, 2]
Output: true

Explanation:
1 -> 3 -> 1
```

**Example 3:**

```text
Input:  [2, 1, -1, -2]
Output: false

Explanation:
The array does not contain a valid cycle.
```

### Approach: Fast & Slow Pointers

This problem involves finding a cycle in a circular array, so we can use the **Fast & Slow Pointers** technique.

We start from each index and try to find a valid cycle using two pointers:

- **Slow Pointer:** Moves one step at a time.
- **Fast Pointer:** Moves two steps at a time.

However, unlike a normal linked list cycle problem, we need to handle two additional conditions:

1. **Direction must remain the same:** A cycle cannot contain both positive and negative movements.
2. **Cycle must contain more than one element:** An element pointing back to itself is not considered a valid cycle.

We use a helper method called `findNextIndex()` to calculate the next index while checking these conditions.

### How It Works

Consider the following array:

```text
[1, 2, -1, 2, 2]
```

**Step 1: Start from index 0**

The value at index 0 is `1`, so we move forward.

```text
Index:  0  1   2  3  4
Value:  1  2  -1  2  2
```

**Step 2: Follow the next indices**

- Index 0: Value is `1`, so move to index 1.
- Index 1: Value is `2`, so move to index 3.
- Index 3: Value is `2`, so move to index 0.

We get:

```text
0 -> 1 -> 3 -> 0
```

A cycle is detected.

All movements are forward, and the cycle contains three elements.

**Result:** `true`

### Algorithm

1. Iterate through every index of the array.
2. Determine the direction using the value at the starting index:
   - Positive or zero means forward.
   - Negative means backward.
3. Initialize both `slow` and `fast` pointers at the current index.
4. Move the slow pointer one step using `findNextIndex()`.
5. Move the fast pointer one step using `findNextIndex()`.
6. Move the fast pointer one additional step if its position is valid.
7. Stop searching from the current starting index if:
   - Either pointer reaches `-1`, indicating an invalid movement.
   - The direction changes.
   - A pointer points back to itself, creating a one-element cycle.
8. If the slow and fast pointers meet at a valid index, return `true`.
9. If no valid cycle is found after checking every starting index, return `false`.

### Java Solution

```java
public class Main {

    // Checks whether the circular array contains a valid cycle
    public static boolean circularArrayLoopExists(int[] arr) {

        // Get the total number of elements in the array
        int n = arr.length;

        // Try to find a cycle starting from every index
        for (int i = 0; i < n; i++) {

            // Determine whether the movement is forward or backward
            boolean isForward = arr[i] >= 0;

            Node:
            {
                // Initialize slow and fast pointers at the current index
                int slow = i; // Slow pointer moves one step at a time
                int fast = i; // Fast pointer moves two steps at a time

                // Use fast and slow pointers to detect a cycle
                while (true) {

                    // Move the slow pointer one step forward
                    slow = findNextIndex(arr, isForward, slow);

                    // Move the fast pointer one step forward
                    fast = findNextIndex(arr, isForward, fast);

                    // Move the fast pointer one more step if valid
                    if (fast != -1) {
                        fast = findNextIndex(arr, isForward, fast);
                    }

                    // Stop if either pointer reaches an invalid position
                    if (slow == -1 || fast == -1) {
                        break;
                    }

                    // A meeting means a cycle has been detected
                    if (slow == fast) {
                        return true;
                    }
                }
            }
        }

        // No valid cycle was found
        return false;
    }

    // Calculates the next index while checking direction and self-loops
    public static int findNextIndex(
        int[] arr, boolean isForward, int currentIndex) {

        // Check the direction of the current element
        boolean direction = arr[currentIndex] >= 0;

        // Stop if the movement direction changes
        if (isForward != direction) {
            return -1;
        }

        // Calculate the next index using circular movement
        int n = arr.length; // Stores the array length

        // Use long to avoid integer overflow during index calculation
        long next = (long) currentIndex + arr[currentIndex];

        // Apply modulo to wrap the index around the circular array
        int nextIndex = (int) ((next % n + n) % n);

        // A cycle containing only one element is invalid
        if (nextIndex == currentIndex) {
            return -1;
        }

        // Return the calculated next index
        return nextIndex;
    }

    // Main method to test the solution
    public static void main(String[] args) {

        // Example 1: Contains a valid forward cycle
        int[] arr1 = {1, 2, -1, 2, 2};

        // Check whether the first array contains a valid cycle
        System.out.println(circularArrayLoopExists(arr1));
        // Output: true

        // Example 2: Contains a valid forward cycle
        int[] arr2 = {2, 2, -1, 2};

        // Check whether the second array contains a valid cycle
        System.out.println(circularArrayLoopExists(arr2));
        // Output: true

        // Example 3: Does not contain a valid cycle
        int[] arr3 = {2, 1, -1, -2};

        // Check whether the third array contains a valid cycle
        System.out.println(circularArrayLoopExists(arr3));
        // Output: false
    }
}
```

### Output

```text
true
true
false
```

### Example Walkthrough

**Example 1:**

```text
Input: [1, 2, -1, 2, 2]
```

Start from index `0`.

| Current Index | Value | Next Index |
|---:|---:|---:|
| 0 | 1 | 1 |
| 1 | 2 | 3 |
| 3 | 2 | 0 |

The sequence becomes:

```text
0 -> 1 -> 3 -> 0
```

The slow and fast pointers eventually meet.

- The cycle contains three elements.
- All movements are forward.

**Result:** `true`

**Example 2:**

```text
Input: [2, 2, -1, 2]
```

Start from index `1`.

| Current Index | Value | Next Index |
|---:|---:|---:|
| 1 | 2 | 3 |
| 3 | 2 | 1 |

The sequence becomes:

```text
1 -> 3 -> 1
```

- The cycle contains two elements.
- Both movements are forward.

**Result:** `true`

**Example 3:**

```text
Input: [2, 1, -1, -2]
```

Consider starting from index `0`.

```text
0 -> 2
```

At index `2`, the value is `-1`, which changes the direction from forward to backward.

The search stops because a valid cycle cannot contain both directions.

Other starting positions also fail to produce a valid cycle.

**Result:** `false`

### Understanding the Helper Method: findNextIndex()

The helper method is important because it handles three things:

**1. Direction checking**

```java
boolean direction = arr[currentIndex] >= 0;

if (isForward != direction) {
    return -1;
}
```

If the current element has a different direction from the starting element, the movement is invalid.

**2. Circular index calculation**

```java
long next = (long) currentIndex + arr[currentIndex];

int nextIndex = (int) ((next % n + n) % n);
```

The modulo operation allows us to wrap around the array.

For example, consider:

```text
arr = [2, 2, -1, 2]
```

If we are at index `3` and move forward by `2`:

```text
nextIndex = (3 + 2) % 4
          = 1
```

For backward movement, consider:

```text
arr = [-2, 1, 1, 1]
```

If we are at index `0` and move backward by `2`:

```text
nextIndex = (0 - 2) % 4
          = -2 % 4
          = -2
```

Since the index cannot be negative, we wrap it around:

```text
nextIndex = (-2 + 4) % 4
          = 2
```

**3. Single-element cycle checking**

```java
if (nextIndex == currentIndex) {
    return -1;
}
```

If the next index is the same as the current index, we have a one-element cycle.

Such a cycle is invalid, so we return `-1`.

### Complexity Analysis

**Time Complexity: O(N²)**

- We iterate through every element of the array.
- For each starting index, we use fast and slow pointers to search for a cycle.
- In the worst case, a traversal can take O(N) time.
- Since we may start a new traversal from each of the N indices, the total time complexity is O(N²).

**Space Complexity: O(1)**

- We use only a fixed number of variables and pointers.
- No additional array or data structure is created.
- Therefore, the extra space complexity is O(1).

### An Alternate Approach: Optimized O(N) Time

In the original approach, we may evaluate the same indices multiple times while searching for cycles from different starting positions.

We can improve the time complexity by keeping track of the indices that have already been processed.

Use an additional state array:

- `0`: Index has not been processed.
- `1`: Index is part of the current traversal.
- `2`: Index has already been completely processed.

For each starting index:

1. Skip indices that have already been processed.
2. Follow the next indices while maintaining the same direction.
3. Mark visited indices as part of the current traversal.
4. If we reach an index marked `1`, we have found a cycle in the current traversal.
5. Check that the cycle contains more than one element.
6. Mark the traversed indices as completely processed before moving to the next starting index.

This avoids repeatedly exploring the same paths.

**Optimized Complexity:**

- Time Complexity: O(N), because each index is processed a constant number of times.
- Space Complexity: O(N), because we use an additional state array.

The original fast and slow pointer approach is preferable when constant extra space is required.

### Remember

- Use Fast & Slow Pointers to detect cycles in a circular array.
- Positive numbers represent forward movement.
- Negative numbers represent backward movement.
- A valid cycle must follow only one direction.
- A cycle must contain more than one element.
- Use modulo to handle circular movement.
- Return `-1` when a movement changes direction or creates a one-element cycle.
- The original approach uses O(N²) time and O(1) extra space.
- An optimized approach can achieve O(N) time using O(N) extra space.

### Pattern Takeaway

The Fast & Slow Pointers technique is not limited to linked lists. It can also detect cycles in arrays when each element determines the next position.

**Key idea:** Treat each array index as a node, use the array values to determine the next position, and apply cycle detection while checking direction and cycle length.

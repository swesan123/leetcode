## Break Problem Down in Words
Given an integer array `nums`, return `True` if any value appears more than once in the array, otherwise return `False`.  

We have an array `nums` that contains integers, e.g., `[1, 2, 3, 4, 5]`.  
We need to output a boolean value (`True` or `False`).  
We are checking if **any element repeats**, which involves **iteration** (for loop) and **comparison**.  
Since the output is a boolean, this will include a **conditional check** (`if` statement).  

---

## Write brute-force solution in pseudo code
```pseudo
nums = integer array

for i in range(0, len(nums)):
    for j in range(i + 1, len(nums)):
        if nums[i] == nums[j]:
            return True  # duplicate found
return False  # no duplicates
```

---

## Initial Thoughts
If I got stuck, where did I get stuck or go wrong?  
What hints or patterns did I recognize?

- Initially thought about comparing every element using nested loops.  
- Realized this would take too long (O(n²)).  
- Recognized that the problem deals with **uniqueness**, which suggests using a **hash-based structure** like a set or dictionary for faster lookups.  

---

## Final Approach / Key Idea
```python
def hasDuplicate(nums: List[int]) -> bool:
    seen = {}
    for n in nums:
        if n in seen:
            return True
        seen[n] = 1
    return False
```

Clear explanation of the correct solution:  
We iterate through `nums`, tracking each number in a dictionary.  
If a number is already present, that means it has appeared before, so we return `True`.  
If the loop finishes without finding a duplicate, return `False`.  

Describe the **algorithmic steps**:  
1. Initialize an empty dictionary `seen`.  
2. Iterate through each value in `nums`.  
3. If the number already exists in `seen`, return `True`.  
4. Otherwise, add the number to `seen` with a value of `1`.  
5. If the loop completes, return `False`.  

Mention **trade-offs** (e.g., time vs. space):  
- Time Complexity: O(n) — we loop through the array once.  
- Space Complexity: O(n) — we store up to all elements in the dictionary.  
- Using a hash map trades space for speed compared to the O(n²) brute-force method.  

---

## Pattern Recognition
**Pattern Name:** Hashing / Uniqueness Pattern  

**Why this fits:**  
We use the property of hash-based structures (like sets or dictionaries) that store unique keys.  
This makes it easy to detect duplicates efficiently.  

**How to recognize this pattern in other problems:**  
If the problem involves checking for duplicates, uniqueness, or frequency of elements in a collection, it’s likely a **hashing pattern** problem.  

**Common Traits:**  
- The prompt mentions phrases like “appears more than once,” “unique,” or “distinct.”  
- A direct comparison approach feels too slow (nested loops).  
- Data structure choice (set or dict) drastically reduces runtime.  

---

## Reflection / Takeaways
- Learned to identify problems involving **uniqueness checks** as hash-based pattern problems.  
- Mistake: originally thought `{}` represented a list — it’s a dictionary; sets are created with `set()`.  
- Key insight: whenever you’re verifying duplicates or uniqueness, think **O(1) lookups** with hash-based structures instead of nested loops.
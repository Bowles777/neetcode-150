# Contributing

## Adding a New Solution

### 1. Find the right folder

Solutions live in the category folder that matches the NeetCode roadmap:

```
arrays-hashing/
two-pointers/
sliding-window/
stack/
binary-search/
linked-list/
trees/
tries/
heap-priority-queue/
backtracking/
graphs/
advanced-graphs/
1d-dynamic-programming/
2d-dynamic-programming/
greedy/
intervals/
math-geometry/
bit-manipulation/
```

### 2. Create a problem subfolder

Each problem gets its own subfolder named in **kebab-case** matching the problem name:

```
arrays-hashing/two-sum/
arrays-hashing/group-anagrams/
linked-list/merge-k-sorted-lists/
```

You can solve the same problem in multiple languages — all language files live in the same subfolder:

```
arrays-hashing/two-sum/
├── two-sum.ts
├── TwoSum.java
└── two-sum.py
```

### 3. Name your file

Use the language-specific naming convention:

| Language | Convention | Example |
|----------|-----------|---------|
| TypeScript | kebab-case | `two-sum.ts` |
| Java | PascalCase (matches public class) | `TwoSum.java` |
| Python | kebab-case | `two-sum.py` |

### 4. Use the solution template

Every solution file must start with the appropriate header comment.

**TypeScript** (`two-sum.ts`):
```typescript
/*
 * Problem: [name]
 * Difficulty: [Easy/Medium/Hard]
 * Link: [leetcode url]
 *
 * Approach: [one line explanation]
 * Time: O(?) | Space: O(?)
 */

// solution code here
```

**Java** (`TwoSum.java`):
```java
/**
 * Problem: [name]
 * Difficulty: [Easy/Medium/Hard]
 * Link: [leetcode url]
 *
 * Approach: [one line explanation]
 * Time: O(?) | Space: O(?)
 */
public class TwoSum {
    // solution code here
}
```

**Python** (`two-sum.py`):
```python
"""
Problem: [name]
Difficulty: [Easy/Medium/Hard]
Link: [leetcode url]

Approach: [one line explanation]
Time: O(?) | Space: O(?)
"""

# solution code here
```

**Example (TypeScript):**

```typescript
/*
 * Problem: Two Sum
 * Difficulty: Easy
 * Link: https://leetcode.com/problems/two-sum/
 *
 * Approach: Use a hash map to store complement → index, check on each pass.
 * Time: O(n) | Space: O(n)
 */

function twoSum(nums: number[], target: number): number[] {
  const map = new Map<number, number>();
  for (let i = 0; i < nums.length; i++) {
    const complement = target - nums[i];
    if (map.has(complement)) return [map.get(complement)!, i];
    map.set(nums[i], i);
  }
  return [];
}
```

### 5. Update the category README

Open the category folder's `README.md` and replace the `-` in the appropriate language column with a link to the solution file:

```markdown
| - | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | [TS](./two-sum/two-sum.ts) | - | - |
```

If you solve it in multiple languages:

```markdown
| - | [Two Sum](https://leetcode.com/problems/two-sum/) | Easy | [TS](./two-sum/two-sum.ts) | [Java](./two-sum/TwoSum.java) | [Py](./two-sum/two-sum.py) |
```

### 6. Update the root README

In the root `README.md`:

1. Update the language breakdown line at the top (e.g. `TypeScript: 1 | Java: 0 | Python: 0 | Total: 1/150`)
2. Increment the Progress table count for the relevant category
3. Fill in the correct language column link for the problem row:
   ```markdown
   | 3 | [Two Sum](...) | Arrays & Hashing | Easy | [TS](./arrays-hashing/two-sum/two-sum.ts) | - | - | |
   ```

### 7. Commit

Use this exact commit message format:

```
solve: problem-name (category) [lang]
```

**Examples:**

```
solve: two-sum (arrays-hashing) [ts]
solve: two-sum (arrays-hashing) [java]
solve: two-sum (arrays-hashing) [python]
solve: merge-k-sorted-lists (linked-list) [ts]
solve: word-search-ii (tries) [python]
```

No period at the end. Use the kebab-case folder name as the category. Use `ts`, `java`, or `python` as the lang tag.

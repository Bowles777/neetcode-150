# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Setup (one-time)

```bash
# TypeScript
npm install -g typescript ts-node

# Java: requires JDK 11+
# Python: requires Python 3.8+
```

## Running Solutions

```bash
# Type-check TypeScript files
npx tsc --noEmit

# Run a TypeScript solution
npx ts-node arrays-hashing/two-sum/two-sum.ts

# Run a Java solution
javac arrays-hashing/two-sum/TwoSum.java && java -cp arrays-hashing/two-sum TwoSum

# Run a Python solution
python arrays-hashing/two-sum/two-sum.py
```

No test framework is set up — solutions are standalone files.

## Architecture

This repo is a flat collection of solutions organized by NeetCode category. Each category is a top-level folder:

```
arrays-hashing/    two-pointers/      sliding-window/    stack/
binary-search/     linked-list/       trees/             tries/
heap-priority-queue/  backtracking/   graphs/            advanced-graphs/
1d-dynamic-programming/  2d-dynamic-programming/  greedy/  intervals/
math-geometry/     bit-manipulation/
```

Within each category, every problem gets its own subfolder named in kebab-case. Language files live inside that subfolder.

```
arrays-hashing/
├── two-sum/
│   ├── two-sum.ts
│   ├── TwoSum.java
│   └── two-sum.py
└── group-anagrams/
    └── group-anagrams.ts
```

There is no build output, no shared library, and no entry point — `noEmit: true` in `tsconfig.json` means tsc is used for type-checking only.

## Adding a Solution

1. Create `<category>/<problem-name>/` folder in kebab-case (e.g. `arrays-hashing/two-sum/`)
2. Create the language file inside that folder using the appropriate template below
3. Update the category `README.md` — replace `-` with a link in the correct language column
4. Update the root `README.md`:
   - Increment the solved count in the Progress table and language breakdown line
   - Fill the correct language column link in the All Problems table
5. Commit: `solve: problem-name (category) [lang]`

### File naming conventions

- TypeScript: `two-sum.ts` (kebab-case)
- Java: `TwoSum.java` (PascalCase matching public class name)
- Python: `two-sum.py` (kebab-case)

### Required file headers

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
```

## TypeScript Config

- Target: ES2020, module: CommonJS, lib: ES2020 (no DOM types)
- `strict: true`, `noImplicitReturns: true`, `noFallthroughCasesInSwitch: true`
- `noUnusedLocals` and `noUnusedParameters` are off (common in competitive-style solutions)
- `noEmit: true` — compile for type-checking only

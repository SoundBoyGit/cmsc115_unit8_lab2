# Reflection – AI Number Program Lab

##  Student Name:
Miguel Ortiz

##  GitHub Repository Link:
https://github.com/SoundBoyGit/cmsc115_unit8_lab2

## Iteration 1

What the AI code does:
-It adds up every number in the array and returns the total.

Tests passed/failed:
-1 passed (testSingleValue), 3 failed (testBasicArray, testNegativeNumbers, testEmptyArray).

What surprised you:
-The prompt never said what "result" meant, so the AI guessed a sum. The tests actually expected the largest value.

Commit message:
-Iteration 1: AI-generated implementation

---

## Iteration 2

What changed:
-The method now tracks the largest value instead of adding everything up.

What improved:
- testBasicArray, testNegativeNumbers, and testSingleValue now pass.

What still failed and why:
-testEmptyArray fails because the code reads values[0] right away, which crashes when the array is empty.

Commit message:
-Iteration 2: largest value implementation

---

## Iteration 3

Final behavior:
-It returns the largest value in the array, or Integer.MIN_VALUE if the array is empty.

What was fixed:
-I added a check for an empty array before reading values[0], so it no longer crashes.

What you learned:
-Vague prompts get vague code. Being specific about the goal and the edge cases got correct results, and the tests showed exactly what was still missing.

Commit message:
-Iteration 3: final version passing all tests

---

## Final Reflection

- How did AI responses change across prompts?
The first prompt was vague, so the AI guessed a sum. More specific prompts produced code that matched what the tests expected.
- How did testing affect your changes?
  The failing tests showed exactly which cases were wrong, so each change had a clear target.
- What did version control help you understand?
  Each commit saved one step, so I could see how the code improved from iteration to iteration.
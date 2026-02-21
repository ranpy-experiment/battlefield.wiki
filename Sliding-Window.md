# Sliding Window Pattern

## When to Use
- Contiguous subarray/substring
- Optimize brute force nested loops

---

## Common Signals
- "Longest/Shortest substring"
- "Subarray with condition"
- "At most K distinct"

---

## Generic Template

while (right < n):
    add element
    while (invalid):
        remove left
    update answer

---

## Problems Using This Pattern
- Two Sum (variant)
- Longest Substring Without Repeating
- Minimum Window Substring
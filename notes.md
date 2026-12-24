# Lab 9 notes

## Task 1: arrays

1. What does unset() leave behind in the keys of an indexed array? A gap. The other keys keep their numbers (0 and 2 after removing 1); array_values() renumbers them.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? array_filter keeps the original keys, and the matching records were at positions 2, 3 and 4. array_values() gives a fresh list.

3. What is the PHP equivalent of JavaScript's map, filter and reduce? array_map, array_filter and array_reduce.

4. What does usort need as its second argument, and what does <=> return? A comparison function for two items. <=> returns -1, 0 or 1 when the left side is smaller, equal or larger.

5. Why is an array of records the same shape as JSON? A PHP list maps to a JSON array and each associative array maps to a JSON object.

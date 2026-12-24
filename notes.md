# Lab 9 notes

## Task 1: arrays

1. What does unset() leave behind in the keys of an indexed array? A gap. The other keys keep their numbers (0 and 2 after removing 1); array_values() renumbers them.

2. Why did array_filter print keys 2, 3, 4? How do I get a fresh list? array_filter keeps the original keys, and the matching records were at positions 2, 3 and 4. array_values() gives a fresh list.

3. What is the PHP equivalent of JavaScript's map, filter and reduce? array_map, array_filter and array_reduce.

4. What does usort need as its second argument, and what does <=> return? A comparison function for two items. <=> returns -1, 0 or 1 when the left side is smaller, equal or larger.

5. Why is an array of records the same shape as JSON? A PHP list maps to a JSON array and each associative array maps to a JSON object.

## Task 2: storage

1. What does LOCK_EX do and why does a web application need it? It takes an exclusive lock while writing, so two requests cannot write the file at the same moment.

2. What does loadEvents return when the file is damaged? Why not let the error show? An empty array. The page keeps working and visitors do not see server details.

3. Why is the data folder blocked with .htaccess? So nobody can download events.json (it holds email addresses) by typing its address.

4. What did the test page print for each row? Before, next id, saved, during, found, restored, after: 6, 7, yes, 7, yes, yes, 6.
   Experiment, last ] deleted: 0, 1, yes, 1, yes, yes, 0. Experiment, file renamed: 0, 1, yes, 1, yes, yes, 0. No crash in either; the file was restored afterwards.

5. What would happen to the data if two visitors saved at the same instant without a lock? The writes could mix and damage the file, or one save could overwrite the other.

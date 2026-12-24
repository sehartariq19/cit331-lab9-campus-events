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

## Task 3: list

| Address | Events shown |
|---|---|
| category=Workshop | 2 |
| when=upcoming | 4 |
| when=past | 2 |
| q=lab | 3 |
| category=Talk&when=past | 0 |

An unknown category (<script>) is ignored. msg=added shows the message; an unknown msg shows nothing.

1. What does `use ($category, $when, $q, $today)` do in the filter function? It passes those outside variables into the anonymous function.

2. Why is the date compared as a string ("2027-01-12" < "2027-02-01") and why does this work? In YYYY-MM-DD form the largest unit comes first and the digits are zero-padded, so text order is date order.

3. Why are the flash messages looked up in an array instead of printed? Only known messages can appear. Printing $_GET["msg"] directly would let a crafted link inject script (XSS).

4. Which array functions calculate the statistics? count, array_filter, array_sum, array_column and array_count_values.

## Task 4: add

1. What is Post-Redirect-Get and which problem does it solve? A successful POST is answered with a redirect to a GET page, so refreshing does not save the event twice.

2. Which function validated the seats? What does it return for "ten"? filter_var with FILTER_VALIDATE_INT and a range of 1 to 500. It returns false.

3. How is the date validated (two checks)? It must be a real YYYY-MM-DD date (parsed and formatted back to the same text) and it must not be in the past.

4. What was the message when I changed the category value in DevTools? "Choose a category from the list." (tested by posting the value Hacking). in_array with true accepts only exact values from the list.

5. Where should text be escaped: when it is saved or when it is printed? Why? When printed. The stored data stays as written, and each output format needs its own escaping.

## Task 5: delete and export

| Address | Status | What the page shows |
|---|---|---|
| events.php | 200 | The events list |
| delete.php (typed in the address bar) | 405 | 405 Method Not Allowed: use the Delete button |
| nonexistent.php | 404 | Not Found |
| data/events.json | 403 expected, confirm on XAMPP | Forbidden (Apache .htaccess rule) |
| export.php | 200 | The CSV file downloads |

1. Why must delete use POST? Links can be prefetched, followed by crawlers or hidden in images, so a GET must never change data.

2. What do the two headers in export.php do? Content-Type says the response is CSV; Content-Disposition makes the browser download it under the given file name.

3. Why does delete.php use basename() before unlink()? It removes any folder part, so only a file inside uploads can be deleted.

4. What does fputcsv do for a value that contains a comma? It puts the value in double quotes, so it stays in one cell.

## Task 6: upload

| Test | Result |
|---|---|
| Normal PNG | Accepted, thumbnail shown, saved under a random name; file removed when the event was deleted |
| File over 1 MB | Refused: The poster must be smaller than 1 MB. |
| fake.jpg (really text) | Refused: The poster must be a real JPG, PNG or WEBP image. |
| shell.png (really PHP) | Refused: The poster must be a real JPG, PNG or WEBP image. |

1. Why is the real type checked with finfo and not with the file name or the browser's type? The visitor controls the name and the declared type; finfo reads the file content.

2. Why does the file get a random name? It prevents overwriting other files and removes dangerous names or paths.

3. What does .htaccess in uploads protect against? Running a script that reached the folder, and listing the folder's files.

4. Which PHP settings limit upload size? upload_max_filesize and post_max_size in php.ini.

## Task 7: attack table

| # | What I did | What happened | Code that stopped it |
|---|---|---|---|
| 1 | Added title `<img src=x onerror=alert(1)>` | Shown as text, no alert | e() in events.php |
| 2 | Opened events.php?q=`<script>alert(1)</script>` | Shown as text in the search box | `e($q)` on the search box value |
| 3 | Opened delete.php directly | 405, no data changed | REQUEST_METHOD check |
| 4 | POSTed id=abc to delete.php | "That event does not exist", no data changed | filter_var(FILTER_VALIDATE_INT) |
| 5 | Uploaded an image over 1 MB | The poster must be smaller than 1 MB. Nothing saved | $file["size"] > 1_000_000 |
| 6 | Uploaded a text file renamed to .png | The poster must be a real JPG, PNG or WEBP image. Nothing saved | finfo and getimagesize() |
| 7 | Open data/events.json and uploads/ (needs Apache, confirm on XAMPP) | Expected: 403 and refused listing | data/.htaccess, Options -Indexes |
| 8 | Opened api/events.php?id=1%20OR%201=1 | 404 JSON error | filter_var on id |

Something I would still improve: CSRF tokens for the forms, a login for the admin pages and a real database.


# Data Parser Module

This module provides functions for parsing and manipulating data files.

## `strreversechar` Function

```c
char* strreversechar(char *ptr, char target);


Searches a string backwards for a specific character.

### Parameters

* `ptr`: A pointer to the character from which to start searching backwards.
* `target`: The character to search for.

### Returns

* A pointer to the first occurrence of the target character found, or NULL if the character is not found.

```
# `addTaskFile` Function

```c
void addTaskFile(char* task, char* header);
```

This C function `addTaskFile` appends a new task to a specific data file (`data/kmb.dat`), seemingly designed to manage a task list. Let's break down the code step-by-step:

**1. File Handling and Buffering**

* `snprintf(filename, sizeof(filename), "%s/%s", program_directory, "data/kmb.dat");`: Constructs the full path to the data file using the `program_directory` (likely a global variable) and a relative path.
* `FILE *fptr = fopen(filename, "rb+");`: Opens the file in binary read/write mode (`rb+`). This allows both reading and modifying the file.
* `fseek(fptr, 0, SEEK_END); fileSize = ftell(fptr); fseek(fptr, 0, SEEK_SET);`:  This sequence determines the file size. It moves the file pointer to the end (`SEEK_END`), gets the position (which is the size), and resets the pointer to the beginning (`SEEK_SET`).
* `char *buffer = (char *)malloc(fileSize + 1);`: Dynamically allocates memory to store the entire file content plus a null terminator (`\0`) for string operations.
* `fread(buffer, 1, fileSize, fptr); buffer[fileSize] = '\0';`: Reads the file content into the `buffer` and adds the null terminator.

**2. Parsing and Finding Insertion Point**

* `strstr(buffer, "HEADER"); strchr(headerTag, ']'); strstr(headerEnd, header);`: This series of string functions locates the section in the file corresponding to the provided `header`. It first finds "HEADER", then the closing bracket (`]`) of the header tag, and finally the specific `header` within.
* `strchr(lastHeader, ']'); strchr(lastHeader, '['); strchr(lastHeader, '}');`:  Finds the closing bracket (`]`), opening bracket (`[`), and closing curly brace (`}`) within the located header section.
* The `while` loop skips any whitespace or newline characters after the opening bracket (`[`) to find the actual start of the task list.
* The `if(openingBracket == lastClosingBracket)` condition checks if the task list is empty (i.e., only the brackets `` are present). If empty, the new task is inserted directly before the closing bracket. Otherwise, it's inserted before the closing curly brace.

**3. Inserting the Task**

* `snprintf(new_str, strlen(task)+5, ",\n\t\t%s", task); task = new_str;`: Formats the new `task` string to include a comma, newline, and tabs for proper formatting within the data file.
* `position = insertion - buffer;`: Calculates the exact position (offset) where the new task should be inserted within the `buffer`.
* `malloc(newSize); memcpy(newBuffer, buffer, position); memcpy(newBuffer + position, task, taskLen); memcpy(newBuffer + position + taskLen, buffer + position, fileSize - position);`:  Allocates a new buffer (`newBuffer`) large enough to hold the original content plus the new task. Then, it copies the original content up to the insertion point, adds the new task, and copies the remaining original content.

**4. Writing Back and Cleanup**

* `fseek(fptr, 0, SEEK_SET); fwrite(newBuffer, 1, newSize, fptr); fflush(fptr); fclose(fptr);`:  Moves the file pointer back to the beginning, writes the entire `newBuffer` to the file, flushes the stream to ensure data is written, and closes the file.
* `free(newBuffer); free(buffer);`: Releases the dynamically allocated memory for both buffers.

**In essence,** this function reads a structured data file, parses it to find the correct location, inserts a new task with proper formatting, and writes the updated data back to the file.

**Important Notes:**

* The code assumes a specific structure for the data file. If the file format is different, the parsing logic might fail.
* Error handling is present for file opening and memory allocation, but it could be more robust (e.g., checking the return values of `fread`, `fwrite`, etc.).
* The use of `snprintf` is good practice for preventing buffer overflows.
* Modifying the file in place can be risky if there are any errors during the process. Consider creating a backup or writing to a temporary file first.
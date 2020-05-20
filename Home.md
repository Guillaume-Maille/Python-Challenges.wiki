Welcome to the Python-Challenges wiki!

# The Booksort

## Introduction

For this code to work you will need to have downloaded [this .txt file](https://github.com/Guillaume-Maille/Python-Challenges/blob/master/Booksort/Books) as it will be the file that you will be editing using the code.

### Part 1

OPENFILE "Books" FOR READ
IsFound ← FALSE
OUTPUT "Enter Author"
INPUT Author
REPEAT
  READFILE "Books", FileAuthor
    IF FileAuthor = Author
      THEN
        IsFound ← TRUE
        OUTPUT "Title”
    ENDIF
UNTIL IsFound = TRUE OR EOF("Books")

IF IsFound = FALSE
   THEN
     OUTPUT "No Author found"
ENDIF
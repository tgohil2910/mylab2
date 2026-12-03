# Java Lab 02: Text Blocks (`"""..."""`)

## Environment
- **JDK:** 27 (`<maven.compiler.release>27</maven.compiler.release>`)
- **Build Tool:** Apache Maven 3.10+

## Task
Implement `src/main/java/com/scet/TextBlockFormatter.java`:
- `public static String formatStudentJson(String name, int marks)` returning a multiline JSON string using a genuine **Java Text Block** (`""" ... """`).
- `public static void main(String[] args)` calling `formatStudentJson(...)` and printing the result to standard output.

> Students do **not** need to write unit tests; Moodle runs its trusted JUnit 5 grading suite automatically against your public GitHub repository.

## Local Verification
```bash
mvn clean compile exec:java
```

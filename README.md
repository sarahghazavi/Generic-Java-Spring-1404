# Generic Search Engine in Java - Spring 1404

**Simplified Search Engine Project Using Java Generics**

## 📌 Overview

This project is an academic project developed as part of our coursework on **Java Generics** during Spring 1404. The aim was to explore and implement generic programming principles in a real-world scenario. We chose to design a **simplified version of a web browser-based search engine**, using JSON files as the underlying dataset.

## 🚀 Features

* Uses **Java Generics** to build a flexible and type-safe search engine architecture.
* Mimics real browser behavior with:

  * Multiple **browsers** (e.g., Chrome, Firefox)
  * Each browser accessing multiple **websites**
  * Each website composed of several **JSON files** simulating web pages
* Accepts a **question** as input, extracts its **topic**, and searches through the data to return relevant answers.
* Includes a robust **test class** to verify core functionality and behavior.


## 🧪 Build and Test

Requirements: **JDK 21 or newer** and **Maven 3.8+**. Maven compiles with
`--release 21`; CI runs with JDK 21. Check `java -version` and `mvn -version`
if Maven reports a different Java installation.

```bash
git clone https://github.com/sarahghazavi/Generic-Java-Spring-1404.git
cd Generic-Java-Spring-1404
mvn clean verify
```

This runs the JUnit 5 `SearchEngineTest` suite and creates the project JAR in
`target/`. Maven fails if no tests are discovered. The included JSON resources
provide the simulated website content and local login fixtures; tests do not
contact external websites. There is no browser GUI or network search service.

## Project Structure

```text
src/main/java/        Search engine, browser and website implementations
src/main/resources/   JSON page data and simulated user fixtures
src/test/java/        JUnit 5 regression tests
target/               Generated classes, reports and JAR (ignored by Git)
```

The GitHub Actions workflow runs the same Maven verification command on pushes
and pull requests. IDE configuration and compiled files are excluded from Git.

## 🔧 Technologies Used

* Java 21
* Jackson and org.json for JSON parsing
* JUnit 5 for tests
* Maven for compilation, test execution and packaging

## 👥 Authors

* Sara Ghazavi
* Pardis Moradi

# Nurmukhammed_Akynbekuulu_homework2

# 🛠️ Test Automation Framework (Java + TestNG)
## Nurmukhammed_Akynbekuulu_homework2

This project is a small test automation framework developed in Java using TestNG and Selenium WebDriver. The framework implements parallel test execution and covers key web element interaction scenarios as required by the assignment.

---

## ⚙️ Technology Stack

* **Language:** Java 17+
* **Build Tool:** Maven
* **Automation Library:** Selenium WebDriver 4.x
* **Testing Framework:** TestNG 7.x (with Assertions)
* **Driver Management:** WebDriverManager (for automatic ChromeDriver setup)

---

## 🚀 Assignment Requirements & Implementation

The project fully adheres to the following requirements:

* **Parallel Execution:** Configured via `testng.xml` using the attribute `parallel="classes"` and `thread-count="2"`.
* **Alerts and Popups:** Implemented in `AlertTests.java` using `driver.switchTo().alert()`.
* **Interaction and Scrolling:** `JavascriptExecutor` is used in `FormTests.java` for scrolling elements into view and handling overlapped clicks.
* **Select (Dropdown) Elements:** State and City dropdowns are handled using clicks on dynamic elements in `FormTests.java`.
* **Assertions:** Standard TestNG Assertions (`Assert.assertEquals`, `Assert.assertTrue`) are used for validation.
* **No `Thread.sleep()`:** Replaced with implicit waiting (`implicitlyWait`) in `BaseTest.java`.
* **No Absolute XPath:** Locators primarily use **CSS selectors** and **relative XPath**.

---

## 📂 Project Structure


## 🧪 Test Classes Overview

### **1. `FormTests.java` (Task 1)**

Tests the page: `https://demoqa.com/automation-practice-form`

* Fills the form fields (excluding file upload).
* Uses scrolling to bring submission buttons into view.
* Clicks Submit.
* **Verifies (Asserts)** that all provided information is correctly displayed in the submission confirmation popup.

### **2. `AlertTests.java` (Task 2)**

Tests the page: `https://demo.automationtesting.in/Alerts.html`

* Selects "Alert with Textbox".
* Switches focus to the JavaScript Alert (`driver.switchTo().alert()`).
* Sends a text string (`[your name and surname]`) to the prompt box.
* Accepts the Alert (`alert.accept()`).
* **Verifies (Asserts)** that the text provided is printed correctly on the page result.

---

## ▶️ How to Run the Project

### **Prerequisites:**

* Java Development Kit (JDK) 17+
* Maven

### **Running via IDE (IntelliJ IDEA):**

1.  Open the **`testng.xml`** file in the project root.
2.  Right-click anywhere in the editor.
3.  Select **Run '.../testng.xml'**.

### **Running via Maven (Command Line):**

1.  Open your Terminal/Command Prompt in the project root directory.
2.  Execute the command:
    ```bash
    mvn clean test
    ```
    *Maven will use the `testng.xml` configuration to execute both classes **in parallel**.*

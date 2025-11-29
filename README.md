## 💻 Visual Calculator & Notation Analyzer

A fun and educational web application designed to break down arithmetic expressions and basic linear equations into easy-to-understand visual steps and computer science notations.

This project combines a modern, responsive UI built with **Tailwind CSS** with pure **JavaScript** logic to perform calculations, convert between different mathematical notations, and visualize arithmetic using 3D place-value blocks.

---

### ✨ Features

* **Arithmetic Calculation Visualization:** Solves standard arithmetic expressions following BODMAS/PEMDAS rules (`+, -, *, /, ^`) and visualizes each step using colorful 3D blocks (representing 1s, 10s, 100s, and 1000+). 

* **Linear Equation Solver:** Solves basic linear equations of the form $Ax + B = C$ (using 'x' as the variable) and visualizes the final integer result for 'x'.
* **Notation Analyzer:** For arithmetic expressions, it generates the equivalent:
    * **Infix Notation** (Standard)
    * **Prefix Notation (Polish Notation)**
    * **Postfix Notation (Reverse Polish Notation - RPN)**
* **Step-by-Step Conversion Trace:** Provides a detailed, token-by-token trace of the **Shunting-Yard Algorithm** used to convert **Infix to Postfix** and a modified version for **Infix to Prefix**.

---

### 🛠️ Technology Stack

* **Frontend:** HTML5
* **Styling:** Tailwind CSS (via CDN)
* **Icons:** Lucide Icons (via CDN)
* **Logic:** Pure JavaScript
* **Font:** Inter and JetBrains Mono

---

### 🚀 Getting Started

To run this application, simply open the `index.html` file in any modern web browser. Since all dependencies are loaded via CDN, no local setup or build process is required.

#### Usage Examples

| Input Type | Example Expression | Output / Functionality |
| :--- | :--- | :--- |
| **Arithmetic** | `(12 + 4) * 2` | Step-by-step visual block calculation and all three notations. |
| **Arithmetic** | `100 - 15` | Visual block calculation for subtraction. |
| **Equation** | `2x + 10 = 30` | Step-by-step solution trace: `x = 10`, visualized using blocks. |

---

### 🔍 Notation Details

The notation conversion relies on the famous **Shunting-Yard Algorithm**.

| Notation | Example: `(12 + 4) * 2` | Description |
| :--- | :--- | :--- |
| **Infix** | `( 12 + 4 ) * 2` | Operator placed **in** between operands. |
| **Prefix** | `* + 12 4 2` | Operator placed **before** operands (Solves right-to-left). |
| **Postfix** | `12 4 + 2 *` | Operator placed **after** operands (Solves left-to-right, ideal for stack-based calculation). |

The detailed trace logs the state of the **Operator Stack** and the **Output Queue** for every token scanned, offering deep insight into the algorithm's mechanics.

---

### 🧱 Block Visualization Key

| Block Type | Appearance | Value |
| :--- | :--- | :--- |
| **Unit** | Small Green Cube | 1s |
| **Ten** | Medium Blue Cube | 10s |
| **Hundred** | Large Pink Cube | 100s |
| **1000+** | Purple Rounded Badge | > 1000 |

***

### ⚙️ Implementation Highlights

The core functionality is achieved using the following logic within the JavaScript:

* **Tokenizer (`tokenize`):** Converts the raw string into an array of numbers and operators.
* **Calculation (`parseExpression`):** Implements a loop that continually identifies the highest precedence operation (respecting parentheses) and simplifies the expression until a single result remains.
* **3D Blocks (CSS):** The 3D effect is created using pure CSS `transform-style: preserve-3d;` combined with `rotate` and `translateZ` properties.
* **Prefix Conversion (`infixToPrefixWithSteps`):** A complex adaptation of the Shunting-Yard algorithm involving reversing the input, swapping parentheses, and adjusting associativity rules.

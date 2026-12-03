# Ex.No:06 JavaScript Calculator
## Date:04-12-2026
## Reg:26000807
## Name: Tejaswini T
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Simple Calculator</title>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      background: #eef2f7;
      font-family: Arial, Helvetica, sans-serif;
    }

    .calculator {
      width: min(340px, 92vw);
      padding: 20px;
      border-radius: 16px;
      background: #202938;
      box-shadow: 0 12px 30px rgb(0 0 0 / 20%);
    }

    #display {
      width: 100%;
      height: 72px;
      margin-bottom: 16px;
      padding: 12px;
      border: 0;
      border-radius: 8px;
      background: #f8fafc;
      color: #172033;
      font-size: 2rem;
      text-align: right;
    }

    .buttons {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }

    button {
      min-height: 58px;
      border: 0;
      border-radius: 8px;
      background: #e2e8f0;
      color: #172033;
      font-size: 1.25rem;
      cursor: pointer;
    }

    button:hover {
      background: #cbd5e1;
    }

    button.operator {
      background: #f4a340;
      color: #fff;
    }

    button.operator:hover {
      background: #df8b27;
    }

    button.clear {
      background: #e35d6a;
      color: #fff;
    }

    button.clear:hover {
      background: #c94755;
    }

    button.equals {
      grid-column: span 2;
      background: #40a878;
      color: #fff;
    }

    button.equals:hover {
      background: #328c62;
    }
  </style>
</head>

<body>
  <main class="calculator" aria-label="Calculator">
    <input
      id="display"
      type="text"
      value="0"
      aria-label="Calculator display"
      readonly
    >

    <div class="buttons">
      <button class="clear" data-action="clear">C</button>
      <button data-action="delete">⌫</button>
      <button class="operator" data-value="/">÷</button>
      <button class="operator" data-value="*">×</button>

      <button data-value="7">7</button>
      <button data-value="8">8</button>
      <button data-value="9">9</button>
      <button class="operator" data-value="-">−</button>

      <button data-value="4">4</button>
      <button data-value="5">5</button>
      <button data-value="6">6</button>
      <button class="operator" data-value="+">+</button>

      <button data-value="1">1</button>
      <button data-value="2">2</button>
      <button data-value="3">3</button>
      <button data-value=".">.</button>

      <button data-value="0">0</button>
      <button class="equals" data-action="calculate">=</button>
    </div>
  </main>

  <script>
    const display = document.getElementById("display");
    const buttons = document.querySelector(".buttons");

    let expression = "";
    let justCalculated = false;

    function updateDisplay(value) {
      display.value = value || "0";
    }

    function clearCalculator() {
      expression = "";
      justCalculated = false;
      updateDisplay("0");
    }

    function deleteLastCharacter() {
      expression = expression.slice(0, -1);
      justCalculated = false;
      updateDisplay(expression);
    }

    function addValue(value) {
      const isOperator = ["+", "-", "*", "/"].includes(value);

      if (justCalculated && !isOperator) {
        expression = "";
      }
      justCalculated = false;

      const lastCharacter = expression.slice(-1);

      // Replace the last operator if another operator is entered.
      if (isOperator && ["+", "-", "*", "/"].includes(lastCharacter)) {
        expression = expression.slice(0, -1);
      }

      // Avoid adding more than one decimal point to the current number.
      if (value === ".") {
        const currentNumber = expression.split(/[+\-*/]/).pop();
        if (currentNumber.includes(".")) return;
        if (currentNumber === "") value = "0.";
      }

      expression += value;
      updateDisplay(expression);
    }

    function calculate() {
      if (!expression) return;

      // Only allow digits, decimal points, and basic arithmetic operators.
      if (!/^[0-9+\-*/. ]+$/.test(expression)) {
        updateDisplay("Error");
        expression = "";
        return;
      }

      try {
        const result = Function('"use strict"; return (' + expression + ')')();

        if (!Number.isFinite(result)) {
          updateDisplay("Error");
          expression = "";
          return;
        }

        expression = String(Number(result.toFixed(10)));
        updateDisplay(expression);
        justCalculated = true;
      } catch {
        updateDisplay("Error");
        expression = "";
      }
    }

    buttons.addEventListener("click", (event) => {
      const button = event.target.closest("button");
      if (!button) return;

      const action = button.dataset.action;
      const value = button.dataset.value;

      if (action === "clear") {
        clearCalculator();
      } else if (action === "delete") {
        deleteLastCharacter();
      } else if (action === "calculate") {
        calculate();
      } else if (value !== undefined) {
        addValue(value);
      }
    });

    document.addEventListener("keydown", (event) => {
      if (/^[0-9.+\-*/]$/.test(event.key)) {
        addValue(event.key);
      } else if (event.key === "Enter" || event.key === "=") {
        event.preventDefault();
        calculate();
      } else if (event.key === "Backspace") {
        deleteLastCharacter();
      } else if (event.key === "Escape") {
        clearCalculator();
      }
    });
  </script>
</body>
</html>
```


## OUTPUT
![alt text](image.png)

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

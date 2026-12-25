<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#10131d">
  <link rel="icon" href="data:,">
  <title>Calculator</title>
  <style>
    * { box-sizing: border-box; }
    body {
      min-height: 100vh;
      margin: 0;
      display: grid;
      place-items: center;
      padding: 24px;
      background: radial-gradient(circle at top, #292f48, #10131d 65%);
      color: #f7f8fc;
      font-family: Inter, Segoe UI, Arial, sans-serif;
    }
    .calculator {
      width: min(100%, 360px);
      padding: 22px;
      border: 1px solid #ffffff18;
      border-radius: 24px;
      background: #191d2a;
      box-shadow: 0 24px 70px #0007;
    }
    h1 {
      margin: 0 0 18px;
      color: #aeb6cf;
      font-size: 14px;
      font-weight: 600;
      letter-spacing: .14em;
      text-align: center;
      text-transform: uppercase;
    }
    .display {
      min-height: 100px;
      margin-bottom: 18px;
      padding: 16px 12px;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      overflow: hidden;
      border-radius: 14px;
      background: #10131d;
      text-align: right;
    }
    #previous { min-height: 20px; color: #8e97b0; font-size: 14px; }
    #current {
      width: 100%;
      overflow: hidden;
      color: #fff;
      font-size: clamp(32px, 10vw, 44px);
      font-variant-numeric: tabular-nums;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .keys {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 10px;
    }
    button {
      min-height: 58px;
      border: 0;
      border-radius: 14px;
      background: #282e40;
      color: #f7f8fc;
      cursor: pointer;
      font: inherit;
      font-size: 20px;
      transition: background .15s, transform .15s;
      touch-action: manipulation;
    }
    button:hover { background: #353d54; }
    button:active { transform: scale(.96); }
    button:focus-visible { outline: 2px solid #9d8bff; outline-offset: 2px; }
    .utility { background: #353b4d; color: #c7cde0; }
    .operator { background: #343052; color: #b9a9ff; }
    .operator[aria-pressed="true"] { background: #6756bb; color: #fff; }
    .equals { background: #806cf0; color: #fff; }
    .equals:hover { background: #9483ff; }
    .zero { grid-column: span 2; }
    .hint { margin: 16px 0 0; color: #737d98; font-size: 12px; text-align: center; }
    @media (max-width: 380px) {
      body { padding: 14px; }
      .calculator { padding: 16px; }
      button { min-height: 54px; }
    }
  </style>
</head>
<body>
  <main class="calculator" aria-label="Calculator">
    <h1>Calculator</h1>
    <div class="display" aria-live="polite" aria-atomic="true">
      <div id="previous"></div>
      <div id="current">0</div>
    </div>
    <div class="keys">
      <button class="utility" data-action="clear" aria-label="Clear">AC</button>
      <button class="utility" data-action="backspace" aria-label="Backspace">⌫</button>
      <button class="utility" data-action="percent" aria-label="Percent">%</button>
      <button class="operator" data-operator="÷" aria-label="Divide">÷</button>

      <button data-digit="7">7</button>
      <button data-digit="8">8</button>
      <button data-digit="9">9</button>
      <button class="operator" data-operator="×" aria-label="Multiply">×</button>

      <button data-digit="4">4</button>
      <button data-digit="5">5</button>
      <button data-digit="6">6</button>
      <button class="operator" data-operator="−" aria-label="Subtract">−</button>

      <button data-digit="1">1</button>
      <button data-digit="2">2</button>
      <button data-digit="3">3</button>
      <button class="operator" data-operator="+" aria-label="Add">+</button>

      <button class="utility" data-action="sign" aria-label="Change sign">±</button>
      <button class="zero" data-digit="0">0</button>
      <button data-action="decimal" aria-label="Decimal point">.</button>
      <button class="equals" data-action="equals" aria-label="Equals">=</button>
    </div>
    <p class="hint">Use your keyboard or click the buttons</p>
  </main>
  <script>
    const currentDisplay = document.getElementById("current");
    const previousDisplay = document.getElementById("previous");
    const operatorButtons = document.querySelectorAll("[data-operator]");
    let current = "0";
    let storedValue = null;
    let pendingOperator = null;
    let waitingForOperand = false;
    let justCalculated = false;

    function render() {
      currentDisplay.textContent = current;
      previousDisplay.textContent = storedValue === null
        ? ""
        : `${formatNumber(storedValue)} ${pendingOperator || ""}`;
      operatorButtons.forEach(button => {
        button.setAttribute("aria-pressed", String(button.dataset.operator === pendingOperator));
      });
    }

    function formatNumber(value) {
      if (!Number.isFinite(value)) return "Error";
      return String(Number(value.toPrecision(12)));
    }

    function enterDigit(digit) {
      if (current === "Error" || waitingForOperand || justCalculated) {
        current = digit;
        waitingForOperand = false;
        justCalculated = false;
      } else if (current === "0") {
        current = digit;
      } else if (current.length < 14) {
        current += digit;
      }
      render();
    }

    function enterDecimal() {
      if (current === "Error" || waitingForOperand || justCalculated) {
        current = "0.";
        waitingForOperand = false;
        justCalculated = false;
      } else if (!current.includes(".")) {
        current += ".";
      }
      render();
    }

    function calculate(left, right, operator) {
      switch (operator) {
        case "+": return left + right;
        case "−": return left - right;
        case "×": return left * right;
        case "÷": return right === 0 ? NaN : left / right;
        default: return right;
      }
    }

    function chooseOperator(operator) {
      if (current === "Error") return;
      const input = Number(current);
      if (pendingOperator && !waitingForOperand) {
        const result = calculate(storedValue, input, pendingOperator);
        if (!Number.isFinite(result)) {
          current = "Error";
          storedValue = null;
          pendingOperator = null;
          waitingForOperand = true;
          render();
          return;
        }
        current = formatNumber(result);
        storedValue = result;
      } else {
        storedValue = input;
      }
      pendingOperator = operator;
      waitingForOperand = true;
      justCalculated = false;
      render();
    }

    function showResult() {
      if (!pendingOperator || storedValue === null || current === "Error") return;
      const result = calculate(storedValue, Number(current), pendingOperator);
      current = formatNumber(result);
      storedValue = null;
      pendingOperator = null;
      waitingForOperand = true;
      justCalculated = true;
      render();
    }

    function handleAction(action) {
      if (action === "clear") {
        current = "0";
        storedValue = null;
        pendingOperator = null;
        waitingForOperand = false;
        justCalculated = false;
      } else if (action === "backspace") {
        if (current !== "Error" && !waitingForOperand && !justCalculated) {
          current = current.length > 1 ? current.slice(0, -1) : "0";
          if (current === "-") current = "0";
        }
      } else if (action === "sign" && current !== "Error") {
        current = formatNumber(-Number(current));
      } else if (action === "percent" && current !== "Error") {
        current = formatNumber(Number(current) / 100);
      } else if (action === "decimal") {
        enterDecimal();
        return;
      } else if (action === "equals") {
        showResult();
        return;
      }
      render();
    }

    document.querySelector(".keys").addEventListener("click", event => {
      const button = event.target.closest("button");
      if (!button) return;
      if (button.dataset.digit !== undefined) enterDigit(button.dataset.digit);
      else if (button.dataset.operator) chooseOperator(button.dataset.operator);
      else handleAction(button.dataset.action);
    });

    document.addEventListener("keydown", event => {
      if (/^\d$/.test(event.key)) enterDigit(event.key);
      else if (event.key === ".") enterDecimal();
      else if (event.key === "+" || event.key === "-") chooseOperator(event.key === "-" ? "−" : "+");
      else if (event.key === "*" || event.key.toLowerCase() === "x") chooseOperator("×");
      else if (event.key === "/") chooseOperator("÷");
      else if (event.key === "Enter" || event.key === "=") showResult();
      else if (event.key === "Backspace") handleAction("backspace");
      else if (event.key === "Escape") handleAction("clear");
      else return;
      event.preventDefault();
    });

    render();
  </script>
</body>
</html>

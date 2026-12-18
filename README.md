EX-6 Design of a Standard Calculator

AIM:

To design a web application for a standard calculator with minimum five operations using JavaScript.

AIM:
To design a web application for a standard calculator with minimum of five operations using JavaScript.

DESIGN STEPS:

Step 1:
Clone the github repository.

Step 2:
Change settings.py file to allow request from all hosts.

Step 3:
Use CSS to create attractive colors.

Step 4:
Write a JavaScript program to implement five different operations.

Step 5:
Validate the HTML and CSS code.

Step 6:
Publish the website in Localhost.

PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Calculator</title>
    <link rel="stylesheet" href="calculator.css">
</head>
<body>
    <div class="calculator">
        <input type="text" id="display" readonly placeholder="0">
        <div class="buttons">
            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button class="operator" onclick="appendValue('/')">/</button>

            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button class="operator" onclick="appendValue('*')">*</button>

            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button class="operator" onclick="appendValue('-')">-</button>

            <button onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>
            <button class="equal" onclick="calculate()">=</button>
            <button class="operator" onclick="appendValue('+')">+</button>

            <button class="clear" onclick="clearDisplay()">C (Clear)</button>
        </div>
    </div>

    <script src="calculator.js"></script>
</body>
</html>
```
```
body {
    font-family: Arial, sans-serif;
    background-color: #1e293b;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
}

.calculator {
    background-color: #0f172a;
    padding: 20px;
    border-radius: 14px;
    box-shadow: 0 12px 30px rgba(0, 0, 0, 0.45);
    width: 280px;
}

#display {
    width: 100%;
    height: 55px;
    font-size: 24px;
    text-align: right;
    padding: 10px;
    margin-bottom: 15px;
    border: none;
    border-radius: 8px;
    background-color: #e2e8f0;
    color: #0f172a;
    box-sizing: border-box;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

button {
    padding: 16px;
    font-size: 18px;
    font-weight: bold;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    background-color: #334155;
    color: #ffffff;
}

button:hover {
    background-color: #475569;
}

.operator {
    background-color: #f59e0b;
    color: #0f172a;
}

.operator:hover {
    background-color: #fbbf24;
}

.clear {
    background-color: #ef4444;
    color: #ffffff;
    grid-column: span 4;
}

.clear:hover {
    background-color: #f87171;
}

.equal {
    background-color: #10b981;
    color: #ffffff;
}

.equal:hover {
    background-color: #34d399;
}
```
```
function appendValue(value) {
    document.getElementById("display").value += value;
}

function calculate() {
    var display = document.getElementById("display");
    try {
        display.value = eval(display.value);
    } catch (e) {
        display.value = "Error";
    }
}

function clearDisplay() {
    document.getElementById("display").value = "";
}
```

OUTPUT:
<img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/1bcb49e1-4728-45b2-a4bc-7fb1ae5c181e" />
<img width="979" height="873" alt="image" src="https://github.com/user-attachments/assets/b2f3e959-aa3b-49a4-b46a-e20cc124400d" />
<img width="979" height="873" alt="729536457-96b33e6b-052d-4946-94ea-c450edb05616" src="https://github.com/user-attachments/assets/8c353a10-5fac-4e60-8f72-55d24882fdfb" />
<img width="979" height="873" alt="729536748-5dae7a40-829e-4436-af78-3967486bb575" src="https://github.com/user-attachments/assets/8e31f7a2-6661-4bac-949d-15bf986276bd" />



RESULT:
The program for designing a standard calculator using HTML, CSS, and JavaScript is executed successfully.

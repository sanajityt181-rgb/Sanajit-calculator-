<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>

    <style>
        body {
            font-family: Arial;
            background: #111827;
            color: white;
            text-align: center;
            padding-top: 50px;
        }

        .box {
            background: #1f2937;
            padding: 20px;
            width: 320px;
            margin: auto;
            border-radius: 10px;
        }

        input {
            width: 90%;
            padding: 10px;
            margin: 5px;
            font-size: 18px;
        }

        button {
            width: 45%;
            padding: 10px;
            margin: 5px;
            font-size: 16px;
            cursor: pointer;
            border: none;
            border-radius: 5px;
            background: #3b82f6;
            color: white;
        }

        .result {
            margin-top: 15px;
            font-size: 20px;
        }

        .name {
            color: #facc15;
            font-size: 22px;
            margin-bottom: 10px;
        }
    </style>
</head>

<body>

<div class="box">

    <!-- 👇 তোমার নাম এখানে -->
    <div class="name">👤 Sanajit Maity</div>

    <h1>🧮 Calculator</h1>

    <input type="number" id="num1" placeholder="Enter first number">
    <input type="number" id="num2" placeholder="Enter second number">

    <br>

    <button onclick="calc('+')">+</button>
    <button onclick="calc('-')">-</button>
    <button onclick="calc('*')">*</button>
    <button onclick="calc('/')">/</button>

    <div class="result" id="result">Result: 0</div>

</div>

<script>
function calc(op) {
    let a = Number(document.getElementById("num1").value);
    let b = Number(document.getElementById("num2").value);

    let result = 0;

    if (op === '+') result = a + b;
    if (op === '-') result = a - b;
    if (op === '*') result = a * b;

    if (op === '/') {
        if (b === 0) {
            document.getElementById("result").innerText = "Error: Divide by 0";
            return;
        }
        result = a / b;
    }

    document.getElementById("result").innerText = "Result: " + result;
}
</script>

</body>
</html>
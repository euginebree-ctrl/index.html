# index.html
Eugine's platform @2026
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Eugine AI Trading Bot with Payment</title>

<style>
body {
    font-family: Arial, sans-serif;
    background: #eef2f3;
    padding: 30px;
}
.box {
    max-width: 520px;
    background: #ffffff;
    padding: 20px;
    border-radius: 8px;
}
input, button {
    width: 100%;
    padding: 10px;
    margin-top: 8px;
}
button {
    background: #1abc9c;
    color: white;
    border: none;
    cursor: pointer;
}
.section {
    margin-top: 20px;
    padding-top: 10px;
    border-top: 1px solid #ddd;
}
.small {
    font-size: 12px;
    color: gray;
}
</style>
</head>

<body>

<div class="box">
<h2>AI Bot Trading System</h2>

<p><b>Owner:</b> Eugine</p>
<p><b>Phone:</b> 0717874585</p>

<!-- PAYMENT PLATFORM -->
<div class="section">
<h3>Mpesa Till Payment (Simulation)</h3>

<input id="till" placeholder="Enter Till Number">
<input id="amount" type="number" placeholder="Deposit Amount (KES)">
<button onclick="makePayment()">Pay to Till</button>

<p><b>Wallet Balance:</b> KES <span id="wallet">0</span></p>
</div>

<!-- TRADING PLATFORM -->
<div class="section">
<h3>AI Trading Bot</h3>

<button onclick="runBot()">Run Trading Bot</button>
<div id="output"></div>
</div>

<p class="small">
⚠️ Simulation only – No real Mpesa transactions (Academic project)
</p>

</div>

<script>
let walletBalance = 0;

function makePayment() {
    let amount = Number(document.getElementById("amount").value);
    let till = document.getElementById("till").value;

    if (!till || amount <= 0) {
        alert("Enter valid till number and amount");
        return;
    }

    walletBalance += amount;
    document.getElementById("wallet").innerText = walletBalance.toFixed(2);

    alert("Payment successful (Simulated)");
}

function runBot() {
    if (walletBalance <= 0) {
        alert("Please deposit funds first");
        return;
    }

    let trends = ["UP", "DOWN", "STABLE"];
    let trend = trends[Math.floor(Math.random() * trends.length)];
    let decision, profit;

    if (trend === "UP") {
        decision = "BUY";
        profit = walletBalance * 0.05;
    } else if (trend === "DOWN") {
        decision = "SELL";
        profit = -walletBalance * 0.03;
    } else {
        decision = "HOLD";
        profit = 0;
    }

    walletBalance += profit;
    document.getElementById("wallet").innerText = walletBalance.toFixed(2);

    document.getElementById("output").innerHTML = `
        <p><b>Market Trend:</b> ${trend}</p>
        <p><b>Bot Decision:</b> ${decision}</p>
        <p><b>Profit / Loss:</b> KES ${profit.toFixed(2)}</p>
    `;
}
</script>

</body>
</html>

# wheel-spin

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Diamond Spin Wheel</title>

<style>

* {
    box-sizing: border-box;
}

body {
    margin: 0;
    min-height: 100vh;
    background: linear-gradient(135deg, #090d25, #20275c);
    color: white;
    font-family: Arial, sans-serif;
    padding: 20px;
}

.container {
    width: 100%;
    max-width: 650px;
    margin: auto;
    text-align: center;
    background: #151c40;
    padding: 25px 15px;
    border-radius: 20px;
    box-shadow: 0 10px 35px #0008;
}

h1, h2 {
    color: #ffd54a;
}

input {
    width: 100%;
    padding: 14px;
    border: 2px solid #5665a5;
    border-radius: 10px;
    font-size: 16px;
    margin-bottom: 12px;
}

.wheel-area {
    position: relative;
    width: 340px;
    height: 340px;
    max-width: 100%;
    margin: 30px auto;
}

#wheel {
    width: 100%;
    height: 100%;
    border-radius: 50%;
    border: 8px solid #ffd54a;
    position: relative;

    background: conic-gradient(
        #e83e8c 0deg 45deg,
        #286de0 45deg 90deg,
        #16a085 90deg 135deg,
        #ed8b20 135deg 180deg,
        #863ee8 180deg 225deg,
        #e74c3c 225deg 270deg,
        #009688 270deg 315deg,
        #9c27b0 315deg 360deg
    );

    transition: transform 5s cubic-bezier(.12,.75,.15,1);
    box-shadow: 0 0 20px #ffd54a88;
}

.prize {
    position: absolute;
    top: 50%;
    left: 50%;
    width: 78px;
    text-align: center;
    font-weight: bold;
    font-size: 12px;
    color: white;
    text-shadow: 1px 2px 4px black;

    transform:
        translate(-50%, -50%)
        rotate(var(--angle))
        translateY(-119px)
        rotate(calc(-1 * var(--angle)));
}

.pointer {
    position: absolute;
    z-index: 5;
    top: -13px;
    left: 50%;
    transform: translateX(-50%);
    width: 0;
    height: 0;
    border-left: 18px solid transparent;
    border-right: 18px solid transparent;
    border-top: 35px solid #ffd54a;
}

.center {
    position: absolute;
    z-index: 4;
    width: 65px;
    height: 65px;
    background: #ffd54a;
    color: #151c40;
    border: 5px solid white;
    border-radius: 50%;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    display: flex;
    justify-content: center;
    align-items: center;
    font-weight: bold;
}

button {
    padding: 14px;
    border: none;
    border-radius: 10px;
    background: linear-gradient(90deg, #ffd54a, #ff9f1c);
    color: #151c40;
    font-size: 17px;
    font-weight: bold;
    cursor: pointer;
}

.spin-button {
    width: 100%;
}

button:disabled {
    opacity: .5;
    cursor: not-allowed;
}

#result {
    margin-top: 20px;
    font-size: 18px;
    color: #ffd54a;
    font-weight: bold;
    line-height: 1.7;
    overflow-wrap: anywhere;
}

.note {
    font-size: 13px;
    color: #b9c2ed;
}

.records {
    margin-top: 35px;
    text-align: left;
}

.records h2 {
    text-align: center;
}

.table-wrapper {
    width: 100%;
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    min-width: 550px;
    background: #202a56;
}

th, td {
    border: 1px solid #526092;
    padding: 10px;
    text-align: center;
    font-size: 13px;
}

/* RECORD TABLE HEADING */

.records table th {
    background: #cc0000;
    color: white;
    font-weight: 900;
}

/* PLAYER RECORD RED AND BOLD */

#recordTable tr {
    background-color: #ffcccc;
}

#recordTable td {
    color: #ff0000;
    font-weight: 900;
    border: 1px solid #ff6666;
    font-size: 14px;
}

/* RECORD HOVER */

#recordTable tr:hover {
    background-color: #ff9999;
}

.clear-button {
    width: 100%;
    margin-top: 15px;
    background: #e74c3c;
    color: white;
}

.empty {
    text-align: center;
    color: #b9c2ed;
    padding: 15px;
}

</style>
</head>

<body>

<div class="container">

    <h1>💎 Diamond Spin</h1>

    <p>Enter Player Details</p>

    <input
        type="text"
        id="name"
        placeholder="Enter Player Name"
        maxlength="100"
    >

    <input
        type="text"
        id="uid"
        placeholder="Enter Game UID"
        maxlength="100"
    >

    <div class="wheel-area">

        <div class="pointer"></div>

        <div id="wheel">

            <div class="prize" style="--angle:22.5deg">25 💎</div>
            <div class="prize" style="--angle:67.5deg">50 💎</div>
            <div class="prize" style="--angle:112.5deg">100 💎</div>
            <div class="prize" style="--angle:157.5deg">500 💎</div>
            <div class="prize" style="--angle:202.5deg">1000 💎</div>
            <div class="prize" style="--angle:247.5deg">TRY AGAIN</div>
            <div class="prize" style="--angle:292.5deg">WEEKLY 440</div>
            <div class="prize" style="--angle:337.5deg">MONTHLY 2500</div>

        </div>

        <div class="center">SPIN</div>

    </div>

    <button class="spin-button" id="spinBtn" onclick="spinWheel()">
        🎯 SPIN NOW
    </button>

    <div id="result"></div>

    <p class="note">Good luck! 💎</p>

    <!-- PLAYER RECORD TABLE -->

    <div class="records">

        <h2>📋 Player Spin Records</h2>

        <div class="table-wrapper">

            <table>

                <thead>
                    <tr>
                        <th>S.N.</th>
                        <th>Player Name</th>
                        <th>Game UID</th>
                        <th>Spin No.</th>
                        <th>Reward</th>
                        <th>Diamonds</th>
                        <th>Date</th>
                    </tr>
                </thead>

                <tbody id="recordTable"></tbody>

            </table>

        </div>

        <button class="clear-button" onclick="clearRecords()">
            🗑 Clear All Records
        </button>

    </div>

</div>

<script>

let rotation = 0;
let spinning = false;

const prizes = [
    25,
    50,
    100,
    500,
    1000,
    "TRY AGAIN",
    "WEEKLY 440",
    "MONTHLY 2500"
];

const rewardValues = [
    25,
    50,
    100,
    500,
    1000,
    0,
    440,
    2500
];

// Load saved records

let records = JSON.parse(
    localStorage.getItem("diamondSpinRecords") || "[]"
);

// Save records

function saveRecords() {

    localStorage.setItem(
        "diamondSpinRecords",
        JSON.stringify(records)
    );

}

// Count UID spins

function getSpinNumber(uid) {

    return records.filter(
        record => record.uid === uid
    ).length + 1;

}

// Fixed reward system

function getWinningIndex(spinNumber) {

    if (spinNumber === 1) return 0;

    if (spinNumber >= 2 && spinNumber <= 5) return 5;

    if (spinNumber === 6) return 1;

    if (spinNumber === 7 || spinNumber === 8) return 5;

    if (spinNumber === 9) return 2;

    if (spinNumber >= 10 && spinNumber <= 19) return 5;

    if (spinNumber === 20) return 4;

    return Math.floor(Math.random() * 8);

}

// Spin wheel

function spinWheel() {

    if (spinning) return;

    const name = document.getElementById("name").value.trim();
    const uid = document.getElementById("uid").value.trim();

    const result = document.getElementById("result");
    const button = document.getElementById("spinBtn");
    const wheel = document.getElementById("wheel");

    if (!name || !uid) {
        alert("Please enter Player Name and UID!");
        return;
    }

    // Maximum two spins per UID

    const previousSpins = records.filter(
        record => record.uid === uid
    ).length;

    if (previousSpins >= 2) {

        alert("You have already used your 2 spins!");

        button.disabled = true;
        button.textContent = "SPINS COMPLETED";

        return;
    }

    spinning = true;
    button.disabled = true;

    result.textContent = "Spinning...";

    const spinNumber = previousSpins + 1;

    const winningIndex = getWinningIndex(spinNumber);

    const prize = prizes[winningIndex];

    const diamonds = rewardValues[winningIndex];

    // Rotate wheel

    const centerAngle = 22.5 + (winningIndex * 45);

    const currentAngle = rotation % 360;

    const targetAngle =
        (360 - centerAngle - currentAngle + 360) % 360;

    rotation += 1800 + targetAngle;

    wheel.style.transform = `rotate(${rotation}deg)`;

    // Wait for wheel animation

    setTimeout(() => {

        const date = new Date().toLocaleString();

        const record = {
            name: name,
            uid: uid,
            spinNumber: spinNumber,
            prize: prize,
            diamonds: diamonds,
            date: date
        };

        // Save record

        records.push(record);

        saveRecords();

        // Show result

        if (prize === "TRY AGAIN") {

            result.innerHTML =
                "😃 TRY AGAIN!<br>" +
                "No Diamonds Won.<br>" +
                "Spin Number: " + spinNumber;

        } else {

            result.innerHTML =
                "🎉 Congratulations!<br>" +
                "Player: " + escapeHTML(name) +
                "<br>UID: " + escapeHTML(uid) +
                "<br>Spin Number: " + spinNumber +
                "<br>" + escapeHTML(prize) +
                "<br>💎 " + diamonds + " Diamonds Won!";

        }

        // Update player records

        displayRecords();

        // Check spin limit

        const totalSpins = records.filter(
            record => record.uid === uid
        ).length;

        spinning = false;

        if (totalSpins >= 2) {

            button.disabled = true;
            button.textContent = "SPINS COMPLETED";

            result.innerHTML +=
                "<br><br>⛔ Your 2 spins are completed!";

        } else {

            button.disabled = false;
            button.textContent = "🎯 SPIN NOW";

        }

    }, 5200);

}

// Display records

function displayRecords() {

    const table = document.getElementById("recordTable");

    table.innerHTML = "";

    if (records.length === 0) {

        table.innerHTML = `
            <tr>
                <td colspan="7" class="empty">
                    No Records Found
                </td>
            </tr>
        `;

        return;
    }

    records.forEach((record, index) => {

        const row = document.createElement("tr");

        const values = [
            index + 1,
            record.name,
            record.uid,
            record.spinNumber,
            record.prize,
            record.diamonds,
            record.date
        ];

        values.forEach(value => {

            const cell = document.createElement("td");

            cell.textContent = value;

            row.appendChild(cell);

        });

        table.appendChild(row);

    });

}

// Update button according to entered UID

document.getElementById("uid").addEventListener("input", function() {

    const uid = this.value.trim();

    const button = document.getElementById("spinBtn");

    const usedSpins = records.filter(
        record => record.uid === uid
    ).length;

    if (uid !== "" && usedSpins >= 2) {

        button.disabled = true;
        button.textContent = "SPINS COMPLETED";

        document.getElementById("result").textContent =
            "This UID has already completed 2 spins.";

    } else {

        button.disabled = false;
        button.textContent = "🎯 SPIN NOW";

    }

});

// Clear records

function clearRecords() {

    const confirmClear = confirm(
        "Are you sure you want to delete all records?"
    );

    if (!confirmClear) return;

    records = [];

    saveRecords();

    displayRecords();

    document.getElementById("result").textContent =
        "All records cleared!";

    document.getElementById("spinBtn").disabled = false;

    document.getElementById("spinBtn").textContent =
        "🎯 SPIN NOW";

}

// Protect displayed text

function escapeHTML(value) {

    return String(value).replace(/[&<>"']/g, function(char) {

        return {
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            '"': '&quot;',
            "'": '&#039;'
        }[char];

    });

}

// Load records on page opening

displayRecords();

</script>

</body>
</html>

Welcome to the golden-ratio-calculator wiki!
Try the tool below. if you like it don't forget to visit our site for more productive tools ike this one

`<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Golden Ratio Calculator</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f0f0;
            color: #333;
            display: flex;
            justify-content: center;
            align-items: flex-start;
            padding: 20px;
            margin: 0;
        }
        .container {
            background-color: #fff;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
            width: 75%;
            max-width: 1000px;
            box-sizing: border-box;
        }
        h1 {
            color: #58b1f0;
            text-align: center;
        }
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: bold;
        }
        input, select, button {
            width: 100%;
            padding: 10px;
            margin-bottom: 15px;
            border-radius: 5px;
            border: 1px solid #ccc;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            box-sizing: border-box;
        }
        button {
            background-color: #58b1f0;
            color: #fff;
            border: none;
            cursor: pointer;
            font-size: 16px;
        }
        button:hover {
            background-color: #1b8bb5;
        }
        .result {
            margin-top: 20px;
            padding: 15px;
            background-color: #f9f9f9;
            border-radius: 5px;
            box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
            white-space: pre-wrap;
            font-size: 16px;
            text-align: left; /* Align text to the left */
        }
        @media (max-width: 600px) {
            .container {
                width: 100%;
                padding: 15px;
            }
            h1 {
                font-size: 24px;
            }
            input, select, button {
                padding: 8px;
                font-size: 14px;
            }
            button {
                font-size: 14px;
            }
            .result {
                font-size: 14px;
                padding: 10px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Golden Ratio Calculator</h1>
        <label for="unit">Select Unit:</label>
        <select id="unit">
            <option value="mtrs">Meters</option>
            <option value="feet">Feet</option>
            <option value="inch">Inches</option>
            <option value="cm">Centimeters</option>
            <option value="mm">Millimeters</option>
            <option value="yards">Yards</option>
            <option value="miles">Miles</option>
            <option value="kms">Kilometers</option>
        </select>
        <label for="longer">Longer Section (a):</label>
        <input type="number" id="longer" step="0.000001" placeholder="Enter or auto-calculated value">
        <label for="shorter">Shorter Section (b):</label>
        <input type="number" id="shorter" step="0.000001" placeholder="Enter or auto-calculated value">
        <label for="whole">Whole (a + b):</label>
        <input type="number" id="whole" step="0.000001" placeholder="Enter or auto-calculated value">
        <div id="feetInches" class="result" style="display: none;"></div>
        
        <label for="convertUnit">Select unit to convert above values to:</label>
        <select id="convertUnit">
            <option value="">Select Unit</option>
            <option value="mtrs">Meters</option>
            <option value="feet">Feet</option>
            <option value="inch">Inches</option>
            <option value="cm">Centimeters</option>
            <option value="mm">Millimeters</option>
            <option value="yards">Yards</option>
            <option value="miles">Miles</option>
            <option value="kms">Kilometers</option>
        </select>
        <div id="result" class="result" style="display: none;"></div>
        
        <button id="resetButton">Reset Calculator</button>
    </div>
    <script>
        const phi = (1 + Math.sqrt(5)) / 2;

        const unitSelect = document.getElementById('unit');
        const longerInput = document.getElementById('longer');
        const shorterInput = document.getElementById('shorter');
        const wholeInput = document.getElementById('whole');
        const feetInchesDiv = document.getElementById('feetInches');
        const convertUnitSelect = document.getElementById('convertUnit');
        const resultDiv = document.getElementById('result');
        const resetButton = document.getElementById('resetButton');

        const conversionFactors = {
            mtrs: 1,
            feet: 3.28084,
            inch: 39.3701,
            cm: 100,
            mm: 1000,
            yards: 1.09361,
            miles: 0.000621371,
            kms: 0.001
        };

        function updateValues() {
            const longer = parseFloat(longerInput.value);
            const shorter = parseFloat(shorterInput.value);
            const whole = parseFloat(wholeInput.value);

            if (document.activeElement === longerInput && !isNaN(longer)) {
                shorterInput.value = (longer / phi).toFixed(6);
                wholeInput.value = (longer + parseFloat(shorterInput.value)).toFixed(6);
            } else if (document.activeElement === shorterInput && !isNaN(shorter)) {
                longerInput.value = (shorter * phi).toFixed(6);
                wholeInput.value = (shorter + parseFloat(longerInput.value)).toFixed(6);
            } else if (document.activeElement === wholeInput && !isNaN(whole)) {
                longerInput.value = (whole / (1 + 1/phi)).toFixed(6);
                shorterInput.value = (whole - parseFloat(longerInput.value)).toFixed(6);
            }

            if (unitSelect.value === "feet") {
                feetInchesDiv.style.display = "block";
                feetInchesDiv.textContent = `Longer Section: ${convertToFeetInches(longerInput.value)}\nShorter Section: ${convertToFeetInches(shorterInput.value)}\nWhole: ${convertToFeetInches(wholeInput.value)}`;
            } else {
                feetInchesDiv.style.display = "none";
            }
        }

        function convertToFeetInches(feetDecimal) {
            const feet = Math.floor(feetDecimal);
            const inches = ((feetDecimal - feet) * 12).toFixed(1);
            return `${feet} feet ${inches} inches`;
        }

        function resetCalculator() {
            longerInput.value = '';
            shorterInput.value = '';
            wholeInput.value = '';
            feetInchesDiv.style.display = "none";
            resultDiv.style.display = "none";
            convertUnitSelect.value = '';
        }

        function convertUnits() {
            const initialUnit = unitSelect.value;
            const selectedUnit = convertUnitSelect.value;
            if (selectedUnit) {
                const initialFactor = conversionFactors[initialUnit];
                const conversionFactor = conversionFactors[selectedUnit];

                const longerConverted = (parseFloat(longerInput.value) / initialFactor * conversionFactor).toFixed(6);
                const shorterConverted = (parseFloat(shorterInput.value) / initialFactor * conversionFactor).toFixed(6);
                const wholeConverted = (parseFloat(wholeInput.value) / initialFactor * conversionFactor).toFixed(6);

                resultDiv.style.display = "block";
                resultDiv.textContent = `Longer: ${longerConverted} ${selectedUnit}\nShorter: ${shorterConverted} ${selectedUnit}\nWhole: ${wholeConverted} ${selectedUnit}`;
            } else {
                resultDiv.style.display = "none";
            }
        }

        longerInput.addEventListener('input', updateValues);
        shorterInput.addEventListener('input', updateValues);
        wholeInput.addEventListener('input', updateValues);
        unitSelect.addEventListener('change', updateValues);
        convertUnitSelect.addEventListener('change', convertUnits);
        resetButton.addEventListener('click', resetCalculator);
    </script>
</body>
</html>`

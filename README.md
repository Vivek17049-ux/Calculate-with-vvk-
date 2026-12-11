# Calculate-with-vvk-


<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Precision Calculator | Modern Web App</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            user-select: none; /* Prevents accidental selection while tapping buttons */
        }

        body {
            background: linear-gradient(145deg, #1e293b 0%, #0f172a 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Inter', system-ui, -apple-system, 'Roboto', sans-serif;
            padding: 1rem;
        }

        /* main calculator card */
        .calculator {
            max-width: 420px;
            width: 100%;
            background: rgba(15, 23, 42, 0.75);
            backdrop-filter: blur(2px);
            border-radius: 3rem;
            padding: 1.5rem 1.2rem 1.8rem;
            box-shadow: 0 25px 45px rgba(0, 0, 0, 0.4), 0 0 0 1px rgba(148, 163, 184, 0.1);
            transition: all 0.2s ease;
        }

        /* display area */
        .display {
            background: #0a0f1c;
            border-radius: 2rem;
            padding: 1.5rem 1.2rem;
            margin-bottom: 2rem;
            box-shadow: inset 0 4px 8px rgba(0, 0, 0, 0.3), 0 1px 0 rgba(255, 255, 255, 0.05);
        }

        .previous-operand {
            min-height: 32px;
            font-size: 1.2rem;
            color: #94a3b8;
            text-align: right;
            word-wrap: break-word;
            word-break: break-word;
            font-weight: 400;
            letter-spacing: 0.3px;
            font-family: 'Courier New', 'Fira Code', monospace;
        }

        .current-operand {
            font-size: 2.8rem;
            font-weight: 600;
            color: #f1f5f9;
            text-align: right;
            word-wrap: break-word;
            word-break: break-word;
            margin-top: 8px;
            letter-spacing: 1px;
            font-family: 'Courier New', 'Fira Code', monospace;
            overflow-x: auto;
            white-space: pre-wrap;
        }

        /* button grid */
        .buttons {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 12px;
        }

        button {
            background: #1e293b;
            border: none;
            font-size: 1.6rem;
            font-weight: 500;
            padding: 1rem 0;
            border-radius: 2rem;
            color: #e2e8f0;
            cursor: pointer;
            transition: all 0.15s ease;
            box-shadow: 0 5px 0 #0f1119;
            font-family: inherit;
            display: flex;
            align-items: center;
            justify-content: center;
            backdrop-filter: blur(4px);
        }

        button:active {
            transform: translateY(3px);
            box-shadow: 0 2px 0 #0f1119;
        }

        /* special button styles */
        .operator {
            background: #2d3a5e;
            color: #facc15;
            font-size: 1.9rem;
            font-weight: 600;
        }

        .equals {
            background: #f97316;
            color: white;
            box-shadow: 0 5px 0 #b45309;
            font-size: 1.8rem;
            font-weight: bold;
        }

        .clear {
            background: #991b1b;
            color: #fed7aa;
            font-weight: 600;
        }

        .delete {
            background: #334155;
            color: #facc15;
            font-size: 1.5rem;
        }

        .number {
            background: #0f172a;
            font-weight: 600;
        }

        .decimal {
            background: #1e293b;
            font-weight: bold;
        }

        /* responsive touches */
        @media (max-width: 480px) {
            .calculator {
                padding: 1rem 1rem 1.5rem;
            }
            .buttons {
                gap: 10px;
            }
            button {
                font-size: 1.4rem;
                padding: 0.8rem 0;
                border-radius: 1.5rem;
            }
            .current-operand {
                font-size: 2.2rem;
            }
        }

        /* subtle focus for accessibility */
        button:focus-visible {
            outline: 2px solid #facc15;
            outline-offset: 2px;
        }

        footer {
            text-align: center;
            margin-top: 1.2rem;
            font-size: 0.7rem;
            color: #475569;
        }
    </style>
</head>
<body>
<div class="calculator">
    <div class="display">
        <div class="previous-operand" id="previousOperand">0</div>
        <div class="current-operand" id="currentOperand">0</div>
    </div>
    <div class="buttons">
        <!-- Row 1 -->
        <button class="clear" id="clearBtn">AC</button>
        <button class="delete" id="deleteBtn">⌫</button>
        <button class="operator" data-operator="%">%</button>
        <button class="operator" data-operator="/">÷</button>
        
        <!-- Row 2 -->
        <button class="number" data-number="7">7</button>
        <button class="number" data-number="8">8</button>
        <button class="number" data-number="9">9</button>
        <button class="operator" data-operator="*">×</button>
        
        <!-- Row 3 -->
        <button class="number" data-number="4">4</button>
        <button class="number" data-number="5">5</button>
        <button class="number" data-number="6">6</button>
        <button class="operator" data-operator="-">−</button>
        
        <!-- Row 4 -->
        <button class="number" data-number="1">1</button>
        <button class="number" data-number="2">2</button>
        <button class="number" data-number="3">3</button>
        <button class="operator" data-operator="+">+</button>
        
        <!-- Row 5 -->
        <button class="number" data-number="0">0</button>
        <button class="decimal" id="decimalBtn">.</button>
        <button class="equals" id="equalsBtn">=</button>
    </div>
    <footer>precision calc • floating point safe</footer>
</div>

<script>
    // ---------- DOM elements ----------
    const previousOperandEl = document.getElementById('previousOperand');
    const currentOperandEl = document.getElementById('currentOperand');

    // ---------- Calculator State ----------
    let currentOperand = '0';      // string representation (display)
    let previousOperand = '';      // stored as string for expression
    let operation = null;           // current operator (+, -, *, /, %)
    let shouldResetScreen = false;  // flag for new number after operation

    // ---------- Helper Functions ----------
    function formatNumber(numStr) {
        // format large numbers with commas? keep clean but we'll cap decimals
        if (numStr === '') return '';
        const num = parseFloat(numStr);
        if (isNaN(num)) return '0';
        
        // avoid scientific notation for very long decimals, but show up to 8 decimal digits nicely
        // However for big integers we keep them clean
        if (Number.isInteger(num)) {
            return num.toString();
        }
        // limit decimal places to 8 to avoid overflow in display
        return parseFloat(num.toFixed(8)).toString();
    }

    function updateDisplay() {
        // current display update
        if (currentOperand === '') {
            currentOperandEl.innerText = '0';
        } else {
            // display formatted version but keep original string for calculations?
            // formatting only for visual (remove trailing unnecessary .)
            let formatted = currentOperand;
            if (!isNaN(parseFloat(formatted)) && formatted.includes('.')) {
                let parts = formatted.split('.');
                if (parts[1] && parts[1].length > 8) {
                    formatted = parseFloat(formatted).toFixed(8).replace(/\.?0+$/, '');
                } else if (parts[1] && parts[1].length > 0) {
                    formatted = formatted.replace(/0+$/, '').replace(/\.$/, '');
                }
            }
            currentOperandEl.innerText = formatted || '0';
        }
        
        if (previousOperand !== '' && operation !== null) {
            let opSymbol = '';
            switch (operation) {
                case '+': opSymbol = '+'; break;
                case '-': opSymbol = '−'; break;
                case '*': opSymbol = '×'; break;
                case '/': opSymbol = '÷'; break;
                case '%': opSymbol = '%'; break;
                default: opSymbol = operation;
            }
            previousOperandEl.innerText = `${previousOperand} ${opSymbol}`;
        } else if (previousOperand !== '' && operation === null) {
            previousOperandEl.innerText = previousOperand;
        } else {
            previousOperandEl.innerText = '0';
        }
    }

    function appendNumber(number) {
        if (shouldResetScreen) {
            currentOperand = '';
            shouldResetScreen = false;
        }
        // Avoid multiple leading zeros
        if (number === '0' && currentOperand === '0') return;
        // Avoid more than one decimal point
        if (number === '.' && currentOperand.includes('.')) return;
        
        // if current operand is '0' and number is not '.' replace it
        if (currentOperand === '0' && number !== '.') {
            currentOperand = number;
        } else {
            currentOperand += number;
        }
        updateDisplay();
    }

    function clearAll() {
        currentOperand = '0';
        previousOperand = '';
        operation = null;
        shouldResetScreen = false;
        updateDisplay();
    }

    function deleteLast() {
        if (shouldResetScreen) return;
        if (currentOperand.length === 1 || (currentOperand.length === 2 && currentOperand.startsWith('-'))) {
            currentOperand = '0';
        } else {
            currentOperand = currentOperand.slice(0, -1);
            if (currentOperand === '' || currentOperand === '-') currentOperand = '0';
        }
        updateDisplay();
    }

    // core compute: operate on two numbers (prev, current)
    function compute(operationType, a, b) {
        let result;
        const numA = parseFloat(a);
        const numB = parseFloat(b);
        
        // Edge cases
        if (isNaN(numA) || isNaN(numB)) return NaN;
        
        switch (operationType) {
            case '+':
                result = numA + numB;
                break;
            case '-':
                result = numA - numB;
                break;
            case '*':
                result = numA * numB;
                break;
            case '/':
                if (numB === 0) return 'Error';
                result = numA / numB;
                break;
            case '%':
                result = numA % numB;
                break;
            default:
                return NaN;
        }
        // Round floating precision issues (like 0.1 + 0.2)
        // Use toFixed(10) and then parse to drop trailing zeros
        if (typeof result === 'number' && !isNaN(result)) {
            // Convert to avoid tiny floating errors
            result = parseFloat(result.toFixed(10));
        }
        return result;
    }

    function setOperation(op) {
        // if no current operand, do nothing unless previous exist but rarely
        if (currentOperand === '' && previousOperand === '') return;
        
        // if we have pending operation and current operand is valid, compute before switching
        if (operation !== null && !shouldResetScreen) {
            // compute pending operation first
            const computedValue = compute(operation, previousOperand, currentOperand);
            if (computedValue === 'Error') {
                currentOperand = 'Error';
                previousOperand = '';
                operation = null;
                shouldResetScreen = true;
                updateDisplay();
                // after error, operator can be set again, but we let the state handle
                // reset after pressing AC later. For now, prevent further operator until reset
                if (currentOperand === 'Error') return;
            } else {
                previousOperand = computedValue.toString();
                currentOperand = previousOperand;
                shouldResetScreen = true;  // next number will be fresh after showing result
            }
        }
        
        // For new operator after result, set operation
        if (operation !== null && shouldResetScreen) {
            // just replace the operation
            operation = op;
            // previousOperand already holds the computed result, keep it
            updateDisplay();
            return;
        }
        
        // first time set operation
        if (previousOperand === '' || operation === null) {
            previousOperand = currentOperand;
            operation = op;
            shouldResetScreen = true;
            updateDisplay();
        } else {
            // edge: if we already have operation but clicked another op without typing number
            operation = op;
            updateDisplay();
        }
    }

    function evaluate() {
        // No pending operation or missing values
        if (operation === null || shouldResetScreen) return;
        if (previousOperand === '' || currentOperand === '') return;
        
        const result = compute(operation, previousOperand, currentOperand);
        
        if (result === 'Error') {
            currentOperand = 'Error';
            previousOperand = '';
            operation = null;
            shouldResetScreen = true;
            updateDisplay();
            return;
        }
        
        // Convert result to string with nice formatting
        let resultStr = result.toString();
        // Handle huge decimal trailing
        if (resultStr.includes('.')) {
            let parts = resultStr.split('.');
            if (parts[1].length > 8) {
                resultStr = result.toFixed(8).replace(/\.?0+$/, '');
            }
        }
        currentOperand = resultStr;
        previousOperand = '';
        operation = null;
        shouldResetScreen = true;   // next number entry will start fresh
        updateDisplay();
    }

    // additional percent handling directly on current number if no pending operation?
    // we already added % as operator (modulo). But typical calculators also have quick % function.
    // In standard use, % as an operator works: 10 % 3 = 1
    // Also, we can extend % to behave as percentage when no second operand? but standard % in our grid works
    // like remainder. Good for robust usage. Also implement unary percent? Not necessary, but very intuitive.
    // However, we have extra feature: pressing % when no pending operation should convert current to percentage?
    // Not needed, but we follow standard style: modulo operator.
    // Additional: handle sqrt? not needed but works fine.

    // decimal bug-proof: when pressing decimal after evaluate (resetScreen) just works
    function handleDecimal() {
        if (shouldResetScreen) {
            currentOperand = '0';
            shouldResetScreen = false;
        }
        if (!currentOperand.includes('.')) {
            currentOperand += '.';
        } else {
            // already has decimal
            return;
        }
        updateDisplay();
    }

    // handle keyboard support (bonus for pro experience)
    function handleKeyboard(e) {
        const key = e.key;
        // numbers
        if (/^[0-9]$/.test(key)) {
            e.preventDefault();
            appendNumber(key);
        }
        // decimal point
        else if (key === '.') {
            e.preventDefault();
            handleDecimal();
        }
        // operators
        else if (key === '+') {
            e.preventDefault();
            setOperation('+');
        }
        else if (key === '-') {
            e.preventDefault();
            setOperation('-');
        }
        else if (key === '*') {
            e.preventDefault();
            setOperation('*');
        }
        else if (key === '/') {
            e.preventDefault();
            setOperation('/');
        }
        else if (key === '%') {
            e.preventDefault();
            setOperation('%');
        }
        // Enter or = for evaluate
        else if (key === 'Enter' || key === '=') {
            e.preventDefault();
            evaluate();
        }
        // Backspace for delete
        else if (key === 'Backspace') {
            e.preventDefault();
            deleteLast();
        }
        // Escape or Delete for AC
        else if (key === 'Escape' || key === 'Delete') {
            e.preventDefault();
            clearAll();
        }
    }

    // ----- attach event listeners (mouse/ touch) -----
    function initEventListeners() {
        // numeric buttons
        document.querySelectorAll('.number').forEach(btn => {
            btn.addEventListener('click', () => {
                const num = btn.getAttribute('data-number');
                if (num !== null) appendNumber(num);
            });
        });
        
        // operator buttons
        document.querySelectorAll('.operator').forEach(btn => {
            btn.addEventListener('click', () => {
                const op = btn.getAttribute('data-operator');
                if (op) setOperation(op);
            });
        });
        
        // equals
        const equalsBtn = document.getElementById('equalsBtn');
        if (equalsBtn) equalsBtn.addEventListener('click', evaluate);
        
        // clear
        const clearBtn = document.getElementById('clearBtn');
        if (clearBtn) clearBtn.addEventListener('click', clearAll);
        
        // delete (backspace)
        const deleteBtn = document.getElementById('deleteBtn');
        if (deleteBtn) deleteBtn.addEventListener('click', deleteLast);
        
        // decimal
        const decimalBtn = document.getElementById('decimalBtn');
        if (decimalBtn) decimalBtn.addEventListener('click', handleDecimal);
        
        // Keyboard support
        window.addEventListener('keydown', handleKeyboard);
    }

    // extra safety: if current operand is error after keyboard, reset via AC.
    // reset any non-numeric residue
    function initialSanity() {
        clearAll();
    }
    
    // start app
    initialSanity();
    initEventListeners();
</script>
</body>
</html>
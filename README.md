# Inventory-Management-2-
This is a web or mobile-based application designed to streamline the management of footwear stock for a retail business.

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Create Account - Shoe Inventory System</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f4f5f7;
            color: #202124;
        }
        header {
            background: #1e3a8a;
            color: white;
            padding: 20px 24px;
        }
        header h1 {
            margin: 0;
            text-align: center;
            font-size: 24px;
        }
        .container {
            padding: 24px;
            max-width: 600px;
            margin: 40px auto;
        }
        .card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            -webkit-box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            -moz-box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            margin-bottom: 18px;
        }
        .card h2 {
            margin-top: 0;
            text-align: center;
        }
        .field-row {
            display: grid;
            grid-template-columns: 1fr;
            gap: 16px;
            margin-bottom: 16px;
        }
        .field-row > div {
            display: flex;
            flex-direction: column;
        }
        label {
            display: block;
            font-weight: 600;
            margin-bottom: 8px;
        }
        input {
            width: 100%;
            padding: 10px;
            border: 1px solid #d1d5db;
            border-radius: 8px;
            font-size: 14px;
            box-sizing: border-box;
        }
        input:focus {
            outline: none;
            border-color: #2563eb;
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
        }
        button.action-btn {
            margin-top: 16px;
            background: #16a34a;
            color: white;
            border: none;
            padding: 10px 16px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            display: block;
            margin: 0 auto;
        }
        button.action-btn:hover {
            background: #15803d;
        }
        .form-actions {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }
        .auth-links {
            text-align: center;
            margin-top: 20px;
        }
        .auth-links a {
            color: #2563eb;
            text-decoration: none;
            font-size: 14px;
        }
        .auth-links a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <header>
        <h1>Shoe Inventory System - Create Account</h1>
    </header>

    <div class="container">
        <div class="card">
            <h2>Create Account</h2>
            <form id="register-form">
                <div class="field-row">
                    <div>
                        <label for="reg-fullname">Full Name</label>
                        <input id="reg-fullname" type="text" placeholder="Enter your full name" required>
                    </div>
                </div>
                <div class="field-row">
                    <div>
                        <label for="reg-username">Username</label>
                        <input id="reg-username" type="text" placeholder="Choose a username" required>
                    </div>
                </div>
                <div class="field-row">
                    <div>
                        <label for="reg-password">Password</label>
                        <input id="reg-password" type="password" placeholder="Enter a strong password" required>
                    </div>
                </div>
                <div class="field-row">
                    <div>
                        <label for="reg-confirm-password">Confirm Password</label>
                        <input id="reg-confirm-password" type="password" placeholder="Confirm your password" required>
                    </div>
                </div>
                <div class="form-actions">
                    <button class="action-btn" type="button" onclick="location.href='logIn.html'">Create Account</button>
                </div>
            </form>
            <div class="auth-links">
                Already have an account? <a href="logIn.html">Login Here</a>
            </div>
        </div>
    </div>





    <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shoe Inventory System</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f4f5f7;
            color: #202124;
        }
        header {
            background: #1e3a8a;
            color: white;
            padding: 20px 24px;
        }
        header h1 {
            margin: 0;
            font-size: 24px;
        }
        .toolbar {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 16px;
        }
        .toolbar a {
            text-decoration: none;
            padding: 10px 16px;
            border-radius: 8px;
            display: inline-flex;
            align-items: center;
            justify-content: center;
            background: #2563eb;
            color: white;
            box-shadow: 0 2px 8px rgba(0,0,0,0.12);
        }
        .toolbar a:hover {
            background: #1d4ed8;
        }
        .container {
            padding: 24px;
            max-width: 1200px;
            margin: 0 auto;
        }
        .section {
            display: none;
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            -webkit-box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            -moz-box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            margin-bottom: 24px;
        }
        .section:target,
        .section:first-of-type {
            display: block;
        }
        .section h2 {
            margin-top: 0;
        }
        .card {
            margin-bottom: 18px;
        }
        .field-row {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 16px;
            margin-bottom: 16px;
        }
        .field-row > div {
            display: flex;
            flex-direction: column;
        }
        label {
            display: block;
            font-weight: 600;
            margin-bottom: 8px;
        }
        input, select {
            width: 90%;
            padding: 10px;
            border: 1px solid #d1d5db;
            border-radius: 8px;
            font-size: 14px;
        }
        button.action-btn {
            margin-top: 16px;
            background: #16a34a;
            color: white;
            border: none;
            padding: 10px 16px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
        }
        button.action-btn:hover {
            background: #15803d;
        }
        .table-wrap {
            overflow-x: auto;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            min-width: 720px;
        }
        th, td {
            padding: 12px 14px;
            border-bottom: 1px solid #e5e7eb;
            text-align: left;
        }
        th {
            background: #eff6ff;
            color: #1f2937;
        }
        .small-note {
            font-size: 13px;
            color: #6b7280;
            margin-top: 8px;
        }
        .auth-links {
            text-align: center;
            margin-top: 20px;
        }
        .auth-links a {
            color: #2563eb;
            text-decoration: none;
            font-size: 14px;
        }
        .auth-links a:hover {
            text-decoration: underline;
        }
        .form-actions {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }
    </style>
</head>
<body>
    <header>
        <h1>Shoe Inventory Dashboard</h1>
        <p class="small-note">Use the buttons below to manage inventory, stock in, and stock out history.</p>
        <div class="toolbar">
            <a href="#add-inventory">Add Inventory</a>
            <a href="#view-stock">View Stock</a>
            <a href="#stock-in">Stock In</a>
            <a href="#stock-in-history">Stock In History</a>
            <a href="#stock-out">Stock Out</a>
            <a href="#stock-out-history">Stock Out History</a>
            <a href="logIn.html">Logout</a>
        </div>
    </header>

    <div class="container">
        <section id="add-inventory" class="section">
            <h2>Add Shoe Inventory</h2>
            <div class="card">
                <form id="add-form">
                    <div class="field-row">
                        <div>
                            <label for="add-product-code">Product Code</label>
                            <input id="add-product-code" type="text" placeholder="e.g. SHOE-001" required>
                        </div>
                        <div>
                            <label for="add-brand">Brand Name</label>
                            <input id="add-brand" type="text" placeholder="e.g. Nike" required>
                        </div>
                        <div>
                            <label for="add-item">Item Name</label>
                            <input id="add-item" type="text" placeholder="e.g. Running Shoe" required>
                        </div>
                        <div>
                            <label for="add-type">Type</label>
                            <input id="add-type" type="text" placeholder="e.g. Sports" required>
                        </div>
                    </div>
                    <div class="field-row">
                        <div>
                            <label for="add-gender">Gender</label>
                            <select id="add-gender" required>
                                <option value="">Select gender</option>
                                <option value="Male">Male</option>
                                <option value="Female">Female</option>
                                <option value="Unisex">Unisex</option>
                            </select>
                        </div>
                        <div>
                            <label for="add-size">Size</label>
                            <input id="add-size" type="number" min="1" max="20" placeholder="e.g. 10" required>
                        </div>
                        <div>
                            <label for="add-color">Color</label>
                            <input id="add-color" type="text" placeholder="e.g. Black" required>
                        </div>
                        <div>
                            <label for="add-material">Material</label>
                            <input id="add-material" type="text" placeholder="e.g. Leather" required>
                        </div>
                    </div>
                    <div class="field-row">
                        <div>
                            <label for="add-quantity">Initial Stock Quantity</label>
                            <input id="add-quantity" type="number" min="1" placeholder="e.g. 20" required>
                        </div>
                        <div>
                            <label for="add-price">Price (PHP)</label>
                            <input id="add-price" type="number" min="0" step="0.01" placeholder="e.g. 2500.00" required>
                        </div>
                    </div>
                    <button class="action-btn" type="submit">Add Inventory Item</button>
                </form>
            </div>
        </section>

        <section id="view-stock" class="section">
            <h2>View Current Stock</h2>
            <div class="table-wrap">
                <table id="stock-table">
                    <thead>
                        <tr>
                            <th>Product Code</th>
                            <th>Brand</th>
                            <th>Item</th>
                            <th>Type</th>
                            <th>Gender</th>
                            <th>Size</th>
                            <th>Color</th>
                            <th>Material</th>
                            <th>Qty</th>
                            <th>Price</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td colspan="10">No stock data available yet.</td></tr>
                    </tbody>
                </table>
            </div>
        </section>

        <section id="stock-in" class="section">
            <h2>Stock In</h2>
            <div class="card">
                <form id="stock-in-form">
                    <div class="field-row">
                        <div>
                            <label for="stock-in-product">Select Product</label>
                            <select id="stock-in-product" required>
                                <option value="">Select item</option>
                            </select>
                        </div>
                        <div>
                            <label for="stock-in-quantity">Quantity In</label>
                            <input id="stock-in-quantity" type="number" min="1" placeholder="e.g. 10" required>
                        </div>
                    </div>
                    <button class="action-btn" type="submit">Add Stock In</button>
                </form>
            </div>
        </section>

        <section id="stock-in-history" class="section">
            <h2>Stock In History</h2>
            <div class="table-wrap">
                <table id="stock-in-history-table">
                    <thead>
                        <tr>
                            <th>Date / Time</th>
                            <th>Product Code</th>
                            <th>Item</th>
                            <th>Quantity In</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td colspan="4">No stock in history yet.</td></tr>
                    </tbody>
                </table>
            </div>
        </section>

        <section id="stock-out" class="section">
            <h2>Stock Out</h2>
            <div class="card">
                <form id="stock-out-form">
                    <div class="field-row">
                        <div>
                            <label for="stock-out-product">Select Product</label>
                            <select id="stock-out-product" required>
                                <option value="">Select item</option>
                            </select>
                        </div>
                        <div>
                            <label for="stock-out-quantity">Quantity Out</label>
                            <input id="stock-out-quantity" type="number" min="1" placeholder="e.g. 5" required>
                        </div>
                    </div>
                    <button class="action-btn" type="submit">Record Stock Out</button>
                </form>
            </div>
        </section>

        <section id="stock-out-history" class="section">
            <h2>Stock Out History</h2>
            <div class="table-wrap">
                <table id="stock-out-history-table">
                    <thead>
                        <tr>
                            <th>Date / Time</th>
                            <th>Product Code</th>
                            <th>Item</th>
                            <th>Quantity Out</th>
                        </tr>
                    </thead>
                    <tbody>
                        <tr><td colspan="4">No stock out history yet.</td></tr>
                    </tbody>
                </table>
            </div>
        </section>
    </div>

    <script>
        const inventory = [];
        const stockInHistory = [];
        const stockOutHistory = [];

        const sections = document.querySelectorAll('.section');
        const navButtons = document.querySelectorAll('.toolbar button');

        navButtons.forEach(button => {
            button.addEventListener('click', () => {
                navButtons.forEach(btn => btn.classList.remove('active'));
                sections.forEach(section => section.classList.remove('active'));
                button.classList.add('active');
                document.getElementById(button.dataset.target).classList.add('active');
                updateSelectMenus();
            });
        });

        function notify(message) {
            alert(message);
        }

        function formatCurrency(value) {
            return value.toLocaleString('en-PH', { style: 'currency', currency: 'PHP' });
        }

        function updateSelectMenus() {
            const stockInSelect = document.getElementById('stock-in-product');
            const stockOutSelect = document.getElementById('stock-out-product');
            [stockInSelect, stockOutSelect].forEach(select => {
                select.innerHTML = '<option value="">Select item</option>';
                inventory.forEach((item, index) => {
                    const option = document.createElement('option');
                    option.value = index;
                    option.textContent = `${item.productCode} — ${item.itemName} (${item.brandName})`;
                    select.appendChild(option);
                });
            });
        }

        function refreshStockTable() {
            const tbody = document.querySelector('#stock-table tbody');
            tbody.innerHTML = '';
            if (inventory.length === 0) {
                const row = document.createElement('tr');
                row.innerHTML = '<td colspan="10">No stock data available yet.</td>';
                tbody.appendChild(row);
                return;
            }
            inventory.forEach(item => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${item.productCode}</td>
                    <td>${item.brandName}</td>
                    <td>${item.itemName}</td>
                    <td>${item.type}</td>
                    <td>${item.gender}</td>
                    <td>${item.size}</td>
                    <td>${item.color}</td>
                    <td>${item.material}</td>
                    <td>${item.quantity}</td>
                    <td>${formatCurrency(item.price)}</td>
                `;
                tbody.appendChild(row);
            });
        }

        function refreshHistoryTable(tableId, historyList) {
            const tbody = document.querySelector(`${tableId} tbody`);
            tbody.innerHTML = '';
            if (historyList.length === 0) {
                const row = document.createElement('tr');
                row.innerHTML = '<td colspan="4">No history available yet.</td>';
                tbody.appendChild(row);
                return;
            }
            historyList.forEach(entry => {
                const row = document.createElement('tr');
                row.innerHTML = `
                    <td>${entry.dateTime}</td>
                    <td>${entry.productCode}</td>
                    <td>${entry.itemName}</td>
                    <td>${entry.quantity}</td>
                `;
                tbody.appendChild(row);
            });
        }

        document.getElementById('add-form').addEventListener('submit', event => {
            event.preventDefault();
            const newItem = {
                productCode: document.getElementById('add-product-code').value.trim(),
                brandName: document.getElementById('add-brand').value.trim(),
                itemName: document.getElementById('add-item').value.trim(),
                type: document.getElementById('add-type').value.trim(),
                gender: document.getElementById('add-gender').value,
                size: document.getElementById('add-size').value,
                color: document.getElementById('add-color').value.trim(),
                material: document.getElementById('add-material').value.trim(),
                quantity: Number(document.getElementById('add-quantity').value),
                price: Number(document.getElementById('add-price').value)
            };
            if (!newItem.productCode || !newItem.brandName || !newItem.itemName) {
                notify('Please fill in all required fields.');
                return;
            }
            const duplicate = inventory.some(item => item.productCode === newItem.productCode);
            if (duplicate) {
                notify('Product code already exists. Use a unique product code.');
                return;
            }
            inventory.push(newItem);
            notify('Inventory item added successfully.');
            document.getElementById('add-form').reset();
            updateSelectMenus();
            refreshStockTable();
        });

        document.getElementById('stock-in-form').addEventListener('submit', event => {
            event.preventDefault();
            const selectedIndex = document.getElementById('stock-in-product').value;
            const quantityIn = Number(document.getElementById('stock-in-quantity').value);
            if (selectedIndex === '' || quantityIn <= 0) {
                notify('Select an item and enter a valid quantity.');
                return;
            }
            const item = inventory[selectedIndex];
            item.quantity += quantityIn;
            const entry = {
                dateTime: new Date().toLocaleString(),
                productCode: item.productCode,
                itemName: item.itemName,
                quantity: quantityIn
            };
            stockInHistory.unshift(entry);
            notify('Stock in recorded successfully.');
            document.getElementById('stock-in-form').reset();
            refreshStockTable();
            refreshHistoryTable('#stock-in-history-table', stockInHistory);
        });

        document.getElementById('stock-out-form').addEventListener('submit', event => {
            event.preventDefault();
            const selectedIndex = document.getElementById('stock-out-product').value;
            const quantityOut = Number(document.getElementById('stock-out-quantity').value);
            if (selectedIndex === '' || quantityOut <= 0) {
                notify('Select an item and enter a valid quantity.');
                return;
            }
            const item = inventory[selectedIndex];
            if (quantityOut > item.quantity) {
                notify('Insufficient stock. Reduce the quantity or update stock first.');
                return;
            }
            item.quantity -= quantityOut;
            const entry = {
                dateTime: new Date().toLocaleString(),
                productCode: item.productCode,
                itemName: item.itemName,
                quantity: quantityOut
            };
            stockOutHistory.unshift(entry);
            notify('Stock out recorded successfully.');
            document.getElementById('stock-out-form').reset();
            refreshStockTable();
            refreshHistoryTable('#stock-out-history-table', stockOutHistory);
        });

        refreshStockTable();
        updateSelectMenus();
    </script>
</body>
</html>






<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login - Shoe Inventory System</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f4f5f7;
            color: #202124;
        }
        header {
            background: #1e3a8a;
            color: white;
            padding: 20px 24px;
        }
        header h1 {
            margin: 0;
            font-size: 24px;
            text-align: center;
        }
        .container {
            padding: 24px;
            max-width: 600px;
            margin: 60px auto;
        }
        .card {
            background: white;
            border-radius: 16px;
            padding: 24px;
            box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            -webkit-box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            -moz-box-shadow: 1px 1px 10px 5px rgba(0,0,0,1);
            margin-bottom: 18px;
        }
        .card h2 {
            margin-top: 0;
            text-align: center;
        }
        .field-row {
            display: grid;
            grid-template-columns: 1fr;
            gap: 16px;
            margin-bottom: 16px;
        }
        .field-row > div {
            display: flex;
            flex-direction: column;
        }
        label {
            display: block;
            font-weight: 600;
            margin-bottom: 8px;
        }
        input {
            width: 100%;
            padding: 10px;
            border: 1px solid #d1d5db;
            border-radius: 8px;
            font-size: 14px;
            box-sizing: border-box;
        }
        input:focus {
            outline: none;
            border-color: #2563eb;
            box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.1);
        }
        button.action-btn {
            margin-top: 16px;
            background: #16a34a;
            color: white;
            border: none;
            padding: 10px 16px;
            border-radius: 8px;
            cursor: pointer;
            font-size: 14px;
            display: block;
            margin: 0 auto;
        }
        button.action-btn:hover {
            background: #15803d;
        }
        .form-actions {
            display: flex;
            gap: 10px;
            margin-top: 20px;
        }
        .auth-links {
            text-align: center;
            margin-top: 20px;
        }
        .auth-links a {
            color: #2563eb;
            text-decoration: none;
            font-size: 14px;
        }
        .auth-links a:hover {
            text-decoration: underline;
        }
    </style>
</head>
<body>
    <header>
        <h1>Shoe Inventory System - Login</h1>
    </header>

    <div class="container">
        <div class="card">
            <h2>Login to Inventory System</h2>
            <form id="login-form">
                <div class="field-row">
                    <div>
                        <label for="login-username">Username</label>
                        <input id="login-username" type="text" placeholder="Enter your username" required>
                    </div>
                </div>
                <div class="field-row">
                    <div>
                        <label for="login-password">Password</label>
                        <input id="login-password" type="password" placeholder="Enter your password" required>
                    </div>
                </div>
                <div class="form-actions">
                    <button class="action-btn" type="button" onclick="location.href='inventWebPage.html'">Login</button>
                </div>
            </form>
            <div class="auth-links">
                Don't have an account? <a href="createAccount.html">Create Account</a>
            </div>
        </div>
    </div>
</body>
</html>

</body>
</html>

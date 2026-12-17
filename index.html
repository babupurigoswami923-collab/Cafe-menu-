<!DOCTYPE html>
<html lang="hi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Cafe Digital Menu</title>
    <style>
        * { box-sizing: border-box; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            background: #f6f2ed;
            margin: 0;
            padding: 15px 15px 95px 15px;
            color: #2d241e;
        }
        .header {
            text-align: center;
            background: #4e342e;
            color: #fff;
            padding: 20px 15px;
            border-radius: 14px;
            margin-bottom: 18px;
            box-shadow: 0 4px 10px rgba(78, 52, 46, 0.2);
        }
        .header h1 { margin: 0 0 6px 0; font-size: 24px; }
        .header p { margin: 0; font-size: 13px; opacity: 0.9; }

        .category-title {
            font-size: 16px;
            font-weight: bold;
            color: #4e342e;
            margin: 18px 0 8px 4px;
            border-left: 4px solid #8d6e63;
            padding-left: 8px;
        }
        .menu-item {
            background: #fff;
            padding: 12px 15px;
            margin-bottom: 10px;
            border-radius: 12px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 6px rgba(0,0,0,0.06);
        }
        .item-info h3 { margin: 0 0 4px 0; font-size: 15px; }
        .item-info span { color: #2e7d32; font-weight: bold; font-size: 14px; }

        .qty-box { display: flex; align-items: center; gap: 10px; }
        .qty-box button {
            background: #4e342e;
            color: white;
            border: none;
            width: 30px;
            height: 30px;
            border-radius: 8px;
            font-size: 18px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
        }
        .qty-box b { min-width: 18px; text-align: center; font-size: 15px; }

        .customer-form {
            background: #fff;
            padding: 16px;
            border-radius: 12px;
            margin-top: 20px;
            box-shadow: 0 2px 6px rgba(0,0,0,0.06);
        }
        .customer-form label { display: block; font-size: 14px; font-weight: bold; margin-bottom: 5px; }
        .customer-form input {
            width: 100%;
            padding: 11px;
            margin-bottom: 12px;
            border: 1px solid #d7ccc8;
            border-radius: 8px;
            font-size: 14px;
        }

        .bottom-bar {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: #fff;
            padding: 12px 15px;
            box-shadow: 0 -3px 12px rgba(0,0,0,0.1);
            display: flex;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
        }
        .total-info { font-size: 14px; color: #555; }
        .total-info b { display: block; font-size: 18px; color: #2d241e; }
        .order-btn {
            background: #25D366;
            color: white;
            border: none;
            padding: 12px 18px;
            font-size: 15px;
            font-weight: bold;
            border-radius: 10px;
            cursor: pointer;
            white-space: nowrap;
        }
    </style>
</head>
<body>

    <div class="header">
        <h1>☕ Apna Cafe</h1>
        <p>Pasand ki cheezein select karein aur WhatsApp par order bhejein</p>
    </div>

    <div id="menu"></div>

    <div class="customer-form">
        <label for="custName">Aapka Naam *</label>
        <input type="text" id="custName" placeholder="Apna naam likhein...">

        <label for="tableNo">Table Number (Optional)</label>
        <input type="text" id="tableNo" placeholder="Jaise: Table 3">
    </div>

    <div class="bottom-bar">
        <div class="total-info">
            Total Bill
            <b>₹<span id="totalPrice">0</span></b>
        </div>
        <button class="order-btn" onclick="sendWhatsApp()">📲 Order on WhatsApp</button>
    </div>

    <script>
        // 1. Apna WhatsApp number yahan dalein (91 ke saath, bina + ya space ke)
        const CAFE_WHATSAPP = "919876543210";

        // 2. Yahan apne cafe ka menu badal sakte hain
        const menuData = [
            {
                category: "☕ Chai & Coffee",
                items: [
                    { name: "Masala Chai", price: 20 },
                    { name: "Kulhad Chai", price: 30 },
                    { name: "Hot Coffee", price: 50 },
                    { name: "Cold Coffee", price: 80 }
                ]
            },
            {
                category: "🍔 Fast Food & Snacks",
                items: [
                    { name: "Veg Grilled Sandwich", price: 60 },
                    { name: "Cheese Burger", price: 90 },
                    { name: "French Fries", price: 70 },
                    { name: "Veg Maggi", price: 50 },
                    { name: "Cheese Pizza (Regular)", price: 150 }
                ]
            }
        ];

        const cart = {};
        const menuDiv = document.getElementById("menu");
        let itemId = 0;

        menuData.forEach(group => {
            const catTitle = document.createElement("div");
            catTitle.className = "category-title";
            catTitle.innerText = group.category;
            menuDiv.appendChild(catTitle);

            group.items.forEach(item => {
                const currentId = itemId++;
                cart[currentId] = { name: item.name, price: item.price, qty: 0 };

                const card = document.createElement("div");
                card.className = "menu-item";
                card.innerHTML = `
                    <div class="item-info">
                        <h3>${item.name}</h3>
                        <span>₹${item.price}</span>
                    </div>
                    <div class="qty-box">
                        <button onclick="updateQty(${currentId}, -1)">-</button>
                        <b id="qty-${currentId}">0</b>
                        <button onclick="updateQty(${currentId}, 1)">+</button>
                    </div>
                `;
                menuDiv.appendChild(card);
            });
        });

        function updateQty(id, change) {
            cart[id].qty = Math.max(0, cart[id].qty + change);
            document.getElementById(`qty-${id}`).innerText = cart[id].qty;

            let total = 0;
            Object.values(cart).forEach(item => {
                total += item.price * item.qty;
            });
            document.getElementById("totalPrice").innerText = total;
        }

        function sendWhatsApp() {
            const name = document.getElementById("custName").value.trim();
            const table = document.getElementById("tableNo").value.trim();

            if (!name) {
                alert("Kripya apna naam likhein!");
                document.getElementById("custName").focus();
                return;
            }

            let orderText = `*Naya Cafe Order!* ☕\n`;
            orderText += `*Naam:* ${name}\n`;
            if (table) orderText += `*Table:* ${table}\n`;
            orderText += `\n*Order Details:*\n`;

            let total = 0;
            let hasItems = false;

            Object.values(cart).forEach(item => {
                if (item.qty > 0) {
                    hasItems = true;
                    const sub = item.price * item.qty;
                    total += sub;
                    orderText += `• ${item.name} x ${item.qty} = ₹${sub}\n`;
                }
            });

            if (!hasItems) {
                alert("Kripya kam se kam ek item select karein!");
                return;
            }

            orderText += `\n*Total Bill: ₹${total}*`;

            const url = `https://wa.me/${CAFE_WHATSAPP}?text=${encodeURIComponent(orderText)}`;
            window.open(url, "_blank");
        }
    </script>

</body>
</html>

# Smart Canteen

Smart Canteen is a web-based food ordering system designed to eliminate queues in canteens by enabling users to pre-order food, pay via UPI, and collect orders using a token system.

---

## 🚀 Features

### 👤 User (No Login Required)

* Auto guest user system (no signup/login)
* Browse categorized menu (Tiffins, Lunch, Snacks, Chinese, Drinks)
* Add items to cart and place orders
* Pay using UPI (PhonePe / Google Pay)
* QR code payment fallback
* Enter UPI transaction ID
* Receive token number
* Track order status in real-time

---

### 🛠 Admin Dashboard

* Secure login (`admin / admin`)
* View all orders
* Minimal control: mark order as **READY / NOT READY**
* Live order updates

---

### 💳 Payment System

* UPI Deep Link integration
* Supports PhonePe & Google Pay
* QR code for universal payment
* Transaction ID validation (format-based)

---

### 🎟 Token System

* Unique token generated per order
* Used for food pickup
* QR code for order verification

---

### 🔄 Order Tracking

* Order states:

  * `CONFIRMED`
  * `PREPARING`
  * `READY`
* Real-time updates (polling-based)

---

## 🧱 Tech Stack

* **Frontend:** HTML, CSS, JavaScript
* **Storage:** LocalStorage (for demo)
* **Payment:** UPI Deep Linking + QR Code
* **Realtime:** Polling (setInterval)

---

## ⚙️ How It Works

1. User opens app → selects **User / Admin**
2. User browses menu and adds items
3. Places order → proceeds to payment
4. Pays via PhonePe / Google Pay or QR
5. Enters transaction ID
6. Receives token number
7. Tracks order status
8. Collects food when marked READY

---

## 🔐 Admin Access

```
Username: admin
Password: admin
```

---

## ⚠️ Limitations

* No real payment verification (no payment gateway used)
* Transaction ID is validated only by format
* Data stored in browser (LocalStorage)

---

## 🔮 Future Improvements

* Payment gateway integration (Razorpay / Stripe)
* Push notifications
* Order analytics dashboard
* Time-slot based ordering
* Backend database (MongoDB / MySQL)

---

## 🎯 Project Goal

To build a simple and practical system that reduces waiting time in canteens using digital ordering, UPI payments, and token-based pickup.

---

## 📌 Tagline

**Skip the queue — order, pay, and pick up with a token.**

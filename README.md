# 💸 Account Transfer System with Balance Validation in Node.js

## 🧩 Overview
This project demonstrates how to perform **secure money transfers** between user accounts using **Node.js**, **Express.js**, and **MongoDB**, without using database-level transactions.  
It ensures data consistency through **logical validation** and **sequential updates**.

## 🚀 Features
- ✅ Validate sender and receiver account existence
- 💰 Ensure sufficient balance before transfer
- 🔁 Sequential updates without database transactions
- ⚙️ Meaningful error handling for insufficient balance or invalid accounts
- 🧾 Demonstrates both success and failure scenarios

## 🛠️ Technologies Used
- Node.js  
- Express.js  
- MongoDB (via Mongoose ODM)

## 📦 Setup Instructions
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/nodejs-balance-validation-transfer.git
Navigate to the folder:

cd nodejs-balance-validation-transfer
Install dependencies:

npm install express mongoose
Start MongoDB (ensure it’s running locally or via Atlas).

Run the server:

node app.js
🧠 Database Setup
Create a users collection with sample documents:

[
  { "_id": "user1", "name": "Alice", "balance": 1000 },
  { "_id": "user2", "name": "Bob", "balance": 500 }
]
🧩 API Endpoints
🔹 POST /transfer
Transfers money between two users.

Request Body:
{
  "from": "user1",
  "to": "user2",
  "amount": 200
}
Example Responses:
✅ Successful Transfer

{
  "message": "Transfer successful",
  "from": { "name": "Alice", "balance": 800 },
  "to": { "name": "Bob", "balance": 700 }
}
❌ Insufficient Balance

{
  "message": "Insufficient balance. Transfer aborted."
}
❌ Invalid Accounts

{
  "message": "Sender or receiver account not found."
}
🔍 Core Logic
Fetch sender and receiver documents from MongoDB.

Validate both accounts exist.

Check sender balance ≥ transfer amount.

Deduct from sender → Save → Add to receiver → Save.

Return updated balances or an error message.

🧪 Testing
Use Postman or curl to test:

curl -X POST http://localhost:3000/transfer \
  -H "Content-Type: application/json" \
  -d '{"from":"user1","to":"user2","amount":200}'
🧠 Learning Outcomes
Perform dependent multi-document updates without transactions

Validate account balances before applying updates

Write robust, error-resistant application logic

Understand consistency handling at the application level

⚙️ Future Enhancements
Add user registration and authentication

Implement transaction support using MongoDB sessions

Include detailed transfer history logging
Cloud-Based Real-Time WhatsApp Clone Application
📌 Project Overview

A Cloud-Based Real-Time WhatsApp Clone is an Android application that enables users to send and receive messages instantly using cloud backend services. The app supports real-time messaging, authentication, media sharing, and online/offline status tracking.

This project demonstrates skills in Android development, real-time databases, cloud integration, and scalable backend architecture.

🛠 Tech Stack

Frontend (Mobile App):

Android (Java or Kotlin)

XML (UI Design)

Backend & Cloud Services:

Firebase (Authentication, Firestore, Realtime DB, Cloud Storage, FCM)

OR Amazon Web Services (API Gateway, Lambda, DynamoDB, S3)

OR Google Cloud Platform

🚀 Key Features

✔ User Registration & Login (Phone/Email OTP)
✔ One-to-One Real-Time Chat
✔ Send Text Messages
✔ Send Images & Media
✔ Online / Offline Status
✔ Last Seen Feature
✔ Push Notifications
✔ Profile Update
✔ Cloud-based Message Storage

🏗 System Architecture

User A (Android App)
⬇
Cloud Database
⬇
Push Notification Service
⬇
User B (Android App)

Real-time synchronization handled via cloud backend.
<h2 align="center">📱 System Architecture</h2>

<p align="center">
  <img src="ChatGPT Image Feb 15, 2026, 01_41_14 PM.png" width="600"/>
</p>


🚀 Architecture Overview (AWS Version)

Android App
⬇
API Gateway
⬇
Lambda (Backend Logic)
⬇
DynamoDB (Messages & Users)
⬇
SNS (Push Notification)
<h2 align="center">📱 System Architecture</h2>

<p align="center">
  <img src="ChatGPT Image Feb 15, 2026, 01_39_25 PM.png" width="600"/>
</p>


📂 Project Modules
1️⃣ Authentication Module

Secure user login

OTP verification

Token-based session management

2️⃣ Chat Module

Real-time messaging

Message status (sent, delivered, read)

Chat UI similar to WhatsApp

3️⃣ Cloud Database Module

Store messages in Firestore / Realtime DB

Store media in Cloud Storage

4️⃣ Notification Module

Push notifications using FCM

💡 How Real-Time Messaging Works

User sends message.

Message is stored in cloud database.

Database triggers listener on receiver side.

Receiver app updates instantly.

Notification is sent if app is backgrounded.

# Cloud-based--Real-time--Whatsapp-Clone-Application-project

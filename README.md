# 🔐 Secure Online Auction System using SSL

## 👨‍🎓 Student Details

**Name:** Pratham Kumar
**SRN:** PES2UG24CS368

---

## 📖 Introduction

### 🔹 What is SSL?

SSL (Secure Sockets Layer) is a security protocol used to establish **encrypted communication** between a client and a server. It ensures that data transmitted over the network remains **confidential, authenticated, and tamper-proof**.

SSL works by:

* Generating a **certificate and private key**
* Establishing a **secure handshake**
* Encrypting all data exchanged between client and server

---

### 🔹 How SSL Works

1. Server generates SSL certificate and private key
2. Client requests connection
3. SSL handshake is performed
4. Secure encrypted channel is established
5. Data is transmitted safely

---

### 🔹 What is TCP?

TCP (Transmission Control Protocol) is a **reliable, connection-oriented protocol** used for communication between systems.

Key features:

* Reliable data transfer
* Error checking
* Ordered delivery
* Connection establishment (3-way handshake)

---

### 🔹 How TCP Works

1. Connection established using **3-way handshake**
2. Data is sent in packets
3. Receiver acknowledges packets
4. Ensures correct and complete delivery

---

## 📌 Project Overview

This project implements a **Secure Online Auction System** using **SSL over TCP sockets**.
It simulates a real-time auction where multiple clients connect to a server and participate in bidding securely.

### 🔹 Working Principle

* Server starts and waits for clients
* Clients connect securely using SSL
* Auction is conducted in multiple rounds
* Bids are collected and validated
* Highest bidder wins
* Final summary and leaderboard are generated

---

## ⚙️ Technologies Used

* Python (Socket Programming)
* SSL/TLS (Secure Communication)
* TCP Protocol
* Multi-client Networking

---

## 📁 Project Structure

```text
CN-Online-Auction-SSL/
│
├── client_ssl.py
├── server_ssl.py
├── generate_cert.py
│
├── Screenshots/
├── report/
│   └── Report.pdf
│
└── README.md
```

---

## 🚀 Setup and Execution

### 🔹 Step 1: Generate SSL Certificate (Server)

```bash
python generate_cert.py
```

---

### 🔹 Step 2: Start Server (Windows)

```bash
python server_ssl.py
```

---

### 🔹 Step 3: Run Clients (Ubuntu)

```bash
python3 client_ssl.py
```

Enter:

* Server IP address
* Client name

---

## 🌐 Execution Flow

### 🔹 Initial Setup

![Initial Files](Screenshots/01_initial_files.png)
![Certificate Generated](Screenshots/02_certificate_generated.png)
![Server Started](Screenshots/03_server_started.png)
![IP Configuration](Screenshots/04_ipconfig.png)
![Client 1 Connected](Screenshots/05_client1_connected.png)
![Client 2 Connected](Screenshots/06_client2_connected.png)

---

## 🏛️ Government Auction (Option A)

### 🔹 Auction Start

![Choice A](Screenshots/07_choice_A.png)
![Starting Auction](Screenshots/08_starting_auction_A.png)

---

### 🔹 Bidding Rounds

![Round 1](Screenshots/09_round1_server_A.png)
![Round 2](Screenshots/10_round2_server_A.png)
![Client 1 Bidding](Screenshots/11_client1_bidding_A.png)
![Client 2 Bidding](Screenshots/12_client2_bidding_A.png)

---

### 🔹 Results

![Client 1 Result](Screenshots/13_client1_result_A.png)
![Client 2 Result](Screenshots/14_client2_result_A.png)
![Final Summary](Screenshots/15_final_summary_A.png)

---

## 🏢 Private Auction (Option B)

### 🔹 Auction Start

![Choice B](Screenshots/16_choice_B.png)
![Private Start](Screenshots/17_private_start.png)

---

### 🔹 Bidding Process

![Client 1 Stage](Screenshots/18_private_stage1_client1.png)
![Client 2 Stage](Screenshots/19_private_stage1_client2.png)
![Bidding Flow](Screenshots/20_private_bidding_flow.png)

---

### 🔹 Results

![Client Result](Screenshots/21_private_result_client.png)
![Final Summary](Screenshots/22_private_final_summary.png)
![Server Output](Screenshots/23_server_final_output_B.png)

---

## 📊 Features Implemented

* Secure SSL communication
* Multi-client connection handling
* Real-time bidding system
* Countdown-based auction rounds
* Winner determination
* Final leaderboard generation

---

## 📈 Sample Output

| Item   | Start Price | Winner    | Winning Bid | Profit |
| ------ | ----------- | --------- | ----------- | ------ |
| Laptop | 10000       | RAM KUMAR | 15000       | 5000   |
| Mouse  | 600         | RAM KUMAR | 950         | 350    |

---

## 📌 Conclusion

This project demonstrates the practical implementation of **secure client-server communication using SSL over TCP**.
It successfully integrates networking concepts such as **socket programming, encryption, multi-client handling, and synchronization**.

The system ensures:

* Secure data transmission
* Fair and structured bidding process
* Real-time interaction between multiple clients

Overall, it reflects how real-world auction systems can be built using **secure and reliable networking protocols**.

---

## 📚 References

* Python Socket Programming Documentation
* OpenSSL Documentation
* Computer Networks Lecture Notes

---

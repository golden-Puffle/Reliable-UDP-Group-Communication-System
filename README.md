# 🔐 Reliable UDP Group Communication System

## 📌 Overview

The Reliable UDP Group Communication System is a networking project that demonstrates how reliability can be implemented on top of the inherently unreliable UDP protocol. The system enables clients to join communication groups, exchange messages through a central UDP server, and ensure reliable message delivery using acknowledgments, timeout detection, and retransmission mechanisms.

This project highlights key concepts in computer networks, including custom protocol design, reliable data transfer, group communication, and client-server architecture.

---

## 🚀 Features

* UDP-based client-server communication
* Custom application-layer protocol
* Group creation and membership management
* Reliable message delivery using acknowledgments (ACKs)
* Sequence number tracking
* Timeout detection and automatic retransmission
* Multi-client support
* Modular and extensible architecture

---

## 🏗️ System Architecture

Clients communicate through a centralized UDP server that manages group membership and message forwarding.

```text
+---------+       +---------+
| Client A| ----> |         |
+---------+       |         |
                  | Server  | ----> Group Members
+---------+       |         |
| Client B| ----> |         |
+---------+       +---------+
```

The server receives messages from clients and forwards them to the appropriate group members while supporting reliability mechanisms at the application layer.

---

## 📂 Project Structure

```text
client/      Client-side implementation
server/      UDP server implementation
protocol/    Custom protocol definitions and message formats
security/    Security-related modules and certificate utilities
```

---

## 🔒 Communication Protocol

Example protocol messages:

```text
JOIN|A
MSG|1|A|Hello
ACK|1
```

Where:

* `JOIN` → Join a communication group
* `MSG` → Send a message with a sequence number
* `ACK` → Acknowledge successful receipt of a message

---

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/golden-Puffle/Reliable-UDP-Group-Communication-System.git
cd Reliable-UDP-Group-Communication-System
```

---

## ▶️ Running the Application

### Start the Server

```bash
python -m server.server
```

### Start a Client

```bash
python -m client.client
```

Multiple clients can be launched simultaneously to test group communication and reliability features.

---

## 🌐 Multi-Device Deployment

### Server Configuration

```python
HOST = "0.0.0.0"
```

### Client Configuration

```python
HOST = "SERVER_IP"
```

Replace `SERVER_IP` with the IP address of the machine hosting the server.

---

## 🔁 Reliability Mechanism

The system implements reliability at the application layer using:

1. Sequence numbers for message tracking.
2. Acknowledgments (ACKs) for successful delivery confirmation.
3. Timeout monitoring to detect lost packets.
4. Automatic retransmission of unacknowledged messages.

This approach demonstrates how reliable communication can be achieved even when using UDP.

---

## 📊 Performance

* Supports concurrent communication between multiple clients.
* Maintains low communication overhead compared to TCP.
* Suitable for demonstrating reliable data transfer concepts in networking coursework and educational environments.

---

## ⚠️ Current Limitations

* No end-to-end encryption.
* Limited message ordering guarantees.
* Basic retransmission strategy without congestion control.
* Not optimized for large-scale deployment.

---

## 🔮 Future Enhancements

* DTLS-based secure communication
* Congestion and flow control mechanisms
* Graphical user interface (GUI)
* Improved message ordering guarantees
* Enhanced scalability for larger groups

---

## 👥 Contributors

* Monisha Agarwal

---

## 📌 Conclusion

This project demonstrates the design and implementation of a reliable group communication system over UDP. By combining sequence numbers, acknowledgments, timeout handling, and retransmission mechanisms, it showcases how reliability can be achieved at the application layer while retaining the lightweight nature of UDP communication.

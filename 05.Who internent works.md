# 🌐 How Does the Internet Work?

## 📌 Introduction

The **Internet** is a global network of interconnected computers, servers, mobile devices, routers, and other networking devices that communicate with each other.

In simple words:

> **The Internet is a network of networks that allows devices around the world to communicate and exchange information.**

Whenever we open a website, send a message, watch a video, make an online payment, or use an application, data is transferred between our device and other computers through the Internet.

---

# 📖 Table of Contents

1. [What is the Internet?](#-what-is-the-internet)
2. [How Does the Internet Work?](#-how-does-the-internet-work)
3. [Client and Server](#-client-and-server)
4. [IP Address](#-ip-address)
5. [DNS](#-dns)
6. [Router](#-router)
7. [ISP](#-isp)
8. [Packets](#-packets)
9. [TCP/IP](#-tcpip)
10. [Ports](#-ports)
11. [HTTP and HTTPS](#-http-and-https)
12. [Request and Response](#-request-and-response)
13. [Web Server](#-web-server)
14. [API](#-api)
15. [JSON](#-json)
16. [Database](#-database)
17. [Complete Website Flow](#-complete-website-flow)
18. [Real-World Example](#-real-world-example)
19. [Important Terms](#-important-terms)
20. [Key Points](#-key-points)
21. [What to Learn Next](#-what-to-learn-next)

---

# 🌍 What is the Internet?

The Internet is a **global system of interconnected networks**.

Millions of computers and devices are connected through different networks.

For example:

```text
Computer
   |
   ↓
Home Network
   |
   ↓
Router
   |
   ↓
ISP
   |
   ↓
Internet
   |
   ↓
Another Network
   |
   ↓
Server
```

The Internet allows these devices to communicate and exchange data.

---

# ⚙️ How Does the Internet Work?

When you enter a website such as:

```text
https://www.google.com
```

many processes happen behind the scenes.

### Basic Flow

```text
User
  ↓
Web Browser
  ↓
DNS
  ↓
IP Address
  ↓
Router
  ↓
ISP
  ↓
Internet
  ↓
Web Server
  ↓
Response
  ↓
Web Browser
  ↓
Web Page
```

---

# 👨‍💻 Client and Server

## Client

A **client** is a device or application that requests a service or resource.

Examples:

* Laptop
* Mobile phone
* Web browser
* Desktop application

Example:

```text
Browser → Request → Server
```

## Server

A **server** is a computer/system that provides services, resources, or data to clients.

Example:

```text
Client → Request → Server
Client ← Response ← Server
```

### Simple Example

When you open YouTube:

```text
Your Browser = Client

YouTube Server = Server
```

The browser requests data, and the server provides the required response.

---

# 🔢 IP Address

IP stands for:

> **Internet Protocol**

An **IP address** is a numerical address used to identify a device/interface on a network.

Example IPv4 address:

```text
192.168.1.10
```

Example IPv6 address:

```text
2001:db8::1
```

There are two major versions:

```text
IPv4
IPv6
```

### Why is an IP Address Needed?

It helps networks identify where data should be delivered.

Example:

```text
Sender
  ↓
Internet
  ↓
Destination IP Address
  ↓
Receiver
```

---

# 📖 DNS

DNS stands for:

> **Domain Name System**

Humans prefer easy-to-remember names such as:

```text
google.com
youtube.com
github.com
```

Computers use IP addresses for network communication.

DNS helps translate a domain name into an IP address.

```text
google.com
     ↓
    DNS
     ↓
IP Address
```

### Simple Example

DNS is similar to a phone contact list:

```text
Person Name → Phone Number

Domain Name → IP Address
```

---

# 🔍 What Happens During DNS Lookup?

Suppose you enter:

```text
www.google.com
```

The browser needs to determine the IP address associated with that hostname.

A simplified process is:

```text
Browser
   ↓
DNS Resolver
   ↓
DNS Servers
   ↓
IP Address
   ↓
Browser
```

The browser can then use the IP address to communicate with the destination server.

---

# 📡 Router

A **router** is a networking device that forwards packets between networks.

For example:

```text
Laptop
   ↓
Wi-Fi
   ↓
Router
   ↓
ISP
   ↓
Internet
```

A router examines addressing information and forwards packets toward their destination.

---

# 🏢 ISP

ISP stands for:

> **Internet Service Provider**

An ISP provides Internet connectivity to customers.

Examples include:

* Jio
* Airtel
* BSNL
* ACT

Basic flow:

```text
Your Device
     ↓
Router
     ↓
ISP
     ↓
Internet
```

---

# 📦 Packets

Data sent over a network is divided into smaller units called **packets**.

For example, imagine sending a large file:

```text
Large Data
    ↓
+------+ +------+ +------+ +------+
| P1   | | P2   | | P3   | | P4   |
+------+ +------+ +------+ +------+
```

These packets contain information that helps networks deliver them.

At the destination, the data can be reconstructed into the original information.

### Why Use Packets?

Packet-based communication makes it possible to efficiently share network resources and route data through interconnected networks.

---

# 🔄 TCP/IP

**TCP/IP** refers to the Internet protocol suite used for communication across networks.

Two important protocols are:

```text
TCP
IP
```

---

## TCP

TCP stands for:

> **Transmission Control Protocol**

TCP provides reliable, ordered delivery of data for applications that use TCP.

It can:

* Establish a connection
* Keep track of transmitted data
* Detect missing data
* Retransmit data when necessary
* Maintain the correct order of data

---

## IP

IP stands for:

> **Internet Protocol**

IP provides addressing and routing of packets.

It helps packets travel from a source to a destination across networks.

### Simple Understanding

```text
TCP → Reliable and ordered delivery

IP → Addressing and routing
```

---

# 🚪 Ports

A **port** identifies a particular service or application endpoint on a device.

An IP address identifies the host, while a port helps identify the network service.

Example:

```text
IP Address : 192.168.1.10
Port       : 8080
```

Together, they can identify a network endpoint:

```text
192.168.1.10:8080
```

### Common Ports

| Port  | Common Use                     |
| ----- | ------------------------------ |
| 20/21 | FTP                            |
| 22    | SSH                            |
| 25    | SMTP                           |
| 53    | DNS                            |
| 80    | HTTP                           |
| 443   | HTTPS                          |
| 3306  | MySQL                          |
| 5432  | PostgreSQL                     |
| 8080  | Common application/server port |

> Port numbers are associated with services by convention; applications can be configured to use different ports.

---

# 🌐 HTTP and HTTPS

## HTTP

HTTP stands for:

> **HyperText Transfer Protocol**

HTTP is an application-layer protocol commonly used for communication between web clients and web servers.

Example:

```text
Browser
   ↓
HTTP Request
   ↓
Web Server
   ↓
HTTP Response
   ↓
Browser
```

---

# 🔐 HTTPS

HTTPS stands for:

> **HyperText Transfer Protocol Secure**

HTTPS uses HTTP over a secure TLS connection.

It helps provide:

* Encryption
* Authentication of the server
* Protection against modification of data in transit

Example:

```text
Browser
   ↓
Encrypted HTTPS Request
   ↓
Web Server
   ↓
Encrypted HTTPS Response
   ↓
Browser
```

### HTTP vs HTTPS

| HTTP                           | HTTPS                                 |
| ------------------------------ | ------------------------------------- |
| Not encrypted by itself        | Uses TLS encryption                   |
| Less secure for sensitive data | Better protection for data in transit |
| Commonly uses port 80          | Commonly uses port 443                |

---

# 📤 Request and Response

Web communication commonly follows a **request-response model**.

## Request

The client sends a request to the server.

Example:

```http
GET /index.html HTTP/1.1
Host: example.com
```

## Response

The server sends a response.

Example:

```http
HTTP/1.1 200 OK
```

The response may contain:

```text
HTML
CSS
JavaScript
Images
JSON
```

---

# 🔤 HTTP Methods

HTTP provides different methods for communicating with resources.

| Method | Purpose               |
| ------ | --------------------- |
| GET    | Retrieve data         |
| POST   | Submit/create data    |
| PUT    | Replace/update data   |
| PATCH  | Partially update data |
| DELETE | Delete data           |

Example:

```text
GET
 ↓
Get user details
```

```text
POST
 ↓
Create a new user
```

```text
PUT / PATCH
 ↓
Update user information
```

```text
DELETE
 ↓
Delete user
```

---

# 📊 HTTP Status Codes

Servers use HTTP status codes to indicate the result of a request.

### 1xx — Informational

```text
100 Continue
```

### 2xx — Success

```text
200 OK
201 Created
204 No Content
```

### 3xx — Redirection

```text
301 Moved Permanently
302 Found
304 Not Modified
```

### 4xx — Client Error

```text
400 Bad Request
401 Unauthorized
403 Forbidden
404 Not Found
```

### 5xx — Server Error

```text
500 Internal Server Error
502 Bad Gateway
503 Service Unavailable
```

---

# 🖥️ Web Server

A **web server** is a system that accepts network requests and provides web resources or application responses.

Examples of web server software include:

* Apache HTTP Server
* Nginx
* Microsoft IIS

A web application may also use an application server/runtime such as:

```text
Spring Boot
Node.js
Tomcat
```

---

# 🔌 API

API stands for:

> **Application Programming Interface**

An API provides a defined way for software components to communicate.

For example:

```text
Frontend
    ↓
API Request
    ↓
Backend
    ↓
Database
    ↓
Backend
    ↓
API Response
    ↓
Frontend
```

---

# 🧩 REST API

REST stands for:

> **Representational State Transfer**

A REST-style API commonly uses HTTP methods to work with resources.

Example:

```text
GET    /users
POST   /users
GET    /users/10
PUT    /users/10
DELETE /users/10
```

---

# 📄 JSON

JSON stands for:

> **JavaScript Object Notation**

JSON is a common format for exchanging structured data.

Example:

```json
{
  "id": 101,
  "name": "Latha",
  "role": "Java Developer"
}
```

A backend API can send JSON data to a frontend application.

---

# 🗄️ Database

Many web applications need to store data.

Examples:

* MySQL
* PostgreSQL
* MongoDB
* Oracle

Example architecture:

```text
Browser
   ↓
Frontend
   ↓
API
   ↓
Backend
   ↓
Database
```

The backend communicates with the database to create, read, update, or delete information.

---

# 🔄 CRUD Operations

CRUD stands for:

| Operation | Meaning | HTTP Example |
| --------- | ------- | ------------ |
| C         | Create  | POST         |
| R         | Read    | GET          |
| U         | Update  | PUT/PATCH    |
| D         | Delete  | DELETE       |

Example:

```text
Create User
POST /users

Read User
GET /users/101

Update User
PUT /users/101

Delete User
DELETE /users/101
```

---

# 🛒 Real-World Example

Suppose you open an online shopping website.

```text
You
 ↓
Web Browser
 ↓
DNS
 ↓
IP Address
 ↓
Router
 ↓
ISP
 ↓
Internet
 ↓
Web Server
 ↓
Backend Application
 ↓
Database
```

Suppose you search for:

```text
"Java Books"
```

The browser may send a request:

```text
GET /products?search=Java+Books
```

The backend processes the request.

```text
Backend
   ↓
Database
   ↓
Find matching products
   ↓
Backend
   ↓
JSON Response
   ↓
Browser
```

Example response:

```json
{
  "products": [
    {
      "id": 1,
      "name": "Java Programming",
      "price": 500
    },
    {
      "id": 2,
      "name": "Java Fundamentals",
      "price": 450
    }
  ]
}
```

The frontend then displays the products.

---

# 🚀 Complete Website Flow

When you type:

```text
https://www.example.com
```

a simplified flow is:

```text
                  USER
                    ↓
               WEB BROWSER
                    ↓
              DOMAIN NAME
                    ↓
                   DNS
                    ↓
               IP ADDRESS
                    ↓
                 ROUTER
                    ↓
                   ISP
                    ↓
             INTERNET ROUTERS
                    ↓
               WEB SERVER
                    ↓
            HTTP / HTTPS
                    ↓
               BACKEND
                    ↓
                DATABASE
                    ↓
               BACKEND
                    ↓
               API RESPONSE
                    ↓
                  JSON
                    ↓
                BROWSER
                    ↓
              WEB PAGE
```

---

# 🔥 What Happens When You Search on Google?

Suppose you search:

```text
Java tutorial
```

### Step 1 — User Input

You type:

```text
Java tutorial
```

### Step 2 — Browser

The browser prepares the required web request.

### Step 3 — DNS

The browser/system resolves the required domain name to an IP address.

### Step 4 — Network

The request travels through your local network, ISP, and other networks.

### Step 5 — Server

The destination server receives and processes the request.

### Step 6 — Response

The server sends the requested response back.

### Step 7 — Browser

The browser processes the received resources and displays the result.

```text
Search
  ↓
Browser
  ↓
DNS
  ↓
IP
  ↓
Router
  ↓
ISP
  ↓
Internet
  ↓
Server
  ↓
Response
  ↓
Browser
  ↓
Results
```

---

# 🧠 Internet vs Web

These terms are related but not identical.

## Internet

The **Internet** is the global network infrastructure that connects networks and devices.

## World Wide Web

The **Web** is a service that operates over the Internet and uses technologies such as:

```text
HTTP
HTTPS
HTML
CSS
JavaScript
```

### Simple Difference

```text
Internet
   ↓
Infrastructure / Network

Web
   ↓
Websites and web applications running over that network
```

---

# 🏠 Local Network vs Internet

## Local Network

A local network connects devices within a limited area.

Example:

```text
Laptop
   ↓
Wi-Fi Router
   ↓
Printer
```

## Internet

The Internet connects networks across the world.

```text
Home Network
     ↓
ISP
     ↓
Internet
     ↓
Other Networks
     ↓
Server
```

---

# 🔒 Is Everything on the Internet Secure?

No.

Using HTTPS protects data **in transit** between the client and server when correctly configured, but Internet security involves many other factors.

For example:

* Strong passwords
* Authentication
* Authorization
* Secure APIs
* Server security
* Database security
* TLS/HTTPS
* Input validation
* Software updates

Therefore:

> **Internet connectivity does not automatically mean that an application is secure.**

---

# ☁️ Internet and Cloud

Cloud services use Internet-connected infrastructure to provide computing resources and services.

Examples include:

* Cloud servers
* Cloud storage
* Databases
* Virtual machines
* APIs
* Application hosting

Simplified flow:

```text
User
 ↓
Internet
 ↓
Cloud Infrastructure
 ↓
Application
 ↓
Database
```

---

# ☕ Internet and Java Backend Development

As a Java developer, you will frequently work with Internet concepts.

For example, a Spring Boot application may work like this:

```text
Frontend
   ↓
HTTP Request
   ↓
Spring Boot REST API
   ↓
Business Logic
   ↓
Database
   ↓
Spring Boot
   ↓
JSON Response
   ↓
Frontend
```

Example endpoint:

```text
GET /api/users
```

The Java backend receives the request and returns user information.

---

# 🧩 Technologies Involved

A modern web application can involve many technologies:

```text
                WEB APPLICATION
                      │
       ┌──────────────┼──────────────┐
       ↓              ↓              ↓
   Frontend        Backend       Database
       │              │              │
   HTML/CSS/JS    Java/Spring     MySQL
   React          REST API        PostgreSQL
                  JSON            MongoDB
```

All of these communicate through networks and protocols.

---

# 📚 Important Terms

| Term       | Meaning                                                |
| ---------- | ------------------------------------------------------ |
| Internet   | Global network of interconnected networks              |
| Client     | System that requests a service                         |
| Server     | System that provides a service                         |
| IP         | Internet Protocol                                      |
| IP Address | Network address used to identify an endpoint/interface |
| DNS        | Domain Name System                                     |
| Router     | Device that forwards packets between networks          |
| ISP        | Internet Service Provider                              |
| Packet     | Unit of data transmitted across a network              |
| TCP        | Transmission Control Protocol                          |
| HTTP       | HyperText Transfer Protocol                            |
| HTTPS      | HTTP over TLS                                          |
| Port       | Logical endpoint used by network services              |
| API        | Application Programming Interface                      |
| REST       | Architectural style commonly used for web APIs         |
| JSON       | Data interchange format                                |
| Database   | System used to store and manage data                   |
| URL        | Uniform Resource Locator                               |
| URI        | Uniform Resource Identifier                            |
| TLS        | Transport Layer Security                               |

---

# 🔗 URL

URL stands for:

> **Uniform Resource Locator**

A URL identifies where a resource can be accessed.

Example:

```text
https://www.example.com/products?id=101
```

It can contain:

```text
https://
   ↓
Protocol/Scheme

www.example.com
   ↓
Host/Domain

/products
   ↓
Path

?id=101
   ↓
Query Parameter
```

---

# 🧭 Simplified Full Architecture

```text
                        USER
                          |
                          ↓
                    WEB BROWSER
                          |
                          ↓
                       DNS
                          |
                          ↓
                     IP ADDRESS
                          |
                          ↓
                       ROUTER
                          |
                          ↓
                        ISP
                          |
                          ↓
                  INTERNET NETWORK
                          |
                          ↓
                    WEB SERVER
                          |
                          ↓
                  BACKEND SERVER
                          |
                          ↓
                    REST API
                          |
                          ↓
                     DATABASE
                          |
                          ↓
                    API RESPONSE
                          |
                          ↓
                       JSON
                          |
                          ↓
                    WEB BROWSER
                          |
                          ↓
                    USER INTERFACE
```

---

# 🎯 Key Points to Remember

1. The Internet is a **global network of interconnected networks**.
2. A **client** requests services.
3. A **server** provides services.
4. **DNS** helps resolve domain names to IP addresses.
5. **IP** provides addressing and routing.
6. **Routers** forward packets between networks.
7. **ISPs** provide Internet connectivity.
8. Data is transmitted across networks using **packets**.
9. **TCP** provides reliable, ordered delivery for TCP connections.
10. **HTTP/HTTPS** are commonly used for web communication.
11. **HTTPS** uses TLS to protect data in transit.
12. **Ports** identify network service endpoints.
13. **APIs** allow software systems to communicate.
14. **JSON** is commonly used to exchange structured data.
15. **Databases** store application data.
16. The Web is a service that operates over the Internet.
17. Java backend developers commonly work with HTTP, REST APIs, JSON, databases, and networking concepts.

---

# 📝 One-Line Summary

> **The Internet works by connecting networks and devices worldwide and allowing them to exchange data using protocols such as IP, TCP, DNS, HTTP, and HTTPS.**

---

# 📌 Easy Way to Remember

```text
DNS  → Finds the destination
IP   → Addresses and routes packets
TCP  → Provides reliable ordered delivery
HTTP → Communicates with web services
HTTPS → Secures HTTP using TLS
API  → Allows applications to communicate
JSON → Represents structured data
DB   → Stores application data
```

---

# 📚 What to Learn Next

After learning **How the Internet Works**, continue with:

```text
01. Internet
       ↓
02. Client & Server
       ↓
03. IP Address
       ↓
04. DNS
       ↓
05. Router
       ↓
06. ISP
       ↓
07. Packets
       ↓
08. TCP/IP
       ↓
09. Ports
       ↓
10. HTTP
       ↓
11. HTTPS
       ↓
12. HTTP Methods
       ↓
13. HTTP Status Codes
       ↓
14. REST API
       ↓
15. JSON
       ↓
16. CRUD Operations
       ↓
17. Frontend & Backend
       ↓
18. Database
       ↓
19. Java Backend
       ↓
20. Spring Boot
```

---

# ⭐ Final Definition

**The Internet is a global network of interconnected networks that enables computers and other devices to communicate and exchange data using standardized protocols such as IP, TCP, DNS, HTTP, and HTTPS.**

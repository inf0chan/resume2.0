<h1>WEB DEVELOPMENT LEARNING JOURNEY</h1>
This README contain everything I've learned from Day 1 to till now.


<h1>TOPICS COVERED</h1>
  <ul>
      <li>What Happens When You Open a Website?
        <ul>
          <li>DNS
          <li>TCP
          <li>TLS
          <li>HTTP
          <li>Browser Rendering
        </ul>
    <li>HTML 
    <li>Semantic HTML Tag
    <li>DOM (Document Object Model)
    <li>CSS
    <li>CSS Selectors
  </ul>

<h2>DAY 1-2</h2>
<h2>What Happens When You Open a Website?</h2>
<p>When you enter a website address and press Enter, many things happen behind the scenes.</p>

Complete Process
    
    
    A[Enter URL]
         │
         ▼
    B[DNS Lookup]
         │
         ▼
    C[TCP Connection]
         │
         ▼
    D[TLS Handshake]
         │
         ▼
    E[HTTP Request]
         │
         ▼
    F[Server Response]
         │
         ▼
    G[Browser Rendering]

<h3>DNS</h3>
<h3>DOMAIN NAME SYSTEM</h3>
<p>DNS converts a website name into an IP address.</p>

Example

    google.com
        ↓
    142.250.xxx.xxx
DNS Flow

    A[User]
      │
      ▼
    B[Browser]
      │
      ▼
    C[DNS Server]
      │
      ▼
    D[IP Address]
      │
      ▼
    E[Website Server]
    
<h3>TCP</h3>
<h3>TRANSMISSION CONTROL PROTOCOL</h3>
<p>TCP creates a reliable connection between the browser and server.</p>
<p align="center">
  <img src="https://imgs.search.brave.com/pniVqb-1l0QLR7VCAIzKATsic8SRCXWnCEb2kbOSr_4/rs:fit:860:0:0:0/g:ce/aHR0cHM6Ly9ibG9n/Lmpvc2hzb2Z0d2Fy/ZS5jb20vd3AtY29u/dGVudC91cGxvYWRz/LzIwMjQvMDQvc2Ny/ZWVuc2hvdC0yMDI0/LTA0LTEwLWF0LTEy/LjM5LjQ4ZTI4MGFm/cG0ucG5nP3c9MTAy/NA" alt="3-way handshaking" width="600">
</p>

<h3>TLS</h3>
<h3>TRANSPORT LAYER SECURITY</h3>
<p>TLS secures communication by encrypting data sent between browser and server</p>
TLS Process

    participant Browser
    participant Server

    Browser->>Server: Client Hello
    Server->>Browser: Server Certificate
    Browser->>Server: Session Key
    Browser->>Server: Encrypted Data

TLS is why websites use:

    https://

instead of:

    http://


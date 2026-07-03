<h1>WEB DEVELOPMENT LEARNING JOURNEY</h1>
This README contain everything I've learned from Day 1 to till now.
<hr>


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
<hr>
<h2>DAY 1-2</h2>
<hr>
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

<h3>HTTP</h3>
<h3>HYPERYEXT TRANSFER PROTOCOL</h3>
<p>HTTP is the protocol used to exchange data between browser and server.</p>
Common Methods

  | METHODS | PURPOSE |
  | ------ | ------ |
  | GET | get data |
  | POST | send data |
  | PUT | update data |
  | DELETE | remove data |

HTTP request and response

    Browser->>Server: HTTP Request
    Server->>Browser: HTTP Response

<h3>BROWSER RENDERING</h3>
<p>After receiving HTML and CSS, the browser builds the webpage you see.</p>

Rendering Steps
<ol>
<li>Parse HTML
<li>Create DOM
<li>Parse CSS
<li>Create CSSOM
<li>Build Render Tree
<li>Layout
<li>Paint
<li>Display on Screen
</ol>
Simplified Diagram:
HTML
 │
 ▼
DOM
 │
 ▼
CSS
 │
 ▼
Styled DOM
 │
 ▼
Layout
 │
 ▼
Paint
 │
 ▼
Website

<h2>DAY 3</h2>
<hr>
<H2>HTML (HYPERTEXT MARKUP LANGUAGE)</H2>
<p>HTML is the language used to create the structure of a web page. It tells the browser what content to display.</p>

Example

    Hello World
    Welcome to Web Development.

HTML Structure

    A[HTML Document]
      │          │
      ▼          ▼
    B[Head]    C[Body]
                │    │
                ▼    ▼
        D[Heading]  E[Paragraph]
<h2>SEMANTIC HTML TAGS</h2>
<p>Semantic tags describe the meaning of the content. They make websites easier to understand for browsers, search engines, and screen readers.</p>

    <header>
    <nav>
    <main>
    <figure>
    <figcaption>
    <section>
    <discription list>
    <article>
    <aside>
    <footer>

<h3>DAY 4</h3>
<hr>
<h3>DOM (DOCUMENT OBJECT MODEL)</h3>
<p></The DOM is a tree-like structure created by the browser from your HTML document. JavaScript uses the DOM to change webpage content.p>

DOM Example

    <body>
        <h1>Title</h1>
        <p>Paragraph</p>
    </body>
    
DOM Tree

      A[Document]
          │
          ▼
        B[Html]
        │     │
        ▼     ▼
    C[Head]   D[Body]
              │     │
              ▼     ▼
            E[h1]   F[p]

<h3>DAY 5-7</h3>
<hr>
<h3>CSS (CASCADING STYLE SHEET)</h3>
<p>CSS is used to style and design web pages. While HTML creates the structure of a webpage, CSS controls how that webpage looks.</p>
Basic CSS Syntax

    selector {
        property: value;
    }
<h4>Example</h4>

HTML

    <h1 class="title">Hello World</h1>

CSS

    .title {
        color: blue;
        font-size: 32px;
        text-align: center;
    }

<h3>TYPE OF CSS</h3>
<ol>
  <li>Inline CSS</li>
  <li>Internal CSS</li>
  <li>External CSS</li>
</ol>

<h3>1. Inline CSS</h3>

Inline CSS is written directly inside an HTML element using the style attribute.

    <h1 style="color: blue; font-size: 32px;">
        Hello World
    </h1>

<h3>2. Internal CSS</h3>

Internal CSS is written inside the <style> tag within the <head> section of an HTML document.

    <!DOCTYPE html>
    <html>
    <head>
        <style>
            h1 {
                color: blue;
                font-size: 32px;
            }
        </style>
    </head>
    <body>
        <h1>Hello World</h1>
    </body>
    </html>

<h3>3. External CSS</h3>

External CSS is written in a separate .css file and linked to the HTML document.

HTML:

    <head>
        <link rel="stylesheet" href="style.css">
    </head>
    <body>
          <h1>LIVE HERE!</h1>
    </body>
style.css:

    h1 {
        color: blue;
        font-size: 32px;
    }

<h3>TYPE OF SELECTORS</h3>

1. Element Selector

Selects all elements of a particular HTML tag.

HTML:

    <p>Hello</p>
    <p>World</p>
CSS: 

    p {
        color: blue;
    }

2. ID Selector (#)

Selects an element with a specific id.

    #header {
        background-color: black;
    }
    <div id="header">Header</div>

    
3. Class Selector (.)

Selects all elements with a specific class.

    .card {
        border: 1px solid black;
    }
    <div class="card">Card 1</div>
    <div class="card">Card 2</div>

    
4. Universal Selector (*)

Selects all elements on the page.
    
    * {
        margin: 0;
        padding: 0;
    }

    
5. Group Selector (,)

Selects multiple elements at once.

    h1, h2, p {
        color: red;
    }

<hr>

<h1>SUMMARY</h1>

     HTML creates structure.
              │
              ▼
     Semantic tags give meaning.
              │
              ▼
     DOM represents the page as a tree.
              │
              ▼
     CSS makes the page beautiful.
              │
              ▼
     DNS finds the server.
              │
              ▼
     TCP creates the connection.
              │
              ▼
     TLS secures the connection.
              │
              ▼
     HTTP transfers data.
              │
              ▼
     The browser renders everything on your screen.

<h1>WHAT I LEARNED</h1>
<ul>
<li>HTML provides structure of webpage.
<li>Semantic tags make webpages meaningful.
<li>The browser converts HTML into the DOM.
<li>CSS controls presentation while HTML defines content.
<li>CSS selectors determine which elements receive styles.
<li>Opening a webpage involves DNS, TCP, TLS, HTTP, and browser rendering before anything appears on the screen.
</ul>

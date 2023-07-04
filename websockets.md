# Real-Time Communication on the Web with Web Sockets!
When I started my minor Web development I had no idea what web sockets where. When I was introduced to this my mind was blown of how simple it can be to achieve. Web sockets have transformed web development by enabling real-time communication between web browsers and servers. This article explores how web sockets function and the opportunities they create for interactive web applications.

## Web Sockets: A Quick Overview
Web sockets are a special way of communication that allows real-time and continuous data exchange between a web browser and a server. Unlike traditional connections, web sockets establish a long-lasting connection that enables ongoing communication without the need to establish new connections repeatedly.

## How Web Sockets Work
Web sockets use a technology called the WebSocket API, which is a set of tools that help web browsers and servers communicate with each other. To establish a connection, the web browser and the server perform a handshake, where the server verifies the request from the browser. Once the connection is established, both the browser and the server can send and receive data in real time.

![63fe48adb8834a29a618ce84_148 3](https://github.com/Hilal-Tapan/Weekly-Nerd/assets/94321859/c120ab01-52dc-41e7-aff7-6133f16c13a3)

## How to implement it?
### 1. Set Up the Project

- Create a new project directory on your computer.
- Open a command prompt or terminal and navigate to the project directory.
- Initialize a new Node.js project by running the command: ```npm init -y```
- Install the ws library by running the command: ```npm install ws```

### 2. Create the Server-Side Code

- Create a new file named server.js in your project directory.
- Open server.js and import the ws library by adding the following line at the top of the file:
```js
const WebSocket = require('ws');
```

Create a WebSocket server like this example:
```js
const wss = new WebSocket.Server({ port: 8080 });

wss.on('connection', function connection(ws) {
  console.log("New WebSocket connection established.");

  ws.on('message', function incoming(message) {
    console.log('Received message from client: ' + message);
    ws.send('Hello Client!');
  });

  ws.on('close', function() {
    console.log("WebSocket connection closed.");
  });
});
```

This code example sets up a WebSocket server that listens for connections on port 8080. The connection event handler is triggered whenever a new WebSocket connection is established. Inside this event handler, I handle the message event to receive messages from clients and send a response message back. I also handle the close event to log when a connection is closed.

### 3. Create the client side code and html
Create a new HTML file named index.html in your project directory.
Now you can add things in your client side code:
```js
    var socket = new WebSocket("ws://localhost:8080");

    socket.onopen = function() {
      console.log("WebSocket connection established.");
      socket.send("Hello Server!");
    };

    socket.onmessage = function(event) {
      var message = event.data;
      console.log("Received message from server: " + message);
    };

    socket.onclose = function() {
      console.log("WebSocket connection closed.");
    };
```

### 4. Start the WebSocket Server
- Go back to your command prompt or terminal.
- Run the command node server.js to start the WebSocket server.

### 5. Test the Connection

## Advantages of Web Sockets
- Real-Time Communication: Web sockets allow instant data transfer, making them ideal for applications like chat programs, collaborative tools, and live financial dashboards that require immediate updates.
- Efficiency: Web sockets eliminate the need to repeatedly establish new connections, reducing network traffic and making communication faster and more efficient.
- Two-Way Communication: Unlike traditional connections that primarily send and receive data one-way, web sockets enable simultaneous exchange of data between the browser and the server, allowing seamless communication in both directions.
- Scalability: Web sockets efficiently handle communication between servers and multiple clients, making them suitable for scenarios where many clients need to receive real-time updates at the same time, such as real-time gaming and stock market data distribution.

## Applications of Web Sockets
- Chat Applications: Web sockets power real-time messaging platforms, enabling users to have instant conversations with minimal delay.
- Collaborative Tools: Web-based collaboration tools, such as shared document editors and project management systems, use web sockets to allow multiple users to work together in real time.
- Real-Time Analytics: Web sockets facilitate real-time data visualization, helping businesses monitor and analyze data as it happens, leading to timely decision-making.
- Real-Time Gaming: Multiplayer online games rely on web sockets to synchronize game state and enable real-time interactions between players, creating immersive gaming experiences.

## Conclusion
Web sockets have transformed web development by enabling real-time communication. Their efficiency, two-way communication, and scalability make them valuable for various applications. By utilizing web sockets, developers can create interactive web experiences that provide real-time updates and seamless collaboration.

### References
- Fette, I., & Melnikov, A. (2011). The WebSocket Protocol. RFC 6455. Retrieved from https://tools.ietf.org/html/rfc6455
- Mozilla Developer Network (MDN). (n.d.). WebSocket API. Retrieved from https://developer.mozilla.org/en-US/docs/Web/API/WebSocket
- AppMaster. (n.d.). Wat zijn WebSockets en hoe maak je ze aan? Retrieved from https://appmaster.io/nl/blog/wat-zijn-websockets-en-hoe-maak-je-ze-aan
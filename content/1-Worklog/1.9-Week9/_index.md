
---
title: "Week 9 Worklog"
date: 2026-12-07
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

# Week 9: Backend Development and Real-Time Communication Integration with Node.js and Socket.IO

**Duration: 07/12/2026 - 11/12/2026**

### 1. Week 9 Objectives

* Study Backend architecture in Web Game development and the role of Node.js in handling Server-side operations.
* Learn how to build and organize the Backend structure to support communication with the Frontend.
* Study the operating principles of the Client-Server model and methods of exchanging data between both sides.
* Learn about real-time communication and how it differs from the traditional HTTP Request-Response model.
* Study Socket.IO and how the library supports establishing and maintaining connections between Client and Server.
* Explore the Event-driven Communication model and the mechanism for transmitting and receiving data through Socket Events.
* Practice integrating Socket.IO with the Node.js Backend and connecting it to the game's Frontend.
* Study how to manage connections, sessions, and player states in a Multiplayer application.
* Learn methods for handling disconnections, reconnections, and data management during real-time communication.
* Study how to organize Backend Logic and synchronize Game State in preparation for developing Multiplayer features in later stages.

### 2. Tasks to be carried out this week

| Day | Tasks and Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 1 | * Study the role of Backend in the overall architecture of a Web Game.<br> * Learn how Node.js operates and handles Server-side tasks.<br> * Study the Client-Server model and the data exchange process between Frontend and Backend.<br> * Learn how to initialize and configure a Node.js Server for the application.<br> * Study how to organize directory structures and separate Backend Logic processing components.<br> * Practice setting up the Backend environment and testing its ability to receive requests from Client.<br> * Review Source Code organization to support feature expansion during project development. | 07/12/2026 | 07/12/2026 | [Node.js Documentation](https://nodejs.org/en/docs), [Node.js HTTP](https://nodejs.org/api/http.html), [Node.js Modules](https://nodejs.org/api/modules.html) |
| 2 | * Learn about the operating principles of real-time communication in Web Game applications.<br> * Study the differences between HTTP Request-Response and bidirectional communication through WebSocket.<br> * Explore Socket.IO and the basic components of its Client-Server architecture.<br> * Learn about Event-driven Communication and event handling through Socket Events.<br> * Study the `emit()` and `on()` methods used to send and receive data.<br> * Learn how to establish connections and manage connection events between Socket.IO Client and Server.<br> * Practice creating simple communication events to observe the data transmission and reception process. | 08/12/2026 | 08/12/2026 | [Socket.IO Documentation](https://socket.io/docs/v4/), [Socket.IO Server API](https://socket.io/docs/v4/server-api/), [Socket.IO Client API](https://socket.io/docs/v4/client-api/) |
| 3 | * Study the process of integrating Socket.IO into the project's Node.js Backend.<br> * Learn how to initialize a Socket.IO Server and establish connections from the Frontend.<br> * Practice configuring communication between Client and Server in the development environment.<br> * Build basic events for sending and receiving data between both sides.<br> * Study how to transmit data as Objects and process information received from Socket Events.<br> * Learn methods for emitting events to one or multiple connected Clients.<br> * Test the data exchange process and use Developer Tools to monitor generated events. | 09/12/2026 | 09/12/2026 | [Socket.IO Server Initialization](https://socket.io/docs/v4/server-initialization/), [Socket.IO Emitting Events](https://socket.io/docs/v4/emitting-events/), [Socket.IO Broadcasting Events](https://socket.io/docs/v4/broadcasting-events/) |
| 4 | * Study how to manage active connections on the Socket.IO Server.<br> * Learn methods for identifying and tracking Client states during connection sessions.<br> * Study the Socket Rooms mechanism and its ability to organize connection groups in Multiplayer applications.<br> * Learn how to manage player information and states through Backend Logic.<br> * Practice handling interaction events between Client and Server using the Event-driven model.<br> * Study how to separate connection management, event handling, and state data components.<br> * Test the ability to exchange information between multiple Clients in a testing environment. | 10/12/2026 | 10/12/2026 | [Socket.IO Rooms](https://socket.io/docs/v4/rooms/), [Socket.IO Server API](https://socket.io/docs/v4/server-api/), [Socket.IO Emitting Events](https://socket.io/docs/v4/emitting-events/) |
| 5 | * Test the real-time communication system between Frontend and Node.js Backend.<br> * Study disconnection events and Socket.IO's automatic reconnection mechanism.<br> * Practice simulating unstable connection scenarios to observe system responses.<br> * Learn methods for handling and validating data transmitted from Client to reduce invalid data cases.<br> * Study the Game State synchronization mechanism and the Server's role in managing game states.<br> * Review how Node.js, Socket.IO, and Game Logic can work together to support future Multiplayer features.<br> * Review Backend organization, test events, and troubleshoot errors during trial runs.<br> * Summarize research and practical results while identifying development directions for the next stages. | 11/12/2026 | 11/12/2026 | [Socket.IO Disconnections](https://socket.io/docs/v4/tutorial/handling-disconnections), [Socket.IO Connection State Recovery](https://socket.io/docs/v4/connection-state-recovery), [Node.js Documentation](https://nodejs.org/en/docs) |


### 3. Week 9 Achievements

* Setting up the Node.js Backend helped clarify Server component organization, Client request handling, and Source Code separation for Web Game operations.

* Studying real-time communication helped distinguish HTTP Request-Response from bidirectional communication and identify Socket.IO's role in connecting Frontend and Backend.

* Practical activities with Socket.IO focused on the following basic communication components and mechanisms:
  * Socket.IO Client and Server.
  * Event-driven Communication.
  * Socket Events.
  * `emit()` and `on()`.

* Practiced establishing Client-Server connections, exchanging data, and testing event transmission to active Clients.

* Studied Socket Rooms, connection sessions, and player states to support data management and interaction handling in Multiplayer environments.

* Trial runs helped improve connection monitoring, disconnection handling, reconnection, and data transmission troubleshooting skills.

* The approach to organizing Backend Logic became clearer through studying Game State synchronization mechanisms and the potential coordination between the following technologies:
  * Node.js.
  * Socket.IO.
  * Phaser 4.
  * Matter.js.

* The week's activities established a real-time communication foundation for future Multiplayer operations and Game State management.

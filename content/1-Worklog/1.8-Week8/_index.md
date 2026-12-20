
---
title: "Week 8 Worklog"
date: 2026-11-30
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

# Week 8: Gameplay Development and Physics System Integration with Phaser 4 and Matter.js

**Duration: 30/11/2026 - 04/12/2026**

### 1. Week 8 Objectives

* Study how to build and manage Gameplay during Web Game development with Phaser 4.
* Learn about the Game Loop structure and the mechanism for updating game states in real time.
* Explore Matter.js and the role of the Physics Engine in simulating physical activities.
* Study basic physics properties such as gravity, velocity, applied forces, and collisions.
* Learn how to integrate Matter.js with Phaser 4 to manage objects within the game environment.
* Practice developing basic Gameplay components based on the project's design direction.
* Study how to handle interactions and events that occur during Gameplay.
* Learn how to manage Game State and organize Game Logic to reduce dependencies between components.
* Improve skills in testing, adjusting, and troubleshooting issues related to Gameplay.
* Study how to organize Game Logic to support Node.js Backend integration and data synchronization in later development stages.

### 2. Tasks to be carried out this week

| Day | Tasks and Activities | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| 1 | * Learn about the overall process of Gameplay development in Web Games.<br> * Study the structure and role of the Game Loop in Phaser 4.<br> * Learn how Scene lifecycle methods such as `create()` and `update()` work.<br> * Study how to manage Game Objects and update object states during Gameplay.<br> * Learn the principles of organizing Game Logic and separating Gameplay processing components.<br> * Practice setting up the Gameplay environment and testing object updates in the browser.<br> * Evaluate the current Frontend structure in preparation for physics system integration. | 30/11/2026 | 30/11/2026 | [Phaser Documentation](https://docs.phaser.io/), [Phaser Scenes](https://docs.phaser.io/phaser/concepts/scenes), [Phaser Game Objects](https://docs.phaser.io/phaser/concepts/gameobjects) |
| 2 | * Study Matter.js and the operating principles of the Physics Engine.<br> * Learn about the basic components of Matter.js, including Engine, World, and Bodies.<br> * Explore how to configure physics properties for objects in the game environment.<br> * Study the mechanisms for simulating gravity, velocity, applied forces, and object movement.<br> * Learn how to detect and handle collisions between objects.<br> * Practice creating a simple physics simulation environment to observe object behavior.<br> * Test and adjust physics parameters to better understand their effects on Gameplay. | 01/12/2026 | 01/12/2026 | [Matter.js Documentation](https://brm.io/matter-js/docs/), [Matter.js Examples](https://brm.io/matter-js/demo/) |
| 3 | * Learn how to integrate Matter.js into Gameplay development with Phaser 4.<br> * Study how to manage objects with physics properties in the game environment.<br> * Practice setting up basic Gameplay components based on the project design.<br> * Apply physics properties to simulate movement and interactions between objects.<br> * Learn how to manage boundaries and the operating space of objects within a Scene.<br> * Test collision mechanisms and physics responses in different situations.<br> * Adjust Source Code organization to separate rendering and physics processing. | 02/12/2026 | 02/12/2026 | [Phaser Physics](https://docs.phaser.io/phaser/concepts/physics), [Matter.js Documentation](https://brm.io/matter-js/docs/) |
| 4 | * Study how to handle events that occur during Gameplay.<br> * Learn how to combine Input Events with object activities in the game.<br> * Practice building and adjusting basic interactions based on Game Logic.<br> * Study Game State management methods to track state changes during Gameplay.<br> * Learn how to handle conditions and events that affect Gameplay progression.<br> * Practice organizing Game Logic components into separate functional sections.<br> * Test the coordination between the interaction system, Game State, and physics mechanisms. | 03/12/2026 | 03/12/2026 | [Phaser Input](https://docs.phaser.io/phaser/concepts/input), [Phaser Events](https://docs.phaser.io/phaser/concepts/events), [Matter.js Documentation](https://brm.io/matter-js/docs/) |
| 5 | * Continue testing and adjusting the developed Gameplay components.<br> * Evaluate the physics system and interactions between objects in the game.<br> * Learn how to optimize Game State updates and Gameplay event processing.<br> * Review the Source Code structure and adjust Game Logic organization to support future expansion.<br> * Use Developer Tools to monitor application behavior and troubleshoot issues during testing.<br> * Study the possibility of using Matter.js on the Node.js Backend to process physics logic on the Server.<br> * Learn about the role of Socket.IO in transmitting and synchronizing Game State.<br> * Summarize the knowledge and practical experience gained during the week and identify areas for further development. | 04/12/2026 | 04/12/2026 | [Phaser Documentation](https://docs.phaser.io/), [Matter.js Documentation](https://brm.io/matter-js/docs/), [Socket.IO Documentation](https://socket.io/docs/v4/), [Node.js Documentation](https://nodejs.org/en/docs) |


### 3. Week 8 Achievements

* Researching Phaser 4 helped establish an approach to organizing and developing Gameplay, particularly in understanding how the following components operate and are managed:
  * Game Loop.
  * Scene Lifecycle.
  * Game Objects.

* Gained an understanding of Matter.js operating principles and developed a clearer perspective on the role of the Physics Engine in simulating movement and handling gravity, velocity, applied forces, and collisions between objects.

* Through practical activities, Phaser 4 and Matter.js were combined to build initial Gameplay components, while physics parameters were tested and adjusted to improve object movement and responses.

* The ability to organize Game Logic was improved through handling and managing the following components:
  * Input Events.
  * Game State.
  * Game Logic.

* Testing and trial runs helped improve skills in identifying, analyzing, and resolving issues related to movement, collisions, and interactions between objects in the game environment.

* Initially explored methods for organizing Backend Gameplay and the possibility of synchronizing data between system components:
  * Node.js Backend.
  * Matter.js.
  * Socket.IO.

* The knowledge and skills accumulated during the week provided a foundation for further Gameplay development and preparation for implementing real-time interaction features in subsequent development stages.

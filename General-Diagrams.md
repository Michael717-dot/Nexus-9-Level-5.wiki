### **Deployment Diagram**

* Description: This diagram represents the physical deployment and infrastructure architecture for executing Level 5: The NEXUS Core within SIEAC. It maps the complete data flow starting from the player's mobile device (where the Flutter app renders Luna's UI interface and manages local logic for Puzzles 1 through 4), routing through the network infrastructure over HTTPS/443, to the central Dockerized VPS server hosting the Level 5 Controller for remote validation of puzzle solutions and the final 1013 security code, and ultimately persisting player state and timestamps into the dedicated PostgreSQL database server (Port 5432).

* Objective: To specify the deployment topology and infrastructure requirements for Level 5, establishing a clear separation of concerns between the mobile client and remote backend services, while defining the necessary communication protocols (HTTPS and TCP) and network ports required to validate puzzle progress, manage key inventory, and securely log player completion times in real-time

***

<img width="622" height="896" alt="SIEAC_deployment_diagram_EN drawio" src="https://github.com/user-attachments/assets/84907b8b-0ba9-46ae-a853-3ab0af7190e7" />

***

### **General Arquitecture**

* Description:This General architecture diagram illustrates the three-tiered software system of the K-9 Escape Room platform, comprising the Presentation Layer (Flutter application), Business Logic Layer (SIEAC API Backend), and Data Layer (PostgreSQL Database). It maps out the structural breakdown of client-side components, data flow via REST API, backend controllers, and database entities to show how user actions and level progression interact across the entire stack.

* Objective:The main objective of this diagram is to provide a clear, high-level blueprint of the system's structural organization and component communication for developers and stakeholders. It serves to streamline system integration, clarify data dependencies between the mobile interface and backend services, and facilitate efficient maintenance and future scalability.

***
<img width="1080" height="987" alt="WhatsApp Image 2026-10-01 at 10 45 57 AM" src="https://github.com/user-attachments/assets/85495ceb-c564-4a74-bdb6-35bd0c73cd8a" />


***

### **Component Diagram**

* Description: It shows the internal structure of Level 5 as independent software pieces and the interfaces that connect them. The Level 5 Screen communicates with the Coordinator, which manages the four puzzles through a single shared interface (IPuzzle). The puzzles update the Local State Manager (keys from 0/5 to 5/5), which saves progress in Local Storage. When validation is needed, the Mobile HTTP Client (Dio) uses the IValidation interface of the Level 5 Controller, which validates puzzles 1 to 4 and code 1013, and queries the SIEAC database through the Data Access Module.

* Objective: To document how the Level 5 code is organized, with a separate responsibility for each component. It serves as a guide for building and testing it: the puzzles are interchangeable because they share the same interface, and the state of the keys lives in a single place.

***
<img width="647" height="758" alt="SIEAC_level5_component_diagram_EN drawio" src="https://github.com/user-attachments/assets/fc2274b7-aaa0-4983-b658-803e3808c8c0" />

***



### **Class Diagram**
<img width="1582" height="925" alt="SIEAC_diagrama_clases_estructura_UML (1) drawio (1)" src="https://github.com/user-attachments/assets/4132ce41-eada-4094-87e6-c07354f3594d" />

* Description:
The diagram shows the class and component structure of a video game system. It centralizes the logic in the main controller (GameController), which manages the game state, loads levels and puzzles (Level, Puzzle), and handles interaction with a character (DogCharacter). It also manages player sessions and their tokens (PlayerSession, TokenService), recording progress in GameProgress, which is synchronized via ApiService for persistent storage in a PostgreSQL database.

Objective:
Structure the object-oriented architecture to control the game flow, manage user sessions, update level/puzzle progress, and synchronize this information with an external database via an API service
* Objective:

***
PONER IMAGEN AQUI

***

### **Activity Diagram**

* Description:  

* Objective:

***

<img width="1295" height="832" alt="activity diagram" src="https://github.com/user-attachments/assets/a200bdc5-82bb-4724-a269-94605c2f7372" />

***
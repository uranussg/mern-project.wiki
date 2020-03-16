## Technologies & Technical Challenges
The main challenge of this website will be to facilitate fast and efficient communication between players across multiple different game rooms simultaneously. This will be achieved using websockets API which will allow for two-way communication between the user's browser and the server. Another challenge will be finding a way to generate urls which users can share with each other to join a specific room.

### Backend: Node, Express, MongoDB
The backend will be responsible for keeping track of and storing game rooms, users, roles, and messages. Technical challenges include managing admin privileges in rooms, creating a voting system for users allowing for them to make decisions such as when to start the game session, and destroying rooms when the game is complete or the room is vacant.

### Frontend: React/Node.js 
The frontend will need to update the page every time a new message is typed into chat. It will also need to display all relevant information to the user and update that data in real time. Such as when another user leaves the room, the room state changes, or when the room they are in is destroyed.

### Livechat
The application will use websockets to implement livechat. Challenges include figuring out how to incorporate websockets with the mongo db backend.

### UI/UX
The user interface will need to fit all data pertaining to the room a user belongs to: including their role, the admin, what state the game is in, and a list of other users in the room along with their messages. The challenge will be to find ways to fit all this information on the page and still have it be easily readable and intuitive for the user viewing the page.
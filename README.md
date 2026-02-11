**💬 ChatApp – Real-Time Chat Application**

A modern full-stack real-time chat application built using **React, Node.js, Socket.IO, MongoDB**, and **JWT Authentication**.  
Users can register, login, chat instantly, and share images using Cloudinary.

**Features**

-  User Authentication (Register/Login)
-  JWT Protected Routes
-  Real-Time Messaging with Socket.IO
-  One-to-One Chat Support
-  Image Upload via Cloudinary
-  Toast Notifications
-  Zustand for Global State Management
-  Fast Frontend with Vite + React

**Tech Stack**

**Frontend**
- React.js (Vite)
- React Router DOM
- Zustand
- Axios
- Socket.io-client
- React Hot Toast

**Backend**
- Node.js
- Express.js
- MongoDB + Mongoose
- JWT Authentication
- Socket.io
- Cloudinary


Create a `.env` file inside the backend folder:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

**🧑‍💻 Installation & Setup**
**1️⃣ Clone the Repository**
git clone https://github.com/your-username/chat-app.git
cd chat-app

**2️⃣ Install Dependencies**
Run this from the root folder:
``npm run build``
This installs both backend and frontend packages.

**3️⃣ Start Backend Server**
``npm run start``
Backend runs at:
``http://localhost:5000``

**4️⃣ Start Frontend Separately (Development)**
cd frontend
``npm run dev``
Frontend runs at:
``http://localhost:5173``

**🔌 Real-Time Socket Connection**

This project uses Socket.IO for instant messaging:
-Server listens for events
-Client connects using socket.io-client
-Messages are delivered instantly without refreshing

**📸 Image Upload Support**
Users can upload profile pictures or chat images using **Cloudinary API.**

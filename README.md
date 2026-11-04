# NxtBuild – AI-Powered Web App Builder

**Turn your ideas into working websites using AI.**

NxtBuild is a full-stack AI-powered web application builder that transforms natural-language prompts into functional web applications. Users can simply describe their ideas, and the system generates HTML, CSS, and JavaScript code with a live preview.

## Features

- **AI-Powered Code Generation:** Generate website code using natural-language prompts.
- **Live Preview:** Preview generated websites.
- **Full-Stack Architecture:** Separate React frontend and Node.js backend.
- **Gemini AI Integration:** Uses Google's Gemini API for AI-powered generation.
- **Database Integration:** MongoDB for data storage.
- **User Authentication:** Backend includes authentication-related dependencies.
- **Responsive Interface:** Build and interact with the application through a web interface.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| AI Integration | Google Gemini API |
| API Communication | Axios, REST APIs |
| Authentication | JWT, bcryptjs |
| Development Tools | Git, GitHub, VS Code |

## Project Structure

```text
NxtBuild/
│
├── client/
│   ├── public/
│   ├── src/
│   ├── package.json
│   └── ...
│
├── server/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   └── ...
│   ├── server.js
│   └── package.json
│
├── .gitignore
└── README.md
```

## Getting Started

Follow these steps to run NxtBuild locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Amarnathreddy05/NxtBuild-An-AI-Powered-Web-App-Builder.git
```

### 2. Navigate to the Project

```bash
cd NxtBuild-An-AI-Powered-Web-App-Builder
```

### 3. Install Frontend Dependencies

```bash
cd client
npm install
```

### 4. Install Backend Dependencies

Open another terminal:

```bash
cd server
npm install
```

### 5. Configure Environment Variables

Create a `.env` file inside the `server` directory.

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
CLIENT_URL=http://localhost:5173
GEMINI_API_KEY=your_gemini_api_key
JWT_SECRET=your_jwt_secret
```

Replace the placeholder values with your actual credentials. Check the variable names against the backend source code before running the application.

**Important:** Never upload your `.env` file or expose API keys and database credentials on GitHub.

### 6. Start the Backend

From the server directory:

```bash
npm run dev
```

Backend runs on:

```text
http://localhost:5000
```

### 7. Start the Frontend

Open another terminal:

```bash
cd client
npm run dev
```

Frontend runs on:

```text
http://localhost:5173
```

Open the frontend URL in your browser to use NxtBuild.

## How It Works

1. User enters a natural-language prompt describing the desired website.
2. Frontend sends the request to the backend through an API.
3. Backend processes the request and communicates with Gemini AI.
4. Gemini generates the required website code.
5. Generated HTML, CSS, and JavaScript are returned to the frontend.
6. The application displays the generated website in a live preview.

## Future Improvements

- Support multiple frontend frameworks such as React and Vue.
- Add drag-and-drop visual editing.
- Allow users to download generated projects.
- Add one-click website deployment.
- Introduce project version history.
- Improve AI-generated code quality and error handling.


# RathSaarthi
Vehicle service management with an interactive 3D vehicle viewer.

## Current features

- Dashboard for a vehicle service workshop
- Login and account registration API
- Customer, vehicle, mechanic, service, and invoice management
- Interactive 3D vehicle viewer with orbit and zoom controls
- Exploded-view page with component selection and service information
- Node.js and Express backend with MongoDB
- React frontend built with Vite

## Project structure
text
RathSaarthi/
├── backend/       # Express API and MongoDB models
├── RS frontend/   # React and Vite application
├── 3D/            # 3D project assets
└── README.md

1. Configure the backend
Create a backend/.env file with your own settings:
PORT=5001
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=replace_with_a_long_random_secret
OPENAI_API_KEY=your_openai_api_key

Install and run the backend
cd backend
npm install
npm run dev
The API runs on port 5001 by default.

Open a second terminal:
cd "RS frontend"
npm install
npm run dev
Open the local URL printed by Vite, usually http://localhost:5173

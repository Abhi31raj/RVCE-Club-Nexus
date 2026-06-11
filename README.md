# RVCE-Club-Nexus
# Server Application

This is the server-side application for the RVCE Club project.

## Prerequisites

- Node.js installed on your machine.
- MongoDB (ensure it is running locally or provide a connection string).

## Installation

1. Navigate to the `server` directory:
   ```bash
   cd server
   ```

2. Install the dependencies:
   ```bash
   npm install
   ```

## Configuration

Ensure you have a `.env` file in the `server` directory with the necessary environment variables (e.g., `MONGO_URL`, `PORT`, etc.).

## Running the Server

To start the server in production mode:

```bash
npm start
```

To start the server in development mode (with nodemon):

```bash
npm run dev
```

The server will typically run on [http://localhost:5000](http://localhost:5000) (or the port specified in your `.env`).

# MongoDB Connection URL
MONGODB_URL=

# JWT Secrets
ACCESS_TOKEN_SECRET=f9a3c8b2f2b6a0b7d8e6a4c9c2a1d3f9e8b7c6d5a4b3c2d1e0f9a8b7c6d5e4
REFRESH_TOKEN_SECRET=9c2a1e8b7d6f5a4c3b2e1f0d9a8b7c6d5e4f3a2c1b0e9d8f7a6b5c4d3e2


# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=


# Client Application

This is the client-side application for the RVCE Club project.

## Prerequisites

- Node.js installed on your machine.
- npm (Node Package Manager).

## Installation

1. Navigate to the `client` directory:
   ```bash
   cd client
   ```

2. Install the dependencies:
   ```bash
   npm install --legacy-peer-deps
   ```
   *Note: Using `--legacy-peer-deps` is recommended due to potential peer dependency conflicts between some packages.*

## Running the Client

To start the development server, run:

```bash
npm start
```

This will run the app in development mode. Open [http://localhost:3000](http://localhost:3000) to view it in your browser.

The page will reload when you make changes.
You may also see any lint errors in the console.

## Build

To build the app for production to the `build` folder:

```bash
npm run build
```

.env file 
REACT_APP_BASE_URL=http://localhost:3001
REACT_APP_API_URL=http://localhost:3001/api
REACT_APP_PRESET_KEY=rvceclub
REACT_APP_CLOUDINARY_URL=https://api.cloudinary.com/v1_1/____/upload
REACT_APP_CLOUD_NAME=


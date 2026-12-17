# Musify

A full-stack music streaming application with a customer-facing React interface and a separate admin dashboard. Musify demonstrates reusable UI components, REST API integration, authentication-ready workflows, media uploads, and MongoDB data management.

## Frontend Features

- Responsive React application for browsing and managing music content
- Separate React admin dashboard for songs, playlists, and platform content
- React Router navigation and reusable component structure
- Axios-based REST API integration
- Tailwind CSS styling and responsive layouts
- Toast notifications for admin feedback

## Tech Stack

| Area | Technologies |
| --- | --- |
| Frontend | React 18, JavaScript ES6+, React Hooks, React Router, Tailwind CSS, Axios |
| Admin Dashboard | React 18, React Router, Tailwind CSS, React Toastify |
| Backend | Node.js, Express.js, REST APIs |
| Database | MongoDB, Mongoose |
| Media | Cloudinary, Multer |

## Project Structure

```text
Musify/
├── spotify-clone/     # Customer-facing React and Vite application
├── spotify-admin/     # React and Vite admin dashboard
└── spotify-backend/   # Express REST API and MongoDB integration
```

## Run Locally

### 1. Configure the backend

```bash
cd spotify-backend
cp .env.example .env
npm install
npm run server
```

Add the required MongoDB and Cloudinary values to `spotify-backend/.env`. Never commit real `.env` credentials.

The API runs on port `4000`.

### 2. Start the customer app

```bash
cd spotify-clone
npm install
npm run dev
```

### 3. Start the admin dashboard

```bash
cd spotify-admin
npm install
npm run dev
```

Vite will print the local URLs for each frontend application.

## What This Project Demonstrates

- Building multiple React applications in one repository
- Structuring reusable and maintainable frontend components
- Consuming REST APIs with Axios
- Implementing navigation and application state
- Connecting frontend workflows to MongoDB-backed backend services
- Managing media uploads and dynamic content

## Author

**Diksha Verma** — Frontend Developer

- [GitHub](https://github.com/V-Diksha)
- [LeetCode](https://leetcode.com/u/Diksha_Verma_/)
- [Email](mailto:vdiksha812@gmail.com)

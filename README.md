# A.A Movies Websites

A responsive movie and TV-series streaming website built with HTML, CSS, Bootstrap, and JavaScript. It includes user authentication, separate user and admin interfaces, media browsing, episode playback, and admin media management.

## Features

- User registration and login
- Separate user and administrator experiences
- Movies and TV-series listings
- Media details and episode-based video playback
- Admin media management
- Responsive Bootstrap layout
- Password visibility controls and form validation
- JWT-based authentication using browser local storage
- Hosted backend API integration

## Tech Stack

- HTML5
- CSS3
- JavaScript
- Bootstrap 5
- Bootstrap Icons
- REST API
- Local Storage

## Project Structure

```text
A.A-Movies-Websites/
├── Assets/
├── CSS/
├── Designs/
├── JS/
├── favicon_io/
├── for_admin/
├── homepages/
├── watch-pages/
├── index.html
├── login.html
├── landing_page.css
├── login.css
├── landing-page.js
├── login.js
└── README.md
```

## Getting Started

### Prerequisites

- A modern web browser
- A local web server or static hosting provider
- Access to the project’s backend API

### Run Locally

1. Clone the repository:

```bash
git clone https://github.com/AAymoodu/A.A-Movies-Websites.git
cd A.A-Movies-Websites
```

2. Start a local server.

Using Python:

```bash
python -m http.server 8000
```

Or use a VS Code extension such as Live Server.

3. Open `http://localhost:8000` in your browser.

## Pages

- `index.html` — Account registration
- `login.html` — User login
- `homepages/home.html` — Standard user homepage
- `homepages/admin-home.html` — Administrator homepage
- `watch-pages/watch-now.html` — User media player
- `watch-pages/watch-now-admin.html` — Administrator media player
- `for_admin/addmedia.html` — Add new media

## Authentication

The application communicates with the backend at:

```text
https://a-a-movies-websites-backend-server.onrender.com
```

After login, the access and refresh tokens are stored in browser local storage:

```text
aamovies_accesstoken
aamovies_refreshtoken
```

The access token is sent as a bearer token for protected API requests.

## Backend API

The frontend uses endpoints for account authentication, user roles, and media operations, including:

- User signup
- User login
- User profile and role
- Fetch all media
- Fetch movies
- Fetch series
- Fetch media details
- Add, edit, and delete media

The backend server must be running and accessible for authentication and media features to work.

## Media Content

Media entries include:

- Name
- Poster URL
- Description
- Type
- Episode URLs

The player dynamically creates episode tabs and uses the Intersection Observer API to pause videos outside the viewport and play videos inside the viewport.

## Deployment

The frontend can be deployed on any static hosting service, such as:

- GitHub Pages
- Netlify
- Vercel
- Cloudflare Pages



## Author

A.A Movies


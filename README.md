# Netflix Landing Page Clone

A Netflix-inspired streaming service landing page built with HTML5, CSS3, and Vanilla JavaScript (ES6 Modules). I have built this project just to revise my vanilla JavaScript concepts and work on plain HTML, CSS, and JS projects.

This project recreates a modern Netflix-style streaming interface with responsive design, movie browsing, authentication UI, search, watchlist functionality, FAQ interactions, and more.

## Features

* Responsive Netflix-inspired navbar
* Language selector
* Light/Dark theme toggle
* Hero section with email validation
* Trending movies carousel
* Continue Watching section
* My List / Watchlist functionality
* Movie search
* Movie details modal
* Sign In / Sign Up UI
* Form validation
* Remember Me functionality
* Profile menu
* Sign Out functionality
* FAQ accordion
* Toast notifications
* Local storage for client-side data persistence
* Responsive design for mobile, tablet, and desktop
* Modular JavaScript architecture
* Modular CSS architecture

## Technologies

* HTML5
* CSS3
* JavaScript ES6
* ES6 Modules
* LocalStorage API

## Setup & Installation

### 1. Clone the repository

```bash
git clone https://github.com/ShadProgrammer/Netflix-Clone.git
```

### 2. Navigate to the project directory

```bash
cd Netflix-Clone
```

### 3. Run the project locally

This is a static frontend project and does not require Node.js, npm, or any backend server.

You can run it using any local development server.

#### Option 1: VS Code Live Server

If you use Visual Studio Code:

1. Install the **Live Server** extension.
2. Open the cloned project in VS Code.
3. Right-click `index.html`.
4. Select **Open with Live Server**.
5. The project will open in your browser.

#### Option 2: Python HTTP Server

If Python is installed on your system, run:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

Using a local development server such as **Live Server** or Python's HTTP server is recommended.

---

## How It Works

### Authentication

The project includes a client-side Sign In and Sign Up interface.

User-related data is handled on the frontend and stored using the browser's LocalStorage API.

> This project does not include a real backend authentication system. It is intended as a frontend project/demo.

### Watchlist

Users can add movies to their personal list. Watchlist data is persisted locally using LocalStorage.

### Continue Watching

The project tracks client-side viewing history and displays content in the Continue Watching section.

### Search

Movies and shows can be searched using the search interface.

### Responsive Design

The layout adapts to different screen sizes using responsive CSS and media queries.

## Browser Support

The project works best on modern browsers that support:

* ES6 JavaScript
* ES6 Modules
* CSS3
* LocalStorage API

Recommended browsers:

* Google Chrome
* Microsoft Edge
* Mozilla Firefox
* Safari

## Disclaimer

This project is a **Netflix-inspired frontend clone created for educational and portfolio purposes**.
It is not affiliated with, endorsed by, or sponsored by Netflix.
Netflix is a trademark of Netflix, Inc.

## License
This project is intended for educational and personal portfolio use.
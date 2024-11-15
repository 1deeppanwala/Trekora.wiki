1. Front-End (Web)
Svelte (47.9% of the codebase): A modern, lightweight framework for building reactive web UIs.
TypeScript (14.9%): A superset of JavaScript that adds static typing for better code reliability and maintainability.
HTML/CSS (4.3%): For web page structure and styling.
2. Front-End (Mobile App)
React Native: A popular framework for building cross-platform mobile applications (Android and iOS) with a shared codebase.
Version TBD: You can choose the latest stable version.
Expo: A development toolchain and platform that streamlines React Native development. It simplifies configuration, deployment, and testing for mobile apps.
Features: Push notifications, easy deployment, over-the-air updates.
3. Back-End Services
Python (31.3%): Used for building the server-side logic (likely with Django, based on the repository).
Django: A high-level Python framework that follows the model-template-views (MTV) architectural pattern for building secure and scalable web applications.
Node.js (optional): If you'd prefer to adopt a JavaScript-based backend.
Express.js: A lightweight web application framework for Node.js, perfect for building APIs.
4. Database
PostgreSQL (relational database): Used for handling structured data (user information, adventures, etc.). PostgreSQL is often the preferred choice for Django applications.
Managed via Docker for ease of deployment.
MongoDB (optional): A NoSQL database could be useful if your app requires scalability for unstructured data or complex relationships that aren’t easily handled by a relational database.
Firebase: Used for real-time database features and user authentication.
Firebase Authentication: For easy user authentication with email/password, Google, Facebook, etc.
Firebase Realtime Database or Firestore: Can store data like user sessions, notifications, and real-time updates.
5. Third-Party APIs
Skyscanner API: Used for flight booking services.
Provides data for flight searches, prices, and booking.
Google Maps API: For location-based features such as:
Map rendering.
Geolocation and geocoding.
Navigation and location tracking.
6. CI/CD & Automation Tools
GitHub Actions: For continuous integration and deployment.
Automate build, testing, and deployment workflows whenever code changes are pushed to GitHub.
Could integrate with services like Heroku, AWS, or DigitalOcean for deployment.
Docker: Used to containerize back-end services (API, database, etc.), ensuring consistent environments across development, staging, and production.
Helps streamline deployment and simplifies scaling the application.
7. Proxy & Nginx (Infrastructure)
Nginx: Used as a reverse proxy and load balancer to manage traffic between the frontend and backend containers, as well as potentially handling SSL termination.
Configured with Docker for easy setup in the development and production environments.
8. Version Control & Collaboration Tools
Git/GitHub: Used for version control and collaboration. The project is hosted on GitHub, and you can leverage GitHub Actions for automated processes.
Docker: Ensures that all team members can run the application in a consistent environment across different machines.







<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta http-equiv="X-UA-Compatible" content="ie=edge">
  <title>AdventureLog: Embark, Explore, Remember</title>
  <link rel="stylesheet" href="styles.css"> <!-- Link to external CSS file for styling -->
  <script defer src="app.js"></script> <!-- External JS file (if needed) -->
</head>

<body>
  <!-- Main Navigation -->
  <header>
    <nav>
      <ul class="nav-list">
        <li><a href="#home">Home</a></li>
        <li><a href="#about">About</a></li>
        <li><a href="#installation">Installation</a></li>
        <li><a href="#community">Community</a></li>
      </ul>
    </nav>
  </header>

  <!-- Hero Section -->
  <section id="hero" class="hero-section">
    <div class="hero-content">
      <h1>Never forget an adventure with AdventureLog</h1>
      <p>Your ultimate travel companion to log and share your journeys around the world! 🌍</p>
      <a href="#download" class="cta-btn">Start Your Adventure</a>
    </div>
  </section>

  <!-- About Section -->
  <section id="about" class="about-section">
    <h2>About AdventureLog</h2>
    <p>AdventureLog is your digital journal for documenting travels, creating itineraries, and remembering every moment. Whether you're exploring new places or revisiting old favorites, AdventureLog helps you keep track of your adventures and share them with the world.</p>
  </section>

  <!-- Installation Section -->
  <section id="installation" class="installation-section">
    <h2>Installation</h2>
    <p>To get started with AdventureLog, follow these simple steps:</p>
    <ol>
      <li>Ensure Docker is installed on your machine.</li>
      <li>Download the docker-compose.yml file from our repository:</li>
      <code>wget https://raw.githubusercontent.com/seanmorley15/AdventureLog/main/docker-compose.yml</code>
      <li>Run the containers using Docker Compose:</li>
      <code>docker-compose up</code>
    </ol>
  </section>

  <!-- Community Section -->
  <section id="community" class="community-section">
    <h2>Join the AdventureLog Community</h2>
    <p>Connect with other adventure enthusiasts in our Discord server. Share stories, tips, and experiences!</p>
    <a href="https://discord.gg/adventurelog" target="_blank" class="cta-btn">Join the Discord</a>
  </section>

  <!-- Footer Section -->
  <footer>
    <p>&copy; 2024 AdventureLog. All rights reserved.</p>
    <p><a href="#contact">Contact Us</a> | <a href="#privacy">Privacy Policy</a> | <a href="#terms">Terms of Service</a></p>
  </footer>

</body>
</html>

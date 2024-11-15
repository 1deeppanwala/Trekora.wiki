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

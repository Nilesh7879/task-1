# task-1
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive Landing Page</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      scroll-behavior: smooth;
    }

    /* Navigation bar */
    nav {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      background: transparent;
      padding: 15px 20px;
      display: flex;
      justify-content: space-around;
      transition: 0.3s;
      z-index: 1000;
    }

    nav.scrolled {
      background: #333;
    }

    nav a {
      color: white;
      text-decoration: none;
      padding: 10px 15px;
      transition: 0.3s;
    }

    nav a:hover {
      background: #ff9800;
      border-radius: 5px;
    }

    /* Page sections */
    section {
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 2rem;
      color: white;
    }

    #home { background: #4CAF50; }
    #about { background: #2196F3; }
    #services { background: #9C27B0; }
    #contact { background: #FF5722; }
  </style>
</head>
<body>

  <!-- Navigation -->
  <nav id="navbar">
    <a href="#home">Home</a>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#contact">Contact</a>
  </nav>

  <!-- Sections -->
  <section id="home">Welcome to Home</section>
  <section id="about">About Us</section>
  <section id="services">Our Services</section>
  <section id="contact">Contact Us</section>

  <script>
    // Change navbar color when scrolling
    const navbar = document.getElementById("navbar");

    window.addEventListener("scroll", () => {
      if (window.scrollY > 50) {
        navbar.classList.add("scrolled");
      } else {
        navbar.classList.remove("scrolled");
      }
    });
  </script>

</body>
</html>

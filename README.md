# Index.html
..........
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Demo Website</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      margin: 0;
      padding: 0;
      line-height: 1.6;
      background-color: #f4f4f9;
      color: #333;
    }
    header {
      background-color: #4f46e5;
      color: white;
      padding: 20px 0;
      text-align: center;
    }
    nav a {
      color: white;
      margin: 0 15px;
      text-decoration: none;
      font-weight: bold;
    }
    section {
      padding: 40px 20px;
      max-width: 800px;
      margin: auto;
    }
    h2 {
      color: #4f46e5;
    }
    form input, form textarea {
      width: 100%;
      padding: 10px;
      margin: 10px 0;
      border: 1px solid #ccc;
      border-radius: 4px;
    }
    form button {
      background-color: #4f46e5;
      color: white;
      border: none;
      padding: 10px 20px;
      border-radius: 4px;
      cursor: pointer;
    }
    form button:hover {
      background-color: #3730a3;
    }
    footer {
      text-align: center;
      padding: 20px;
      background-color: #e0e0f0;
      margin-top: 40px;
    }
  </style>
</head>
<body>

<header>
  <h1>Welcome to My Demo Website</h1>
  <nav>
    <a href="#about">About</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<section id="about">
  <h2>About</h2>
  <p>This is a simple demo website created to showcase a clean design and basic functionality. You can use it as a template for your own website.</p>
</section>

<section id="contact">
  <h2>Contact</h2>
  <form onsubmit="submitForm(event)">
    <input type="text" name="name" placeholder="Your Name" required>
    <input type="email" name="email" placeholder="Your Email" required>
    <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
    <button type="submit">Send Message</button>
  </form>
</section>

<footer>
  &copy; 2026 Demo Website
</footer>

<script>
  function submitForm(event) {
    event.preventDefault();
    alert("Thanks for your message! This is just a demo, so messages are not sent.");
  }
</script>

</body>
</html>

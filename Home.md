<!DOCTYPE html>
<html>
<head>
  <title>Contact Us Form</title>
  <style>
    .container {
      max-width: 400px;
      margin: 0 auto;
    }

    .form-group {
      margin-bottom: 15px;
    }

    .form-group label,
    .form-group input,
    .form-group textarea {
      display: block;
      width: 100%;
    }

    .form-group input,
    .form-group textarea {
      padding: 5px;
    }

    .form-group textarea {
      height: 100px;
    }

    .form-group button {
      padding: 10px;
      background-color: #4CAF50;
      color: white;
      border: none;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <div class="container">
    <h2>Contact Us</h2>
    <form id="contact-form">
      <div class="form-group">
        <label for="name">Name:</label>
        <input type="text" id="name" name="name" required>
      </div>
      <div class="form-group">
        <label for="email">Email:</label>
        <input type="email" id="email" name="email" required>
      </div>
      <div class="form-group">
        <label for="message">Message:</label>
        <textarea id="message" name="message" required></textarea>
      </div>
      <div class="form-group">
        <button type="submit">Submit</button>
      </div>
    </form>
  </div>

  <script>
    document.getElementById('contact-form').addEventListener('submit', function (e) {
      e.preventDefault(); // Prevent form submission

      // Get form values
      var name = document.getElementById('name').value;
      var email = document.getElementById('email').value;
      var message = document.getElementById('message').value;

      // Send the form data to your server (you need to implement the server-side handling)
      var formData = {
        name: name,
        email: email,
        message: message
      };

      // You can use AJAX or fetch API to send the form data to your server
      // For simplicity, we'll just log the form data here
      console.log(formData);

      // Optionally, you can display a success message or redirect to a thank you page
      alert('Thank you for your message!');
      // window.location.href = 'thank-you.html';
    });
  </script>
</body>
</html>
# registration-form
code putaro<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Register Account</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f0f0f0;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
    }
    .container {
      background: #fff;
      padding: 20px;
      border-radius: 8px;
      box-shadow: 0 0 10px rgba(0,0,0,0.1);
      width: 300px;
    }
    h2 { text-align: center; color: #333; }
    label { display: block; margin-top: 10px; }
    input {
      width: 100%;
      padding: 8px;
      margin-top: 5px;
      border: 1px solid #ccc;
      border-radius: 4px;
    }
    button {
      margin-top: 15px;
      width: 100%;
      padding: 10px;
      background: #00eaff;
      border: none;
      border-radius: 4px;
      color: #fff;
      font-weight: bold;
      cursor: pointer;
    }
    button:hover { background: #0099cc; }
    .error { color: red; font-size: 12px; }
  </style>
</head>
<body>
  <div class="container">
    <h2>Register Account</h2>
    <form id="registerForm">
      <label>Username</label>
      <input type="text" id="username" placeholder="Enter your username" required>
      <span id="userError" class="error"></span>

      <label>Email</label>
      <input type="email" id="email" placeholder="Enter your email" required>
      <span id="emailError" class="error"></span>

      <label>Password</label>
      <input type="password" id="password" placeholder="Enter your password" required>
      <span id="passError" class="error"></span>

      <label>Phone Number</label>
      <input type="tel" id="phone" placeholder="e.g. +261 32 12 345 67" required>
      <span id="phoneError" class="error"></span>

      <button type="submit">Enter</button>
    </form>
  </div>

  <script>
    document.getElementById("registerForm").addEventListener("submit", function(e) {
      e.preventDefault();
      let valid = true;

      // Username check
      let username = document.getElementById("username").value;
      if(username.length < 3){
        document.getElementById("userError").textContent = "Username must be at least 3 characters";
        valid = false;
      } else {
        document.getElementById("userError").textContent = "";
      }

      // Email check
      let email = document.getElementById("email").value;
      let emailPattern = /^[^ ]+@[^ ]+\.[a-z]{2,3}$/;
      if(!email.match(emailPattern)){
        document.getElementById("emailError").textContent = "Invalid email format";
        valid = false;
      } else {
        document.getElementById("emailError").textContent = "";
      }

      // Password check
      let password = document.getElementById("password").value;
      if(password.length < 6){
        document.getElementById("passError").textContent = "Password must be at least 6 characters";
        valid = false;
      } else {
        document.getElementById("passError").textContent = "";
      }

      // Phone check
      let phone = document.getElementById("phone").value;
      let phonePattern = /^\+?\d{9,15}$/;
      if(!phone.match(phonePattern)){
        document.getElementById("phoneError").textContent = "Invalid phone number";
        valid = false;
      } else {
        document.getElementById("phoneError").textContent = "";
      }

      if(valid){
        alert("Registration successful!");
      }
    });
  </script>
</body>
</html>
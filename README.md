<!DOCTYPE html>
<html>
<head>
  <title>For My Love ❤️</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body {
      margin: 0;
      padding: 0;
      background: linear-gradient(135deg, #ff9ec4, #ffd6e7);
      font-family: 'Segoe UI', sans-serif;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      overflow: hidden;
    }

    .card {
      background: white;
      padding: 30px;
      border-radius: 25px;
      text-align: center;
      box-shadow: 0 10px 30px rgba(0,0,0,0.2);
      animation: fadeIn 2s ease-in-out;
      width: 90%;
      max-width: 400px;
    }

    h1 {
      color: #ff4f8b;
      font-size: 24px;
    }

    p {
      font-size: 16px;
      color: #444;
    }

    .teddy {
      font-size: 70px;
      margin: 15px 0;
      animation: hug 2s infinite alternate;
    }

    @keyframes hug {
      0% { transform: scale(1); }
      100% { transform: scale(1.1); }
    }

    button {
      margin-top: 15px;
      padding: 10px 20px;
      border: none;
      border-radius: 20px;
      background: #ff4f8b;
      color: white;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover {
      background: #ff2f74;
    }

    .hidden {
      display: none;
      margin-top: 15px;
      color: #ff4f8b;
      font-weight: bold;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(20px); }
      to { opacity: 1; transform: translateY(0); }
    }
  </style>
</head>

<body>

<div class="card">
  <h1>For My Love 💖</h1>

  <div class="teddy">🧸💕🧸</div>

  <p>
    My cutiee ❤️<br>
    You are the sweetest part of my life 🥰<br>
    Just like these teddies hugging,<br>
    I always want us to stay together forever 💞
  </p>

  <button onclick="showMessage()">Tap Me 😘</button>

  <div id="loveMessage" class="hidden">
    I Love You Soooo Much 💖🥺
  </div>
</div>

<script>
  function showMessage() {
    document.getElementById("loveMessage").style.display = "block";
  }
</script>

</body>
</html>

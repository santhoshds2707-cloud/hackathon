<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>My Vercel Site</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }
    body {
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      background-color: #000000;
      color: #ffffff;
      text-align: center;
      padding: 20px;
    }
    .container {
      max-width: 600px;
      padding: 40px;
      border: 1px solid #333333;
      border-radius: 12px;
      background-color: #111111;
    }
    h1 {
      font-size: 2.5rem;
      margin-bottom: 16px;
    }
    p {
      color: #a0a0a0;
      font-size: 1.1rem;
      margin-bottom: 24px;
      line-height: 1.5;
    }
    button {
      background-color: #ffffff;
      color: #000000;
      border: none;
      padding: 12px 24px;
      font-size: 1rem;
      font-weight: 600;
      border-radius: 6px;
      cursor: pointer;
      transition: opacity 0.2s;
    }
    button:hover {
      opacity: 0.85;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1>Deployed on Vercel</h1>
    <p>Your static HTML site is live and running properly.</p>
    <button id="actionBtn">Click to Test</button>
  </div>

  <script>
    document.getElementById('actionBtn').addEventListener('click', () => {
      alert('JavaScript is working!');
    });
  </script>

</body>
</html>


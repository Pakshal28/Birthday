<!DOCTYPE html>
<html>
<head>
<style>
  body { background: #fee1e8; text-align: center; font-family: 'Arial', sans-serif; padding-top: 50px; }
  .card { background: white; padding: 30px; border-radius: 20px; display: inline-block; shadow: 0 4px 8px rgba(0,0,0,0.1); }
  h1 { color: #ff4d6d; }
  button { background: #ff4d6d; color: white; border: none; padding: 10px 20px; border-radius: 10px; cursor: pointer; }
  #gift { display: none; font-size: 50px; margin-top: 20px; }
</style>
</head>
<body>
  <div class="card">
    <h1>Happy Birthday! 🎂</h1>
    <p>I made this just for you.</p>
    <button onclick="document.getElementById('gift').style.display='block'">Tap to Open Your Gift</button>
    <div id="gift">🎁✨<br><span style="font-size: 20px;">Dinner is on me!</span></div>
  </div>
</body>
</html>

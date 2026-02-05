<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Valentine 💘</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #ffe6eb;
      text-align: center;
      padding: 40px;
    }
    h1 {
      color: #ff3366;
    }
    img {
      width: 260px;
      margin: 20px 0;
    }
    button {
      font-size: 18px;
      padding: 12px 25px;
      margin: 10px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
    }
    #yesBtn {
      background: #ff4d6d;
      color: white;
    }
    #noBtn {
      background: #ccc;
    }
  </style>
</head>
<body>

  <!-- QUESTION -->
  <h1 id="question">Will you be my Valentine? 💖</h1>

  <!-- IMAGE -->
  <img id="image" src="https://i.imgur.com/X3DJR8z.png" alt="valentine">

  <!-- BUTTONS -->
  <div>
    <button id="yesBtn" onclick="yesClicked()">Yes 💘</button>
    <button id="noBtn" onclick="noClicked()">No 🙄</button>
  </div>

  <script>
    let noCount = 0;

    function yesClicked() {
      // Hide question
      document.getElementById("question").style.display = "none";

      // Change image
      document.getElementById("image").src = "https://i.imgur.com/FVcYyBu.gif";

      // Hide No button
      document.getElementById("noBtn").style.display = "none";

      // Change Yes button text to celebration
      document.getElementById("yesBtn").innerText = "SUKUR HA, I LOVE YOU !!! 💕🥰";
    }

    function noClicked() {
      noCount++;
      const noBtn = document.getElementById("noBtn");

      if (noCount === 1) {
        noBtn.innerText = "SAY WALLAH ? 😢";
      } 
      else if (noCount === 2) {
        noBtn.innerText = "You better say yes ha..😤";
      } 
      else {
        noBtn.innerText = "Yes 💘"; 
        noBtn.onclick = yesClicked; // Now clicking No becomes Yes
      }
    }
  </script>

</body>
</html>

# skin-routine-app
Skin care routine and all
index.html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>Skin Routine Generator</title>

  <!-- CSS INSIDE HTML -->
  <style>
    body {
      font-family: Arial, sans-serif;
      background: #fafafa;
      padding: 20px;
      max-width: 600px;
      margin: auto;
    }

    h1 {
      text-align: center;
    }

    label {
      display: block;
      margin-top: 15px;
    }

    select, button {
      width: 100%;
      padding: 8px;
      margin-top: 5px;
    }

    button {
      margin-top: 20px;
      background: #222;
      color: white;
      border: none;
      cursor: pointer;
    }

    button:hover {
      background: #444;
    }

    #result {
      margin-top: 30px;
      background: white;
      padding: 15px;
      border-radius: 5px;
    }

    .privacy {
      font-size: 12px;
      text-align: center;
      color: gray;
    }
  </style>
</head>

<body>

  <h1>🧴 Skin Routine Generator</h1>
  <p class="privacy">No login. No tracking. Your data stays on your device.</p>

  <form id="quizForm">
    <label>How does your skin feel after washing?</label>
    <select id="feel">
      <option value="oily">Oily</option>
      <option value="dry">Dry</option>
      <option value="normal">Normal</option>
    </select>

    <label>Do you get breakouts often?</label>
    <select id="acne">
      <option value="yes">Yes</option>
      <option value="no">No</option>
    </select>

    <label>Is your skin sensitive?</label>
    <select id="sensitive">
      <option value="yes">Yes</option>
      <option value="no">No</option>
    </select>

    <label>Choose your budget</label>
    <select id="budget">
      <option value="low">Low</option>
      <option value="medium">Medium</option>
      <option value="high">Premium</option>
    </select>

    <button type="submit">Generate Routine</button>
  </form>

  <div id="result"></div>

  <!-- JAVASCRIPT INSIDE HTML -->
  <script>
    document.getElementById("quizForm").addEventListener("submit", function (e) {
      e.preventDefault();

      const feel = document.getElementById("feel").value;
      const acne = document.getElementById("acne").value;
      const sensitive = document.getElementById("sensitive").value;
      const budget = document.getElementById("budget").value;

      let skinType = "Normal";

      if (feel === "oily" && acne === "yes") skinType = "Oily & Acne-prone";
      else if (feel === "dry") skinType = "Dry";
      else if (sensitive === "yes") skinType = "Sensitive";

      document.getElementById("result").innerHTML = generateRoutine(skinType, budget);
    });

    function generateRoutine(skinType, budget) {
      let routine = `
        <h2>Your Skin Type: ${skinType}</h2>

        <h3>🌞 Morning Routine</h3>
        <ul>
          <li>Gentle cleanser</li>
          <li>Moisturizer</li>
          <li>Sunscreen</li>
        </ul>

        <h3>🌙 Night Routine</h3>
        <ul>
          <li>Cleanser</li>
          <li>Moisturizer</li>
        </ul>
      `;

      if (budget !== "low") {
        routine += `<p>➕ Optional treatment: serum</p>`;
      }

      routine += `
        <h3>⚠️ Do Not Mix</h3>
        <ul>
          <li>❌ Retinol + Benzoyl Peroxide</li>
          <li>❌ Vitamin C + AHA/BHA (same routine)</li>
          <li>❌ Retinol + AHA/BHA</li>
        </ul>

        <p class="privacy">
          This is general skincare advice, not medical guidance.
        </p>
      `;

      return routine;
    }
  </script>

</body>
</html>

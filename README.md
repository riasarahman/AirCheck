# AirCheck
index.html
<!DOCTYPE html>
<html>
<head>
  <title>AirCheck</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <style>
    body { font-family: sans-serif; background: #111; color: #fff; text-align: center; padding: 50px; }
    input, button { font-size: 18px; margin: 10px; padding: 10px; border-radius: 5px; border: none; }
    button { background: #333; color: #fff; cursor: pointer; }
    button:hover { background: #555; }
    .bad { color: #ff3333; }
    .good { color: #33ff33; }
  </style>
</head>
<body>
  <h1>AirCheck</h1>
  <input type="text" id="city" placeholder="Enter city (e.g., Dhaka)" />
  <button onclick="checkAir()">Check Air Quality</button>
  <h2 id="aqi">AQI: -</h2>
  <h3 id="airType">Air Type: -</h3>
  <p id="advice"></p>

  <script>
    async function checkAir() {
      let city = document.getElementById('city').value.trim();
      if (!city) { alert("Enter a city, duh 😏"); return; }

      let apiKey = "c01edfa0b1275dfef4a3e46eec3b8910";

      try {
        // Get city coordinates
        let geoRes = await fetch(`https://api.openweathermap.org/geo/1.0/direct?q=${city}&limit=1&appid=${apiKey}`);
        let geoData = await geoRes.json();
        if (geoData.length == 0) { alert("City not found 😭"); return; }
        let lat = geoData[0].lat;
        let lon = geoData[0].lon;

        // Get air pollution data
        let res = await fetch(`https://api.openweathermap.org/data/2.5/air_pollution?lat=${lat}&lon=${lon}&appid=${apiKey}`);
        let data = await res.json();
        if (!data.list || data.list.length === 0) { alert("Air data not found 😭"); return; }

        let aqi = data.list[0].main.aqi; // 1-5 scale
        document.getElementById('aqi').innerText = "AQI: " + aqi;

        // Brutal feedback logic
        let airType = "", advice = "";
        if (aqi == 1) { airType = "Good"; advice = "Congrats, your lungs are winning 😏"; }
        if (aqi == 2) { airType = "Fair"; advice = "Eh, still fine, but don’t push it 😎"; }
        if (aqi == 3) { airType = "Moderate"; advice = "Cough incoming, mask recommended 😷"; }
        if (aqi == 4) { airType = "Poor"; advice = "You’re literally breathing chaos 😈"; }
        if (aqi == 5) { airType = "Very Poor"; advice = "Lungs on fire, enjoy the pain 🔥"; }

        document.getElementById('airType').innerText = "Air Type: " + airType;
        document.getElementById('advice').innerText = advice;
        document.getElementById('advice').className = (aqi <= 2) ? "good" : "bad";

      } catch (error) {
        alert("Something went wrong 😭 Check your internet or city spelling.");
        console.error(error);
      }
    }
  </script>
</body>
</html>

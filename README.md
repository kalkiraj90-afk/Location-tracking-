<!DOCTYPE html>
<html>
<head>
    <title>Live Location Tracker</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin: 0;
            padding: 10px;
        }
        button {
            padding: 12px 20px;
            font-size: 16px;
            margin-top: 10px;
        }
        #map {
            width: 100%;
            height: 80vh;
            margin-top: 10px;
        }
    </style>
</head>

<body>

<h2>📱 Live Location Tracker</h2>

<button onclick="startTracking()">▶ Start Live Tracking</button>
<button onclick="stopTracking()">⏹ Stop</button>

<p id="status"></p>

<div id="map"></div>

<script>
let watchId = null;

function startTracking() {
    if (navigator.geolocation) {
        watchId = navigator.geolocation.watchPosition(
            showPosition,
            showError,
            {
                enableHighAccuracy: true,
                maximumAge: 0,
                timeout: 5000
            }
        );
        document.getElementById("status").innerText = "Live tracking started...";
    } else {
        alert("Geolocation not supported");
    }
}

function showPosition(position) {
    let lat = position.coords.latitude;
    let lon = position.coords.longitude;

    document.getElementById("map").innerHTML = `
        <iframe
            width="100%"
            height="100%"
            frameborder="0"
            style="border:0"
            src="https://www.google.com/maps?q=${lat},${lon}&z=17&output=embed">
        </iframe>
    `;
}

function stopTracking() {
    if (watchId !== null) {
        navigator.geolocation.clearWatch(watchId);
        document.getElementById("status").innerText = "Tracking stopped.";
    }
}

function showError(error) {
    document.getElementById("status").innerText =
        "Location access denied or error occurred.";
}
</script>

</body>
</html>

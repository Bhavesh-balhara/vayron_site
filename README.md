<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VAYRON - The Arrival</title>
<style>
    body {
        margin: 0;
        padding: 0;
        height: 100vh;
        background: black;
        display: flex;
        justify-content: center;
        align-items: center;
        color: white;
        font-family: 'Segoe UI', sans-serif;
        overflow: hidden;
    }
    .container {
        text-align: center;
        animation: fadeIn 3s ease-in-out;
    }
    h1 {
        font-size: 2.5rem;
        letter-spacing: 2px;
        animation: glow 2s infinite alternate;
    }
    p {
        font-size: 1.2rem;
        color: #bbb;
        margin-top: 15px;
        animation: fadeIn 5s ease-in-out;
    }
    @keyframes glow {
        from { text-shadow: 0 0 10px #ff0000, 0 0 20px #ff0000; }
        to { text-shadow: 0 0 20px #ff0000, 0 0 40px darkred; }
    }
    @keyframes fadeIn {
        0% { opacity: 0; transform: translateY(20px); }
        100% { opacity: 1; transform: translateY(0); }
    }
    .flash {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        background: white;
        animation: flashEffect 1s forwards;
    }
    @keyframes flashEffect {
        0% { opacity: 1; }
        100% { opacity: 0; }
    }
</style>
</head>
<body>
<div class="flash"></div>
<div class="container">
    <h1>When Power Meets Purpose...<br>Marvel Meets Mystery...<br>There, VAYRON Arrives.</h1>
    <p>The dawn of an empire.</p>
</div>
</body>
</html>

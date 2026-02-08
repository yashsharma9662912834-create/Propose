# Propose
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Happy Propose Day</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #fbeaea;
            text-align: center;
            padding-top: 80px;
        }
        h1 {
            color: #b30000;
        }
        button {
            padding: 10px 20px;
            font-size: 16px;
            background-color: #ff4d4d;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
        }
        button:hover {
            background-color: #cc0000;
        }
        #message {
            margin-top: 30px;
            font-size: 18px;
            color: #333;
            display: none;
        }
    </style>
</head>
<body>

    <h1>🌹 Happy Propose Day 🌹</h1>

    <button onclick="showMessage()">Click Here</button>

    <div id="message">
        <p>
            I truly value our connection and respect you deeply.  
            Would you like to take a step forward together,  
            with trust, understanding, and honesty?
        </p>
    </div>

    <script>
        function showMessage() {
            document.getElementById("message").style.display = "block";
        }
    </script>

</body>
</html>

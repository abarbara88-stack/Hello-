# Hello-
<!DOCTYPE html>
<html lang="el">
<head>
    <meta charset="UTF-8">
    <title>Χαιρετισμοί με ήχο</title>
    <style>
        body { font-family: Arial, sans-serif; padding: 20px; }
        ul { list-style: none; padding: 0; }
        li { 
            margin: 15px 0; 
            font-size: 1.5em; 
            padding: 10px; 
            border: 1px solid #ccc; 
            border-radius: 8px; 
            cursor: pointer; 
            transition: background 0.2s; 
        }
        li:hover { background: #f0f0f0; }
    </style>
</head>
<body>
    <h1>Χαιρετισμοί</h1>
    <ul>
        <li onclick="document.getElementById('audio-en').play()">Αγγλικά: Hello
            <audio id="audio-en" src="hello.mp3"></audio>
        </li>
        <li onclick="document.getElementById('audio-it').play()">Ιταλικά: Ciao
            <audio id="audio-it" src="ciao.mp3"></audio>
        </li>
        <li onclick="document.getElementById('audio-es').play()">Ισπανικά: Hola
            <audio id="audio-es" src="hola.mp3"></audio>
        </li>
        <li onclick="document.getElementById('audio-sv').play()">Σουηδικά: Hej
            <audio id="audio-sv" src="hej.mp3"></audio>
        </li>
        <li onclick="document.getElementById('audio-bg').play()">Βουλγαρικά: Здравей
            <audio id="audio-bg" src="zdravei.mp3"></audio>
        </li>
        <li onclick="document.getElementById('audio-ar').play()">Αραβικά: مرحبا
            <audio id="audio-ar" src="marhaba.mp3"></audio>
        </li>
    </ul>
</body>
</html>

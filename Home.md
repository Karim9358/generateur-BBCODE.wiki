<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <title>Générateur de BBCode</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            text-align: center;
        }
        textarea {
            width: 90%;
            height: 150px;
            margin: 10px;
        }
        button {
            margin: 5px;
            padding: 10px;
            font-size: 16px;
        }
        pre {
            white-space: pre-wrap;
            background: #f4f4f4;
            padding: 10px;
            border: 1px solid #ccc;
            width: 90%;
            margin: 10px auto;
        }
    </style>
</head>
<body>
    <h2>Générateur de BBCode</h2>
    <textarea id="input" placeholder="Votre texte ici..."></textarea><br>
    <button onclick="addBBCode('[b]', '[/b]')">Gras</button>
    <button onclick="addBBCode('[i]', '[/i]')">Italique</button>
    <button onclick="addBBCode('[u]', '[/u]')">Souligné</button>
    <button onclick="addBBCode('[url=', '][/url]')">Lien</button>
    <button onclick="generateBBCode()">Afficher BBCode</button>
    <pre id="output"></pre>

    <script>
        function addBBCode(openTag, closeTag) {
            const textarea = document.getElementById("input");
            const start = textarea.selectionStart;
            const end = textarea.selectionEnd;
            const selectedText = textarea.value.substring(start, end);
            const newText = openTag + selectedText + closeTag;
            textarea.value = textarea.value.substring(0, start) + newText + textarea.value.substring(end);
        }

        function generateBBCode() {
            const input = document.getElementById("input").value;
            document.getElementById("output").textContent = input;
        }
    </script>
</body>
</html>

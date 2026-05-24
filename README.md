

<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>JARVIS</title>
  <style>
    body {
      background: black;
      color: #00ffcc;
      font-family: Arial;
      text-align: center;
      margin-top: 100px;
    }

    button {
      padding: 15px 25px;
      font-size: 18px;
      border: none;
      background: #00ffcc;
      color: black;
      border-radius: 10px;
    }

    #output {
      margin-top: 30px;
      font-size: 20px;
    }
  </style>
</head>

<body>

  <h1>🤖 JARVIS</h1>
  <button onclick="start()">Parler à JARVIS</button>

  <div id="output">En attente...</div>

<script>
const output = document.getElementById("output");

// reconnaissance vocale
const SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition;
const recognition = new SpeechRecognition();
recognition.lang = "fr-FR";

function start() {
  recognition.start();
  output.innerHTML = "🎤 J'écoute...";
}

recognition.onresult = function(event) {
  let text = event.results[0][0].transcript.toLowerCase();
  output.innerHTML = "Tu as dit : " + text;

  respond(text);
};

function respond(text) {
  let reply = "Je n'ai pas compris.";

  if (text.includes("bonjour")) reply = "Bonjour !";
  if (text.includes("ça va")) reply = "Je fonctionne parfaitement.";
  if (text.includes("heure")) reply = "Il est " + new Date().getHours() + " heures.";
  if (text.includes("ton nom")) reply = "Je suis JARVIS.";

  speak(reply);
}

function speak(text) {
  const speech = new SpeechSynthesisUtterance(text);
  speech.lang = "fr-FR";
  window.speechSynthesis.speak(speech);

  output.innerHTML = text;
}
</script>

</body>
</html>

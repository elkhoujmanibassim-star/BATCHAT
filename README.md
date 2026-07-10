<!DOCTYPE html>

<html lang="fr">
<head>
<meta charset="UTF-8">
<title>BATCHAT</title>

<style>
body {
    font-family: Arial;
    background: #f0f0f0;
}

.chat-container {
    width: 350px;
    margin: 50px auto;
    border-radius: 10px;
    background: white;
    box-shadow: 0 0 10px rgba(0,0,0,0.2);
    overflow: hidden;
}

.chat-box {
    height: 400px;
    padding: 10px;
    overflow-y: auto;
    border-bottom: 1px solid #ccc;
}

.message {
    margin: 5px 0;
    padding: 8px;
    border-radius: 5px;
}

.user {
    background: #d1e7ff;
    text-align: right;
}

.bot {
    background: #e2e2e2;
    text-align: left;
}

.input-area {
    display: flex;
}

input {
    flex: 1;
    padding: 10px;
    border: none;
    outline: none;
}

button {
    padding: 10px;
    border: none;
    background: #007bff;
    color: white;
    cursor: pointer;
}
</style>

</head>

<body>

<div class="chat-container">
    <div class="chat-box" id="chatBox"></div>

```
<div class="input-area">
    <input type="text" id="userInput" placeholder="Pose ta question...">
    <button id="sendBtn">Envoyer</button>
</div>
```

</div>

<script>
const input = document.getElementById("userInput");
const button = document.getElementById("sendBtn");

// Click bouton
button.addEventListener("click", sendMessage);

// Touche Entrée
input.addEventListener("keypress", function(e) {
    if (e.key === "Enter") {
        sendMessage();
    }
});

function sendMessage() {
    let message = input.value.trim();
    if (message === "") return;

    addMessage(message, "user");

    let response = botReply(message);
    setTimeout(() => addMessage(response, "bot"), 500);

    input.value = "";
}

function addMessage(text, sender) {
    let chatBox = document.getElementById("chatBox");
    let msg = document.createElement("div");
    msg.classList.add("message", sender);
    msg.textContent = text;

    chatBox.appendChild(msg);
    chatBox.scrollTop = chatBox.scrollHeight;
}

function botReply(message) {
    message = message.toLowerCase();

    if (message.includes("bonjour")) return "Bonjour 👋 ! Comment puis-je t'aider ?";
    if (message.includes("ça va")) return "Oui ça va très bien 😊 et toi ?";
    if (message.includes("nom")) return "Je suis un chatbot simple 🤖";
    if (message.includes("heure")) return new Date().toLocaleTimeString();
    if (message.includes("merci")) return "Avec plaisir ! 👍";
<!DOCTYPE html>

<html lang="fr">
<head>
<meta charset="UTF-8">
<title>Chatbot Simple</title>

<style>
body {
    font-family: Arial;
    background: #f0f0f0;
}

.chat-container {
    width: 350px;
    margin: 50px auto;
    border-radius: 10px;
    background: white;
    box-shadow: 0 0 10px rgba(0,0,0,0.2);
    overflow: hidden;
}

.chat-box {
    height: 400px;
    padding: 10px;
    overflow-y: auto;
    border-bottom: 1px solid #ccc;
}

.message {
    margin: 5px 0;
    padding: 8px;
    border-radius: 5px;
}

.user {
    background: #d1e7ff;
    text-align: right;
}

.bot {
    background: #e2e2e2;
    text-align: left;
}

.input-area {
    display: flex;
}

input {
    flex: 1;
    padding: 10px;
    border: none;
    outline: none;
}

button {
    padding: 10px;
    border: none;
    background: #007bff;
    color: white;
    cursor: pointer;
}
</style>

</head>

<body>

<div class="chat-container">
    <div class="chat-box" id="chatBox"></div>

```
<div class="input-area">
    <input type="text" id="userInput" placeholder="Pose ta question...">
    <button id="sendBtn">Envoyer</button>
</div>
```

</div>

<script>
const input = document.getElementById("userInput");
const button = document.getElementById("sendBtn");

// Click bouton
button.addEventListener("click", sendMessage);

// Touche Entrée
input.addEventListener("keypress", function(e) {
    if (e.key === "Enter") {
        sendMessage();
    }
});

function sendMessage() {
    let message = input.value.trim();
    if (message === "") return;

    addMessage(message, "user");

    let response = botReply(message);
    setTimeout(() => addMessage(response, "bot"), 500);

    input.value = "";
}

function addMessage(text, sender) {
    let chatBox = document.getElementById("chatBox");
    let msg = document.createElement("div");
    msg.classList.add("message", sender);
    msg.textContent = text;

    chatBox.appendChild(msg);
    chatBox.scrollTop = chatBox.scrollHeight;
}

function botReply(message) {
    message = message.toLowerCase();

    if (message.includes("bonjour")) return "Bonjour 👋 ! Comment puis-je t'aider ?";
    if (message.includes("ça va")) return "Oui ça va très bien 😊 et toi ?";
    if (message.includes("nom")) return "Je suis un chatbot simple 🤖";
    if (message.includes("heure")) return new Date().toLocaleTimeString();
    if (message.includes("merci")) return "Avec plaisir ! 👍";

    return "Je ne comprends pas encore cette question 😅";
}
</script>

</body>
</html>

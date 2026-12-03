# rocio-ai
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#101522">
<title>ROCÍO AI</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #101522;
  color: white;
  font-family: Arial, sans-serif;
}

header {
  background: #182238;
  padding: 22px;
  text-align: center;
  border-bottom: 2px solid #c69b52;
}

.logo {
  font-size: 34px;
  font-weight: bold;
  color: #e5bd75;
  letter-spacing: 3px;
}

.subtitle {
  color: #b7c1d3;
  font-size: 13px;
  margin-top: 6px;
}

.container {
  max-width: 600px;
  margin: auto;
  padding: 20px;
}

.status {
  text-align: center;
  color: #75d6a0;
  margin: 15px 0;
}

.welcome {
  text-align: center;
  padding: 25px 10px;
}

.avatar {
  width: 95px;
  height: 95px;
  margin: auto;
  border-radius: 50%;
  background: linear-gradient(135deg,#d9b36b,#77532c);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 40px;
  color: white;
  border: 3px solid #f1d49b;
}

h2 {
  color: #e5bd75;
}

.panel {
  background: #1b263b;
  border-radius: 15px;
  padding: 18px;
  margin: 15px 0;
}

.chat {
  min-height: 160px;
  max-height: 300px;
  overflow-y: auto;
}

.message {
  padding: 12px;
  margin: 9px 0;
  border-radius: 12px;
  line-height: 1.5;
  overflow-wrap: anywhere;
}

.rocío {
  background: #303e56;
}

.user {
  background: #66502e;
  text-align: right;
}

input {
  width: 100%;
  padding: 15px;
  border-radius: 10px;
  border: 1px solid #596780;
  background: #111a2b;
  color: white;
  font-size: 16px;
  margin-bottom: 10px;
}

button {
  border: none;
  padding: 13px;
  border-radius: 10px;
  font-size: 15px;
  font-weight: bold;
  cursor: pointer;
}

.primary {
  background: #d3a95f;
  color: #101522;
  width: 100%;
}

.secondary {
  background: #34445f;
  color: white;
  width: 100%;
  margin-top: 9px;
}

.buttons {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px;
}

footer {
  text-align: center;
  padding: 25px;
  color: #8491a8;
  font-size: 12px;
}
</style>
</head>

<body>

<header>
  <div class="logo">ROCÍO AI</div>
  <div class="subtitle">TU ASISTENTE PERSONAL INTELIGENTE</div>
</header>

<div class="container">

  <div class="status">
    ● ROCÍO está preparada
  </div>

  <div class="welcome">
    <div class="avatar">R</div>
    <h2>¡Hola! Soy ROCÍO</h2>
    <p>Estoy aquí para ayudarte y acompañarte.</p>
  </div>

  <div class="panel">
    <h3>💬 Habla conmigo</h3>

    <div class="chat" id="chat">
      <div class="message rocío">
        ¡Hola! Soy ROCÍO. ¿En qué puedo ayudarte hoy?
      </div>
    </div>

    <input
      id="mensaje"
      type="text"
      placeholder="Escribe tu mensaje..."
    >

    <button class="primary" onclick="enviar()">
      ENVIAR MENSAJE
    </button>

    <button class="secondary" onclick="hablar()">
      🎤 HABLAR CON ROCÍO
    </button>
  </div>

  <div class="panel">
    <h3>📱 WhatsApp</h3>
    <p>Accede directamente a WhatsApp.</p>
    <button class="primary" onclick="abrirWhatsApp()">
      ABRIR WHATSAPP
    </button>
  </div>

  <div class="panel">
    <h3>🔔 Asistente personal</h3>
    <p>Tu espacio personal para organizar tu día.</p>

    <button class="secondary" onclick="guardarNota()">
      GUARDAR UNA NOTA
    </button>

    <div id="notas"></div>
  </div>

</div>

<footer>
  ROCÍO AI · Tu asistente personal
  <br><br>
  Versión inicial 1.0
</footer>

<script>

function agregarMensaje(texto, tipo) {
  const chat = document.getElementById("chat");

  const mensaje = document.createElement("div");
  mensaje.className = "message " + tipo;
  mensaje.textContent = texto;

  chat.appendChild(mensaje);
  chat.scrollTop = chat.scrollHeight;
}

function enviar() {
  const campo = document.getElementById("mensaje");
  const texto = campo.value.trim();

  if (!texto) return;

  agregarMensaje(texto, "user");
  campo.value = "";

  const respuesta =
    "He recibido tu mensaje. Mi conexión con la inteligencia artificial todavía está pendiente de configurar.";

  agregarMensaje(respuesta, "rocío");
}

function hablar() {

  if (!("webkitSpeechRecognition" in window) &&
      !("SpeechRecognition" in window)) {
    alert("El reconocimiento de voz no está disponible en este navegador.");
    return;
  }

  const Recognition =
    window.SpeechRecognition ||
    window.webkitSpeechRecognition;

  const reconocimiento = new Recognition();

  reconocimiento.lang = "es-ES";
  reconocimiento.interimResults = false;

  reconocimiento.onresult = function(event) {
    document.getElementById("mensaje").value =
      event.results[0][0].transcript;

    enviar();
  };

  reconocimiento.onerror = function() {
    alert("No se ha podido reconocer la voz. Inténtalo de nuevo.");
  };

  reconocimiento.start();
}

function abrirWhatsApp() {
  window.open("https://wa.me/", "_blank");
}

function guardarNota() {
  const nota = prompt("¿Qué quieres recordar?");

  if (!nota || !nota.trim()) return;

  const notas = JSON.parse(
    localStorage.getItem("rocio_notas") || "[]"
  );

  notas.push(nota.trim());

  localStorage.setItem(
    "rocio_notas",
    JSON.stringify(notas)
  );

  mostrarNotas();
}

function mostrarNotas() {
  const notas = JSON.parse(
    localStorage.getItem("rocio_notas") || "[]"
  );

  const contenedor = document.getElementById("notas");
  contenedor.innerHTML = "";

  notas.forEach(function(nota) {
    const p = document.createElement("p");
    p.textContent = "📝 " + nota;
    contenedor.appendChild(p);
  });
}

mostrarNotas();

document.getElementById("mensaje")
  .addEventListener("keydown", function(event) {
    if (event.key === "Enter") enviar();
  });

</script>

</body>
</html>

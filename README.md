
// XTECZ HUB

// NAVIGATION
function show(id) {
  document.querySelectorAll("main section").forEach(s => {
    s.classList.remove("active");
  });
  document.getElementById(id).classList.add("active");
}

// 1000 GAMES
const games = Array.from({length: 1000}, (_, i) => ({
  name: `Game ${i + 1}`,
  url: `https://www.google.com/search?q=play+game+${i + 1}`
}));

function filterGames() {
  const query = document.getElementById("gameSearch").value.toLowerCase();
  const results = games.filter(g =>
    g.name.toLowerCase().includes(query)
  );

  document.getElementById("gameGrid").innerHTML =
    results.slice(0, 100).map(g => `
      <div class="card">
        <h3>${g.name}</h3>
        <a href="${g.url}" target="_blank">Play / Find</a>
      </div>
    `).join("");
}

//APPS
Websites and Apps = [
  ["YouTube", "https://youtube.com"],
  ["Google", "https://google.com"],
  ["Gmail", "https://gmail.com"],
  ["Spotify", "https://spotify.com"],
  ["Discord", "https://discord.com"],
  ["Canva", "https://canva.com"],
  ["Wikipedia", "https://wikipedia.org"],
  ["Scratch", "https://scratch.mit.edu"],
  ["Twitch", "https://twitch.tv"],
  ["Froggies Aracde","https://frogiesarcade.net"]
  ["Crazy Games","https://crazygames.com"]
  ["Cherri","https://cdn.jsdelivr.net/gh/cherriunblocked/svg@main/index.svg"]
  ["Echo","https://cdn.jsdelivr.net/gh/VoidNetworkOnTop/pecho@main/loader.svg"]
  ["Poki","https://poki.com"]
  ["Petezah","https://cdn.jsdelivr.net/gh/pinapple-petezah/homework/main.svg"]
  ["Axiom","https://cdn.jsdelivr.net/gh/Sloth648/caverned-spooky-wraith@main/axiom.svg"]
  ["Now.gg","https://now.gg"]
  ["Instagram","https://instagram.com"]
  ["Tiktok","https://tiktok.com"]
  ["Void Network","https://login.i-ready.com.bg.geek.nz"]
  
  
];

function loadApps() {
  document.getElementById("appGrid").innerHTML =
    apps.map(a => `
      <div class="card">
        <h3>${a[0]}</h3>
        <a href="${a[1]}" target="_blank">Open</a>
      </div>
    `).join("");
}

// AI MODELS
const aiModels = [
  ["ChatGPT", "https://chatgpt.com"],
  ["Gemini", "https://gemini.google.com"],
  ["Claude", "https://claude.ai"],
  ["DeepSeek", "https://chat.deepseek.com"],
  ["Copilot", "https://copilotstudio.microsoft.com"],
  ["Perplexity", "https://perplexity.ai"]
];

function loadAI() {
  document.getElementById("aiGrid").innerHTML =
    aiModels.map(a => `
      <div class="card">
        <h3>${a[0]}</h3>
        <a href="${a[1]}" target="_blank">Launch AI</a>
      </div>
    `).join("");
}

// SEARCH ENGINE
function searchWeb(query) {
  if (!query.trim()) return;
  window.open(
    "https://www.google.com/search?q=" +
    encodeURIComponent(query),
    "_blank"
  );
}

// PERSONAL ACCOUNT
function saveAccount(name) {
  localStorage.setItem("xteczUser", name);
}

function getAccount() {
  return localStorage.getItem("xteczUser") || "Guest";
}

// CHAT STORAGE
function sendMessage(message) {
  if (!message.trim()) return;

  const chats = JSON.parse(
    localStorage.getItem("xteczChats") || "[]"
  );

  chats.push({
    message,
    date: new Date().toLocaleString()
  });

  localStorage.setItem("xteczChats", JSON.stringify(chats));
}

function getChats() {
  return JSON.parse(
    localStorage.getItem("xteczChats") || "[]"
  );
}

// SETTINGS
function setTheme(theme) {
  document.body.dataset.theme = theme;
  localStorage.setItem("xteczTheme", theme);
}

function loadSettings() {
  setTheme(localStorage.getItem("xteczTheme") || "dark");
}

// STARTUP
document.addEventListener("DOMContentLoaded", () => {
  filterGames();
  loadApps();
  loadAI();
  loadSettings();
});

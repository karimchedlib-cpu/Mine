# Mine
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Free AI</title>
<style>
  * { box-sizing: border-box; }
  body { margin: 0; height: 100dvh; display: flex; flex-direction: column;
         background: #0f1117; color: #eee; font-family: system-ui, sans-serif; }
  header, form { display: flex; gap: 8px; padding: 10px; background: #171a23; }
  select, textarea, button { background: #232734; color: #eee; font: 16px system-ui;
         border: 1px solid #343a4b; border-radius: 10px; padding: 10px; }
  select, textarea { flex: 1; min-width: 0; }
  #chat { flex: 1; overflow-y: auto; padding: 12px; display: flex;
          flex-direction: column; gap: 10px; }
  .msg { max-width: 88%; padding: 10px 14px; border-radius: 14px;
         white-space: pre-wrap; overflow-wrap: anywhere; }
  .user { align-self: flex-end; background: #4f46e5; }
  .assistant { align-self: flex-start; background: #232734; }
</style>
</head>
<body>
<header>
  <select id="model"></select>
  <button id="key">🔑</button>
  <button id="clear">New</button>
</header>
<div id="chat"></div>
<form id="form">
  <textarea id="text" rows="2" placeholder="Ask anything..."></textarea>
  <button id="send">Send</button>
</form>
<script>
const $ = id => document.getElementById(id);
const API = "https://openrouter.ai/api/v1";
let history = [];

function askKey() {
  const k = prompt("Paste your OpenRouter key:");
  if (k) localStorage.setItem("key", k.trim());
}
if (!localStorage.getItem("key")) askKey();
$("key").onclick = askKey;
$("clear").onclick = () => { history = []; $("chat").replaceChildren(); };

// Load only the free models
fetch(API + "/models").then(r => r.json()).then(d => {
  const free = d.data.filter(m => m.id.endsWith(":free"));
  $("model").add(new Option("Auto (any free model)", "openrouter/free"));
  free.forEach(m => $("model").add(new Option(m.name, m.id)));
});

function bubble(role, text) {
  const div = document.createElement("div");
  div.className = "msg " + role;
  div.textContent = text;
  $("chat").append(div);
  div.scrollIntoView();
  return div;
}

$("form").onsubmit = async e => {
  e.preventDefault();
  const text = $("text").value.trim();
  if (!text || $("send").disabled || !$("model").value) return;
  $("text").value = "";
  $("send").disabled = true;
  bubble("user", text);
  history.push({ role: "user", content: text });
  const out = bubble("assistant", "Thinking...");

  try {
    const r = await fetch(API + "/chat/completions", {
      method: "POST",
      headers: {
        Authorization: "Bearer " + localStorage.getItem("key"),
        "Content-Type": "application/json"
      },
      body: JSON.stringify({ model: $("model").value, messages: history })
    });
    const d = await r.json();
    if (d.error) throw new Error(d.error.message);
    const answer = d.choices[0].message.content || "(empty reply)";
    out.textContent = answer;
    history.push({ role: "assistant", content: answer });
  } catch (err) {
    out.textContent = "Error: " + err.message + " (try another model)";
    history.pop();
  }
  $("send").disabled = false;
};
</script>
</body>
</html>

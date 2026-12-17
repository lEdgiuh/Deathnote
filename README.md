# Deathnote
Like the anime but fake

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090909">
<title>DeathNote</title>

<style>
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: #090909;
  color: #eee;
  font-family: Georgia, serif;
  min-height: 100vh;
}

.app {
  max-width: 430px;
  min-height: 100vh;
  margin: auto;
  padding: 28px 22px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.logo {
  margin-top: 45px;
  font-size: 39px;
  letter-spacing: 5px;
  font-weight: bold;
  text-shadow: 0 0 15px #777;
}

.subtitle {
  color: #777;
  font-size: 10px;
  letter-spacing: 4px;
  margin-top: 12px;
}

.book {
  margin-top: 65px;
  width: 100%;
  border: 1px solid #444;
  background: linear-gradient(145deg,#191919,#080808);
  padding: 30px 22px;
  box-shadow: 0 15px 40px #000;
  border-radius: 4px;
}

h2 {
  font-size: 23px;
  font-weight: normal;
  text-align: center;
}

.description {
  color: #888;
  font-size: 13px;
  text-align: center;
  line-height: 1.6;
}

input {
  width: 100%;
  padding: 16px;
  background: #111;
  color: white;
  border: 1px solid #444;
  margin-top: 20px;
  outline: none;
  font-family: inherit;
  font-size: 16px;
}

input:focus {
  border-color: #aaa;
}

button {
  width: 100%;
  padding: 16px;
  margin-top: 15px;
  background: #e5e5e5;
  color: #080808;
  border: none;
  font-weight: bold;
  letter-spacing: 2px;
  cursor: pointer;
  font-size: 12px;
}

button:active {
  transform: scale(.98);
}

.secondary {
  background: #202020;
  color: #ddd;
  border: 1px solid #444;
}

.options {
  display: grid;
  gap: 10px;
  margin-top: 20px;
}

.option {
  background: #171717;
  color: #ddd;
  border: 1px solid #444;
  padding: 16px;
  text-align: left;
  letter-spacing: 1px;
}

.option.selected {
  border-color: white;
  background: #303030;
}

.hidden {
  display: none;
}

.footer {
  margin-top: auto;
  padding-top: 55px;
  color: #555;
  font-size: 10px;
  letter-spacing: 2px;
  text-align: center;
}

.entry {
  border-bottom: 1px solid #333;
  padding: 14px 0;
  width: 100%;
  color: #bbb;
  font-size: 14px;
}
</style>
</head>

<body>
<div class="app">

  <div class="logo">DEATH NOTE</div>
  <div class="subtitle">THE DIGITAL NOTEBOOK</div>

  <div class="book" id="home">
    <h2>Welcome to the Notebook</h2>
    <p class="description">
      Every story begins with a name.
      Enter the fictional world of Death Note.
    </p>
    <button onclick="start()">OPEN NOTEBOOK</button>
    <button class="secondary" onclick="showHistory()">HISTORY</button>
  </div>

  <div class="book hidden" id="questions">
    <h2 id="question">Enter a name</h2>
    <p class="description" id="description">
      Choose a fictional character.
    </p>
    <div id="answer"></div>
    <button id="next" onclick="nextStep()">CONTINUE</button>
    <button class="secondary" onclick="goHome()">CANCEL</button>
  </div>

  <div class="book hidden" id="result">
    <h2>ENTRY COMPLETE</h2>
    <p class="description" id="finalText"></p>
    <button onclick="saveEntry()">SAVE ENTRY</button>
    <button class="secondary" onclick="goHome()">RETURN</button>
  </div>

  <div class="book hidden" id="history">
    <h2>Previous Entries</h2>
    <div id="historyList"></div>
    <button class="secondary" onclick="goHome()">BACK</button>
  </div>

  <div class="footer">
    DEATH NOTE · FICTIONAL SIMULATOR
  </div>

</div>

<script>
let step = 0;
let data = {
  name: "",
  scenario: "",
  ending: ""
};

const steps = [
  {
    title: "Enter a name",
    description: "Choose a fictional character.",
    type: "text",
    placeholder: "Character name..."
  },
  {
    title: "Choose a scenario",
    description: "Select a fictional story scenario.",
    type: "options",
    options: [
      "Mysterious disappearance",
      "Supernatural mystery",
      "Unexpected plot twist"
    ]
  },
  {
    title: "How does the story end?",
    description: "Choose a fictional ending.",
    type: "options",
    options: [
      "A mysterious final chapter",
      "An unexpected revelation",
      "An unknown fate"
    ]
  }
];

function hideAll() {
  ["home","questions","result","history"].forEach(id => {
    document.getElementById(id).classList.add("hidden");
  });
}

function goHome() {
  hideAll();
  document.getElementById("home").classList.remove("hidden");
}

function start() {
  step = 0;
  data = {name:"", scenario:"", ending:""};
  hideAll();
  document.getElementById("questions").classList.remove("hidden");
  renderStep();
}

function renderStep() {
  const current = steps[step];

  document.getElementById("question").textContent = current.title;
  document.getElementById("description").textContent = current.description;

  const answer = document.getElementById("answer");
  answer.innerHTML = "";

  if (current.type === "text") {
    const input = document.createElement("input");
    input.id = "userAnswer";
    input.placeholder = current.placeholder;
    input.maxLength = 40;
    input.autocomplete = "off";
    answer.appendChild(input);
  } else {
    current.options.forEach(option => {
      const button = document.createElement("button");
      button.className = "option";
      button.textContent = option;

      button.onclick = () => {
        answer.querySelectorAll(".option").forEach(el => {
          el.classList.remove("selected");
        });
        button.classList.add("selected");
        data[step === 1 ? "scenario" : "ending"] = option;
      };

      answer.appendChild(button);
    });
  }
}

function nextStep() {
  const current = steps[step];

  if (current.type === "text") {
    const value = document.getElementById("userAnswer").value.trim();

    if (!value) {
      alert("Please enter a fictional character name.");
      return;
    }

    data.name = value;
  } else {
    const key = step === 1 ? "scenario" : "ending";

    if (!data[key]) {
      alert("Please select an option.");
      return;
    }
  }

  step++;

  if (step < steps.length) {
    renderStep();
  } else {
    showResult();
  }
}

function showResult() {
  hideAll();
  document.getElementById("result").classList.remove("hidden");

  document.getElementById("finalText").textContent =
    "A fictional story has been created for " +
    data.name + ". Scenario: " + data.scenario +
    ". Ending: " + data.ending + ".";
}

function saveEntry() {
  let entries = JSON.parse(localStorage.getItem("deathnote") || "[]");
  entries.push(data);
  localStorage.setItem("deathnote", JSON.stringify(entries));
  alert("Entry saved.");
  goHome();
}

function showHistory() {
  hideAll();
  document.getElementById("history").classList.remove("hidden");

  const entries = JSON.parse(localStorage.getItem("deathnote") || "[]");
  const list = document.getElementById("historyList");

  list.innerHTML = "";

  if (!entries.length) {
    list.textContent = "No entries yet.";
    return;
  }

  entries.forEach(entry => {
    const div = document.createElement("div");
    div.className = "entry";
    div.textContent = entry.name + " — " + entry.scenario;
    list.appendChild(div);
  });
}
</script>
</body>
</html>

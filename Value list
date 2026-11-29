
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>HTD - Value List</title>
<style>
* { box-sizing:border-box; }
body {
  margin:0;
  background:#080808;
  color:white;
  font-family:Arial,sans-serif;
}
header {
  padding:25px 6%;
  display:flex;
  justify-content:space-between;
  align-items:center;
  border-bottom:1px solid #222;
}
h1 { font-size:27px; margin:0; }
button,input { font:inherit; }
button {
  background:#222;
  color:white;
  border:1px solid #444;
  padding:10px 17px;
  border-radius:7px;
  cursor:pointer;
}
main { max-width:1100px; margin:auto; padding:30px 18px; }
.search {
  width:100%;
  padding:14px;
  background:#151515;
  border:1px solid #333;
  border-radius:8px;
  color:white;
  margin-bottom:25px;
}
.units {
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(210px,1fr));
  gap:15px;
}
.card {
  background:#141414;
  border:1px solid #292929;
  border-radius:10px;
  padding:18px;
  transition:.2s;
}
.card:hover {
  border-color:#777;
  transform:translateY(-3px);
}
.name {
  font-size:19px;
  font-weight:bold;
  margin-bottom:15px;
}
.gem {
  color:#b9a7ff;
  margin-bottom:12px;
  font-weight:bold;
}
.cash {
  color:#75dba0;
  margin-bottom:8px;
  font-weight:bold;
  font-size:14px;
}
.empty {
  color:#888;
  text-align:center;
  grid-column:1/-1;
  padding:35px;
}
</style>
</head>
<body>

<header>
  <h1 id="title">HTD - VALUE LIST</h1>
  <button onclick="toggleLanguage()" id="language">한국어</button>
</header>

<main>
  <input class="search" id="search"
    placeholder="Search units..." oninput="renderUnits()">

  <section class="units" id="units"></section>
</main>

<script>

// =================================
// UNIT DATA
// =================================

const unitData = [
  {
    name: "Santa Upgraded Titan TVman",
    gems: 25550,

    // 한국 현거래 가격 (원)
    korea: 32000,

    // 미국 현거래 가격 (달러)
    usa: 24
  },

  {
    name: "Titan Speakerman 3.0",
    gems: 17000,
    korea: 25000,
    usa: 18
  },

  {
    name: "Upgraded Titan TVman",
    gems: 7000,
    korea: 10000,
    usa: 7
  }

  {
    name: "Upgraded Titan Cameraman",
    gems: 2000,
    korea: 3000,
    usa: 2
  }
  {
    name: "Upgraded Titan Speakerman",
    gems: 1500,
    korea: 2000,
    usa: 1.2
  }

];

// =================================
// LANGUAGE
// =================================

let language = "en";

function toggleLanguage() {

  language = language === "en" ? "ko" : "en";

  document.getElementById("title").textContent =
    language === "ko"
      ? "HTD - 가치표"
      : "HTD - VALUE LIST";

  document.getElementById("language").textContent =
    language === "ko" ? "English" : "한국어";

  document.getElementById("search").placeholder =
    language === "ko" ? "유닛 검색..." : "Search units...";

  renderUnits();
}

// =================================
// RENDER UNITS
// =================================

function renderUnits() {

  const container = document.getElementById("units");

  const search = document.getElementById("search")
    .value.toLowerCase();

  container.innerHTML = "";

  const filtered = unitData.filter(unit =>
    unit.name.toLowerCase().includes(search)
  );

  if (filtered.length === 0) {
    const empty = document.createElement("div");
    empty.className = "empty";
    empty.textContent =
      language === "ko" ? "유닛이 없습니다." : "No units found.";
    container.appendChild(empty);
    return;
  }

  filtered.forEach(unit => {

    const card = document.createElement("div");
    card.className = "card";

    const name = document.createElement("div");
    name.className = "name";
    name.textContent = unit.name;

    const gem = document.createElement("div");
    gem.className = "gem";
    gem.textContent =
      "💎: " + unit.gems.toLocaleString();

    const korea = document.createElement("div");
    korea.className = "cash";
    korea.textContent =
      "🇰🇷 " +
      (language === "ko" ? "한국 현거 가치: " : "Korea Value: ") +
      "₩" + unit.korea.toLocaleString();

    const usa = document.createElement("div");
    usa.className = "cash";
    usa.textContent =
      "🇺🇸 " +
      (language === "ko" ? "미국 현거 가치: " : "USA Value: ") +
      "$" + unit.usa.toLocaleString();

    card.append(name, gem, korea, usa);
    container.appendChild(card);

  });
}

renderUnits();

</script>
</body>
</html>

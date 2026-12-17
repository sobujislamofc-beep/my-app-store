<!DOCTYPE html>
<html lang="bn">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ফ্রি অ্যাপ স্টোর</title>
  <style>
    :root {
      --bg: #0b1120;
      --card: #1e293b;
      --accent: #2563eb;
      --text: #f8fafc;
      --muted: #94a3b8;
      --border: #334155;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body { background: var(--bg); color: var(--text); padding-bottom: 76px; }

    header {
      position: sticky; top: 0; z-index: 20;
      background: rgba(11, 17, 32, 0.92); backdrop-filter: blur(10px);
      padding: 12px 16px; border-bottom: 1px solid var(--border);
    }
    .search-box {
      display: flex; align-items: center; gap: 10px;
      background: var(--card); border: 1px solid var(--border);
      border-radius: 12px; padding: 10px 14px;
    }
    .search-box input {
      width: 100%; background: transparent; border: none; outline: none;
      color: var(--text); font-size: 15px;
    }

    .container { max-width: 640px; margin: 0 auto; padding: 16px; }
    .cats { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 12px; margin-bottom: 8px; }
    .cat-btn {
      background: var(--card); color: var(--muted); border: 1px solid var(--border);
      padding: 7px 14px; border-radius: 999px; font-size: 13px; white-space: nowrap; cursor: pointer;
    }
    .cat-btn.active { background: var(--accent); color: #fff; border-color: var(--accent); }

    .app-card {
      display: flex; align-items: center; gap: 14px;
      background: var(--card); border: 1px solid var(--border);
      padding: 14px; border-radius: 16px; margin-bottom: 12px;
    }
    .app-icon {
      width: 56px; height: 56px; border-radius: 14px;
      background: #0f172a; object-fit: cover; flex-shrink: 0;
    }
    .app-info { flex: 1; min-width: 0; }
    .app-title { font-size: 16px; font-weight: 600; }
    .app-sub { font-size: 12px; color: var(--muted); margin-top: 4px; }
    .dl-btn {
      background: var(--accent); color: #fff; text-decoration: none;
      padding: 9px 14px; border-radius: 10px; font-size: 13px; font-weight: 600;
      flex-shrink: 0;
    }

    .empty { text-align: center; color: var(--muted); padding: 40px 16px; font-size: 14px; }

    nav.bottom-nav {
      position: fixed; bottom: 0; left: 0; right: 0; height: 62px;
      background: var(--card); border-top: 1px solid var(--border);
      display: flex; justify-content: space-around; align-items: center;
    }
    .nav-btn {
      background: none; border: none; color: var(--muted);
      font-size: 12px; display: flex; flex-direction: column; align-items: center; gap: 3px; cursor: pointer;
    }
    .nav-btn.active { color: #60a5fa; font-weight: 600; }
  </style>
</head>
<body>
  <header>
    <div class="search-box">
      <span>🔍</span>
      <input id="searchInput" type="text" placeholder="অ্যাপ খুঁজুন..." oninput="render()" />
    </div>
  </header>

  <main class="container">
    <div class="cats" id="catBar"></div>
    <div id="appList"></div>
  </main>

  <nav class="bottom-nav">
    <button class="nav-btn active" id="tabAll" onclick="setMode('all')">
      <span>📱</span>
      <span>সব অ্যাপ</span>
    </button>
    <button class="nav-btn" id="tabSaved" onclick="setMode('saved')">
      <span>🔖</span>
      <span>সেভড</span>
    </button>
  </nav>

  <script>
    // এখানে আপনার অ্যাপের লিস্ট যোগ করুন (সব তথ্য আপনার নিজের)
    const APPS = [
      // উদাহরণ হিসেবে নিচের অবজেক্টের মতো করে নিজের অ্যাপ যোগ করবেন:
      // {
      //   id: "app-1",
      //   name: "অ্যাপের নাম",
      //   category: "টুলস",
      //   version: "v1.0",
      //   size: "12 MB",
      //   icon: "https://example.com/icon.png",
      //   url: "https://github.com/username/repo/releases/download/v1.0/app.apk"
      // }
    ];

    const CATEGORIES = ["সব", "গেম", "টুলস", "মিডিয়া"];
    let selectedCat = "সব";
    let mode = "all";
    let savedIds = JSON.parse(localStorage.getItem("saved_apps") || "[]");

    function renderCats() {
      const bar = document.getElementById("catBar");
      bar.innerHTML = CATEGORIES.map(c =>
        `<button class="cat-btn ${c === selectedCat ? "active" : ""}" onclick="selectCat('${c}')">${c}</button>`
      ).join("");
    }

    function selectCat(c) {
      selectedCat = c;
      renderCats();
      render();
    }

    function setMode(m) {
      mode = m;
      document.getElementById("tabAll").classList.toggle("active", m === "all");
      document.getElementById("tabSaved").classList.toggle("active", m === "saved");
      render();
    }

    function toggleSave(id) {
      if (savedIds.includes(id)) {
        savedIds = savedIds.filter(x => x !== id);
      } else {
        savedIds.push(id);
      }
      localStorage.setItem("saved_apps", JSON.stringify(savedIds));
      render();
    }

    function render() {
      const q = document.getElementById("searchInput").value.trim().toLowerCase();
      const list = document.getElementById("appList");

      const filtered = APPS.filter(app => {
        const matchCat = selectedCat === "সব" || app.category === selectedCat;
        const matchSearch = !q || app.name.toLowerCase().includes(q) || (app.category || "").toLowerCase().includes(q);
        const matchMode = mode === "all" || savedIds.includes(app.id);
        return matchCat && matchSearch && matchMode;
      });

      if (!filtered.length) {
        list.innerHTML = `<div class="empty">${APPS.length === 0 ? "এখনো কোনো অ্যাপ যোগ করা হয়নি। কোডের APPS লিস্টে আপনার প্রথম অ্যাপ যোগ করুন।" : "কোনো অ্যাপ পাওয়া যায়নি।"}</div>`;
        return;
      }

      list.innerHTML = filtered.map(app => {
        const isSaved = savedIds.includes(app.id);
        return `
          <div class="app-card">
            <img class="app-icon" src="${app.icon || ""}" alt="${app.name}" onerror="this.style.display='none'" />
            <div class="app-info">
              <div class="app-title">${app.name}</div>
              <div class="app-sub">${app.category || "অ্যাপ"} • ${app.version || "v1.0"} • ${app.size || ""}</div>
            </div>
            <button onclick="toggleSave('${app.id}')" style="background:none;border:none;color:#94a3b8;font-size:18px;cursor:pointer;padding:6px;" title="সেভ করুন">${isSaved ? "🔖" : "📑"}</button>
            <a class="dl-btn" href="${app.url}" target="_blank" rel="noopener">ডাউনলোড</a>
          </div>
        `;
      }).join("");
    }

    renderCats();
    render();
  </script>
</body>
</html>
# my-app-store
# mouny-kompas-6.github.io
Інтэрактыўны дыдактычны канструктар па беларускай мове для 6 класа: чатыры навучальныя модулі па марфалогіі (назоўнік, прыметнік, лічэбнік, займеннік) з кароткай тэорыяй, практыкаваннямі, тэстамі і хуткім пошукам па правілах.
<!DOCTYPE html>
<html lang="be">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Моўны компас — дыдактычны канструктар (6 клас)</title>
  <style>
    :root {
      --bg: #f6f8f7;
      --surface: #ffffff;
      --text: #1e2923;
      --muted: #4b5d53;
      --accent: #1f6f54;
      --accent-soft: #e6f2ed;
      --border: #d5e0da;
      --ok: #1b6b3a;
      --ok-bg: #e7f6ec;
      --err: #9c2b23;
      --err-bg: #fcebe9;
      --base-size: 16px;
    }

    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      font-family: Arial, "Segoe UI", sans-serif;
      font-size: var(--base-size);
      line-height: 1.6;
      background: var(--bg);
      color: var(--text);
    }

    header {
      background: var(--surface);
      border-bottom: 1px solid var(--border);
      padding: 18px 20px;
    }

    .container {
      max-width: 980px;
      margin: 0 auto;
    }

    .header-top {
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    h1 {
      margin: 0;
      font-size: 1.45em;
      color: var(--accent);
    }

    .subtitle {
      margin: 4px 0 0;
      color: var(--muted);
      font-size: 0.94em;
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .btn {
      font: inherit;
      padding: 7px 12px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
    }

    .btn:hover,
    .btn:focus-visible {
      border-color: var(--accent);
      background: var(--accent-soft);
      outline: none;
    }

    .btn-primary {
      background: var(--accent);
      color: #ffffff;
      border-color: var(--accent);
    }

    .btn-primary:hover,
    .btn-primary:focus-visible {
      background: #175741;
      color: #ffffff;
    }

    .toolbar {
      margin-top: 14px;
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
    }

    .search-box {
      flex: 1 1 260px;
      display: flex;
      gap: 8px;
    }

    .search-box input {
      width: 100%;
      font: inherit;
      padding: 8px 12px;
      border: 1px solid var(--border);
      border-radius: 6px;
      background: var(--surface);
      color: var(--text);
    }

    nav.modules {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin: 18px 0;
    }

    .tab-btn {
      font: inherit;
      font-weight: 700;
      padding: 9px 14px;
      border-radius: 6px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      cursor: pointer;
    }

    .tab-btn[aria-selected="true"] {
      background: var(--accent);
      color: #ffffff;
      border-color: var(--accent);
    }

    main {
      padding: 0 20px 36px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 18px 20px;
      margin-bottom: 16px;
    }

    .card h2 {
      margin: 0 0 8px;
      font-size: 1.2em;
      color: var(--accent);
    }

    .card h3 {
      margin: 14px 0 6px;
      font-size: 1.03em;
      color: var(--text);
    }

    .badge {
      display: inline-block;
      background: var(--accent-soft);
      color: var(--accent);
      font-weight: 700;
      font-size: 0.85em;
      padding: 3px 9px;
      border-radius: 999px;
      margin-bottom: 8px;
    }

    ul {
      margin: 6px 0 10px;
      padding-left: 20px;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      margin: 10px 0;
      font-size: 0.94em;
    }

    th,
    td {
      border: 1px solid var(--border);
      padding: 8px 10px;
      text-align: left;
    }

    th {
      background: var(--accent-soft);
    }

    .quiz-item {
      border-top: 1px solid var(--border);
      padding-top: 12px;
      margin-top: 12px;
    }

    .options {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 8px;
    }

    .feedback {
      margin-top: 8px;
      padding: 8px 10px;
      border-radius: 6px;
      font-size: 0.94em;
      display: none;
    }

    .feedback.ok {
      display: block;
      background: var(--ok-bg);
      color: var(--ok);
    }

    .feedback.err {
      display: block;
      background: var(--err-bg);
      color: var(--err);
    }

    .search-results {
      background: var(--surface);
      border: 1px solid var(--accent);
      border-radius: 8px;
      padding: 14px 18px;
      margin-bottom: 16px;
      display: none;
    }

    .search-hit {
      padding: 8px 0;
      border-bottom: 1px solid var(--border);
    }

    .search-hit:last-child {
      border-bottom: none;
    }

    footer {
      text-align: center;
      color: var(--muted);
      font-size: 0.88em;
      padding: 16px 20px 28px;
    }
  </style>
</head>
<body>
  <header>
    <div class="container">
      <div class="header-top">
        <div>
          <h1>Моўны компас</h1>
          <p class="subtitle">Інтэрактыўны дыдактычны канструктар па беларускай мове для 6 класа: чатыры навучальныя модулі па марфалогіі (назоўнік, прыметнік, лічэбнік, займеннік) з кароткай тэорыяй, практыкаваннямі, тэстамі і хуткім пошукам па правілах.</p>
        </div>
        <div class="controls" aria-label="Налады шрыфту">
          <button class="btn" type="button" onclick="setFontSize(15)">А−</button>
          <button class="btn" type="button" onclick="setFontSize(16)">А</button>
          <button class="btn" type="button" onclick="setFontSize(19)">А+</button>
          <button class="btn" type="button" id="teacherToggle" onclick="toggleTeacher()">Настаўніку</button>
        </div>
      </div>

      <div class="toolbar">
        <div class="search-box">
          <input
            type="search"
            id="searchInput"
            placeholder="Пошук па правілах, тэрмінах і прыкладах (напрыклад: родны склон, лічэбнік)..."
            aria-label="Пошук па матэрыялах канструктара"
            oninput="runSearch()"
          />
          <button class="btn" type="button" onclick="clearSearch()">Ачысціць</button>
        </div>
      </div>
    </div>
  </header>

  <main class="container">
    <section id="teacherPanel" class="card" hidden>
      <span class="badge">Метадычная памятка</span>
      <h2>Рэкамендацыі настаўніку</h2>
      <ul>
        <li><strong>Рэжым працы:</strong> кожны модуль разлічаны на 15–20 хвілін бесперапыннай працы вучня за экранам у адпаведнасці з санітарна-гігіенічнымі патрабаваннямі.</li>
        <li><strong>Аўтаномнасць:</strong> файл працуе без падключэння да інтэрнэту і без старонніх сэрвісаў — дастаткова адкрыць яго ў любым браўзеры.</li>
        <li><strong>Выкарыстанне на ўроку:</strong> блок тэорыі падыходзіць для актуалізацыі ведаў, інтэрактыўная практыка — для замацавання, выніковы тэст — для бягучага кантролю.</li>
      </ul>
    </section>

    <section id="searchResults" class="search-results" aria-live="polite"></section>

    <nav class="modules" role="tablist" aria-label="Навучальныя модулі" id="moduleTabs"></nav>

    <section id="moduleView" aria-live="polite"></section>
  </main>

  <footer>
    Электронны сродак навучання «Моўны компас» · Беларуская мова, 6 клас
  </footer>

  <script>
    const MODULES = [
      {
        id: "nazounik",
        shortTitle: "1. Назоўнік",
        topic: "Модуль 1. Назоўнік: род, скланенне і канчаткі роднага склону",
        time: "Рэкамендаваны час працы: да 15 хвілін",
        goal: "Сфарміраваць уменне вызначаць скланенне назоўнікаў і правільна выбіраць канчаткі -а/-я і -у/-ю ў родным склоне адзіночнага ліку.",
        tasks: [
          "Паўтарыць размеркаванне назоўнікаў па трох скланеннях і рознаскланяльныя назоўнікі.",
          "Засвоіць сэнсавае адрозненне канчаткаў -а/-я і -у/-ю ў назоўнікаў мужчынскага роду II скланення.",
          "Адпрацаваць правапіс канчаткаў на лексічным матэрыяле па гісторыі і геаграфіі Беларусі."
        ],
        outcomes: [
          "Вучань беспамылкова вызначае род і скланенне назоўніка.",
          "Абгрунтоўвае выбар канчатка ў родным склоне паводле значэння слова.",
          "Знаходзіць і выпраўляе тыповыя памылкі ў склонавых формах."
        ],
        theoryHtml: `
          <p>У родным склоне адзіночнага ліку назоўнікі мужчынскага роду II скланення маюць канчаткі <strong>-а/-я</strong> або <strong>-у/-ю</strong> ў залежнасці ад значэння:</p>
          <table>
            <thead>
              <tr><th>Канчатак</th><th>Групы слоў</th><th>Прыклады</th></tr>
            </thead>
            <tbody>
              <tr>
                <td><strong>-а / -я</strong></td>
                <td>Асобы, жывёлы, канкрэтныя прадметы, меры, гарады</td>
                <td><em>вучня, зубра, стала, метра, Гомеля</em></td>
              </tr>
              <tr>
                <td><strong>-у / -ю</strong></td>
                <td>Рэчывы, з’явы прыроды, зборныя і абстрактныя паняцці, рэкі</td>
                <td><em>цукру, дажджу, лесу, часу, Сожа</em></td>
              </tr>
            </tbody>
          </table>
        `,
        extra: "Міжпрадметная сувязь (геаграфія Беларусі): параўнайце формы назваў горада (да Гомеля, да Мінска) і ракі (бераг Сожа, даліна Нёмана). Культура маўлення: правільна казаць «боль у спіне» (м. р.), «высокі насып» (м. р.).",
        practice: [
          {
            prompt: "Выберыце правільны канчатак: «шклянка гарачага ча...»",
            options: ["-ю", "-я"],
            answer: 0,
            explain: "«Чай» — назва рэчыва (напою), таму ў родным склоне пішацца канчатак -ю: чаю."
          },
          {
            prompt: "Выберыце правільны канчатак: «вуліцы роднага Гомел...»",
            options: ["-ю", "-я"],
            answer: 1,

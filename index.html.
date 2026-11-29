
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FIRDAVS AI</title>

<script src="https://telegram.org/js/telegram-web-app.js"></script>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 20px 16px 100px;
    background: #050b1b;
    color: white;
    font-family: Arial, sans-serif;
}

button {
    font: inherit;
    color: inherit;
    cursor: pointer;
}

.header {
    display: flex;
    align-items: center;
    justify-content: space-between;
    margin-bottom: 25px;
}

.brand {
    display: flex;
    align-items: center;
    gap: 12px;
}

.logo {
    width: 52px;
    height: 52px;
    display: grid;
    place-items: center;
    border: 2px solid #08baff;
    border-radius: 50%;
    color: #08caff;
    font-size: 27px;
    font-weight: bold;
    box-shadow: 0 0 18px #007bff;
}

.brand h2 {
    margin: 0;
    font-size: 19px;
}

.brand p {
    margin: 5px 0 0;
    color: #9eb8df;
    font-size: 11px;
}

.language {
    background: #101e3d;
    border: 1px solid #087fff;
    border-radius: 25px;
    padding: 10px 13px;
    font-size: 12px;
}

.hero {
    padding: 25px 20px;
    border: 1px solid #087fff;
    border-radius: 24px;
    background: linear-gradient(135deg, #102b61, #07132e 70%);
    box-shadow: 0 0 20px #003c9c55;
    margin-bottom: 22px;
}

.hero h1 {
    font-size: 27px;
    margin: 0 0 10px;
}

.hero h1 span {
    color: #00c9ff;
}

.hero p {
    color: #b5c9ec;
    line-height: 1.5;
    margin: 0;
}

.hero-icon {
    text-align: right;
    font-size: 65px;
    margin-top: -5px;
}

.section-title {
    font-size: 18px;
    margin: 25px 0 13px;
}

.menu {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 13px;
}

.menu-card {
    min-height: 125px;
    padding: 17px 13px;
    border-radius: 20px;
    border: 1px solid #086cff;
    background: linear-gradient(145deg, #10295b, #09142e);
    box-shadow: 0 0 13px #0055bb33;
    text-align: left;
    transition: 0.2s;
}

.menu-card:active {
    transform: scale(0.97);
}

.menu-icon {
    font-size: 34px;
    margin-bottom: 10px;
}

.menu-card h3 {
    margin: 0 0 6px;
    font-size: 16px;
}

.menu-card p {
    color: #a8bddf;
    font-size: 11px;
    margin: 0;
    line-height: 1.4;
}

.stats {
    margin-top: 24px;
    padding: 18px 12px;
    border: 1px solid #00aaff;
    border-radius: 22px;
    background: linear-gradient(135deg, #102b60, #07142d);
}

.stats h2 {
    margin: 0 0 20px;
    font-size: 19px;
}

.stats-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    text-align: center;
}

.stat {
    padding: 0 4px;
    border-right: 1px solid #31538d;
}

.stat:last-child {
    border: none;
}

.stat-icon {
    font-size: 26px;
}

.stat strong {
    display: block;
    font-size: 20px;
    margin: 8px 0;
    color: #26c7ff;
}

.stat small {
    color: #a9bee3;
    font-size: 11px;
}

.shop {
    margin-top: 20px;
    padding: 17px;
    border-radius: 20px;
    border: 1px solid #8258ff;
    background: linear-gradient(120deg, #231c58, #101b3c);
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.shop h3 {
    margin: 0 0 7px;
}

.shop p {
    margin: 0;
    color: #b6bce7;
    font-size: 12px;
}

.shop-icon {
    font-size: 38px;
}

.bottom-nav {
    position: fixed;
    bottom: 0;
    left: 0;
    width: 100%;
    display: flex;
    justify-content: space-around;
    padding: 12px 5px 18px;
    background: #0b1732;
    border-top: 1px solid #087fff;
    box-shadow: 0 -5px 20px #006aff22;
}

.nav-item {
    border: none;
    background: transparent;
    color: #8da8d7;
    font-size: 11px;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 5px;
}

.nav-item span {
    font-size: 22px;
}

.nav-item.active {
    color: #20caff;
}

.footer {
    text-align: center;
    color: #718cb9;
    font-size: 11px;
    margin-top: 24px;
}

.toast {
    position: fixed;
    bottom: 90px;
    left: 50%;
    transform: translateX(-50%);
    background: #16366b;
    border: 1px solid #12baff;
    padding: 12px 18px;
    border-radius: 15px;
    font-size: 13px;
    display: none;
    z-index: 10;
    text-align: center;
    width: max-content;
    max-width: 90%;
}
</style>
</head>

<body>

<header class="header">
    <div class="brand">
        <div class="logo">F</div>
        <div>
            <h2>FIRDAVS <span style="color:#16caff">AI</span></h2>
            <p data-i18n="subtitle">Sizning shaxsiy AI yordamchingiz</p>
        </div>
    </div>

    <button class="language" onclick="changeLanguage()" id="language">
        🇷🇺 RU ▾
    </button>
</header>

<section class="hero">
    <h1>FIRDAVS <span>AI</span></h1>
    <p id="welcome">Добро пожаловать!</p>
    <div class="hero-icon">🤖</div>
    <p data-i18n="heroText">Новые возможности ждут тебя!</p>
</section>

<h2 class="section-title" data-i18n="sections">Разделы приложения</h2>

<section class="menu">

    <button class="menu-card" onclick="openSection('chat')">
        <div class="menu-icon">🤖</div>
        <h3 data-i18n="chat">AI-Chat</h3>
        <p data-i18n="chatText">Общайся с искусственным интеллектом</p>
    </button>

    <button class="menu-card" onclick="openSection('games')">
        <div class="menu-icon">🎮</div>
        <h3 data-i18n="games">Игры</h3>
        <p data-i18n="gamesText">Играй и получай медали</p>
    </button>

    <button class="menu-card" onclick="openSection('music')">
        <div class="menu-icon">🎵</div>
        <h3 data-i18n="music">Музыка</h3>
        <p data-i18n="musicText">Твоя сохранённая музыка</p>
    </button>

    <button class="menu-card" onclick="openSection('gallery')">
        <div class="menu-icon">🖼️</div>
        <h3 data-i18n="gallery">Галерея</h3>
        <p data-i18n="galleryText">Твои фото и видео</p>
    </button>

</section>

<section class="stats">
    <h2>📊 <span data-i18n="statistics">Статистика</span></h2>

    <div class="stats-grid">

        <div class="stat">
            <div class="stat-icon">🕒</div>
            <strong>0h</strong>
            <small data-i18n="time">Время</small>
        </div>

        <div class="stat">
            <div class="stat-icon">🏅</div>
            <strong>0</strong>
            <small data-i18n="medals">Медали</small>
        </div>

        <div class="stat">
            <div class="stat-icon">💰</div>
            <strong>0</strong>
            <small data-i18n="balance">Баланс</small>
        </div>

    </div>
</section>

<button class="shop" onclick="openSection('shop')" style="width:100%;text-align:left;color:white">
    <div>
        <h3 data-i18n="shop">Магазин оформления</h3>
        <p data-i18n="shopText">Скины, рамки и фоны профиля</p>
    </div>
    <div class="shop-icon">🎨</div>
</button>

<div class="footer">
    FIRDAVS AI — Smart. Fast. Useful.
</div>

<nav class="bottom-nav">
    <button class="nav-item active" onclick="openSection('home')">
        <span>🏠</span>
        <label data-i18n="home">Главная</label>
    </button>

    <button class="nav-item" onclick="openSection('statistics')">
        <span>📊</span>
        <label data-i18n="statistics">Статистика</label>
    </button>

    <button class="nav-item" onclick="openSection('games')">
        <span>🎮</span>
        <label data-i18n="games">Игры</label>
    </button>

    <button class="nav-item" onclick="openSection('profile')">
        <span>👤</span>
        <label data-i18n="profile">Профиль</label>
    </button>
</nav>

<div class="toast" id="toast"></div>

<script>
const tg = window.Telegram?.WebApp;

if (tg) {
    tg.ready();
    tg.expand();

    const firstName = tg.initDataUnsafe?.user?.first_name;

    if (firstName) {
        document.getElementById("welcome").textContent =
            `Добро пожаловать, ${firstName}!`;
    }
}

let currentLanguage = "ru";

const translations = {
    ru: {
        subtitle: "Твой личный AI-помощник",
        heroText: "Новые возможности ждут тебя!",
        sections: "Разделы приложения",
        chat: "AI-Chat",
        chatText: "Общайся с искусственным интеллектом",
        games: "Игры",
        gamesText: "Играй и получай медали",
        music: "Музыка",
        musicText: "Твоя сохранённая музыка",
        gallery: "Галерея",
        galleryText: "Твои фото и видео",
        statistics: "Статистика",
        time: "Время",
        medals: "Медали",
        balance: "Баланс",
        shop: "Магазин оформления",
        shopText: "Скины, рамки и фоны профиля",
        home: "Главная",
        profile: "Профиль",
        welcome: "Добро пожаловать!",
        soon: "Этот раздел скоро откроется!"
    },
    uz: {
        subtitle: "Sizning shaxsiy AI yordamchingiz",
        heroText: "Yangi imkoniyatlar sizni kutmoqda!",
        sections: "Ilova bo‘limlari",
        chat: "AI-Chat",
        chatText: "Sun’iy intellekt bilan suhbatlashing",
        games: "O‘yinlar",
        gamesText: "O‘ynang va medallar oling",
        music: "Musiqa",
        musicText: "Saqlangan musiqalaringiz",
        gallery: "Galereya",
        galleryText: "Rasm va videolaringiz",
        statistics: "Statistika",
        time: "Vaqt",
        medals: "Medallar",
        balance: "Balans",
        shop: "Dizayn do‘koni",
        shopText: "Profil uchun skinlar, ramkalar va fonlar",
        home: "Bosh sahifa",
        profile: "Profil",
        welcome: "Xush kelibsiz!",
        soon: "Bu bo‘lim tez orada ochiladi!"
    }
};

function changeLanguage() {
    currentLanguage = currentLanguage === "ru" ? "uz" : "ru";

    document.getElementById("language").textContent =
        currentLanguage === "ru" ? "🇷🇺 RU ▾" : "🇺🇿 UZ ▾";

    document.querySelectorAll("[data-i18n]").forEach(element => {
        const key = element.dataset.i18n;
        element.textContent = translations[currentLanguage][key];
    });

    if (tg?.initDataUnsafe?.user?.first_name) {
        const name = tg.initDataUnsafe.user.first_name;
        document.getElementById("welcome").textContent =
            currentLanguage === "ru"
            ? `Добро пожаловать, ${name}!`
            : `Xush kelibsiz, ${name}!`;
    } else {
        document.getElementById("welcome").textContent =
            translations[currentLanguage].welcome;
    }
}

function openSection(section) {
    if (section === "home") {
        showMessage(currentLanguage === "ru"
            ? "Вы на главной странице!"
            : "Bosh sahifadasiz!");
        return;
    }

    showMessage(translations[currentLanguage].soon);
}
 
function showMessage(message) {
    const toast = document.getElementById("toast");
    toast.textContent = message;
    toast.style.display = "block";

    setTimeout(() => {
        toast.style.display = "none";
    }, 2200);
}

// Автоматический язык Telegram
if (tg?.initDataUnsafe?.user?.language_code) {
    const telegramLanguage =
        tg.initDataUnsafe.user.language_code.toLowerCase();

    if (telegramLanguage.startsWith("uz")) {
        changeLanguage();
    }
}
</script>

</body>
</html>

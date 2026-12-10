<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>СвечиФеи — свечи ручной работы с душой</title>
    <link href="https://fonts.googleapis.com/css2?family=Quicksand:wght@400;500;600;700&family=Caveat:wght@500;700&display=swap" rel="stylesheet">
    <style>
        :root {
            --bg: #FDFBF7;
            --card-bg: #F4EFEA;
            --mint: #A8C5B8;
            --mint-soft: #D4E4DC;
            --accent: #C87A5E;
            --accent-hover: #B56A50;
            --text-main: #36312E;
            --text-soft: #7A706B;
            --radius: 24px;
            --shadow: 0 10px 30px rgba(54, 49, 46, 0.06);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }

        body {
            font-family: 'Quicksand', 'Segoe UI', sans-serif;
            background-color: var(--bg);
            /* Лёгкая текстура крафт-бумаги */
            background-image: 
                radial-gradient(circle at 20% 30%, rgba(168, 197, 184, 0.05) 0%, transparent 50%),
                radial-gradient(circle at 80% 70%, rgba(200, 122, 94, 0.04) 0%, transparent 50%);
            color: var(--text-main);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* HEADER */
        header {
            padding: 20px 0;
            border-bottom: 1px dashed rgba(168, 197, 184, 0.4);
            position: sticky;
            top: 0;
            background: rgba(253, 251, 247, 0.92);
            backdrop-filter: blur(10px);
            z-index: 100;
        }
        .header-inner {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            font-size: 26px;
            font-weight: 700;
            letter-spacing: 0.5px;
            color: var(--text-main);
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .logo-sparkle {
            color: var(--mint);
            font-size: 22px;
            animation: twinkle 3s ease-in-out infinite;
        }
        @keyframes twinkle {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.6; transform: scale(1.15); }
        }
        nav ul { display: flex; gap: 30px; list-style: none; }
        nav a {
            text-decoration: none;
            color: var(--text-main);
            font-size: 15px;
            font-weight: 500;
            transition: color 0.3s;
            position: relative;
        }
        nav a:hover { color: var(--accent); }
        nav a:hover::after {
            content: '✦';
            position: absolute;
            bottom: -14px;
            left: 50%;
            transform: translateX(-50%);
            color: var(--mint);
            font-size: 10px;
        }
        .icons { display: flex; gap: 20px; font-size: 20px; cursor: pointer; }

        /* HERO */
        .hero {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 60px;
            align-items: center;
            padding: 80px 0;
            position: relative;
        }
        .hero-text h1 {
            font-size: 56px;
            line-height: 1.1;
            margin-bottom: 24px;
            font-weight: 600;
        }
        .hero-text h1 .magic-word {
            font-family: 'Caveat', cursive;
            color: var(--accent);
            font-size: 72px;
            font-weight: 700;
        }
        .hero-text p {
            font-size: 18px;
            color: var(--text-soft);
            margin-bottom: 40px;
            max-width: 480px;
        }
        .hero-buttons { display: flex; gap: 16px; flex-wrap: wrap; }
        .btn {
            display: inline-block;
            background: var(--accent);
            color: white;
            padding: 16px 36px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            font-size: 16px;
            font-family: inherit;
        }
        .btn:hover {
            background: var(--accent-hover);
            transform: translateY(-2px);
            box-shadow: 0 10px 20px rgba(200, 122, 94, 0.25);
        }
        .btn-outline {
            background: transparent;
            color: var(--text-main);
            border: 2px solid var(--mint);
        }
        .btn-outline:hover {
            background: var(--mint-soft);
            color: var(--text-main);
            border-color: var(--mint);
        }
        
        .hero-image {
            height: 520px;
            background: linear-gradient(135deg, #EAE0D5 0%, #D4E4DC 100%);
            border-radius: 40% 60% 55% 45% / 50% 45% 55% 50%; /* органичная форма */
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-soft);
            font-style: italic;
            box-shadow: var(--shadow);
            position: relative;
        }
        .hero-image::before {
            content: '✦';
            position: absolute;
            top: 30px;
            right: 40px;
            color: var(--mint);
            font-size: 24px;
            animation: twinkle 2.5s ease-in-out infinite;
        }
        .hero-image::after {
            content: '✧';
            position: absolute;
            bottom: 50px;
            left: 30px;
            color: var(--accent);
            font-size: 18px;
            animation: twinkle 3.5s ease-in-out infinite;
        }

        /* SECTIONS */
        section { padding: 80px 0; }
        .section-title {
            font-size: 38px;
            text-align: center;
            margin-bottom: 16px;
            font-weight: 600;
        }
        .section-subtitle {
            text-align: center;
            color: var(--text-soft);
            margin-bottom: 50px;
            font-size: 16px;
        }

        /* PRODUCTS */
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 28px;
        }
        .product-card {
            background: var(--card-bg);
            border-radius: var(--radius);
            padding: 20px;
            transition: transform 0.3s, box-shadow 0.3s;
            position: relative;
        }
        .product-card:hover {
            transform: translateY(-6px);
            box-shadow: var(--shadow);
        }
        .badge {
            position: absolute;
            top: 30px;
            right: 30px;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: 600;
            z-index: 2;
        }
        .badge-hit { background: var(--accent); color: white; }
        .badge-new { background: var(--mint); color: white; }
        .product-img {
            height: 240px;
            background: #EAE0D5;
            border-radius: 18px;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--text-soft);
            font-size: 14px;
            font-style: italic;
        }
        .product-type {
            font-size: 12px;
            color: var(--mint);
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 6px;
            font-weight: 600;
        }
        .product-card h3 { font-size: 20px; margin-bottom: 8px; font-weight: 600; }
        .notes {
            font-size: 14px;
            color: var(--text-soft);
            margin-bottom: 16px;
            font-style: italic;
        }
        .product-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-top: 20px;
        }
        .price { font-size: 22px; font-weight: 700; color: var(--accent); }
        .btn-small {
            background: var(--text-main);
            color: white;
            padding: 10px 22px;
            border-radius: 50px;
            font-size: 14px;
            text-decoration: none;
            transition: background 0.3s;
            font-weight: 500;
        }
        .btn-small:hover { background: var(--accent); }

        /* FEATURES */
        .features {
            background: var(--mint-soft);
            border-radius: 40px;
            padding: 70px 40px;
            margin: 40px 0;
        }
        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
            gap: 40px;
            text-align: center;
        }
        .feature-icon {
            width: 80px; height: 80px;
            background: white;
            border-radius: 50%;
            margin: 0 auto 20px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 32px;
            box-shadow: 0 4px 12px rgba(168, 197, 184, 0.3);
        }
        .feature h3 { margin-bottom: 10px; font-size: 20px; font-weight: 600; }
        .feature p { color: var(--text-soft); font-size: 15px; }

        /* MOODS */
        .moods-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }
        .mood-card {
            height: 200px;
            border-radius: var(--radius);
            display: flex;
            flex-direction: column;
            justify-content: flex-end;
            padding: 24px;
            color: white;
            font-weight: 600;
            font-size: 18px;
            cursor: pointer;
            transition: transform 0.3s;
            position: relative;
            overflow: hidden;
        }
        .mood-card:hover { transform: scale(1.03); }
        .mood-card small { font-weight: 400; opacity: 0.85; font-size: 14px; margin-top: 4px; }
        .mood-1 { background: linear-gradient(135deg, #F4D06F, #EAA858); }
        .mood-2 { background: linear-gradient(135deg, #5D4037, #3E2723); }
        .mood-3 { background: linear-gradient(135deg, #D35400, #A04000); }
        .mood-4 { background: linear-gradient(135deg, #8E9EAB, #6B7A8C); }
        .mood-5 { background: linear-gradient(135deg, #A8C5B8, #7FA393); }

        /* SUBSCRIBE */
        .subscribe {
            background: var(--card-bg);
            border-radius: 40px;
            padding: 60px;
            text-align: center;
            margin: 40px 0;
            position: relative;
            overflow: hidden;
        }
        .subscribe::before {
            content: '✦ ✧ ✦';
            position: absolute;
            top: 20px;
            left: 50%;
            transform: translateX(-50%);
            color: var(--mint);
            letter-spacing: 20px;
            font-size: 14px;
        }
        .subscribe h2 { margin-bottom: 15px; font-size: 32px; }
        .subscribe p { color: var(--text-soft); margin-bottom: 30px; }
        .subscribe-form {
            display: flex;
            gap: 12px;
            justify-content: center;
            max-width: 500px;
            margin: 0 auto;
        }
        .subscribe-form input {
            flex: 1;
            padding: 16px 24px;
            border-radius: 50px;
            border: 1px solid #ddd;
            background: white;
            font-size: 16px;
            outline: none;
            font-family: inherit;
        }
        .subscribe-form input:focus { border-color: var(--mint); }

        /* FOOTER */
        footer {
            background: var(--text-main);
            color: #EAE0D5;
            padding: 60px 0 30px;
            border-radius: 40px 40px 0 0;
            margin-top: 60px;
        }
        .footer-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }
        .footer-col h4 {
            color: white;
            margin-bottom: 20px;
            font-size: 18px;
            font-weight: 600;
        }
        .footer-col ul { list-style: none; }
        .footer-col li { margin-bottom: 10px; }
        .footer-col a {
            color: #BDB5AF;
            text-decoration: none;
            transition: color 0.3s;
        }
        .footer-col a:hover { color: var(--mint); }
        .copyright {
            text-align: center;
            color: #7A706B;
            border-top: 1px solid #4A4441;
            padding-top: 30px;
            font-size: 14px;
        }

        /* RESPONSIVE */
        @media (max-width: 768px) {
            nav { display: none; }
            .hero { grid-template-columns: 1fr; gap: 30px; padding: 40px 0; }
            .hero-text h1 { font-size: 38px; }
            .hero-text h1 .magic-word { font-size: 52px; }
            .hero-image { height: 320px; }
            .section-title { font-size: 28px; }
            .features, .subscribe { padding: 40px 24px; border-radius: 28px; }
            .subscribe-form { flex-direction: column; }
            footer { border-radius: 28px 28px 0 0; }
        }
    </style>
</head>
<body>

    <!-- 1. HEADER -->
    <header>
        <div class="container header-inner">
            <div class="logo">
                <span class="logo-sparkle">✦</span>
                СвечиФеи
            </div>
            <nav>
                <ul>
                    <li><a href="#">Каталог</a></li>
                    <li><a href="#">Саше</a></li>
                    <li><a href="#">Диффузоры</a></li>
                    <li><a href="#">Подарки</a></li>
                    <li><a href="#">О мастерской</a></li>
                </ul>
            </nav>
            <div class="icons">
                <span>🔍</span>
                <span>♡</span>
                <span>🛍</span>
            </div>
        </div>
    </header>

    <main class="container">
        <!-- 2. HERO -->
        <section class="hero">
            <div class="hero-text">
                <h1>Свет с <span class="magic-word">характером феи</span></h1>
                <p>Соевые свечи, гипсовые панно и восковые саше ручной работы. Каждый предмет — маленькая история уюта, собранная в нашей мастерской с любовью.</p>
                <div class="hero-buttons">
                    <a href="#" class="btn">Смотреть каталог</a>
                    <a href="#" class="btn btn-outline">Найти свой аромат ✦</a>
                </div>
            </div>
            <div class="hero-image">
                [ Фото: flat-lay — свеча в керамике, веточка лаванды, гипсовое панно, восковое саше, лён ]
            </div>
        </section>

        <!-- 3. PRODUCTS -->
        <section>
            <h2 class="section-title">Что у нас любят больше всего</h2>
            <p class="section-subtitle">Тёплые истории в каждой баночке</p>
            <div class="products-grid">
                <div class="product-card">
                    <span class="badge badge-hit">Хит</span>
                    <div class="product-img">[ Фото свечи ]</div>
                    <div class="product-type">Соевая свеча</div>
                    <h3>Лавандовые поля</h3>
                    <p class="notes">бергамот, лаванда, мускус</p>
                    <div class="product-footer">
                        <span class="price">1 450 ₽</span>
                        <a href="#" class="btn-small">В корзину</a>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-img">[ Фото свечи ]</div>
                    <div class="product-type">Соевая свеча</div>
                    <h3>Тёплый плед</h3>
                    <p class="notes">ваниль, сандал, амбра</p>
                    <div class="product-footer">
                        <span class="price">1 600 ₽</span>
                        <a href="#" class="btn-small">В корзину</a>
                    </div>
                </div>
                <div class="product-card">
                    <span class="badge badge-new">Новинка</span>
                    <div class="product-img">[ Фото гипса ]</div>
                    <div class="product-type">Ароматизированный гипс</div>
                    <h3>Панно «Эвкалипт»</h3>
                    <p class="notes">эвкалипт, мята, зелёный чай</p>
                    <div class="product-footer">
                        <span class="price">980 ₽</span>
                        <a href="#" class="btn-small">В корзину</a>
                    </div>
                </div>
                <div class="product-card">
                    <div class="product-img">[ Фото свечи ]</div>
                    <div class="product-type">Соевая свеча</div>
                    <h3>Пряный глинтвейн</h3>
                    <p class="notes">апельсин, корица, гвоздика</p>
                    <div class="product-footer">
                        <span class="price">1 500 ₽</span>
                        <a href="#" class="btn-small">В корзину</a>
                    </div>
                </div>
                <div class="product-card">
                    <span class="badge badge-new">Новинка</span>
                    <div class="product-img">[ Фото саше ]</div>
                    <div class="product-type">Восковое саше · набор 3 шт.</div>
                    <h3>Цитрусовая фея</h3>
                    <p class="notes">лимон, лайм, базилик</p>
                    <div class="product-footer">
                        <span class="price">450 ₽</span>
                        <a href="#" class="btn-small">В корзину</a>
                    </div>
                </div>
                <div class="product-card">
                    <span class="badge badge-hit">Хит</span>
                    <div class="product-img">[ Фото керамики ]</div>
                    <div class="product-type">Свеча в ручной керамике</div>
                    <h3>«Мох»</h3>
                    <p class="notes">ветивер, пачули, кедр</p>
                    <div class="product-footer">
                        <span class="price">1 850 ₽</span>
                        <a href="#" class="btn-small">В корзину</a>
                    </div>
                </div>
            </div>
        </section>

        <!-- 4. FEATURES -->
        <section class="features">
            <h2 class="section-title">Из чего мы колдуем уют</h2>
            <p class="section-subtitle">Только то, что можно доверить дому и близким</p>
            <div class="features-grid">
                <div class="feature">
                    <div class="feature-icon">🌱</div>
                    <h3>Натуральный воск</h3>
                    <p>100% соевый и кокосовый. Без парафина, без токсинов — безопасно для детей и аллергиков.</p>
                </div>
                <div class="feature">
                    <div class="feature-icon">🧵</div>
                    <h3>Хлопковый фитиль</h3>
                    <p>Без свинца. Ровное горение без копоти и треска. Подбираем толщину под каждый диаметр.</p>
                </div>
                <div class="feature">
                    <div class="feature-icon">🤲</div>
                    <h3>Ручная работа</h3>
                    <p>Заливка, роспись гипса, упаковка — всё вручную в нашей маленькой мастерской.</p>
                </div>
                <div class="feature">
                    <div class="feature-icon">🌿</div>
                    <h3>Эко-упаковка</h3>
                    <p>Крафт-бумага, джутовый шпагат, переработанный картон. Красота без следа на планете.</p>
                </div>
            </div>
        </section>

        <!-- 5. MOODS -->
        <section>
            <h2 class="section-title">Подбор по настроению</h2>
            <p class="section-subtitle">Выберите, какую атмосферу хотите сегодня</p>
            <div class="moods-grid">
                <div class="mood-card mood-1">Бодрое утро<small>Цитрусовые, мята</small></div>
                <div class="mood-card mood-2">Вечер у камина<small>Древесные, кожа</small></div>
                <div class="mood-card mood-3">Пряный глинтвейн<small>Специи, апельсин</small></div>
                <div class="mood-card mood-4">Глубокая медитация<small>Ладан, сандал</small></div>
                <div class="mood-card mood-5">Аромат для шкафа<small>Саше, лаванда</small></div>
            </div>
        </section>

        <!-- 7. SUBSCRIBE -->
        <section class="subscribe">
            <h2>Тёплое приветствие и скидка 10%</h2>
            <p>Подпишитесь — пришлём промокод на первый заказ и гайд «5 ритуалов уюта с ароматами».</p>
            <div class="subscribe-form">
                <input type="email" placeholder="Ваш email">
                <button class="btn">Получить ✦</button>
            </div>
        </section>
    </main>

    <!-- FOOTER -->
    <footer>
        <div class="container">
            <div class="footer-grid">
                <div class="footer-col">
                    <h4>✦ СвечиФеи</h4>
                    <p style="color: #BDB5AF; font-size: 14px;">Свечи, гипс и саше ручной работы. Создаём уют с характером феи — с 2024 года.</p>
                </div>
                <div class="footer-col">
                    <h4>Магазин</h4>
                    <ul>
                        <li><a href="#">Все свечи</a></li>
                        <li><a href="#">Гипсовые панно</a></li>
                        <li><a href="#">Восковые саше</a></li>
                        <li><a href="#">Диффузоры</a></li>
                        <li><a href="#">Подарочные наборы</a></li>
                        <li><a href="#">Опт</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Помощь</h4>
                    <ul>
                        <li><a href="#">Доставка и оплата</a></li>
                        <li><a href="#">Как ухаживать за свечой</a></li>
                        <li><a href="#">Возврат и обмен</a></li>
                        <li><a href="#">Контакты</a></li>
                    </ul>
                </div>
                <div class="footer-col">
                    <h4>Мы в сети</h4>
                    <ul>
                        <li><a href="#">Telegram</a></li>
                        <li><a href="#">VK</a></li>
                        <li><a href="#">Pinterest</a></li>
                        <li><a href="#">Дзен</a></li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                © 2026 СвечиФеи. Все права защищены. · Политика конфиденциальности · Публичная оферта
            </div>
        </div>
    </footer>

</body>
</html>

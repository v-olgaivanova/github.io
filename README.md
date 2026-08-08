# github.io
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ольга Иванова — Геоинформатика</title>
    <style>
        /* ---------- Базовые сбросы и шрифты ---------- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
            background: #f4f7fb;
            color: #1e2a3a;
            line-height: 1.6;
            padding: 2rem 1rem;
        }

        .container {
            max-width: 1000px;
            margin: 0 auto;
            background: white;
            border-radius: 28px;
            box-shadow: 0 20px 60px rgba(0, 20, 40, 0.08);
            padding: 2.5rem 2.8rem;
            transition: all 0.2s;
        }

        /* ---------- Шапка ---------- */
        .header {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: flex-start;
            border-bottom: 3px solid #e6edf5;
            padding-bottom: 1.8rem;
            margin-bottom: 2rem;
        }

        .header-left h1 {
            font-size: 2.6rem;
            font-weight: 700;
            letter-spacing: 1px;
            color: #0b2b4a;
            line-height: 1.2;
        }

        .header-left .subhead {
            font-size: 1.2rem;
            font-weight: 400;
            color: #3a5a7a;
            margin-top: 0.2rem;
            background: #eaf0f8;
            display: inline-block;
            padding: 0.1rem 1.2rem;
            border-radius: 30px;
        }

        .header-right {
            text-align: right;
            font-size: 0.95rem;
            color: #2c3e50;
            background: #f8faff;
            padding: 0.8rem 1.4rem;
            border-radius: 20px;
            border: 1px solid #dde6f0;
        }

        .header-right a {
            color: #1a5a9c;
            text-decoration: none;
            font-weight: 500;
        }
        .header-right a:hover {
            text-decoration: underline;
        }
        .header-right .contact-item {
            margin: 0.2rem 0;
        }

        /* ---------- Сетка: две колонки ---------- */
        .grid-2 {
            display: grid;
            grid-template-columns: 1fr 2fr;
            gap: 2.2rem;
            margin-top: 0.8rem;
        }

        /* ---------- Левая колонка ---------- */
        .sidebar {
            background: #f9fcff;
            padding: 1.2rem 1.4rem;
            border-radius: 24px;
            border: 1px solid #e9f0f8;
        }

        .sidebar h3 {
            font-size: 1rem;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            color: #4a6a8a;
            margin-top: 1.6rem;
            margin-bottom: 0.6rem;
            border-bottom: 2px solid #dce7f2;
            padding-bottom: 0.3rem;
        }

        .sidebar h3:first-of-type {
            margin-top: 0;
        }

        .sidebar ul {
            list-style: none;
            padding-left: 0;
        }

        .sidebar ul li {
            padding: 0.3rem 0 0.3rem 1.4rem;
            position: relative;
            font-size: 0.95rem;
        }

        .sidebar ul li::before {
            content: "▹";
            position: absolute;
            left: 0;
            color: #2a7faa;
            font-weight: bold;
        }

        .skill-tag {
            display: inline-block;
            background: #e4edf6;
            padding: 0.1rem 0.8rem;
            border-radius: 30px;
            font-size: 0.8rem;
            font-weight: 500;
            color: #1a4a6a;
            margin: 0.15rem 0.15rem;
        }

        .interests {
            display: flex;
            flex-wrap: wrap;
            gap: 0.4rem;
            margin-top: 0.2rem;
        }
        .interests span {
            background: #dce8f5;
            padding: 0.15rem 1rem;
            border-radius: 30px;
            font-size: 0.85rem;
        }

        /* ---------- Правая колонка ---------- */
        .main-content h2 {
            font-size: 1.5rem;
            font-weight: 600;
            color: #0b2b4a;
            margin-top: 1.8rem;
            margin-bottom: 0.8rem;
            border-bottom: 2px solid #e6edf5;
            padding-bottom: 0.3rem;
        }
        .main-content h2:first-of-type {
            margin-top: 0;
        }

        .job, .edu-item {
            margin-bottom: 1.4rem;
        }

        .job-header, .edu-header {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: baseline;
        }

        .job-title {
            font-weight: 700;
            font-size: 1.1rem;
            color: #0b2b4a;
        }

        .org {
            font-weight: 600;
            color: #2a5a7a;
        }

        .date {
            font-size: 0.8rem;
            color: #5f7d9a;
            background: #eef4fa;
            padding: 0.1rem 0.9rem;
            border-radius: 30px;
            font-weight: 500;
        }

        .job-desc {
            margin-top: 0.3rem;
            padding-left: 0.2rem;
        }
        .job-desc li {
            margin-bottom: 0.2rem;
            font-size: 0.95rem;
        }

        .edu-detail {
            font-size: 0.95rem;
            padding-left: 0.2rem;
        }
        .edu-detail li {
            margin-bottom: 0.2rem;
        }

        .badge {
            background: #dbeafe;
            color: #1a4a7a;
            font-size: 0.7rem;
            font-weight: 600;
            padding: 0.1rem 0.8rem;
            border-radius: 30px;
            display: inline-block;
            margin-right: 0.3rem;
        }

        /* ---------- Адаптив ---------- */
        @media (max-width: 720px) {
            .container {
                padding: 1.6rem;
            }
            .grid-2 {
                grid-template-columns: 1fr;
                gap: 1.2rem;
            }
            .header {
                flex-direction: column;
                align-items: stretch;
            }
            .header-right {
                text-align: left;
                margin-top: 1rem;
            }
            .header-left h1 {
                font-size: 2.2rem;
            }
        }

        @media (max-width: 480px) {
            body {
                padding: 0.8rem;
            }
            .container {
                padding: 1.2rem;
                border-radius: 18px;
            }
            .header-left h1 {
                font-size: 1.8rem;
            }
        }

        /* ---------- Кнопка-ссылка на портфолио ---------- */
        .portfolio-btn {
            display: inline-block;
            margin-top: 0.8rem;
            background: #1a5a9c;
            color: white;
            padding: 0.4rem 1.8rem;
            border-radius: 40px;
            text-decoration: none;
            font-weight: 500;
            font-size: 0.9rem;
            transition: background 0.2s;
            border: none;
        }
        .portfolio-btn:hover {
            background: #0d3f6f;
        }
    </style>
</head>
<body>
    <div class="container">

        <!-- ====== ШАПКА ====== -->
        <header class="header">
            <div class="header-left">
                <h1>Ольга Иванова</h1>
                <div class="subhead">Геоинформатика &bull; 20 лет</div>
            </div>
            <div class="header-right">
                <div class="contact-item">📱 +7 (925) 286-80-25</div>
                <div class="contact-item">📧 <a href="mailto:olga210505315@gmail.com">olga210505315@gmail.com</a></div>
                <div class="contact-item">📡 <a href="https://disk.yandex.ru/d/9U7CDy8gACgD-Q" target="_blank">Портфолио (Яндекс.Диск)</a></div>
                <div class="contact-item">📍 Москва, м. Комсомольская</div>
                <div class="contact-item">💬 <a href="https://t.me/olga_ivanova8888" target="_blank">@olga_ivanova8888</a></div>
            </div>
        </header>

        <!-- ====== ОСНОВНАЯ СЕТКА ====== -->
        <div class="grid-2">

            <!-- ===== ЛЕВАЯ КОЛОНКА ===== -->
            <aside class="sidebar">

                <h3>Обо мне</h3>
                <p style="font-size:0.95rem; margin-bottom:0.6rem;">
                    Люблю путешествовать, увлекаюсь бальными танцами, изучаю испанский.
                    Очень нравятся необычные карты. Люблю работать в команде.
                </p>

                <h3>Ключевые навыки</h3>
                <div style="margin-bottom:0.4rem;">
                    <span class="skill-tag">QGIS</span>
                    <span class="skill-tag">ArcGIS</span>
                    <span class="skill-tag">Surfer</span>
                    <span class="skill-tag">Аксиома</span>
                    <span class="skill-tag">Python</span>
                    <span class="skill-tag">numpy</span>
                    <span class="skill-tag">pandas</span>
                    <span class="skill-tag">geopandas</span>
                    <span class="skill-tag">cartogen</span>
                    <span class="skill-tag">Selenium</span>
                    <span class="skill-tag">BeautifulSoup</span>
                    <span class="skill-tag">matplotlib</span>
                    <span class="skill-tag">seaborn</span>
                    <span class="skill-tag">Whitebox</span>
                </div>
                <div>
                    <span class="skill-tag">CorelDRAW</span>
                    <span class="skill-tag">Adobe Illustrator</span>
                    <span class="skill-tag">Adobe Photoshop</span>
                    <span class="skill-tag">Agisoft Metashape</span>
                    <span class="skill-tag">AutoCAD</span>
                    <span class="skill-tag">HTML</span>
                    <span class="skill-tag">SQL</span>
                    <span class="skill-tag">R</span>
                    <span class="skill-tag">Excel</span>
                    <span class="skill-tag">Word</span>
                    <span class="skill-tag">PowerPoint</span>
                </div>
                <p style="margin-top:0.5rem; font-size:0.9rem;">
                    <strong>Английский:</strong> A2 &bull; <strong>Испанский:</strong> изучаю
                </p>

                <h3>Личные интересы</h3>
                <div class="interests">
                    <span>🌍 География</span>
                    <span>💃 Бальные танцы</span>
                    <span>🇪🇸 Испанский</span>
                    <span>🌱 Садоводство</span>
                    <span>📚 Литература</span>
                </div>

                <h3>Образование</h3>
                <div style="font-size:0.95rem;">
                    <strong>МГУ им. М.В. Ломоносова</strong><br>
                    Географический факультет (бакалавриат)<br>
                    <span style="color:#3a5a7a;">сент. 2022 – авг. 2026</span>
                    <ul style="margin-top:0.3rem; list-style:none; padding-left:0.2rem;">
                        <li>• Участник экспедиций в Дагестан (2024) и Якутск (2025)</li>
                        <li>• Курсовая по моделированию водотоков по ЦМР</li>
                        <li>• Активистка, волонтёр, участник Молодёжного клуба РГО</li>
                    </ul>
                </div>
                <div style="margin-top:0.8rem; font-size:0.95rem;">
                    <strong>Школа №315, Москва</strong><br>
                    <span style="color:#3a5a7a;">2015–2022</span>
                    <ul style="margin-top:0.2rem; list-style:none; padding-left:0.2rem;">
                        <li>• Золотая медаль, красный аттестат</li>
                        <li>• Призёр ВсОШ по географии (2021, 2022)</li>
                        <li>• Московская медаль «За обучение»</li>
                    </ul>
                </div>

            </aside>

            <!-- ===== ПРАВАЯ КОЛОНКА ===== -->
            <main class="main-content">

                <!-- ОПЫТ -->
                <h2>Опыт работы</h2>
                <div class="job">
                    <div class="job-header">
                        <span class="job-title">Практикант</span>
                        <span class="date">июнь – июль 2025</span>
                    </div>
                    <div class="org">Институт водных проблем РАН</div>
                    <ul class="job-desc" style="padding-left:1.2rem; margin-top:0.2rem;">
                        <li>🔍 Изучение литературы, поиск и оцифровка топографических карт</li>
                        <li>🐍 Разработка кода на Python (Whitebox, numpy, geopandas) для моделирования поверхностного стока по ЦМР</li>
                        <li>🗺️ Работа в ArcGIS (Spatial Analyst), создание карт и отчётов</li>
                    </ul>
                </div>

                <!-- ДОПОЛНИТЕЛЬНО ОБ ОБРАЗОВАНИИ / ПРОЕКТАХ -->
                <h2>Проекты и достижения</h2>
                <ul style="padding-left:1.2rem; font-size:0.95rem; margin-bottom:0.8rem;">
                    <li><span class="badge">2024</span> Научная экспедиция в Дагестан — создание «Атласа наследия Дагестана»</li>
                    <li><span class="badge">2025</span> Экспедиция в Якутск — изучение городского острова тепла</li>
                    <li><span class="badge">2022</span> Курсовая работа по моделированию водотоков по ЦМР</li>
                    <li><span class="badge">2021–2022</span> Призёр ВсОШ по географии (региональный этап)</li>
                </ul>

                <!-- ДОПОЛНИТЕЛЬНЫЕ НАВЫКИ (коротко) -->
                <h2>Инструменты</h2>
                <div style="display:flex; flex-wrap:wrap; gap:0.3rem; margin-bottom:0.5rem;">
                    <span class="skill-tag">QGIS</span>
                    <span class="skill-tag">ArcGIS</span>
                    <span class="skill-tag">Python (pandas/geopandas)</span>
                    <span class="skill-tag">Whitebox</span>
                    <span class="skill-tag">Selenium</span>
                    <span class="skill-tag">Adobe Illustrator</span>
                    <span class="skill-tag">Agisoft Metashape</span>
                    <span class="skill-tag">AutoCAD</span>
                    <span class="skill-tag">CorelDRAW</span>
                </div>

                <!-- ССЫЛКА НА ПОРТФОЛИО -->
                <div style="margin-top: 1.2rem; border-top: 2px solid #e6edf5; padding-top: 1rem;">
                    <a href="https://disk.yandex.ru/d/9U7CDy8gACgD-Q" target="_blank" class="portfolio-btn">
                        📁 Открыть портфолио (Яндекс.Диск)
                    </a>
                </div>

            </main>

        </div>
        <!-- конец grid-2 -->

    </div>
    <!-- конец container -->
</body>
</html>

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DevStart // تعلّم البرمجة</title>
    <style>
        /* --- Reset & Core Styles --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --bg-dark: #0d1117;
            --bg-card: #161b22;
            --accent-cyan: #58a6ff;
            --accent-green: #3fb950;
            --text-main: #c9d1d9;
            --text-muted: #8b949e;
            --border: #30363d;
        }

        body {
            background-color: var(--bg-dark);
            color: var(--text-main);
            line-height: 1.6;
        }

        a {
            color: inherit;
            text-decoration: none;
        }

        /* --- Navbar --- */
        header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1.5rem 5%;
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            background-color: rgba(13, 17, 23, 0.9);
            backdrop-filter: blur(8px);
            z-index: 100;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 700;
            color: #fff;
        }

        .logo span {
            color: var(--accent-cyan);
        }

        nav ul {
            display: flex;
            list-style: none;
            gap: 2rem;
        }

        nav a:hover {
            color: var(--accent-cyan);
            transition: color 0.2s ease;
        }

        /* --- Hero Section --- */
        .hero {
            display: grid;
            grid-template-columns: 1fr 1fr;
            min-height: 80vh;
            align-items: center;
            padding: 0 5%;
            gap: 2rem;
        }

        .hero-text h1 {
            font-size: 3.5rem;
            color: #fff;
            line-height: 1.2;
            margin-bottom: 1rem;
        }

        .hero-text h1 span {
            color: var(--accent-green);
        }

        .hero-text p {
            font-size: 1.2rem;
            color: var(--text-muted);
            margin-bottom: 2rem;
            max-width: 500px;
        }

        .cta-btn {
            display: inline-block;
            background-color: var(--accent-cyan);
            color: #0d1117;
            padding: 0.8rem 2rem;
            border-radius: 6px;
            font-weight: 600;
            cursor: pointer;
            transition: transform 0.2s ease, background-color 0.2s ease;
        }

        .cta-btn:hover {
            transform: translateY(-2px);
            background-color: #79c0ff;
        }

        /* Terminal */
        .terminal {
            background-color: #010409;
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 1.5rem;
            font-family: 'Courier New', Courier, monospace;
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);
            direction: ltr; /* الكود يظهر من اليسار لليمين */
        }

        .terminal-header {
            display: flex;
            gap: 0.5rem;
            margin-bottom: 1rem;
        }

        .circle {
            width: 12px;
            height: 12px;
            border-radius: 50%;
        }
        .red { background-color: #ff5f56; }
        .yellow { background-color: #ffbd2e; }
        .green { background-color: #27c93f; }

        .terminal-body {
            color: #85e89d;
        }
        .terminal-body .keyword { color: #f97583; }
        .terminal-body .string { color: #9ecbff; }
        .terminal-body .comment { color: #6a737d; }

        /* --- Tracks Section --- */
        .tracks {
            padding: 5rem 5%;
            background-color: #10141b;
        }

        .section-title {
            text-align: center;
            font-size: 2.5rem;
            color: #fff;
            margin-bottom: 3rem;
        }

        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .card {
            background-color: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 2rem;
            transition: border-color 0.3s ease, transform 0.3s ease;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .card:hover {
            border-color: var(--accent-cyan);
            transform: translateY(-5px);
        }

        .card-icon {
            font-size: 2rem;
            margin-bottom: 1rem;
        }

        .card h3 {
            color: #fff;
            margin-bottom: 1rem;
        }

        .card p {
            color: var(--text-muted);
            margin-bottom: 1.5rem;
        }

        .card-btn {
            background: none;
            border: none;
            color: var(--accent-cyan);
            font-weight: 500;
            cursor: pointer;
            text-align: right;
            font-size: 1rem;
        }

        /* --- Modal (النافذة المنبثقة) --- */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0, 0, 0, 0.75);
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.3s ease;
        }

        .modal-overlay.active {
            opacity: 1;
            pointer-events: auto;
        }

        .modal {
            background-color: var(--bg-card);
            border: 1px solid var(--border);
            border-radius: 12px;
            width: 90%;
            max-width: 700px;
            max-height: 85vh;
            overflow-y: auto;
            padding: 2rem;
            position: relative;
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
        }

        .close-btn {
            position: absolute;
            top: 1rem;
            left: 1rem;
            background: none;
            border: none;
            color: #fff;
            font-size: 1.5rem;
            cursor: pointer;
        }

        .modal h2 {
            color: #fff;
            margin-bottom: 1.5rem;
        }

        .modal h4 {
            color: var(--accent-cyan);
            margin: 1.5rem 0 0.5rem 0;
        }

        .code-block {
            background-color: #010409;
            border: 1px solid var(--border);
            border-radius: 6px;
            padding: 1rem;
            font-family: 'Courier New', Courier, monospace;
            direction: ltr;
            text-align: left;
            overflow-x: auto;
            color: #e6edf3;
            margin-bottom: 1rem;
        }

        /* --- Footer --- */
        footer {
            text-align: center;
            padding: 3rem 5%;
            border-top: 1px solid var(--border);
            color: var(--text-muted);
            font-size: 0.9rem;
        }

        /* --- Responsive --- */
        @media (max-width: 900px) {
            .hero {
                grid-template-columns: 1fr;
                text-align: center;
                padding-top: 4rem;
                padding-bottom: 4rem;
            }
            .hero-text h1 { font-size: 2.5rem; }
            .hero-text p { margin: 0 auto 2rem auto; }
            header { flex-direction: column; gap: 1rem; }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <header>
        <div class="logo">&lt;Dev<span>Start</span> /&gt;</div>
        <nav>
            <ul>
                <li><a href="#home">الرئيسية</a></li>
                <li><a href="#tracks">المسارات</a></li>
            </ul>
        </nav>
    </header>

    <!-- Hero Area -->
    <section class="hero" id="home">
        <div class="hero-text">
            <h1>احترف فن <span>البرمجة</span></h1>
            <p>دروس برمجية عملية وواضحة مصممة للمبتدئين والمحترفين لتبسيط كتابة الكود.</p>
            <a href="#tracks" class="cta-btn">اكتشف المسارات</a>
        </div>
        
        <div class="terminal">
            <div class="terminal-header">
                <div class="circle red"></div>
                <div class="circle yellow"></div>
                <div class="circle green"></div>
            </div>
            <div class="terminal-body">
                <p class="comment">// مرحباً بك في عالم المطورين</p>
                <p><span class="keyword">const</span> learning = <span class="keyword">true</span>;</p>
                <p><span class="keyword">while</span> (learning) {</p>
                <p>&nbsp;&nbsp;&nbsp;&nbsp;console.log(<span class="string">"Keep coding!"</span>);</p>
                <p>}</p>
            </div>
        </div>
    </section>

    <!-- Tracks Section -->
    <section class="tracks" id="tracks">
        <h2 class="section-title">اختر مسارك البرمجي</h2>
        
        <div class="grid">
            <!-- Card 1 -->
            <div class="card">
                <div>
                    <div class="card-icon">🌐</div>
                    <h3>تطوير الويب (Frontend)</h3>
                    <p>تعلم بناء واجهات المواقع باستخدام HTML و CSS و JavaScript لتصميم مواقع تفاعلية وجذابة.</p>
                </div>
                <button class="card-btn" onclick="openModal('web')">ابدأ التعلم ورؤية الأكواد &larr;</button>
            </div>

            <!-- Card 2 -->
            <div class="card">
                <div>
                    <div class="card-icon">🐍</div>
                    <h3>بايثون والأتمتة (Python)</h3>
                    <p>لغة سهلة وقوية جداً. ممتازة للمبتدئين، وتُستخدم في تحليل البيانات، الذكاء الاصطناعي، وأتمتة المهام اليومية.</p>
                </div>
                <button class="card-btn" onclick="openModal('python')">ابدأ التعلم ورؤية الأكواد &larr;</button>
            </div>

            <!-- Card 3 -->
            <div class="card">
                <div>
                    <div class="card-icon">⚙️</div>
                    <h3>قواعد البيانات والخلفية (Backend)</h3>
                    <p>فهم كيف تعمل الخوادم (Servers) وقواعد البيانات لحفظ معلومات المستخدمين وعمليات تسجيل الدخول.</p>
                </div>
                <button class="card-btn" onclick="openModal('backend')">ابدأ التعلم ورؤية الأكواد &larr;</button>
            </div>
        </div>
    </section>

    <!-- Modal (النافذة المنبثقة الديناميكية) -->
    <div class="modal-overlay" id="modalOverlay" onclick="closeModal()">
        <div class="modal" onclick="event.stopPropagation()">
            <button class="close-btn" onclick="closeModal()">&times;</button>
            <div id="modalContent">
                <!-- سيتم ملء هذا الجزء بواسطة الجافا سكريبت بناءً على الكرت المضغوط -->
            </div>
        </div>
    </div>

    <!-- Footer -->
    <footer>
        <p>&copy; 2026 DevStart. صُنع بشغف لكل المبرمجين العرب.</p>
    </footer>

    <!-- JavaScript لجعل الأزرار تفاعلية -->
    <script>
        // بيانات المسارات والأكواد وفائدتها
        const trackData = {
            web: {
                title: "مسار تطوير الويب (Frontend)",
                content: `
                    <h4>1. كود الهيكل الأساسي (HTML):</h4>
                    <div class="code-block">&lt;h1&gt;مرحباً بكم في موقعي&lt;/h1&gt;\n&lt;p&gt;هذا أول موقع أقوم ببنائه.&lt;/p&gt;</div>
                    <p><strong>الفائدة منه:</strong> الـ HTML هي الهيكل العظمي للموقع، تستخدم لإضافة النصوص، العناوين، الأزرار، والصور.</p>

                    <h4>2. كود التنسيق (CSS):</h4>
                    <div class="code-block">h1 {\n  color: blue;\n  font-size: 24px;\n}</div>
                    <p><strong>الفائدة منه:</strong> الـ CSS هي المسؤولة عن جمالية الموقع، تُستخدم لتغيير الألوان، الخطوط، وتوزيع العناصر بشكل متناسق.</p>

                    <h4>3. كود التفاعل (JavaScript):</h4>
                    <div class="code-block">alert('مرحباً بك في موقعنا!');</div>
                    <p><strong>الفائدة منه:</strong> تجعل الموقع حياً وتفاعلياً، مثل إظهار رسائل ترحيبية، أو تشغيل الألعاب داخل المتصفح.</p>
                `
            },
            python: {
                title: "مسار لغة بايثون (Python)",
                content: `
                    <h4>1. طباعة النصوص:</h4>
                    <div class="code-block">print("Hello, World!")</div>
                    <p><strong>الفائدة منه:</strong> أمر بسيط لعرض النتائج والنصوص للمستخدم على الشاشة وتتبع سير البرنامج.</p>

                    <h4>2. الشروط والمقارنة (If Statement):</h4>
                    <div class="code-block">age = 20\nif age >= 18:\n    print("أنت مؤهل للدخول")</div>
                    <p><strong>الفائدة منه:</strong> اتخاذ القرارات داخل الكود بناءً على شروط معينة (مثل السماح بالدخول بحسب العمر).</p>

                    <h4>3. التكرار والأتمتة (Loops):</h4>
                    <div class="code-block">for i in range(5):\n    print("تكرار العملية")</div>
                    <p><strong>الفائدة منه:</strong> أتمتة المهام، فبدلاً من كتابة الكود 100 مرة، يكرر الكمبيوتر العمل في أجزاء من الثانية.</p>
                `
            },
            backend: {
                title: "مسار الخلفية وقواعد البيانات (Backend)",
                content: `
                    <h4>1. إنشاء خادم بسيط (Node.js/Express):</h4>
                    <div class="code-block">const express = require('express');\nconst app = express();\napp.listen(3000, () => console.log('Server running!'));</div>
                    <p><strong>الفائدة منه:</strong> هذا الكود يفتح "بوابة" في جهازك لاستقبال طلبات الزوار وعرض البيانات لهم من السيرفر.</p>

                    <h4>2. جلب البيانات من قاعدة البيانات (SQL):</h4>
                    <div class="code-block">SELECT * FROM users WHERE status = 'active';</div>
                    <p><strong>الفائدة منه:</strong> جلب معلومات محددة من جداول البيانات الضخمة (مثل عرض المشتركين النشطين فقط في الموقع).</p>
                `
            }
        };

        // فتح النافذة وعرض البيانات الخاصة بالمسار
        function openModal(trackKey) {
            const modalOverlay = document.getElementById('modalOverlay');
            const modalContent = document.getElementById('modalContent');
            const data = trackData[trackKey];

            if (data) {
                modalContent.innerHTML = `
                    <h2>${data.title}</h2>
                    <hr style="border: 1px solid var(--border); margin-bottom: 1rem;">
                    ${data.content}
                `;
                modalOverlay.classList.add('active');
            }
        }

        // إغلاق النافذة
        function closeModal() {
            const modalOverlay = document.getElementById('modalOverlay');
            modalOverlay.classList.remove('active');
        }
    </script>
</body>
</html>

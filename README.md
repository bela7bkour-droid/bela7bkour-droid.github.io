<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>إدلب ستور | Idlib Store - شحن ألعاب وتطبيقات</title>
    <!-- خط أدبي العربي الأنيق -->
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;900&display=swap" rel="stylesheet">
    <!-- مكتبة أيقونات FontAwesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    
    <style>
        :root {
            --primary-navy: #0B132B;
            --secondary-navy: #1C2541;
            --accent-gold: #D4AF37;
            --accent-gold-light: #F3E5AB;
            --text-light: #E0FBFC;
            --text-dark: #212529;
            --transition: all 0.3s ease-in-out;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Cairo', sans-serif;
        }

        body {
            background-color: var(--primary-navy);
            color: var(--text-light);
            overflow-x: hidden;
        }

        /* شاشة تسجيل الدخول / الواجهة المتحركة */
        #auth-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: linear-gradient(rgba(11, 19, 43, 0.85), rgba(11, 19, 43, 0.95)), 
                        url('https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=1920&auto=format&fit=crop') no-repeat center center/cover;
            display: flex;
            justify-content: center;
            align-items: center;
            z-index: 1000;
            animation: bgZoom 20s infinite alternate;
        }

        @keyframes bgZoom {
            0% { transform: scale(1); }
            100% { transform: scale(1.08); }
        }

        .auth-card {
            background: rgba(28, 37, 65, 0.9);
            border: 2px solid var(--accent-gold);
            padding: 40px;
            border-radius: 20px;
            width: 100%;
            max-width: 450px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.6);
            text-align: center;
            backdrop-filter: blur(10px);
        }

        .auth-card h1 {
            color: var(--accent-gold);
            margin-bottom: 10px;
            font-size: 2.2rem;
        }

        .auth-card p {
            color: var(--text-light);
            margin-bottom: 25px;
            font-size: 0.95rem;
        }

        .form-group {
            margin-bottom: 20px;
            text-align: right;
        }

        .form-group label {
            display: block;
            margin-bottom: 8px;
            color: var(--accent-gold-light);
            font-weight: 600;
        }

        .form-group input, .form-group select {
            width: 100%;
            padding: 12px 15px;
            background: rgba(11, 19, 43, 0.8);
            border: 1px solid var(--accent-gold);
            border-radius: 8px;
            color: #fff;
            font-size: 1rem;
            outline: none;
        }

        .btn-gold {
            background: linear-gradient(135deg, var(--accent-gold), #aa8c2c);
            color: var(--primary-navy);
            font-weight: 900;
            padding: 12px;
            border: none;
            border-radius: 8px;
            width: 100%;
            cursor: pointer;
            font-size: 1.1rem;
            transition: var(--transition);
            box-shadow: 0 5px 15px rgba(212, 175, 55, 0.3);
        }

        .btn-gold:hover {
            transform: translateY(-2px);
            background: linear-gradient(135deg, var(--accent-gold-light), var(--accent-gold));
            box-shadow: 0 8px 20px rgba(212, 175, 55, 0.5);
        }

        /* تخطيط المتجر الرئيسي (يظهر بعد الدخول) */
        #main-store {
            display: none;
        }

        header {
            background-color: var(--secondary-navy);
            border-bottom: 2px solid var(--accent-gold);
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .logo {
            font-size: 1.8rem;
            font-weight: 900;
            color: var(--accent-gold);
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .nav-links {
            list-style: none;
            display: flex;
            gap: 25px;
        }

        .nav-links a {
            color: var(--text-light);
            text-decoration: none;
            font-weight: 600;
            transition: var(--transition);
        }

        .nav-links a:hover {
            color: var(--accent-gold);
        }

        /* البانر المتحرك العائم */
        .hero {
            background: linear-gradient(rgba(11, 19, 43, 0.7), rgba(11, 19, 43, 0.8)), 
                        url('https://images.unsplash.com/photo-1538481199705-c710c4e965fc?q=80&w=1920&auto=format&fit=crop') center/cover;
            padding: 80px 20px;
            text-align: center;
            border-bottom: 1px solid var(--accent-gold);
        }

        .hero h2 {
            font-size: 3rem;
            color: var(--accent-gold);
            margin-bottom: 15px;
            text-shadow: 0 2px 10px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.2rem;
            margin-bottom: 30px;
        }

        /* قسم المنتجات والألعاب */
        .container {
            max-width: 1200px;
            margin: 40px auto;
            padding: 0 20px;
        }

        .section-title {
            text-align: center;
            color: var(--accent-gold);
            font-size: 2rem;
            margin-bottom: 40px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 3px;
            background: var(--accent-gold);
            margin: 10px auto 0;
            border-radius: 2px;
        }

        .grid-products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 25px;
        }

        .product-card {
            background: var(--secondary-navy);
            border: 1px solid rgba(212, 175, 55, 0.3);
            border-radius: 15px;
            overflow: hidden;
            transition: var(--transition);
            text-align: center;
            padding-bottom: 20px;
        }

        .product-card:hover {
            transform: translateY(-5px);
            border-color: var(--accent-gold);
            box-shadow: 0 10px 25px rgba(212, 175, 55, 0.2);
        }

        .product-img {
            width: 100%;
            height: 160px;
            object-fit: cover;
            border-bottom: 2px solid var(--accent-gold);
        }

        .product-card h3 {
            margin: 15px 0 5px;
            color: var(--accent-gold-light);
            font-size: 1.3rem;
        }

        .product-card p {
            color: #b0c4de;
            font-size: 0.9rem;
            margin-bottom: 15px;
        }

        .btn-buy {
            background: transparent;
            color: var(--accent-gold);
            border: 1px solid var(--accent-gold);
            padding: 8px 20px;
            border-radius: 6px;
            font-weight: 700;
            cursor: pointer;
            transition: var(--transition);
        }

        .btn-buy:hover {
            background: var(--accent-gold);
            color: var(--primary-navy);
        }

        /* زر واتساب العائم */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            left: 30px;
            background-color: #25d366;
            color: #fff;
            width: 60px;
            height: 60px;
            border-radius: 50%;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 30px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
            z-index: 99;
            transition: var(--transition);
            text-decoration: none;
        }

        .whatsapp-float:hover {
            transform: scale(1.1);
        }

        /* طرق الشحن والدفع المتاحة */
        .payment-methods {
            background: rgba(28, 37, 65, 0.5);
            border-top: 1px solid var(--accent-gold);
            padding: 40px 20px;
            text-align: center;
            margin-top: 50px;
        }

        .payment-logos {
            display: flex;
            justify-content: center;
            gap: 40px;
            margin-top: 20px;
            flex-wrap: wrap;
        }

        .payment-badge {
            background: var(--secondary-navy);
            border: 1px solid var(--accent-gold);
            padding: 10px 25px;
            border-radius: 10px;
            font-weight: bold;
            color: var(--accent-gold);
        }

        footer {
            text-align: center;
            padding: 20px;
            background: #070c1d;
            color: #8d99ae;
            font-size: 0.9rem;
            border-top: 1px solid rgba(212, 175, 55, 0.2);
        }
    </style>
</head>
<body>

    <!-- نافذة تسجيل الدخول / واجهة الدخول المتحركة بخلفيات ببجي -->
    <div id="auth-overlay">
        <div class="auth-card">
            <h1>إدلب ستور</h1>
            <p>Idlib Store - بوابة شحن الألعاب والتطبيقات</p>
            <form id="loginForm" onsubmit="handleLogin(event)">
                <div class="form-group">
                    <label>الاسم أو اسم المستخدم:</label>
                    <input type="text" id="username" placeholder="أدخل اسمك الكريم" required>
                </div>
                <div class="form-group">
                    <label>اختر الدولة:</label>
                    <select id="country" required>
                        <optgroup label="الدول العربية">
                            <option value="Syria">سوريا</option>
                            <option value="KSA">المملكة العربية السعودية</option>
                            <option value="UAE">الإمارات العربية المتحدة</option>
                            <option value="Egypt">جمهورية مصر العربية</option>
                            <option value="Jordan">المملكة الأردنية الهاشمية</option>
                            <option value="Iraq">العراق</option>
                            <option value="Qatar">قطر</option>
                            <option value="Kuwait">الكويت</option>
                            <option value="Other_Arab">باقي الدول العربية</option>
                        </optgroup>
                        <optgroup label="الدول الأجنبية والعالمية">
                            <option value="Turkey">تركيا</option>
                            <option value="Germany">ألمانيا</option>
                            <option value="USA">الولايات المتحدة الأمريكية</option>
                            <option value="Other_Foreign">دول أخرى أجنبية</option>
                        </optgroup>
                    </select>
                </div>
                <button type="submit" class="btn-gold">دخول المتجر</button>
            </form>
        </div>
    </div>

    <!-- واجهة المتجر الرئيسية -->
    <div id="main-store">
        <header>
            <div class="logo">
                <i class="fa-solid fa-gamepad"></i> إدلب ستور | Idlib Store
            </div>
            <ul class="nav-links">
                <li><a href="#"><i class="fa-solid fa-house"></i> الرئيسية</a></li>
                <li><a href="#games"><i class="fa-solid fa-bolt"></i> الألعاب</a></li>
                <li><a href="#apps"><i class="fa-solid fa-mobile-screen"></i> التطبيقات</a></li>
                <li><a href="#wallet"><i class="fa-solid fa-wallet"></i> شحن الرصيد</a></li>
            </ul>
        </header>

        <section class="hero">
            <h2>مرحباً بك في عالم الشحن السريع والآمن</h2>
            <p>اشحن شدات ببجي، جواهر، وعملات تطبيقاتك المفضلة بأفضل الأسعار وأسرع وقت!</p>
        </section>

        <!-- قسم الألعاب -->
        <div class="container" id="games">
            <h2 class="section-title">الألعاب الشهيرة</h2>
            <div class="grid-products">
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1542751371-adc38448a05e?q=80&w=500&auto=format&fit=crop" alt="PUBG Mobile" class="product-img">
                    <h3>ببجي موبايل (PUBG)</h3>
                    <p>شحن شدات رسمية وآمنة 100%</p>
                    <button class="btn-buy" onclick="openOrder('ببجي موبايل')">اختر الباقة</button>
                </div>
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1550745165-9bc0b252726f?q=80&w=500&auto=format&fit=crop" alt="Free Fire" class="product-img">
                    <h3>فري فاير (Free Fire)</h3>
                    <p>شحن جواهر فورية عبر الـ ID</p>
                    <button class="btn-buy" onclick="openOrder('فري فاير')">اختر الباقة</button>
                </div>
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1511512578047-dfb367046420?q=80&w=500&auto=format&fit=crop" alt="Roblox" class="product-img">
                    <h3>روبلوكس (Roblox)</h3>
                    <p>شحن روبوكس بطريقة رسمية</p>
                    <button class="btn-buy" onclick="openOrder('روبلوكس')">اختر الباقة</button>
                </div>
            </div>
        </div>

        <!-- قسم التطبيقات -->
        <div class="container" id="apps">
            <h2 class="section-title">التطبيقات والخدمات</h2>
            <div class="grid-products">
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1611162617474-5b21e879e113?q=80&w=500&auto=format&fit=crop" alt="TikTok" class="product-img">
                    <h3>تيك توك (TikTok)</h3>
                    <p>شحن عملات تيك توك لدعم صناع المحتوى</p>
                    <button class="btn-buy" onclick="openOrder('تيك توك')">اختر الباقة</button>
                </div>
                <div class="product-card">
                    <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?q=80&w=500&auto=format&fit=crop" alt

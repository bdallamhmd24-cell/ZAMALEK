<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نادي الزمالك | مدرسة الفن والهندسة</title>
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --white: #ffffff;
            --red: #d00000;
            --dark: #121212;
            --gold: #d4af37;
            --gray: #f4f4f6;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Cairo', sans-serif;
        }

        body {
            background-color: var(--gray);
            color: var(--dark);
            line-height: 1.6;
        }

        header {
            background-color: var(--white);
            text-align: center;
            padding: 25px 15px;
            border-bottom: 6px solid var(--red);
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .two-lines {
            height: 12px;
            background: repeating-linear-gradient(
                to bottom,
                var(--red),
                var(--red) 4px,
                var(--white) 4px,
                var(--white) 8px,
                var(--red) 8px,
                var(--red) 12px
            );
            margin-bottom: 15px;
        }

        .club-crest {
            width: 82px;
            height: 82px;
            border-radius: 50%;
            border: 3px solid var(--red);
            background: var(--white);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 2.2rem;
            margin-bottom: 8px;
            overflow: hidden;
        }

        .club-crest img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        header h1 {
            font-size: 2.4rem;
            font-weight: 900;
            color: var(--dark);
        }

        header span {
            color: var(--red);
        }

        .hero {
            background: linear-gradient(135deg, #1a1a1a 0%, #800000 100%);
            color: var(--white);
            text-align: center;
            padding: 55px 20px 70px;
        }

        .hero h2 {
            font-size: 2.1rem;
            font-weight: 900;
            margin-bottom: 14px;
            color: var(--gold);
            text-shadow: 2px 2px 8px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 760px;
            margin: 0 auto 22px;
            font-weight: 700;
        }

        .badge {
            display: inline-block;
            background-color: var(--red);
            color: var(--white);
            padding: 8px 22px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1rem;
            border: 2px solid var(--white);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .container {
            max-width: 1040px;
            margin: -35px auto 40px;
            padding: 0 15px;
        }

        .card {
            background: var(--white);
            border-radius: 16px;
            padding: 28px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.09);
            margin-bottom: 28px;
            border-top: 5px solid var(--red);
        }

        .card h3 {
            color: var(--dark);
            font-size: 1.65rem;
            font-weight: 900;
            margin-bottom: 12px;
            text-align: center;
        }

        .card-sub {
            text-align: center;
            color: #555;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .teams {
            display: flex;
            justify-content: space-around;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin: 20px 0;
            font-size: 1.55rem;
            font-weight: 900;
        }

        .vs {
            background: var(--dark);
            color: var(--gold);
            padding: 8px 18px;
            border-radius: 10px;
            font-size: 1.2rem;
        }

        .absences {
            background: #fff5f5;
            border: 1px dashed var(--red);
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            font-weight: 700;
            color: #900;
            text-align: center;
        }

        /* بطاقة التحفيز التفاعلية */
        .chant-box {
            background: linear-gradient(135deg, #121212, #2b0000);
            color: var(--white);
            border-radius: 14px;
            padding: 24px;
            text-align: center;
        }

        .chant-text {
            font-size: 1.35rem;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 14px;
            min-height: 44px;
        }

        .chant-btn {
            background: var(--red);
            color: var(--white);
            border: 2px solid var(--white);
            padding: 10px 24px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
        }

        /* معرض الصور */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 18px;
        }

        .photo-card {
            background: var(--gray);
            border-radius: 12px;
            overflow: hidden;
            border-bottom: 4px solid var(--red);
        }

        .photo-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            display: block;
            background: #1a1a1a;
        }

        .photo-card p {
            padding: 12px;
            font-weight: 700;
            text-align: center;
        }

        /* الفيديوهات */
        .video-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 18px;
        }

        .video-box {
            background: #121212;
            border-radius: 12px;
            overflow: hidden;
            color: var(--white);
        }

        .video-frame {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
        }

        .video-frame iframe {
            position: absolute;
            top: 0;
            right: 0;
            width: 100%;
            height: 100%;
            border: 0;
        }

        .video-box p {
            padding: 12px;
            font-weight: 700;
            text-align: center;
            font-size: 0.98rem;
        }

        /* الجداول والإحصائيات */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
            gap: 15px;
            margin-bottom: 24px;
            text-align: center;
        }

        .stat-box {
            background: var(--gray);
            padding: 18px;
            border-radius: 12px;
            border-bottom: 4px solid var(--dark);
        }

        .stat-box.zamalek-win {
            background: #fff0f0;
            border-bottom-color: var(--red);
        }

        .stat-box h4 {
            font-size: 2.1rem;
            font-weight: 900;
            color: var(--red);
        }

        .table-wrap {
            overflow-x: auto;
        }

        table {
            width: 100%;
            min-width: 520px;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            padding: 13px 10px;
            text-align: center;
            border-bottom: 1px solid #ddd;
        }

        th {
            background-color: var(--dark);
            color: var(--white);
            font-weight: 700;
        }

        tr.zamalek-row {
            background-color: #fff0f0;
            font-weight: 900;
        }

        .pts-bar {
            background: #e5e5e5;
            height: 10px;
            border-radius: 99px;
            overflow: hidden;
            min-width: 90px;
        }

        .pts-fill {
            height: 100%;
            background: var(--dark);
        }

        tr.zamalek-row .pts-fill {
            background: var(--red);
        }

        .win-tag {
            background: #198754;
            color: white;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: var(--dark);
            color: var(--white);
            margin-top: 36px;
            font-size: 0.95rem;
        }
    </style>
</head>
<body>

    <header>
        <div class="two-lines"></div>
        <div class="club-crest">
            <img src="images/zamalek-logo.png" alt="شعار نادي الزمالك" onerror="this.style.display='none'; this.parentElement.textContent='🏹';">
        </div>
        <h1>نادي <span>الزمالك</span> الرياضي</h1>
        <p>الملكي • مدرسة الفن والهندسة • 1911</p>
    </header>

    <section class="hero">
        <h2>"الزمالك بيعمل اللي مبيتعملش في الأفلام!" 🏹⚪🔴</h2>
        <p>
            معدن الأبطال يظهر وقت الشدائد.. ورغم كل الغيابات والظروف،
            الفارس الأبيض نازل الملعب بعزيمة لا تُقهر وبدعم جماهيره العظيمة!
        </p>
        <div class="badge">الزمالك بمن حضر والغائب موجود في القلب 🔥</div>
    </section>

    <div class="container">
        <!-- كارت المباراة -->
        <div class="card"><!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نادي الزمالك | مدرسة الفن والهندسة</title>
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --white: #ffffff;
            --red: #d00000;
            --dark: #121212;
            --gold: #d4af37;
            --gray: #f4f4f6;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Cairo', sans-serif;
        }

        body {
            background-color: var(--gray);
            color: var(--dark);
            line-height: 1.6;
        }

        header {
            background-color: var(--white);
            text-align: center;
            padding: 25px 15px;
            border-bottom: 6px solid var(--red);
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .two-lines {
            height: 12px;
            background: repeating-linear-gradient(
                to bottom,
                var(--red),
                var(--red) 4px,
                var(--white) 4px,
                var(--white) 8px,
                var(--red) 8px,
                var(--red) 12px
            );
            margin-bottom: 15px;
        }

        .club-crest {
            width: 82px;
            height: 82px;
            border-radius: 50%;
            border: 3px solid var(--red);
            background: var(--white);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 2.2rem;
            margin-bottom: 8px;
            overflow: hidden;
        }

        .club-crest img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        header h1 {
            font-size: 2.4rem;
            font-weight: 900;
            color: var(--dark);
        }

        header span {
            color: var(--red);
        }

        .hero {
            background: linear-gradient(135deg, #1a1a1a 0%, #800000 100%);
            color: var(--white);
            text-align: center;
            padding: 55px 20px 70px;
        }

        .hero h2 {
            font-size: 2.1rem;
            font-weight: 900;
            margin-bottom: 14px;
            color: var(--gold);
            text-shadow: 2px 2px 8px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 760px;
            margin: 0 auto 22px;
            font-weight: 700;
        }

        .badge {
            display: inline-block;
            background-color: var(--red);
            color: var(--white);
            padding: 8px 22px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1rem;
            border: 2px solid var(--white);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .container {
            max-width: 1040px;
            margin: -35px auto 40px;
            padding: 0 15px;
        }

        .card {
            background: var(--white);
            border-radius: 16px;
            padding: 28px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.09);
            margin-bottom: 28px;
            border-top: 5px solid var(--red);
        }

        .card h3 {
            color: var(--dark);
            font-size: 1.65rem;
            font-weight: 900;
            margin-bottom: 12px;
            text-align: center;
        }

        .card-sub {
            text-align: center;
            color: #555;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .teams {
            display: flex;
            justify-content: space-around;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin: 20px 0;
            font-size: 1.55rem;
            font-weight: 900;
        }

        .vs {
            background: var(--dark);
            color: var(--gold);
            padding: 8px 18px;
            border-radius: 10px;
            font-size: 1.2rem;
        }

        .absences {
            background: #fff5f5;
            border: 1px dashed var(--red);
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            font-weight: 700;
            color: #900;
            text-align: center;
        }

        /* بطاقة التحفيز التفاعلية */
        .chant-box {
            background: linear-gradient(135deg, #121212, #2b0000);
            color: var(--white);
            border-radius: 14px;
            padding: 24px;
            text-align: center;
        }

        .chant-text {
            font-size: 1.35rem;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 14px;
            min-height: 44px;
        }

        .chant-btn {
            background: var(--red);
            color: var(--white);
            border: 2px solid var(--white);
            padding: 10px 24px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
        }

        /* معرض الصور */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 18px;
        }

        .photo-card {
            background: var(--gray);
            border-radius: 12px;
            overflow: hidden;
            border-bottom: 4px solid var(--red);
        }

        .photo-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            display: block;
            background: #1a1a1a;
        }

        .photo-card p {
            padding: 12px;
            font-weight: 700;
            text-align: center;
        }

        /* الفيديوهات */
        .video-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 18px;
        }

        .video-box {
            background: #121212;
            border-radius: 12px;
            overflow: hidden;
            color: var(--white);
        }

        .video-frame {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
        }

        .video-frame iframe {
            position: absolute;
            top: 0;
            right: 0;
            width: 100%;
            height: 100%;
            border: 0;
        }

        .video-box p {
            padding: 12px;
            font-weight: 700;
            text-align: center;
            font-size: 0.98rem;
        }

        /* الجداول والإحصائيات */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
            gap: 15px;
            margin-bottom: 24px;
            text-align: center;
        }

        .stat-box {
            background: var(--gray);
            padding: 18px;
            border-radius: 12px;
            border-bottom: 4px solid var(--dark);
        }

        .stat-box.zamalek-win {
            background: #fff0f0;
            border-bottom-color: var(--red);
        }

        .stat-box h4 {
            font-size: 2.1rem;
            font-weight: 900;
            color: var(--red);
        }

        .table-wrap {
            overflow-x: auto;
        }

        table {
            width: 100%;
            min-width: 520px;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            padding: 13px 10px;
            text-align: center;
            border-bottom: 1px solid #ddd;
        }

        th {
            background-color: var(--dark);
            color: var(--white);
            font-weight: 700;
        }

        tr.zamalek-row {
            background-color: #fff0f0;
            font-weight: 900;
        }

        .pts-bar {
            background: #e5e5e5;
            height: 10px;
            border-radius: 99px;
            overflow: hidden;
            min-width: 90px;
        }

        .pts-fill {
            height: 100%;
            background: var(--dark);
        }

        tr.zamalek-row .pts-fill {
            background: var(--red);
        }

        .win-tag {
            background: #198754;
            color: white;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: var(--dark);
            color: var(--white);
            margin-top: 36px;
            font-size: 0.95rem;
        }
    </style>
</head>
<body>

    <header>
        <div class="two-lines"></div>
        <div class="club-crest">
            <img src="images/zamalek-logo.png" alt="شعار نادي الزمالك" onerror="this.style.display='none'; this.parentElement.textContent='🏹';">
        </div>
        <h1>نادي <span>الزمالك</span> الرياضي</h1>
        <p>الملكي • مدرسة الفن والهندسة • 1911</p>
    </header>

    <section class="hero">
        <h2>"الزمالك بيعمل اللي مبيتعملش في الأفلام!" 🏹⚪🔴</h2>
        <p>
            معدن الأبطال يظهر وقت الشدائد.. ورغم كل الغيابات والظروف،
            الفارس الأبيض نازل الملعب بعزيمة لا تُقهر وبدعم جماهيره العظيمة!
        </p>
        <div class="badge">الزمالك بمن حضر والغائب موجود في القلب 🔥</div>
    </section>

    <div class="container">
        <!-- كارت المباراة -->
        <div class="card">
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نادي الزمالك | مدرسة الفن والهندسة</title>
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --white: #ffffff;
            --red: #d00000;
            --dark: #121212;
            --gold: #d4af37;
            --gray: #f4f4f6;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Cairo', sans-serif;
        }

        body {
            background-color: var(--gray);
            color: var(--dark);
            line-height: 1.6;
        }

        header {
            background-color: var(--white);
            text-align: center;
            padding: 25px 15px;
            border-bottom: 6px solid var(--red);
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .two-lines {
            height: 12px;
            background: repeating-linear-gradient(
                to bottom,
                var(--red),
                var(--red) 4px,
                var(--white) 4px,
                var(--white) 8px,
                var(--red) 8px,
                var(--red) 12px
            );
            margin-bottom: 15px;
        }

        .club-crest {
            width: 82px;
            height: 82px;
            border-radius: 50%;
            border: 3px solid var(--red);
            background: var(--white);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 2.2rem;
            margin-bottom: 8px;
            overflow: hidden;
        }

        .club-crest img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        header h1 {
            font-size: 2.4rem;
            font-weight: 900;
            color: var(--dark);
        }

        header span {
            color: var(--red);
        }

        .hero {
            background: linear-gradient(135deg, #1a1a1a 0%, #800000 100%);
            color: var(--white);
            text-align: center;
            padding: 55px 20px 70px;
        }

        .hero h2 {
            font-size: 2.1rem;
            font-weight: 900;
            margin-bottom: 14px;
            color: var(--gold);
            text-shadow: 2px 2px 8px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 760px;
            margin: 0 auto 22px;
            font-weight: 700;
        }

        .badge {
            display: inline-block;
            background-color: var(--red);
            color: var(--white);
            padding: 8px 22px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1rem;
            border: 2px solid var(--white);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .container {
            max-width: 1040px;
            margin: -35px auto 40px;
            padding: 0 15px;
        }

        .card {
            background: var(--white);
            border-radius: 16px;
            padding: 28px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.09);
            margin-bottom: 28px;
            border-top: 5px solid var(--red);
        }

        .card h3 {
            color: var(--dark);
            font-size: 1.65rem;
            font-weight: 900;
            margin-bottom: 12px;
            text-align: center;
        }

        .card-sub {
            text-align: center;
            color: #555;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .teams {
            display: flex;
            justify-content: space-around;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin: 20px 0;
            font-size: 1.55rem;
            font-weight: 900;
        }

        .vs {
            background: var(--dark);
            color: var(--gold);
            padding: 8px 18px;
            border-radius: 10px;
            font-size: 1.2rem;
        }

        .absences {
            background: #fff5f5;
            border: 1px dashed var(--red);
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            font-weight: 700;
            color: #900;
            text-align: center;
        }

        /* بطاقة التحفيز التفاعلية */
        .chant-box {
            background: linear-gradient(135deg, #121212, #2b0000);
            color: var(--white);
            border-radius: 14px;
            padding: 24px;
            text-align: center;
        }

        .chant-text {
            font-size: 1.35rem;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 14px;
            min-height: 44px;
        }

        .chant-btn {
            background: var(--red);
            color: var(--white);
            border: 2px solid var(--white);
            padding: 10px 24px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
        }

        /* معرض الصور */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 18px;
        }

        .photo-card {
            background: var(--gray);
            border-radius: 12px;
            overflow: hidden;
            border-bottom: 4px solid var(--red);
        }

        .photo-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            display: block;
            background: #1a1a1a;
        }

        .photo-card p {
            padding: 12px;
            font-weight: 700;
            text-align: center;
        }

        /* الفيديوهات */
        .video-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 18px;
        }

        .video-box {
            background: #121212;
            border-radius: 12px;
            overflow: hidden;
            color: var(--white);
        }

        .video-frame {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
        }

        .video-frame iframe {
            position: absolute;
            top: 0;
            right: 0;
            width: 100%;
            height: 100%;
            border: 0;
        }

        .video-box p {
            padding: 12px;
            font-weight: 700;
            text-align: center;
            font-size: 0.98rem;
        }

        /* الجداول والإحصائيات */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
            gap: 15px;
            margin-bottom: 24px;
            text-align: center;
        }

        .stat-box {
            background: var(--gray);
            padding: 18px;
            border-radius: 12px;
            border-bottom: 4px solid var(--dark);
        }

        .stat-box.zamalek-win {
            background: #fff0f0;
            border-bottom-color: var(--red);
        }

        .stat-box h4 {
            font-size: 2.1rem;
            font-weight: 900;
            color: var(--red);
        }

        .table-wrap {
            overflow-x: auto;
        }

        table {
            width: 100%;
            min-width: 520px;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            padding: 13px 10px;
            text-align: center;
            border-bottom: 1px solid #ddd;
        }

        th {
            background-color: var(--dark);
            color: var(--white);
            font-weight: 700;
        }

        tr.zamalek-row {
            background-color: #fff0f0;
            font-weight: 900;
        }

        .pts-bar {
            background: #e5e5e5;
            height: 10px;
            border-radius: 99px;
            overflow: hidden;
            min-width: 90px;
        }

        .pts-fill {
            height: 100%;
            background: var(--dark);
        }

        tr.zamalek-row .pts-fill {
            background: var(--red);
        }

        .win-tag {
            background: #198754;
            color: white;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: var(--dark);
            color: var(--white);
            margin-top: 36px;
            font-size: 0.95rem;
        }
    </style>
</head>
<body>

    <header>
        <div class="two-lines"></div>
        <div class="club-crest">
            <img src="images/zamalek-logo.png" alt="شعار نادي الزمالك" onerror="this.style.display='none'; this.parentElement.textContent='🏹';">
        </div>
        <h1>نادي <span>الزمالك</span> الرياضي</h1>
        <p>الملكي • مدرسة الفن والهندسة • 1911</p>
    </header>

    <section class="hero">
        <h2>"الزمالك بيعمل اللي مبيتعملش في الأفلام!" 🏹⚪🔴</h2>
        <p>
            معدن الأبطال يظهر وقت الشدائد.. ورغم كل الغيابات والظروف،
            الفارس الأبيض نازل الملعب بعزيمة لا تُقهر وبدعم جماهيره العظيمة!
        </p>
        <div class="badge">الزمالك بمن حضر والغائب موجود في القلب 🔥</div>
    </section>

    <div class="container">
        <!-- كارت المباراة -->
        <div class="card">
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>نادي الزمالك | مدرسة الفن والهندسة</title>
    <link rel="preconnect" href="https://googleapis.com">
    <link rel="preconnect" href="https://gstatic.com" crossorigin>
    <link href="https://googleapis.com" rel="stylesheet">
    <style>
        :root {
            --white: #ffffff;
            --red: #d00000;
            --dark: #121212;
            --gold: #d4af37;
            --gray: #f4f4f6;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: 'Cairo', sans-serif;
        }

        body {
            background-color: var(--gray);
            color: var(--dark);
            line-height: 1.6;
        }

        header {
            background-color: var(--white);
            text-align: center;
            padding: 25px 15px;
            border-bottom: 6px solid var(--red);
            box-shadow: 0 4px 12px rgba(0,0,0,0.08);
        }

        .two-lines {
            height: 12px;
            background: repeating-linear-gradient(
                to bottom,
                var(--red),
                var(--red) 4px,
                var(--white) 4px,
                var(--white) 8px,
                var(--red) 8px,
                var(--red) 12px
            );
            margin-bottom: 15px;
        }

        .club-crest {
            width: 82px;
            height: 82px;
            border-radius: 50%;
            border: 3px solid var(--red);
            background: var(--white);
            display: inline-flex;
            align-items: center;
            justify-content: center;
            font-size: 2.2rem;
            margin-bottom: 8px;
            overflow: hidden;
        }

        .club-crest img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        header h1 {
            font-size: 2.4rem;
            font-weight: 900;
            color: var(--dark);
        }

        header span {
            color: var(--red);
        }

        .hero {
            background: linear-gradient(135deg, #1a1a1a 0%, #800000 100%);
            color: var(--white);
            text-align: center;
            padding: 55px 20px 70px;
        }

        .hero h2 {
            font-size: 2.1rem;
            font-weight: 900;
            margin-bottom: 14px;
            color: var(--gold);
            text-shadow: 2px 2px 8px rgba(0,0,0,0.5);
        }

        .hero p {
            font-size: 1.2rem;
            max-width: 760px;
            margin: 0 auto 22px;
            font-weight: 700;
        }

        .badge {
            display: inline-block;
            background-color: var(--red);
            color: var(--white);
            padding: 8px 22px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1rem;
            border: 2px solid var(--white);
            animation: pulse 2s infinite;
        }

        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }

        .container {
            max-width: 1040px;
            margin: -35px auto 40px;
            padding: 0 15px;
        }

        .card {
            background: var(--white);
            border-radius: 16px;
            padding: 28px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.09);
            margin-bottom: 28px;
            border-top: 5px solid var(--red);
        }

        .card h3 {
            color: var(--dark);
            font-size: 1.65rem;
            font-weight: 900;
            margin-bottom: 12px;
            text-align: center;
        }

        .card-sub {
            text-align: center;
            color: #555;
            margin-bottom: 20px;
            font-weight: 700;
        }

        .teams {
            display: flex;
            justify-content: space-around;
            align-items: center;
            flex-wrap: wrap;
            gap: 12px;
            margin: 20px 0;
            font-size: 1.55rem;
            font-weight: 900;
        }

        .vs {
            background: var(--dark);
            color: var(--gold);
            padding: 8px 18px;
            border-radius: 10px;
            font-size: 1.2rem;
        }

        .absences {
            background: #fff5f5;
            border: 1px dashed var(--red);
            padding: 15px;
            border-radius: 10px;
            margin-top: 15px;
            font-weight: 700;
            color: #900;
            text-align: center;
        }

        /* بطاقة التحفيز التفاعلية */
        .chant-box {
            background: linear-gradient(135deg, #121212, #2b0000);
            color: var(--white);
            border-radius: 14px;
            padding: 24px;
            text-align: center;
        }

        .chant-text {
            font-size: 1.35rem;
            font-weight: 900;
            color: var(--gold);
            margin-bottom: 14px;
            min-height: 44px;
        }

        .chant-btn {
            background: var(--red);
            color: var(--white);
            border: 2px solid var(--white);
            padding: 10px 24px;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 700;
            cursor: pointer;
        }

        /* معرض الصور */
        .gallery-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
            gap: 18px;
        }

        .photo-card {
            background: var(--gray);
            border-radius: 12px;
            overflow: hidden;
            border-bottom: 4px solid var(--red);
        }

        .photo-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            display: block;
            background: #1a1a1a;
        }

        .photo-card p {
            padding: 12px;
            font-weight: 700;
            text-align: center;
        }

        /* الفيديوهات */
        .video-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 18px;
        }

        .video-box {
            background: #121212;
            border-radius: 12px;
            overflow: hidden;
            color: var(--white);
        }

        .video-frame {
            position: relative;
            padding-bottom: 56.25%;
            height: 0;
        }

        .video-frame iframe {
            position: absolute;
            top: 0;
            right: 0;
            width: 100%;
            height: 100%;
            border: 0;
        }

        .video-box p {
            padding: 12px;
            font-weight: 700;
            text-align: center;
            font-size: 0.98rem;
        }

        /* الجداول والإحصائيات */
        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(170px, 1fr));
            gap: 15px;
            margin-bottom: 24px;
            text-align: center;
        }

        .stat-box {
            background: var(--gray);
            padding: 18px;
            border-radius: 12px;
            border-bottom: 4px solid var(--dark);
        }

        .stat-box.zamalek-win {
            background: #fff0f0;
            border-bottom-color: var(--red);
        }

        .stat-box h4 {
            font-size: 2.1rem;
            font-weight: 900;
            color: var(--red);
        }

        .table-wrap {
            overflow-x: auto;
        }

        table {
            width: 100%;
            min-width: 520px;
            border-collapse: collapse;
            margin-top: 10px;
        }

        th, td {
            padding: 13px 10px;
            text-align: center;
            border-bottom: 1px solid #ddd;
        }

        th {
            background-color: var(--dark);
            color: var(--white);
            font-weight: 700;
        }

        tr.zamalek-row {
            background-color: #fff0f0;
            font-weight: 900;
        }

        .pts-bar {
            background: #e5e5e5;
            height: 10px;
            border-radius: 99px;
            overflow: hidden;
            min-width: 90px;
        }

        .pts-fill {
            height: 100%;
            background: var(--dark);
        }

        tr.zamalek-row .pts-fill {
            background: var(--red);
        }

        .win-tag {
            background: #198754;
            color: white;
            padding: 4px 10px;
            border-radius: 6px;
            font-size: 0.85rem;
            font-weight: bold;
        }

        footer {
            text-align: center;
            padding: 20px;
            background: var(--dark);
            color: var(--white);
            margin-top: 36px;
            font-size: 0.95rem;
        }
    </style>
</head>
<body>

    <header>
        <div class="two-lines"></div>
        <div class="club-crest">
            <img src="images/zamalek-logo.png" alt="شعار نادي الزمالك" onerror="this.style.display='none'; this.parentElement.textContent='🏹';">
        </div>
        <h1>نادي <span>الزمالك</span> الرياضي</h1>
        <p>الملكي • مدرسة الفن والهندسة • 1911</p>
    </header>

    <section class="hero">
        <h2>"الزمالك بيعمل اللي مبيتعملش في الأفلام!" 🏹⚪🔴</h2>
        <p>
            معدن الأبطال يظهر وقت الشدائد.. ورغم كل الغيابات والظروف،
            الفارس الأبيض نازل الملعب بعزيمة لا تُقهر وبدعم جماهيره العظيمة!
        </p>
        <div class="badge">الزمالك بمن حضر والغائب موجود في القلب 🔥</div>
    </section>

    <div class="container">
        <!-- كارت المباراة -->
        <div class="card">


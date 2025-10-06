# ZGool
جدوال مباريات 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ZGool - جدول مباريات اليوم</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        /* الخطوط */
        body {
            font-family: 'Cairo', sans-serif;
            margin: 0;
            padding: 0;
            background-color: #121212; /* خلفية داكنة جداً */
            color: #e0e0e0; /* لون النص الفاتح */
            text-align: right;
            direction: rtl; /* دعم اللغة العربية */
        }
        .container {
            max-width: 900px;
            margin: 30px auto;
            background: #1e1e1e; /* خلفية أغمق للكونتينر */
            border-radius: 15px;
            box-shadow: 0 8px 30px rgba(0, 0, 0, 0.5); /* ظل أعمق */
            overflow: hidden;
            border: 1px solid #333; /* حدود خفيفة */
        }
        h1 {
            text-align: center;
            color: #00bcd4; /* لون أزرق سماوي جذاب لاسم التطبيق */
            padding-top: 25px;
            margin-bottom: 25px;
            font-size: 2.5em;
            font-weight: 700;
        }
        h1 span {
            color: #e0e0e0;
        }
        
        /* تصميم التبويبات (Tabs) */
        .tabs {
            display: flex;
            justify-content: space-around;
            border-bottom: 1px solid #333; /* خط فاصل خفيف */
            background-color: #2a2a2a; /* خلفية أغمق للتبويبات */
            padding: 5px 0;
        }
        .tab-button {
            flex-grow: 1;
            padding: 15px 10px;
            text-align: center;
            cursor: pointer;
            border: none;
            background: none;
            font-size: 1.1em;
            font-weight: 600;
            color: #aaa; /* لون رمادي للنص */
            transition: color 0.3s, border-bottom 0.3s, background-color 0.3s;
            border-radius: 8px;
            margin: 0 5px;
        }
        .tab-button:hover {
            color: #00bcd4; /* أزرق سماوي عند التمرير */
            background-color: #3a3a3a;
        }
        .tab-button.active {
            color: #00bcd4; /* أزرق سماوي للنشط */
            border-bottom: 3px solid #00bcd4;
            background-color: #333; /* خلفية خفيفة للنشط */
            box-shadow: 0 2px 5px rgba(0, 188, 212, 0.2); /* ظل خفيف للنشط */
        }

        /* تصميم المباريات */
        .matches-content {
            padding: 20px;
        }
        .match {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 18px;
            margin-bottom: 12px;
            border-radius: 10px;
            background-color: #2a2a2a; /* خلفية داكنة للمباراة */
            box-shadow: 0 3px 10px rgba(0, 0, 0, 0.3); /* ظل داكن */
            transition: transform 0.2s, background-color 0.2s;
            border: 1px solid #3a3a3a;
        }
        .match:hover {
            transform: translateY(-3px);
            background-color: #3a3a3a; /* أغمق عند التمرير */
        }
        
        /* ألوان الحدود الجانبية حسب حالة المباراة */
        .LIVE { border-right: 5px solid #ff4d4f; } /* أحمر فاتح للمباشرة */
        .FINISHED { border-right: 5px solid #4caf50; } /* أخضر للمنتهية */
        .SCHEDULED { border-right: 5px solid #00bcd4; } /* أزرق سماوي للقادمة */

        .score {
            font-size: 1.6em;
            font-weight: 700;
            color: #00bcd4; /* أزرق سماوي للنتيجة */
            margin: 0 20px;
            width: 80px; /* لتوسيط النتيجة */
            text-align: center;
        }
        .team {
            font-weight: 600;
            color: #e0e0e0;
            flex: 1;
            text-align: right;
            font-size: 1.1em;
        }
        .team.away {
            text-align: left;
        }
        .status {
            width: 150px; /* عرض ثابت لحالة المباراة */
            text-align: center;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
        }
        .status-text {
            font-size: 0.9em;
            font-weight: bold;
            padding: 5px 10px;
            border-radius: 6px;
            white-space: nowrap; /* منع انقسام النص */
        }
        .LIVE .status-text { background-color: #ff4d4f; color: white; animation: pulse_dark 1.5s infinite; } /* أحمر للمباشرة */
        .FINISHED .status-text { background-color: #4caf50; color: white; } /* أخضر للمنتهية */
        .SCHEDULED .status-text { background-color: #00bcd4; color: white; } /* أزرق سماوي للقادمة */

        /* تأثير النبض للمباراة المباشرة */
        @keyframes pulse_dark {
            0% { box-shadow: 0 0 0 0 rgba(255, 77, 79, 0.4); }
            70% { box-shadow: 0 0 0 12px rgba(255, 77, 79, 0); }
            100% { box-shadow: 0 0 0 0 rgba(255, 77, 79, 0); }
        }
        .match-time-sub {
            font-size: 0.8em;
            color: #bbb;
            margin-top: 5px;
        }

        /* رسائل التحميل/الخطأ */
        #loading-message, #error-message {
            text-align: center;
            padding: 20px;
            font-size: 1.1em;
        }
        #loading-message p {
            color: #00bcd4;
        }
        #error-message p {
            color: #ff4d4f;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>ZGool<span></span></h1>

        <div class="tabs">
            <button class="tab-button active" onclick="showMatches('LIVE')">مباشرة</button>
            <button class="tab-button" onclick="showMatches('SCHEDULED')">قادمة</button>
            <button class="tab-button" onclick="showMatches('FINISHED')">منتهية</button>
        </div>

        <div class="matches-content">
            <div id="LIVE-matches"></div>
            <div id="SCHEDULED-matches" style="display: none;"></div>
            <div id="FINISHED-matches" style="display: none;"></div>
            <div id="loading-message"><p>جارٍ تحميل بيانات المباريات...</p></div>
            <div id="error-message" style="display: none;"><p>حدث خطأ في جلب البيانات.</p></div>
        </div>

    </div>

    <script>
        // 🚨 تذكير: يجب تعديل هذا العنوان (API_ENDPOINT) ليتناسب مع خدمة API التي تستخدمها
        const API_KEY = "fa1878fdf31d1169100a48edd799d31dd89cdb8d3999f4fa558d81ce0b70b098"; 
        const API_ENDPOINT = "https://api.example.com/v2/football/schedule"; // 💡 مثال: استبدله بعنوان API الفعلي

        let allMatches = []; // لتخزين جميع المباريات بعد جلبها

        // الدالة المسؤولة عن جلب البيانات
        async function fetchMatches() {
            const loading = document.getElementById('loading-message');
            const errorDiv = document.getElementById('error-message');
            
            loading.style.display = 'block';
            errorDiv.style.display = 'none';
            // مسح المحتويات السابقة
            document.getElementById('LIVE-matches').innerHTML = '';
            document.getElementById('SCHEDULED-matches').innerHTML = '';
            document.getElementById('FINISHED-matches').innerHTML = '';

            try {
                const headers = new Headers();
                headers.append("x-api-key", API_KEY); // قد تحتاج لتغيير "x-api-key" حسب الـ API
                // أو headers.append("Authorization", `Bearer ${API_KEY}`);

                const response = await fetch(API_ENDPOINT, { 
                    method: 'GET',
                    headers: headers
                });

                if (!response.ok) {
                    throw new Error(`فشل في الاتصال: رمز الحالة ${response.status}`);
                }

                const data = await response.json();
                
                // 🚨 هذا الجزء يتطلب التعديل ليناسب هيكل بيانات الـ API الفعلية لديك
                // تأكد من أن أسماء الحقول مثل 'homeTeam', 'awayTeam', 'status', 'homeScore', 'awayScore', 'time'
                // تتطابق مع ما ترجعه الـ API الخاصة بك.
                allMatches = data.matches || [
                    // بيانات وهمية للاختبار في حالة عدم جلب البيانات
                    { id: 1, homeTeam: 'الزمالك', awayTeam: 'الأهلي', status: 'LIVE', homeScore: 1, awayScore: 1, time: 'دقيقة 75' },
                    { id: 2, homeTeam: 'مانشستر يونايتد', awayTeam: 'ليفربول', status: 'FINISHED', homeScore: 3, awayScore: 1, time: 'انتهت' },
                    { id: 3, homeTeam: 'الهلال', awayTeam: 'النصر', status: 'SCHEDULED', homeScore: '-', awayScore: '-', time: 'اليوم 19:30' },
                    { id: 4, homeTeam: 'باريس سان جيرمان', awayTeam: 'مارسيليا', status: 'LIVE', homeScore: 0, awayScore: 0, time: 'دقيقة 10' },
                    { id: 5, homeTeam: 'الاتحاد', awayTeam: 'الشباب', status: 'SCHEDULED', homeScore: '-', awayScore: '-', time: 'غداً 17:00' },
                    { id: 6, homeTeam: 'ريال مدريد', awayTeam: 'برشلونة', status: 'FINISHED', homeScore: 2, awayScore: 2, time: 'انتهت' },
                ]; 

                loading.style.display = 'none';
                renderMatches(); // عرض المباريات بعد جلبها
            } catch (error) {
                loading.style.display = 'none';
                errorDiv.style.display = 'block';
                errorDiv.innerHTML = `<p style="text-align: center; color:#ff4d4f;">❌ ${error.message}. <br>الرجاء التحقق من عنوان API_ENDPOINT وصحة المفتاح.</p>`;
                console.error("Error fetching data:", error);
                
                // عرض البيانات الوهمية لتوضيح الشكل حتى في حالة الفشل
                allMatches = [
                    { id: 1, homeTeam: 'مثال (مباشرة)', awayTeam: 'فشل الاتصال', status: 'LIVE', homeScore: 1, awayScore: 1, time: 'دقيقة 75' },
                    { id: 2, homeTeam: 'مثال (منتهية)', awayTeam: 'فشل الاتصال', status: 'FINISHED', homeScore: 3, awayScore: 1, time: 'انتهت' },
                    { id: 3, homeTeam: 'مثال (قادمة)', awayTeam: 'فشل الاتصال', status: 'SCHEDULED', homeScore: '-', awayScore: '-', time: 'اليوم 19:30' },
                ];
                renderMatches();
            }
        }

        // الدالة لإنشاء عنصر HTML للمباراة
        function createMatchElement(match) {
            return `
                <div class="match ${match.status}">
                    <div class="team">${match.homeTeam}</div>
                    <div class="score">${match.homeScore} - ${match.awayScore}</div>
                    <div class="team away">${match.awayTeam}</div>
                    <div class="status">
                        <span class="status-text">
                            ${match.status === 'LIVE' ? 'مباشرة' : ''}
                            ${match.status === 'FINISHED' ? 'انتهت' : ''}
                            ${match.status === 'SCHEDULED' ? 'قادمة' : ''}
                        </span>
                        <span class="match-time-sub">${match.time}</span>
                    </div>
                </div>
            `;
        }
        
        // الدالة لتقسيم وعرض المباريات في التبويبات المناسبة
        function renderMatches() {
            const liveMatches = allMatches.filter(m => m.status === 'LIVE');
            const scheduledMatches = allMatches.filter(m => m.status === 'SCHEDULED');
            const finishedMatches = allMatches.filter(m => m.status === 'FINISHED');

            document.getElementById('LIVE-matches').innerHTML = liveMatches.length > 0
                ? liveMatches.map(createMatchElement).join('')
                : '<p style="text-align: center; color: #888;">لا توجد مباريات مباشرة حالياً.</p>';

            document.getElementById('SCHEDULED-matches').innerHTML = scheduledMatches.length > 0
                ? scheduledMatches.map(createMatchElement).join('')
                : '<p style="text-align: center; color: #888;">لا توجد مباريات قادمة في الوقت الحالي.</p>';
                
            document.getElementById('FINISHED-matches').innerHTML = finishedMatches.length > 0
                ? finishedMatches.map(createMatchElement).join('')
                : '<p style="text-align: center; color: #888;">لا توجد مباريات منتهية لعرضها.</p>';
            
            showMatches('LIVE'); // عرض التبويب المباشر كافتراضي
        }

        // الدالة للتحكم في التبويبات
        function showMatches(matchType) {
            const contents = ['LIVE-matches', 'SCHEDULED-matches', 'FINISHED-matches'];
            
            contents.forEach(id => {
                document.getElementById(id).style.display = 'none';
            });
            document.getElementById(`${matchType}-matches`).style.display = 'block';

            document.querySelectorAll('.tab-button').forEach(button => {
                button.classList.remove('active');
            });
            document.querySelector(`.tab-button[onclick*='${matchType}']`).classList.add('active');
        }

        // استدعاء الدالة لجلب المباريات عند تحميل الصفحة
        fetchMatches();
    </script>
</body>
</html>

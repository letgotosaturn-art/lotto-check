<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>LottoScan - สแกนตรวจหวย</title>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;600&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
    
    <style>
        :root {
            --bg: #f8f9fa;
            --card: #ffffff;
            --primary: #4834d4;
            --accent: #eb4d4b;
            --text: #2d3436;
        }

        * { box-sizing: border-box; font-family: 'Kanit', sans-serif; }
        
        body { 
            background-color: var(--bg); 
            color: var(--text);
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        .container {
            width: 100%;
            max-width: 420px;
            padding: 20px;
        }

        .main-card {
            background: var(--card);
            border-radius: 25px;
            padding: 40px 30px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.1);
            text-align: center;
        }

        .logo {
            font-size: 3rem;
            margin-bottom: 10px;
        }

        h1 { margin: 0; font-size: 1.8rem; color: var(--primary); }
        p { color: #636e72; margin-bottom: 30px; }

        /* ส่วนแสดงตัวเลข */
        #lottoInput {
            width: 100%;
            padding: 15px;
            font-size: 2.5rem;
            text-align: center;
            letter-spacing: 5px;
            border: 2px solid #dfe6e9;
            border-radius: 15px;
            margin-bottom: 20px;
            color: var(--text);
            font-weight: 600;
        }

        /* ปุ่มต่างๆ */
        .btn-group { display: flex; flex-direction: column; gap: 15px; }

        .btn-scan {
            background: var(--primary);
            color: white;
            border: none;
            padding: 18px;
            border-radius: 15px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .btn-check {
            background: #636e72;
            color: white;
            border: none;
            padding: 12px;
            border-radius: 12px;
            cursor: pointer;
        }

        /* Loading Overlay */
        #loading {
            display: none;
            margin: 20px 0;
        }

        .spinner {
            border: 4px solid rgba(0,0,0,0.1);
            width: 36px;
            height: 36px;
            border-radius: 50%;
            border-left-color: var(--primary);
            animation: spin 1s linear infinite;
            margin: 0 auto 10px;
        }

        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }

        /* ผลลัพธ์ */
        #result {
            margin-top: 25px;
            padding: 20px;
            border-radius: 15px;
            display: none;
            animation: fadeIn 0.5s ease;
        }

        .win { background: #d1f7e6; color: #10ac84; border: 2px solid #10ac84; }
        .lose { background: #ffeaa7; color: #d63031; border: 2px solid #d63031; }

        @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }
    </style>
</head>
<body>

<div class="container">
    <div class="main-card">
        <div class="logo">🎟️</div>
        <h1>Lotto Scan AI</h1>
        <p>ถ่ายรูปสลากเพื่อเช็ครางวัลทันที</p>

        <input type="text" id="lottoInput" maxlength="6" placeholder="000000">

        <div class="btn-group">
            <button class="btn-scan" onclick="document.getElementById('fileInput').click()">
                📸 สแกนรูปถ่าย
            </button>
            <input type="file" id="fileInput" accept="image/*" capture="environment" style="display: none;">
            
            <button class="btn-check" onclick="manualCheck()">
                ตรวจผลด้วยตัวเอง
            </button>
        </div>

        <div id="loading">
            <div class="spinner"></div>
            <small>AI กำลังวิเคราะห์ตัวเลข...</small>
        </div>

        <div id="result"></div>
    </div>
</div>

<script>
    const fileInput = document.getElementById('fileInput');
    const lottoInput = document.getElementById('lottoInput');
    const loading = document.getElementById('loading');
    const resultDiv = document.getElementById('result');

    // 1. ฟังก์ชันสแกนรูปภาพ
    fileInput.addEventListener('change', async (e) => {
        const file = e.target.files[0];
        if (!file) return;

        // แสดงสถานะ Loading
        loading.style.display = 'block';
        resultDiv.style.display = 'none';
        lottoInput.value = "";

        try {
            // สั่ง Tesseract อ่านข้อความ
            const worker = await Tesseract.createWorker('eng');
            const { data: { text } } = await worker.recognize(file);
            await worker.terminate();

            // ใช้ Regex กรองเฉพาะตัวเลข 6 หลัก
            const found = text.match(/\d{6}/);
            
            if (found) {
                lottoInput.value = found[0];
                checkWinning(found[0]); // ตรวจรางวัลทันที
            } else {
                alert("ขออภัย AI มองไม่เห็นเลข 6 หลัก กรุณาลองถ่ายใหม่อีกครั้งครับ");
            }
        } catch (err) {
            console.error(err);
            alert("เกิดข้อผิดพลาดในการประมวลผลภาพ");
        } finally {
            loading.style.display = 'none';
        }
    });

    // 2. ฟังก์ชันตรวจรางวัล (ปุ่มกดเอง)
    function manualCheck() {
        const val = lottoInput.value;
        if (val.length === 6) {
            checkWinning(val);
        } else {
            alert("กรุณากรอกเลขให้ครบ 6 หลัก");
        }
    }

    // 3. Logic ตรวจสอบรางวัล (จำลอง)
    function checkWinning(number) {
        resultDiv.style.display = 'block';
        
        // ข้อมูลจำลอง (ในอนาคตควรดึงจาก API)
        const prize1 = "123456";
        const lastTwo = "56";

        if (number === prize1) {
            resultDiv.className = "win";
            resultDiv.innerHTML = "🏆 ยินดีด้วย! คุณถูกรางวัลที่ 1 <br> รับเงินรางวัล 6,000,000 บาท";
        } else if (number.endsWith(lastTwo)) {
            resultDiv.className = "win";
            resultDiv.innerHTML = "🎊 ถูกรางวัลเลขท้าย 2 ตัว! <br> รับเงินรางวัล 2,000 บาท";
        } else {
            resultDiv.className = "lose";
            resultDiv.innerHTML = "เสียใจด้วยครับ งวดนี้คุณไม่ถูกรางวัล 🥺";
        }
    }
</script>

</body>
</html>

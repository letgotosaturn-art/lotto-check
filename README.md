<!DOCTYPE html>
<html lang="th">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Thai Lotto Scan - ตรวจหวยไทยจริง</title>
    <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;600&display=swap" rel="stylesheet">
    <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>
    <style>
        :root { --primary: #27ae60; --secondary: #2c3e50; --bg: #f4f7f6; }
        body { font-family: 'Kanit', sans-serif; background: var(--bg); display: flex; justify-content: center; padding: 20px; }
        .card { background: white; width: 100%; max-width: 450px; border-radius: 20px; padding: 25px; box-shadow: 0 10px 25px rgba(0,0,0,0.1); text-align: center; }
        .header { background: var(--primary); color: white; padding: 20px; border-radius: 15px; margin-bottom: 20px; }
        input { width: 100%; padding: 15px; font-size: 2rem; text-align: center; border: 2px solid #ddd; border-radius: 12px; margin: 15px 0; letter-spacing: 5px; }
        .btn-scan { background: #e67e22; color: white; border: none; padding: 15px; width: 100%; border-radius: 12px; font-size: 1.1rem; cursor: pointer; margin-bottom: 10px; }
        .btn-check { background: var(--secondary); color: white; border: none; padding: 15px; width: 100%; border-radius: 12px; font-size: 1.1rem; cursor: pointer; }
        #loading { display: none; margin: 15px 0; color: #666; }
        .result-area { margin-top: 20px; padding: 20px; border-radius: 15px; display: none; font-size: 1.2rem; font-weight: bold; }
        .win { background: #d4edda; color: #155724; border: 2px solid #c3e6cb; }
        .lose { background: #f8d7da; color: #721c24; border: 2px solid #f5c6cb; }
        .spinner { border: 4px solid #f3f3f3; border-top: 4px solid #e67e22; border-radius: 50%; width: 30px; height: 30px; animation: spin 1s linear infinite; margin: 0 auto 10px; }
        @keyframes spin { 0% { transform: rotate(0deg); } 100% { transform: rotate(360deg); } }
    </style>
</head>
<body>

<div class="card">
    <div class="header">
        <h2 style="margin:0">🇹🇭 ตรวจหวยไทยจริง</h2>
        <small id="lottoDate">กำลังโหลดข้อมูลงวดล่าสุด...</small>
    </div>

    <input type="text" id="lottoInput" maxlength="6" placeholder="000000">

    <button class="btn-scan" onclick="document.getElementById('fileInput').click()">📸 ถ่ายรูปสแกนเลข</button>
    <input type="file" id="fileInput" accept="image/*" capture="environment" style="display: none;">
    
    <button class="btn-check" onclick="checkThaiLotto()">ตรวจรางวัล</button>

    <div id="loading">
        <div class="spinner"></div>
        <span id="loadText">กำลังตรวจผล...</span>
    </div>

    <div id="result" class="result-area"></div>
</div>

<script>
    let winningData = null;

    // 1. ดึงข้อมูลหวยไทยจาก API เมื่อเปิดหน้าเว็บ
    async function fetchLottoData() {
        try {
            // ใช้ API จาก Thai Gold หรือแหล่ง Open Source
            const response = await fetch('https://lotto.api.rayriffy.com/latest');
            const json = await response.json();
            winningData = json.response;
            document.getElementById('lottoDate').innerText = "งวดประจำวันที่: " + winningData.date;
        } catch (error) {
            document.getElementById('lottoDate').innerText = "โหลดข้อมูลล้มเหลว กรุณารีเฟรชหน้าเว็บ";
        }
    }
    fetchLottoData();

    // 2. ระบบสแกนรูปภาพ
    document.getElementById('fileInput').addEventListener('change', async (e) => {
        const file = e.target.files[0];
        if (!file) return;

        document.getElementById('loading').style.display = 'block';
        document.getElementById('loadText').innerText = "AI กำลังอ่านเลข...";
        
        try {
            const worker = await Tesseract.createWorker('eng');
            const { data: { text } } = await worker.recognize(file);
            await worker.terminate();
            const found = text.match(/\d{6}/);
            if (found) {
                document.getElementById('lottoInput').value = found[0];
                checkThaiLotto();
            } else {
                alert("ไม่พบเลข 6 หลักบนสลาก ลองถ่ายใหม่ชัดๆ นะครับ");
            }
        } catch (e) { alert("สแกนผิดพลาด"); }
        document.getElementById('loading').style.display = 'none';
    });

    // 3. ฟังก์ชันตรวจรางวัลกับข้อมูลจริง
    function checkThaiLotto() {
        if (!winningData) {
            alert("ข้อมูลหวยยังไม่โหลด กรุณารอครู่เดียวครับ");
            return;
        }

        const myNum = document.getElementById('lottoInput').value;
        if (myNum.length !== 6) {
            alert("กรุณากรอกเลขให้ครบ 6 หลัก");
            return;
        }

        const resultDiv = document.getElementById('result');
        resultDiv.style.display = 'block';
        resultDiv.className = "result-area";

        let isWin = false;
        let prizeName = "";

        // เช็ครางวัลที่ 1
        if (myNum === winningData.prizes[0].number[0]) {
            isWin = true;
            prizeName = "รางวัลที่ 1! (6 ล้านบาท)";
        } 
        // เช็คเลขท้าย 2 ตัว
        else if (myNum.endsWith(winningData.runningNumbers[2].number[0])) {
            isWin = true;
            prizeName = "เลขท้าย 2 ตัว!";
        }
        // เช็คเลขท้าย 3 ตัว (ลูปเช็คเพราะมี 2 รางวัล)
        else if (winningData.runningNumbers[1].number.includes(myNum.substring(3))) {
            isWin = true;
            prizeName = "เลขท้าย 3 ตัว!";
        }
        // เช็คเลขหน้า 3 ตัว
        else if (winningData.runningNumbers[0].number.includes(myNum.substring(0, 3))) {
            isWin = true;
            prizeName = "เลขหน้า 3 ตัว!";
        }

        if (isWin) {
            resultDiv.classList.add('win');
            resultDiv.innerHTML = `🎊 ยินดีด้วย!! <br> คุณถูก${prizeName}`;
        } else {
            resultDiv.classList.add('lose');
            resultDiv.innerHTML = "🥺 เสียใจด้วย งวดนี้ยังไม่ถูกครับ";
        }
    }
</script>

</body>
</html>

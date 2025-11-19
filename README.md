# upgraded-dollop
index.html
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8"/>
    <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
    <title>실시간 대기질 환경정보 페이지</title>
    <style>
        body { font-family: 'Noto Sans KR', sans-serif; margin:0; padding:0; background:#f4f9f4; }
        header { background:#2f855a; color:white; padding:20px; text-align:center; }
        .container { width:90%; max-width:700px; margin:30px auto; }
        .card {
            background:white; padding:20px; border-radius:12px;
            box-shadow:0 4px 12px rgba(0,0,0,0.1); margin-bottom:20px;
        }
        .aqi-box { text-align:center; padding:20px; border-radius:10px; color:white; font-size:1.4em; }
        .good { background:#2ecc71; }
        .moderate { background:#f1c40f; }
        .bad { background:#e67e22; }
        .verybad { background:#e74c3c; }
        button {
            display:block; width:100%; padding:12px; margin-top:10px;
            border:none; background:#2f855a; color:white; border-radius:8px; cursor:pointer;
        }
        footer { text-align:center; margin:30px 0; color:#666; font-size:0.9em; }
    </style>
</head>
<body>

<header>
    <h1>실시간 미세먼지·기후 정보</h1>
    <p>오늘 우리 지역의 대기 상태를 한눈에 확인하세요.</p>
</header>

<div class="container">

    <div class="card">
        <h2>📍 현재 지역 AQI</h2>
        <div id="aqiBox" class="aqi-box">데이터 불러오는 중...</div>
        <button onclick="loadAQI()">🔄 데이터 새로고침</button>
    </div>

    <div class="card">
        <h2>🧭 오늘의 행동 가이드</h2>
        <p id="guideText">-</p>
    </div>

    <div class="card">
        <h2>🌱 환경 보호 실천 미션</h2>
        <ul>
            <li>🚴‍♂️ 오늘은 가능한 대중교통 이용하기</li>
            <li>💡 사용하지 않는 전자기기 플러그 뽑기</li>
            <li>🌱 일주일에 한 번 채식 식단 도전</li>
        </ul>
    </div>

</div>

<footer>
    © 2025 환경 정보 웹페이지 | 제작: (본인이름)
</footer>

<script>
function loadAQI() {
    // 실제 API를 넣을 수도 있지만, 시연용으로 임시값 넣음
    const sampleAQI = Math.floor(Math.random() * 200); // 0~200 랜덤
    const box = document.getElementById("aqiBox");
    const guide = document.getElementById("guideText");

    let level = "";
    if(sampleAQI <= 50) {
        box.className = "aqi-box good";
        level = "좋음";
        guide.innerText = "야외 활동하기 좋은 날입니다!";
    } else if(sampleAQI <= 100) {
        box.className = "aqi-box moderate";
        level = "보통";
        guide.innerText = "가벼운 외출은 괜찮습니다.";
    } else if(sampleAQI <= 150) {
        box.className = "aqi-box bad";
        level = "나쁨";
        guide.innerText = "마스크 착용을 권장합니다.";
    } else {
        box.className = "aqi-box verybad";
        level = "매우 나쁨";
        guide.innerText = "외출을 자제하고 실내 활동을 추천합니다.";
    }

    box.innerText = `AQI ${sampleAQI} / ${level}`;
}

loadAQI();
</script>

</body>
</html>

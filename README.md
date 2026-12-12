# Christmas-10A4
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Noel Lớp Mình - Trao Quà Trao Yêu Thương 🎄</title>
  <style>
    :root {
      --primary: #c41e3a;
      --secondary: #165b33;
      --gold: #f8b229;
      --bg: #0b1d3a;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background: linear-gradient(180deg, var(--bg) 0%, #1a365d 100%);
      color: #fff;
      min-height: 100vh;
      overflow-x: hidden;
      text-align: center;
      position: relative;
    }
    /* Hiệu ứng tuyết rơi */
    canvas#snow {
      position: fixed;
      top: 0;
      left: 0;
      pointer-events: none;
      z-index: 10;
    }
    header {
      padding: 40px 20px 20px;
    }
    h1 {
      font-size: 2.4rem;
      color: #ffeb3b;
      text-shadow: 0 0 10px rgba(255,235,59,0.5);
      margin-bottom: 8px;
    }
    .countdown {
      font-size: 1.1rem;
      color: #e2e8f0;
      margin-bottom: 25px;
    }
    .container {
      max-width: 650px;
      margin: 0 auto;
      padding: 0 20px 60px;
    }
    .card {
      background: rgba(255, 255, 255, 0.1);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(255, 255, 255, 0.2);
      border-radius: 16px;
      padding: 24px;
      margin-bottom: 25px;
      box-shadow: 0 8px 32px rgba(0,0,0,0.3);
    }
    .card h2 {
      color: var(--gold);
      margin-bottom: 16px;
      font-size: 1.5rem;
    }
    input, textarea, select {
      width: 100%;
      padding: 12px 14px;
      border-radius: 8px;
      border: 1px solid #ccc;
      margin-bottom: 12px;
      font-size: 1rem;
    }
    button {
      background: linear-gradient(135deg, var(--primary), #e53e3e);
      color: white;
      border: none;
      padding: 12px 24px;
      font-size: 1.1rem;
      font-weight: bold;
      border-radius: 30px;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    button:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 15px rgba(196, 30, 58, 0.6);
    }
    /* Hộp quà */
    .gift-box {
      font-size: 80px;
      cursor: pointer;
      display: inline-block;
      transition: transform 0.3s;
      user-select: none;
      margin: 15px 0;
    }
    .gift-box:hover {
      transform: scale(1.15) rotate(5deg);
    }
    .result-popup {
      background: #fff;
      color: #333;
      padding: 20px;
      border-radius: 12px;
      margin-top: 15px;
      display: none;
      animation: popIn 0.3s ease;
    }
    @keyframes popIn {
      from { transform: scale(0.8); opacity: 0; }
      to { transform: scale(1); opacity: 1; }
    }
  </style>
</head>
<body>
  <canvas id="snow"></canvas>

  <header>
    <h1>🎄 Giáng Sinh Lớp Chúng Mình 🎅</h1>
    <p class="countdown" id="countdown">Đang tính thời gian tới Noel...</p>
  </header>

  <div class="container">
    <!-- Phần bốc quà bí mật -->
    <div class="card">
      <h2>🎁 Bốc Thăm Quà Tặng Bí Mật</h2>
      <p style="margin-bottom: 15px; font-size: 0.95rem;">
        Bấm vào hộp quà thần kỳ bên dưới để nhận lời chúc và nhiệm vụ bí mật!
      </p>
      <div class="gift-box" id="gift" onclick="openGift()">🎁</div>
      <div class="result-popup" id="giftResult">
        <h3 id="giftTitle" style="color: #c41e3a; margin-bottom: 8px;"></h3>
        <p id="giftMessage"></p>
      </div>
    </div>

    <!-- Danh sách Wishlist / Gợi ý quà tặng -->
    <div class="card">
      <h2>📝 Gửi Điều Ước Giáng Sinh</h2>
      <p style="font-size: 0.9rem; margin-bottom: 12px; opacity: 0.9;">
        Viết món quà nhỏ bạn thích (ví dụ: tất Noel, móc khóa, sổ tay, socola...)
      </p>
      <input type="text" id="studentName" placeholder="Tên của bạn..." />
      <input type="text" id="wishInput" placeholder="Món quà bạn mong muốn nhận..." />
      <button onclick="addWish()">Gửi Lên Bảng Điều Ước</button>

      <div id="wishList" style="margin-top: 20px; text-align: left;"></div>
    </div>
  </div>

  <script>
    // 1. Đồng hồ đếm ngược Noel
    function updateCountdown() {
      const now = new Date();
      const currentYear = now.getFullYear();
      let xmas = new Date(currentYear, 11, 25); // 25/12
      if (now > xmas) xmas = new Date(currentYear + 1, 11, 25);
      
      const diff = xmas - now;
      const days = Math.floor(diff / (1000 * 60 * 60 * 24));
      const hours = Math.floor((diff / (1000 * 60 * 60)) % 24);
      const mins = Math.floor((diff / 1000 / 60) % 60);
      document.getElementById('countdown').innerText = 
        `Còn ${days} ngày ${hours} giờ ${mins} phút nữa là đến Giáng sinh!`;
    }
    setInterval(updateCountdown, 60000);
    updateCountdown();

    // 2. Mở hộp quà bí mật
    const surprises = [
      { title: "🌟 Lời chúc an lành", msg: "Chúc bạn có một mùa Giáng sinh ấm áp, vui vẻ và đạt điểm cao trong kỳ thi sắp tới!" },
      { title: "🍫 Nhiệm vụ ngọt ngào", msg: "Bạn hãy tặng một viên kẹo hoặc nói một lời chúc bất ngờ với người ngồi bên trái bạn nhé!" },
      { title: "☕ Ấm áp mùa đông", msg: "Chúc bạn luôn giữ nụ cười thật tươi và nhận được thật nhiều món quà dễ thương!" },
      { title: "🎁 Thông điệp may mắn", msg: "Người bạn bốc thăm tặng quà sẽ vô cùng hạnh phúc khi nhận được món quà chu đáo từ bạn." }
    ];

    function openGift() {
      const giftEl = document.getElementById('gift');
      const resEl = document.getElementById('giftResult');
      giftEl.innerText = "🎉";
      const random = surprises[Math.floor(Math.random() * surprises.length)];
      document.getElementById('giftTitle').innerText = random.title;
      document.getElementById('giftMessage').innerText = random.msg;
      resEl.style.display = 'block';
    }

    // 3. Wishlist lưu tạm thời
    function addWish() {
      const name = document.getElementById('studentName').value.trim();
      const wish = document.getElementById('wishInput').value.trim();
      if (!name || !wish) return alert('Vui lòng nhập cả tên và điều ước nhé!');

      const item = document.createElement('div');
      item.style.padding = '8px 12px';
      item.style.background = 'rgba(255,255,255,0.15)';
      item.style.borderRadius = '6px';
      item.style.marginBottom = '8px';
      item.innerHTML = `<strong>${name}:</strong> ${wish}`;

      document.getElementById('wishList').prepend(item);
      document.getElementById('studentName').value = '';
      document.getElementById('wishInput').value = '';
    }

    // 4. Hiệu ứng Canvas tuyết rơi
    const canvas = document.getElementById('snow');
    const ctx = canvas.getContext('2d');
    let width = canvas.width = window.innerWidth;
    let height = canvas.height = window.innerHeight;
    const flakes = Array.from({ length: 70 }, () => ({
      x: Math.random() * width,
      y: Math.random() * height,
      r: Math.random() * 3 + 1,
      d: Math.random() + 0.5
    }));

    function drawSnow() {
      ctx.clearRect(0, 0, width, height);
      ctx.fillStyle = "rgba(255, 255, 255, 0.8)";
      ctx.beginPath();
      for (let f of flakes) {
        ctx.moveTo(f.x, f.y);
        ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2, true);
      }
      ctx.fill();
      for (let f of flakes) {
        f.y += f.d * 1.2;
        f.x += Math.sin(f.y / 30) * 0.5;
        if (f.y > height) { f.y = 0; f.x = Math.random() * width; }
      }
      requestAnimationFrame(drawSnow);
    }
    window.addEventListener('resize', () => {
      width = canvas.width = window.innerWidth;
      height = canvas.height = window.innerHeight;
    });
    drawSnow();
  </script>
</body>
</html>

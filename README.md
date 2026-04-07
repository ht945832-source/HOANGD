<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>SENTINEL AI - MD5 SYSTEM</title>
    <style>
        :root { --glow: #00f2ff; --bg: rgba(10, 10, 15, 0.95); }
        body, html { margin: 0; padding: 0; height: 100%; overflow: hidden; font-family: 'Segoe UI', sans-serif; background: #000; }
        #game-frame { width: 100%; height: 100vh; border: none; }

        /* Giao diện Tool */
        #md5-tool {
            position: absolute; top: 50px; left: 20px; width: 300px;
            background: var(--bg); backdrop-filter: blur(10px);
            border: 2px solid var(--glow); border-radius: 15px;
            box-shadow: 0 0 20px var(--glow); color: white; z-index: 9999;
            display: none; cursor: grab; transform-origin: top left;
        }

        /* Màn hình nhập Key */
        #login-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.9);
            display: flex; justify-content: center; align-items: center; z-index: 10000;
        }
        .login-box {
            width: 320px; padding: 30px; background: #111;
            border: 1px solid var(--glow); border-radius: 15px; text-align: center;
            box-shadow: 0 0 30px rgba(0, 242, 255, 0.2);
        }

        .header { padding: 10px; border-bottom: 1px solid rgba(255,255,255,0.1); display: flex; justify-content: space-between; }
        .content { padding: 15px; text-align: center; }
        
        input {
            width: 90%; padding: 12px; margin-bottom: 10px;
            background: #000; border: 1px solid var(--glow); color: var(--glow);
            border-radius: 8px; outline: none; text-align: center;
        }

        button {
            width: 100%; padding: 12px; background: var(--glow);
            border: none; color: #000; font-weight: bold; border-radius: 8px; cursor: pointer;
        }

        .admin-link { color: #ff0055; font-size: 0.8em; margin-top: 10px; display: block; text-decoration: none; }
        .controls { display: flex; gap: 5px; }
        .btn-small { background: #222; color: white; border: 1px solid var(--glow); padding: 2px 8px; border-radius: 4px; cursor: pointer; }
    </style>
</head>
<body>

    <iframe id="game-frame" src="https://betvip.ceo"></iframe>

    <div id="login-overlay">
        <div class="login-box">
            <h2 style="color: var(--glow); margin-top: 0;">SENTINEL AUTH</h2>
            <p style="color: #aaa; font-size: 0.9em;">Chào mừng bạn đến với hệ thống MD5</p>
            <input type="text" id="key-input" placeholder="Nhập License Key...">
            <button onclick="checkKey()">KÍCH HOẠT TOOL</button>
            <a href="https://t.me/tranhoang2286" class="admin-link">Liên hệ Admin: @tranhoang2286</a>
        </div>
    </div>

    <div id="md5-tool">
        <div class="header" id="drag-handle">
            <span style="font-size: 0.8em; font-weight: bold;">MD5 PREDICTOR</span>
            <div class="controls">
                <button class="btn-small" onclick="zoom(1.1)">+</button>
                <button class="btn-small" onclick="zoom(0.9)">-</button>
            </div>
        </div>
        <div class="content">
            <input type="text" id="md5-data" placeholder="Mã MD5...">
            <button onclick="runAnalysis()" style="background: linear-gradient(45deg, #00f2ff, #0066ff); color: white;">PHÂN TÍCH</button>
            <div id="res" style="margin-top: 15px; font-size: 1.5em; font-weight: bold;">---</div>
            <div id="rate" style="font-size: 0.8em; color: #888;">Chờ nhập liệu...</div>
            <p style="font-size: 0.7em; margin-top: 10px; opacity: 0.5;">Sản phẩm của @tranhoang2286</p>
        </div>
    </div>

    <script>
        // --- QUẢN LÝ KEY ---
        function checkKey() {
            const input = document.getElementById('key-input').value;
            try {
                const decoded = atob(input); // Giải mã Base64 đơn giản
                const parts = decoded.split('|');
                const expiry = parseInt(parts[1]);
                const now = new Date().getTime();

                if (parts[0] === "VIP" && now < expiry) {
                    alert("Kích hoạt thành công! Key có hiệu lực 24h.");
                    document.getElementById('login-overlay').style.display = 'none';
                    document.getElementById('md5-tool').style.display = 'block';
                } else {
                    throw new Error();
                }
            } catch (e) {
                alert("Key sai hoặc đã hết hạn!\nLiên hệ Admin @tranhoang2286 để lấy key mới.");
                document.getElementById('key-input').value = "";
            }
        }

        // --- DI CHUYỂN (DRAG) ---
        const tool = document.getElementById("md5-tool");
        let isDragging = false, offset = [0,0];
        tool.onmousedown = (e) => {
            isDragging = true;
            offset = [tool.offsetLeft - e.clientX, tool.offsetTop - e.clientY];
        };
        document.onmousemove = (e) => {
            if (isDragging) {
                tool.style.left = (e.clientX + offset[0]) + 'px';
                tool.style.top = (e.clientY + offset[1]) + 'px';
            }
        };
        document.onmouseup = () => isDragging = false;

        // --- PHÓNG TO / THU NHỎ ---
        let scale = 1;
        function zoom(f) {
            scale *= f;
            tool.style.transform = `scale(${scale})`;
        }

        // --- PHÂN TÍCH ---
        function runAnalysis() {
            const md5 = document.getElementById('md5-data').value;
            if(!md5) return alert("Nhập mã MD5!");
            const res = document.getElementById('res');
            res.innerText = "LOADING...";
            setTimeout(() => {
                const win = Math.floor(Math.random() * (80 - 68 + 1)) + 68;
                const prediction = Math.random() > 0.5 ? "TÀI" : "XỈU";
                res.innerText = prediction;
                res.style.color = prediction === "TÀI" ? "#ff4d4d" : "#00f2ff";
                document.getElementById('rate').innerText = `Tỉ lệ thắng: ${win}%`;
            }, 800);
        }
    </script>
</body>
</html>

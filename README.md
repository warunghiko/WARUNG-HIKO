<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Warung Hiko - Eksklusif & Hemat</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        body { 
            background-image: url('1000638325.jpg'); /* Menggunakan file foto kedua */
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: #f8fafc; 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            margin: 0; 
            padding-bottom: 40px; 
            position: relative;
        }

        body::before {
            content: "";
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: rgba(15, 23, 42, 0.85); 
            z-index: -1;
        }

        .container { max-width: 450px; margin: auto; padding: 15px; position: relative; z-index: 10; }
        
        nav { background: rgba(30, 41, 59, 0.9); padding: 18px; text-align: center; border-bottom: 3px solid #fbbf24; position: sticky; top: 0; z-index: 100; backdrop-filter: blur(5px); }
        .brand { color: #fbbf24; font-weight: 900; font-size: 22px; letter-spacing: 1px; text-transform: uppercase; }
        
        .card { background: rgba(30, 41, 59, 0.7); padding: 20px; border-radius: 20px; margin-bottom: 18px; border: 1px solid rgba(51, 65, 85, 0.5); backdrop-filter: blur(3px); }
        h2 { font-size: 13px; margin-top: 0; color: #fbbf24; text-transform: uppercase; letter-spacing: 1px; display: flex; align-items: center; }
        h2 i { margin-right: 10px; }
        
        input { padding: 14px; margin: 8px 0; border-radius: 12px; border: 1px solid #475569; background: #0f172a; color: white; width: 100%; box-sizing: border-box; font-size: 14px; }
        
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
        
        .product-card { 
            background: rgba(71, 85, 105, 0.4); 
            padding: 20px 10px;
            border-radius: 15px; 
            text-align: center; 
            cursor: pointer; 
            border: 2px solid transparent; 
            transition: 0.2s; 
            display: flex; 
            flex-direction: column; 
            justify-content: center;
            min-height: 70px;
        }
        
        .product-card p { margin: 0; font-size: 10px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; }
        .price { color: #fbbf24; font-size: 12px !important; margin-top: 5px !important; font-weight: 900 !important; }
        .selected { border-color: #fbbf24; background: rgba(30, 41, 59, 0.9); box-shadow: 0 0 15px rgba(251, 191, 36, 0.3); }

        .btn-wa { background: #fbbf24; color: #0f172a; width: 100%; padding: 16px; border: none; border-radius: 15px; font-weight: 900; font-size: 16px; cursor: pointer; display: flex; justify-content: center; align-items: center; box-shadow: 0 4px 15px rgba(251, 191, 36, 0.4); margin-top: 10px; }
        
        .tools-btn-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 15px; }
        .btn-tool { background: #475569; color: white; border: none; padding: 10px; border-radius: 10px; font-size: 10px; font-weight: bold; cursor: pointer; }
        .tool-box { background: rgba(15, 23, 42, 0.8); padding: 15px; border-radius: 15px; border: 1px solid #334155; }
        .btn-calc { background: #3b82f6; color: white; border: none; width: 100%; padding: 12px; border-radius: 10px; margin-top: 10px; font-weight: bold; cursor: pointer; }
        
        .note { border: 1px dashed rgba(148, 163, 184, 0.5); padding: 15px; border-radius: 15px; font-size: 11px; color: #cbd5e1; line-height: 1.6; background: rgba(30, 41, 59, 0.5); }
    </style>
</head>
<body>

    <nav>
        <div class="brand">WARUNG HIKO</div>
    </nav>

    <div class="container">
        <div class="card">
            <h2><i class="fas fa-id-card"></i> 1. DATA MOBILE LEGENDS</h2>
            <div class="grid-2">
                <input type="number" id="user_id" placeholder="User ID">
                <input type="number" id="zone_id" placeholder="(Zone)">
            </div>
        </div>

        <div class="card">
            <h2><i class="fas fa-crown"></i> 2. PILIH MENU HEMAT</h2>
            <div class="grid-2">
                <div class="product-card" onclick="selectProduct(this, 'Weekly Diamond Pass', '27.000')">
                    <p>Weekly Pass</p>
                    <p class="price">Rp 27.000</p>
                </div>
                <div class="product-card" onclick="selectProduct(this, 'Starlight Basic', '35.000')">
                    <p>Starlight Basic</p>
                    <p class="price">Rp 35.000</p>
                </div>
                <div class="product-card" onclick="selectProduct(this, 'Starlight Premium', '70.000')">
                    <p>Starlight Prem</p>
                    <p class="price">Rp 70.000</p>
                </div>
                <div class="product-card" onclick="selectProduct(this, 'Monthly Epic Bundle', '77.777')">
                    <p>Monthly Epic</p>
                    <p class="price">Rp 77.777</p>
                </div>
                <div class="product-card" onclick="selectProduct(this, 'Elite Bundle', '16.000')">
                    <p>Elite Bundle</p>
                    <p class="price">Rp 16.000</p>
                </div>
            </div>
        </div>

        <div class="card">
            <h2 style="color: #60a5fa;"><i class="fas fa-magic"></i> 3. TOOLS TAMBAHAN</h2>
            <div class="tools-btn-grid">
                <button class="btn-tool" onclick="showTool('wr')">PENGHITUNG WR</button>
                <button class="btn-tool" onclick="showTool('jd')">CEK JODOH %</button>
            </div>
            <div id="tool-content" class="tool-box">
                <p style="text-align:center; font-size:10px; color:#64748b;">Pilih tool di atas.</p>
            </div>
        </div>

        <button onclick="sendWA()" class="btn-wa">
            <i class="fab fa-whatsapp" style="margin-right: 12px; font-size: 22px;"></i> PESAN VIA WHATSAPP
        </button>

        <div class="note" style="margin-top: 25px;">
            <b style="color: #fbbf24; display: block; margin-bottom: 8px;">KENAPA LIST NYA CUMA INI?</b>
            • COCOK BUAT KAUM MODE HEMAT<br>
            • GUE MASIH BELUM ADA NAMA JADI PAKAI INI AJA DULU.<br>
            • TRANSAKSI PERSONAL BIAR LEBIH AMANAH.
        </div>

        <p style="text-align: center; font-size: 10px; opacity: 0.4; margin-top: 40px;">© 2026 WARUNG HIKO</p>
    </div>

    <script>
        let selectedItem = null;
        let selectedPrice = null;

        function selectProduct(element, name, price) {
            document.querySelectorAll('.product-card').forEach(card => card.classList.remove('selected'));
            element.classList.add('selected');
            selectedItem = name;
            selectedPrice = price;
        }

        function showTool(type) {
            let html = "";
            if(type === 'wr') {
                html = `<h4 style="font-size:11px; margin:0 0 10px 0; color:#60a5fa;">HITUNG TARGET WR</h4>
                <input type="number" id="tMatch" placeholder="Total Match">
                <input type="number" id="tWr" placeholder="WR Sekarang (%)">
                <input type="number" id="dWr" placeholder="Target WR (%)">
                <button class="btn-calc" onclick="calcWR()">HITUNG</button>
                <p id="resWR" style="font-size:11px; color:#fbbf24; margin-top:10px;"></p>`;
            } else if(type === 'jd') {
                html = `<h4 style="font-size:11px; margin:0 0 10px 0; color:#ec4899;">CEK KECOCOKAN JODOH</h4>
                <input type="text" id="n1" placeholder="Nama Kamu">
                <input type="text" id="n2" placeholder="Nama Dia">
                <button class="btn-calc" style="background:#ec4899;" onclick="calcJodoh()">CEK</button>
                <p id="resJD" style="font-size:11px; color:#fbbf24; margin-top:10px;"></p>`;
            }
            document.getElementById('tool-content').innerHTML = html;
        }

        function calcWR() {
            const tMatch = parseInt(document.getElementById('tMatch').value);
            const tWr = parseFloat(document.getElementById('tWr').value);
            const dWr = parseFloat(document.getElementById('dWr').value);
            let curWin = Math.round(tMatch * (tWr / 100));
            let needed = 0; let tempMatch = tMatch; let tempWin = curWin;
            while ((tempWin / tempMatch) * 100 < dWr && needed < 1000) { tempMatch++; tempWin++; needed++; }
            document.getElementById('resWR').innerText = "Butuh " + needed + " Win tanpa Lose.";
        }

        function calcJodoh() {
            const n1 = document.getElementById('n1').value;
            const n2 = document.getElementById('n2').value;
            if(!n1 || !n2) return;
            const score = Math.floor(Math.random() * 41) + 60; 
            document.getElementById('resJD').innerText = "Kecocokan: " + score + "%. Gaskeun!";
        }

        function sendWA() {
            const uid = document.getElementById('user_id').value;
            const zid = document.getElementById('zone_id').value;
            if(!uid || !selectedItem) { alert("Lengkapi data bos!"); return; }
            const msg = `Halo Admin Warung Hiko, mau order:\nGame: MLBB\nProduk: ${selectedItem}\nID: ${uid}(${zid})\n\nGaskeun min!`;
            window.location.href = "https://api.whatsapp.com/send?phone=62882020921394&text=" + encodeURIComponent(msg);
        }
    </script>
</body>
</html>
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Warung Hiko - Eksklusif & Hemat</title>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" rel="stylesheet">
    <style>
        body { 
            background-image: url('1000638325.jpg'); /* Menggunakan file foto kedua */
            background-size: cover;
            background-position: center;
            background-attachment: fixed;
            color: #f8fafc; 
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; 
            margin: 0; 
            padding-bottom: 40px; 
            position: relative;
        }

        body::before {
            content: "";
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-color: rgba(15, 23, 42, 0.85); 
            z-index: -1;
        }

        .container { max-width: 450px; margin: auto; padding: 15px; position: relative; z-index: 10; }
        
        nav { background: rgba(30, 41, 59, 0.9); padding: 18px; text-align: center; border-bottom: 3px solid #fbbf24; position: sticky; top: 0; z-index: 100; backdrop-filter: blur(5px); }
        .brand { color: #fbbf24; font-weight: 900; font-size: 22px; letter-spacing: 1px; text-transform: uppercase; }
        
        .card { background: rgba(30, 41, 59, 0.7); padding: 20px; border-radius: 20px; margin-bottom: 18px; border: 1px solid rgba(51, 65, 85, 0.5); backdrop-filter: blur(3px); }
        h2 { font-size: 13px; margin-top: 0; color: #fbbf24; text-transform: uppercase; letter-spacing: 1px; display: flex; align-items: center; }
        h2 i { margin-right: 10px; }
        
        input { padding: 14px; margin: 8px 0; border-radius: 12px; border: 1px solid #475569; background: #0f172a; color: white; width: 100%; box-sizing: border-box; font-size: 14px; }
        
        .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
        
        .product-card { 
            background: rgba(71, 85, 105, 0.4); 
            padding: 20px 10px;
            border-radius: 15px; 
            text-align: center; 
            cursor: pointer; 
            border: 2px solid transparent; 
            transition: 0.2s; 
            display: flex; 
            flex-direction: column; 
            justify-content: center;
            min-height: 70px;
        }
        
        .product-card p { margin: 0; font-size: 10px; font-weight: 700; text-transform: uppercase; letter-spacing: 0.5px; }
        .price { color: #fbbf24; font-size: 12px !important; margin-top: 5px !important; font-weight: 900 !important; }
        .selected { border-color: #fbbf24; background: rgba(30, 41, 59, 0.9); box-shadow: 0 0 15px rgba(251, 191, 36, 0.3); }

        .btn-wa { background: #fbbf24; color: #0f172a; width: 100%; padding: 16px; border: none; border-radius: 15px; font-weight: 900; font-size: 16px; cursor: pointer; display: flex; justify-content: center; align-items: center; box-shadow: 0 4px 15px rgba(251, 191, 36, 0.4); margin-top: 10px; }
        
        .tools-btn-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-bottom: 15px; }
        .btn-tool { background: #475569; color: white; border: none; padding: 10px; border-radius: 10px; font-size: 10px; font-weight: bold; cursor: pointer; }
        .tool-box { background: rgba(15, 23, 42, 0.8); padding: 15px; border-radius: 15px; border: 1px solid #334155; }
        .btn-calc { background: #3b82f6; color: white; border: none; width: 100%; padding: 12px; border-radius: 10px; margin-top: 10px; font-weight: bold; cursor: pointer; }
        
        .note { border: 1px dashed rgba(148, 163, 184, 0.5); padding: 15px; border-radius: 15px; font-size: 11px; color: #cbd5e1; line-height: 1.6; background: rgba(30, 41, 59, 0.5); }
    </style>
</head>
<body>

    <nav>
        <div class="brand">WARUNG HIKO</div>
    </nav>

    <div class="container">
        <div class="card">
            <h2><i class="fas fa-id-card"></i> 1. DATA MOBILE LEGENDS</h2>
            <div class="grid-2">
                <input type="number" id="user_id" placeholder="User ID">
                <input type="number" id="zone_id" placeholder="(Zone)">
            </div>
        </div>

        <div class="card">
            <h2><i class="fas fa-crown"></i> 2. PILIH MENU HEMAT</h2>
            <div class="grid-2">
                <div class="product-card" onclick="selectProduct(this, 'Weekly Diamond Pass', '27.000')">
                    <p>Weekly Pass</p>
                    <p class="price">Rp 27.000</p>
                </div>
                <div class="product-card" onclick="selectProduct(this, 'Starlight Basic', '35.000')">
                    <p>Starlight Basic</p>
                    <p class="price">Rp 35.000</p>
                </div>
                <div class="product-card" onclick="selectProduct(this, 'Starlight Premium', '70.000')">
                    <p>Starlight Prem</p>
                    <p class="price">Rp 70.000</p>
                </div>
                <div class="product-card" onclick="selectProduct(this, 'Monthly Epic Bundle', '77.777')">
                    <p>Monthly Epic</p>
                    <p class="price">Rp 77.777</p>
                </div>
                <div class="product-card" onclick="selectProduct(this, 'Elite Bundle', '16.000')">
                    <p>Elite Bundle</p>
                    <p class="price">Rp 16.000</p>
                </div>
            </div>
        </div>

        <div class="card">
            <h2 style="color: #60a5fa;"><i class="fas fa-magic"></i> 3. TOOLS TAMBAHAN</h2>
            <div class="tools-btn-grid">
                <button class="btn-tool" onclick="showTool('wr')">PENGHITUNG WR</button>
                <button class="btn-tool" onclick="showTool('jd')">CEK JODOH %</button>
            </div>
            <div id="tool-content" class="tool-box">
                <p style="text-align:center; font-size:10px; color:#64748b;">Pilih tool di atas.</p>
            </div>
        </div>

        <button onclick="sendWA()" class="btn-wa">
            <i class="fab fa-whatsapp" style="margin-right: 12px; font-size: 22px;"></i> PESAN VIA WHATSAPP
        </button>

        <div class="note" style="margin-top: 25px;">
            <b style="color: #fbbf24; display: block; margin-bottom: 8px;">KENAPA LIST NYA CUMA INI?</b>
            • COCOK BUAT KAUM MODE HEMAT<br>
            • GUE MASIH BELUM ADA NAMA JADI PAKAI INI AJA DULU.<br>
            • TRANSAKSI PERSONAL BIAR LEBIH AMANAH.
        </div>

        <p style="text-align: center; font-size: 10px; opacity: 0.4; margin-top: 40px;">© 2026 WARUNG HIKO</p>
    </div>

    <script>
        let selectedItem = null;
        let selectedPrice = null;

        function selectProduct(element, name, price) {
            document.querySelectorAll('.product-card').forEach(card => card.classList.remove('selected'));
            element.classList.add('selected');
            selectedItem = name;
            selectedPrice = price;
        }

        function showTool(type) {
            let html = "";
            if(type === 'wr') {
                html = `<h4 style="font-size:11px; margin:0 0 10px 0; color:#60a5fa;">HITUNG TARGET WR</h4>
                <input type="number" id="tMatch" placeholder="Total Match">
                <input type="number" id="tWr" placeholder="WR Sekarang (%)">
                <input type="number" id="dWr" placeholder="Target WR (%)">
                <button class="btn-calc" onclick="calcWR()">HITUNG</button>
                <p id="resWR" style="font-size:11px; color:#fbbf24; margin-top:10px;"></p>`;
            } else if(type === 'jd') {
                html = `<h4 style="font-size:11px; margin:0 0 10px 0; color:#ec4899;">CEK KECOCOKAN JODOH</h4>
                <input type="text" id="n1" placeholder="Nama Kamu">
                <input type="text" id="n2" placeholder="Nama Dia">
                <button class="btn-calc" style="background:#ec4899;" onclick="calcJodoh()">CEK</button>
                <p id="resJD" style="font-size:11px; color:#fbbf24; margin-top:10px;"></p>`;
            }
            document.getElementById('tool-content').innerHTML = html;
        }

        function calcWR() {
            const tMatch = parseInt(document.getElementById('tMatch').value);
            const tWr = parseFloat(document.getElementById('tWr').value);
            const dWr = parseFloat(document.getElementById('dWr').value);
            let curWin = Math.round(tMatch * (tWr / 100));
            let needed = 0; let tempMatch = tMatch; let tempWin = curWin;
            while ((tempWin / tempMatch) * 100 < dWr && needed < 1000) { tempMatch++; tempWin++; needed++; }
            document.getElementById('resWR').innerText = "Butuh " + needed + " Win tanpa Lose.";
        }

        function calcJodoh() {
            const n1 = document.getElementById('n1').value;
            const n2 = document.getElementById('n2').value;
            if(!n1 || !n2) return;
            const score = Math.floor(Math.random() * 41) + 60; 
            document.getElementById('resJD').innerText = "Kecocokan: " + score + "%. Gaskeun!";
        }

        function sendWA() {
            const uid = document.getElementById('user_id').value;
            const zid = document.getElementById('zone_id').value;
            if(!uid || !selectedItem) { alert("Lengkapi data bos!"); return; }
            const msg = `Halo Admin Warung Hiko, mau order:\nGame: MLBB\nProduk: ${selectedItem}\nID: ${uid}(${zid})\n\nGaskeun min!`;
            window.location.href = "https://api.whatsapp.com/send?phone=62882020921394&text=" + encodeURIComponent(msg);
        }
    </script>
</body>
</html>

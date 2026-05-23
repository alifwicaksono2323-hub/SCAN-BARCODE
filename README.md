<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dark Shadow Professional Scanner</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html5-qrcode/2.3.8/html5-qrcode.min.js"></script>
    <style>
        :root {
            --bg-color: #0b0c10;
            --card-bg: #1f2833;
            --primary: #c5a059;
            --neon-red: #ff0055;
            --neon-green: #00ffcc;
            --text-main: #ffffff;
            --text-muted: #c5c6c7;
        }

        body {
            font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-main);
            margin: 0;
            padding: 0;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        header {
            width: 100%;
            padding: 20px 0;
            text-align: center;
            background: #151a21;
            border-bottom: 2px solid var(--neon-red);
            box-shadow: 0 4px 20px rgba(255, 0, 85, 0.2);
        }

        header h1 {
            font-size: 22px;
            font-weight: 900;
            letter-spacing: 3px;
            color: var(--neon-red);
            margin: 0;
        }

        header p {
            font-size: 11px;
            color: var(--text-muted);
            margin: 5px 0 0 0;
            text-transform: uppercase;
        }

        .container {
            width: 100%;
            max-width: 440px;
            padding: 20px;
            box-sizing: border-box;
        }

        /* Box Viewfinder Kamera Custom Berstruktur Rapih */
        .scanner-container {
            position: relative;
            width: 100%;
            height: 280px;
            background: #000;
            border-radius: 14px;
            overflow: hidden;
            border: 2px solid var(--card-bg);
            box-shadow: 0 10px 30px rgba(0,0,0,0.5);
            margin-bottom: 20px;
        }

        /* Ini element video kamera asli */
        #camera-view {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        /* Lapisan UI Kotak Target & Animasi Laser Anti Meleset */
        .overlay {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            pointer-events: none;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .scan-box {
            width: 75%;
            height: 55%;
            border: 2px dashed var(--neon-red);
            border-radius: 8px;
            position: relative;
            box-shadow: 0 0 0 400px rgba(0, 0, 0, 0.5);
        }

        .laser-line {
            width: 100%;
            height: 3px;
            background: var(--neon-red);
            position: absolute;
            top: 0;
            box-shadow: 0 0 12px var(--neon-red);
            animation: scanAnim 2.5s infinite linear;
        }

        @keyframes scanAnim {
            0% { top: 0%; }
            50% { top: 100%; }
            100% { top: 0%; }
        }

        /* Card Informasi Produk yang Elegan */
        .product-card {
            background-color: var(--card-bg);
            border-radius: 14px;
            padding: 18px;
            border-left: 6px solid var(--neon-red);
            box-shadow: 0 8px 25px rgba(0,0,0,0.3);
            display: none;
            animation: fadeIn 0.3s ease-in-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .product-title {
            font-size: 18px;
            font-weight: bold;
            color: #ffffff;
            margin: 0 0 8px 0;
        }

        .product-meta {
            font-size: 14px;
            color: var(--text-muted);
            margin: 5px 0;
        }

        .product-meta span {
            color: var(--neon-green);
            font-weight: 600;
            font-family: monospace;
        }

        .btn-init {
            background: linear-gradient(135deg, var(--neon-red), #b3003b);
            color: #fff;
            border: none;
            padding: 14px 28px;
            font-size: 15px;
            font-weight: bold;
            border-radius: 8px;
            cursor: pointer;
            box-shadow: 0 5px 15px rgba(255, 0, 85, 0.4);
            width: 100%;
            transition: 0.2s;
        }
        .btn-init:active { transform: scale(0.98); }
    </style>
</head>
<body>

    <header>
        <h1>DARK SHADOW SCANNER</h1>
        <p>GitHub Pages Edition • High Precision v2.0, Bngst!</p>
    </header>

    <div class="container">
        <button class="btn-init" id="startBtn">AKTIFKAN KAMERA PEMINDAI</button>

        <div class="scanner-container" id="scannerZone" style="display: none;">
            <div id="camera-view"></div>
            <div class="overlay">
                <div class="scan-box">
                    <div class="laser-line"></div>
                </div>
            </div>
        </div>

        <div class="product-card" id="productCard">
            <p class="product-title" id="pName">Mencari Data Global...</p>
            <p class="product-meta">Brand: <span id="pBrand">-</span></p>
            <p class="product-meta">Barcode: <span id="pCode">-</span></p>
        </div>
    </div>

    <script>
        let html5QrCode;
        let lastBarcode = "";

        document.getElementById('startBtn').addEventListener('click', function() {
            this.style.display = 'none';
            document.getElementById('scannerZone').style.display = 'block';
            
            // Inisialisasi engine di element 'camera-view'
            html5QrCode = new Html5Qrcode("camera-view");
            
            const config = {
                fps: 24, // Frame rate tinggi biar sensornya sensitif gak pake delay
                qrbox: (width, height) => {
                    return { width: Math.floor(width * 0.75), height: Math.floor(height * 0.55) };
                }
            };

            // Paksa sistem nyari kamera belakang otomatis (environment)
            html5QrCode.start(
                { facingMode: "environment" }, 
                config, 
                onScanSuccess
            ).catch(err => {
                alert("Gagal akses kamera! Pastikan lu buka pake HTTPS di GitHub Pages, bngst! Error: " + err);
            });
        });

        function onScanSuccess(decodedText, decodedResult) {
            // Kunci barcode biar gak nge-fetch data berulang-ulang pas posisi diem
            if (decodedText === lastBarcode) return;
            lastBarcode = decodedText;

            const card = document.getElementById("productCard");
            const pName = document.getElementById("pName");
            const pBrand = document.getElementById("pBrand");
            const pCode = document.getElementById("pCode");

            card.style.display = "block";
            card.style.borderLeftColor = "var(--neon-green)";
            pName.innerHTML = "<span style='color: var(--neon-green); font-style: italic;'>Menghubungkan ke API Server...</span>";
            pBrand.innerText = "-";
            pCode.innerText = decodedText;

            // Tembak langsung ke API Database Global
            fetch(`https://world.openfoodfacts.org/api/v0/product/${decodedText}.json`)
                .then(res => res.json())
                .then(data => {
                    if (data.status === 1) {
                        pName.innerText = data.product.product_name || "Produk Tanpa Nama";
                        pBrand.innerText = data.product.brands || "Merek Tidak Terdaftar";
                    } else {
                        pName.innerText = "Produk Retail / Barang Umum";
                        pBrand.innerText = "Valid (Belum terindeks di database pangan)";
                    }
                })
                .catch(err => {
                    pName.innerText = "Gagal memuat! Butuh paket internet, tai!";
                    card.style.borderLeftColor = "var(--neon-red)";
                });
        }
    </script>
</body>
</html>

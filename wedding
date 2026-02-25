<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Undangan Pernikahan Wahyu & Egik</title>
    <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Montserrat:wght@300;400&family=Playfair+Display:ital@1&display=swap" rel="stylesheet">
    <style>
        body { margin: 0; padding: 0; font-family: 'Montserrat', sans-serif; background-color: #f4efea; color: #5a4a42; text-align: center; }
        
        /* Background Tema Jawa (Batik & Pastel) */
        .hero { 
            background: linear-gradient(rgba(255,255,255,0.7), rgba(255,255,255,0.7)), 
                        url('https://www.transparenttextures.com/patterns/batik-thin.png'),
                        #e9e0d2; 
            background-size: auto;
            height: 100vh; 
            display: flex; 
            flex-direction: column; 
            justify-content: center; 
            align-items: center; 
            border-bottom: 8px double #d4af37; 
        }

        h1 { font-family: 'Great Vibes', cursive; font-size: 4em; color: #b08d57; margin: 0; }
        h2 { font-family: 'Playfair Display', serif; font-style: italic; color: #8e735b; }
        .content { padding: 50px 20px; max-width: 600px; margin: auto; background: rgba(255, 255, 255, 0.5); }
        .info-box { background: white; padding: 30px; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.05); margin: 20px auto; border: 1px solid #e0d5c1; }
        .date { font-size: 1.5em; font-weight: bold; color: #b08d57; border-top: 1px solid #d4af37; border-bottom: 1px solid #d4af37; display: inline-block; padding: 10px 20px; margin: 20px 0; }
        
        /* Tombol Musik */
        #music-control {
            position: fixed;
            bottom: 20px;
            right: 20px;
            z-index: 1000;
            background: #b08d57;
            color: white;
            border: none;
            padding: 10px;
            border-radius: 50%;
            cursor: pointer;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }

        /* Style Kado Digital */
        .gift-box { background: #fff; border: 1px dashed #bc9c6a; padding: 25px; margin: 30px auto; border-radius: 10px; }
        .bank-name { font-weight: bold; color: #8e735b; font-size: 1.2em; margin-bottom: 5px; }
        .acc-number { font-size: 1.3em; letter-spacing: 2px; color: #4a3f35; margin: 10px 0; font-weight: bold; }
        .copy-btn { background: #f4efea; color: #8e735b; border: 1px solid #bc9c6a; padding: 5px 15px; cursor: pointer; border-radius: 5px; font-size: 0.8em; }

        footer { font-size: 0.8em; padding: 40px 0; opacity: 0.7; background: #f4efea; }
    </style>
</head>
<body>

    <audio id="wedding-audio" loop>
        <source src="https://files.catbox.moe/tomdyz.mp3" type="audio/mpeg">
    </audio>
    <button id="music-control" onclick="toggleMusic()">🎵</button>

    <section class="hero">
        <p>Serat Sedhahan</p>
        <h1>Wahyu & Egik</h1>
        <p class="date">Kemis Kliwon, 28 Mei 2026</p>
    </section>

    <section class="content">
        <p><i>Assalamu’alaikum Warahmatullahi Wabarakatuh</i></p>
        <p>Kanthi tulus dumateng Gusti Ingkang Maha Agung, kulo sakulawarga ngaturaken serat sedhahan dumateng Bapak/Ibu/Sederek, supados kerso rawuh wonten ing dinten mulyo dhaup ipun putra-putri kulo:</p>
        
        <div class="info-box">
            <h2>Mempelai Wanita</h2>
            <p><strong>WAHYU HARIANTI</strong></p>
            <p>Putri saking Bapak Hadi Wahyono & Ibu Dani Suhartini</p>
            <hr style="width: 30%; border: 0.5px solid #d4af37;">
            <h2>Mempelai Pria</h2>
            <p><strong>EGIK SETIAWAN</strong></p>
            <p>Putra saking Bapak Sugiarto & Ibu Muliasih</p>
        </div>

        <div class="info-box">
            <h2 style="font-style: normal;">Titi Wance Karyo</h2>
            <p><strong>Kamis, 28 Mei 2026</strong></p>
            <p>Wanci: 09.00 WIB - Sakrampungipun</p>
            <p><strong>Mapan Wonten Ing:</strong><br>Kediaman Mempelai Wanita</p>
            <a href="https://maps.app.goo.gl/tTNj7HbvHKnQNS4t9?g_st=aw" target="_blank" style="background: #b08d57; color: white; padding: 10px 20px; text-decoration: none; border-radius: 20px; display: inline-block; margin-top: 10px;">Buka Google Maps</a>
        </div>

        <div class="gift-box">
            <h3 style="color: #8e735b; margin-top:0;">Tanda Kasih</h3>
            <div style="margin-bottom: 25px;">
                <div class="bank-name">BANK BCA</div>
                <div class="acc-number" id="rek-wahyu">0500969482</div>
                <div class="acc-name">a.n. WAHYU HARIANTI</div>
                <button class="copy-btn" onclick="copyText('rek-wahyu')">Salin Rekening</button>
            </div>
            <div>
                <div class="bank-name">BANK MANDIRI</div>
                <div class="acc-number" id="rek-egik">1780010287882</div>
                <div class="acc-name">a.n. EGIK SETIAWAN</div>
                <button class="copy-btn" onclick="copyText('rek-egik')">Salin Rekening</button>
            </div>
        </div>
    </section>

    <footer>
        © 2026 Wahyu & Egik Wedding Invitation
    </footer>

    <script>
        var audio = document.getElementById("wedding-audio");
        function toggleMusic() {
            if (audio.paused) { audio.play(); } else { audio.pause(); }
        }
        function copyText(id) {
            var text = document.getElementById(id).innerText;
            navigator.clipboard.writeText(text);
            alert("Nomor rekening disalin!");
        }
    </script>
</body>
</html>

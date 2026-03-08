<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Slot Jackpot Geografi</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }

        body {
            background-color: #f0f8ff;
            color: #2c3e50;
            padding-bottom: 30px;
        }

        .container {
            max-width: 900px;
            margin: 0 auto;
            padding: 20px;
        }

        /* Tampilan Awal */
        #start-screen {
            text-align: center;
            padding: 30px;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 0 15px rgba(0,0,0,0.1);
            margin-top: 20px;
        }

        #start-screen h1 {
            color: #2980b9;
            margin-bottom: 30px;
            font-size: 28px;
        }

        .form-group {
            margin: 15px 0;
        }

        .form-group label {
            display: block;
            margin-bottom: 5px;
            font-weight: bold;
            font-size: 16px;
        }

        .form-group input {
            width: 70%;
            max-width: 400px;
            padding: 10px;
            border: 2px solid #bdc3c7;
            border-radius: 5px;
            font-size: 16px;
        }

        .avatar-section {
            margin: 25px 0;
        }

        .avatars {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 10px;
            flex-wrap: wrap;
        }

        .avatar {
            width: 80px;
            height: 80px;
            border: 3px solid #bdc3c7;
            border-radius: 50%;
            padding: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            object-fit: contain;
            background-color: white;
        }

        .avatar:hover, .avatar.selected {
            border-color: #2980b9;
            background-color: #e8f4f8;
            transform: scale(1.1);
        }

        .btn {
            padding: 12px 30px;
            border: none;
            border-radius: 8px;
            font-size: 18px;
            cursor: pointer;
            transition: background-color 0.3s ease;
            margin: 5px;
        }

        .btn-start {
            background-color: #27ae60;
            color: white;
            margin-top: 10px;
        }

        .btn-start:hover {
            background-color: #2ecc71;
        }

        .footer-text {
            margin-top: 30px;
            font-size: 14px;
            color: #7f8c8d;
        }

        /* Menu Navigasi */
        #menu-screen {
            text-align: center;
            padding: 30px;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 0 15px rgba(0,0,0,0.1);
            margin-top: 20px;
            display: none;
        }

        .menu-buttons {
            display: flex;
            flex-direction: column;
            gap: 15px;
            margin-top: 20px;
            max-width: 400px;
            margin-left: auto;
            margin-right: auto;
        }

        .btn-menu {
            background-color: #3498db;
            color: white;
        }

        .btn-menu:hover {
            background-color: #2980b9;
        }

        /* Permainan Screen */
        #game-screen {
            display: none;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 0 15px rgba(0,0,0,0.1);
            padding: 30px;
            margin-top: 20px;
        }

        .slot-area {
            display: flex;
            justify-content: center;
            gap: 20px;
            margin-bottom: 30px;
            flex-wrap: wrap;
        }

        .slot {
            width: 120px;
            height: 120px;
            border: 3px solid #2980b9;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            font-weight: bold;
            background-color: #e8f4f8;
            color: #2c3e50;
            transition: all 0.5s ease;
        }

        .slot.spinning {
            animation: spin 0.5s linear infinite;
            background-color: #f8f9fa;
        }

        @keyframes spin {
            0% { transform: rotate(5deg); }
            50% { transform: rotate(-5deg); }
            100% { transform: rotate(5deg); }
        }

        .spin-btn {
            background-color: #f39c12;
            color: white;
            margin: 0 auto;
            display: block;
        }

        .spin-btn:hover {
            background-color: #e67e22;
        }

        .spin-btn:disabled {
            background-color: #bdc3c7;
            cursor: not-allowed;
        }

        .question-area {
            margin: 25px 0;
            padding: 20px;
            border: 2px solid #bdc3c7;
            border-radius: 10px;
            display: none;
        }

        .question-text {
            font-size: 18px;
            margin-bottom: 20px;
            font-weight: bold;
            color: #2c3e50;
            text-align: center;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 10px;
            max-width: 500px;
            margin: 0 auto;
        }

        .option {
            padding: 12px;
            border: 2px solid #bdc3c7;
            border-radius: 5px;
            cursor: pointer;
            transition: all 0.3s ease;
            text-align: left;
            font-size: 16px;
        }

        .option:hover {
            border-color: #2980b9;
            background-color: #e8f4f8;
        }

        .option.correct {
            background-color: #d4edda;
            border-color: #27ae60;
            color: #155724;
        }

        .option.incorrect {
            background-color: #f8d7da;
            border-color: #e74c3c;
            color: #721c24;
        }

        .help-area {
            margin: 20px 0;
            display: flex;
            justify-content: center;
            gap: 15px;
            flex-wrap: wrap;
        }

        .btn-help {
            background-color: #9b59b6;
            color: white;
            padding: 8px 15px;
            font-size: 14px;
        }

        .btn-help:hover {
            background-color: #8e44ad;
        }

        .btn-help:disabled {
            background-color: #bdc3c7;
            cursor: not-allowed;
        }

        .point-area {
            text-align: center;
            font-size: 22px;
            font-weight: bold;
            margin-bottom: 20px;
            color: #27ae60;
            padding: 10px;
            border-radius: 8px;
            background-color: #e8f4f8;
        }

        .feedback {
            text-align: center;
            font-size: 22px;
            margin: 15px 0;
            font-weight: bold;
            min-height: 30px;
        }

        /* Sertifikat */
        #certificate-screen {
            display: none;
            text-align: center;
            margin-top: 20px;
        }

        .certificate {
            width: 90%;
            max-width: 700px;
            margin: 0 auto;
            padding: 30px;
            border: 5px solid #2c3e50;
            border-radius: 10px;
            background-color: white;
            box-shadow: 0 0 20px rgba(0,0,0,0.2);
        }

        .certificate h1 {
            color: #2980b9;
            margin-bottom: 30px;
            font-size: 28px;
        }

        .certificate h2 {
            margin: 20px 0;
            font-size: 24px;
            color: #2c3e50;
        }

        .certificate p {
            font-size: 18px;
            margin: 10px 0;
        }

        .signature {
            margin-top: 50px;
            text-align: right;
            margin-right: 50px;
            font-size: 18px;
        }

        /* Aturan Screen */
        #rules-screen {
            display: none;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 0 15px rgba(0,0,0,0.1);
            padding: 30px;
            margin-top: 20px;
        }

        #rules-screen h2 {
            color: #2980b9;
            margin-bottom: 20px;
            text-align: center;
            font-size: 24px;
        }

        #rules-screen h3 {
            color: #3498db;
            margin-top: 20px;
            margin-bottom: 10px;
            font-size: 20px;
        }

        #rules-screen ul {
            list-style-position: inside;
            line-height: 2;
            font-size: 16px;
            max-width: 600px;
            margin: 0 auto;
        }

        .btn-back {
            background-color: #e74c3c;
            color: white;
            margin-top: 20px;
        }

        .btn-back:hover {
            background-color: #c0392b;
        }

        /* Layar Kalah */
        #lose-screen {
            display: none;
            text-align: center;
            padding: 40px;
            background-color: white;
            border-radius: 15px;
            box-shadow: 0 0 15px rgba(0,0,0,0.1);
            margin-top: 20px;
        }

        #lose-screen h2 {
            color: #e74c3c;
            margin-bottom: 20px;
            font-size: 28px;
        }

        #lose-screen p {
            font-size: 18px;
            margin-bottom: 30px;
        }

        /* Responsif untuk HP */
        @media screen and (max-width: 600px) {
            .slot {
                width: 90px;
                height: 90px;
                font-size: 20px;
            }

            .btn {
                font-size: 16px;
                padding: 10px 20px;
            }

            #start-screen h1, #menu-screen h1 {
                font-size: 22px;
            }

            .certificate h1 {
                font-size: 24px;
            }

            .certificate h2 {
                font-size: 20px;
            }

            .certificate p {
                font-size: 16px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <!-- Tampilan Awal -->
        <div id="start-screen">
            <h1>KUIS INTERAKTIF SLOT JACKPOT GEOGRAFI</h1>
            
            <div class="form-group">
                <label for="nama">Nama Lengkap</label>
                <input type="text" id="nama" required placeholder="Masukkan nama Anda">
            </div>

            <div class="form-group">
                <label for="kelas">Kelas</label>
                <input type="text" id="kelas" required placeholder="Misal: VII A">
            </div>

            <div class="form-group">
                <label for="sekolah">Asal Sekolah</label>
                <input type="text" id="sekolah" required placeholder="Masukkan nama sekolah">
            </div>

            <div class="avatar-section">
                <label>Pilih Avatar</label>
                <div class="avatars">
                    <img src="https://cdn-icons-png.flaticon.com/512/145/145867.png" alt="Avatar Siswa Laki-laki" class="avatar" id="avatar1">
                    <img src="https://cdn-icons-png.flaticon.com/512/145/145866.png" alt="Avatar Siswi Perempuan" class="avatar" id="avatar2">
                    <img src="https://cdn-icons-png.flaticon.com/512/145/145865.png" alt="Avatar Guru" class="avatar" id="avatar3">
                </div>
            </div>

            <button class="btn btn-start" id="btn-start">START PERMAINAN 🚀</button>

            <p class="footer-text">@2026 dikembangkan oleh Alfagitya Surya M.B, S.Pd</p>
        </div>

        <!-- Menu Navigasi -->
        <div id="menu-screen">
            <h1>MENU PERMAINAN</h1>
            <div class="menu-buttons">
                <button class="btn btn-menu" id="btn-play">Mulai Permainan 🎰</button>
                <button class="btn btn-menu" id="btn-rules">Aturan Permainan ℹ️</button>
                <button class="btn btn-menu" id="btn-points">Lihat Poin 📊</button>
                <button class="btn btn-menu" id="btn-exit">Keluar Permainan ❌</button>
            </div>
        </div>

        <!-- Aturan Permainan -->
        <div id="rules-screen">
            <h2>ATURAN PERMAINAN</h2>
            <ul>
                <li>Setiap putaran slot menghasilkan satu soal pilihan ganda berdasarkan tema yang muncul</li>
                <li>Jawaban BENAR: +15 poin + ikon tertawa 😂</li>
                <li>Jawaban SALAH: -10 poin + ikon menangis 😭 (atau -5 poin jika menggunakan bantuan "Setengah Poin")</li>
                <li>Pemain dinyatakan KALAH jika poin mencapai -200</li>
                <li>Pemain dinyatakan MENANG jika poin mencapai 100 dan mendapatkan sertifikat</li>
                <li>Terdapat 3 jenis bantuan yang bisa digunakan maksimal satu kali per soal</li>
            </ul>
            <h3>TIGA JENIS BANTUAN</h3>
            <ul>
                <li>❌❌ Hapus 2 Jawaban Salah: Menghilangkan dua pilihan jawaban yang salah</li>
                <li>⚖️ Setengah Poin: Jika menjawab salah, hanya dikurangi 5 poin saja</li>
                <li>✅ Cek Kunci Jawaban Sebagian: Memberikan petunjuk singkat tentang jawaban

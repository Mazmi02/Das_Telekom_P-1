<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Kuis Pengetahuan Umum Dasar</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
            background-color: #f0f0f0;
            margin: 0;
            padding: 20px;
            box-sizing: border-box;
        }

        .quiz-container {
            background-color: white;
            padding: 30px;
            border-radius: 10px;
            box-shadow: 0 0 15px rgba(0, 0, 0, 0.2);
            width: 100%;
            max-width: 600px;
            text-align: center;
        }

        h1 {
            color: #333;
            margin-bottom: 10px;
        }

        #completion-message {
            color: #28a745;
            font-size: 1.2em;
            font-weight: bold;
            margin-top: 5px;
            margin-bottom: 20px;
        }

        .question-counter-text {
            font-size: 0.9em;
            color: #666;
            margin-bottom: 20px;
        }

        #question-container {
            margin-bottom: 20px;
        }

        #question {
            font-size: 1.5em;
            font-weight: bold;
            margin-bottom: 25px;
            color: #444;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
            margin-bottom: 20px;
        }

        .btn {
            background-color: #007bff;
            color: white;
            border: none;
            padding: 12px 15px;
            border-radius: 5px;
            cursor: pointer;
            font-size: 1em;
            transition: background-color 0.2s ease, box-shadow 0.2s ease;
            word-wrap: break-word;
            min-height: 50px;
            display: flex;
            align-items: center;
            justify-content: center;
            outline: none;
            font-weight: bold;
        }

        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) { background-color: #007bff; }
        .btn:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):hover {}
        .btn:not([disabled]):not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q):focus:hover {
            background-color: #007bff;
            box-shadow: 0 0 0 3px rgba(0, 123, 255, 0.5);
        }

        .btn.correct { background-color: #28a745 !important; box-shadow: none; }
        .btn.correct:hover { background-color: #218838 !important; }
        .btn.correct:focus {
            background-color: #28a745 !important;
            box-shadow: 0 0 0 3px rgba(40, 167, 69, 0.6) !important;
        }

        .btn.wrong { background-color: #dc3545 !important; box-shadow: none; }
        .btn.wrong:hover { background-color: #c82333 !important; }
        .btn.wrong:focus {
            background-color: #dc3545 !important;
            box-shadow: 0 0 0 3px rgba(220, 53, 69, 0.6) !important;
        }

        .btn:disabled {
            cursor: not-allowed;
            opacity: 0.65;
        }
        /* Adjusted to not conflict with new button's disabled state if it's not a skip-btn or answer btn */
        .btn:disabled:not(.correct):not(.wrong):not(.skip-btn):not(.btn-prev-q) {
            background-color: #6c757d !important;
            color: #ccc !important;
        }


        .controls {
            display: flex;
            justify-content: center;
            gap: 10px;
        }

        #skip-navigation-controls {
            justify-content: space-between; /* Adjusted to space-around or similar if needed for 3 buttons */
            margin-top: 40px;
            margin-bottom: 10px;
        }

        .skip-btn { /* This style is for prev-50 and next-50 */
            background-color: #28a745; /* Green */
            color: white;
            padding: 8px 12px;
            font-size: 0.9em;
            min-width: 80px; /* Ensures same width for all skip-type buttons */
        }
        .skip-btn:hover {
            background-color: #218838; /* Darker Green */
            color: white;
        }
        .skip-btn:disabled { /* Default disabled for green skip buttons */
            background-color: #a3d8b0 !important;
            color: #e9f5ec !important;
            /* cursor: not-allowed; is inherited from .btn:disabled */
            /* opacity: 0.65; is inherited from .btn:disabled */
        }

        /* New button style for "Previous Question" */
        .btn-prev-q {
            background-color: #5F9EA0; /* CadetBlue - "biru terang" */
            color: white; /* Text color */
            padding: 8px 12px; /* Same padding as skip-btn */
            font-size: 0.9em; /* Same font size as skip-btn */
            min-width: 80px; /* Same min-width as skip-btn */
        }
        .btn-prev-q:hover:not([disabled]) {
            background-color: #4682B4; /* SteelBlue - darker for hover */
            color: white;
        }
        .btn-prev-q:disabled {
            background-color: #B0C4DE !important; /* LightSteelBlue - for disabled state */
            color: #666666 !important; /* Darker text for readability on light blue */
            /* opacity will be applied by .btn:disabled */
        }


        .hide { display: none !important; }
    </style>
</head>
<body>
    <div class="quiz-container">
        <h1>Pengetahuan Umum Dasar</h1>
        <p id="completion-message" class="hide">Selamat Kuis Sudah Selesai 🎉</p>
        <div id="initial-controls" class="controls">
            <button id="start-btn" class="btn">Mulai</button>
            <button id="continue-btn" class="btn hide">Lanjutkan</button>
        </div>
        <div id="question-counter" class="question-counter-text hide">0/0</div>
        <div id="question-container" class="hide">
            <div id="question">Kata Bahasa Inggris</div>
            <div id="answer-buttons" class="btn-grid">
            </div>
            <div id="skip-navigation-controls" class="controls hide">
                <button id="prev-50-btn" class="btn skip-btn">&laquo; 50</button>
                <button id="prev-question-btn" class="btn btn-prev-q">&lt;</button> <button id="next-50-btn" class="btn skip-btn">50 &raquo;</button>
            </div>
        </div>
    </div>

    <script>
        const startButton = document.getElementById('start-btn');
        const continueButton = document.getElementById('continue-btn');
        const initialControls = document.getElementById('initial-controls');
        const completionMessageElement = document.getElementById('completion-message');
        const questionContainerElement = document.getElementById('question-container');
        const questionElement = document.getElementById('question');
        const answerButtonsElement = document.getElementById('answer-buttons');
        const questionCounterElement = document.getElementById('question-counter');

        const skipNavigationControls = document.getElementById('skip-navigation-controls');
        const prev50Button = document.getElementById('prev-50-btn');
        const prevQuestionButton = document.getElementById('prev-question-btn'); // Referensi untuk tombol baru
        const next50Button = document.getElementById('next-50-btn');
        const JUMP_AMOUNT = 50;

        let orderedQuestions, currentQuestionIndex;
        let score = 0;
        let questionTimeout;

        // Daftar kata mentah dari PDF (Inggris: Indonesia) - Total 1580 kata
        const rawVocabularyList = [


  { "en": "Apa Itu Telekomunikasi?", "id": "Penyampaian Informasi Jarak Jauh." },
  { "en": "Apa Itu Sinyal Dalam Telekomunikasi?", "id": "Pembawa Informasi Dalam Bentuk Listrik." },
  { "en": "Apa Perbedaan Sinyal Analog Dan Digital?", "id": "Analog Kontinu, Digital Diskret." },
  { "en": "Apa Itu Sinyal Analog?", "id": "Sinyal Kontinu Mewakili Informasi." },
  { "en": "Apa Itu Sinyal Digital?", "id": "Sinyal Diskret Mewakili Data Biner." },
  { "en": "Apa Itu Data?", "id": "Representasi Fakta Atau Instruksi." },
  { "en": "Apa Itu Informasi?", "id": "Data Yang Telah Diolah." },
  { "en": "Siapa Pengirim Dalam Komunikasi?", "id": "Pihak Yang Mengirimkan Pesan." },
  { "en": "Siapa Penerima Dalam Komunikasi?", "id": "Pihak Yang Menerima Pesan." },
  { "en": "Apa Itu Medium Transmisi?", "id": "Saluran Fisik Pengiriman Sinyal." },
  { "en": "Sebutkan Contoh Medium Transmisi Kabel?", "id": "Kabel Tembaga, Serat Optik." },
  { "en": "Sebutkan Contoh Medium Transmisi Nirkabel?", "id": "Gelombang Radio, Mikrogelombang, Inframerah." },
  { "en": "Apa Itu Protokol Jaringan?", "id": "Aturan Komunikasi Antar Perangkat." },
  { "en": "Apa Kepanjangan Dari LAN?", "id": "Local Area Network." },
  { "en": "Apa Itu LAN (Local Area Network)?", "id": "Jaringan Komputer Area Lokal." },
  { "en": "Apa Kepanjangan Dari WAN?", "id": "Wide Area Network." },
  { "en": "Apa Itu WAN (Wide Area Network)?", "id": "Jaringan Komputer Area Luas." },
  { "en": "Apa Kepanjangan Dari MAN?", "id": "Metropolitan Area Network." },
  { "en": "Apa Itu MAN (Metropolitan Area Network)?", "id": "Jaringan Komputer Area Metropolitan." },
  { "en": "Apa Itu Internet?", "id": "Jaringan Global Yang Saling Terhubung." },
  { "en": "Apa Itu Mode Transmisi Simplex?", "id": "Komunikasi Satu Arah Saja." },
  { "en": "Sebutkan Contoh Transmisi Simplex?", "id": "Siaran Radio, Televisi." },
  { "en": "Apa Itu Mode Transmisi Half-Duplex?", "id": "Komunikasi Dua Arah Bergantian." },
  { "en": "Sebutkan Contoh Transmisi Half-Duplex?", "id": "Walkie-Talkie." },
  { "en": "Apa Itu Mode Transmisi Full-Duplex?", "id": "Komunikasi Dua Arah Bersamaan." },
  { "en": "Sebutkan Contoh Transmisi Full-Duplex?", "id": "Telepon." },
  { "en": "Apa Itu Bandwidth?", "id": "Kapasitas Transmisi Data Maksimal." },
  { "en": "Apa Satuan Dari Bandwidth?", "id": "Hertz (Hz), Bit Per Detik (Bps)." },
  { "en": "Apa Itu Frekuensi?", "id": "Jumlah Getaran Gelombang Per Detik." },
  { "en": "Apa Satuan Dari Frekuensi?", "id": "Hertz (Hz)." },
  { "en": "Apa Itu Panjang Gelombang?", "id": "Jarak Antara Dua Puncak Gelombang." },
  { "en": "Apa Hubungan Frekuensi Dan Panjang Gelombang?", "id": "Berbanding Terbalik Satu Sama Lain." },
  { "en": "Apa Itu Modulasi?", "id": "Proses Penumpangan Sinyal Informasi." },
  { "en": "Mengapa Modulasi Diperlukan?", "id": "Untuk Transmisi Sinyal Jarak Jauh." },
  { "en": "Apa Itu Demodulasi?", "id": "Proses Pemisahan Sinyal Informasi." },
  { "en": "Apa Kepanjangan Dari AM?", "id": "Amplitude Modulation." },
  { "en": "Apa Itu AM (Amplitude Modulation)?", "id": "Modulasi Amplitudo Sinyal Pembawa." },
  { "en": "Apa Kepanjangan Dari FM?", "id": "Frequency Modulation." },
  { "en": "Apa Itu FM (Frequency Modulation)?", "id": "Modulasi Frekuensi Sinyal Pembawa." },
  { "en": "Apa Kepanjangan Dari PM?", "id": "Phase Modulation." },
  { "en": "Apa Itu PM (Phase Modulation)?", "id": "Modulasi Fasa Sinyal Pembawa." },
  { "en": "Apa Itu Multiplexing?", "id": "Penggabungan Beberapa Sinyal Satu Saluran." },
  { "en": "Apa Kepanjangan Dari FDM?", "id": "Frequency Division Multiplexing." },
  { "en": "Apa Itu FDM (Frequency Division Multiplexing)?", "id": "Multiplexing Berbasis Pembagian Frekuensi." },
  { "en": "Apa Kepanjangan Dari TDM?", "id": "Time Division Multiplexing." },
  { "en": "Apa Itu TDM (Time Division Multiplexing)?", "id": "Multiplexing Berbasis Pembagian Waktu." },
  { "en": "Apa Itu Circuit Switching?", "id": "Metode Switching Dengan Jalur Khusus." },
  { "en": "Sebutkan Contoh Circuit Switching?", "id": "Jaringan Telepon Tradisional (PSTN)." },
  { "en": "Apa Itu Packet Switching?", "id": "Metode Switching Dengan Pemecahan Data." },
  { "en": "Sebutkan Contoh Packet Switching?", "id": "Jaringan Internet." },
  { "en": "Apa Keuntungan Packet Switching?", "id": "Efisien, Fleksibel, Murah." },
  { "en": "Apa Kepanjangan Dari Modem?", "id": "Modulator Demodulator." },
  { "en": "Apa Fungsi Modem?", "id": "Mengubah Sinyal Digital Ke Analog." },
  { "en": "Apa Fungsi Lain Modem?", "id": "Mengubah Sinyal Analog Ke Digital." },
  { "en": "Apa Itu Router?", "id": "Perangkat Yang Menghubungkan Antar Jaringan." },
  { "en": "Apa Fungsi Utama Router?", "id": "Meneruskan Paket Data Antar Jaringan." },
  { "en": "Apa Itu Switch?", "id": "Perangkat Penghubung Perangkat Dalam LAN." },
  { "en": "Apa Fungsi Utama Switch?", "id": "Meneruskan Data Ke Perangkat Tepat." },
  { "en": "Apa Itu Hub?", "id": "Perangkat Penghubung Perangkat LAN (Lama)." },
  { "en": "Apa Perbedaan Hub Dan Switch?", "id": "Switch Lebih Cerdas Dari Hub." },
  { "en": "Apa Itu Kabel Twisted Pair?", "id": "Kabel Berisi Pasangan Kawat Terpilin." },
  { "en": "Apa Kepanjangan Dari UTP?", "id": "Unshielded Twisted Pair." },
  { "en": "Apa Kepanjangan Dari STP?", "id": "Shielded Twisted Pair." },
  { "en": "Apa Itu Kabel Koaksial?", "id": "Kabel Dengan Konduktor Pusat Terisolasi." },
  { "en": "Dimana Kabel Koaksial Biasa Digunakan?", "id": "Antena Televisi, Jaringan Kabel." },
  { "en": "Apa Itu Kabel Serat Optik?", "id": "Kabel Yang Mentransmisikan Cahaya." },
  { "en": "Apa Keuntungan Serat Optik?", "id": "Bandwidth Besar, Kecepatan Tinggi." },
  { "en": "Apa Kerugian Serat Optik?", "id": "Instalasi Mahal, Rapuh." },
  { "en": "Apa Itu Gelombang Radio?", "id": "Gelombang Elektromagnetik Untuk Komunikasi Nirkabel." },
  { "en": "Apa Itu Microwave?", "id": "Gelombang Radio Frekuensi Sangat Tinggi." },
  { "en": "Apa Itu Komunikasi Satelit?", "id": "Komunikasi Menggunakan Satelit Di Orbit." },
  { "en": "Apa Fungsi Satelit Komunikasi?", "id": "Menerima Dan Memancarkan Ulang Sinyal." },
  { "en": "Apa Kepanjangan Dari GPS?", "id": "Global Positioning System." },
  { "en": "Apa Itu Noise Dalam Komunikasi?", "id": "Gangguan Yang Merusak Sinyal." },
  { "en": "Apa Kepanjangan Dari SNR?", "id": "Signal-to-Noise Ratio." },
  { "en": "Apa Itu SNR (Signal-to-Noise Ratio)?", "id": "Rasio Perbandingan Kekuatan Sinyal Noise." },
  { "en": "Apa Itu Atenuasi?", "id": "Pelemahan Kekuatan Sinyal." },
  { "en": "Apa Penyebab Atenuasi?", "id": "Jarak Transmisi, Hambatan Medium." },
  { "en": "Apa Itu Amplifier?", "id": "Perangkat Untuk Menguatkan Sinyal." },
  { "en": "Apa Itu Repeater?", "id": "Perangkat Menguatkan Dan Regenerasi Sinyal." },
  { "en": "Apa Kepanjangan Dari TCP/IP?", "id": "Transmission Control Protocol/Internet Protocol." },
  { "en": "Apa Itu Model OSI?", "id": "Model Referensi Jaringan Tujuh Lapis." },
  { "en": "Apa Kepanjangan Dari OSI?", "id": "Open Systems Interconnection." },
  { "en": "Sebutkan Lapis Terbawah Model OSI?", "id": "Physical Layer (Lapis Fisik)." },
  { "en": "Sebutkan Lapis Teratas Model OSI?", "id": "Application Layer (Lapis Aplikasi)." },
  { "en": "Apa Fungsi Physical Layer?", "id": "Mentransmisikan Bit Mentah." },
  { "en": "Apa Fungsi Data Link Layer?", "id": "Mengelola Frame Data Antar Node." },
  { "en": "Apa Fungsi Network Layer?", "id": "Menentukan Rute Pengiriman Paket." },
  { "en": "Apa Fungsi Transport Layer?", "id": "Menyediakan Layanan Transfer Data." },
  { "en": "Apa Fungsi Session Layer?", "id": "Mengelola Sesi Komunikasi." },
  { "en": "Apa Fungsi Presentation Layer?", "id": "Menerjemahkan, Enkripsi, Kompresi Data." },
  { "en": "Apa Fungsi Application Layer?", "id": "Menyediakan Layanan Untuk Aplikasi Pengguna." },
  { "en": "Apa Kepanjangan Dari ASK?", "id": "Amplitude Shift Keying." },
  { "en": "Apa Kepanjangan Dari FSK?", "id": "Frequency Shift Keying." },
  { "en": "Apa Kepanjangan Dari PSK?", "id": "Phase Shift Keying." },
  { "en": "Apa Itu ASK, FSK, Dan PSK?", "id": "Teknik Modulasi Digital." },
  { "en": "Apa Itu Jaringan Seluler?", "id": "Jaringan Komunikasi Nirkabel Terbagi." },
  { "en": "Apa Kepanjangan Dari GSM?", "id": "Global System for Mobile Communications." },
  { "en": "Apa Kepanjangan Dari CDMA?", "id": "Code Division Multiple Access." },
  { "en": "Apa Itu Laju Bit (Bit Rate)?", "id": "Jumlah Bit Ditransmisikan Per Detik." },
  { "en": "Apa Itu Jaringan Komputer?", "id": "Kumpulan Komputer Saling Terhubung." },
  { "en": "Apa Itu Topologi Jaringan?", "id": "Struktur Fisik Atau Logis Jaringan." },
  { "en": "Apa Itu Topologi Bus?", "id": "Semua Perangkat Terhubung Satu Kabel." },
  { "en": "Apa Itu Topologi Star?", "id": "Semua Perangkat Terhubung Ke Hub/Switch." },
  { "en": "Apa Itu Topologi Ring?", "id": "Perangkat Terhubung Membentuk Cincin." },
  { "en": "Apa Itu Topologi Mesh?", "id": "Setiap Perangkat Terhubung Ke Semua." },
  { "en": "Apa Itu Topologi Tree?", "id": "Gabungan Topologi Bus Dan Star." },
  { "en": "Apa Itu Klien (Client)?", "id": "Perangkat Yang Meminta Layanan." },
  { "en": "Apa Itu Server?", "id": "Perangkat Yang Menyediakan Layanan." },
  { "en": "Apa Itu Jaringan Peer-to-Peer?", "id": "Setiap Perangkat Berperan Klien Server." },
  { "en": "Apa Kepanjangan Dari IP (Internet Protocol)?", "id": "Internet Protocol." },
  { "en": "Apa Itu Alamat IP (Internet Protocol)?", "id": "Alamat Unik Perangkat Di Jaringan." },
  { "en": "Apa Kepanjangan Dari MAC (Media Access Control) Address?", "id": "Media Access Control Address." },
  { "en": "Apa Itu MAC (Media Access Control) Address?", "id": "Alamat Fisik Unik Perangkat Keras." },
  { "en": "Apa Kepanjangan Dari DNS (Domain Name System)?", "id": "Domain Name System." },
  { "en": "Apa Fungsi DNS (Domain Name System)?", "id": "Menerjemahkan Nama Domain Ke IP." },
  { "en": "Apa Kepanjangan Dari HTTP (Hypertext Transfer Protocol)?", "id": "Hypertext Transfer Protocol." },
  { "en": "Apa Fungsi HTTP (Hypertext Transfer Protocol)?", "id": "Protokol Untuk Transfer Data Web." },
  { "en": "Apa Kepanjangan Dari HTTPS (Hypertext Transfer Protocol Secure)?", "id": "Hypertext Transfer Protocol Secure." },
  { "en": "Apa Kelebihan HTTPS (Hypertext Transfer Protocol Secure)?", "id": "Transfer Data Web Yang Aman." },
  { "en": "Apa Kepanjangan Dari FTP (File Transfer Protocol)?", "id": "File Transfer Protocol." },
  { "en": "Apa Fungsi FTP (File Transfer Protocol)?", "id": "Protokol Untuk Transfer Berkas." },
  { "en": "Apa Kepanjangan Dari SMTP (Simple Mail Transfer Protocol)?", "id": "Simple Mail Transfer Protocol." },
  { "en": "Apa Fungsi SMTP (Simple Mail Transfer Protocol)?", "id": "Protokol Untuk Mengirim Email." },
  { "en": "Apa Kepanjangan Dari POP3 (Post Office Protocol 3)?", "id": "Post Office Protocol 3." },
  { "en": "Apa Fungsi POP3 (Post Office Protocol 3)?", "id": "Protokol Menerima Email (Mengunduh)." },
  { "en": "Apa Kepanjangan Dari IMAP (Internet Message Access Protocol)?", "id": "Internet Message Access Protocol." },
  { "en": "Apa Fungsi IMAP (Internet Message Access Protocol)?", "id": "Protokol Menerima Email (Sinkronisasi)." },
  { "en": "Apa Kepanjangan Dari TCP (Transmission Control Protocol)?", "id": "Transmission Control Protocol." },
  { "en": "Apa Sifat Utama TCP (Transmission Control Protocol)?", "id": "Connection-Oriented, Handal." },
  { "en": "Apa Kepanjangan Dari UDP (User Datagram Protocol)?", "id": "User Datagram Protocol." },
  { "en": "Apa Sifat Utama UDP (User Datagram Protocol)?", "id": "Connectionless, Cepat, Tidak Handal." },
  { "en": "Apa Itu Port Dalam Jaringan?", "id": "Titik Akses Layanan Aplikasi." },
  { "en": "Sebutkan Contoh Nomor Port Terkenal?", "id": "HTTP Port 80, HTTPS Port 443." },
  { "en": "Apa Itu Firewall?", "id": "Sistem Keamanan Jaringan." },
  { "en": "Apa Fungsi Utama Firewall?", "id": "Menyaring Lalu Lintas Jaringan Masuk." },
  { "en": "Apa Itu Enkripsi?", "id": "Proses Mengamankan Data (Plaintext)." },
  { "en": "Apa Itu Dekripsi?", "id": "Proses Membuka Data Terenkripsi (Ciphertext)." },
  { "en": "Apa Itu Plaintext?", "id": "Data Asli Sebelum Dienkripsi." },
  { "en": "Apa Itu Ciphertext?", "id": "Data Yang Telah Dienkripsi." },
  { "en": "Apa Itu Kunci Enkripsi?", "id": "Informasi Rahasia Untuk Enkripsi Dekripsi." },
  { "en": "Apa Itu Enkripsi Simetris?", "id": "Menggunakan Kunci Sama Untuk Enkripsi Dekripsi." },
  { "en": "Apa Itu Enkripsi Asimetris?", "id": "Menggunakan Kunci Publik Dan Privat." },
  { "en": "Apa Itu Kunci Publik?", "id": "Kunci Untuk Enkripsi, Boleh Dibagikan." },
  { "en": "Apa Itu Kunci Privat?", "id": "Kunci Untuk Dekripsi, Harus Rahasia." },
  { "en": "Apa Kepanjangan Dari VPN (Virtual Private Network)?", "id": "Virtual Private Network." },
  { "en": "Apa Fungsi VPN (Virtual Private Network)?", "id": "Menciptakan Koneksi Jaringan Aman." },
  { "en": "Apa Itu Sampling Dalam Sinyal?", "id": "Proses Mengambil Sampel Sinyal Analog." },
  { "en": "Apa Itu Kuantisasi (Quantization)?", "id": "Proses Memetakan Sampel Ke Level." },
  { "en": "Apa Itu Encoding?", "id": "Proses Konversi Data Ke Format." },
  { "en": "Apa Kepanjangan Dari PCM (Pulse Code Modulation)?", "id": "Pulse Code Modulation." },
  { "en": "Apa Itu PCM (Pulse Code Modulation)?", "id": "Metode Konversi Analog Ke Digital." },
  { "en": "Apa Itu Bit?", "id": "Unit Data Terkecil (0 Atau 1)." },
  { "en": "Apa Itu Byte?", "id": "Kumpulan Delapan Bit (8 Bit)." },
  { "en": "Apa Itu Kilobyte (KB)?", "id": "Sekitar Seribu Byte." },
  { "en": "Apa Itu Megabyte (MB)?", "id": "Sekitar Satu Juta Byte." },
  { "en": "Apa Itu Gigabyte (GB)?", "id": "Sekitar Satu Miliar Byte." },
  { "en": "Apa Itu Terabyte (TB)?", "id": "Sekitar Satu Triliun Byte." },
  { "en": "Apa Itu Error Detection?", "id": "Proses Mendeteksi Kesalahan Transmisi." },
  { "en": "Apa Itu Error Correction?", "id": "Proses Memperbaiki Kesalahan Transmisi." },
  { "en": "Apa Itu Parity Bit?", "id": "Bit Tambahan Untuk Deteksi Error." },
  { "en": "Apa Itu Checksum?", "id": "Nilai Hitungan Untuk Verifikasi Data." },
  { "en": "Apa Kepanjangan Dari CRC (Cyclic Redundancy Check)?", "id": "Cyclic Redundancy Check." },
  { "en": "Apa Itu CRC (Cyclic Redundancy Check)?", "id": "Metode Deteksi Error Yang Kuat." },
  { "en": "Apa Itu Jaringan Telepon?", "id": "Jaringan Untuk Komunikasi Suara." },
  { "en": "Apa Kepanjangan Dari PSTN (Public Switched Telephone Network)?", "id": "Public Switched Telephone Network." },
  { "en": "Apa Itu PSTN (Public Switched Telephone Network)?", "id": "Jaringan Telepon Publik Berbasis Kabel." },
  { "en": "Apa Kepanjangan Dari PBX (Private Branch Exchange)?", "id": "Private Branch Exchange." },
  { "en": "Apa Itu PBX (Private Branch Exchange)?", "id": "Sistem Telepon Internal Perusahaan." },
  { "en": "Apa Kepanjangan Dari VoIP (Voice over Internet Protocol)?", "id": "Voice over Internet Protocol." },
  { "en": "Apa Itu VoIP (Voice over Internet Protocol)?", "id": "Layanan Suara Melalui Jaringan IP." },
  { "en": "Apa Kepanjangan Dari DSL (Digital Subscriber Line)?", "id": "Digital Subscriber Line." },
  { "en": "Apa Itu DSL (Digital Subscriber Line)?", "id": "Teknologi Internet Lewat Saluran Telepon." },
  { "en": "Apa Kepanjangan Dari ADSL (Asymmetric Digital Subscriber Line)?", "id": "Asymmetric Digital Subscriber Line." },
  { "en": "Apa Ciri Khas ADSL (Asymmetric Digital Subscriber Line)?", "id": "Kecepatan Unduh Lebih Cepat Unggah." },
  { "en": "Apa Kepanjangan Dari SDSL (Symmetric Digital Subscriber Line)?", "id": "Symmetric Digital Subscriber Line." },
  { "en": "Apa Ciri Khas SDSL (Symmetric Digital Subscriber Line)?", "id": "Kecepatan Unduh Unggah Seimbang." },
  { "en": "Apa Itu Kabel Modem?", "id": "Perangkat Internet Lewat Jaringan TV." },
  { "en": "Apa Kepanjangan Dari ISDN (Integrated Services Digital Network)?", "id": "Integrated Services Digital Network." },
  { "en": "Apa Itu ISDN (Integrated Services Digital Network)?", "id": "Standar Jaringan Digital Untuk Suara Data." },
  { "en": "Apa Kepanjangan Dari Wi-Fi (Wireless Fidelity)?", "id": "Wireless Fidelity (Secara Umum)." },
  { "en": "Apa Itu Wi-Fi (Wireless Fidelity)?", "id": "Teknologi Jaringan Nirkabel Lokal." },
  { "en": "Apa Kepanjangan Dari WLAN (Wireless Local Area Network)?", "id": "Wireless Local Area Network." },
  { "en": "Apa Standar Untuk WLAN (Wireless Local Area Network)?", "id": "IEEE 802.11." },
  { "en": "Apa Itu Bluetooth?", "id": "Teknologi Nirkabel Jarak Pendek." },
  { "en": "Apa Kepanjangan Dari PAN (Personal Area Network)?", "id": "Personal Area Network." },
  { "en": "Sebutkan Contoh PAN (Personal Area Network)?", "id": "Bluetooth, Zigbee." },
  { "en": "Apa Kepanjangan Dari NFC (Near Field Communication)?", "id": "Near Field Communication." },
  { "en": "Apa Itu NFC (Near Field Communication)?", "id": "Komunikasi Nirkabel Jarak Sangat Dekat." },
  { "en": "Apa Kepanjangan Dari 1G?", "id": "Generasi Pertama Jaringan Seluler." },
  { "en": "Apa Teknologi 1G?", "id": "Analog, Hanya Untuk Suara." },
  { "en": "Apa Kepanjangan Dari 2G?", "id": "Generasi Kedua Jaringan Seluler." },
  { "en": "Apa Teknologi 2G?", "id": "Digital, Suara Dan SMS." },
  { "en": "Apa Kepanjangan Dari SMS (Short Message Service)?", "id": "Short Message Service." },
  { "en": "Apa Kepanjangan Dari 3G?", "id": "Generasi Ketiga Jaringan Seluler." },
  { "en": "Apa Teknologi 3G?", "id": "Digital, Suara, SMS, Data." },
  { "en": "Apa Kepanjangan Dari 4G?", "id": "Generasi Keempat Jaringan Seluler." },
  { "en": "Apa Teknologi 4G?", "id": "Berbasis IP, Kecepatan Tinggi." },
  { "en": "Apa Kepanjangan Dari LTE (Long Term Evolution)?", "id": "Long Term Evolution." },
  { "en": "Apa Kepanjangan Dari 5G?", "id": "Generasi Kelima Jaringan Seluler." },
  { "en": "Apa Kelebihan 5G?", "id": "Sangat Cepat, Latensi Rendah." },
  { "en": "Apa Itu Latensi (Latency)?", "id":". " },
  { "en": "Apa Itu Throughput?", "id": "Laju Transfer Data Efektif Sebenarnya." },
  { "en": "Apa Beda Bandwidth Dan Throughput?", "id": "Bandwidth Kapasitas Maksimal, Throughput Aktual." },
  { "en": "Apa Itu Jitter?", "id": "Variasi Waktu Tiba Paket Data." },
  { "en": "Apa Dampak Jitter Yang Tinggi?", "id": "Kualitas Suara Video Buruk." },
  { "en": "Apa Itu Packet Loss?", "id": "Kehilangan Paket Data Selama Transmisi." },
  { "en": "Apa Penyebab Packet Loss?", "id": "Kepadatan Jaringan, Sinyal Lemah." },
  { "en": "Apa Itu Transmisi Asinkron?", "id": "Pengiriman Data Tanpa Sinyal Clock." },
  { "en": "Bagaimana Transmisi Asinkron Bekerja?", "id": "Menggunakan Start Bit Dan Stop Bit." },
  { "en": "Apa Itu Transmisi Sinkron?", "id": "Pengiriman Data Disertai Sinyal Clock." },
  { "en": "Mana Lebih Cepat, Sinkron Atau Asinkron?", "id": "Transmisi Sinkron Jauh Lebih Cepat." },
  { "en": "Apa Itu Baseband?", "id": "Sinyal Digital Ditransmisikan Langsung." },
  { "en": "Apa Itu Broadband?", "id": "Beberapa Sinyal Ditransmisikan Bersamaan." },
  { "en": "Contoh Transmisi Baseband?", "id": "Jaringan Ethernet." },
  { "en": "Contoh Transmisi Broadband?", "id": "TV Kabel, DSL." },
  { "en": "Apa Kepanjangan Dari IEEE?", "id": "Institute of Electrical and Electronics Engineers." },
  { "en": "Apa Peran IEEE Dalam Telekomunikasi?", "id": "Mengembangkan Standar Jaringan." },
  { "en": "Apa Itu Standar IEEE 802.3?", "id": "Standar Untuk Ethernet." },
  { "en": "Apa Itu Ethernet?", "id": "Teknologi Jaringan LAN Kabel." },
  { "en": "Apa Itu Standar IEEE 802.11?", "id": "Standar Untuk WLAN (Wi-Fi)." },
  { "en": "Apa Itu Access Point (AP)?", "id": "Perangkat Penghubung Nirkabel Ke Jaringan." },
  { "en": "Apa Kepanjangan Dari SSID?", "id": "Service Set Identifier." },
  { "en": "Apa Itu SSID (Service Set Identifier)?", "id": "Nama Unik Jaringan Wi-Fi." },
  { "en": "Apa Kepanjangan Dari WEP?", "id": "Wired Equivalent Privacy." },
  { "en": "Apa Itu WEP (Wired Equivalent Privacy)?", "id": "Standar Keamanan Wi-Fi Lama (Lemah)." },
  { "en": "Apa Kepanjangan Dari WPA?", "id": "Wi-Fi Protected Access." },
  { "en": "Apa Itu WPA (Wi-Fi Protected Access)?", "id": "Standar Keamanan Wi-Fi Pengganti WEP." },
  { "en": "Apa Kepanjangan Dari WPA2?", "id": "Wi-Fi Protected Access 2." },
  { "en": "Apa Itu WPA2 (Wi-Fi Protected Access 2)?", "id": "Standar Keamanan Wi-Fi Lebih Kuat." },
  { "en": "Apa Kepanjangan Dari ITU?", "id": "International Telecommunication Union." },
  { "en": "Apa Peran ITU (International Telecommunication Union)?", "id": "Badan Standarisasi Telekomunikasi PBB." },
  { "en": "Apa Itu Spektrum Frekuensi Radio?", "id": "Rentang Frekuensi Gelombang Radio." },
  { "en": "Mengapa Spektrum Frekuensi Diatur?", "id": "Untuk Menghindari Interferensi Sinyal." },
  { "en": "Apa Itu Interferensi?", "id": "Gangguan Sinyal Akibat Sinyal Lain." },
  { "en": "Apa Itu Crosstalk?", "id": "Interferensi Antar Kabel Yang Berdekatan." },
  { "en": "Apa Itu Sinyal Pembawa (Carrier Signal)?", "id": "Gelombang Frekuensi Tinggi Untuk Modulasi." },
  { "en": "Apa Itu Sideband?", "id": "Pita Frekuensi Samping Sinyal Modulasi." },
  { "en": "Apa Itu Duplexing?", "id": "Metode Komunikasi Dua Arah." },
  { "en": "Apa Kepanjangan Dari FDD (Frequency Division Duplexing)?", "id": "Frequency Division Duplexing." },
  { "en": "Apa Itu FDD (Frequency Division Duplexing)?", "id": "Duplexing Menggunakan Frekuensi Berbeda." },
  { "en": "Apa Kepanjangan Dari TDD (Time Division Duplexing)?", "id": "Time Division Duplexing." },
  { "en": "Apa Itu TDD (Time Division Duplexing)?", "id": "Duplexing Menggunakan Slot Waktu Berbeda." },
  { "en": "Apa Itu Antena?", "id": "Perangkat Pemancar Penerima Gelombang Elektromagnetik." },
  { "en": "Apa Itu Penguatan Antena (Antenna Gain)?", "id": "Kemampuan Antena Fokus Sinyal." },
  { "en": "Apa Itu Antena Omni-directional?", "id": "Memancarkan Sinyal Ke Segala Arah." },
  { "en": "Apa Itu Antena Directional?", "id": "Memancarkan Sinyal Ke Satu Arah." },
  { "en": "Apa Itu Polarisasi Gelombang?", "id": "Orientasi Arah Getar Gelombang." },
  { "en": "Apa Itu Propagasi Gelombang?", "id": "Cara Gelombang Merambat." },
  { "en": "Apa Itu Propagasi Gelombang Tanah (Ground Wave)?", "id": "Merambat Mengikuti Permukaan Bumi." },
  { "en": "Apa Itu Propagasi Gelombang Langit (Sky Wave)?", "id": "Merambat Dipantulkan Lapisan Ionosfer." },
  { "en": "Apa Itu Propagasi Garis Pandang (Line of Sight)?", "id": "Merambat Lurus, Terhalang Hambatan." },
  { "en": "Apa Kepanjangan Dari BTS (Base Transceiver Station)?", "id": "Base Transceiver Station." },
  { "en": "Apa Fungsi BTS (Base Transceiver Station)?", "id": "Menghubungkan Perangkat Seluler Ke Jaringan." },
  { "en": "Apa Kepanjangan Dari MSC (Mobile Switching Center)?", "id": "Mobile Switching Center." },
  { "en": "Apa Fungsi MSC (Mobile Switching Center)?", "id": "Pusat Penyambungan Jaringan Seluler." },
  { "en": "Apa Itu Handover (Handoff)?", "id": "Proses Perpindahan Perangkat Antar BTS." },
  { "en": "Apa Kepanjangan Dari SIM (Subscriber Identity Module)?", "id": "Subscriber Identity Module." },
  { "en": "Apa Fungsi Kartu SIM (Subscriber Identity Module)?", "id": "Menyimpan Identitas Pelanggan Seluler." },
  { "en": "Apa Kepanjangan Dari IMEI (International Mobile Equipment Identity)?", "id": "International Mobile Equipment Identity." },
  { "en": "Apa Itu IMEI (International Mobile Equipment Identity)?", "id": "Nomor Identitas Unik Perangkat Seluler." },
  { "en": "Apa Itu Roaming?", "id": "Menggunakan Layanan Seluler Di Luar." },
  { "en": "Apa Kepanjangan Dari GPRS (General Packet Radio Service)?", "id": "General Packet Radio Service." },
  { "en": "Apa Itu GPRS (General Packet Radio Service)?", "id": "Layanan Data Paket Pada Jaringan 2G." },
  { "en": "Apa Kepanjangan Dari EDGE (Enhanced Data rates for GSM Evolution)?", "id": "Enhanced Data rates for GSM Evolution." },
  { "en": "Apa Itu EDGE (Enhanced Data rates for GSM Evolution)?", "id": "Peningkatan Kecepatan Data Dari GPRS." },
  { "en": "Apa Kepanjangan Dari HSPA (High-Speed Packet Access)?", "id": "High-Speed Packet Access." },
  { "en": "Apa Itu HSPA (High-Speed Packet Access)?", "id": "Peningkatan Kecepatan Data Jaringan 3G." },
  { "en": "Apa Kepanjangan Dari WiMAX (Worldwide Interoperability for Microwave Access)?", "id": "Worldwide Interoperability for Microwave Access." },
  { "en": "Apa Itu WiMAX (Worldwide Interoperability for Microwave Access)?", "id": "Teknologi Akses Nirkabel Broadband." },
  { "en": "Apa Itu Kode Biner?", "id": "Sistem Bilangan Berbasis Dua (0, 1)." },
  { "en": "Apa Itu Baud Rate?", "id": "Jumlah Perubahan Sinyal Per Detik." },
  { "en": "Apa Beda Bit Rate Dan Baud Rate?", "id": "Tidak Selalu Sama, Tergantung Modulasi." },
  { "en": "Apa Itu Nyquist Theorem?", "id": "Menentukan Laju Sampling Minimum." },
  { "en": "Apa Itu Shannon-Hartley Theorem?", "id": "Menentukan Kapasitas Saluran Maksimal." },
  { "en": "Apa Itu Saluran Transmisi?", "id": "Media Yang Menghubungkan Pengirim Penerima." },
  { "en": "Apa Itu Codec?", "id": "Perangkat Lunak Coder-Decoder." },
  { "en": "Apa Fungsi Codec?", "id": "Mengkompresi Dan Mendekompresi Data." },
  { "en": "Apa Itu Kompresi Data?", "id": "Proses Mengecilkan Ukuran Data." },
  { "en": "Apa Itu Kompresi Lossy?", "id": "Kompresi Dengan Kehilangan Sebagian Data." },
  { "en": "Sebutkan Contoh Kompresi Lossy?", "id": "JPEG, MP3, MPEG." },
  { "en": "Apa Itu Kompresi Lossless?", "id": "Kompresi Tanpa Kehilangan Data Asli." },
  { "en": "Sebutkan Contoh Kompresi Lossless?", "id": "ZIP, PNG, FLAC." },
  { "en": "Apa Kepanjangan Dari QAM (Quadrature Amplitude Modulation)?", "id": "Quadrature Amplitude Modulation." },
  { "en": "Apa Itu QAM (Quadrature Amplitude Modulation)?", "id": "Teknik Modulasi Gabungan Amplitudo Fasa." },
  { "en": "Apa Itu Network Node?", "id": "Titik Koneksi Dalam Jaringan." },
  { "en": "Apa Itu Routing?", "id": "Proses Menentukan Jalur Paket Data." },
  { "en": "Apa Itu Tabel Routing?", "id": "Database Yang Digunakan Untuk Routing." },
  { "en": "Apa Itu Routing Statis?", "id": "Jalur Routing Dikonfigurasi Manual." },
  { "en": "Apa Itu Routing Dinamis?", "id": "Jalur Routing Diperbarui Otomatis." },
  { "en": "Sebutkan Contoh Protokol Routing Dinamis?", "id": "RIP, OSPF, BGP." },
  { "en": "Apa Kepanjangan Dari RIP (Routing Information Protocol)?", "id": "Routing Information Protocol." },
  { "en": "Apa Kepanjangan Dari OSPF (Open Shortest Path First)?", "id": "Open Shortest Path First." },
  { "en": "Apa Kepanjangan Dari BGP (Border Gateway Protocol)?", "id": "Border Gateway Protocol." },
  { "en": "Apa Itu Internet Backbone?", "id": "Infrastruktur Jaringan Utama Internet." },
  { "en": "Apa Kepanjangan Dari ISP (Internet Service Provider)?", "id": "Internet Service Provider." },
  { "en": "Apa Itu ISP (Internet Service Provider)?", "id": "Perusahaan Penyedia Layanan Internet." },
  { "en": "Apa Kepanjangan Dari URL?", "id": "Uniform Resource Locator." },
  { "en": "Apa Itu URL (Uniform Resource Locator)?", "id": "Alamat Spesifik Sumber Daya Internet." },
  { "en": "Apa Itu Domain Name?", "id": "Nama Unik Identifikasi Website." },
  { "en": "Apa Kepanjangan Dari TLD (Top-Level Domain)?", "id": "Top-Level Domain." },
  { "en": "Sebutkan Contoh TLD (Top-Level Domain)?", "id": ".com, .org, .net, .id." },
  { "en": "Apa Kepanjangan Dari IPV4 (Internet Protocol Version 4)?", "id": "Internet Protocol Version 4." },
  { "en": "Berapa Panjang Alamat IPV4 (Internet Protocol Version 4)?", "id": "32-Bit." },
  { "en": "Apa Kepanjangan Dari IPV6 (Internet Protocol Version 6)?", "id": "Internet Protocol Version 6." },
  { "en": "Berapa Panjang Alamat IPV6 (Internet Protocol Version 6)?", "id": "128-Bit." },
  { "en": "Mengapa IPV6 (Internet Protocol Version 6) Dibuat?", "id": "Menggantikan IPV4 Yang Habis." },
  { "en": "Apa Itu Subnet Mask?", "id": "Penentu Porsi Network ID Host ID." },
  { "en": "Apa Fungsi Subnetting?", "id": "Membagi Jaringan IP Menjadi Sub-Jaringan." },
  { "en": "Apa Itu Gateway?", "id": "Gerbang Penghubung Antar Jaringan Berbeda." },
  { "en": "Apa Itu Default Gateway?", "id": "Router Tujuan Paket Jaringan Eksternal." },
  { "en": "Apa Kepanjangan Dari DHCP (Dynamic Host Configuration Protocol)?", "id": "Dynamic Host Configuration Protocol." },
  { "en": "Apa Fungsi DHCP (Dynamic Host Configuration Protocol)?", "id": "Memberikan Alamat IP Secara Otomatis." },
  { "en": "Apa Kepanjangan Dari NAT (Network Address Translation)?", "id": "Network Address Translation." },
  { "en": "Apa Fungsi NAT (Network Address Translation)?", "id": "Menerjemahkan Alamat IP Privat Publik." },
  { "en": "Apa Itu Alamat IP Privat?", "id": "Alamat IP Untuk Jaringan Lokal Internal." },
  { "en": "Apa Itu Alamat IP Publik?", "id": "Alamat IP Unik Di Internet Global." },
  { "en": "Apa Kepanjangan Dari ICMP (Internet Control Message Protocol)?", "id": "Internet Control Message Protocol." },
  { "en": "Apa Fungsi ICMP (Internet Control Message Protocol)?", "id": "Mengirim Pesan Kesalahan Diagnostik Jaringan." },
  { "en": "Apa Itu Perintah 'Ping'?", "id": "Menguji Konektivitas Jaringan (Gunakan ICMP)." },
  { "en": "Apa Itu Perintah 'Traceroute'?", "id": "Melacak Rute Paket Jaringan." },
  { "en": "Apa Kepanjangan Dari ARP (Address Resolution Protocol)?", "id": "Address Resolution Protocol." },
  { "en": "Apa Fungsi ARP (Address Resolution Protocol)?", "id": "Memetakan Alamat IP Ke MAC Address." },
  { "en": "Apa Kepanjangan Dari RARP (Reverse Address Resolution Protocol)?", "id": "Reverse Address Resolution Protocol." },
  { "en": "Apa Fungsi RARP (Reverse Address Resolution Protocol)?", "id": "Memetakan MAC Address Ke Alamat IP." },
  { "en": "Apa Itu Domain?", "id": "Nama Alias Untuk Alamat IP Server." },
  { "en": "Apa Itu Hosting?", "id": "Layanan Penyimpanan Data Website." },
  { "en": "Apa Itu Web Server?", "id": "Perangkat Lunak Melayani Permintaan HTTP." },
  { "en": "Sebutkan Contoh Web Server?", "id": "Apache, Nginx, LiteSpeed." },
  { "en": "Apa Itu Browser?", "id": "Aplikasi Untuk Mengakses Website." },
  { "en": "Apa Kepanjangan Dari HTML (Hypertext Markup Language)?", "id": "Hypertext Markup Language." },
  { "en": "Apa Itu HTML (Hypertext Markup Language)?", "id": "Bahasa Penanda Untuk Struktur Halaman." },
  { "en": "Apa Kepanjangan Dari CSS (Cascading Style Sheets)?", "id": "Cascading Style Sheets." },
  { "en": "Apa Fungsi CSS (Cascading Style Sheets)?", "id": "Mengatur Tampilan Visual Halaman Web." },
  { "en": "Apa Itu Cookie?", "id": "Data Kecil Disimpan Di Browser." },
  { "en": "Apa Itu Cache?", "id": "Penyimpanan Data Temporer Mempercepat Akses." },
  { "en": "Apa Itu Streaming?", "id": "Transmisi Data Audio Video Kontinu." },
  { "en": "Apa Itu Data Center?", "id": "Fasilitas Pusat Penyimpanan Data Server." },
  { "en": "Apa Itu Cloud Computing?", "id": "Layanan Komputasi Melalui Internet." },
  { "en": "Apa Kepanjangan Dari IaaS (Infrastructure as a Service)?", "id": "Infrastructure as a Service." },
  { "en": "Apa Kepanjangan Dari PaaS (Platform as a Service)?", "id": "Platform as a Service." },
  { "en": "Apa Kepanjangan Dari SaaS (Software as a Service)?", "id": "Software as a Service." },
  { "en": "Apa Itu Telegrafi?", "id": "Transmisi Pesan Teks Jarak Jauh." },
  { "en": "Apa Itu Kode Morse?", "id": "Sistem Representasi Huruf Angka (Titik Garis)." },
  { "en": "Siapa Penemu Telepon?", "id": "Alexander Graham Bell." },
  { "en": "Siapa Penemu Radio?", "id": "Guglielmo Marconi." },
  { "en": "Apa Itu Gelombang Elektromagnetik?", "id": "Gelombang Membawa Energi Radiasi Elektromagnetik." },
  { "en": "Apa Itu Spektrum Elektromagnetik?", "id": "Rentang Semua Jenis Radiasi Elektromagnetik." },
  { "en": "Urutkan Spektrum Frekuensi Terendah Ke Tertinggi?", "id": "Radio, Mikro, Inframerah, Cahaya, UV, X, Gamma." },
  { "en": "Apa Itu Fading?", "id": "Fluktuasi Kekuatan Sinyal Nirkabel." },
  { "en": "Apa Itu Multipath Fading?", "id": "Fading Akibat Pantulan Sinyal." },
  { "en": "Apa Itu Line Coding?", "id": "Metode Mengubah Data Digital Ke Sinyal." },
  { "en": "Apa Kepanjangan Dari NRZ (Non-Return-to-Zero)?", "id": "Non-Return-to-Zero." },
  { "en": "Apa Itu NRZ (Non-Return-to-Zero)?", "id": "Line Coding Sederhana (Tegangan Tetap)." },
  { "en": "Apa Kepanjangan Dari RZ (Return-to-Zero)?", "id": "Return-to-Zero." },
  { "en": "Apa Itu RZ (Return-to-Zero)?", "id": "Line Coding (Kembali Ke Nol)." },
  { "en": "Apa Itu Manchester Coding?", "id": "Line Coding (Transisi Di Tengah Bit)." },
  { "en": "Apa Keuntungan Manchester Coding?", "id": "Memiliki Sinkronisasi Clock." },
  { "en": "Apa Itu Bipolar Encoding?", "id": "Line Coding (Tiga Level Tegangan)." },
  { "en": "Apa Kepanjangan Dari AMPS (Advanced Mobile Phone System)?", "id": "Advanced Mobile Phone System." },
  { "en": "Apa Itu AMPS (Advanced Mobile Phone System)?", "id": "Standar Jaringan Seluler 1G (Analog)." },
  { "en": "Apa Kepanjangan Dari TDMA (Time Division Multiple Access)?", "id": "Time Division Multiple Access." },
  { "en": "Apa Itu TDMA (Time Division Multiple Access)?", "id": "Metode Akses Berbagi Slot Waktu." },
  { "en": "Apa Kepanjangan Dari FDMA (Frequency Division Multiple Access)?", "id": "Frequency Division Multiple Access." },
  { "en": "Apa Itu FDMA (Frequency Division Multiple Access)?", "id": "Metode Akses Berbagi Frekuensi." },
  { "en": "Apa Itu CDMA (Code Division Multiple Access)?", "id": "Metode Akses Berbagi Kode Unik." },
  { "en": "Apa Kepanjangan Dari OFDMA (Orthogonal Frequency Division Multiple Access)?", "id": "Orthogonal Frequency Division Multiple Access." },
  { "en": "Dimana OFDMA (Orthogonal Frequency Division Multiple Access) Digunakan?", "id": "Jaringan 4G LTE Dan 5G." },
  { "en": "Apa Itu Sel (Cell) Dalam Jaringan Seluler?", "id": "Area Geografis Dilayani Satu BTS." },
  { "en": "Apa Itu Frekuensi Reuse?", "id": "Penggunaan Ulang Frekuensi Di Sel Berbeda." },
  { "en": "Apa Itu Sektor Antena?", "id": "Pembagian Area Sel Menjadi Sektor." },
  { "en": "Apa Kepanjangan Dari BSC (Base Station Controller)?", "id": "Base Station Controller." },
  { "en": "Apa Fungsi BSC (Base Station Controller)?", "id": "Mengontrol Beberapa BTS." },
  { "en": "Apa Kepanjangan Dari GPRS (General Packet Radio Service) Core Network?", "id": "Jaringan Inti GPRS." },
  { "en": "Apa Kepanjangan Dari SGSN (Serving GPRS Support Node)?", "id": "Serving GPRS Support Node." },
  { "en": "Apa Kepanjangan Dari GGSN (Gateway GPRS Support Node)?", "id": "Gateway GPRS Support Node." },
  { "en": "Apa Kepanjangan Dari UMTS (Universal Mobile Telecommunications System)?", "id": "Universal Mobile Telecommunications System." },
  { "en": "Apa Itu UMTS (Universal Mobile Telecommunications System)?", "id": "Standar Utama Jaringan 3G." },
  { "en": "Apa Kepanjangan Dari HLR (Home Location Register)?", "id": "Home Location Register." },
  { "en": "Apa Fungsi HLR (Home Location Register)?", "id": "Database Utama Informasi Pelanggan." },
  { "en": "Apa Kepanjangan Dari VLR (Visitor Location Register)?", "id": "Visitor Location Register." },
  { "en": "Apa Fungsi VLR (Visitor Location Register)?", "id": "Database Temporer Pelanggan Roaming." },
  { "en": "Apa Kepanjangan Dari EPC (Evolved Packet Core)?", "id": "Evolved Packet Core." },
  { "en": "Apa Itu EPC (Evolved Packet Core)?", "id": "Arsitektur Jaringan Inti Untuk 4G LTE." },
  { "en": "Apa Kepanjangan Dari MME (Mobility Management Entity)?", "id": "Mobility Management Entity." },
  { "en": "Apa Fungsi MME (Mobility Management Entity)?", "id": "Mengelola Mobilitas Perangkat Di LTE." },
  { "en": "Apa Kepanjangan Dari S-GW (Serving Gateway)?", "id": "Serving Gateway." },
  { "en": "Apa Fungsi S-GW (Serving Gateway)?", "id": "Merutekan Paket Data Pengguna." },
  { "en": "Apa Kepanjangan Dari P-GW (PDN Gateway)?", "id": "Packet Data Network Gateway." },
  { "en": "Apa Fungsi P-GW (PDN Gateway)?", "id": "Gerbang Antara Jaringan LTE Internet." },
  { "en": "Apa Kepanjangan Dari eNodeB (Evolved Node B)?", "id": "Evolved Node B." },
  { "en": "Apa Itu eNodeB (Evolved Node B)?", "id": "Nama Lain BTS Pada Jaringan 4G." },
  { "en": "Apa Kepanjangan Dari IMS (IP Multimedia Subsystem)?", "id": "IP Multimedia Subsystem." },
  { "en": "Apa Fungsi IMS (IP Multimedia Subsystem)?", "id": "Menyediakan Layanan Multimedia Berbasis IP." },
  { "en": "Apa Kepanjangan Dari VoLTE (Voice over LTE)?", "id": "Voice over Long Term Evolution." },
  { "en": "Apa Itu VoLTE (Voice over LTE)?", "id": "Layanan Suara Melalui Jaringan LTE." },
  { "en": "Apa Itu SON (Self-Organizing Network)?", "id": "Jaringan Yang Mengkonfigurasi Diri." },
  { "en": "Apa Itu Small Cell?", "id": "BTS Kecil Untuk Area Padat." },
  { "en": "Apa Itu Femtocell?", "id": "Sel Sangat Kecil (Rumah Kantor)." },
  { "en": "Apa Itu Picocell?", "id": "Sel Kecil (Area Publik Internal)." },
  { "en": "Apa Itu Microcell?", "id": "Sel Lebih Kecil Dari Macrocell." },
  { "en": "Apa Itu Macrocell?", "id": "Sel Besar (Area Luas)." },
  { "en": "Apa Itu Backhaul?", "id": "Koneksi Antara BTS Ke Jaringan Inti." },
  { "en": "Apa Itu Fronthaul?", "id": "Koneksi Dalam Arsitektur BTS Terdistribusi." },
  { "en": "Apa Kepanjangan Dari IoT (Internet of Things)?", "id": "Internet of Things." },
  { "en": "Apa Itu IoT (Internet of Things)?", "id": "Jaringan Perangkat Fisik Saling Terhubung." },
  { "en": "Apa Kepanjangan Dari M2M (Machine-to-Machine)?", "id": "Machine-to-Machine." },
  { "en": "Apa Itu Komunikasi M2M (Machine-to-Machine)?", "id": "Komunikasi Langsung Antar Mesin." },
  { "en": "Apa Kepanjangan Dari RFID (Radio-Frequency Identification)?", "id": "Radio-Frequency Identification." },
  { "en": "Apa Fungsi RFID (Radio-Frequency Identification)?", "id": "Identifikasi Objek Menggunakan Gelombang Radio." },
  { "en": "Apa Itu Tag RFID (Radio-Frequency Identification)?", "id": "Label Elektronik Penyimpan Data." },
  { "en": "Apa Itu Reader RFID (Radio-Frequency Identification)?", "id": "Pembaca Data Dari Tag RFID." },
  { "en": "Apa Itu Sensor?", "id": "Perangkat Pendeteksi Perubahan Lingkungan." },
  { "en": "Apa Itu Aktuator?", "id": "Perangkat Penggerak Merespon Sinyal." },
  { "en": "Apa Kepanjangan Dari LPWAN (Low-Power Wide-Area Network)?", "id": "Low-Power Wide-Area Network." },
  { "en": "Apa Itu LPWAN (Low-Power Wide-Area Network)?", "id": "Jaringan Nirkabel Jangkauan Luas Daya." },
  { "en": "Sebutkan Contoh Teknologi LPWAN?", "id": "LoRa, Sigfox, NB-IoT." },
  { "en": "Apa Kepanjangan Dari LoRa (Long Range)?", "id": "Long Range." },
  { "en": "Apa Kepanjangan Dari LoRaWAN (Long Range Wide Area Network)?", "id": "Long Range Wide Area Network." },
  { "en": "Apa Kepanjangan Dari NB-IoT (NarrowBand-IoT)?", "id": "NarrowBand-Internet of Things." },
  { "en": "Apa Itu Jaringan Sensor Nirkabel?", "id": "Jaringan Sensor Terdistribusi Secara Nirkabel." },
  { "en": "Apa Itu Repeater Seluler?", "id": "Perangkat Penguat Sinyal Seluler Lemah." },
  { "en": "Apa Itu Redundansi?", "id": "Duplikasi Komponen Jaringan Kritis." },
  { "en": "Mengapa Redundansi Jaringan Penting?", "id": "Menjaga Ketersediaan Layanan Saat Gagal." },
  { "en": "Apa Itu Failover?", "id": "Proses Pengalihan Ke Sistem Cadangan." },
  { "en": "Apa Itu Load Balancing?", "id": "Distribusi Beban Kerja Antar Server." },
  { "en": "Apa Kepanjangan Dari SDN (Software-Defined Networking)?", "id": "Software-Defined Networking." },
  { "en": "Apa Itu SDN (Software-Defined Networking)?", "id": "Arsitektur Jaringan Terpusat Terprogram." },
  { "en": "Apa Kepanjangan Dari NFV (Network Functions Virtualization)?", "id": "Network Functions Virtualization." },
  { "en": "Apa Itu NFV (Network Functions Virtualization)?", "id": "Virtualisasi Fungsi Jaringan Perangkat Keras." },
  { "en": "Apa Itu Control Plane?", "id": "Bagian Jaringan Mengatur Pengiriman Data." },
  { "en": "Apa Itu Data Plane?", "id": "Bagian Jaringan Meneruskan Data Aktual." },
  { "en": "Apa Keuntungan SDN (Software-Defined Networking)?", "id": "Fleksibel, Terpusat, Efisien." },
  { "en": "Apa Itu Kabel Bawah Laut?", "id": "Kabel Serat Optik Di Dasar Laut." },
  { "en": "Apa Fungsi Kabel Bawah Laut?", "id": "Menghubungkan Komunikasi Antar Benua." },
  { "en": "Apa Kepanjangan Dari DWDM (Dense Wavelength Division Multiplexing)?", "id": "Dense Wavelength Division Multiplexing." },
  { "en": "Apa Itu DWDM (Dense Wavelength Division Multiplexing)?", "id": "Multiplexing Banyak Sinyal Cahaya." },
  { "en": "Apa Keuntungan DWDM (Dense Wavelength Division Multiplexing)?", "id": "Kapasitas Sangat Besar Satu Serat." },
  { "en": "Apa Itu Atenuasi Di Serat Optik?", "id": "Pelemahan Sinyal Cahaya." },
  { "en": "Apa Itu Dispersi Di Serat Optik?", "id": "Penyebaran Pulsa Sinyal Cahaya." },
  { "en": "Apa Itu Serat Optik Single-Mode?", "id": "Serat Optik Diameter Inti Kecil." },
  { "en": "Apa Keuntungan Serat Single-Mode?", "id": "Jarak Jauh, Kecepatan Tinggi." },
  { "en": "Apa Itu Serat Optik Multi-Mode?", "id": "Serat Optik Diameter Inti Besar." },
  { "en": "Apa Keuntungan Serat Multi-Mode?", "id": "Lebih Murah, Jarak Pendek." },
  { "en": "Apa Kepanjangan Dari LED (Light Emitting Diode)?", "id": "Light Emitting Diode." },
  { "en": "Apa Itu Laser?", "id": "Sumber Cahaya Koheren Intensitas Tinggi." },
  { "en": "Sumber Cahaya Apa Untuk Single-Mode?", "id": "Laser." },
  { "en": "Sumber Cahaya Apa Untuk Multi-Mode?", "id": "LED (Light Emitting Diode) Atau Laser." },
  { "en": "Apa Itu Fotodetektor?", "id": "Sensor Penerima Sinyal Cahaya." },
  { "en": "Apa Kepanjangan Dari OLT (Optical Line Terminal)?", "id": "Optical Line Terminal." },
  { "en": "Apa Fungsi OLT (Optical Line Terminal)?", "id": "Perangkat Pusat Jaringan Optik Pasif." },
  { "en": "Apa Kepanjangan Dari ONT (Optical Network Terminal)?", "id": "Optical Network Terminal." },
  { "en": "Apa Fungsi ONT (Optical Network Terminal)?", "id": "Perangkat Di Sisi Pelanggan." },
  { "en": "Apa Kepanjangan Dari PON (Passive Optical Network)?", "id": "Passive Optical Network." },
  { "en": "Apa Itu PON (Passive Optical Network)?", "id": "Jaringan Serat Optik Tanpa Listrik." },
  { "en": "Apa Itu Optical Splitter?", "id": "Pembagi Sinyal Cahaya Ke Cabang." },
  { "en": "Apa Kepanjangan Dari GPON (Gigabit Passive Optical Network)?", "id": "Gigabit Passive Optical Network." },
  { "en": "Apa Kepanjangan Dari EPON (Ethernet Passive Optical Network)?", "id": "Ethernet Passive Optical Network." },
  { "en": "Apa Kepanjangan Dari OTDR (Optical Time-Domain Reflectometer)?", "id": "Optical Time-Domain Reflectometer." },
  { "en": "Apa Fungsi OTDR (Optical Time-Domain Reflectometer)?", "id": "Alat Uji Karakteristik Serat Optik." },
  { "en": "Apa Itu Splicing Serat Optik?", "id": "Proses Penyambungan Dua Serat Optik." },
  { "en": "Apa Itu Fusion Splicing?", "id": "Penyambungan Serat Optik Dengan Pemanasan." },
  { "en": "Apa Itu Konektor Serat Optik?", "id": "Ujung Kabel Serat Optik." },
  { "en": "Sebutkan Contoh Konektor Serat Optik?", "id": "SC, LC, ST." },
  { "en": "Apa Itu Satelit Geostasioner (GEO)?", "id": "Satelit Mengorbit Sejajar Rotasi Bumi." },
  { "en": "Dimana Letak Orbit GEO (Geostationary Earth Orbit)?", "id": "Sekitar 35.786 Kilometer Di Atas." },
  { "en": "Apa Keuntungan Satelit GEO (Geostationary Earth Orbit)?", "id": "Cakupan Luas, Posisi Tetap." },
  { "en": "Apa Kerugian Satelit GEO (Geostationary Earth Orbit)?", "id": "Latensi Tinggi, Sinyal Lemah." },
  { "en": "Apa Kepanjangan Dari LEO (Low Earth Orbit)?", "id": "Low Earth Orbit." },
  { "en": "Dimana Letak Orbit LEO (Low Earth Orbit)?", "id": "Orbit Rendah (Di Bawah 2.000 Km)." },
  { "en": "Apa Keuntungan Satelit LEO (Low Earth Orbit)?", "id": "Latensi Rendah." },
  { "en": "Apa Kerugian Satelit LEO (Low Earth Orbit)?", "id": "Cakupan Sempit, Bergerak Cepat." },
  { "en": "Apa Kepanjangan Dari MEO (Medium Earth Orbit)?", "id": "Medium Earth Orbit." },
  { "en": "Dimana Letak Orbit MEO (Medium Earth Orbit)?", "id": "Antara LEO Dan GEO." },
  { "en": "Sebutkan Contoh Jaringan Satelit MEO?", "id": "GPS (Global Positioning System)." },
  { "en": "Apa Itu Transponder Satelit?", "id": "Penerima Dan Pemancar Sinyal Satelit." },
  { "en": "Apa Itu Uplink Satelit?", "id": "Transmisi Sinyal Dari Bumi Ke Satelit." },
  { "en": "Apa Itu Downlink Satelit?", "id": "Transmisi Sinyal Dari Satelit Ke Bumi." },
  { "en": "Apa Itu Stasiun Bumi (Ground Station)?", "id": "Fasilitas Komunikasi Dengan Satelit." },
  { "en": "Apa Itu Footprint Satelit?", "id": "Area Cakupan Sinyal Satelit." },
  { "en": "Apa Kepanjangan Dari VSAT (Very Small Aperture Terminal)?", "id": "Very Small Aperture Terminal." },
  { "en": "Apa Itu VSAT (Very Small Aperture Terminal)?", "id": "Stasiun Bumi Kecil (Antena Parabola)." },
  { "en": "Apa Itu Latensi Satelit?", "id": "Waktu Tunda Sinyal Satelit." },
  { "en": "Apa Itu Sun Outage?", "id": "Gangguan Sinyal Satelit Akibat Matahari." },
  { "en": "Apa Itu Propagasi Delay?", "id": "Waktu Sinyal Merambat." },
  { "en": "Apa Itu Transmisi Serial?", "id": "Pengiriman Data Bit Per Bit." },
  { "en": "Apa Itu Transmisi Paralel?", "id": "Pengiriman Beberapa Bit Bersamaan." },
  { "en": "Apa Itu Flow Control?", "id": "Mekanisme Mengatur Laju Pengiriman Data." },
  { "en": "Apa Itu Error Control?", "id": "Mekanisme Deteksi Koreksi Kesalahan." },
  { "en": "Apa Kepanjangan Dari ARQ (Automatic Repeat Request)?", "id": "Automatic Repeat Request." },
  { "en": "Apa Fungsi ARQ (Automatic Repeat Request)?", "id": "Meminta Ulang Data Rusak." },
  { "en": "Apa Itu Stop-and-Wait ARQ?", "id": "Kirim Satu Paket, Tunggu Balasan." },
  { "en": "Apa Itu Go-Back-N ARQ?", "id": "Kirim Ulang Semua Paket." },
  { "en": "Apa Itu Selective Repeat ARQ?", "id": "Hanya Kirim Ulang Paket Rusak." },
  { "en": "Apa Kepanjangan Dari FEC (Forward Error Correction)?", "id": "Forward Error Correction." },
  { "en": "Apa Fungsi FEC (Forward Error Correction)?", "id": "Memperbaiki Error Tanpa Transmisi Ulang." },
  { "en": "Apa Itu Hamming Code?", "id": "Contoh Kode FEC (Forward Error Correction)." },
  { "en": "Apa Itu Telephony?", "id": "Teknologi Komunikasi Suara." },
  { "en": "Apa Itu Sinyal DTMF (Dual-Tone Multi-Frequency)?", "id": "Sinyal Nada Tombol Telepon." },
  { "en": "Apa Itu Dial-Up?", "id": "Koneksi Internet Menggunakan Saluran Telepon." },
  { "en": "Apa Itu Leased Line?", "id": "Saluran Komunikasi Khusus Disewa." },
  { "en": "Apa Itu Dark Fiber?", "id": "Serat Optik Tidak Terpakai (Belum Aktif)." },
  { "en": "Apa Itu Sub-carrier?", "id": "Sinyal Pembawa Tambahan Dalam Modulasi." },
  { "en": "Apa Itu Jaringan Optik Aktif (AON)?", "id": "Jaringan Optik Memerlukan Daya Listrik." },
  { "en": "Apa Beda PON (Passive Optical Network) Dan AON (Active Optical Network)?", "id": "PON Pasif, AON Aktif." },
  { "en": "Apa Kepanjangan Dari FTTX (Fiber to the X)?", "id": "Fiber to the X." },
  { "en": "Apa Maksud X Dalam FTTX (Fiber to the X)?", "id": "Titik Akhir Jaringan Serat Optik." },
  { "en": "Apa Kepanjangan Dari FTTH (Fiber to the Home)?", "id": "Fiber to the Home." },
  { "en": "Apa Itu FTTH (Fiber to the Home)?", "id": "Serat Optik Sampai Ke Rumah." },
  { "en": "Apa Kepanjangan Dari FTTB (Fiber to the Building)?", "id": "Fiber to the Building." },
  { "en": "Apa Itu FTTB (Fiber to the Building)?", "id": "Serat Optik Sampai Ke Gedung." },
  { "en": "Apa Kepanjangan Dari FTTC (Fiber to the Curb)?", "id": "Fiber to the Curb." },
  { "en": "Apa Itu FTTC (Fiber to the Curb)?", "id": "Serat Optik Sampai Tepi Jalan." },
  { "en": "Apa Kepanjangan Dari FTTN (Fiber to the Node)?", "id": "Fiber to the Node." },
  { "en": "Apa Itu FTTN (Fiber to the Node)?", "id": "Serat Optik Sampai Ke Node." },
  { "en": "Apa Itu Sinyal Analog Video?", "id": "Sinyal Kontinu Mewakili Gambar." },
  { "en": "Apa Kepanjangan Dari NTSC?", "id": "National Television System Committee." },
  { "en": "Apa Kepanjangan Dari PAL (Phase Alternating Line)?", "id": "Phase Alternating Line." },
  { "en": "Apa Kepanjangan Dari SECAM (Séquentiel Couleur à Mémoire)?", "id": "Séquentiel Couleur à Mémoire." },
  { "en": "Apa Itu NTSC, PAL, SECAM?", "id": "Standar Penyiaran TV Analog." },
  { "en": "Apa Itu Televisi Digital?", "id": "Penyiaran TV Menggunakan Sinyal Digital." },
  { "en": "Apa Kepanjangan Dari DVB-T (Digital Video Broadcasting-Terrestrial)?", "id": "Digital Video Broadcasting-Terrestrial." },
  { "en": "Apa Itu DVB-T (Digital Video Broadcasting-Terrestrial)?", "id": "Standar TV Digital Terestrial Eropa." },
  { "en": "Apa Kepanjangan Dari ATSC (Advanced Television Systems Committee)?", "id": "Advanced Television Systems Committee." },
  { "en": "Apa Itu ATSC (Advanced Television Systems Committee)?", "id": "Standar TV Digital Amerika Utara." },
  { "en": "Apa Kepanjangan Dari ISDB-T (Integrated Services Digital Broadcasting-Terrestrial)?", "id": "Integrated Services Digital Broadcasting-Terrestrial." },
  { "en": "Apa Itu ISDB-T (Integrated Services Digital Broadcasting-Terrestrial)?", "id": "Standar TV Digital Jepang Brazil." },
  { "en": "Apa Kepanjangan Dari HDTV (High-Definition Television)?", "id": "High-Definition Television." },
  { "en": "Apa Itu HDTV (High-Definition Television)?", "id": "Televisi Resolusi Jauh Lebih Tinggi." },
  { "en": "Apa Kepanjangan Dari SDTV (Standard-Definition Television)?", "id": "Standard-Definition Television." },
  { "en": "Apa Itu SDTV (Standard-Definition Television)?", "id": "Televisi Resolusi Standar." },
  { "en": "Apa Kepanjangan Dari UHDTV (Ultra-High-Definition Television)?", "id": "Ultra-High-Definition Television." },
  { "en": "Apa Itu Resolusi 4K?", "id": "Resolusi Sekitar Empat Ribu Piksel." },
  { "en": "Apa Itu Resolusi 8K?", "id": "Resolusi Sekitar Delapan Ribu Piksel." },
  { "en": "Apa Kepanjangan Dari IPTV (Internet Protocol Television)?", "id": "Internet Protocol Television." },
  { "en": "Apa Itu IPTV (Internet Protocol Television)?", "id": "Layanan Televisi Melalui Jaringan IP." },
  { "en": "Apa Itu Video on Demand (VOD)?", "id": "Layanan Video Berdasarkan Permintaan." },
  { "en": "Apa Kepanjangan Dari STB (Set-Top Box)?", "id": "Set-Top Box." },
  { "en": "Apa Fungsi STB (Set-Top Box)?", "id": "Perangkat Penerima Sinyal TV Digital." },
  { "en": "Apa Itu Siaran Radio AM (Amplitude Modulation)?", "id": "Siaran Radio Menggunakan Modulasi Amplitudo." },
  { "en": "Apa Itu Siaran Radio FM (Frequency Modulation)?", "id": "Siaran Radio Menggunakan Modulasi Frekuensi." },
  { "en": "Apa Kelebihan FM (Frequency Modulation) Dari AM (Amplitude Modulation)?", "id": "Kualitas Suara Lebih Baik, Tahan Noise." },
  { "en": "Apa Kelebihan AM (Amplitude Modulation) Dari FM (Frequency Modulation)?", "id": "Jangkauan Sinyal Lebih Jauh." },
  { "en": "Apa Kepanjangan Dari DAB (Digital Audio Broadcasting)?", "id": "Digital Audio Broadcasting." },
  { "en": "Apa Itu DAB (Digital Audio Broadcasting)?", "id": "Standar Penyiaran Radio Digital." },
  { "en": "Apa Itu Radio Satelit?", "id": "Siaran Radio Melalui Satelit." },
  { "en": "Apa Itu Kodek Audio?", "id": "Perangkat Lunak Kompresi Dekompresi Audio." },
  { "en": "Apa Kepanjangan Dari MP3 (MPEG-1 Audio Layer 3)?", "id": "MPEG-1 Audio Layer 3." },
  { "en": "Apa Itu MP3 (MPEG-1 Audio Layer 3)?", "id": "Format Kompresi Audio Lossy Populer." },
  { "en": "Apa Kepanjangan Dari AAC (Advanced Audio Coding)?", "id": "Advanced Audio Coding." },
  { "en": "Apa Itu AAC (Advanced Audio Coding)?", "id": "Format Kompresi Audio Lossy." },
  { "en": "Apa Kepanjangan Dari FLAC (Free Lossless Audio Codec)?", "id": "Free Lossless Audio Codec." },
  { "en": "Apa Itu FLAC (Free Lossless Audio Codec)?", "id": "Format Kompresi Audio Lossless." },
  { "en": "Apa Itu Kualitas Layanan (QoS)?", "id": "Ukuran Kinerja Layanan Jaringan." },
  { "en": "Apa Kepanjangan Dari QoS (Quality of Service)?", "id": "Quality of Service." },
  { "en": "Mengapa QoS (Quality of Service) Penting?", "id": "Memastikan Kinerja Aplikasi Kritis." },
  { "en": "Sebutkan Parameter QoS (Quality of Service)?", "id": "Bandwidth, Latency, Jitter, Packet Loss." },
  { "en": "Apa Itu Traffic Shaping?", "id": "Mengatur Lalu Lintas Jaringan." },
  { "en": "Apa Itu Prioritas Paket?", "id": "Memberi Prioritas Pada Data Penting." },
  { "en": "Apa Kepanjangan Dari MPLS (Multiprotocol Label Switching)?", "id": "Multiprotocol Label Switching." },
  { "en": "Apa Itu MPLS (Multiprotocol Label Switching)?", "id": "Teknik Routing Menggunakan Label." },
  { "en": "Apa Keuntungan MPLS (Multiprotocol Label Switching)?", "id": "Cepat, Skalabel, Mendukung QoS." },
  { "en": "Apa Itu Label Dalam MPLS?", "id": "Identifier Pendek Untuk Forwarding Paket." },
  { "en": "Apa Kepanjangan Dari LER (Label Edge Router)?", "id": "Label Edge Router." },
  { "en": "Apa Kepanjangan Dari LSR (Label Switching Router)?", "id": "Label Switching Router." },
  { "en": "Apa Kepanjangan Dari LSP (Label Switched Path)?", "id": "Label Switched Path." },
  { "en": "Apa Itu LSP (Label Switched Path)?", "id": "Jalur Paket MPLS Yang Ditetapkan." },
  { "en": "Apa Itu Keamanan Jaringan?", "id": "Melindungi Jaringan Dari Akses Ilegal." },
  { "en": "Apa Itu Malware?", "id": "Perangkat Lunak Berbahaya." },
  { "en": "Apa Itu Virus Komputer?", "id": "Malware Mereplikasi Diri, Merusak Data." },
  { "en": "Apa Itu Worm?", "id": "Malware Menyebar Otomatis Antar Jaringan." },
  { "en": "Apa Itu Trojan?", "id": "Malware Menyamar Sebagai Program Legal." },
  { "en": "Apa Itu Spyware?", "id": "Malware Memata-matai Aktivitas Pengguna." },
  { "en": "Apa Itu Ransomware?", "id": "Malware Mengenkripsi Data Meminta Tebusan." },
  { "en": "Apa Itu Phishing?", "id": "Penipuan Mendapatkan Informasi Sensitif." },
  { "en": "Apa Itu Serangan DDoS (Distributed Denial of Service)?", "id": "Serangan Membanjiri Server Dengan Trafik." },
  { "en": "Apa Kepanjangan Dari DDoS (Distributed Denial of Service)?", "id": "Distributed Denial of Service." },
  { "en": "Apa Kepanjangan Dari DoS (Denial of Service)?", "id": "Denial of Service." },
  { "en": "Apa Beda DoS Dan DDoS?", "id": "DDoS Menggunakan Banyak Sumber Serangan." },
  { "en": "Apa Itu Man-in-the-Middle (MITM) Attack?", "id": "Serangan Pencegatan Komunikasi." },
  { "en": "Apa Kepanjangan Dari IDS (Intrusion Detection System)?", "id": "Intrusion Detection System." },
  { "en": "Apa Fungsi IDS (Intrusion Detection System)?", "id": "Mendeteksi Aktivitas Jaringan Mencurigakan." },
  { "en": "Apa Kepanjangan Dari IPS (Intrusion Prevention System)?", "id": "Intrusion Prevention System." },
  { "en": "Apa Fungsi IPS (Intrusion Prevention System)?", "id": "Mendeteksi Dan Mencegah Intrusi." },
  { "en": "Apa Itu Honeypot?", "id": "Sistem Umpan Menjebak Penyerang." },
  { "en": "Apa Itu Autentikasi?", "id": "Proses Verifikasi Identitas Pengguna." },
  { "en": "Apa Itu Otorisasi?", "id": "Proses Pemberian Hak Akses." },
  { "en": "Apa Itu Akuntabilitas (Accountability)?", "id": "Penelusuran Aktivitas Pengguna." },
  { "en": "Apa Itu CIA Triad?", "id": "Confidentiality, Integrity, Availability." },
  { "en": "Apa Itu Confidentiality (Kerahasiaan)?", "id": "Menjaga Data Dari Akses Tidak." },
  { "en": "Apa Itu Integrity (Integritas)?", "id": "Memastikan Data Akurat Tidak Diubah." },
  { "en": "Apa Itu Availability (Ketersediaan)?", "id": "Memastikan Sistem Layanan Tersedia." },
  { "en": "Apa Kepanjangan Dari LAN (Local Area Network) Nirkabel?", "id": "Wireless Local Area Network (WLAN)." },
  { "en": "Apa Itu Mode Ad Hoc WLAN?", "id": "Perangkat Terhubung Langsung Tanpa AP." },
  { "en": "Apa Itu Mode Infrastruktur WLAN?", "id": "Perangkat Terhubung Melalui Access Point." },
  { "en": "Apa Itu Roaming Wi-Fi?", "id": "Perpindahan Klien Antar Access Point." },
  { "en": "Apa Itu Site Survey (Wi-Fi)?", "id": "Survei Perencanaan Penempatan AP." },
  { "en": "Apa Itu Heatmap Wi-Fi?", "id": "Peta Visual Kekuatan Sinyal Wi-Fi." },
  { "en": "Apa Kepanjangan Dari Zigbee?", "id": "Standar Nirkabel (IEEE 802.15.4)." },
  { "en": "Dimana Zigbee Biasa Digunakan?", "id": "Otomasi Rumah, Jaringan Sensor." },
  { "en": "Apa Kepanjangan Dari Z-Wave?", "id": "Protokol Nirkabel Untuk Otomasi Rumah." },
  { "en": "Apa Itu Thread (Protokol)?", "id": "Protokol Jaringan Mesh Nirkabel IoT." },
  { "en": "Apa Itu Manajemen Jaringan?", "id": "Proses Mengelola Infrastruktur Jaringan." },
  { "en": "Apa Kepanjangan Dari SNMP (Simple Network Management Protocol)?", "id": "Simple Network Management Protocol." },
  { "en": "Apa Fungsi SNMP (Simple Network Management Protocol)?", "id": "Protokol Standar Manajemen Jaringan." },
  { "en": "Apa Kepanjangan Dari MIB (Management Information Base)?", "id": "Management Information Base." },
  { "en": "Apa Itu MIB (Management Information Base)?", "id": "Database Informasi Perangkat Jaringan." },
  { "en": "Apa Itu Packet Sniffer?", "id": "Alat Menganalisis Lalu Lintas Jaringan." },
  { "en": "Apa Itu Wireshark?", "id": "Alat Analisis Protokol Jaringan." },
  { "en": "Apa Kepanjangan Dari NMS (Network Management System)?", "id": "Network Management System." },
  { "en": "Apa Fungsi NMS (Network Management System)?", "id": "Memantau Dan Mengelola Jaringan." },
  { "en": "Apa Kepanjangan Dari SSL (Secure Sockets Layer)?", "id": "Secure Sockets Layer." },
  { "en": "Apa Fungsi SSL (Secure Sockets Layer)?", "id": "Protokol Keamanan Enkripsi Data (Lama)." },
  { "en": "Apa Kepanjangan Dari TLS (Transport Layer Security)?", "id": "Transport Layer Security." },
  { "en": "Apa Fungsi TLS (Transport Layer Security)?", "id": "Protokol Keamanan Pengganti SSL." },
  { "en": "Apa Beda SSL (Secure Sockets Layer) Dan TLS (Transport Layer Security)?", "id": "TLS Versi Baru Lebih Aman." },
  { "en": "Apa Itu Sertifikat Digital?", "id": "Identitas Digital Untuk Verifikasi Website." },
  { "en": "Apa Kepanjangan Dari CA (Certificate Authority)?", "id": "Certificate Authority." },
  { "en": "Apa Fungsi CA (Certificate Authority)?", "id": "Menerbitkan Sertifikat Digital Terpercaya." },
  { "en": "Apa Itu SSL (Secure Sockets Layer) Handshake?", "id": "Proses Negosiasi Koneksi Aman." },
  { "en": "Apa Kepanjangan Dari PPTP (Point-to-Point Tunneling Protocol)?", "id": "Point-to-Point Tunneling Protocol." },
  { "en": "Apa Kepanjangan Dari L2TP (Layer 2 Tunneling Protocol)?", "id": "Layer 2 Tunneling Protocol." },
  { "en": "Apa Itu OpenVPN?", "id": "Protokol VPN Sumber Terbuka (Open-Source)." },
  { "en": "Apa Kepanjangan Dari SSTP (Secure Socket Tunneling Protocol)?", "id": "Secure Socket Tunneling Protocol." },
  { "en": "Apa Kepanjangan Dari IKEv2 (Internet Key Exchange version 2)?", "id": "Internet Key Exchange version 2." },
  { "en": "Apa Itu Patch Panel?", "id": "Panel Terminasi Kabel Jaringan Terstruktur." },
  { "en": "Apa Fungsi Patch Panel?", "id": "Mengatur Kerapian Koneksi Kabel Jaringan." },
  { "en": "Apa Kepanjangan Dari RJ45 (Registered Jack 45)?", "id": "Registered Jack 45." },
  { "en": "Apa Itu Konektor RJ45 (Registered Jack 45)?", "id": "Konektor Standar Kabel Ethernet." },
  { "en": "Apa Itu Kabel Straight-Through?", "id": "Kabel UTP Urutan Pin Sama." },
  { "en": "Kapan Kabel Straight-Through Digunakan?", "id": "Menghubungkan Perangkat Berbeda (PC Switch)." },
  { "en": "Apa Itu Kabel Crossover?", "id": "Kabel UTP Urutan Pin Silang." },
  { "en": "Kapan Kabel Crossover Digunakan?", "id": "Menghubungkan Perangkat Sejenis (PC PC)." },
  { "en": "Apa Itu Kabel Rollover?", "id": "Kabel UTP Urutan Pin Terbalik." },
  { "en": "Apa Itu Standar T568A?", "id": "Standar Urutan Warna Kabel UTP." },
  { "en": "Apa Itu Standar T568B?", "id": "Standar Urutan Warna Kabel UTP (Umum)." },
  { "en": "Apa Itu Server Rack?", "id": "Rangka Logam Penyimpanan Perangkat Jaringan." },
  { "en": "Apa Satuan Ukuran Server Rack?", "id": "Rack Unit (U)." },
  { "en": "Apa Kepanjangan Dari PDU (Power Distribution Unit)?", "id": "Power Distribution Unit." },
  { "en": "Apa Fungsi PDU (Power Distribution Unit)?", "id": "Distribusi Daya Listrik Di Rak." },
  { "en": "Apa Kepanjangan Dari UPS (Uninterruptible Power Supply)?", "id": "Uninterruptible Power Supply." },
  { "en": "Apa Fungsi UPS (Uninterruptible Power Supply)?", "id": "Menyediakan Daya Cadangan Listrik Mati." },
  { "en": "Apa Itu Edge Computing?", "id": "Pemrosesan Data Dekat Sumber Data." },
  { "en": "Apa Keuntungan Edge Computing?", "id": "Latensi Rendah, Mengurangi Beban Jaringan." },
  { "en": "Apa Kepanjangan Dari 6G?", "id": "Generasi Keenam Jaringan Seluler." },
  { "en": "Apa Visi Jaringan 6G?", "id": "Kecepatan Lebih Tinggi, Konektivitas Cerdas." },
  { "en": "Apa Itu Hashing?", "id": "Proses Mengubah Data Menjadi Nilai Unik." },
  { "en": "Apa Fungsi Hashing?", "id": "Memverifikasi Integritas Data (Contoh: Password)." },
  { "en": "Apa Kepanjangan Dari MD5 (Message Digest 5)?", "id": "Message Digest 5." },
  { "en": "Apa Kepanjangan Dari SHA (Secure Hash Algorithm)?", "id": "Secure Hash Algorithm." },
  { "en": "Apa Beda Hashing Dan Enkripsi?", "id": "Hashing Satu Arah, Enkripsi Dua Arah." },
  { "en": "Apa Itu Salt Dalam Kriptografi?", "id": "Data Acak Ditambahkan Sebelum Hashing." },
  { "en": "Apa Itu WebSocket?", "id": "Protokol Komunikasi Dua Arah Real-Time." },
  { "en": "Apa Fungsi WebSocket?", "id": "Komunikasi Interaktif Berkelanjutan (Chat, Game)." },
  { "en": "Apa Kepanjangan Dari HTTP/2?", "id": "Hypertext Transfer Protocol Version 2." },
  { "en": "Apa Keuntungan HTTP/2?", "id": "Lebih Cepat Dari HTTP/1.1." },
  { "en": "Apa Kepanjangan Dari QUIC (Quick UDP Internet Connections)?", "id": "Quick UDP Internet Connections." },
  { "en": "Apa Fungsi QUIC (Quick UDP Internet Connections)?", "id": "Protokol Transport Baru (Basis HTTP/3)." },
  { "en": "Apa Itu Telepon IP (IP Phone)?", "id": "Telepon Yang Menggunakan Jaringan IP." },
  { "en": "Apa Itu Softphone?", "id": "Aplikasi Telepon Berbasis Perangkat Lunak." },
  { "en": "Apa Itu Ekstensi Telepon?", "id": "Nomor Pendek Internal Sistem PBX." },
  { "en": "Apa Kepanjangan Dari IVR (Interactive Voice Response)?", "id": "Interactive Voice Response." },
  { "en": "Apa Fungsi IVR (Interactive Voice Response)?", "id": "Sistem Jawaban Suara Otomatis." },
  { "en": "Apa Kepanjangan Dari SIP (Session Initiation Protocol)?", "id": "Session Initiation Protocol." },
  { "en": "Apa Fungsi SIP (Session Initiation Protocol)?", "id": "Protokol Mengatur Sesi Komunikasi (VoIP)." },
  { "en": "Apa Itu SIP (Session Initiation Protocol) Trunking?", "id": "Menghubungkan PBX Ke Jaringan Telepon IP." },
  { "en": "Apa Kepanjangan Dari RTP (Real-time Transport Protocol)?", "id": "Real-time Transport Protocol." },
  { "en": "Apa Fungsi RTP (Real-time Transport Protocol)?", "id": "Mengirimkan Data Audio Video (Streaming)." },
  { "en": "Apa Kepanjangan Dari RTCP (Real-time Transport Control Protocol)?", "id": "Real-time Transport Control Protocol." },
  { "en": "Apa Fungsi RTCP (Real-time Transport Control Protocol)?", "id": "Memberikan Umpan Balik Kualitas RTP." },
  { "en": "Apa Itu Jaringan Konvergen?", "id": "Satu Jaringan Untuk Data, Suara, Video." },
  { "en": "Apa Itu Uptime?", "id": "Waktu Sistem Beroperasi Normal." },
  { "en": "Apa Itu Downtime?", "id": "Waktu Sistem Tidak Beroperasi." },
  { "en": "Apa Kepanjangan Dari SLA (Service Level Agreement)?", "id": "Service Level Agreement." },
  { "en": "Apa Fungsi SLA (Service Level Agreement)?", "id": "Kontrak Jaminan Kualitas Layanan." },
  { "en": "Apa Itu Regulasi Telekomunikasi?", "id": "Aturan Hukum Industri Telekomunikasi." },
  { "en": "Apa Itu Badan Regulasi Telekomunikasi?", "id": "Lembaga Pemerintah Pengatur Telekomunikasi." },
  { "en": "Apa Itu Spektrum Tidak Berlisensi?", "id": "Frekuensi Bebas Digunakan (Dengan Aturan)." },
  { "en": "Contoh Spektrum Tidak Berlisensi?", "id": "Wi-Fi, Bluetooth." },
  { "en": "Apa Itu Spektrum Berlisensi?", "id": "Frekuensi Yang Memerlukan Izin." },
  { "en": "Apa Kepanjangan Dari USO (Universal Service Obligation)?", "id": "Universal Service Obligation." },
  { "en": "Apa Itu Interkoneksi?", "id": "Koneksi Antar Jaringan Operator Berbeda." },
  { "en": "Apa Kepanjangan Dari MVNO (Mobile Virtual Network Operator)?", "id": "Mobile Virtual Network Operator." },
  { "en": "Apa Itu MVNO (Mobile Virtual Network Operator)?", "id": "Operator Seluler Tanpa Infrastruktur Jaringan." },
  { "en": "Apa Itu Network Peering?", "id": "Pertukaran Trafik Langsung Antar Jaringan." },
  { "en": "Apa Itu Transit (Internet)?", "id": "Layanan Akses Internet Lewat ISP Lain." },
  { "en": "Apa Kepanjangan Dari AS (Autonomous System)?", "id": "Autonomous System." },
  { "en": "Apa Itu AS (Autonomous System)?", "id": "Kumpulan Jaringan IP Satu Kebijakan." },
  { "en": "Apa Kepanjangan Dari ASN (Autonomous System Number)?", "id": "Autonomous System Number." },
  { "en": "Apa Kepanjangan Dari IX (Internet Exchange)?", "id": "Internet Exchange." },
  { "en": "Apa Fungsi IX (Internet Exchange)?", "id": "Titik Pertukaran Trafik Antar ISP." },
  { "en": "Apa Kepanjangan Dari CDN (Content Delivery Network)?", "id": "Content Delivery Network." },
  { "en": "Apa Fungsi CDN (Content Delivery Network)?", "id": "Menyimpan Cache Konten Dekat Pengguna." },
  { "en": "Apa Keuntungan CDN (Content Delivery Network)?", "id": "Mempercepat Pemuatan Konten Website." },
  { "en": "Apa Itu Geolocation?", "id": "Identifikasi Lokasi Geografis Perangkat." },
  { "en": "Apa Kepanjangan Dari API (Application Programming Interface)?", "id": "Application Programming Interface." },
  { "en": "Apa Fungsi API (Application Programming Interface)?", "id": "Antarmuka Penghubung Antar Aplikasi." },
  { "en": "Apa Kepanjangan Dari REST (Representational State Transfer) API?", "id": "Representational State Transfer API." },
  { "en": "Apa Kepanjangan Dari SOAP (Simple Object Access Protocol)?", "id": "Simple Object Access Protocol." },
  { "en": "Apa Kepanjangan Dari JSON (JavaScript Object Notation)?", "id": "JavaScript Object Notation." },
  { "en": "Apa Kepanjangan Dari XML (Extensible Markup Language)?", "id": "Extensible Markup Language." },
  { "en": "Apa Itu Firmware?", "id": "Perangkat Lunak Tertanam Di Perangkat." },
  { "en": "Apa Itu Update Firmware?", "id": "Memperbarui Perangkat Lunak Perangkat Keras." },
  { "en": "Apa Itu Debugging?", "id": "Proses Mencari Memperbaiki Bug." },
  { "en": "Apa Itu Troubleshooting?", "id": "Proses Menganalisis Memecahkan Masalah." },
  { "en": "Apa Kepanjangan Dari RCA (Root Cause Analysis)?", "id": "Root Cause Analysis." },
  { "en": "Apa Itu RCA (Root Cause Analysis)?", "id": "Analisis Akar Penyebab Masalah." },
  { "en": "Apa Itu Post-Mortem (Analisis)?", "id": "Analisis Insiden Setelah Terjadi." },
  { "en": "Apa Kepanjangan Dari SLA (Service Level Agreement) Uptime?", "id": "Jaminan Waktu Operasi Layanan." },
  { "en": "Apa Itu Mean Time To Repair (MTTR)?", "id": "Rata-Rata Waktu Perbaikan Kerusakan." },
  { "en": "Apa Kepanjangan Dari MTTR (Mean Time To Repair)?", "id": "Mean Time To Repair." },
  { "en": "Apa Itu Mean Time Between Failures (MTBF)?", "id": "Rata-Rata Waktu Antar Kerusakan." },
  { "en": "Apa Kepanjangan Dari MTBF (Mean Time Between Failures)?", "id": "Mean Time Between Failures." },
  { "en": "Apa Itu High Availability (HA)?", "id": "Ketersediaan Sistem Yang Sangat Tinggi." },
  { "en": "Apa Tujuan High Availability (HA)?", "id": "Mengurangi Downtime Seminimal Mungkin." },
  { "en": "Apa Itu Disaster Recovery (DR)?", "id": "Rencana Pemulihan Pasca Bencana." },
  { "en": "Apa Kepanjangan Dari BCP (Business Continuity Plan)?", "id": "Business Continuity Plan." },
  { "en": "Apa Itu BCP (Business Continuity Plan)?", "id": "Rencana Keberlangsungan Bisnis." },
  { "en": "Apa Itu Hot Site (DR)?", "id": "Situs Pemulihan Siap Pakai." },
  { "en": "Apa Itu Cold Site (DR)?", "id": "Situs Pemulihan Kosong (Fasilitas Dasar)." },
  { "en": "Apa Itu Warm Site (DR)?", "id": "Situs Pemulihan Setengah Siap." },
  { "en": "Apa Kepanjangan Dari RPO (Recovery Point Objective)?", "id": "Recovery Point Objective." },
  { "en": "Apa Itu RPO (Recovery Point Objective)?", "id": "Batas Toleransi Kehilangan Data Maksimal." },
  { "en": "Apa Kepanjangan Dari RTO (Recovery Time Objective)?", "id": "Recovery Time Objective." },
  { "en": "Apa Itu RTO (Recovery Time Objective)?", "id": "Batas Waktu Pemulihan Layanan Maksimal." },
  { "en": "Apa Itu Backup Data?", "id": "Proses Penyalinan Data Cadangan." },
  { "en": "Apa Itu Full Backup?", "id": "Menyalin Semua Data." },
  { "en": "Apa Itu Incremental Backup?", "id": "Menyalin Data Yang Berubah (Sejak Terakhir)." },
  { "en": "Apa Itu Differential Backup?", "id": "Menyalin Data Berubah (Sejak Full)." },
  { "en": "Apa Itu Restore Data?", "id": "Proses Mengembalikan Data Dari Backup." },
  { "en": "Apa Itu Snapshot?", "id": "Gambaran Sistem Pada Waktu Tertentu." },
  { "en": "Apa Itu Standar Kategori Kabel UTP?", "id": "Menentukan Kinerja Kabel (Cat 5e, 6)." },
  { "en": "Apa Itu Kabel Cat 5e?", "id": "Kabel UTP Mendukung Gigabit Ethernet." },
  { "en": "Apa Itu Kabel Cat 6?", "id": "Kabel UTP Kinerja Lebih Baik." },
  { "en": "Apa Itu Kabel Cat 6a?", "id": "Kabel UTP Mendukung 10 Gigabit Ethernet." },
  { "en": "Apa Itu Kabel Cat 7?", "id": "Kabel UTP Dengan Pelindung (Shielded)." },
  { "en": "Apa Kepanjangan Dari PoE (Power over Ethernet)?", "id": "Power over Ethernet." },
  { "en": "Apa Fungsi PoE (Power over Ethernet)?", "id": "Mengirimkan Listrik Melalui Kabel Ethernet." },
  { "en": "Perangkat Apa Yang Menggunakan PoE (Power over Ethernet)?", "id": "IP Camera, Access Point, IP Phone." },
  { "en": "Apa Itu PoE (Power over Ethernet) Injector?", "id": "Menambahkan Daya Ke Kabel Ethernet." },
  { "en": "Apa Itu PoE (Power over Ethernet) Splitter?", "id": "Memisahkan Data Dan Daya Listrik." },
  { "en": "Apa Itu PoE (Power over Ethernet) Switch?", "id": "Switch Yang Menyediakan Fitur PoE." },
  { "en": "Apa Itu Telepresence?", "id": "Teknologi Video Konferensi Sangat Realistis." },
  { "en": "Apa Itu Unified Communications (UC)?", "id": "Integrasi Berbagai Alat Komunikasi." },
  { "en": "Sebutkan Contoh Komponen UC (Unified Communications)?", "id": "VoIP, Email, Chat, Video Konferensi." },
  { "en": "Apa Itu Contact Center?", "id": "Pusat Pengelolaan Interaksi Pelanggan." },
  { "en": "Apa Beda Call Center Dan Contact Center?", "id": "Contact Center Mencakup Banyak Saluran." },
  { "en": "Apa Kepanjangan Dari CTI (Computer Telephony Integration)?", "id": "Computer Telephony Integration." },
  { "en": "Apa Fungsi CTI (Computer Telephony Integration)?", "id": "Integrasi Komputer Dan Sistem Telepon." },
  { "en": "Apa Kepanjangan Dari ACD (Automatic Call Distributor)?", "id": "Automatic Call Distributor." },
  { "en": "Apa Fungsi ACD (Automatic Call Distributor)?", "id": "Mendistribusikan Panggilan Masuk Otomatis." },
  { "en": "Apa Itu Network Diagram?", "id": "Representasi Visual Topologi Jaringan." },
  { "en": "Apa Itu Network Baseline?", "id": "Ukuran Kinerja Jaringan Normal." },
  { "en": "Mengapa Network Baseline Penting?", "id": "Acuan Deteksi Masalah Kinerja." },
  { "en": "Apa Itu Bottleneck (Jaringan)?", "id": "Titik Kepadatan Yang Memperlambat Jaringan." },
  { "en": "Apa Itu Monitoring Jaringan?", "id": "Pemantauan Kinerja Jaringan Berkelanjutan." },
  { "en": "Apa Itu Log Jaringan?", "id": "Catatan Aktivitas Peristiwa Jaringan." },
  { "en": "Apa Fungsi Log Jaringan?", "id": "Audit, Troubleshooting, Keamanan." },
  { "en": "Apa Itu Syslog?", "id": "Standar Protokol Pengiriman Pesan Log." },
  { "en": "Apa Kepanjangan Dari NTP (Network Time Protocol)?", "id": "Network Time Protocol." },
  { "en": "Apa Fungsi NTP (Network Time Protocol)?", "id": "Sinkronisasi Waktu Antar Perangkat Jaringan." },
  { "en": "Mengapa Sinkronisasi Waktu Penting?", "id": "Korelasi Log, Keamanan, Transaksi." },
  { "en": "Apa Itu Beacon Frame (Wi-Fi)?", "id": "Sinyal Penanda Jaringan Wi-Fi." },
  { "en": "Apa Fungsi Beacon Frame?", "id": "Mengumumkan Keberadaan Jaringan (SSID)." },
  { "en": "Apa Itu Channel (Wi-Fi)?", "id": "Pita Frekuensi Sempit Jaringan Wi-Fi." },
  { "en": "Mengapa Terjadi Interferensi Channel (Wi-Fi)?", "id": "Terlalu Banyak Jaringan Channel Sama." },
  { "en": "Apa Itu Channel Bonding (Wi-Fi)?", "id": "Menggabungkan Dua Channel (Bandwidth Besar)." },
  { "en": "Apa Itu Band Steering?", "id": "Mengarahkan Klien Ke Frekuensi Optimal." },
  { "en": "Frekuensi Apa Yang Digunakan Wi-Fi?", "id": "2.4 GigaHertz (GHz) Dan 5 GigaHertz (GHz)." },
  { "en": "Apa Kelebihan Frekuensi 2.4 GHz?", "id": "Jangkauan Lebih Luas, Tembus Hambatan." },
  { "en": "Apa Kekurangan Frekuensi 2.4 GHz?", "id": "Lebih Padat, Rentan Interferensi." },
  { "en": "Apa Kelebihan Frekuensi 5 GHz?", "id": "Kecepatan Lebih Tinggi, Kurang Padat." },
  { "en": "Apa Kekurangan Frekuensi 5 GHz?", "id": "Jangkauan Pendek, Sulit Tembus Hambatan." },
  { "en": "Apa Kepanjangan Dari Wi-Fi 6?", "id": "Standar IEEE 802.11ax." },
  { "en": "Apa Kelebihan Wi-Fi 6?", "id": "Efisien Di Area Padat." },
  { "en": "Apa Kepanjangan Dari WPA3 (Wi-Fi Protected Access 3)?", "id": "Wi-Fi Protected Access 3." },
  { "en": "Apa Itu WPA3 (Wi-Fi Protected Access 3)?", "id": "Standar Keamanan Wi-Fi Terbaru." },
  { "en": "Apa Itu Evil Twin (Wi-Fi)?", "id": "Access Point Palsu Untuk Phishing." },
  { "en": "Apa Itu Deauthentication Attack (Wi-Fi)?", "id": "Serangan Memutuskan Klien Dari Jaringan." },
  { "en": "Apa Itu Wardriving?", "id": "Mencari Jaringan Wi-Fi Rentan." },
  { "en": "Apa Itu MAC (Media Access Control) Filtering?", "id": "Membatasi Akses Jaringan Berbasis MAC." },
  { "en": "Apakah MAC (Media Access Control) Filtering Aman?", "id": "Tidak, MAC Address Mudah Ditiru." },
  { "en": "Apa Itu VLAN (Virtual LAN)?", "id": "Membagi Jaringan Fisik Logis." },
  { "en": "Apa Kepanjangan Dari VLAN (Virtual Local Area Network)?", "id": "Virtual Local Area Network." },
  { "en": "Apa Keuntungan VLAN (Virtual Local Area Network)?", "id": "Keamanan, Efisiensi, Fleksibilitas." },
  { "en": "Apa Itu Trunk Port (VLAN)?", "id": "Port Switch Membawa Trafik VLAN." },
  { "en": "Apa Itu Access Port (VLAN)?", "id": "Port Switch Untuk Perangkat Akhir." },
  { "en": "Apa Itu VLAN Tagging (IEEE 802.1Q)?", "id": "Proses Menandai Frame Data VLAN." },
  { "en": "Apa Kepanjangan Dari VTP (VLAN Trunking Protocol)?", "id": "VLAN Trunking Protocol." },
  { "en": "Apa Itu Inter-VLAN Routing?", "id": "Routing Antar Jaringan VLAN Berbeda." },
  { "en": "Bagaimana Cara Inter-VLAN Routing?", "id": "Menggunakan Router Atau Switch Layer 3." },
  { "en": "Apa Itu Switch Layer 2?", "id": "Switch Bekerja Pada Data Link Layer." },
  { "en": "Apa Itu Switch Layer 3?", "id": "Switch Memiliki Kemampuan Routing." },
  { "en": "Apa Kepanjangan Dari STP (Spanning Tree Protocol)?", "id": "Spanning Tree Protocol." },
  { "en": "Apa Fungsi STP (Spanning Tree Protocol)?", "id": "Mencegah Looping Di Jaringan Switch." },
  { "en": "Apa Itu Network Loop?", "id": "Koneksi Redundan Yang Menyebabkan Badai." },
  { "en": "Apa Itu Broadcast Storm?", "id": "Lalu Lintas Broadcast Berlebihan." },
  { "en": "Apa Kepanjangan Dari RSTP (Rapid Spanning Tree Protocol)?", "id": "Rapid Spanning Tree Protocol." },
  { "en": "Apa Kelebihan RSTP (Rapid Spanning Tree Protocol)?", "id": "Lebih Cepat Dari STP." },
  { "en": "Apa Kepanjangan Dari PoP (Point of Presence)?", "id": "Point of Presence." },
  { "en": "Apa Itu PoP (Point of Presence)?", "id": "Titik Akses Jaringan ISP." },
  { "en": "Apa Itu Demarcation Point (Demarc)?", "id": "Titik Batas Tanggung Jawab Provider." },
  { "en": "Apa Itu Smart Home?", "id": "Rumah Dengan Perangkat Terhubung Otomatis." },
  { "en": "Apa Itu Industrial IoT (IIoT)?", "id": "IoT Untuk Aplikasi Industri." },
  { "en": "Apa Itu Smart City?", "id": "Kota Menggunakan Teknologi Mengelola Aset." },
  { "en": "Apa Itu Wearable Technology?", "id": "Teknologi Yang Dapat Dikenakan." },
  { "en": "Sebutkan Contoh Wearable Technology?", "id": "Smartwatch, Fitness Tracker." },
  { "en": "Apa Itu Ethernet Frame?", "id": "Format Paket Data Pada Jaringan Ethernet." },
  { "en": "Apa Itu Preamble (Frame Ethernet)?", "id": "Bit Sinkronisasi Awal Frame." },
  { "en": "Apa Itu Alamat MAC (Media Access Control) Tujuan?", "id": "Alamat Fisik Penerima Frame." },
  { "en": "Apa Itu Alamat MAC (Media Access Control) Sumber?", "id": "Alamat Fisik Pengirim Frame." },
  { "en": "Apa Itu EtherType?", "id": "Menandai Protokol Lapis Atas (IP)." },
  { "en": "Apa Itu Payload (Data)?", "id": "Data Sebenarnya Yang Dibawa." },
  { "en": "Apa Itu Frame Check Sequence (FCS)?", "id": "Kode Deteksi Error Frame." },
  { "en": "Apa Kepanjangan Dari CSMA/CD (Carrier Sense Multiple Access with Collision Detection)?", "id": "Carrier Sense Multiple Access Collision Detection." },
  { "en": "Apa Fungsi CSMA/CD (Carrier Sense Multiple Access with Collision Detection)?", "id": "Metode Akses Ethernet (Kabel)." },
  { "en": "Apa Itu Collision Domain?", "id": "Area Jaringan Tempat Tabrakan Terjadi." },
  { "en": "Bagaimana Switch Mengurangi Collision Domain?", "id": "Setiap Port Adalah Domain Terpisah." },
  { "en": "Apa Itu Broadcast Domain?", "id": "Area Penyebaran Sinyal Broadcast." },
  { "en": "Bagaimana Router Membatasi Broadcast Domain?", "id": "Router Tidak Meneruskan Sinyal Broadcast." },
  { "en": "Apa Kepanjangan Dari CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance)?", "id": "Carrier Sense Multiple Access Collision Avoidance." },
  { "en": "Dimana CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance) Digunakan?", "id": "Jaringan Nirkabel (Wi-Fi)." },
  { "en": "Apa Beda CSMA/CD Dan CSMA/CA?", "id": "CD Deteksi Tabrakan, CA Pencegahan." },
  { "en": "Apa Itu Hidden Node Problem?", "id": "Masalah Node Tersembunyi Di Nirkabel." },
  { "en": "Apa Kepanjangan Dari RTS (Request to Send)?", "id": "Request to Send." },
  { "en": "Apa Kepanjangan Dari CTS (Clear to Send)?", "id": "Clear to Send." },
  { "en": "Apa Fungsi RTS/CTS (Request to Send/Clear to Send)?", "id": "Mengatasi Hidden Node Problem." },
  { "en": "Apa Itu Paket IP (Internet Protocol)?", "id": "Unit Data Lapis Jaringan." },
  { "en": "Apa Itu Header IP (Internet Protocol)?", "id": "Informasi Alamat Routing Paket." },
  { "en": "Apa Itu IP (Internet Protocol) Header Version?", "id": "Menentukan Versi IP (4 Atau 6)." },
  { "en": "Apa Itu IP (Internet Protocol) Header Source Address?", "id": "Alamat IP Pengirim Paket." },
  { "en": "Apa Itu IP (Internet Protocol) Header Destination Address?", "id": "Alamat IP Penerima Paket." },
  { "en": "Apa Kepanjangan Dari TTL (Time to Live)?", "id": "Time to Live." },
  { "en": "Apa Fungsi TTL (Time to Live) Di IP Header?", "id": "Membatasi Usia Paket, Mencegah Loop." },
  { "en": "Apa Itu Fragmentasi IP (Internet Protocol)?", "id": "Memecah Paket Besar Menjadi Kecil." },
  { "en": "Apa Kepanjangan Dari MTU (Maximum Transmission Unit)?", "id": "Maximum Transmission Unit." },
  { "en": "Apa Itu MTU (Maximum Transmission Unit)?", "id": "Ukuran Paket Maksimal Yang Diizinkan." },
  { "en": "Apa Itu Segmen TCP (Transmission Control Protocol)?", "id": "Unit Data Lapis Transport (TCP)." },
  { "en": "Apa Itu Datagram UDP (User Datagram Protocol)?", "id": "Unit Data Lapis Transport (UDP)." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) Header?", "id": "Informasi Kontrol Koneksi TCP." },
  { "en": "Apa Itu Source Port?", "id": "Nomor Port Aplikasi Pengirim." },
  { "en": "Apa Itu Destination Port?", "id": "Nomor Port Aplikasi Penerima." },
  { "en": "Apa Itu Sequence Number (TCP)?", "id": "Nomor Urut Data Yang Dikirim." },
  { "en": "Apa Itu Acknowledgment Number (TCP)?", "id": "Nomor Urut Data Diterima (Balasan)." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) Window Size?", "id": "Jumlah Data Dapat Diterima." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) Three-Way Handshake?", "id": "Proses Membuka Koneksi TCP." },
  { "en": "Sebutkan Langkah Three-Way Handshake?", "id": "SYN, SYN-ACK, ACK." },
  { "en": "Apa Itu Flag SYN (Synchronize)?", "id": "Memulai Permintaan Koneksi." },
  { "en": "Apa Itu Flag ACK (Acknowledge)?", "id": "Konfirmasi Penerimaan Data." },
  { "en": "Apa Itu Flag FIN (Finish)?", "id": "Mengakhiri Koneksi." },
  { "en": "Apa Itu Flag RST (Reset)?", "id": "Meriset Koneksi (Error)." },
  { "en": "Apa Itu UDP (User Datagram Protocol) Header?", "id": "Informasi Header Sangat Sederhana." },
  { "en": "Apa Keuntungan UDP (User Datagram Protocol)?", "id": "Cepat, Overhead Rendah." },
  { "en": "Kapan UDP (User Datagram Protocol) Digunakan?", "id": "Streaming, Game Online, VoIP." },
  { "en": "Apa Itu Port Scanning?", "id": "Aktivitas Memindai Port Terbuka." },
  { "en": "Apa Itu Well-Known Ports?", "id": "Port Standar (0 Hingga 1023)." },
  { "en": "Apa Itu Registered Ports?", "id": "Port Terdaftar (1024 Hingga 49151)." },
  { "en": "Apa Itu Dynamic/Private Ports?", "id": "Port Dinamis (49152 Hingga 65535)." },
  { "en": "Apa Kepanjangan Dari SSH (Secure Shell)?", "id": "Secure Shell." },
  { "en": "Apa Fungsi SSH (Secure Shell)?", "id": "Akses Jarak Jauh Aman (Enkripsi)." },
  { "en": "Port Berapa SSH (Secure Shell) Gunakan?", "id": "Port 22." },
  { "en": "Apa Itu Telnet?", "id": "Akses Jarak Jauh (Tidak Aman)." },
  { "en": "Port Berapa Telnet Gunakan?", "id": "Port 23." },
  { "en": "Mengapa SSH (Secure Shell) Lebih Baik Dari Telnet?", "id": "SSH Aman Karena Menggunakan Enkripsi." },
  { "en": "Apa Kepanjangan Dari SFTP (SSH File Transfer Protocol)?", "id": "SSH File Transfer Protocol." },
  { "en": "Apa Fungsi SFTP (SSH File Transfer Protocol)?", "id": "Transfer File Aman Melalui SSH." },
  { "en": "Apa Kepanjangan Dari FTPS (FTP Secure)?", "id": "FTP Secure." },
  { "en": "Apa Fungsi FTPS (FTP Secure)?", "id": "FTP Dengan Keamanan SSL/TLS." },
  { "en": "Apa Kepanjangan Dari TFTP (Trivial File Transfer Protocol)?", "id": "Trivial File Transfer Protocol." },
  { "en": "Apa Itu TFTP (Trivial File Transfer Protocol)?", "id": "Protokol Transfer File Sangat Sederhana." },
  { "en": "Apa Kepanjangan Dari NTP (Network Time Protocol) Server?", "id": "Server Penyedia Waktu Akurat." },
  { "en": "Apa Kepanjangan Dari SNMP (Simple Network Management Protocol) Trap?", "id": "Notifikasi Asinkron Dari Agen SNMP." },
  { "en": "Apa Kepanjangan Dari SNMP (Simple Network Management Protocol) Get?", "id": "Permintaan Data Dari Manajer SNMP." },
  { "en": "Apa Kepanjangan Dari SNMP (Simple Network Management Protocol) Set?", "id": "Perintah Mengubah Konfigurasi." },
  { "en": "Apa Itu NetFlow?", "id": "Protokol Cisco Monitoring Trafik IP." },
  { "en": "Apa Itu JFlow?", "id": "Protokol Juniper Monitoring Trafik IP." },
  { "en": "Apa Itu sFlow?", "id": "Standar Monitoring Trafik Jaringan." },
  { "en": "Apa Itu Telemetri Jaringan?", "id": "Pengumpulan Data Kinerja Jaringan." },
  { "en": "Apa Itu Service Provider?", "id": "Penyedia Layanan Telekomunikasi." },
  { "en": "Apa Itu Incumbent Carrier?", "id": "Operator Telekomunikasi Dominan (Lama)." },
  { "en": "Apa Itu Last Mile?", "id": "Segmen Jaringan Terakhir Ke Pelanggan." },
  { "en": "Apa Tantangan Last Mile?", "id": "Biaya Pembangunan Infrastruktur Mahal." },
  { "en": "Apa Kepanjangan Dari WLL (Wireless Local Loop)?", "id": "Wireless Local Loop." },
  { "en": "Apa Itu WLL (Wireless Local Loop)?", "id": "Teknologi Nirkabel Untuk Last Mile." },
  { "en": "Apa Itu Microwave Terrestrial?", "id": "Komunikasi Microwave Antar Menara Bumi." },
  { "en": "Apa Syarat Microwave Terrestrial?", "id": "Harus Line of Sight (LOS)." },
  { "en": "Apa Kepanjangan Dari LOS (Line of Sight)?", "id": "Line of Sight." },
  { "en": "Apa Itu Fresnel Zone?", "id": "Area Elips Sekitar Sinyal LOS." },
  { "en": "Mengapa Fresnel Zone Harus Bebas?", "id": "Menghindari Pantulan Sinyal Negatif." },
  { "en": "Apa Itu Fading Hujan (Rain Fade)?", "id": "Pelemahan Sinyal Microwave Akibat Hujan." },
  { "en": "Frekuensi Apa Terdampak Fading Hujan?", "id": "Frekuensi Sangat Tinggi (Ku, Ka)." },
  { "en": "Apa Itu Orbit HEO (Highly Elliptical Orbit)?", "id": "Highly Elliptical Orbit." },
  { "en": "Apa Ciri Orbit HEO (Highly Elliptical Orbit)?", "id": "Orbit Sangat Lonjong (Elips)." },
  { "en": "Apa Itu Orbit Tundra?", "id": "Jenis Orbit HEO Sinkron." },
  { "en": "Apa Itu Orbit Molniya?", "id": "Jenis Orbit HEO Untuk Rusia." },
  { "en": "Apa Itu CubeSat?", "id": "Satelit Miniatur Berbentuk Kubus." },
  { "en": "Apa Itu Konstelasi Satelit?", "id": "Kelompok Satelit Bekerja Bersama." },
  { "en": "Sebutkan Contoh Konstelasi LEO (Low Earth Orbit)?", "id": "Starlink, Iridium, OneWeb." },
  { "en": "Apa Itu Iridium?", "id": "Konstelasi Satelit LEO Untuk Telepon." },
  { "en": "Apa Itu Starlink?", "id": "Konstelasi Satelit LEO Untuk Internet." },
  { "en": "Apa Itu Optical Ground Wire (OPGW)?", "id": "Kabel Ground Listrik Dengan Optik." },
  { "en": "Dimana OPGW (Optical Ground Wire) Digunakan?", "id": "Jalur Transmisi Listrik Tegangan Tinggi." },
  { "en": "Apa Kepanjangan Dari BPL (Broadband over Power Lines)?", "id": "Broadband over Power Lines." },
  { "en": "Apa Itu BPL (Broadband over Power Lines)?", "id": "Internet Melalui Jaringan Listrik." },
  { "en": "Apa Itu Link Budget?", "id": "Perhitungan Total Penguatan Kehilangan Sinyal." },
  { "en": "Apa Itu EIRP (Effective Isotropic Radiated Power)?", "id": "Daya Pancar Efektif Antena." },
  { "en": "Apa Kepanjangan Dari G/T (G/T Ratio)?", "id": "Ukuran Kinerja Penerima Stasiun Bumi." },
  { "en": "Apa Itu Kebisingan Termal (Thermal Noise)?", "id": "Noise Akibat Gerakan Acak Elektron." },
  { "en": "Apa Itu Angka Kebisingan (Noise Figure)?", "id": "Ukuran Degradasi SNR Akibat Komponen." },
  { "en": "Apa Itu Temperatur Noise?", "id": "Representasi Noise Dalam Suhu Kelvin." },
  { "en": "Apa Itu Network Address?", "id": "Alamat Identifikasi Jaringan (Bukan Host)." },
  { "en": "Apa Itu Broadcast Address?", "id": "Alamat Mengirim Ke Semua Host." },
  { "en": "Apa Itu Host ID?", "id": "Bagian Alamat IP Identifikasi Host." },
  { "en": "Apa Itu Network ID?", "id": "Bagian Alamat IP Identifikasi Jaringan." },
  { "en": "Apa Itu Alamat Unicast?", "id": "Alamat Untuk Satu Penerima Spesifik." },
  { "en": "Apa Itu Alamat Multicast?", "id": "Alamat Untuk Grup Penerima Tertentu." },
  { "en": "Apa Itu Alamat Broadcast?", "id": "Alamat Untuk Semua Penerima Jaringan." },
  { "en": "Apa Itu Alamat Anycast?", "id": "Alamat Untuk Penerima Terdekat." },
  { "en": "Apa Kepanjangan Dari CIDR (Classless Inter-Domain Routing)?", "id": "Classless Inter-Domain Routing." },
  { "en": "Apa Fungsi CIDR (Classless Inter-Domain Routing)?", "id": "Metode Alokasi IP (Notasi Slash)." },
  { "en": "Apa Itu Notasi Slash (Contoh: /24)?", "id": "Menunjukkan Jumlah Bit Subnet Mask." },
  { "en": "Apa Itu Supernetting?", "id": "Menggabungkan Beberapa Jaringan Menjadi Satu." },
  { "en": "Apa Itu Alamat IP Loopback?", "id": "Alamat Tes Diri Sendiri (127.0.0.1)." },
  { "en": "Apa Itu Localhost?", "id": "Nama Host Untuk Alamat Loopback." },
  { "en": "Apa Kepanjangan Dari APIPA (Automatic Private IP Addressing)?", "id": "Automatic Private IP Addressing." },
  { "en": "Apa Itu APIPA (Automatic Private IP Addressing)?", "id": "Alamat IP Otomatis Gagal DHCP." },
  { "en": "Rentang Alamat APIPA (Automatic Private IP Addressing)?", "id": "169.254.0.0 Hingga 169.254.255.255." },
  { "en": "Apa Itu Routing Protokol?", "id": "Aturan Komunikasi Antar Router." },
  { "en": "Apa Itu Distance Vector Protocol?", "id": "Protokol Routing Berbasis Jarak (Hop)." },
  { "en": "Contoh Distance Vector Protocol?", "id": "RIP (Routing Information Protocol)." },
  { "en": "Apa Itu Link State Protocol?", "id": "Protokol Routing Berbasis Status Link." },
  { "en": "Contoh Link State Protocol?", "id": "OSPF (Open Shortest Path First)." },
  { "en": "Apa Itu Hop Count?", "id": "Jumlah Router Dilewati Paket." },
  { "en": "Apa Masalah Routing Loop?", "id": "Paket Berputar Tanpa Henti Jaringan." },
  { "en": "Apa Itu Split Horizon?", "id": "Metode Mencegah Routing Loop." },
  { "en": "Apa Itu Route Poisoning?", "id": "Metode Mencegah Loop (Metrik Tak Terhingga)." },
  { "en": "Apa Kepanjangan Dari IGP (Interior Gateway Protocol)?", "id": "Interior Gateway Protocol." },
  { "en": "Apa Fungsi IGP (Interior Gateway Protocol)?", "id": "Routing Di Dalam Satu Autonomous System." },
  { "en": "Contoh Protokol IGP (Interior Gateway Protocol)?", "id": "RIP, OSPF, EIGRP." },
  { "en": "Apa Kepanjangan Dari EGP (Exterior Gateway Protocol)?", "id": "Exterior Gateway Protocol." },
  { "en": "Apa Fungsi EGP (Exterior Gateway Protocol)?", "id": "Routing Antar Autonomous System Berbeda." },
  { "en": "Contoh Protokol EGP (Exterior Gateway Protocol)?", "id": "BGP (Border Gateway Protocol)." },
  { "en": "Apa Kepanjangan Dari EIGRP (Enhanced Interior Gateway Routing Protocol)?", "id": "Enhanced Interior Gateway Routing Protocol." },
  { "en": "Apa Itu EIGRP (Enhanced Interior Gateway Routing Protocol)?", "id": "Protokol Routing Hybrid (Cisco)." },
  { "en": "Apa Itu Metrik (Routing)?", "id": "Nilai Penentu Jalur Terbaik." },
  { "en": "Metrik Apa Yang Digunakan RIP (Routing Information Protocol)?", "id": "Hop Count." },
  { "en": "Metrik Apa Yang Digunakan OSPF (Open Shortest Path First)?", "id": "Cost (Berdasarkan Bandwidth)." },
  { "en": "Apa Itu Administrative Distance (AD)?", "id": "Tingkat Kepercayaan Protokol Routing." },
  { "en": "Apa Itu Load Balancer?", "id": "Perangkat Pendistribusi Trafik Jaringan." },
  { "en": "Apa Itu Sticky Session (Load Balancing)?", "id": "Mengarahkan Klien Ke Server Sama." },
  { "en": "Apa Itu Round Robin (Load Balancing)?", "id": "Distribusi Trafik Bergiliran Merata." },
  { "en": "Apa Itu Least Connections (Load Balancing)?", "id": "Distribusi Trafik Ke Server Tersepi." },
  { "en": "Apa Kepanjangan Dari SLB (Server Load Balancing)?", "id": "Server Load Balancing." },
  { "en": "Apa Kepanjangan Dari GSLB (Global Server Load Balancing)?", "id": "Global Server Load Balancing." },
  { "en": "Apa Itu GSLB (Global Server Load Balancing)?", "id": "Load Balancing Antar Data Center." },
  { "en": "Apa Itu Proxy Server?", "id": "Server Perantara Antara Klien Internet." },
  { "en": "Apa Itu Forward Proxy?", "id": "Proxy Atas Nama Klien (Internal)." },
  { "en": "Apa Itu Reverse Proxy?", "id": "Proxy Atas Nama Server (Eksternal)." },
  { "en": "Fungsi Reverse Proxy?", "id": "Load Balancing, Keamanan, Caching." },
  { "en": "Apa Itu Caching Proxy?", "id": "Proxy Penyimpan Salinan Konten Web." },
  { "en": "Apa Itu Transparent Proxy?", "id": "Proxy Bekerja Tanpa Konfigurasi Klien." },
  { "en": "Apa Itu Anonymous Proxy?", "id": "Proxy Menyembunyikan Alamat IP Klien." },
  { "en": "Apa Kepanjangan Dari WAF (Web Application Firewall)?", "id": "Web Application Firewall." },
  { "en": "Apa Fungsi WAF (Web Application Firewall)?", "id": "Melindungi Aplikasi Web Dari Serangan." },
  { "en": "Apa Itu SQL Injection?", "id": "Serangan Web (Menyisipkan Perintah SQL)." },
  { "en": "Apa Itu Cross-Site Scripting (XSS)?", "id": "Serangan Web (Menyisipkan Skrip Jahat)." },
  { "en": "Apa Kepanjangan Dari XSS (Cross-Site Scripting)?", "id": "Cross-Site Scripting." },
  { "en": "Apa Itu DMZ (DeMilitarized Zone)?", "id": "Zona Jaringan Antara Internal Eksternal." },
  { "en": "Apa Kepanjangan Dari DMZ (DeMilitarized Zone)?", "id": "DeMilitarized Zone." },
  { "en": "Apa Fungsi DMZ (DeMilitarized Zone)?", "id": "Menempatkan Server Publik (Web, Email)." },
  { "en": "Apa Itu Network Segmentation?", "id": "Pemisahan Jaringan Menjadi Sub-Jaringan." },
  { "en": "Apa Keuntungan Network Segmentation?", "id": "Keamanan, Kinerja, Pengelolaan." },
  { "en": "Apa Itu Access Control List (ACL)?", "id": "Daftar Aturan Izin Tolak Trafik." },
  { "en": "Apa Kepanjangan Dari ACL (Access Control List)?", "id": "Access Control List." },
  { "en": "Apa Itu Stateful Firewall?", "id": "Firewall Melacak Status Koneksi." },
  { "en": "Apa Itu Stateless Firewall?", "id": "Firewall Hanya Memeriksa Header Paket." },
  { "en": "Apa Itu Next-Generation Firewall (NGFW)?", "id": "Firewall Canggih (Inspeksi Aplikasi)." },
  { "en": "Apa Kepanjangan Dari NGFW (Next-Generation Firewall)?", "id": "Next-Generation Firewall." },
  { "en": "Apa Itu Deep Packet Inspection (DPI)?", "id": "Inspeksi Mendalam Isi Paket Data." },
  { "en": "Apa Kepanjangan Dari DPI (Deep Packet Inspection)?", "id": "Deep Packet Inspection." },
  { "en": "Apa Kepanjangan Dari SIEM (Security Information and Event Management)?", "id": "Security Information Event Management." },
  { "en": "Apa Fungsi SIEM (Security Information and Event Management)?", "id": "Agregasi Korelasi Log Keamanan." },
  { "en": "Apa Kepanjangan Dari SOAR (Security Orchestration, Automation and Response)?", "id": "Security Orchestration, Automation Response." },
  { "en": "Apa Itu Zero Trust Security?", "id": "Model Keamanan (Jangan Percaya, Verifikasi)." },
  { "en": "Apa Itu Prinsip Least Privilege?", "id": "Memberi Hak Akses Minimum." },
  { "en": "Apa Itu Multi-Factor Authentication (MFA)?", "id": "Autentikasi Menggunakan Beberapa Faktor." },
  { "en": "Apa Kepanjangan Dari MFA (Multi-Factor Authentication)?", "id": "Multi-Factor Authentication." },
  { "en": "Sebutkan Tiga Faktor Autentikasi?", "id": "Pengetahuan, Kepemilikan, Inherensi." },
  { "en": "Contoh Faktor Pengetahuan?", "id": "Password, PIN." },
  { "en": "Contoh Faktor Kepemilikan?", "id": "Token, Kunci Fisik, Ponsel." },
  { "en": "Contoh Faktor Inherensi?", "id": "Sidik Jari, Wajah (Biometrik)." },
  { "en": "Apa Kepanjangan Dari OTP (One-Time Password)?", "id": "One-Time Password." },
  { "en": "Apa Itu OTP (One-Time Password)?", "id": "Password Hanya Berlaku Satu Kali." },
  { "en": "Apa Kepanjangan Dari RADIUS (Remote Authentication Dial-In User Service)?", "id": "Remote Authentication Dial-In User Service." },
  { "en": "Apa Fungsi RADIUS (Remote Authentication Dial-In User Service)?", "id": "Protokol Autentikasi Jaringan Terpusat." },
  { "en": "Apa Kepanjangan Dari TACACS+ (Terminal Access Controller Access-Control System Plus)?", "id": "Terminal Access Controller Access-Control System Plus." },
  { "en": "Apa Beda RADIUS Dan TACACS+?", "id": "TACACS+ Enkripsi Penuh, Memisahkan Autentikasi." },
  { "en": "Apa Kepanjangan Dari LDAP (Lightweight Directory Access Protocol)?", "id": "Lightweight Directory Access Protocol." },
  { "en": "Apa Fungsi LDAP (Lightweight Directory Access Protocol)?", "id": "Protokol Mengakses Layanan Direktori." },
  { "en": "Apa Itu Active Directory (AD)?", "id": "Layanan Direktori Milik Microsoft." },
  { "en": "Apa Itu Kerberos?", "id": "Protokol Autentikasi Jaringan (Gunakan Tiket)." },
  { "en": "Apa Itu Single Sign-On (SSO)?", "id": "Satu Kali Login Akses Banyak Aplikasi." },
  { "en": "Apa Kepanjangan Dari SSO (Single Sign-On)?", "id": "Single Sign-On." },
  { "en": "Apa Kepanjangan Dari PKI (Public Key Infrastructure)?", "id": "Public Key Infrastructure." },
  { "en": "Apa Fungsi PKI (Public Key Infrastructure)?", "id": "Infrastruktur Mengelola Kunci Publik." },
  { "en": "Apa Itu Root CA (Certificate Authority)?", "id": "Otoritas Sertifikat Paling Terpercaya." },
  { "en": "Apa Itu Intermediate CA (Certificate Authority)?", "id": "Otoritas Sertifikat Perantara." },
  { "en": "Apa Kepanjangan Dari CRL (Certificate Revocation List)?", "id": "Certificate Revocation List." },
  { "en": "Apa Itu CRL (Certificate Revocation List)?", "id": "Daftar Sertifikat Digital Dicabut." },
  { "en": "Apa Kepanjangan Dari OCSP (Online Certificate Status Protocol)?", "id": "Online Certificate Status Protocol." },
  { "en": "Apa Fungsi OCSP (Online Certificate Status Protocol)?", "id": "Memeriksa Status Sertifikat (Real-time)." },
  { "en": "Apa Itu Tunneling?", "id": "Membungkus Satu Paket Protokol." },
  { "en": "Apa Tujuan Tunneling?", "id": "Keamanan, Konektivitas Antar Jaringan." },
  { "en": "Apa Kepanjangan Dari GRE (Generic Routing Encapsulation)?", "id": "Generic Routing Encapsulation." },
  { "en": "Apa Fungsi GRE (Generic Routing Encapsulation)?", "id": "Protokol Tunneling Sederhana." },
  { "en": "Apa Kepanjangan Dari IPsec (Internet Protocol Security)?", "id": "Internet Protocol Security." },
  { "en": "Apa Fungsi IPsec (Internet Protocol Security)?", "id": "Mengamankan Komunikasi Lapis Jaringan (IP)." },
  { "en": "Apa Itu IPsec (Internet Protocol Security) Tunnel Mode?", "id": "Mengenkripsi Seluruh Paket IP." },
  { "en": "Apa Itu IPsec (Internet Protocol Security) Transport Mode?", "id": "Hanya Mengenkripsi Payload Paket." },
  { "en": "Apa Kepanjangan Dari AH (Authentication Header)?", "id": "Authentication Header." },
  { "en": "Apa Fungsi AH (Authentication Header) Di IPsec?", "id": "Memberikan Autentikasi Integritas." },
  { "en": "Apa Kepanjangan Dari ESP (Encapsulating Security Payload)?", "id": "Encapsulating Security Payload." },
  { "en": "Apa Fungsi ESP (Encapsulating Security Payload) Di IPsec?", "id": "Enkripsi, Autentikasi, Integritas." },
  { "en": "Apa Kepanjangan Dari IKE (Internet Key Exchange)?", "id": "Internet Key Exchange." },
  { "en": "Apa Fungsi IKE (Internet Key Exchange)?", "id": "Negosiasi Kunci Untuk IPsec." },
  { "en": "Apa Kepanjangan Dari SA (Security Association)?", "id": "Security Association." },
  { "en": "Apa Itu SA (Security Association) Dalam IPsec?", "id": "Kesepakatan Parameter Keamanan." },
  { "en": "Apa Itu Network Reconnaissance?", "id": "Tahap Awal Pengintaian Jaringan." },
  { "en": "Apa Itu Footprinting?", "id": "Pengumpulan Informasi Pasif Target." },
  { "en": "Apa Itu Scanning?", "id": "Pengumpulan Informasi Aktif Target." },
  { "en": "Apa Itu Nmap?", "id": "Alat Populer Network Scanning." },
  { "en": "Apa Itu Vulnerability Scanner?", "id": "Alat Pencari Celah Keamanan." },
  { "en": "Apa Itu Penetration Testing (Pentest)?", "id": "Uji Coba Peretasan Etis." },
  { "en": "Apa Itu Ethical Hacker?", "id": "Peretas Etis (Mencari Celah)." },
  { "en": "Apa Itu Black Hat Hacker?", "id": "Peretas Jahat (Niat Kriminal)." },
  { "en": "Apa Itu White Hat Hacker?", "id": "Peretas Etis (Keamanan)." },
  { "en": "Apa Itu Grey Hat Hacker?", "id": "Peretas Antara Etis Jahat." },
  { "en": "Apa Itu Exploit?", "id": "Kode Memanfaatkan Celah Keamanan." },
  { "en": "Apa Itu Zero-Day Exploit?", "id": "Exploit Untuk Celah Belum Diketahui." },
  { "en": "Apa Itu Patch?", "id": "Perbaikan Perangkat Lunak Menutup Celah." },
  { "en": "Apa Itu Patch Management?", "id": "Proses Mengelola Instalasi Patch." },
  { "en": "Apa Itu Hardening?", "id": "Proses Pengerasan Sistem (Keamanan)." },
  { "en": "Apa Itu Defense in Depth?", "id": "Strategi Keamanan Berlapis." },
  { "en": "Apa Itu Social Engineering?", "id": "Manipulasi Psikologis Mendapatkan Informasi." },
  { "en": "Apa Itu Baiting?", "id": "Umpan (Perangkat Fisik) Social Engineering." },
  { "en": "Apa Itu Pretexting?", "id": "Membuat Skenario Palsu (Social Engineering)." },
  { "en": "Apa Itu Tailgating?", "id": "Mengikuti Orang Masuk Area Terlarang." },
  { "en": "Apa Itu Shoulder Surfing?", "id": "Mengintip Informasi Rahasia (Password)." },
  { "en": "Apa Itu Dumpster Diving?", "id": "Mencari Informasi Di Tempat Sampah." },
  { "en": "Apa Itu Whaling (Serangan)?", "id": "Phishing Yang Menargetkan Eksekutif Tinggi." },
  { "en": "Apa Itu Spear Phishing?", "id": "Phishing Tertarget Spesifik Individu." },
  { "en": "Apa Itu Vishing (Voice Phishing)?", "id": "Phishing Melalui Panggilan Suara." },
  { "en": "Apa Itu Smishing (SMS Phishing)?", "id": "Phishing Melalui Pesan Teks (SMS)." },
  { "en": "Apa Itu Kriptografi?", "id": "Ilmu Teknik Pengamanan Informasi." },
  { "en": "Apa Itu Kriptanalisis?", "id": "Ilmu Teknik Pemecahan Kode." },
  { "en": "Apa Itu Algoritma Simetris?", "id": "Algoritma Kriptografi (Satu Kunci)." },
  { "en": "Contoh Algoritma Simetris?", "id": "AES, DES, RC4." },
  { "en": "Apa Kepanjangan Dari DES (Data Encryption Standard)?", "id": "Data Encryption Standard." },
  { "en": "Apa Kepanjangan Dari AES (Advanced Encryption Standard)?", "id": "Advanced Encryption Standard." },
  { "en": "Apa Itu AES (Advanced Encryption Standard)?", "id": "Standar Enkripsi Simetris Modern." },
  { "en": "Apa Itu Algoritma Asimetris?", "id": "Algoritma Kriptografi (Dua Kunci)." },
  { "en": "Contoh Algoritma Asimetris?", "id": "RSA, ECC." },
  { "en": "Apa Kepanjangan Dari RSA (Rivest–Shamir–Adleman)?", "id": "Rivest–Shamir–Adleman." },
  { "en": "Apa Kepanjangan Dari ECC (Elliptic Curve Cryptography)?", "id": "Elliptic Curve Cryptography." },
  { "en": "Apa Keuntungan ECC (Elliptic Curve Cryptography) Dari RSA?", "id": "Kunci Lebih Pendek, Efisien." },
  { "en": "Apa Itu Tanda Tangan Digital (Digital Signature)?", "id": "Validasi Keaslian Integritas Dokumen." },
  { "en": "Bagaimana Tanda Tangan Digital Dibuat?", "id": "Hashing Dokumen, Enkripsi Kunci Privat." },
  { "en": "Bagaimana Verifikasi Tanda Tangan Digital?", "id": "Dekripsi Kunci Publik, Bandingkan Hash." },
  { "en": "Apa Itu Non-Repudiation?", "id": "Prinsip Tidak Dapat Menyangkal Tindakan." },
  { "en": "Apa Itu Steganografi?", "id": "Seni Menyembunyikan Pesan Dalam Media." },
  { "en": "Apa Beda Kriptografi Dan Steganografi?", "id": "Kriptografi Acak Pesan, Steganografi Sembunyikan." },
  { "en": "Apa Itu Forensik Digital?", "id": "Investigasi Barang Bukti Digital." },
  { "en": "Apa Itu Chain of Custody?", "id": "Catatan Kronologis Penanganan Bukti." },
  { "en": "Apa Itu Write Blocker?", "id": "Alat Mencegah Penulisan Ke Bukti." },
  { "en": "Apa Itu Data Volatil?", "id": "Data Hilang Saat Listrik Mati." },
  { "en": "Contoh Data Volatil?", "id": "Data Dalam RAM (Random Access Memory)." },
  { "en": "Apa Itu Data Non-Volatil?", "id": "Data Tersimpan Meski Listrik Mati." },
  { "en": "Contoh Data Non-Volatil?", "id": "Data Di Hard Disk." },
  { "en": "Apa Itu Order of Volatility?", "id": "Urutan Pengumpulan Bukti Digital." },
  { "en": "Apa Itu File Slack?", "id": "Sisa Ruang Cluster Disk." },
  { "en": "Apa Itu Unallocated Space?", "id": "Ruang Disk Belum Dialokasikan." },
  { "en": "Apa Itu File Carving?", "id": "Proses Pemulihan File Dihapus." },
  { "en": "Apa Itu Hash (File)?", "id": "Nilai Unik Identifikasi File." },
  { "en": "Apa Itu Checksum?", "id": "Nilai Deteksi Error." },
  { "en": "Apa Kepanjangan Dari BYOD (Bring Your Own Device)?", "id": "Bring Your Own Device." },
  { "en": "Apa Itu Kebijakan BYOD (Bring Your Own Device)?", "id": "Mengizinkan Karyawan Pakai Perangkat Pribadi." },
  { "en": "Apa Risiko BYOD (Bring Your Own Device)?", "id": "Keamanan Data, Kompatibilitas." },
  { "en": "Apa Kepanjangan Dari MDM (Mobile Device Management)?", "id": "Mobile Device Management." },
  { "en": "Apa Fungsi MDM (Mobile Device Management)?", "id": "Mengelola Perangkat Seluler Perusahaan." },
  { "en": "Apa Itu Geofencing?", "id": "Pembatasan Geografis Virtual." },
  { "en": "Apa Itu Remote Wipe?", "id": "Penghapusan Data Perangkat Jarak Jauh." },
  { "en": "Apa Itu Containerization (MDM)?", "id": "Pemisahan Data Kerja Pribadi." },
  { "en": "Apa Kepanjangan Dari MAM (Mobile Application Management)?", "id": "Mobile Application Management." },
  { "en": "Apa Beda MDM Dan MAM?", "id": "MDM Perangkat, MAM Aplikasi." },
  { "en": "Apa Itu Sideloading?", "id": "Instalasi Aplikasi Luar Toko Resmi." },
  { "en": "Apa Itu Jailbreaking?", "id": "Membuka Pembatasan Sistem Operasi iOS." },
  { "en": "Apa Itu Rooting?", "id": "Membuka Pembatasan Sistem Operasi Android." },
  { "en": "Apa Risiko Rooting Jailbreaking?", "id": "Sangat Rentan Terhadap Serangan." },
  { "en": "Apa Itu Carrier-Grade NAT (CGN)?", "id": "NAT Skala Besar Di Sisi ISP." },
  { "en": "Apa Kepanjangan Dari CGN (Carrier-Grade NAT)?", "id": "Carrier-Grade NAT." },
  { "en": "Apa Masalah CGN (Carrier-Grade NAT)?", "id": "IPV4 Habis, Menyulitkan Host Layanan." },
  { "en": "Apa Itu Dual Stack?", "id": "Menjalankan IPV4 IPV6 Bersamaan." },
  { "en": "Apa Itu Tunneling 6to4?", "id": "Mekanisme Transisi IPV4 Ke IPV6." },
  { "en": "Apa Itu Teredo?", "id": "Mekanisme Transisi IPV6 Lewat NAT." },
  { "en": "Apa Kepanjangan Dari SLAAC (Stateless Address Autoconfiguration)?", "id": "Stateless Address Autoconfiguration." },
  { "en": "Apa Fungsi SLAAC (Stateless Address Autoconfiguration)?", "id": "Konfigurasi Alamat IPV6 Otomatis." },
  { "en": "Apa Itu Alamat Link-Local (IPV6)?", "id": "Alamat Otomatis Hanya Valid Satu Link." },
  { "en": "Apa Itu Alamat Global Unicast (IPV6)?", "id": "Alamat IPV6 Publik Unik Global." },
  { "en": "Apa Itu Alamat Unique Local (IPV6)?", "id": "Alamat IPV6 Mirip IP Privat." },
  { "en": "Apa Itu EUI-64?", "id": "Metode Pembuatan Interface ID IPV6." },
  { "en": "Apa Fungsi EUI-64?", "id": "Membuat Alamat IPV6 Dari MAC Address." },
  { "en": "Apa Itu Privacy Extensions (IPV6)?", "id": "Membuat Alamat IPV6 Temporer Acak." },
  { "en": "Apa Kepanjangan Dari NDP (Neighbor Discovery Protocol)?", "id": "Neighbor Discovery Protocol." },
  { "en": "Apa Fungsi NDP (Neighbor Discovery Protocol)?", "id": "Menggantikan ARP ICMP Di IPV6." },
  { "en": "Apa Itu Router Advertisement (RA)?", "id": "Pesan NDP (Neighbor Discovery Protocol) Konfigurasi Jaringan." },
  { "en": "Apa Itu Router Solicitation (RS)?", "id": "Pesan NDP (Neighbor Discovery Protocol) Meminta RA." },
  { "en": "Apa Itu Neighbor Solicitation (NS)?", "id": "Pesan NDP (Neighbor Discovery Protocol) Mencari MAC." },
  { "en": "Apa Itu Neighbor Advertisement (NA)?", "id": "Pesan NDP (Neighbor Discovery Protocol) Balasan NS." },
  { "en": "Apa Kepanjangan Dari DHCPv6 (Dynamic Host Configuration Protocol for IPv6)?", "id": "Dynamic Host Configuration Protocol for IPv6." },
  { "en": "Apa Itu DHCPv6 (Dynamic Host Configuration Protocol for IPv6) Stateful?", "id": "DHCPv6 Memberikan Alamat IP." },
  { "en": "Apa Itu DHCPv6 (Dynamic Host Configuration Protocol for IPv6) Stateless?", "id": "DHCPv6 Memberi Info Lain (DNS)." },
  { "en": "Apa Itu Link Layer?", "id": "Lapis Kedua Model OSI." },
  { "en": "Apa Nama Lain Link Layer?", "id": "Data Link Layer." },
  { "en": "Apa Fungsi LLC (Logical Link Control)?", "id": "Sub-Lapis Atas Data Link." },
  { "en": "Apa Kepanjangan Dari LLC (Logical Link Control)?", "id": "Logical Link Control." },
  { "en": "Apa Fungsi MAC (Media Access Control)?", "id": "Sub-Lapis Bawah Data Link." },
  { "en": "Apa Itu Framing?", "id": "Proses Membungkus Data Menjadi Frame." },
  { "en": "Apa Itu Physical Addressing?", "id": "Pengalamatan Fisik (MAC Address)." },
  { "en": "Apa Itu Error Control (Data Link)?", "id": "Deteksi Koreksi Error Frame." },
  { "en": "Apa Itu Flow Control (Data Link)?", "id": "Mengatur Laju Pengiriman Frame." },
  { "en": "Apa Kepanjangan Dari HDLC (High-Level Data Link Control)?", "id": "High-Level Data Link Control." },
  { "en": "Apa Itu HDLC (High-Level Data Link Control)?", "id": "Protokol Data Link Sinkron." },
  { "en": "Apa Kepanjangan Dari PPP (Point-to-Point Protocol)?", "id": "Point-to-Point Protocol." },
  { "en": "Dimana PPP (Point-to-Point Protocol) Biasa Digunakan?", "id": "Koneksi Dial-Up, DSL." },
  { "en": "Apa Kepanjangan Dari LCP (Link Control Protocol)?", "id": "Link Control Protocol." },
  { "en": "Apa Fungsi LCP (Link Control Protocol)?", "id": "Membangun Mengelola Link PPP." },
  { "en": "Apa Kepanjangan Dari NCP (Network Control Protocol)?", "id": "Network Control Protocol." },
  { "en": "Apa Fungsi NCP (Network Control Protocol)?", "id": "Mengkonfigurasi Protokol Jaringan (IP)." },
  { "en": "Apa Kepanjangan Dari PPPoE (Point-to-Point Protocol over Ethernet)?", "id": "Point-to-Point Protocol over Ethernet." },
  { "en": "Apa Fungsi PPPoE (Point-to-Point Protocol over Ethernet)?", "id": "Menjalankan PPP Di Atas Ethernet." },
  { "en": "Dimana PPPoE (Point-to-Point Protocol over Ethernet) Sering Digunakan?", "id": "Koneksi Internet Broadband (DSL)." },
  { "en": "Apa Itu Jaringan Nirkabel?", "id": "Jaringan Tanpa Menggunakan Kabel Fisik." },
  { "en": "Apa Kepanjangan Dari WWAN (Wireless Wide Area Network)?", "id": "Wireless Wide Area Network." },
  { "en": "Contoh WWAN (Wireless Wide Area Network)?", "id": "Jaringan Seluler (4G, 5G)." },
  { "en": "Apa Kepanjangan Dari WMAN (Wireless Metropolitan Area Network)?", "id": "Wireless Metropolitan Area Network." },
  { "en": "Contoh WMAN (Wireless Metropolitan Area Network)?", "id": "WiMAX." },
  { "en": "Apa Kepanjangan Dari WPAN (Wireless Personal Area Network)?", "id": "Wireless Personal Area Network." },
  { "en": "Contoh WPAN (Wireless Personal Area Network)?", "id": "Bluetooth, Zigbee." },
  { "en": "Apa Itu Standar IEEE 802.15.1?", "id": "Standar Untuk Bluetooth." },
  { "en": "Apa Itu Standar IEEE 802.15.4?", "id": "Standar Untuk WPAN Daya Rendah (Zigbee)." },
  { "en": "Apa Itu Standar IEEE 802.16?", "id": "Standar Untuk WMAN (WiMAX)." },
  { "en": "Apa Itu Piconet (Bluetooth)?", "id": "Jaringan Kecil Bluetooth (1 Master)." },
  { "en": "Apa Itu Scatternet (Bluetooth)?", "id": "Gabungan Beberapa Piconet." },
  { "en": "Apa Itu Pairing (Bluetooth)?", "id": "Proses Menghubungkan Dua Perangkat Bluetooth." },
  { "en": "Apa Kepanjangan Dari BLE (Bluetooth Low Energy)?", "id": "Bluetooth Low Energy." },
  { "en": "Apa Keuntungan BLE (Bluetooth Low Energy)?", "id": "Konsumsi Daya Sangat Rendah." },
  { "en": "Dimana BLE (Bluetooth Low Energy) Digunakan?", "id": "IoT, Wearable, Beacon." },
  { "en": "Apa Itu Beacon?", "id": "Pemancar Sinyal BLE Jarak Dekat." },
  { "en": "Apa Itu Topologi Jaringan Nirkabel?", "id": "Struktur Hubungan Antar Perangkat Nirkabel." },
  { "en": "Apa Itu IBSS (Independent Basic Service Set)?", "id": "Mode Ad Hoc Wi-Fi." },
  { "en": "Apa Kepanjangan Dari IBSS (Independent Basic Service Set)?", "id": "Independent Basic Service Set." },
  { "en": "Apa Itu BSS (Basic Service Set)?", "id": "Mode Infrastruktur Wi-Fi (Satu AP)." },
  { "en": "Apa Kepanjangan Dari BSS (Basic Service Set)?", "id": "Basic Service Set." },
  { "en": "Apa Itu ESS (Extended Service Set)?", "id": "Jaringan Wi-Fi (Beberapa AP Terhubung)." },
  { "en": "Apa Kepanjangan Dari ESS (Extended Service Set)?", "id": "Extended Service Set." },
  { "en": "Apa Kepanjangan Dari BSSID (Basic Service Set Identifier)?", "id": "Basic Service Set Identifier." },
  { "en": "Apa Itu BSSID (Basic Service Set Identifier)?", "id": "MAC Address Dari Access Point." },
  { "en": "Apa Kepanjangan Dari ESSID (Extended Service Set Identifier)?", "id": "Extended Service Set Identifier." },
  { "en": "Apa Itu ESSID (Extended Service Set Identifier)?", "id": "Nama Jaringan Wi-Fi (SSID)." },
  { "en": "Apa Itu Proses Asosiasi (Wi-Fi)?", "id": "Proses Klien Terhubung Ke AP." },
  { "en": "Apa Itu Proses Autentikasi (Wi-Fi)?", "id": "Proses Verifikasi Klien (Password)." },
  { "en": "Apa Kepanjangan Dari WDS (Wireless Distribution System)?", "id": "Wireless Distribution System." },
  { "en": "Apa Fungsi WDS (Wireless Distribution System)?", "id": "Menghubungkan Access Point Secara Nirkabel." },
  { "en": "Apa Itu Jaringan Mesh Nirkabel?", "id": "Jaringan Perangkat Saling Terhubung (Mesh)." },
  { "en": "Apa Itu Wireless Bridge?", "id": "Menghubungkan Dua Jaringan Kabel (Nirkabel)." },
  { "en": "Apa Itu Wireless Repeater?", "id": "Memperluas Jangkauan Sinyal Nirkabel." },
  { "en": "Apa Beda Repeater Dan Bridge?", "id": "Repeater Perluas Sinyal, Bridge Hubungkan Jaringan." },
  { "en": "Apa Itu Wireless Client?", "id": "Perangkat Pengguna (Laptop, Ponsel)." },
  { "en": "Apa Itu Wireless Access Point (WAP)?", "id": "Titik Akses Jaringan Nirkabel." },
  { "en": "Apa Itu Wireless Controller?", "id": "Perangkat Manajemen Terpusat Access Point." },
  { "en": "Apa Itu Lightweight Access Point (LWAP)?", "id": "Access Point Dikelola Controller." },
  { "en": "Apa Itu Autonomous Access Point?", "id": "Access Point Dikelola Sendiri (Standalone)." },
  { "en": "Apa Itu Captive Portal?", "id": "Halaman Login Wi-Fi (Hotel, Publik)." },
  { "en": "Apa Itu IEEE 802.1X?", "id": "Standar Autentikasi Jaringan Port-Based." },
  { "en": "Dimana IEEE 802.1X Digunakan?", "id": "Keamanan Wi-Fi (WPA2-Enterprise), LAN." },
  { "en": "Apa Itu Supplicant (802.1X)?", "id": "Perangkat Klien Yang Meminta Akses." },
  { "en": "Apa Itu Authenticator (802.1X)?", "id": "Perangkat Jaringan (AP, Switch)." },
  { "en": "Apa Itu Authentication Server (802.1X)?", "id": "Server Verifikasi Kredensial (RADIUS)." },
  { "en": "Apa Kepanjangan Dari EAP (Extensible Authentication Protocol)?", "id": "Extensible Authentication Protocol." },
  { "en": "Apa Fungsi EAP (Extensible Authentication Protocol)?", "id": "Kerangka Kerja Metode Autentikasi." },
  { "en": "Apa Kepanjangan Dari PEAP (Protected Extensible Authentication Protocol)?", "id": "Protected Extensible Authentication Protocol." },
  { "en": "Apa Kepanjangan Dari EAP-TLS (EAP-Transport Layer Security)?", "id": "EAP-Transport Layer Security." },
  { "en": "Apa Kepanjangan Dari EAP-TTLS (EAP-Tunneled Transport Layer Security)?", "id": "EAP-Tunneled Transport Layer Security." },
  { "en": "Apa Itu WPA2 (Wi-Fi Protected Access 2) Personal?", "id": "Keamanan Wi-Fi (Password/PSK)." },
  { "en": "Apa Itu WPA2 (Wi-Fi Protected Access 2) Enterprise?", "id": "Keamanan Wi-Fi (Autentikasi 802.1X)." },
  { "en": "Apa Kepanjangan Dari PSK (Pre-Shared Key)?", "id": "Pre-Shared Key." },
  { "en": "Apa Itu PSK (Pre-Shared Key)?", "id": "Password Bersama (Wi-Fi Personal)." },
  { "en": "Apa Itu Temporal Key Integrity Protocol (TKIP)?", "id": "Protokol Enkripsi WPA (Lama)." },
  { "en": "Apa Kepanjangan Dari TKIP (Temporal Key Integrity Protocol)?", "id": "Temporal Key Integrity Protocol." },
  { "en": "Apa Itu AES-CCMP (Advanced Encryption Standard-Counter Mode Cipher Block Chaining Message Authentication Code Protocol)?", "id": "Protokol Enkripsi WPA2 (Aman)." },
  { "en": "Apa Kepanjangan Dari CCMP (Counter Mode Cipher Block Chaining Message Authentication Code Protocol)?", "id": "Counter Mode Cipher Block Chaining Message Authentication Code Protocol." },
  { "en": "Apa Itu Krack (Key Reinstallation Attack)?", "id": "Serangan Terhadap Protokol WPA2." },
  { "en": "Apa Itu WPS (Wi-Fi Protected Setup)?", "id": "Metode Koneksi Wi-Fi Mudah (PIN/Tombol)." },
  { "en": "Apa Kepanjangan Dari WPS (Wi-Fi Protected Setup)?", "id": "Wi-Fi Protected Setup." },
  { "en": "Apakah WPS (Wi-Fi Protected Setup) Aman?", "id": "Tidak, Rentan Serangan Brute Force." },
  { "en": "Apa Itu MIMO (Multiple-Input Multiple-Output)?", "id": "Teknologi (Banyak Antena)." },
  { "en": "Apa Kepanjangan Dari MIMO (Multiple-Input Multiple-Output)?", "id": "Multiple-Input Multiple-Output." },
  { "en": "Apa Keuntungan MIMO (Multiple-Input Multiple-Output)?", "id": "Kecepatan Throughput Lebih Tinggi." },
  { "en": "Apa Itu MU-MIMO (Multi-User MIMO)?", "id": "MIMO Yang Melayani Banyak Pengguna." },
  { "en": "Apa Kepanjangan Dari MU-MIMO (Multi-User Multiple-Input Multiple-Output)?", "id": "Multi-User Multiple-Input Multiple-Output." },
  { "en": "Apa Itu Beamforming?", "id": "Teknologi Fokus Sinyal Nirkabel." },
  { "en": "Apa Keuntungan Beamforming?", "id": "Meningkatkan Jangkauan Kekuatan Sinyal." },
  { "en": "Apa Itu Wi-Fi Direct?", "id": "Teknologi Koneksi Wi-Fi Peer-to-Peer." },
  { "en": "Apa Itu Miracast?", "id": "Standar Proyeksi Layar Nirkabel." },
  { "en": "Apa Itu AirPlay?", "id": "Protokol Streaming Nirkabel Apple." },
  { "en": "Apa Itu Chromecast?", "id": "Perangkat Streaming Media Google." },
  { "en": "Apa Itu DLNA (Digital Living Network Alliance)?", "id": "Standar Berbagi Media Jaringan Rumah." },
  { "en": "Apa Kepanjangan Dari DLNA (Digital Living Network Alliance)?", "id": "Digital Living Network Alliance." },
  { "en": "Apa Itu Jaringan Optik (Optical Network)?", "id": "Jaringan Komunikasi Menggunakan Cahaya." },
  { "en": "Apa Itu Splicer (Fusion Splicer)?", "id": "Alat Penyambung Inti Serat Optik." },
  { "en": "Apa Itu Optical Power Meter (OPM)?", "id": "Alat Ukur Kekuatan Sinyal Optik." },
  { "en": "Apa Kepanjangan Dari OPM (Optical Power Meter)?", "id": "Optical Power Meter." },
  { "en": "Apa Itu Optical Light Source (OLS)?", "id": "Sumber Cahaya Uji Jaringan Optik." },
  { "en": "Apa Kepanjangan Dari OLS (Optical Light Source)?", "id": "Optical Light Source." },
  { "en": "Apa Itu Visual Fault Locator (VFL)?", "id": "Alat Deteksi Kerusakan Serat (Laser)." },
  { "en": "Apa Kepanjangan Dari VFL (Visual Fault Locator)?", "id": "Visual Fault Locator." },
  { "en": "Apa Itu Fiber Cleaver?", "id": "Alat Pemotong Presisi Inti Serat." },
  { "en": "Apa Itu Fiber Stripper?", "id": "Alat Pengupas Lapisan Kabel Optik." },
  { "en": "Apa Itu Patch Cord Optik?", "id": "Kabel Serat Optik Konektor Dua Sisi." },
  { "en": "Apa Itu Pigtail Optik?", "id": "Kabel Serat Optik Satu Konektor." },
  { "en": "Apa Itu Optical Distribution Frame (ODF)?", "id": "Rak Terminasi Kabel Serat Optik." },
  { "en": "Apa Kepanjangan Dari ODF (Optical Distribution Frame)?", "id": "Optical Distribution Frame." },
  { "en": "Apa Itu Optical Terminal Box (OTB)?", "id": "Kotak Terminasi Optik Di Pelanggan." },
  { "en": "Apa Kepanjangan Dari OTB (Optical Terminal Box)?", "id": "Optical Terminal Box." },
  { "en": "Apa Itu Redaman (Attenuation)?", "id": "Pelemahan Sinyal." },
  { "en": "Apa Satuan Redaman Optik?", "id": "Desibel (dB)." },
  { "en": "Apa Itu Redaman Penyambungan (Splice Loss)?", "id": "Kehilangan Sinyal Akibat Sambungan." },
  { "en": "Apa Itu Redaman Konektor (Connector Loss)?", "id": "Kehilangan Sinyal Akibat Konektor." },
  { "en": "Apa Itu Bending Loss (Optik)?", "id": "Kehilangan Sinyal Akibat Tekukan Kabel." },
  { "en": "Apa Itu Microbending?", "id": "Tekukan Sangat Kecil Pada Serat." },
  { "en": "Apa Itu Macrobending?", "id": "Tekukan Besar Terlihat Pada Kabel." },
  { "en": "Apa Itu Dispersi Kromatik?", "id": "Penyebaran Pulsa Akibat Beda Kecepatan." },
  { "en": "Apa Itu Dispersi Modus Polarisasi (PMD)?", "id": "Penyebaran Pulsa Akibat Polarisasi." },
  { "en": "Apa Kepanjangan Dari PMD (Polarization Mode Dispersion)?", "id": "Polarization Mode Dispersion." },
  { "en": "Apa Itu Soliton?", "id": "Pulsa Optik Menjaga Bentuk (Jarak Jauh)." },
  { "en": "Apa Kepanjangan Dari EDFA (Erbium-Doped Fiber Amplifier)?", "id": "Erbium-Doped Fiber Amplifier." },
  { "en": "Apa Fungsi EDFA (Erbium-Doped Fiber Amplifier)?", "id": "Penguat Sinyal Optik (DWDM)." },
  { "en": "Apa Itu Penguat Optik (Optical Amplifier)?", "id": "Menguatkan Sinyal Optik Tanpa Konversi." },
  { "en": "Apa Itu Penguat Raman (Raman Amplifier)?", "id": "Penguat Optik Berbasis Efek Raman." },
  { "en": "Apa Itu Regenerator Optik?", "id": "Mengubah Sinyal Optik Listrik Optik." },
  { "en": "Apa Beda Amplifier Dan Regenerator?", "id": "Amplifier Kuatkan, Regenerator Bangun Ulang." },
  { "en": "Apa Kepanjangan Dari O-E-O (Optical-Electrical-Optical)?", "id": "Optical-Electrical-Optical." },
  { "en": "Apa Itu Konversi O-E-O (Optical-Electrical-Optical)?", "id": "Proses Pada Regenerator." },
  { "en": "Apa Kepanjangan Dari WDM (Wavelength Division Multiplexing)?", "id": "Wavelength Division Multiplexing." },
  { "en": "Apa Itu WDM (Wavelength Division Multiplexing)?", "id": "Multiplexing Berbasis Panjang Gelombang Cahaya." },
  { "en": "Apa Kepanjangan Dari CWDM (Coarse Wavelength Division Multiplexing)?", "id": "Coarse Wavelength Division Multiplexing." },
  { "en": "Apa Itu CWDM (Coarse Wavelength Division Multiplexing)?", "id": "WDM Dengan Jarak Saluran Lebar." },
  { "en": "Apa Beda DWDM Dan CWDM?", "id": "DWDM Lebih Rapat, Kapasitas Besar." },
  { "en": "Apa Itu Mux (Multiplexer) Optik?", "id": "Menggabungkan Beberapa Sinyal Optik." },
  { "en": "Apa Itu Demux (Demultiplexer) Optik?", "id": "Memisahkan Sinyal Optik Gabungan." },
  { "en": "Apa Kepanjangan Dari OADM (Optical Add-Drop Multiplexer)?", "id": "Optical Add-Drop Multiplexer." },
  { "en": "Apa Fungsi OADM (Optical Add-Drop Multiplexer)?", "id": "Menambah Menurunkan Saluran Optik." },
  { "en": "Apa Kepanjangan Dari ROADM (Reconfigurable Optical Add-Drop Multiplexer)?", "id": "Reconfigurable Optical Add-Drop Multiplexer." },
  { "en": "Apa Itu ROADM (Reconfigurable Optical Add-Drop Multiplexer)?", "id": "OADM Yang Dapat Dikonfigurasi Ulang." },
  { "en": "Apa Itu Jaringan Transport Optik (OTN)?", "id": "Standar Jaringan Transport Optik Digital." },
  { "en": "Apa Kepanjangan Dari OTN (Optical Transport Network)?", "id": "Optical Transport Network." },
  { "en": "Apa Kepanjangan Dari SDH (Synchronous Digital Hierarchy)?", "id": "Synchronous Digital Hierarchy." },
  { "en": "Apa Itu SDH (Synchronous Digital Hierarchy)?", "id": "Standar Transmisi Digital Sinkron (Lama)." },
  { "en": "Apa Kepanjangan Dari SONET (Synchronous Optical Networking)?", "id": "Synchronous Optical Networking." },
  { "en": "Apa Itu SONET (Synchronous Optical Networking)?", "id": "Standar Transmisi Optik Amerika Utara." },
  { "en": "Apa Hubungan SDH Dan SONET?", "id": "Mirip, SDH Standar Internasional (ITU-T)." },
  { "en": "Apa Itu Kontainer Virtual (VC) SDH?", "id": "Unit Dasar Pengangkutan Sinyal SDH." },
  { "en": "Apa Kepanjangan Dari STM-1 (Synchronous Transport Module 1)?", "id": "Synchronous Transport Module 1." },
  { "en": "Berapa Kecepatan STM-1 (Synchronous Transport Module 1)?", "id": "Sekitar 155 Mega Bit Per Detik." },
  { "en": "Apa Kepanjangan Dari STM-4 (Synchronous Transport Module 4)?", "id": "Synchronous Transport Module 4." },
  { "en": "Apa Kepanjangan Dari STM-16 (Synchronous Transport Module 16)?", "id": "Synchronous Transport Module 16." },
  { "en": "Apa Kepanjangan Dari STM-64 (Synchronous Transport Module 64)?", "id": "Synchronous Transport Module 64." },
  { "en": "Apa Kepanjangan Dari OC-1 (Optical Carrier 1)?", "id": "Optical Carrier 1." },
  { "en": "Apa Kepanjangan Dari OC-3 (Optical Carrier 3)?", "id": "Optical Carrier 3." },
  { "en": "Apa Kecepatan OC-3 (Optical Carrier 3)?", "id": "Sekitar 155 Mega Bit Per Detik." },
  { "en": "Apa Itu Gelombang Mikro (Microwave)?", "id": "Gelombang Elektromagnetik Frekuensi Tinggi." },
  { "en": "Rentang Frekuensi Microwave?", "id": "1 Giga Hertz (GHz) Hingga 300 Giga Hertz (GHz)." },
  { "en": "Apa Itu Komunikasi Microwave Point-to-Point?", "id": "Komunikasi Antara Dua Titik Tetap." },
  { "en": "Apa Itu Komunikasi Microwave Point-to-Multipoint?", "id": "Komunikasi Satu Titik Ke Banyak Titik." },
  { "en": "Apa Itu Menara Telekomunikasi?", "id": "Struktur Tinggi Penempatan Antena." },
  { "en": "Jenis Menara Telekomunikasi?", "id": "Greenfield, Rooftop, Kamuflase." },
  { "en": "Apa Itu Menara Greenfield?", "id": "Menara Dibangun Di Lahan Kosong." },
  { "en": "Apa Itu Menara Rooftop?", "id": "Menara Di Atas Gedung." },
  { "en": "Apa Itu Menara Kamuflase?", "id": "Menara Disamarkan (Pohon, Tiang Lampu)." },
  { "en": "Apa Itu Antena Parabola?", "id": "Antena Bentuk Piringan Fokus Sinyal." },
  { "en": "Apa Itu Antena Sektoral?", "id": "Antena Mencakup Sektor Area Tertentu." },
  { "en": "Dimana Antena Sektoral Digunakan?", "id": "BTS Jaringan Seluler." },
  { "en": "Apa Itu Antena Yagi?", "id": "Antena Directional (Bentuk Tulang Ikan)." },
  { "en": "Apa Itu Antena Dipole?", "id": "Antena Sederhana (Dua Elemen Konduktor)." },
  { "en": "Apa Itu Impedansi Antena?", "id": "Resistansi Antena Pada Frekuensi." },
  { "en": "Impedansi Umum Antena?", "id": "50 Ohm Atau 75 Ohm." },
  { "en": "Apa Kepanjangan Dari SWR (Standing Wave Ratio)?", "id": "Standing Wave Ratio." },
  { "en": "Apa Itu SWR (Standing Wave Ratio)?", "id": "Rasio Gelombang Berdiri (Efisiensi Transmisi)." },
  { "en": "Apa Nilai SWR (Standing Wave Ratio) Ideal?", "id": "1:1 (Satu Banding Satu)." },
  { "en": "Apa Itu Return Loss?", "id": "Ukuran Sinyal Yang Dipantulkan Balik." },
  { "en": "Apa Itu Kabel Feeder?", "id": "Kabel Transmisi Antara Pemancar Antena." },
  { "en": "Apa Itu Waveguide?", "id": "Pemandu Gelombang (Frekuensi Sangat Tinggi)." },
  { "en": "Apa Itu Duplexer?", "id": "Memungkinkan Satu Antena (Kirim Terima)." },
  { "en": "Apa Itu Diplexer?", "id": "Menggabung Memisah Sinyal Frekuensi Beda." },
  { "en": "Apa Itu Combiner?", "id": "Menggabungkan Beberapa Sinyal Pemancar." },
  { "en": "Apa Itu Splitter?", "id": "Membagi Satu Sinyal Ke Banyak Jalur." },
  { "en": "Apa Itu Radio Trunking?", "id": "Sistem Radio Berbagi Saluran Otomatis." },
  { "en": "Dimana Radio Trunking Digunakan?", "id": "Layanan Darurat, Bisnis." },
  { "en": "Apa Itu Radio Paging?", "id": "Sistem Komunikasi Satu Arah (Pager)." },
  { "en": "Apa Itu Radio Amatir (Ham Radio)?", "id": "Hobi Komunikasi Radio Non-Komersial." },
  { "en": "Apa Itu Call Sign?", "id": "Tanda Panggilan Unik Stasiun Radio." },
  { "en": "Apa Itu Pita Frekuensi Radio Amatir?", "id": "Alokasi Frekuensi Untuk Radio Amatir." },
  { "en": "Apa Kepanjangan Dari HF (High Frequency)?", "id": "High Frequency." },
  { "en": "Apa Kepanjangan Dari VHF (Very High Frequency)?", "id": "Very High Frequency." },
  { "en": "Apa Kepanjangan Dari UHF (Ultra High Frequency)?", "id": "Ultra High Frequency." },
  { "en": "Rentang Frekuensi HF (High Frequency)?", "id": "3 Hingga 30 Mega Hertz (MHz)." },
  { "en": "Rentang Frekuensi VHF (Very High Frequency)?", "id": "30 Hingga 300 Mega Hertz (MHz)." },
  { "en": "Rentang Frekuensi UHF (Ultra High Frequency)?", "id": "300 Hingga 3000 Mega Hertz (MHz)." },
  { "en": "Apa Itu Ionosfer?", "id": "Lapisan Atmosfer Memantulkan Sinyal HF." },
  { "en": "Apa Itu Komunikasi DX (Distance)?", "id": "Komunikasi Radio Jarak Jauh." },
  { "en": "Apa Itu Mode CW (Continuous Wave)?", "id": "Komunikasi Menggunakan Kode Morse." },
  { "en": "Apa Itu Mode SSB (Single Sideband)?", "id": "Mode Suara Efisien Spektrum." },
  { "en": "Apa Kepanjangan Dari SSB (Single Sideband)?", "id": "Single Sideband." },
  { "en": "Apa Itu QSL Card?", "id": "Kartu Konfirmasi Kontak Radio Amatir." },
  { "en": "Apa Itu Grid Locator (Maidenhead)?", "id": "Sistem Koordinat Geografis Radio Amatir." },
  { "en": "Apa Itu Q-Code?", "id": "Singkatan Tiga Huruf Komunikasi Radio." },
  { "en": "Apa Arti QRM?", "id": "Gangguan Sinyal (Interferensi Manusia)." },
  { "en": "Apa Arti QRN?", "id": "Gangguan Sinyal (Atmosferik, Alam)." },
  { "en": "Apa Arti QRT?", "id": "Berhenti Memancar (Menutup Stasiun)." },
  { "en": "Apa Arti QSO?", "id": "Kontak Atau Percakapan Radio." },
  { "en": "Apa Arti QTH?", "id": "Lokasi Stasiun Radio." },
  { "en": "Apa Arti QRZ?", "id": "Siapa Yang Memanggil Saya." },
  { "en": "Apa Kepanjangan Dari APCO P25 (Association of Public-Safety Communications Officials-International Project 25)?", "id": "Association Public-Safety Communications Officials Project 25." },
  { "en": "Apa Itu APCO P25 (Association of Public-Safety Communications Officials-International Project 25)?", "id": "Standar Radio Digital Keamanan Publik." },
  { "en": "Apa Kepanjangan Dari TETRA (Terrestrial Trunked Radio)?", "id": "Terrestrial Trunked Radio." },
  { "en": "Apa Itu TETRA (Terrestrial Trunked Radio)?", "id": "Standar Radio Trunking Digital Eropa." },
  { "en": "Apa Kepanjangan Dari DMR (Digital Mobile Radio)?", "id": "Digital Mobile Radio." },
  { "en": "Apa Itu DMR (Digital Mobile Radio)?", "id": "Standar Radio Digital Komersial." },
  { "en": "Apa Itu Software-Defined Radio (SDR)?", "id": "Radio Dikonfigurasi Perangkat Lunak." },
  { "en": "Apa Kepanjangan Dari SDR (Software-Defined Radio)?", "id": "Software-Defined Radio." },
  { "en": "Apa Keuntungan SDR (Software-Defined Radio)?", "id": "Fleksibel, Dapat Diprogram Ulang." },
  { "en": "Apa Itu Cognitive Radio (CR)?", "id": "Radio Cerdas Mendeteksi Spektrum." },
  { "en": "Apa Kepanjangan Dari CR (Cognitive Radio)?", "id": "Cognitive Radio." },
  { "en": "Apa Fungsi Cognitive Radio (CR)?", "id": "Menggunakan Spektrum Frekuensi Efisien." },
  { "en": "Apa Itu Dynamic Spectrum Access (DSA)?", "id": "Akses Spektrum Dinamis (Oportunistik)." },
  { "en": "Apa Kepanjangan Dari DSA (Dynamic Spectrum Access)?", "id": "Dynamic Spectrum Access." },
  { "en": "Apa Itu Spectrum Sensing?", "id": "Proses Mendeteksi Spektrum Kosong." },
  { "en": "Apa Itu White Space (Spektrum)?", "id": "Spektrum Frekuensi Tidak Terpakai." },
  { "en": "Apa Itu TV White Space (TVWS)?", "id": "Spektrum Frekuensi Siaran TV Kosong." },
  { "en": "Apa Kepanjangan Dari TVWS (TV White Space)?", "id": "TV White Space." },
  { "en": "Apa Itu Visible Light Communication (VLC)?", "id": "Komunikasi Menggunakan Cahaya Tampak." },
  { "en": "Apa Kepanjangan Dari VLC (Visible Light Communication)?", "id": "Visible Light Communication." },
  { "en": "Apa Kepanjangan Dari Li-Fi (Light Fidelity)?", "id": "Light Fidelity." },
  { "en": "Apa Itu Li-Fi (Light Fidelity)?", "id": "VLC (Visible Light Communication) Kecepatan Tinggi." },
  { "en": "Apa Keuntungan Li-Fi (Light Fidelity)?", "id": "Sangat Cepat, Aman, Tanpa Interferensi." },
  { "en": "Apa Kerugian Li-Fi (Light Fidelity)?", "id": "Jangkauan Pendek, Harus Line-of-Sight." },
  { "en": "Apa Itu Quantum Cryptography?", "id": "Kriptografi Berbasis Mekanika Kuantum." },
  { "en": "Apa Itu Quantum Key Distribution (QKD)?", "id": "Distribusi Kunci Kuantum (Sangat Aman)." },
  { "en": "Apa Kepanjangan Dari QKD (Quantum Key Distribution)?", "id": "Quantum Key Distribution." },
  { "en": "Apa Itu Komputasi Kuantum?", "id": "Komputasi Menggunakan Prinsip Kuantum." },
  { "en": "Apa Ancaman Komputasi Kuantum?", "id": "Dapat Memecahkan Kriptografi Klasik (RSA)." },
  { "en": "Apa Itu Post-Quantum Cryptography (PQC)?", "id": "Kriptografi Tahan Serangan Kuantum." },
  { "en": "Apa Kepanjangan Dari PQC (Post-Quantum Cryptography)?", "id": "Post-Quantum Cryptography." },
  { "en": "Apa Itu Throughput Agregat?", "id": "Total Throughput Semua Pengguna." },
  { "en": "Apa Itu Efisiensi Spektral?", "id": "Ukuran Bit Per Detik Per Hertz." },
  { "en": "Apa Satuan Efisiensi Spektral?", "id": "Bit/s/Hz." },
  { "en": "Apa Itu Bit Error Rate (BER)?", "id": "Rasio Jumlah Bit Error." },
  { "en": "Apa Kepanjangan Dari BER (Bit Error Rate)?", "id": "Bit Error Rate." },
  { "en": "Apa Itu Frame Error Rate (FER)?", "id": "Rasio Jumlah Frame Error." },
  { "en": "Apa Kepanjangan Dari FER (Frame Error Rate)?", "id": "Frame Error Rate." },
  { "en": "Apa Itu Packet Error Rate (PER)?", "id": "Rasio Jumlah Packet Error." },
  { "en": "Apa Kepanjangan Dari PER (Packet Error Rate)?", "id": "Packet Error Rate." },
  { "en": "Apa Itu Diagram Konstelasi?", "id": "Visualisasi Sinyal Modulasi Digital." },
  { "en": "Apa Itu Simbol (Modulasi)?", "id": "Representasi Satu Atau Beberapa Bit." },
  { "en": "Apa Itu Symbol Rate?", "id": "Jumlah Simbol Ditransmisikan Per Detik." },
  { "en": "Apa Satuan Symbol Rate?", "id": "Baud." },
  { "en": "Apa Itu In-Phase (I) Component?", "id": "Komponen Sumbu Horizontal Konstelasi." },
  { "en": "Apa Itu Quadrature (Q) Component?", "id": "Komponen Sumbu Vertikal Konstelasi." },
  { "en": "Apa Itu Error Vector Magnitude (EVM)?", "id": "Ukuran Akurasi Sinyal Modulasi." },
  { "en": "Apa Kepanjangan Dari EVM (Error Vector Magnitude)?", "id": "Error Vector Magnitude." },
  { "en": "Apa Itu Inter-Symbol Interference (ISI)?", "id": "Interferensi Antar Simbol Berurutan." },
  { "en": "Apa Kepanjangan Dari ISI (Inter-Symbol Interference)?", "id": "Inter-Symbol Interference." },
  { "en": "Apa Penyebab ISI (Inter-Symbol Interference)?", "id": "Multipath Fading, Bandwidth Terbatas." },
  { "en": "Apa Itu Equalizer (Telekomunikasi)?", "id": "Filter Mengurangi Distorsi Sinyal (ISI)." },
  { "en": "Apa Itu Rake Receiver?", "id": "Penerima Menggabungkan Sinyal Multipath." },
  { "en": "Dimana Rake Receiver Digunakan?", "id": "Jaringan CDMA (Code Division Multiple Access)." },
  { "en": "Apa Itu Orthogonality?", "id": "Sifat Sinyal Tidak Saling Mengganggu." },
  { "en": "Apa Kepanjangan Dari OFDM (Orthogonal Frequency-Division Multiplexing)?", "id": "Orthogonal Frequency-Division Multiplexing." },
  { "en": "Apa Itu OFDM (Orthogonal Frequency-Division Multiplexing)?", "id": "Teknik Modulasi Banyak Sub-carrier." },
  { "en": "Apa Keuntungan OFDM (Orthogonal Frequency-Division Multiplexing)?", "id": "Tahan Terhadap Multipath Fading." },
  { "en": "Dimana OFDM (Orthogonal Frequency-Division Multiplexing) Digunakan?", "id": "Wi-Fi, LTE, 5G, DVB-T." },
  { "en": "Apa Itu Cyclic Prefix (CP)?", "id": "Salinan Akhir Simbol (OFDM)." },
  { "en": "Apa Kepanjangan Dari CP (Cyclic Prefix)?", "id": "Cyclic Prefix." },
  { "en": "Apa Fungsi Cyclic Prefix (CP)?", "id": "Mengatasi ISI (Inter-Symbol Interference) Di OFDM." },
  { "en": "Apa Itu Peak-to-Average Power Ratio (PAPR)?", "id": "Rasio Daya Puncak Rata-Rata." },
  { "en": "Apa Kepanjangan Dari PAPR (Peak-to-Average Power Ratio)?", "id": "Peak-to-Average Power Ratio." },
  { "en": "Apa Masalah PAPR (Peak-to-Average Power Ratio) Tinggi OFDM?", "id": "Membutuhkan Amplifier Linear Mahal." },
  { "en": "Apa Kepanjangan Dari SC-FDMA (Single-Carrier Frequency-Division Multiple Access)?", "id": "Single-Carrier Frequency-Division Multiple Access." },
  { "en": "Apa Itu SC-FDMA (Single-Carrier Frequency-Division Multiple Access)?", "id": "Modifikasi OFDM (PAPR Rendah)." },
  { "en": "Dimana SC-FDMA (Single-Carrier Frequency-Division Multiple Access) Digunakan?", "id": "Uplink Jaringan LTE 4G." },
  { "en": "Apa Itu Kanal Telekomunikasi?", "id": "Media Fisik Transmisi Sinyal." },
  { "en": "Apa Itu Pemodelan Kanal (Channel Modeling)?", "id": "Representasi Matematis Karakteristik Kanal." },
  { "en": "Apa Itu Kanal AWGN (Additive White Gaussian Noise)?", "id": "Model Kanal Ideal (Hanya Noise)." },
  { "en": "Apa Kepanjangan Dari AWGN (Additive White Gaussian Noise)?", "id": "Additive White Gaussian Noise." },
  { "en": "Apa Itu Kanal Fading?", "id": "Model Kanal Dengan Fluktuasi Sinyal." },
  { "en": "Apa Itu Fading Skala Besar?", "id": "Atenuasi Akibat Jarak Hambatan." },
  { "en": "Apa Itu Fading Skala Kecil?", "id": "Fluktuasi Cepat Akibat Multipath." },
  { "en": "Apa Itu Rayleigh Fading?", "id": "Model Fading (Tidak Ada LOS)." },
  { "en": "Apa Itu Rician Fading?", "id": "Model Fading (Ada Komponen LOS)." },
  { "en": "Apa Itu Doppler Shift?", "id": "Pergeseran Frekuensi Akibat Gerakan." },
  { "en": "Apa Itu Doppler Spread?", "id": "Pelebaran Frekuensi Akibat Doppler." },
  { "en": "Apa Itu Coherence Time?", "id": "Waktu Kanal Dianggap Stabil." },
  { "en": "Apa Itu Coherence Bandwidth?", "id": "Rentang Frekuensi Mengalami Fading Serupa." },
  { "en": "Apa Itu Flat Fading?", "id": "Fading Seragam Di Seluruh Bandwidth." },
  { "en": "Apa Itu Frequency Selective Fading?", "id": "Fading Berbeda Di Frekuensi Berbeda." },
  { "en": "Apa Itu Fast Fading?", "id": "Kanal Berubah Cepat (Coherence Time Pendek)." },
  { "en": "Apa Itu Slow Fading?", "id": "Kanal Berubah Lambat (Coherence Time Panjang)." },
  { "en": "Apa Itu Teknik Diversity?", "id": "Mengirim Sinyal Lewat Jalur Berbeda." },
  { "en": "Apa Tujuan Teknik Diversity?", "id": "Melawan Efek Fading." },
  { "en": "Apa Itu Space Diversity?", "id": "Diversity Menggunakan Antena Terpisah." },
  { "en": "Apa Itu Frequency Diversity?", "id": "Diversity Menggunakan Frekuensi Berbeda." },
  { "en": "Apa Itu Time Diversity?", "id": "Diversity Mengirim Ulang Waktu Berbeda." },
  { "en": "Apa Itu Polarization Diversity?", "id": "Diversity Menggunakan Polarisasi Berbeda." },
  { "en": "Apa Itu Teknik Combining?", "id": "Menggabungkan Sinyal Diversity Di Penerima." },
  { "en": "Apa Itu Selection Combining (SC)?", "id": "Memilih Sinyal Terbaik." },
  { "en": "Apa Itu Maximal-Ratio Combining (MRC)?", "id": "Menggabungkan Sinyal (Optimal, Pembobotan)." },
  { "en": "Apa Itu Equal-Gain Combining (EGC)?", "id": "Menggabungkan Sinyal (Tanpa Pembobotan)." },
  { "en": "Apa Itu Information Theory (Teori Informasi)?", "id": "Studi Kuantifikasi Informasi." },
  { "en": "Siapa Bapak Teori Informasi?", "id": "Claude Shannon." },
  { "en": "Apa Itu Entropi (Teori Informasi)?", "id": "Ukuran Ketidakpastian Informasi." },
  { "en": "Apa Itu Source Coding?", "id": "Proses Kompresi Data Efisien." },
  { "en": "Apa Itu Channel Coding?", "id": "Proses Penambahan Redundansi Error." },
  { "en": "Apa Tujuan Channel Coding?", "id": "Deteksi Koreksi Kesalahan Transmisi." },
  { "en": "Apa Itu Kapasitas Kanal (Channel Capacity)?", "id": "Laju Data Maksimal Tanpa Error." },
  { "en": "Apa Itu Kode Hamming (Hamming Code)?", "id": "Kode Linear Mendeteksi Mengoreksi Error." },
  { "en": "Apa Itu Jarak Hamming (Hamming Distance)?", "id": "Jumlah Posisi Bit Yang Berbeda." },
  { "en": "Apa Itu Parity Check (Pemeriksaan Paritas)?", "id": "Metode Deteksi Error Sederhana." },
  { "en": "Apa Itu Paritas Ganjil (Odd Parity)?", "id": "Jumlah Bit 1 Harus Ganjil." },
  { "en": "Apa Itu Paritas Genap (Even Parity)?", "id": "Jumlah Bit 1 Harus Genap." },
  { "en": "Apa Itu Blok Kode (Block Code)?", "id": "Kode Error Berbasis Blok Data." },
  { "en": "Apa Itu Kode Konvolusional (Convolutional Code)?", "id": "Kode Error Berbasis Aliran Data." },
  { "en": "Apa Itu Viterbi Algorithm?", "id": "Algoritma Dekode Kode Konvolusional." },
  { "en": "Apa Kepanjangan Dari RS (Reed-Solomon) Code?", "id": "Reed-Solomon Code." },
  { "en": "Apa Itu RS (Reed-Solomon) Code?", "id": "Kode Koreksi Error Kuat (Burst Error)." },
  { "en": "Dimana RS (Reed-Solomon) Code Digunakan?", "id": "CD, DVD, QR Code, DVB." },
  { "en": "Apa Itu Turbo Code?", "id": "Kode Koreksi Error Kinerja Tinggi." },
  { "en": "Apa Kepanjangan Dari LDPC (Low-Density Parity-Check) Code?", "id": "Low-Density Parity-Check Code." },
  { "en": "Apa Itu LDPC (Low-Density Parity-Check) Code?", "id": "Kode Error Sangat Efisien (Mirip Turbo)." },
  { "en": "Dimana LDPC (Low-Density Parity-Check) Code Digunakan?", "id": "Wi-Fi 6, 5G, DVB-S2." },
  { "en": "Apa Itu Interleaving?", "id": "Teknik Menyebar Bit Melawan Burst Error." },
  { "en": "Apa Itu Burst Error?", "id": "Kesalahan Data Berurutan (Blok)." },
  { "en": "Apa Itu Random Error?", "id": "Kesalahan Data Acak Terisolasi." },
  { "en": "Apa Itu Automatic Repeat Request (ARQ)?", "id": "Meminta Ulang Transmisi Data Error." },
  { "en": "Apa Itu Hybrid ARQ (HARQ)?", "id": "Gabungan ARQ Dan FEC." },
  { "en": "Apa Kepanjangan Dari HARQ (Hybrid Automatic Repeat Request)?", "id": "Hybrid Automatic Repeat Request." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) Congestion Control?", "id": "Mekanisme TCP Mengatur Kepadatan Jaringan." },
  { "en": "Apa Itu Slow Start (TCP)?", "id": "Tahap Awal Peningkatan Pengiriman TCP." },
  { "en": "Apa Itu Congestion Avoidance (TCP)?", "id": "Tahap Pengurangan Peningkatan (Linear)." },
  { "en": "Apa Itu Congestion Window (TCP)?", "id": "Ukuran Data Boleh Dikirim (Kontrol Kepadatan)." },
  { "en": "Apa Itu Fast Retransmit (TCP)?", "id": "Kirim Ulang Paket Cepat (3 Duplikat ACK)." },
  { "en": "Apa Itu Fast Recovery (TCP)?", "id": "Pemulihan Cepat Setelah Packet Loss." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) Reno?", "id": "Versi TCP Implementasi Fast Retransmit." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) Tahoe?", "id": "Versi TCP (Slow Start Saat Loss)." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) Vegas?", "id": "Versi TCP (Deteksi Kepadatan Awal)." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) CUBIC?", "id": "Algoritma Kontrol Kepadatan Default Linux." },
  { "en": "Apa Kepanjangan Dari BBR (Bottleneck Bandwidth and Round-trip propagation time)?", "id": "Bottleneck Bandwidth Round-trip propagation time." },
  { "en": "Apa Itu BBR (Bottleneck Bandwidth and Round-trip propagation time)?", "id": "Algoritma Kontrol Kepadatan Google." },
  { "en": "Apa Kepanjangan Dari RTT (Round Trip Time)?", "id": "Round Trip Time." },
  { "en": "Apa Itu RTT (Round Trip Time)?", "id": "Waktu Paket Pergi Pulang." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) Keepalive?", "id": "Sinyal Pengecekan Koneksi TCP Tetap." },
  { "en": "Apa Itu Silly Window Syndrome (SWS)?", "id": "Masalah Kinerja TCP (Window Kecil)." },
  { "en": "Apa Kepanjangan Dari SWS (Silly Window Syndrome)?", "id": "Silly Window Syndrome." },
  { "en": "Apa Itu Nagle Algorithm?", "id": "Algoritma TCP Mengurangi Paket Kecil." },
  { "en": "Apa Itu TCP (Transmission Control Protocol) MSS (Maximum Segment Size)?", "id": "Ukuran Payload TCP Maksimal." },
  { "en": "Apa Kepanjangan Dari MSS (Maximum Segment Size)?", "id": "Maximum Segment Size." },
  { "en": "Apa Beda MSS (Maximum Segment Size) Dan MTU (Maximum Transmission Unit)?", "id": "MSS Lapis 4, MTU Lapis 2." },
  { "en": "Apa Kepanjangan Dari IGMP (Internet Group Management Protocol)?", "id": "Internet Group Management Protocol." },
  { "en": "Apa Fungsi IGMP (Internet Group Management Protocol)?", "id": "Mengelola Keanggotaan Grup Multicast." },
  { "en": "Apa Itu IGMP (Internet Group Management Protocol) Snooping?", "id": "Fitur Switch Mengintip Pesan IGMP." },
  { "en": "Apa Tujuan IGMP (Internet Group Management Protocol) Snooping?", "id": "Membatasi Trafik Multicast (Efisien)." },
  { "en": "Apa Itu Protokol PIM (Protocol Independent Multicast)?", "id": "Protokol Routing Multicast." },
  { "en": "Apa Kepanjangan Dari PIM (Protocol Independent Multicast)?", "id": "Protocol Independent Multicast." },
  { "en": "Apa Itu PIM (Protocol Independent Multicast) Dense Mode?", "id": "Mode PIM (Flood And Prune)." },
  { "en": "Apa Itu PIM (Protocol Independent Multicast) Sparse Mode?", "id": "Mode PIM (Join Eksplisit)." },
  { "en": "Apa Kepanjangan Dari MSDP (Multicast Source Discovery Protocol)?", "id": "Multicast Source Discovery Protocol." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) Lease Time?", "id": "Durasi Penyewaan Alamat IP DHCP." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) Offer?", "id": "Pesan Tawaran Alamat IP DHCP." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) Discover?", "id": "Pesan Klien Mencari Server DHCP." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) Request?", "id": "Pesan Klien Meminta Alamat IP." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) ACK (Acknowledge)?", "id": "Pesan Konfirmasi Alamat IP DHCP." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) NAK (Negative Acknowledge)?", "id": "Pesan Penolakan Alamat IP DHCP." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) Release?", "id": "Pesan Klien Melepas Alamat IP." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) Relay Agent?", "id": "Meneruskan Permintaan DHCP Antar Jaringan." },
  { "en": "Apa Fungsi Opsi DHCP (Dynamic Host Configuration Protocol)?", "id": "Memberikan Konfigurasi Tambahan (Gateway, DNS)." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) Spoofing?", "id": "Serangan Server DHCP Palsu." },
  { "en": "Apa Itu DHCP (Dynamic Host Configuration Protocol) Snooping?", "id": "Fitur Keamanan Switch Anti Spoofing." },
  { "en": "Apa Itu ICMP (Internet Control Message Protocol) Echo Request?", "id": "Pesan Ping Meminta Balasan." },
  { "en": "Apa Itu ICMP (Internet Control Message Protocol) Echo Reply?", "id": "Pesan Balasan Ping." },
  { "en": "Apa Itu ICMP (Internet Control Message Protocol) Destination Unreachable?", "id": "Pesan Error Tujuan Tidak Terjangkau." },
  { "en": "Apa Itu ICMP (Internet Control Message Protocol) Time Exceeded?", "id": "Pesan Error (TTL Habis)." },
  { "en": "Apa Fungsi ICMP (Internet Control Message Protocol) Redirect?", "id": "Pesan Menginformasikan Rute Lebih Baik." },
  { "en": "Apa Itu Smurf Attack?", "id": "Serangan DDoS Menggunakan ICMP." },
  { "en": "Apa Itu Ping Flood?", "id": "Serangan DoS Menggunakan Ping Berlebihan." },
  { "en": "Apa Itu Ping of Death?", "id": "Serangan DoS Paket ICMP Besar." },
  { "en": "Apa Itu IP (Internet Protocol) Header Checksum?", "id": "Verifikasi Integritas Header IPV4." },
  { "en": "Apakah IPV6 (Internet Protocol Version 6) Memiliki Header Checksum?", "id": "Tidak, Dihapus Untuk Efisiensi." },
  { "en": "Apa Itu Traffic Class (IPV6 Header)?", "id": "Mirip TOS/DSCP Di IPV4 (Untuk QoS)." },
  { "en": "Apa Itu Flow Label (IPV6 Header)?", "id": "Menandai Aliran Paket (Flow) Tertentu." },
  { "en": "Apa Itu Payload Length (IPV6 Header)?", "id": "Panjang Data (Payload) Paket IPV6." },
  { "en": "Apa Itu Next Header (IPV6 Header)?", "id": "Menunjukkan Jenis Header Berikutnya." },
  { "en": "Apa Itu Hop Limit (IPV6 Header)?", "id": "Fungsi Sama Seperti TTL Di IPV4." },
  { "en": "Apa Itu Extension Headers (IPV6)?", "id": "Header Tambahan Opsional Di IPV6." },
  { "en": "Apa Kepanjangan Dari ATM (Asynchronous Transfer Mode)?", "id": "Asynchronous Transfer Mode." },
  { "en": "Apa Itu ATM (Asynchronous Transfer Mode)?", "id": "Teknologi Jaringan Berbasis Sel (Cell)." },
  { "en": "Apa Itu Sel (Cell) ATM?", "id": "Paket Data Ukuran Tetap (53 Byte)." },
  { "en": "Apa Keuntungan Ukuran Sel Tetap?", "id": "Latensi Jitter Dapat Diprediksi." },
  { "en": "Apa Kepanjangan Dari VPI (Virtual Path Identifier)?", "id": "Virtual Path Identifier." },
  { "en": "Apa Kepanjangan Dari VCI (Virtual Channel Identifier)?", "id": "Virtual Channel Identifier." },
  { "en": "Apa Fungsi VPI/VCI (Virtual Path Identifier/Virtual Channel Identifier)?", "id": "Identifikasi Sirkuit Virtual ATM." },
  { "en": "Apa Itu Store-and-Forward Switching?", "id": "Switch Menerima Penuh Frame." },
  { "en": "Apa Itu Cut-Through Switching?", "id": "Switch Meneruskan Frame (Baca Alamat)." },
  { "en": "Apa Itu Fragment-Free Switching?", "id": "Modifikasi Cut-Through (Baca 64 Byte)." },
  { "en": "Mana Mode Switching Tercepat?", "id": "Cut-Through." },
  { "en": "Mana Mode Switching Paling Andal?", "id": "Store-and-Forward (Mendeteksi Error)." },
  { "en": "Apa Itu Cell Breathing (Seluler)?", "id": "Perubahan Ukuran Sel (CDMA)." },
  { "en": "Apa Itu Soft Handover?", "id": "Perpindahan Antar Sel (Make-Before-Break)." },
  { "en": "Dimana Soft Handover Digunakan?", "id": "Jaringan CDMA (Code Division Multiple Access)." },
  { "en": "Apa Itu Hard Handover?", "id": "Perpindahan Antar Sel (Break-Before-Make)." },
  { "en": "Dimana Hard Handover Digunakan?", "id": "Jaringan GSM, LTE." },
  { "en": "Apa Itu VPN (Virtual Private Network) Remote Access?", "id": "Menghubungkan Pengguna Individu Jarak Jauh." },
  { "en": "Apa Itu VPN (Virtual Private Network) Site-to-Site?", "id": "Menghubungkan Dua Jaringan (Kantor Cabang)." },
  { "en": "Apa Itu VPN (Virtual Private Network) Concentrator?", "id": "Perangkat Keras VPN Skala Besar." },
  { "en": "Apa Itu Split Tunneling (VPN)?", "id": "Membagi Trafik Internet VPN Non-VPN." },
  { "en": "Apa Keuntungan Split Tunneling?", "id": "Efisiensi Bandwidth, Akses Lokal." },
  { "en": "Apa Risiko Split Tunneling?", "id": "Potensi Celah Keamanan." },
  { "en": "Apa Itu Full Tunneling (VPN)?", "id": "Semua Trafik Melewati VPN." },
  { "en": "Apa Keuntungan Full Tunneling?", "id": "Keamanan Maksimal, Semua Terenkripsi." },
  { "en": "Apa Itu Dynamic Multipoint VPN (DMVPN)?", "id": "Solusi VPN Skalabel (Cisco)." },
  { "en": "Apa Kepanjangan Dari DMVPN (Dynamic Multipoint VPN)?", "id": "Dynamic Multipoint Virtual Private Network." },
  { "en": "Apa Kepanjangan Dari mGRE (Multipoint GRE)?", "id": "Multipoint Generic Routing Encapsulation." },
  { "en": "Apa Kepanjangan Dari NHRP (Next Hop Resolution Protocol)?", "id": "Next Hop Resolution Protocol." },
  { "en": "Apa Fungsi NHRP (Next Hop Resolution Protocol)?", "id": "Memetakan Alamat Tunnel Ke Fisik." },
  { "en": "Apa Itu GetVPN?", "id": "Solusi VPN Tanpa Tunnel (Cisco)." },
  { "en": "Apa Itu MACsec (Media Access Control Security)?", "id": "Enkripsi Lapis 2 (Ethernet)." },
  { "en": "Apa Kepanjangan Dari MACsec (Media Access Control Security)?", "id": "Media Access Control Security." },
  { "en": "Apa Beda IPsec (Internet Protocol Security) Dan MACsec?", "id": "IPsec Lapis 3, MACsec Lapis 2." },
  { "en": "Apa Itu Port Security (Switch)?", "id": "Membatasi Alamat MAC Pada Port." },
  { "en": "Apa Fungsi Port Security?", "id": "Mencegah Akses Perangkat Ilegal." },
  { "en": "Apa Itu Sticky MAC Address?", "id": "Port Security Belajar MAC Otomatis." },
  { "en": "Apa Itu Violation Mode (Port Security)?", "id": "Tindakan Saat Pelanggaran (Shutdown, Restrict)." },
  { "en": "Apa Kepanjangan Dari DAI (Dynamic ARP Inspection)?", "id": "Dynamic ARP Inspection." },
  { "en": "Apa Fungsi DAI (Dynamic ARP Inspection)?", "id": "Mencegah Serangan ARP Spoofing." },
  { "en": "Apa Itu ARP Spoofing (Poisoning)?", "id": "Serangan Memalsukan Alamat MAC ARP." },
  { "en": "Apa Itu IP Source Guard?", "id": "Fitur Keamanan Anti IP Spoofing." },
  { "en": "Apa Itu Control Plane Policing (CoPP)?", "id": "Membatasi Trafik Ke CPU Router." },
  { "en": "Apa Kepanjangan Dari CoPP (Control Plane Policing)?", "id": "Control Plane Policing." },
  { "en": "Apa Itu Control Plane?", "id": "Bagian Jaringan Mengatur (Routing)." },
  { "en": "Apa Itu Data Plane?", "id": "Bagian Jaringan Meneruskan Paket." },
  { "en": "Apa Itu Management Plane?", "id": "Bagian Jaringan Mengelola (SSH, SNMP)." },
  { "en": "Apa Itu Bridge (Jaringan)?", "id": "Perangkat Lapis 2 Penghubung Segmen." },
  { "en": "Apa Itu Transparent Bridge?", "id": "Bridge Bekerja Otomatis (Belajar MAC)." },
  { "en": "Apa Itu Source Route Bridge?", "id": "Bridge (Rute Ditentukan Pengirim)." },
  { "en": "Apa Beda Switch Dan Bridge?", "id": "Switch Multi-Port Bridge Cepat." },
  { "en": "Apa Itu Broadcast Domain?", "id": "Area Jaringan (Broadcast Tersebar)." },
  { "en": "Bagaimana Router Membatasi Broadcast Domain?", "id": "Setiap Interface Router Beda Domain." },
  { "en": "Apa Itu Collision Domain?", "id": "Area Jaringan (Tabrakan Data Terjadi)." },
  { "en": "Bagaimana Switch Membatasi Collision Domain?", "id": "Setiap Port Switch Beda Domain." },
  { "en": "Hub Beroperasi Di Lapis Berapa?", "id": "Lapis 1 (Fisik)." },
  { "en": "Switch (L2) Beroperasi Lapis Berapa?", "id": "Lapis 2 (Data Link)." },
  { "en": "Router Beroperasi Di Lapis Berapa?", "id": "Lapis 3 (Jaringan)." },
  { "en": "Switch (L3) Beroperasi Lapis Berapa?", "id": "Lapis 3 (Jaringan)." },
  { "en": "Apa Itu Broadcast Address (MAC)?", "id": "Alamat MAC (FF:FF:FF:FF:FF:FF)." },
  { "en": "Apa Itu Multicast Address (MAC)?", "id": "Alamat MAC Dimulai (01:00:5E)." },
  { "en": "Apa Itu Unicast Address (MAC)?", "id": "Alamat MAC Unik Satu Perangkat." },
  { "en": "Apa Kepanjangan Dari OUI (Organizationally Unique Identifier)?", "id": "Organizationally Unique Identifier." },
  { "en": "Apa Itu OUI (Organizationally Unique Identifier)?", "id": "Tiga Byte Pertama MAC Address." },
  { "en": "Siapa Yang Mengatur OUI (Organizationally Unique Identifier)?", "id": "IEEE (Institute of Electrical Electronics Engineers)." },
  { "en": "Apa Itu Link Aggregation (LAG)?", "id": "Menggabungkan Beberapa Port Fisik." },
  { "en": "Apa Kepanjangan Dari LAG (Link Aggregation)?", "id": "Link Aggregation." },
  { "en": "Apa Tujuan Link Aggregation?", "id": "Redundansi, Peningkatan Bandwidth." },
  { "en": "Apa Kepanjangan Dari LACP (Link Aggregation Control Protocol)?", "id": "Link Aggregation Control Protocol." },
  { "en": "Apa Fungsi LACP (Link Aggregation Control Protocol)?", "id": "Protokol Negosiasi LAG Otomatis." },
  { "en": "Apa Kepanjangan Dari PAgP (Port Aggregation Protocol)?", "id": "Port Aggregation Protocol." },
  { "en": "Apa Itu PAgP (Port Aggregation Protocol)?", "id": "Protokol LAG Milik Cisco." },
  { "en": "Apa Itu EtherChannel?", "id": "Nama Teknologi LAG Cisco." },
  { "en": "Apa Kepanjangan Dari VRRP (Virtual Router Redundancy Protocol)?", "id": "Virtual Router Redundancy Protocol." },
  { "en": "Apa Fungsi VRRP (Virtual Router Redundancy Protocol)?", "id": "Redundansi Gateway (Router Cadangan)." },
  { "en": "Apa Kepanjangan Dari HSRP (Hot Standby Router Protocol)?", "id": "Hot Standby Router Protocol." },
  { "en": "Apa Fungsi HSRP (Hot Standby Router Protocol)?", "id": "Protokol Redundansi Gateway (Cisco)." },
  { "en": "Apa Kepanjangan Dari GLBP (Gateway Load Balancing Protocol)?", "id": "Gateway Load Balancing Protocol." },
  { "en": "Apa Fungsi GLBP (Gateway Load Balancing Protocol)?", "id": "Redundansi Dan Load Balancing Gateway." },
  { "en": "Apa Itu First Hop Redundancy Protocol (FHRP)?", "id": "Grup Protokol (VRRP, HSRP, GLBP)." },
  { "en": "Apa Kepanjangan Dari FHRP (First Hop Redundancy Protocol)?", "id": "First Hop Redundancy Protocol." },
  { "en": "Apa Itu Active Router (HSRP)?", "id": "Router Utama Meneruskan Trafik." },
  { "en": "Apa Itu Standby Router (HSRP)?", "id": "Router Cadangan Mengambil Alih." },
  { "en": "Apa Itu Virtual IP Address (FHRP)?", "id": "Alamat IP Gateway Dibagikan." },
  { "en": "Apa Itu Virtual MAC Address (FHRP)?", "id": "Alamat MAC Gateway Dibagikan." },
  { "en": "Apa Itu Jaringan Kampus (Campus Network)?", "id": "Jaringan Area Luas Skala Kampus." },
  { "en": "Apa Itu Model Tiga Lapis Cisco?", "id": "Core, Distribution, Access." },
  { "en": "Apa Itu Lapis Core (Core Layer)?", "id": "Lapis Inti Jaringan (Kecepatan Tinggi)." },
  { "en": "Apa Fungsi Lapis Core?", "id": "Backbone Jaringan, Switching Cepat." },
  { "en": "Apa Itu Lapis Distribusi (Distribution Layer)?", "id": "Lapis Tengah (Agregasi, Kebijakan)." },
  { "en": "Apa Fungsi Lapis Distribusi?", "id": "Routing Antar VLAN, ACL, QoS." },
  { "en": "Apa Itu Lapis Akses (Access Layer)?", "id": "Lapis Tepi (Koneksi Pengguna)." },
  { "en": "Apa Fungsi Lapis Akses?", "id": "Konektivitas Perangkat, Port Security, PoE." },
  { "en": "Apa Itu Collapsed Core Design?", "id": "Desain Jaringan (Core Distribusi Digabung)." },
  { "en": "Kapan Collapsed Core Digunakan?", "id": "Jaringan Skala Kecil Menengah." },
  { "en": "Apa Itu Software-Defined Access (SD-Access)?", "id": "Arsitektur Jaringan Otomatis (Cisco)." },
  { "en": "Apa Kepanjangan Dari SD-Access (Software-Defined Access)?", "id": "Software-Defined Access." },
  { "en": "Apa Itu Fabric (SD-Access)?", "id": "Infrastruktur Jaringan Terpadu." },
  { "en": "Apa Itu Underlay Network?", "id": "Infrastruktur Fisik (Router, Switch)." },
  { "en": "Apa Itu Overlay Network?", "id": "Jaringan Virtual Di Atas Underlay." },
  { "en": "Apa Kepanjangan Dari VXLAN (Virtual Extensible LAN)?", "id": "Virtual Extensible LAN." },
  { "en": "Apa Fungsi VXLAN (Virtual Extensible LAN)?", "id": "Protokol Overlay (Skalabilitas VLAN)." },
  { "en": "Apa Itu LISP (Locator/ID Separation Protocol)?", "id": "Protokol Pemisah Identitas Lokasi." },
  { "en": "Apa Kepanjangan Dari LISP (Locator/ID Separation Protocol)?", "id": "Locator/ID Separation Protocol." },
  { "en": "Apa Kepanjangan Dari SD-WAN (Software-Defined Wide Area Network)?", "id": "Software-Defined Wide Area Network." },
  { "en": "Apa Itu SD-WAN (Software-Defined Wide Area Network)?", "id": "WAN Yang Dikelola Perangkat Lunak." },
  { "en": "Apa Keuntungan SD-WAN (Software-Defined Wide Area Network)?", "id": "Fleksibel, Biaya Efisien, Terpusat." },
  { "en": "Apa Itu vEdge (SD-WAN)?", "id": "Router SD-WAN Cisco (Viptela)." },
  { "en": "Apa Itu cEdge (SD-WAN)?", "id": "Router SD-WAN Cisco (IOS-XE)." },
  { "en": "Apa Itu vManage (SD-WAN)?", "id": "Sistem Manajemen Terpusat (GUI)." },
  { "en": "Apa Itu vBond (SD-WAN)?", "id": "Orkestrator Awal Jaringan SD-WAN." },
  { "en": "Apa Itu vSmart (SD-WAN)?", "id": "Controller (Control Plane) SD-WAN." },
  { "en": "Apa Kepanjangan Dari OMP (Overlay Management Protocol)?", "id": "Overlay Management Protocol." },
  { "en": "Apa Fungsi OMP (Overlay Management Protocol)?", "id": "Protokol Control Plane SD-WAN Viptela." },
  { "en": "Apa Itu Zero Touch Provisioning (ZTP)?", "id": "Konfigurasi Perangkat Otomatis (Tanpa Sentuh)." },
  { "en": "Apa Kepanjangan Dari ZTP (Zero Touch Provisioning)?", "id": "Zero Touch Provisioning." },
  { "en": "Apa Itu Network Automation (Otomasi Jaringan)?", "id": "Otomatisasi Tugas Konfigurasi Jaringan." },
  { "en": "Apa Itu Ansible?", "id": "Alat Otomasi (Push Model)." },
  { "en": "Apa Itu Puppet?", "id": "Alat Otomasi (Pull Model)." },
  { "en": "Apa Itu Chef?", "id": "Alat Otomasi (Pull Model)." },
  { "en": "Apa Itu SaltStack?", "id": "Alat Otomasi (Push Pull)." },
  { "en": "Apa Itu NETCONF (Network Configuration Protocol)?", "id": "Protokol Konfigurasi Jaringan Standar." },
  { "en": "Apa Kepanjangan Dari NETCONF (Network Configuration Protocol)?", "id": "Network Configuration Protocol." },
  { "en": "Apa Itu RESTCONF (REST Configuration Protocol)?", "id": "Protokol Konfigurasi Berbasis REST API." },
  { "en": "Apa Kepanjangan Dari RESTCONF (REST Configuration Protocol)?", "id": "REST Configuration Protocol." },
  { "en": "Apa Itu YANG (Yet Another Next Generation)?", "id": "Model Bahasa Pemodelan Data Jaringan." },
  { "en": "Apa Kepanjangan Dari YANG (Yet Another Next Generation)?", "id": "Yet Another Next Generation." },
  { "en": "Apa Fungsi YANG (Yet Another Next Generation)?", "id": "Mendefinisikan Struktur Data (NETCONF/RESTCONF)." },
  { "en": "Apa Itu JSON (JavaScript Object Notation)?", "id": "Format Data Ringan (Otomasi)." },
  { "en": "Apa Itu XML (Extensible Markup Language)?", "id": "Format Data Berbasis Teks (Otomasi)." },
  { "en": "Apa Itu YAML (YAML Ain't Markup Language)?", "id": "Format Data Mudah Dibaca Manusia." },
  { "en": "Apa Itu Jinja2?", "id": "Mesin Templat (Pembuatan Konfigurasi)." },
  { "en": "Apa Itu Python?", "id": "Bahasa Pemrograman Populer Otomasi Jaringan." },
  { "en": "Apa Itu Napalm?", "id": "Library Python Abstraksi Jaringan Multi-Vendor." },
  { "en": "Apa Itu Netmiko?", "id": "Library Python Otomatisasi SSH." },
  { "en": "Apa Itu Git?", "id": "Sistem Kontrol Versi (Manajemen Kode)." },
  { "en": "Apa Itu GitHub?", "id": "Platform Hosting Kode Git." },
  { "en": "Apa Kepanjangan Dari CI/CD (Continuous Integration/Continuous Deployment)?", "id": "Continuous Integration/Continuous Deployment." },
  { "en": "Apa Itu CI/CD (Continuous Integration/Continuous Deployment)?", "id": "Praktik Otomatisasi Siklus Rilis." },
  { "en": "Apa Itu Jenkins?", "id": "Alat CI/CD Populer." },
  { "en": "Apa Itu Docker?", "id": "Platform Kontainerisasi Aplikasi." },
  { "en": "Apa Itu Kontainer (Container)?", "id": "Paket Perangkat Lunak Ringan Terisolasi." },
  { "en": "Apa Itu Kubernetes?", "id": "Platform Orkestrasi Kontainer." },
  { "en": "Apa Beda Kontainer Dan VM (Virtual Machine)?", "id": "Kontainer Berbagi OS, VM Punya OS." },
  { "en": "Apa Itu Hypervisor Tipe 1?", "id": "Berjalan Langsung Di Perangkat Keras." },
  { "en": "Apa Itu Hypervisor Tipe 2?", "id": "Berjalan Di Atas Sistem Operasi." },
  { "en": "Sebutkan Contoh Hypervisor Tipe 1?", "id": "VMware ESXi, KVM, Hyper-V." },
  { "en": "Sebutkan Contoh Hypervisor Tipe 2?", "id": "VirtualBox, VMware Workstation." },
  { "en": "Apa Itu Cloud Computing?", "id": "Layanan Komputasi Lewat Internet." },
  { "en": "Apa Itu Public Cloud?", "id": "Cloud Dimiliki Pihak Ketiga (AWS, Azure)." },
  { "en": "Apa Itu Private Cloud?", "id": "Cloud Dikelola Internal Satu Organisasi." },
  { "en": "Apa Itu Hybrid Cloud?", "id": "Gabungan Public Cloud Dan Private Cloud." },
  { "en": "Apa Itu Multi-Cloud?", "id": "Menggunakan Lebih Dari Satu Public Cloud." },
  { "en": "Apa Kepanjangan Dari AWS (Amazon Web Services)?", "id": "Amazon Web Services." },
  { "en": "Apa Kepanjangan Dari GCP (Google Cloud Platform)?", "id": "Google Cloud Platform." },
  { "en": "Apa Itu Microsoft Azure?", "id": "Platform Public Cloud Microsoft." },
  { "en": "Apa Kepanjangan Dari VPC (Virtual Private Cloud)?", "id": "Virtual Private Cloud." },
  { "en": "Apa Itu VPC (Virtual Private Cloud)?", "id": "Jaringan Virtual Terisolasi Di Cloud." },
  { "en": "Apa Itu Region (Cloud)?", "id": "Lokasi Geografis Fisik Data Center." },
  { "en": "Apa Itu Availability Zone (AZ)?", "id": "Data Center Terisolasi Dalam Satu Region." },
  { "en": "Apa Itu Arsitektur Data Center?", "id": "Desain Infrastruktur Fisik Data Center." },
  { "en": "Apa Itu Top-of-Rack (ToR) Switch?", "id": "Switch Di Atas Rak Server." },
  { "en": "Apa Kepanjangan Dari ToR (Top-of-Rack)?", "id": "Top-of-Rack." },
  { "en": "Apa Itu End-of-Row (EoR) Switch?", "id": "Switch Di Ujung Barisan Rak." },
  { "en": "Apa Kepanjangan Dari EoR (End-of-Row)?", "id": "End-of-Row." },
  { "en": "Apa Itu Arsitektur Spine-Leaf?", "id": "Arsitektur Jaringan Data Center Modern." },
  { "en": "Apa Itu Spine Switch?", "id": "Switch Core Dalam Arsitektur Spine-Leaf." },
  { "en": "Apa Itu Leaf Switch?", "id": "Switch Akses (ToR) Spine-Leaf." },
  { "en": "Apa Keuntungan Spine-Leaf?", "id": "Latensi Rendah, Skalabel, Non-Blocking." },
  { "en": "Apa Itu East-West Traffic?", "id": "Trafik Antar Server Data Center." },
  { "en": "Apa Itu North-South Traffic?", "id": "Trafik Masuk Keluar Data Center." },
  { "en": "Arsitektur Apa Untuk East-West Traffic?", "id": "Spine-Leaf." },
  { "en": "Apa Kepanjangan Dari ACI (Application Centric Infrastructure)?", "id": "Application Centric Infrastructure." },
  { "en": "Apa Itu ACI (Application Centric Infrastructure)?", "id": "Solusi SDN Data Center Cisco." },
  { "en": "Apa Itu APIC (Application Policy Infrastructure Controller)?", "id": "Controller Utama Cisco ACI." },
  { "en": "Apa Kepanjangan Dari NSX (Network Virtualization Platform)?", "id": "VMware Network Virtualization Platform." },
  { "en": "Apa Itu VMware NSX?", "id": "Solusi Virtualisasi Jaringan (VMware)." },
  { "en": "Apa Itu Jaringan Overlay?", "id": "Jaringan Virtual Di Atas Jaringan Fisik." },
  { "en": "Apa Itu Jaringan Underlay?", "id": "Jaringan Fisik (Dasar)." },
  { "en": "Apa Kepanjangan Dari BGP (Border Gateway Protocol) EVPN (Ethernet VPN)?", "id": "Border Gateway Protocol Ethernet VPN." },
  { "en": "Apa Itu BGP (Border Gateway Protocol) EVPN (Ethernet VPN)?", "id": "Protokol Overlay Menggunakan BGP VXLAN." },
  { "en": "Apa Kepanjangan Dari SAN (Storage Area Network)?", "id": "Storage Area Network." },
  { "en": "Apa Itu SAN (Storage Area Network)?", "id": "Jaringan Khusus Penyimpanan Data." },
  { "en": "Apa Kepanjangan Dari NAS (Network-Attached Storage)?", "id": "Network-Attached Storage." },
  { "en": "Apa Itu NAS (Network-Attached Storage)?", "id": "Penyimpanan Data Terhubung Jaringan." },
  { "en": "Apa Beda SAN (Storage Area Network) Dan NAS (Network-Attached Storage)?", "id": "SAN Berbasis Blok, NAS Berbasis File." },
  { "en": "Apa Itu Fibre Channel (FC)?", "id": "Protokol Kecepatan Tinggi Untuk SAN." },
  { "en": "Apa Kepanjangan Dari FC (Fibre Channel)?", "id": "Fibre Channel." },
  { "en": "Apa Itu FCoE (Fibre Channel over Ethernet)?", "id": "Fibre Channel Melalui Jaringan Ethernet." },
  { "en": "Apa Kepanjangan Dari FCoE (Fibre Channel over Ethernet)?", "id": "Fibre Channel over Ethernet." },
  { "en": "Apa Itu iSCSI (Internet Small Computer System Interface)?", "id": "Protokol SAN Berbasis IP." },
  { "en": "Apa Kepanjangan Dari iSCSI (Internet Small Computer System Interface)?", "id": "Internet Small Computer System Interface." },
  { "en": "Apa Itu Zoning (SAN)?", "id": "Membatasi Akses Antara Server Storage." },
  { "en": "Apa Kepanjangan Dari WWN (World Wide Name)?", "id": "World Wide Name." },
  { "en": "Apa Itu WWN (World Wide Name)?", "id": "Alamat Unik Perangkat Fibre Channel." },
  { "en": "Apa Itu Infiniband?", "id": "Standar Komunikasi Kecepatan Sangat Tinggi." },
  { "en": "Dimana Infiniband Digunakan?", "id": "High-Performance Computing (HPC)." },
  { "en": "Apa Kepanjangan Dari HPC (High-Performance Computing)?", "id": "High-Performance Computing." },
  { "en": "Apa Kepanjangan Dari PUE (Power Usage Effectiveness)?", "id": "Power Usage Effectiveness." },
  { "en": "Apa Itu PUE (Power Usage Effectiveness)?", "id": "Metrik Efisiensi Energi Data Center." },
  { "en": "Apa Itu Hot Aisle/Cold Aisle?", "id": "Desain Aliran Udara Data Center." },
  { "en": "Apa Itu CRAC (Computer Room Air Conditioning)?", "id": "Pendingin Udara Ruang Komputer." },
  { "en": "Apa Kepanjangan Dari CRAC (Computer Room Air Conditioning)?", "id": "Computer Room Air Conditioning." },
  { "en": "Apa Itu Liquid Cooling (Pendingin Cairan)?", "id": "Pendinginan Komponen Menggunakan Cairan." },
  { "en": "Apa Itu Telemetry?", "id": "Pengumpulan Data Jarak Jauh (Monitoring)." },
  { "en": "Apa Itu Model-Driven Telemetry?", "id": "Telemetri Berbasis Model Data (YANG)." },
  { "en": "Apa Itu gNMI (gRPC Network Management Interface)?", "id": "Protokol Manajemen Jaringan Google." },
  { "en": "Apa Kepanjangan Dari gNMI (gRPC Network Management Interface)?", "id": "gRPC Network Management Interface." },
  { "en": "Apa Kepanjangan Dari gRPC (gRPC Remote Procedure Calls)?", "id": "gRPC Remote Procedure Calls." },
  { "en": "Apa Itu gRPC (gRPC Remote Procedure Calls)?", "id": "Framework RPC Modern Kinerja Tinggi." },
  { "en": "Apa Itu Protocol Buffers (Protobuf)?", "id": "Format Serialisasi Data Google (Efisien)." },
  { "en": "Apa Itu OpenConfig?", "id": "Inisiatif Model Data Jaringan Vendor-Neutral." },
  { "en": "Apa Itu OpenFlow?", "id": "Protokol Komunikasi Controller Switch SDN." },
  { "en": "Apa Itu ONF (Open Networking Foundation)?", "id": "Organisasi Standar SDN NFV." },
  { "en": "Apa Kepanjangan Dari ONF (Open Networking Foundation)?", "id": "Open Networking Foundation." },
  { "en": "Apa Itu P4 (Programming Protocol-Independent Packet Processors)?", "id": "Bahasa Pemrograman Data Plane." },
  { "en": "Apa Itu White Box Switch?", "id": "Switch Generik Perangkat Lunak Terbuka." },
  { "en": "Apa Itu Brite Box Switch?", "id": "Switch White Box (Software Terbundel)." },
  { "en": "Apa Itu NOS (Network Operating System)?", "id": "Sistem Operasi Perangkat Jaringan." },
  { "en": "Apa Itu Sistem Operasi Jaringan (NOS)?", "id": "Perangkat Lunak Pengelola Jaringan." },
  { "en": "Sebutkan Contoh NOS (Network Operating System) Server?", "id": "Windows Server, Linux." },
  { "en": "Sebutkan Contoh NOS (Network Operating System) Jaringan?", "id": "Cisco IOS, Junos OS." },
  { "en": "Apa Kepanjangan Dari IOS (Internetwork Operating System)?", "id": "Internetwork Operating System." },
  { "en": "Apa Kepanjangan Dari Junos (Juniper Network Operating System)?", "id": "Juniper Network Operating System." },
  { "en": "Apa Itu Kernel?", "id": "Inti Dari Sistem Operasi." },
  { "en": "Apa Itu Shell?", "id": "Antarmuka Pengguna (CLI/GUI)." },
  { "en": "Apa Kepanjangan Dari CLI (Command-Line Interface)?", "id": "Command-Line Interface." },
  { "en": "Apa Itu CLI (Command-Line Interface)?", "id": "Antarmuka Berbasis Teks." }

        ];

        let questions = [];

        rawVocabularyList.sort((a, b) => {
            const enA = a.en.toLowerCase();
            const enB = b.en.toLowerCase();
            if (enA < enB) return -1;
            if (enA > enB) return 1;
            return 0;
        });

        function generateQuestions() {
            const allIndonesianTranslations = rawVocabularyList.map(item => item.id);
            questions = [];
            rawVocabularyList.forEach(vocabItem => {
                const correctAnswer = vocabItem.id;
                const distractors = [];
                let attempts = 0;
                while (distractors.length < 3 && attempts < allIndonesianTranslations.length * 2) {
                    const randomIndex = Math.floor(Math.random() * allIndonesianTranslations.length);
                    const potentialDistractor = allIndonesianTranslations[randomIndex];
                    if (potentialDistractor !== correctAnswer && !distractors.includes(potentialDistractor)) {
                        distractors.push(potentialDistractor);
                    }
                    attempts++;
                }
                while (distractors.length < 3) {
                    const fallbackOptions = ["opsi lain A", "opsi lain B", "opsi lain C", "opsi lain D", "opsi lain E", "opsi lain F"];
                    let fallbackIndex = 0;
                    let safetyNet = 0;
                    while(distractors.length < 3 && safetyNet < fallbackOptions.length * 3) {
                        const fbOption = fallbackOptions[fallbackIndex % fallbackOptions.length] + `_${distractors.length}${Math.floor(Math.random()*100)}`;
                        if (fbOption !== correctAnswer && !distractors.includes(fbOption)) {
                             distractors.push(fbOption);
                        }
                        fallbackIndex++;
                        safetyNet++;
                    }
                     if(distractors.length < 3) {
                        for(let i=0; i < (3-distractors.length); i++){
                            distractors.push("pilihan default " + (i+1+distractors.length) + Math.random().toString(36).substring(7));
                        }
                     }
                }
                const answerOptions = [
                    { text: correctAnswer, correct: true },
                    { text: distractors[0], correct: false },
                    { text: distractors[1], correct: false },
                    { text: distractors[2], correct: false }
                ];
                questions.push({
                    question: vocabItem.en,
                    answers: answerOptions
                });
            });
        }

        generateQuestions();

        function saveProgress() {
            if (!questionContainerElement.classList.contains('hide') && orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                 const progress = {
                    currentQuestionIndex: currentQuestionIndex,
                    score: score,
                    orderedQuestions: orderedQuestions
                };
                localStorage.setItem('quizProgress', JSON.stringify(progress));
            }
        }

        function loadProgress() {
            const savedProgress = localStorage.getItem('quizProgress');
            if (savedProgress) {
                try {
                    const progressData = JSON.parse(savedProgress);
                    if (progressData && typeof progressData.currentQuestionIndex === 'number' &&
                        typeof progressData.score === 'number' && Array.isArray(progressData.orderedQuestions) &&
                        progressData.orderedQuestions.length > 0 &&
                        progressData.currentQuestionIndex < progressData.orderedQuestions.length &&
                        progressData.orderedQuestions.length === questions.length) { // Validasi tambahan: jumlah soal harus sama
                        return progressData;
                    } else {
                        clearProgress();
                        return null;
                    }
                } catch (e) {
                    console.error("Error parsing saved progress:", e);
                    clearProgress();
                    return null;
                }
            }
            return null;
        }

        function clearProgress() {
            localStorage.removeItem('quizProgress');
        }

        prev50Button.addEventListener('click', () => navigateQuestions(-JUMP_AMOUNT));
        prevQuestionButton.addEventListener('click', () => navigateQuestions(-1)); // Event listener untuk tombol baru
        next50Button.addEventListener('click', () => navigateQuestions(JUMP_AMOUNT));

        function navigateQuestions(amount) {
            clearTimeout(questionTimeout);
            if (!orderedQuestions || orderedQuestions.length === 0) return;

            let newIndex = currentQuestionIndex + amount;
            if (newIndex < 0) newIndex = 0;
            else if (newIndex >= orderedQuestions.length) newIndex = orderedQuestions.length - 1;

            if (newIndex !== currentQuestionIndex) {
                currentQuestionIndex = newIndex;
                setNextQuestion();
            } else {
                updateSkipButtonStates();
            }
        }

        function updateSkipButtonStates() {
            if (!orderedQuestions || orderedQuestions.length === 0 || questionContainerElement.classList.contains('hide')) {
                skipNavigationControls.classList.add('hide');
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Nonaktifkan tombol baru
                if(next50Button) next50Button.disabled = true;
                return;
            }
            skipNavigationControls.classList.remove('hide');
            const isFirstQuestion = currentQuestionIndex === 0;
            const isLastQuestion = currentQuestionIndex === (orderedQuestions.length - 1);

            if(prev50Button) prev50Button.disabled = isFirstQuestion;
            if(prevQuestionButton) prevQuestionButton.disabled = isFirstQuestion; // Atur status disabled tombol baru
            if(next50Button) next50Button.disabled = isLastQuestion;

            if (orderedQuestions.length <= 1) {
                if(prev50Button) prev50Button.disabled = true;
                if(prevQuestionButton) prevQuestionButton.disabled = true; // Atur status disabled tombol baru
                if(next50Button) next50Button.disabled = true;
            }
        }


        window.addEventListener('load', () => {
            const savedData = loadProgress();
            startButton.innerText = 'Mulai';
            completionMessageElement.classList.add('hide');
            if (savedData) {
                continueButton.classList.remove('hide');
            } else {
                continueButton.classList.add('hide');
            }
            if (questionContainerElement.classList.contains('hide')) {
                initialControls.classList.remove('hide');
                skipNavigationControls.classList.add('hide');
            } else {
                 initialControls.classList.add('hide');
                 // Mungkin juga perlu updateSkipButtonStates() di sini jika kuis dilanjutkan
                 // dan langsung menampilkan soal.
            }
        });

        startButton.addEventListener('click', () => startGame(false));
        continueButton.addEventListener('click', () => startGame(true));

        function startGame(isContinuing = false) {
            clearTimeout(questionTimeout);
            completionMessageElement.classList.add('hide');
            if (!isContinuing) {
                startButton.innerText = 'Mulai';
            }
            initialControls.classList.add('hide');
            questionContainerElement.classList.remove('hide');
            questionCounterElement.classList.remove('hide');

            const savedData = loadProgress();
            if (isContinuing && savedData && savedData.orderedQuestions && savedData.orderedQuestions.length === questions.length) {
                orderedQuestions = savedData.orderedQuestions;
                currentQuestionIndex = savedData.currentQuestionIndex;
                score = savedData.score;
            } else {
                clearProgress();
                orderedQuestions = [...questions];
                currentQuestionIndex = 0;
                score = 0;
            }

            if (!orderedQuestions || orderedQuestions.length === 0) {
                showResults();
                completionMessageElement.innerText = "Tidak ada soal untuk ditampilkan.";
                completionMessageElement.style.color = "#dc3545";
                completionMessageElement.classList.remove('hide');
                startButton.innerText = 'Mulai';
                return;
            }
            setNextQuestion();
        }

        function setNextQuestion() {
            resetState();
            if (orderedQuestions && currentQuestionIndex < orderedQuestions.length) {
                questionCounterElement.innerText = `${currentQuestionIndex + 1} / ${orderedQuestions.length}`;
                showQuestion(orderedQuestions[currentQuestionIndex]);
                saveProgress();
                if (document.activeElement && typeof document.activeElement.blur === 'function') {
                    document.activeElement.blur();
                }
            } else {
                showResults();
            }
            updateSkipButtonStates(); // Panggil di sini untuk memastikan state tombol selalu update
        }

        function showQuestion(questionData) {
            questionElement.innerText = questionData.question;
            answerButtonsElement.innerHTML = '';
            const shuffledAnswers = [...questionData.answers].sort(() => Math.random() - 0.5);
            shuffledAnswers.forEach(answer => {
                const button = document.createElement('button');
                button.innerText = answer.text;
                button.classList.add('btn');
                if (answer.correct) {
                    button.dataset.correct = answer.correct;
                }
                button.addEventListener('click', selectAnswer);
                answerButtonsElement.appendChild(button);
            });
        }

        function resetState() {
            clearTimeout(questionTimeout);
            while (answerButtonsElement.firstChild) {
                answerButtonsElement.removeChild(answerButtonsElement.firstChild);
            }
        }

        function selectAnswer(e) {
            const selectedButton = e.target;
            const correct = selectedButton.dataset.correct === 'true';
            if (correct) { score++; }
            Array.from(answerButtonsElement.children).forEach(button => {
                setStatusClass(button, button.dataset.correct === 'true');
                button.disabled = true;
            });
            saveProgress();
            questionTimeout = setTimeout(() => {
                if (orderedQuestions && currentQuestionIndex < orderedQuestions.length -1) {
                    currentQuestionIndex++;
                    setNextQuestion();
                } else if (orderedQuestions && currentQuestionIndex === orderedQuestions.length -1) {
                    showResults();
                }
            }, 7000);
        }

        function setStatusClass(element, correct) {
            clearStatusClass(element);
            if (correct) { element.classList.add('correct'); }
            else { element.classList.add('wrong'); }
        }

        function clearStatusClass(element) {
            element.classList.remove('correct');
            element.classList.remove('wrong');
        }

        function showResults() {
            clearTimeout(questionTimeout);
            questionContainerElement.classList.add('hide');
            questionCounterElement.classList.add('hide');
            skipNavigationControls.classList.add('hide');
            clearProgress();
            completionMessageElement.innerText = "Selamat Kuis Sudah Selesai 🎉";
            completionMessageElement.style.color = "#28a745";
            completionMessageElement.classList.remove('hide');
            startButton.innerText = 'Ulangi Kuis';
            initialControls.classList.remove('hide');
            continueButton.classList.add('hide');
        }
    </script>
</body>
</html>

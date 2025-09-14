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


  { "en": "Apa Definisi 'Sinyal'?", "id": "Besaran Fisik Pembawa Informasi." },
  { "en": "Apa Variabel Independen Umum Sinyal?", "id": "Waktu." },
  { "en": "Apa Itu 'Sinyal Waktu-Kontinu'?", "id": "Sinyal Yang Terdefinisi Setiap Saat." },
  { "en": "Apa Itu 'Sinyal Waktu-Diskrit'?", "id": "Sinyal Terdefinisi Pada Waktu Tertentu." },
  { "en": "Apa Itu 'Sinyal Analog'?", "id": "Sinyal Dengan Amplitudo Kontinu." },
  { "en": "Apa Itu 'Sinyal Digital'?", "id": "Sinyal Dengan Amplitudo Diskrit." },
  { "en": "Sebutkan Contoh 'Sinyal Analog'?", "id": "Suara Manusia, Sinyal Radio." },
  { "en": "Sebutkan Contoh 'Sinyal Digital'?", "id": "Data Komputer, Sinyal Jam." },
  { "en": "Apa Itu 'Amplitudo'?", "id": "Nilai Simpangan Maksimum Sinyal." },
  { "en": "Apa Satuan Umum 'Amplitudo'?", "id": "Volt (V) Atau Ampere (A)." },
  { "en": "Apa Itu 'Frekuensi'?", "id": "Jumlah Siklus Per Detik." },
  { "en": "Apa Satuan 'Frekuensi'?", "id": "Hertz (Hz)." },
  { "en": "Apa Itu 'Periode'?", "id": "Waktu Untuk Menyelesaikan Satu Siklus." },
  { "en": "Apa Satuan 'Periode'?", "id": "Detik (s)." },
  { "en": "Apa Rumus Hubungan 'Frekuensi-Periode'?", "id": "f = 1/T." },
  { "en": "Apa Itu 'Fasa'?", "id": "Posisi Relatif Sinyal Dalam Waktu." },
  { "en": "Apa Satuan 'Fasa'?", "id": "Derajat Atau Radian." },
  { "en": "Apa Itu 'Panjang Gelombang'?", "id": "Jarak Spasial Satu Siklus." },
  { "en": "Apa Simbol 'Panjang Gelombang'?", "id": "Lambda (λ)." },
  { "en": "Apa Itu 'Sinyal Periodik'?", "id": "Sinyal Yang Berulang Secara Periodik." },
  { "en": "Apa Itu 'Sinyal Aperiodik'?", "id": "Sinyal Yang Tidak Pernah Berulang." },
  { "en": "Apa Itu 'Gelombang Sinus (Sinusoid)'?", "id": "Bentuk Gelombang Periodik Paling Dasar." },
  { "en": "Apa Itu 'Gelombang Kotak (Square Wave)'?", "id": "Gelombang Dengan Dua Level Tegangan." },
  { "en": "Apa Itu 'Gelombang Segitiga (Triangle Wave)'?", "id": "Gelombang Dengan Lereng Linier." },
  { "en": "Apa Itu 'Gelombang Gigi Gergaji (Sawtooth)'?", "id": "Gelombang Segitiga Yang Tidak Simetris." },
  { "en": "Apa Itu 'Sinyal Deterministik'?", "id": "Sinyal Yang Dapat Diprediksi Sepenuhnya." },
  { "en": "Apa Itu 'Sinyal Acak (Random)'?", "id": "Sinyal Yang Tidak Dapat Diprediksi." },
  { "en": "Apa Nama Lain Sinyal 'Acak'?", "id": "Sinyal Stokastik." },
  { "en": "Apa Itu 'Derau (Noise)'?", "id": "Sinyal Acak Yang Tidak Diinginkan." },
  { "en": "Apa Itu 'Sinyal Genap (Even)'?", "id": "Sinyal Simetris Terhadap Sumbu Vertikal." },
  { "en": "Apa Itu 'Sinyal Ganjil (Odd)'?", "id": "Sinyal Simetris Terhadap Titik Asal." },
  { "en": "Apa Itu 'Komponen DC (Direct Current)'?", "id": "Nilai Rata-rata Dari Sinyal." },
  { "en": "Berapa Frekuensi Komponen 'DC (Direct Current)'?", "id": "Nol Hertz (Hz)." },
  { "en": "Apa Itu 'Komponen AC (Alternating Current)'?", "id": "Bagian Sinyal Yang Bervariasi." },
  { "en": "Apa Itu 'Nilai Puncak (Peak Value)'?", "id": "Nilai Amplitudo Maksimum." },
  { "en": "Apa Itu 'Nilai Puncak-ke-Puncak'?", "id": "Selisih Antara Puncak Maksimum-Minimum." },
  { "en": "Apa Kepanjangan 'RMS (Root Mean Square)'?", "id": "Akar Rata-rata Kuadrat." },
  { "en": "Apa Arti 'Nilai RMS'?", "id": "Nilai Efektif Dari Sinyal AC." },
  { "en": "Apa Itu 'Sinyal Energi'?", "id": "Sinyal Dengan Energi Total Terbatas." },
  { "en": "Apa Itu 'Sinyal Daya'?", "id": "Sinyal Dengan Daya Rata-rata Terbatas." },
  { "en": "Apakah Sinyal Periodik Termasuk 'Sinyal Daya'?", "id": "Ya, Sinyal Periodik Adalah Sinyal Daya." },
  { "en": "Apa Itu 'Operasi Penskalaan Amplitudo'?", "id": "Mengalikan Amplitudo Sinyal Dengan Konstanta." },
  { "en": "Apa Itu 'Operasi Penjumlahan Sinyal'?", "id": "Menjumlahkan Nilai Dua Sinyal." },
  { "en": "Apa Itu 'Operasi Pergeseran Waktu'?", "id": "Menggeser Sinyal Ke Kiri/Kanan." },
  { "en": "Apa Itu 'Operasi Pembalikan Waktu'?", "id": "Mencerminkan Sinyal Terhadap Sumbu Vertikal." },
  { "en": "Apa Itu 'Operasi Penskalaan Waktu'?", "id": "Memampatkan Atau Meregangkan Sinyal." },
  { "en": "Apa Itu 'Sistem'?", "id": "Entitas Yang Memproses Sinyal Input." },
  { "en": "Apa Itu 'Sinyal Input'?", "id": "Sinyal Yang Masuk Ke Sistem." },
  { "en": "Apa Itu 'Sinyal Output'?", "id": "Sinyal Yang Keluar Dari Sistem." },
  { "en": "Apa Itu 'Sistem Waktu-Kontinu'?", "id": "Sistem Yang Memproses Sinyal Kontinu." },
  { "en": "Apa Itu 'Sistem Waktu-Diskrit'?", "id": "Sistem Yang Memproses Sinyal Diskrit." },
  { "en": "Apa Itu 'Sistem Linier'?", "id": "Sistem Yang Mematuhi Prinsip Superposisi." },
  { "en": "Apa Itu 'Sistem Time-Invariant'?", "id": "Perilaku Sistem Tidak Berubah Seiring Waktu." },
  { "en": "Apa Kepanjangan 'LTI (Linear Time-Invariant)'?", "id": "Linear Time-Invariant." },
  { "en": "Mengapa Sistem 'LTI' Penting?", "id": "Mudah Dianalisis Secara Matematis." },
  { "en": "Apa Itu 'Sistem Kausal'?", "id": "Output Tidak Bergantung Pada Input Masa Depan." },
  { "en": "Apa Itu 'Sistem Stabil'?", "id": "Output Terbatas Untuk Input Terbatas." },
  { "en": "Apa Itu 'Domain Waktu'?", "id": "Representasi Sinyal Sebagai Fungsi Waktu." },
  { "en": "Apa Itu 'Domain Frekuensi'?", "id": "Representasi Sinyal Sebagai Fungsi Frekuensi." },
  { "en": "Apa Itu 'Transformasi Fourier'?", "id": "Mengubah Sinyal Dari Domain Waktu-Frekuensi." },
  { "en": "Apa Itu 'Spektrum' Sinyal?", "id": "Komponen Frekuensi Dari Sinyal." },
  { "en": "Apa Itu 'Frekuensi Dasar'?", "id": "Komponen Frekuensi Terendah Sinyal Periodik." },
  { "en": "Apa Itu 'Harmonisa'?", "id": "Kelipatan Bulat Dari Frekuensi Dasar." },
  { "en": "Apa Itu 'Siklus Tugas (Duty Cycle)'?", "id": "Persentase Waktu Sinyal Dalam Keadaan Aktif." },
  { "en": "Apa Itu 'Gelombang Pulsa'?", "id": "Serangkaian Pulsa Persegi." },
  { "en": "Apa Itu 'Fungsi Impuls'?", "id": "Sinyal Ideal Dengan Lebar Nol." },
  { "en": "Apa Nama Lain 'Fungsi Impuls'?", "id": "Fungsi Delta Dirac." },
  { "en": "Apa Itu 'Fungsi Step'?", "id": "Sinyal Yang Berubah Dari Nol Ke Satu." },
  { "en": "Apa Itu 'Respon Impuls'?", "id": "Output Sistem Untuk Input Impuls." },
  { "en": "Apa Itu 'Respon Step'?", "id": "Output Sistem Untuk Input Step." },
  { "en": "Apa Itu 'Konvolusi'?", "id": "Operasi Matematis Untuk Mencari Output LTI." },
  { "en": "Apa Itu 'Sistem Dengan Memori'?", "id": "Output Bergantung Pada Input Masa Lalu." },
  { "en": "Apa Itu 'Sistem Tanpa Memori'?", "id": "Output Hanya Bergantung Input Saat Ini." },
  { "en": "Apa Itu 'Sistem Invertibel'?", "id": "Sistem Yang Inputnya Dapat Dikembalikan." },
  { "en": "Apa Itu 'Sistem Invers'?", "id": "Sistem Yang Membatalkan Efek Sistem Lain." },
  { "en": "Apa Itu 'Bandwidth'?", "id": "Rentang Frekuensi Yang Ditempati Sinyal." },
  { "en": "Apa Itu 'Sinyal Baseband'?", "id": "Sinyal Dengan Frekuensi Terpusat Di Nol." },
  { "en": "Apa Itu 'Sinyal Passband'?", "id": "Sinyal Yang Digeser Ke Frekuensi Tinggi." },
  { "en": "Apa Itu 'Modulasi'?", "id": "Proses Menggeser Sinyal Ke Frekuensi Tinggi." },
  { "en": "Apa Itu 'Demodulasi'?", "id": "Mengembalikan Sinyal Ke Frekuensi Asli." },
  { "en": "Apa Itu 'Gelombang Pembawa (Carrier)'?", "id": "Gelombang Frekuensi Tinggi Untuk Modulasi." },
  { "en": "Apa Kepanjangan 'AM (Amplitude Modulation)'?", "id": "Modulasi Amplitudo." },
  { "en": "Apa Kepanjangan 'FM (Frequency Modulation)'?", "id": "Modulasi Frekuensi." },
  { "en": "Apa Itu 'Sinyal Diskret'?", "id": "Nama Lain Sinyal Waktu-Diskrit." },
  { "en": "Apa Itu 'Urutan (Sequence)'?", "id": "Representasi Matematis Sinyal Diskrit." },
  { "en": "Apa Itu 'Sampling'?", "id": "Mengubah Sinyal Kontinu Menjadi Diskrit." },
  { "en": "Apa Itu 'Frekuensi Sampling'?", "id": "Tingkat Pengambilan Sampel Per Detik." },
  { "en": "Apa Itu 'Teorema Sampling Nyquist-Shannon'?", "id": "Syarat Untuk Rekonstruksi Sinyal Sempurna." },
  { "en": "Apa Itu 'Aliasing'?", "id": "Distorsi Akibat Frekuensi Sampling Rendah." },
  { "en": "Apa Itu 'Filter'?", "id": "Sistem Yang Mengubah Spektrum Sinyal." },
  { "en": "Apa Itu 'Filter Lolos-Rendah (Low-Pass)'?", "id": "Melewatkan Frekuensi Rendah." },
  { "en": "Apa Itu 'Filter Lolos-Tinggi (High-Pass)'?", "id": "Melewatkan Frekuensi Tinggi." },
  { "en": "Apa Itu 'Filter Lolos-Pita (Band-Pass)'?", "id": "Melewatkan Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu 'Filter Stop-Pita (Band-Stop)'?", "id": "Menolak Rentang Frekuensi Tertentu." },
  { "en": "Apa Itu 'Frekuensi Cutoff'?", "id": "Frekuensi Batas Operasi Sebuah Filter." },
  { "en": "Apa Representasi Output Sistem LTI?", "id": "Konvolusi Input Dan Respon Impuls." },
  { "en": "Apa Arti Fisik 'Respon Impuls'?", "id": "Karakteristik Fundamental Sebuah Sistem LTI." },
  { "en": "Kapan Menggunakan 'Deret Fourier'?", "id": "Untuk Menganalisis Sinyal Periodik." },
  { "en": "Kapan Menggunakan 'Transformasi Fourier'?", "id": "Untuk Menganalisis Sinyal Aperiodik." },
  { "en": "Apa Itu 'Koefisien Deret Fourier'?", "id": "Amplitudo Setiap Komponen Harmonisa." },
  { "en": "Apa Itu 'Spektrum Magnitudo'?", "id": "Plot Amplitudo Terhadap Frekuensi." },
  { "en": "Apa Itu 'Spektrum Fasa'?", "id": "Plot Fasa Terhadap Frekuensi." },
  { "en": "Apa Properti 'Linearitas' Transformasi Fourier?", "id": "Transformasi Jumlah Adalah Jumlah Transformasi." },
  { "en": "Apa Properti 'Pergeseran Waktu' Fourier?", "id": "Pergeseran Waktu Menghasilkan Pergeseran Fasa." },
  { "en": "Apa Itu 'Teorema Parseval'?", "id": "Energi Sama Di Domain Waktu-Frekuensi." },
  { "en": "Apa Itu 'Kuantisasi'?", "id": "Proses Memetakan Sampel Ke Level Diskrit." },
  { "en": "Apa Sumber 'Error Kuantisasi'?", "id": "Pembulatan Nilai Sampel." },
  { "en": "Apa Itu 'Laju Nyquist'?", "id": "Laju Sampling Minimum (2x Bandwidth)." },
  { "en": "Apa Itu 'Frekuensi Nyquist'?", "id": "Setengah Dari Frekuensi Sampling." },
  { "en": "Apa Itu 'Rekonstruksi Sinyal'?", "id": "Mengubah Sinyal Diskrit Kembali Ke Analog." },
  { "en": "Apa Itu 'Zero-Order Hold (ZOH)'?", "id": "Metode Rekonstruksi Sinyal Paling Sederhana." },
  { "en": "Apa Itu 'Korelasi Silang (Cross-correlation)'?", "id": "Mengukur Kemiripan Dua Sinyal Berbeda." },
  { "en": "Apa Itu 'Autokorelasi'?", "id": "Korelasi Sinyal Dengan Dirinya Sendiri." },
  { "en": "Apa Guna 'Autokorelasi'?", "id": "Mendeteksi Periodisitas Dalam Sinyal." },
  { "en": "Apa Itu 'Fungsi Ramp'?", "id": "Sinyal Yang Meningkat Secara Linier." },
  { "en": "Apa Itu 'Fungsi Sinc'?", "id": "Fungsi Sin(x)/x." },
  { "en": "Di Mana 'Fungsi Sinc' Muncul?", "id": "Transformasi Fourier Dari Sinyal Kotak." },
  { "en": "Mengapa Perlu 'Modulasi'?", "id": "Untuk Transmisi Sinyal Jarak Jauh." },
  { "en": "Apa Itu 'Pita Samping (Sideband)'?", "id": "Frekuensi Baru Hasil Modulasi." },
  { "en": "Apa Itu 'Pita Samping Atas (Upper Sideband)'?", "id": "Frekuensi Di Atas Frekuensi Pembawa." },
  { "en": "Apa Itu 'Pita Samping Bawah (Lower Sideband)'?", "id": "Frekuensi Di Bawah Frekuensi Pembawa." },
  { "en": "Apa Itu 'Indeks Modulasi'?", "id": "Ukuran Seberapa Dalam Sinyal Dimodulasi." },
  { "en": "Apa Itu 'Sistem Memori'?", "id": "Output Bergantung Pada Input Masa Lalu." },
  { "en": "Apa Itu 'Sistem Tanpa Memori'?", "id": "Output Hanya Bergantung Input Saat Ini." },
  { "en": "Apa Itu 'Sistem Invertibel'?", "id": "Sistem Yang Inputnya Dapat Dikembalikan." },
  { "en": "Apa Itu 'Sistem Invers'?", "id": "Sistem Yang Membatalkan Efek Sistem Lain." },
  { "en": "Apa Itu 'Sistem SISO (Single-Input Single-Output)'?", "id": "Sistem Dengan Satu Input Dan Output." },
  { "en": "Apa Itu 'Sistem MIMO (Multiple-Input Multiple-Output)'?", "id": "Sistem Dengan Banyak Input Dan Output." },
  { "en": "Apa Sifat 'Komutatif' Konvolusi?", "id": "Urutan Konvolusi Tidak Berpengaruh." },
  { "en": "Apa Sifat 'Asosiatif' Konvolusi?", "id": "Pengelompokan Konvolusi Tidak Berpengaruh." },
  { "en": "Apa Sifat 'Distributif' Konvolusi?", "id": "Berlaku Terhadap Penjumlahan Sinyal." },
  { "en": "Apa Respon Step Dari 'Integrator'?", "id": "Sebuah Sinyal Ramp." },
  { "en": "Apa Respon Impuls Dari 'Integrator'?", "id": "Sebuah Sinyal Step." },
  { "en": "Apa Itu 'Transformasi Laplace'?", "id": "Generalisasi Transformasi Fourier." },
  { "en": "Kapan Menggunakan 'Transformasi Laplace'?", "id": "Untuk Analisis Stabilitas Dan Transien." },
  { "en": "Apa Itu 'Bidang-s'?", "id": "Bidang Kompleks Untuk Transformasi Laplace." },
  { "en": "Apa Itu 'Fungsi Transfer'?", "id": "Rasio Transformasi Laplace Output-Input." },
  { "en": "Apa Itu 'Pole'?", "id": "Frekuensi Kompleks Yang Buat Sistem Tak Stabil." },
  { "en": "Apa Itu 'Zero'?", "id": "Frekuensi Kompleks Yang Menekan Output." },
  { "en": "Apa Itu 'Daerah Konvergensi (ROC)'?", "id": "Daerah Dimana Transformasi Konvergen." },
  { "en": "Apa Hubungan 'ROC' Dan 'Stabilitas'?", "id": "ROC (Region of Convergence) Harus Mencakup Sumbu Imajiner." },
  { "en": "Apa Itu 'Transformasi-Z'?", "id": "Transformasi Untuk Sinyal Waktu-Diskrit." },
  { "en": "Apa Itu 'Bidang-z'?", "id": "Bidang Kompleks Untuk Transformasi-Z." },
  { "en": "Apa Hubungan 'Bidang-z' Dan Stabilitas?", "id": "Pole Harus Di Dalam Lingkaran Satuan." },
  { "en": "Apa Kepanjangan 'DTFT (Discrete-Time Fourier Transform)'?", "id": "Transformasi Fourier Waktu-Diskrit." },
  { "en": "Apa Beda 'DTFT' Dan 'Transformasi-Z'?", "id": "DTFT Adalah Transformasi-Z Di Lingkaran Satuan." },
  { "en": "Apa Kepanjangan 'DFT (Discrete Fourier Transform)'?", "id": "Transformasi Fourier Diskrit." },
  { "en": "Apa Beda 'DFT' Dan 'DTFT'?", "id": "DFT Adalah Versi Sampel Dari DTFT." },
  { "en": "Apa Kepanjangan 'FFT (Fast Fourier Transform)'?", "id": "Transformasi Fourier Cepat." },
  { "en": "Apa Itu 'FFT (Fast Fourier Transform)'?", "id": "Algoritma Efisien Untuk Menghitung DFT." },
  { "en": "Apa Itu 'Sinyal Kausal'?", "id": "Sinyal Bernilai Nol Untuk Waktu Negatif." },
  { "en": "Apa Itu 'Sinyal Anti-Kausal'?", "id": "Sinyal Bernilai Nol Untuk Waktu Positif." },
  { "en": "Apa Itu 'Oversampling'?", "id": "Sampling Jauh Di Atas Laju Nyquist." },
  { "en": "Mengapa Melakukan 'Oversampling'?", "id": "Untuk Menyederhanakan Desain Filter Anti-Aliasing." },
  { "en": "Apa Itu 'Undersampling'?", "id": "Sampling Di Bawah Laju Nyquist." },
  { "en": "Kapan 'Undersampling' Berguna?", "id": "Untuk Sinyal Passband (Sampling Bandpass)." },
  { "en": "Apa Itu 'Downsampling'?", "id": "Mengurangi Laju Sampling Sinyal Diskrit." },
  { "en": "Apa Itu 'Upsampling'?", "id": "Meningkatkan Laju Sampling Sinyal Diskrit." },
  { "en": "Apa Itu 'Desimasi'?", "id": "Filtering Diikuti Dengan Downsampling." },
  { "en": "Apa Itu 'Interpolasi'?", "id": "Upsampling Diikuti Dengan Filtering." },
  { "en": "Apa Itu 'Filter Ideal'?", "id": "Filter Dengan Transisi Sangat Tajam." },
  { "en": "Mengapa 'Filter Ideal' Tidak Praktis?", "id": "Karena Respon Impulsnya Non-Kausal." },
  { "en": "Apa Itu 'Fenomena Gibbs'?", "id": "Overshoot Di Dekat Diskontinuitas." },
  { "en": "Apa Itu 'Jendela (Windowing)'?", "id": "Fungsi Untuk Mengurangi Fenomena Gibbs." },
  { "en": "Apa Itu 'Filter Fasa Linier'?", "id": "Filter Yang Tidak Mengubah Bentuk Sinyal." },
  { "en": "Apa Kepanjangan 'FIR (Finite Impulse Response)'?", "id": "Respon Impuls Terbatas." },
  { "en": "Apa Kepanjangan 'IIR (Infinite Impulse Response)'?", "id": "Respon Impuls Tak Terbatas." },
  { "en": "Filter Mana Yang Selalu Stabil?", "id": "Filter FIR (Finite Impulse Response)." },
  { "en": "Filter Mana Yang Lebih Efisien?", "id": "Filter IIR (Infinite Impulse Response)." },
  { "en": "Apa Itu 'Derau Putih (White Noise)'?", "id": "Derau Dengan Spektrum Frekuensi Datar." },
  { "en": "Apa Itu 'Derau Merah Muda (Pink Noise)'?", "id": "Derau Dengan Daya Turun Per Oktaf." },
  { "en": "Apa Kepanjangan 'SNR (Signal-to-Noise Ratio)'?", "id": "Rasio Sinyal Terhadap Derau." },
  { "en": "Apa Arti 'SNR (Signal-to-Noise Ratio)' Tinggi?", "id": "Sinyal Lebih Kuat Daripada Derau." },
  { "en": "Apa Itu 'Distorsi'?", "id": "Perubahan Bentuk Sinyal Yang Tidak Diinginkan." },
  { "en": "Apa Itu 'Distorsi Harmonik'?", "id": "Munculnya Frekuensi Harmonisa." },
  { "en": "Apa Kepanjangan 'THD (Total Harmonic Distortion)'?", "id": "Distorsi Harmonik Total." },
  { "en": "Apa Itu 'Distorsi Intermodulasi'?", "id": "Frekuensi Baru Akibat Sinyal Non-Linier." },
  { "en": "Apa Itu 'Sistem Invertibel'?", "id": "Input Dapat Dipulihkan Dari Output." },
  { "en": "Apa Itu 'Kondisi Stabilitas BIBO'?", "id": "Bounded-Input, Bounded-Output." },
  { "en": "Apa Itu 'Sinyal Waktu-Nyata (Real-time)'?", "id": "Sinyal Yang Diproses Saat Terjadi." },
  { "en": "Apa Itu 'Pemrosesan Sinyal Digital (DSP)'?", "id": "Memanipulasi Sinyal Menggunakan Komputer." },
  { "en": "Apa Kepanjangan 'DSP (Digital Signal Processing)'?", "id": "Pemrosesan Sinyal Digital." },
  { "en": "Apa Itu 'Sistem Diskrit'?", "id": "Nama Lain Untuk Sistem Waktu-Diskrit." },
  { "en": "Apa Itu 'Respons Frekuensi'?", "id": "Bagaimana Sistem Merespon Frekuensi Berbeda." },
  { "en": "Apa Itu 'Magnitudo Respons'?", "id": "Penguatan Sistem Terhadap Frekuensi." },
  { "en": "Apa Itu 'Fasa Respons'?", "id": "Pergeseran Fasa Sistem Terhadap Frekuensi." },
  { "en": "Apa Itu 'Bode Plot'?", "id": "Grafik Magnitudo Dan Fasa Respons." },
  { "en": "Apa Itu 'Spektrum Daya'?", "id": "Distribusi Daya Sinyal Di Frekuensi." },
  { "en": "Apa Itu 'Kepadatan Spektral Energi (ESD)'?", "id": "Distribusi Energi Sinyal Di Frekuensi." },
  { "en": "Apa Itu 'Kepadatan Spektral Daya (PSD)'?", "id": "Distribusi Daya Sinyal Di Frekuensi." },
  { "en": "Apa Kepanjangan 'ASK (Amplitude Shift Keying)'?", "id": "Modulasi Geser Amplitudo." },
  { "en": "Apa Kepanjangan 'FSK (Frequency Shift Keying)'?", "id": "Modulasi Geser Frekuensi." },
  { "en": "Apa Kepanjangan 'PSK (Phase Shift Keying)'?", "id": "Modulasi Geser Fasa." },
  { "en": "Apa Kepanjangan 'QAM (Quadrature Amplitude Modulation)'?", "id": "Modulasi Amplitudo Kuadratur." },
  { "en": "Apa Itu 'Pita Lulus (Passband)'?", "id": "Rentang Frekuensi Yang Dilewatkan Filter." },
  { "en": "Apa Itu 'Pita Henti (Stopband)'?", "id": "Rentang Frekuensi Yang Diblokir Filter." },
  { "en": "Apa Itu 'Riak (Ripple)'?", "id": "Fluktuasi Kecil Di Dalam Passband." },
  { "en": "Apa Itu 'Roll-off'?", "id": "Kecuraman Transisi Dari Passband." },
  { "en": "Apa Itu 'Orde Filter'?", "id": "Menentukan Tingkat Kecuraman Roll-off." },
  { "en": "Apa Itu 'Filter Butterworth'?", "id": "Filter Dengan Respon Passband Datar." },
  { "en": "Apa Itu 'Filter Chebyshev'?", "id": "Filter Dengan Roll-off Sangat Tajam." },
  { "en": "Apa Itu 'Filter Bessel'?", "id": "Filter Dengan Respon Fasa Linier." },
  { "en": "Apa Itu 'Waktu Naik (Rise Time)'?", "id": "Waktu Sinyal Naik Dari 10-90%." },
  { "en": "Apa Itu 'Waktu Turun (Fall Time)'?", "id": "Waktu Sinyal Turun Dari 90-10%." },
  { "en": "Apa Itu 'Overshoot'?", "id": "Sinyal Melebihi Nilai Akhirnya." },
  { "en": "Apa Itu 'Ringing'?", "id": "Osilasi Sesaat Setelah Transisi." },
  { "en": "Apa Itu 'Tundaan Grup (Group Delay)'?", "id": "Ukuran Distorsi Fasa Rata-rata." },
  { "en": "Apa Itu 'Tundaan Fasa (Phase Delay)'?", "id": "Tundaan Untuk Satu Komponen Frekuensi." },
  { "en": "Apa Itu 'Nada (Pitch)'?", "id": "Persepsi Frekuensi Dasar Suara." },
  { "en": "Apa Itu 'Kenyaringan (Loudness)'?", "id": "Persepsi Amplitudo Suara." },
  { "en": "Apa Itu 'Timbre'?", "id": "Kualitas Unik Suara." },
  { "en": "Apa Yang Menentukan 'Timbre'?", "id": "Kandungan Harmonisa Sinyal Suara." },
  { "en": "Apa Kepanjangan 'EEG (Electroencephalogram)'?", "id": "Sinyal Listrik Aktivitas Otak." },
  { "en": "Apa Kepanjangan 'EKG (Electrocardiogram)'?", "id": "Sinyal Listrik Aktivitas Jantung." },
  { "en": "Apa Kepanjangan 'EMG (Electromyogram)'?", "id": "Sinyal Listrik Aktivitas Otot." },
  { "en": "Apa Itu 'Sinyal Spasial'?", "id": "Sinyal Yang Bervariasi Dalam Ruang." },
  { "en": "Contoh 'Sinyal Spasial'?", "id": "Gambar Atau Citra." },
  { "en": "Apa Itu 'Frekuensi Spasial'?", "id": "Ukuran Seberapa Cepat Gambar Berubah." },
  { "en": "Apa Itu 'Piksel'?", "id": "Sampel Individual Dari Sinyal Gambar." },
  { "en": "Apa Itu 'Resolusi' Gambar?", "id": "Jumlah Piksel Dalam Gambar." },
  { "en": "Apa Itu 'Sistem Kausal'?", "id": "Output Tidak Bergantung Input Masa Depan." },
  { "en": "Apa Itu 'Sistem Anti-Kausal'?", "id": "Output Bergantung Hanya Pada Input Masa Depan." },
  { "en": "Apa Itu 'Sistem Non-Kausal'?", "id": "Output Bergantung Input Masa Lalu-Depan." },
  { "en": "Apa Itu 'Respons Transien'?", "id": "Perilaku Awal Sistem." },
  { "en": "Apa Itu 'Respons Keadaan Mantap'?", "id": "Perilaku Sistem Setelah Waktu Lama." },
  { "en": "Apa Itu 'Konstanta Waktu'?", "id": "Ukuran Kecepatan Respons Sistem." },
  { "en": "Apa Itu 'Redaman (Damping)'?", "id": "Proses Meredanya Osilasi." },
  { "en": "Apa Itu 'Faktor Redaman'?", "id": "Ukuran Seberapa Cepat Osilasi Mereda." },
  { "en": "Apa Itu 'Frekuensi Natural'?", "id": "Frekuensi Osilasi Sistem Tanpa Redaman." },
  { "en": "Apa Itu 'Resonansi'?", "id": "Amplitudo Besar Saat Frekuensi Cocok." },
  { "en": "Apa Itu 'Korelasi'?", "id": "Ukuran Kemiripan Statistik Antar Sinyal." },
  { "en": "Apa Koefisien Korelasi Untuk Sinyal Identik?", "id": "Satu." },
  { "en": "Apa Koefisien Korelasi Sinyal Tak Terkait?", "id": "Nol." },
  { "en": "Apa Itu 'Sistem Memori'?", "id": "Outputnya Bergantung Pada Input Sebelumnya." },
  { "en": "Apa Itu 'Sistem Statis'?", "id": "Nama Lain Untuk Sistem Tanpa Memori." },
  { "en": "Apa Itu 'Linearitas'?", "id": "Sifat Sistem Yang Mematuhi Superposisi." },
  { "en": "Apa Itu 'Homogenitas'?", "id": "Penskalaan Input Menghasilkan Penskalaan Output." },
  { "en": "Apa Itu 'Aditivitas'?", "id": "Respons Jumlah Input Adalah Jumlah Respons." },
  { "en": "Apa Itu 'Sinyal Multikanal'?", "id": "Beberapa Sinyal Diukur Bersamaan." },
  { "en": "Contoh 'Sinyal Multikanal'?", "id": "Audio Stereo, Sinyal EKG 12-lead." },
  { "en": "Apa Itu 'Sinyal Multidimensi'?", "id": "Sinyal Dengan Lebih Dari Satu Variabel." },
  { "en": "Apa Itu 'Fungsi Jendela (Window)'?", "id": "Fungsi Untuk Menganalisis Segmen Sinyal." },
  { "en": "Contoh 'Fungsi Jendela'?", "id": "Persegi (Rectangular), Hamming, Hanning." },
  { "en": "Apa Itu 'Kebocoran Spektral (Spectral Leakage)'?", "id": "Penyebaran Energi Ke Frekuensi Tetangga." },
  { "en": "Apa Itu 'Sinyal Pita-Terbatas (Band-limited)'?", "id": "Sinyal Dengan Komponen Frekuensi Terbatas." },
  { "en": "Apa Itu 'Sinyal Waktu-Terbatas (Time-limited)'?", "id": "Sinyal Yang Durasinya Terbatas." },
  { "en": "Bisakah Sinyal 'Waktu-Terbatas' Dan 'Pita-Terbatas'?", "id": "Tidak, Secara Teoritis Tidak Mungkin." },
  { "en": "Apa Itu 'Prinsip Ketidakpastian' Sinyal?", "id": "Trade-off Antara Durasi Waktu-Frekuensi." },
  { "en": "Apa Itu 'Transformasi Wavelet'?", "id": "Analisis Sinyal Dengan Resolusi Adaptif." },
  { "en": "Apa Itu 'Spektogram'?", "id": "Visualisasi Spektrum Sinyal Seiring Waktu." },
  { "en": "Apa Itu 'Sinyal Kausatif'?", "id": "Sinyal Bernilai Nol Untuk Waktu < 0." },
  { "en": "Apa Itu 'Sinyal Fasa Minimum'?", "id": "Sinyal Dengan Tundaan Energi Terkecil." },
  { "en": "Apa Itu 'Sinyal Fasa Linier'?", "id": "Sinyal Dengan Tundaan Grup Konstan." },
  { "en": "Apa Itu 'Hilbert Transform'?", "id": "Menggeser Fasa Semua Komponen 90 Derajat." },
  { "en": "Apa Itu 'Sinyal Analitik'?", "id": "Sinyal Kompleks Tanpa Frekuensi Negatif." },
  { "en": "Apa Itu 'Amplifikasi'?", "id": "Proses Menguatkan Amplitudo Sinyal." },
  { "en": "Apa Itu 'Atenuasi'?", "id": "Proses Melemahkan Amplitudo Sinyal." },
  { "en": "Apa Itu 'Gain'?", "id": "Faktor Penguatan Atau Pelemahan." },
  { "en": "Apa Itu 'Desibel (dB)'?", "id": "Satuan Logaritmik Untuk Mengukur Gain." },
  { "en": "Apa Itu 'Sistem Stabil BIBO'?", "id": "Bounded-Input, Bounded-Output." },
  { "en": "Apa Itu 'Sistem Stabil Asimtotik'?", "id": "Respons Cenderung Nol Tanpa Input." },
  { "en": "Apa Itu 'Sistem Stabil Marginal'?", "id": "Sistem Yang Berosilasi Tanpa Redaman." },
  { "en": "Apa Itu 'Mode Normal'?", "id": "Pola Getaran Dasar Sistem." },
  { "en": "Apa Itu 'Eigenvalue'?", "id": "Merepresentasikan Skala Mode Normal." },
  { "en": "Apa Itu 'Eigenvector'?", "id": "Merepresentasikan Bentuk Mode Normal." },
  { "en": "Apa Itu 'Sinyal Orto-normal'?", "id": "Sinyal Ortogonal Dengan Energi Satu." },
  { "en": "Apa Itu 'Sinyal Ortogonal'?", "id": "Sinyal Yang Tidak Berkorelasi." },
  { "en": "Apa Itu 'Ruang Sinyal'?", "id": "Representasi Geometris Dari Sinyal." },
  { "en": "Apa Itu 'Dasar (Basis)' Sinyal?", "id": "Set Sinyal Pembentuk Sinyal Lain." },
  { "en": "Apa Itu 'Deret Taylor'?", "id": "Aproksimasi Sinyal Menggunakan Turunan." },
  { "en": "Apa Itu 'Sistem Non-Linier'?", "id": "Sistem Yang Tidak Mematuhi Superposisi." },
  { "en": "Apa Itu 'Linierisasi'?", "id": "Membuat Aproksimasi Linier Sistem Non-Linier." },
  { "en": "Apa Itu 'Bifurkasi'?", "id": "Perubahan Kualitatif Perilaku Sistem." },
  { "en": "Apa Itu 'Chaos'?", "id": "Perilaku Kompleks Dalam Sistem Deterministik." },
  { "en": "Apa Itu 'Fraktal'?", "id": "Struktur Geometris Dengan Pola Berulang." },
  { "en": "Apa Itu 'Sistem Diskrit'?", "id": "Nama Lain Untuk Sistem Waktu-Diskrit." },
  { "en": "Apa Itu 'Persamaan Beda (Difference Equation)'?", "id": "Deskripsi Matematis Sistem Diskrit." },
  { "en": "Apa Itu 'Persamaan Diferensial'?", "id": "Deskripsi Matematis Sistem Kontinu." },
  { "en": "Apa Itu 'Integrasi'?", "id": "Operasi Matematis Penjumlahan Kontinu." },
  { "en": "Apa Itu 'Diferensiasi'?", "id": "Operasi Matematis Laju Perubahan." },
  { "en": "Apa Itu 'Sinyal Vokal'?", "id": "Sinyal Suara Yang Dihasilkan Manusia." },
  { "en": "Apa Itu 'Pita Suara (Vocal Cord)'?", "id": "Sumber Sinyal Vokal Periodik." },
  { "en": "Apa Itu 'Saluran Vokal (Vocal Tract)'?", "id": "Bertindak Sebagai Filter Pembentuk Suara." },
  { "en": "Apa Itu 'Forman'?", "id": "Puncak Resonansi Dalam Spektrum Vokal." },
  { "en": "Apa Itu 'Sibilan'?", "id": "Suara Desis Frekuensi Tinggi." },
  { "en": "Apa Itu 'Sinyal Seismik'?", "id": "Sinyal Getaran Bumi." },
  { "en": "Apa Itu 'Sinyal Biomedis'?", "id": "Sinyal Yang Berasal Dari Sistem Biologis." },
  { "en": "Apa Efek Operasi 'Diferensiasi' Di Domain Frekuensi?", "id": "Menguatkan Frekuensi Tinggi." },
  { "en": "Apa Efek Operasi 'Integrasi' Di Domain Frekuensi?", "id": "Melemahkan Frekuensi Tinggi." },
  { "en": "Apa Itu 'Bit'?", "id": "Unit Informasi Digital Terkecil." },
  { "en": "Apa Itu 'Byte'?", "id": "Sekelompok Delapan Bit." },
  { "en": "Apa Itu 'Bit Rate'?", "id": "Jumlah Bit Per Detik." },
  { "en": "Apa Itu 'Baud Rate'?", "id": "Jumlah Simbol Per Detik." },
  { "en": "Apa Beda 'Bit Rate' Dan 'Baud Rate'?", "id": "Tidak Selalu Sama, Tergantung Modulasi." },
  { "en": "Apa Kepanjangan 'NRZ (Non-Return-to-Zero)'?", "id": "Pengkodean Non-Return-to-Zero." },
  { "en": "Apa Itu 'Kode Manchester'?", "id": "Pengkodean Yang Menggabungkan Clock-Data." },
  { "en": "Apa Itu 'Sinyal Pulsa Radar'?", "id": "Pulsa Elektromagnetik Singkat." },
  { "en": "Apa Itu 'Sinyal Chirp'?", "id": "Sinyal Dengan Frekuensi Berubah." },
  { "en": "Apa Itu 'Sinyal Sonar'?", "id": "Sinyal Akustik Untuk Navigasi Bawah Air." },
  { "en": "Apa Itu 'Sinyal Luminans (Luminance)'?", "id": "Komponen Kecerahan Sinyal Video." },
  { "en": "Apa Itu 'Sinyal Krominans (Chrominance)'?", "id": "Komponen Warna Sinyal Video." },
  { "en": "Apa Itu 'Proses Acak (Random Process)'?", "id": "Kumpulan Sinyal Acak." },
  { "en": "Apa Itu 'Proses Stasioner'?", "id": "Proses Acak Dengan Statistik Konstan." },
  { "en": "Apa Itu 'Proses Ergodik'?", "id": "Rata-rata Waktu Sama Dengan Statistik." },
  { "en": "Apa Kepanjangan 'PDF (Probability Density Function)'?", "id": "Fungsi Kepadatan Probabilitas." },
  { "en": "Apa Itu 'Nilai Rata-rata (Mean)'?", "id": "Komponen DC (Direct Current) Sinyal Acak." },
  { "en": "Apa Itu 'Varian (Variance)'?", "id": "Ukuran Daya AC (Alternating Current) Sinyal Acak." },
  { "en": "Apa Itu 'Gelombang Berdiri (Standing Wave)'?", "id": "Gelombang Hasil Superposisi." },
  { "en": "Apa Itu 'Simpul (Node)'?", "id": "Titik Amplitudo Nol Pada Gelombang Berdiri." },
  { "en": "Apa Itu 'Perut (Antinode)'?", "id": "Titik Amplitudo Maksimum Gelombang Berdiri." },
  { "en": "Apa Itu 'Interferensi Konstruktif'?", "id": "Saat Dua Gelombang Saling Menguatkan." },
  { "en": "Apa Itu 'Interferensi Destruktif'?", "id": "Saat Dua Gelombang Saling Melemahkan." },
  { "en": "Apa Itu 'Sistem Orde Pertama'?", "id": "Sistem Dengan Satu Penyimpan Energi." },
  { "en": "Apa Itu 'Sistem Orde Kedua'?", "id": "Sistem Dengan Dua Penyimpan Energi." },
  { "en": "Apa Itu 'Osilasi Teredam'?", "id": "Osilasi Yang Amplitudonya Mengecil." },
  { "en": "Apa Itu 'Respons Frekuensi'?", "id": "Bagaimana Sistem Merespon Frekuensi." },
  { "en": "Apa Itu 'Magnitudo Respons'?", "id": "Penguatan Sistem Terhadap Frekuensi." },
  { "en": "Apa Itu 'Fasa Respons'?", "id": "Pergeseran Fasa Sistem Terhadap Frekuensi." },
  { "en": "Apa Itu 'Bode Plot'?", "id": "Grafik Magnitudo Dan Fasa Respons." },
  { "en": "Apa Itu 'Sistem All-Pass'?", "id": "Sistem Yang Hanya Mengubah Fasa." },
  { "en": "Apa Itu 'Sistem Fasa Minimum'?", "id": "Sistem Stabil Dan Invers Stabil." },
  { "en": "Apa Itu 'Sistem Fasa Non-Minimum'?", "id": "Sistem Dengan Zero Di Luar." },
  { "en": "Apa Itu 'Jendela Persegi (Rectangular Window)'?", "id": "Fungsi Jendela Paling Sederhana." },
  { "en": "Apa Itu 'Jendela Hamming'?", "id": "Fungsi Jendela Untuk Mengurangi Kebocoran." },
  { "en": "Apa Itu 'Jendela Hanning'?", "id": "Fungsi Jendela Populer Lainnya." },
  { "en": "Apa Itu 'Resolusi Frekuensi'?", "id": "Kemampuan Membedakan Dua Frekuensi Dekat." },
  { "en": "Apa Itu 'Zero Padding'?", "id": "Menambah Nol Untuk Tingkatkan Resolusi FFT." },
  { "en": "Apa Itu 'Spektrogram'?", "id": "Visualisasi Spektrum Sinyal Seiring Waktu." },
  { "en": "Apa Itu 'Transformasi Laplace Bilateral'?", "id": "Transformasi Laplace Untuk Seluruh Waktu." },
  { "en": "Apa Itu 'Transformasi Laplace Unilateral'?", "id": "Transformasi Laplace Untuk Waktu Positif." },
  { "en": "Apa Itu 'Sifat Dualitas' Fourier?", "id": "Bentuk Sinyal Dan Spektrum Saling Berkaitan." },
  { "en": "Apa Itu 'Sifat Perkalian' Fourier?", "id": "Perkalian Di Waktu, Konvolusi Di Frekuensi." },
  { "en": "Apa Itu 'Sifat Konvolusi' Fourier?", "id": "Konvolusi Di Waktu, Perkalian Di Frekuensi." },
  { "en": "Apa Itu 'Sinyal Periodik Genap'?", "id": "Hanya Punya Komponen Cosinus." },
  { "en": "Apa Itu 'Sinyal Periodik Ganjil'?", "id": "Hanya Punya Komponen Sinus." },
  { "en": "Apa Itu 'Simetri Setengah Gelombang'?", "id": "Sifat Sinyal Periodik." },
  { "en": "Apa Itu 'Koefisien Fourier Kompleks'?", "id": "Representasi Kompleks Deret Fourier." },
  { "en": "Apa Itu 'Amplitudo Spektrum'?", "id": "Magnitudo Dari Koefisien Fourier." },
  { "en": "Apa Itu 'Fasa Spektrum'?", "id": "Sudut Dari Koefisien Fourier." },
  { "en": "Apa Itu 'Sinyal Diskrit Periodik'?", "id": "Urutan Yang Berulang Setelah N Sampel." },
  { "en": "Apa Kepanjangan 'DFS (Discrete Fourier Series)'?", "id": "Deret Fourier Diskrit." },
  { "en": "Apa Guna 'DFS (Discrete Fourier Series)'?", "id": "Analisis Frekuensi Sinyal Diskrit Periodik." },
  { "en": "Apa Itu 'Circular Convolution'?", "id": "Konvolusi Periodik Untuk Sinyal Diskrit." },
  { "en": "Apa Itu 'Sinyal Real'?", "id": "Sinyal Dengan Nilai Amplitudo Riil." },
  { "en": "Apa Itu 'Sinyal Kompleks'?", "id": "Sinyal Dengan Nilai Amplitudo Kompleks." },
  { "en": "Apa Sifat Spektrum 'Sinyal Real'?", "id": "Spektrumnya Punya Simetri Konjugat." },
  { "en": "Apa Itu 'Sampling Ideal'?", "id": "Sampling Menggunakan Deretan Impuls." },
  { "en": "Apa Itu 'Sampling Praktis'?", "id": "Sampling Menggunakan Rangkaian Sample-and-Hold." },
  { "en": "Apa Kepanjangan 'S/H (Sample-and-Hold)'?", "id": "Rangkaian Sample-and-Hold." },
  { "en": "Apa Itu 'Filter Rekonstruksi'?", "id": "Filter Low-pass Untuk Memulihkan Sinyal." },
  { "en": "Apa Itu 'Sinyal Audio Mono'?", "id": "Sinyal Audio Satu Kanal." },
  { "en": "Apa Itu 'Sinyal Audio Stereo'?", "id": "Sinyal Audio Dua Kanal." },
  { "en": "Apa Itu 'Sinyal Video Komposit'?", "id": "Sinyal Video Dalam Satu Kanal." },
  { "en": "Apa Itu 'Sinyal Video Komponen'?", "id": "Sinyal Video Dipisah Jadi Komponen." },
  { "en": "Apa Itu 'Sinyal EKG'?", "id": "Sinyal Listrik Jantung." },
  { "en": "Apa Itu 'Sinyal EEG'?", "id": "Sinyal Listrik Otak." },
  { "en": "Apa Itu 'Sinyal EMG'?", "id": "Sinyal Listrik Otot." },
  { "en": "Apa Itu 'Sistem Adaptif'?", "id": "Sistem Yang Dapat Menyesuaikan Diri." },
  { "en": "Apa Itu 'Filter Adaptif'?", "id": "Filter Yang Koefisiennya Dapat Berubah." },
  { "en": "Apa Itu 'Sistem Invarian Pergeseran'?", "id": "Nama Lain Sistem Time-Invariant." },
  { "en": "Apa Itu 'Sistem LSI (Linear Shift-Invariant)'?", "id": "Sistem LTI (Linear Time-Invariant) Untuk Sinyal Diskrit." },
  { "en": "Apa Itu 'Sinyal Multirate'?", "id": "Sinyal Yang Diproses Pada Laju Berbeda." },
  { "en": "Apa Itu 'Bank Filter'?", "id": "Kumpulan Filter Untuk Memecah Sinyal." },
  { "en": "Apa Itu 'Analisis Spektral'?", "id": "Proses Menganalisis Spektrum Sinyal." },
  { "en": "Apa Itu 'Periodogram'?", "id": "Estimasi Spektrum Daya Sinyal." },
  { "en": "Apa Itu 'Korelasi'?", "id": "Ukuran Hubungan Antara Dua Variabel." },
  { "en": "Apa Itu 'Kovarian'?", "id": "Ukuran Bagaimana Dua Variabel Berubah." },
  { "en": "Apa Itu 'Proses Gaussian'?", "id": "Proses Acak Dengan Distribusi Normal." },
  { "en": "Apa Itu 'Proses Markov'?", "id": "Proses Acak Tanpa Memori." },
  { "en": "Apa Itu 'Sinyal Ucapan (Speech)'?", "id": "Sinyal Akustik Yang Dihasilkan Manusia." },
  { "en": "Apa Itu 'Vokal'?", "id": "Suara Dengan Getaran Pita Suara." },
  { "en": "Apa Itu 'Konsonan'?", "id": "Suara Dengan Hambatan Aliran Udara." },
  { "en": "Apa Itu 'Forman'?", "id": "Puncak Resonansi Dalam Spektrum Vokal." },
  { "en": "Apa Itu 'Analisis Cepstral'?", "id": "Analisis Spektrum Dari Spektrum." },
  { "en": "Apa Itu 'Pitch'?", "id": "Persepsi Frekuensi Dasar Suara." },
  { "en": "Apa Itu 'Energi Sinyal'?", "id": "Integral Kuadrat Magnitudo Sinyal." },
  { "en": "Apa Itu 'Daya Sinyal'?", "id": "Rata-rata Waktu Kuadrat Magnitudo." },
  { "en": "Apa Itu 'Sinyal Kuantum'?", "id": "Sinyal Yang Dideskripsikan Mekanika Kuantum." },
  { "en": "Apa Itu 'Sinyal Chaotik'?", "id": "Sinyal Deterministik Yang Tampak Acak." },
  { "en": "Apa Tujuan Utama 'Modulasi'?", "id": "Agar Sinyal Bisa Dipancarkan Jauh." },
  { "en": "Apa Itu 'Gelombang Pembawa (Carrier Wave)'?", "id": "Gelombang Frekuensi Tinggi Pembawa Info." },
  { "en": "Apa Itu 'Sidebands'?", "id": "Frekuensi Baru Yang Timbul Dari Modulasi." },
  { "en": "Apa Itu 'Indeks Modulasi'?", "id": "Ukuran Seberapa Dalam Sinyal Dimodulasi." },
  { "en": "Apa Itu 'Demodulasi'?", "id": "Proses Mengekstrak Sinyal Informasi." },
  { "en": "Apa Itu 'Bitstream'?", "id": "Aliran Bit Data Digital." },
  { "en": "Apa Itu 'Simbol'?", "id": "Representasi Satu Atau Lebih Bit." },
  { "en": "Apa Itu 'Diagram Konstelasi'?", "id": "Visualisasi Sinyal Modulasi Digital." },
  { "en": "Apa Itu 'Diagram Mata (Eye Diagram)'?", "id": "Visualisasi Kualitas Sinyal Digital." },
  { "en": "Apa Sifat Linearitas 'Transformasi Laplace'?", "id": "Transformasi Jumlah Adalah Jumlah Transformasi." },
  { "en": "Apa Itu 'Daerah Konvergensi (ROC)'?", "id": "Daerah Dimana Transformasi Konvergen." },
  { "en": "Bagaimana 'ROC' Menentukan Kausalitas?", "id": "ROC Berada Di Sisi Kanan Pole." },
  { "en": "Apa Itu 'Sistem Umpan Balik (Feedback)'?", "id": "Output Mempengaruhi Input Sistem." },
  { "en": "Apa Itu 'Sistem Loop Terbuka'?", "id": "Sistem Kontrol Tanpa Umpan Balik." },
  { "en": "Apa Itu 'Sistem Loop Tertutup'?", "id": "Sistem Kontrol Yang Menggunakan Umpan Balik." },
  { "en": "Apa Itu 'Fungsi Transfer'?", "id": "Rasio Output Terhadap Input." },
  { "en": "Apa Itu 'Filter Pasif'?", "id": "Filter Terbuat Dari Komponen Pasif." },
  { "en": "Apa Itu 'Filter Aktif'?", "id": "Filter Yang Menggunakan Komponen Aktif." },
  { "en": "Apa Itu 'Faktor Kualitas (Q)'?", "id": "Ukuran Selektivitas Frekuensi Filter." },
  { "en": "Apa Arti 'Faktor Q' Tinggi?", "id": "Filter Sangat Tajam Dan Selektif." },
  { "en": "Apa Itu Gelombang 'P' Pada EKG?", "id": "Mewakili Aktivitas Atrium Jantung." },
  { "en": "Apa Itu Kompleks 'QRS' Pada EKG?", "id": "Mewakili Aktivitas Ventrikel Jantung." },
  { "en": "Apa Itu Gelombang 'T' Pada EKG?", "id": "Mewakili Repolarisasi Ventrikel." },
  { "en": "Apa Itu Gelombang Otak 'Alfa'?", "id": "Gelombang Saat Rileks Dan Tenang." },
  { "en": "Apa Itu Gelombang Otak 'Beta'?", "id": "Gelombang Saat Fokus Dan Aktif." },
  { "en": "Apa Itu Gelombang Otak 'Delta'?", "id": "Gelombang Saat Tidur Sangat Lelap." },
  { "en": "Apa Itu Gelombang Otak 'Theta'?", "id": "Gelombang Saat Mengantuk Atau Meditasi." },
  { "en": "Apa Beda Sinyal 'Sonar' Dan 'Radar'?", "id": "Sonar Suara, Radar Gelombang Radio." },
  { "en": "Apa Itu 'Sinyal Waktu Riil'?", "id": "Sinyal Diproses Tanpa Penundaan Signifikan." },
  { "en": "Apa Itu 'Penskalaan'?", "id": "Operasi Mengubah Amplitudo Atau Waktu." },
  { "en": "Apa Itu 'Sinyal Deterministik'?", "id": "Sinyal Yang Bisa Diprediksi Matematis." },
  { "en": "Apa Itu 'Sinyal Stokastik'?", "id": "Sinyal Yang Memiliki Sifat Acak." },
  { "en": "Apa Itu 'Jendela Hamming'?", "id": "Fungsi Jendela Untuk Analisis Spektral." },
  { "en": "Apa Itu 'Jendela Hanning'?", "id": "Fungsi Jendela Populer Lainnya." },
  { "en": "Apa Itu 'Pita Transisi (Transition Band)'?", "id": "Area Antara Passband Dan Stopband." },
  { "en": "Apa Itu 'Fasa Grup'?", "id": "Nama Lain Untuk Tundaan Grup." },
  { "en": "Apa Itu 'Derau Gaussian'?", "id": "Derau Dengan Distribusi Probabilitas Normal." },
  { "en": "Apa Itu 'Sinyal Termodulasi'?", "id": "Sinyal Yang Telah Melalui Modulasi." },
  { "en": "Apa Itu 'Detektor Selubung (Envelope Detector)'?", "id": "Sirkuit Untuk Demodulasi Sinyal AM." },
  { "en": "Apa Itu 'Diskriminator Frekuensi'?", "id": "Sirkuit Untuk Demodulasi Sinyal FM." },
  { "en": "Apa Itu 'Sinyal Termodulasi Pulsa'?", "id": "Informasi Dibawa Dalam Parameter Pulsa." },
  { "en": "Apa Kepanjangan 'PAM (Pulse Amplitude Modulation)'?", "id": "Modulasi Amplitudo Pulsa." },
  { "en": "Apa Kepanjangan 'PWM (Pulse Width Modulation)'?", "id": "Modulasi Lebar Pulsa." },
  { "en": "Apa Kepanjangan 'PPM (Pulse Position Modulation)'?", "id": "Modulasi Posisi Pulsa." },
  { "en": "Apa Kepanjangan 'PCM (Pulse Code Modulation)'?", "id": "Modulasi Kode Pulsa." },
  { "en": "Apa Itu 'Pengkodean Kanal (Channel Coding)'?", "id": "Menambah Redundansi Untuk Atasi Error." },
  { "en": "Apa Itu 'Pengkodean Sumber (Source Coding)'?", "id": "Proses Kompresi Data." },
  { "en": "Apa Itu 'Laju Bit (Bit Rate)'?", "id": "Jumlah Bit Yang Dikirim Per Detik." },
  { "en": "Apa Itu 'Laju Simbol (Symbol Rate)'?", "id": "Jumlah Simbol Yang Dikirim Per Detik." },
  { "en": "Apa Itu 'Interferensi Antar Simbol (ISI)'?", "id": "Gangguan Akibat Simbol Sebelumnya." },
  { "en": "Apa Itu 'Ekualiser'?", "id": "Filter Untuk Mengurangi ISI." },
  { "en": "Apa Itu 'Multiplexing'?", "id": "Menggabungkan Banyak Sinyal Jadi Satu." },
  { "en": "Apa Kepanjangan 'FDM (Frequency Division Multiplexing)'?", "id": "Multiplexing Pembagian Frekuensi." },
  { "en": "Apa Kepanjangan 'TDM (Time Division Multiplexing)'?", "id": "Multiplexing Pembagian Waktu." },
  { "en": "Apa Itu 'Sinyal Suara (Voice)'?", "id": "Sinyal Akustik Dari Ucapan Manusia." },
  { "en": "Apa Itu 'Spektrum Suara'?", "id": "Distribusi Frekuensi Dalam Sinyal Suara." },
  { "en": "Apa Itu 'Gelombang Otak'?", "id": "Sinyal Aktivitas Listrik Otak." },
  { "en": "Apa Itu 'Osilasi'?", "id": "Gerak Berulang Di Sekitar Titik Pusat." },
  { "en": "Apa Itu 'Gelombang Elektromagnetik'?", "id": "Getaran Medan Listrik Dan Magnet." },
  { "en": "Apa Itu 'Spektrum Elektromagnetik'?", "id": "Rentang Semua Frekuensi EM." },
  { "en": "Apa Itu 'Sinyal Pita Dasar'?", "id": "Nama Lain Untuk Sinyal Baseband." },
  { "en": "Apa Itu 'Sinyal Pita Lolos'?", "id": "Nama Lain Untuk Sinyal Passband." },
  { "en": "Apa Itu 'Sistem Stabil Marginal'?", "id": "Sistem Yang Berosilasi Tanpa Redaman." },
  { "en": "Apa Itu 'Respons Frekuensi Kompleks'?", "id": "Respons Frekuensi Termasuk Magnitudo Dan Fasa." },
  { "en": "Apa Itu 'Sistem Orde Nol'?", "id": "Sistem Dengan Gain Konstan." },
  { "en": "Apa Itu 'Sistem Orde-n'?", "id": "Sistem Dideskripsikan Orde-n ODE." },
  { "en": "Apa Itu 'Jendela Blackman'?", "id": "Fungsi Jendela Dengan Sidelobe Rendah." },
  { "en": "Apa Itu 'Sidelobe'?", "id": "Puncak Kecil Di Luar Puncak Utama." },
  { "en": "Apa Itu 'Mainlobe'?", "id": "Puncak Utama Dalam Respons Frekuensi." },
  { "en": "Apa Itu 'Lebar Mainlobe'?", "id": "Ukuran Lebar Puncak Utama." },
  { "en": "Apa Itu 'Sinyal Kaidah Tangan Kanan'?", "id": "Sinyal Kausal." },
  { "en": "Apa Itu 'Sinyal Kaidah Tangan Kiri'?", "id": "Sinyal Anti-Kausal." },
  { "en": "Apa Itu 'Sistem Pemroses Sinyal'?", "id": "Sistem Yang Memanipulasi Sinyal." },
  { "en": "Apa Itu 'Akuisisi Sinyal'?", "id": "Proses Mengukur Dan Merekam Sinyal." },
  { "en": "Apa Itu 'Visualisasi Sinyal'?", "id": "Menampilkan Sinyal Dalam Bentuk Grafis." },
  { "en": "Apa Itu 'Domain-s'?", "id": "Nama Lain Untuk Bidang-s Laplace." },
  { "en": "Apa Itu 'Domain-z'?", "id": "Nama Lain Untuk Bidang-z." },
  { "en": "Apa Itu 'Properti Pergeseran Frekuensi'?", "id": "Perkalian Di Waktu Geser Di Frekuensi." },
  { "en": "Apa Itu 'Sifat Diferensiasi'?", "id": "Turunan Di Waktu, Perkalian Di Frekuensi." },
  { "en": "Apa Itu 'Sifat Integrasi'?", "id": "Integrasi Di Waktu, Pembagian Di Frekuensi." },
  { "en": "Apa Itu 'Sinyal Harmonik'?", "id": "Sinyal Yang Terdiri Dari Harmonisa." },
  { "en": "Apa Itu 'Sinyal Transien'?", "id": "Sinyal Sementara Yang Cepat Hilang." },
  { "en": "Apa Itu 'Sinyal Keadaan Mantap'?", "id": "Sinyal Setelah Keadaan Transien." },
  { "en": "Apa Itu 'Sinyal Eksponensial'?", "id": "Sinyal Dengan Bentuk e Pangkat." },
  { "en": "Apa Itu 'Sinyal Eksponensial Kompleks'?", "id": "Dasar Dari Analisis Fourier." },
  { "en": "Apa Itu 'Identitas Euler'?", "id": "Hubungan Eksponensial Kompleks Dengan Sinusoid." },
  { "en": "Apa Itu 'Sinyal Gaussian'?", "id": "Sinyal Berbentuk Lonceng." },
  { "en": "Apa Transformasi Fourier 'Sinyal Gaussian'?", "id": "Sinyal Gaussian Lainnya." },
  { "en": "Apa Itu 'Fungsi Autokovarian'?", "id": "Autokorelasi Dari Sinyal Tanpa DC." },
  { "en": "Apa Itu 'Proses Siklostasioner'?", "id": "Proses Acak Dengan Statistik Periodik." },
  { "en": "Apa Itu 'Sinyal Termodulasi Sendiri'?", "id": "Sinyal Yang Spektrumnya Bergeser." },
  { "en": "Apa Itu 'Sinyal Chirp'?", "id": "Sinyal Dengan Frekuensi Berubah Linier." },
  { "en": "Apa Itu 'Analisis Wavelet'?", "id": "Nama Lain Untuk Transformasi Wavelet." },
  { "en": "Apa Itu 'Ibu Wavelet (Mother Wavelet)'?", "id": "Prototipe Bentuk Gelombang Untuk Analisis." },
  { "en": "Apa Itu 'Skala' Dalam Wavelet?", "id": "Operasi Peregangan Atau Pemampatan." },
  { "en": "Apa Itu 'Translasi' Dalam Wavelet?", "id": "Operasi Pergeseran Waktu." },
  { "en": "Apa Itu 'Ruang Sinyal (Signal Space)'?", "id": "Representasi Geometris Dari Sekumpulan Sinyal." },
  { "en": "Apa Itu 'Sinyal Vektor'?", "id": "Sinyal Direpresentasikan Sebagai Vektor." },
  { "en": "Apa Itu 'Ortogonalitas'?", "id": "Sifat Dua Sinyal Yang Tidak Berkorelasi." },
  { "en": "Apa Itu 'Sifat Dualitas' Fourier?", "id": "Bentuk Sinyal-Spektrum Dapat Ditukar." },
  { "en": "Apa Efek 'Penskalaan Waktu' Pada Spektrum?", "id": "Memampatkan Waktu, Melebarkan Spektrum." },
  { "en": "Apa Itu 'Filter Fasa Linier'?", "id": "Filter Yang Tidak Merusak Bentuk Sinyal." },
  { "en": "Apa Keuntungan 'Filter FIR'?", "id": "Selalu Stabil Dan Mudah Didesain." },
  { "en": "Apa Itu 'Metode Jendela (Window)'?", "id": "Metode Desain Sederhana Untuk Filter FIR." },
  { "en": "Apa Itu 'Proses Ergodik'?", "id": "Statistik Waktu Sama Dengan Statistik Ansambel." },
  { "en": "Apa Beda 'PSD' Dan 'ESD'?", "id": "PSD (Power Spectral Density) Untuk Sinyal Daya." },
  { "en": "Apa Kepanjangan 'ISI (Intersymbol Interference)'?", "id": "Interferensi Antar Simbol." },
  { "en": "Apa Penyebab 'ISI (Intersymbol Interference)'?", "id": "Kanal Komunikasi Yang Tidak Ideal." },
  { "en": "Apa Itu 'Diagram Mata (Eye Diagram)'?", "id": "Visualisasi Kualitas Sinyal Komunikasi Digital." },
  { "en": "Apa Itu 'Pemulihan Pembawa (Carrier Recovery)'?", "id": "Mengekstrak Sinyal Pembawa Di Penerima." },
  { "en": "Apa Itu 'Pemulihan Clock (Clock Recovery)'?", "id": "Mengekstrak Sinyal Clock Dari Data." },
  { "en": "Apa Itu 'Gema (Echo)'?", "id": "Pantulan Sinyal Suara Yang Tertunda." },
  { "en": "Apa Itu 'Dengung (Reverberation)'?", "id": "Kumpulan Banyak Pantulan Suara." },
  { "en": "Apa Itu 'Tepi (Edge)' Dalam Gambar?", "id": "Perubahan Intensitas Yang Tajam." },
  { "en": "Apa Frekuensi Spasial 'Tepi'?", "id": "Frekuensi Spasial Sangat Tinggi." },
  { "en": "Apa Itu 'Sinyal Waktu-Invarian'?", "id": "Nama Lain Untuk Sistem Time-Invariant." },
  { "en": "Apa Itu 'Respons Sistem'?", "id": "Output Sistem Untuk Input Tertentu." },
  { "en": "Apa Itu 'Keadaan Awal (Initial Condition)'?", "id": "Keadaan Sistem Pada Waktu Nol." },
  { "en": "Apa Itu 'Respons Keadaan Nol'?", "id": "Respons Sistem Dengan Keadaan Awal Nol." },
  { "en": "Apa Itu 'Respons Input Nol'?", "id": "Respons Sistem Akibat Keadaan Awal." },
  { "en": "Apa Itu 'Superposisi'?", "id": "Total Respons Adalah Jumlah Respons." },
  { "en": "Apa Itu 'Fungsi Transfer Sistem'?", "id": "Representasi Sistem Di Domain Frekuensi." },
  { "en": "Apa Itu 'Mode Sistem'?", "id": "Respons Alami Sistem." },
  { "en": "Bagaimana 'Pole' Berhubungan Dengan 'Mode'?", "id": "Setiap Pole Menghasilkan Satu Mode." },
  { "en": "Apa Itu 'Sistem Stabil Marginal'?", "id": "Sistem Yang Berosilasi Terus-menerus." },
  { "en": "Apa Itu 'Sistem Tak Stabil'?", "id": "Output Tumbuh Tanpa Batas." },
  { "en": "Apa Syarat Stabilitas Sistem Diskrit?", "id": "Semua Pole Di Dalam Lingkaran Satuan." },
  { "en": "Apa Syarat Stabilitas Sistem Kontinu?", "id": "Semua Pole Di Setengah Bidang Kiri." },
  { "en": "Apa Itu 'Model Autoregresif (AR)'?", "id": "Model Sinyal Berdasarkan Nilai Sebelumnya." },
  { "en": "Apa Itu 'Model Moving Average (MA)'?", "id": "Model Sinyal Berdasarkan Error Sebelumnya." },
  { "en": "Apa Kepanjangan 'ARMA (Autoregressive-Moving Average)'?", "id": "Model Gabungan AR (Autoregressive) Dan MA (Moving Average)." },
  { "en": "Apa Itu 'Sinyal Stasioner'?", "id": "Sinyal Acak Dengan Statistik Konstan." },
  { "en": "Apa Itu 'Sinyal Non-Stasioner'?", "id": "Sinyal Acak Dengan Statistik Berubah." },
  { "en": "Contoh 'Sinyal Non-Stasioner'?", "id": "Sinyal Ucapan, Sinyal EKG." },
  { "en": "Apa Itu 'Transformasi Fourier Waktu-Singkat (STFT)'?", "id": "Analisis Frekuensi Sinyal Non-Stasioner." },
  { "en": "Apa Kepanjangan 'STFT (Short-Time Fourier Transform)'?", "id": "Transformasi Fourier Waktu-Singkat." },
  { "en": "Apa Itu 'Spektogram'?", "id": "Visualisasi Dari STFT." },
  { "en": "Apa Itu 'Resolusi Waktu'?", "id": "Kemampuan Membedakan Kejadian Dalam Waktu." },
  { "en": "Apa Itu 'Resolusi Frekuensi'?", "id": "Kemampuan Membedakan Frekuensi Dekat." },
  { "en": "Apa Trade-off Antara 'Resolusi Waktu-Frekuensi'?", "id": "Prinsip Ketidakpastian." },
  { "en": "Apa Itu 'Transformasi Wavelet'?", "id": "Analisis Waktu-Frekuensi Dengan Resolusi Adaptif." },
  { "en": "Apa Itu 'Ibu Wavelet (Mother Wavelet)'?", "id": "Bentuk Gelombang Dasar Untuk Transformasi." },
  { "en": "Apa Itu 'Skalogram'?", "id": "Visualisasi Energi Hasil Transformasi Wavelet." },
  { "en": "Apa Itu 'Sinyal Pita-Sempit (Narrowband)'?", "id": "Sinyal Dengan Bandwidth Sangat Sempit." },
  { "en": "Apa Itu 'Sinyal Pita-Lebar (Wideband)'?", "id": "Sinyal Dengan Bandwidth Sangat Lebar." },
  { "en": "Apa Itu 'Sinyal UWB (Ultra-Wideband)'?", "id": "Sinyal Dengan Bandwidth Ekstrem Lebar." },
  { "en": "Apa Itu 'Sinyal Analog Termodulasi'?", "id": "Amplitudo, Frekuensi, Atau Fasa Berubah." },
  { "en": "Apa Itu 'Sinyal Digital Termodulasi'?", "id": "Parameter Diubah Secara Diskrit." },
  { "en": "Apa Itu 'Spektrum Tersebar (Spread Spectrum)'?", "id": "Menyebarkan Energi Sinyal Di Pita Lebar." },
  { "en": "Mengapa Menggunakan 'Spektrum Tersebar'?", "id": "Tahan Terhadap Gangguan Dan Sadapan." },
  { "en": "Apa Kepanjangan 'DSSS (Direct-Sequence Spread Spectrum)'?", "id": "Spektrum Tersebar Urutan Langsung." },
  { "en": "Apa Kepanjangan 'FHSS (Frequency-Hopping Spread Spectrum)'?", "id": "Spektrum Tersebar Lompatan Frekuensi." },
  { "en": "Apa Itu 'Sinyal Real'?", "id": "Sinyal Yang Nilainya Bilangan Riil." },
  { "en": "Apa Itu 'Sinyal Kompleks'?", "id": "Sinyal Dengan Bagian Riil Dan Imajiner." },
  { "en": "Apa Itu 'Selubung (Envelope)' Sinyal?", "id": "Variasi Amplitudo Sinyal Passband." },
  { "en": "Apa Itu 'Fasa Sesaat'?", "id": "Fasa Sinyal Pada Waktu Tertentu." },
  { "en": "Apa Itu 'Frekuensi Sesaat'?", "id": "Laju Perubahan Fasa Sesaat." },
  { "en": "Apa Itu 'Sinyal I/Q'?", "id": "Representasi Sinyal Dengan Komponen I/Q." },
  { "en": "Apa Itu Komponen 'I (In-phase)'?", "id": "Komponen Searah Dengan Pembawa." },
  { "en": "Apa Itu Komponen 'Q (Quadrature)'?", "id": "Komponen Beda Fasa 90 Derajat." },
  { "en": "Apa Itu 'Sistem SISO'?", "id": "Single-Input, Single-Output." },
  { "en": "Apa Itu 'Sistem SIMO'?", "id": "Single-Input, Multiple-Output." },
  { "en": "Apa Itu 'Sistem MISO'?", "id": "Multiple-Input, Single-Output." },
  { "en": "Apa Itu 'Sistem MIMO'?", "id": "Multiple-Input, Multiple-Output." },
  { "en": "Apa Itu 'Kanal Komunikasi'?", "id": "Medium Fisik Transmisi Sinyal." },
  { "en": "Apa Itu 'Model Kanal'?", "id": "Deskripsi Matematis Perilaku Kanal." },
  { "en": "Apa Itu 'Fading'?", "id": "Fluktuasi Kekuatan Sinyal." },
  { "en": "Apa Itu 'Multipath Fading'?", "id": "Fading Akibat Pantulan Sinyal." },
  { "en": "Apa Itu 'Shadowing'?", "id": "Pelemahan Sinyal Akibat Halangan Besar." },
  { "en": "Apa Itu 'Path Loss'?", "id": "Pelemahan Sinyal Akibat Jarak." },
  { "en": "Apa Itu 'Sistem Komunikasi Digital'?", "id": "Sistem Transmisi Informasi Digital." },
  { "en": "Apa Itu 'Pengkodean Sumber'?", "id": "Mengubah Informasi Menjadi Bit (Kompresi)." },
  { "en": "Apa Itu 'Pengkodean Kanal'?", "id": "Menambah Bit Redundansi Untuk Deteksi Error." },
  { "en": "Apa Itu 'Interleaving'?", "id": "Mengubah Urutan Bit Untuk Atasi Error." },
  { "en": "Apa Itu 'Ekualisasi'?", "id": "Mengkompensasi Distorsi Kanal." },
  { "en": "Apa Itu 'Sinkronisasi'?", "id": "Menyelaraskan Penerima Dengan Pengirim." },
  { "en": "Apa Itu 'Teori Deteksi'?", "id": "Membuat Keputusan Optimal Di Bawah Derau." },
  { "en": "Apa Itu 'Teori Estimasi'?", "id": "Memperkirakan Parameter Sinyal." },
  { "en": "Apa Itu 'Sinyal Ucapan'?", "id": "Sinyal Akustik Dari Ucapan Manusia." },
  { "en": "Apa Itu 'Sinyal Musik'?", "id": "Sinyal Akustik Dari Instrumen Musik." },
  { "en": "Apa Itu 'Sinyal EKG'?", "id": "Sinyal Listrik Aktivitas Jantung." },
  { "en": "Apa Itu 'Sinyal EEG'?", "id": "Sinyal Listrik Aktivitas Otak." },
  { "en": "Apa Itu 'Sinyal EMG'?", "id": "Sinyal Listrik Aktivitas Otot." },
  { "en": "Apa Itu 'Sinyal Seismik'?", "id": "Sinyal Getaran Bumi." },
  { "en": "Apa Itu 'Sinyal Radar'?", "id": "Sinyal Elektromagnetik Untuk Deteksi." },
  { "en": "Apa Itu 'Sinyal Sonar'?", "id": "Sinyal Akustik Untuk Deteksi Bawah Air." },
  { "en": "Apa Itu 'Sinyal Gambar'?", "id": "Sinyal Dua Dimensi." },
  { "en": "Apa Itu 'Sinyal Video'?", "id": "Sinyal Gambar Tiga Dimensi." },
  { "en": "Apa Itu 'Sistem Invertibel'?", "id": "Input Dapat Dipulihkan Dari Output." },
  { "en": "Apa Itu 'Sistem Invers'?", "id": "Sistem Yang Membatalkan Efek Sistem Lain." },
  { "en": "Apa Itu 'Teorema Wiener-Khinchin'?", "id": "Hubungan Antara Autokorelasi Dan PSD." },
  { "en": "Apa Beda 'Stasioner' Dan 'Ergodik'?", "id": "Ergodisitas Implikasikan Stasioner." },
  { "en": "Apa Itu 'Distribusi Gaussian'?", "id": "Distribusi Probabilitas Berbentuk Lonceng." },
  { "en": "Apa Itu 'Garis Fraunhofer'?", "id": "Garis Serapan Dalam Spektrum Matahari." },
  { "en": "Apa Itu 'Koherensi Temporal'?", "id": "Korelasi Fasa Sinyal Seiring Waktu." },
  { "en": "Apa Itu 'Koherensi Spasial'?", "id": "Korelasi Fasa Sinyal Di Ruang." },
  { "en": "Apa Itu 'Panjang Koherensi'?", "id": "Jarak Dimana Sinyal Tetap Koheren." },
  { "en": "Apa Itu 'Polarisasi Linier'?", "id": "Osilasi Gelombang Dalam Satu Bidang." },
  { "en": "Apa Itu 'Polarisasi Sirkular'?", "id": "Vektor Medan Listrik Berputar." },
  { "en": "Apa Kepanjangan 'SWR (Standing Wave Ratio)'?", "id": "Rasio Gelombang Tegangan Berdiri." },
  { "en": "Apa Arti 'SWR (Standing Wave Ratio)' 1:1?", "id": "Transfer Daya Sempurna, Tanpa Pantulan." },
  { "en": "Apa Itu 'Phon'?", "id": "Satuan Kenyaringan Suara Subjektif." },
  { "en": "Apa Itu 'Sone'?", "id": "Satuan Lain Kenyaringan Suara." },
  { "en": "Apa Itu 'Intensitas Akustik'?", "id": "Daya Akustik Per Satuan Luas." },
  { "en": "Apa Penyebab 'Kebocoran Spektral'?", "id": "Efek Jendela (Windowing) Pada Sinyal." },
  { "en": "Apa Itu 'Scalloping Loss'?", "id": "Kerugian Amplitudo Akibat Bin FFT." },
  { "en": "Apa Arti Bagian Riil Frekuensi Kompleks?", "id": "Faktor Peluruhan Atau Pertumbuhan." },
  { "en": "Apa Arti Bagian Imajiner Frekuensi Kompleks?", "id": "Frekuensi Osilasi Sinusoidal." },
  { "en": "Apa Itu 'Fungsi Jendela Hamming'?", "id": "Fungsi Jendela Untuk Kurangi Kebocoran." },
  { "en": "Apa Itu 'Fungsi Jendela Hanning'?", "id": "Fungsi Jendela Populer Lainnya." },
  { "en": "Apa Itu 'Fungsi Jendela Blackman'?", "id": "Fungsi Jendela Dengan Sidelobe Sangat Rendah." },
  { "en": "Apa Itu 'Mode Getaran'?", "id": "Pola Spesifik Getaran Suatu Sistem." },
  { "en": "Apa Itu 'Frekuensi Mode Normal'?", "id": "Frekuensi Osilasi Setiap Mode." },
  { "en": "Apa Itu 'Sistem Waktu-Berubah (Time-Varying)'?", "id": "Perilaku Sistem Berubah Seiring Waktu." },
  { "en": "Apa Itu 'Sistem Kuantum'?", "id": "Sistem Yang Dideskripsikan Mekanika Kuantum." },
  { "en": "Apa Itu 'Sinyal Kuadratik'?", "id": "Sinyal Berbentuk Parabola." },
  { "en": "Apa Itu 'Sinyal Step Satuan'?", "id": "Nama Lain Untuk Fungsi Step." },
  { "en": "Apa Itu 'Sinyal Impuls Satuan'?", "id": "Nama Lain Untuk Fungsi Impuls." },
  { "en": "Apa Itu 'Integral Konvolusi'?", "id": "Rumus Matematis Untuk Konvolusi." },
  { "en": "Apa Itu 'Jeda Grup (Group Delay)'?", "id": "Turunan Fasa Terhadap Frekuensi Sudut." },
  { "en": "Apa Arti 'Jeda Grup' Negatif?", "id": "Puncak Selubung Keluar Sebelum Puncak." },
  { "en": "Apa Itu 'Sinyal Fasa Campuran (Mixed-Phase)'?", "id": "Sinyal Yang Bukan Fasa Minimum/Maksimum." },
  { "en": "Apa Itu 'Sistem Fasa Maksimum'?", "id": "Sistem Stabil, Invers Tidak Stabil." },
  { "en": "Apa Itu 'Sistem All-Pass'?", "id": "Sistem Yang Hanya Mengubah Fasa." },
  { "en": "Apa Itu 'Spektrum Amplitudo'?", "id": "Nama Lain Untuk Spektrum Magnitudo." },
  { "en": "Apa Itu 'Sinyal Kausal'?", "id": "Sinyal Yang Nol Sebelum Waktu Nol." },
  { "en": "Apa Itu 'Sinyal Anti-Kausal'?", "id": "Sinyal Yang Nol Setelah Waktu Nol." },
  { "en": "Apa Itu 'Sinyal Dua Sisi'?", "id": "Sinyal Yang Ada Untuk Waktu +/-." },
  { "en": "Apa Itu 'Sifat Simetri' Spektrum?", "id": "Sifat Spektrum Sinyal Riil." },
  { "en": "Apa Itu 'Pita Transisi' Filter?", "id": "Area Antara Pita Lulus Dan Henti." },
  { "en": "Apa Itu 'Filter Eliptik'?", "id": "Filter Dengan Transisi Paling Tajam." },
  { "en": "Apa Kerugian 'Filter Eliptik'?", "id": "Memiliki Riak Di Semua Pita." },
  { "en": "Apa Itu 'Filter Notch'?", "id": "Filter Yang Menolak Frekuensi Tunggal." },
  { "en": "Apa Itu 'Filter Sisir (Comb)'?", "id": "Filter Dengan Respon Mirip Sisir." },
  { "en": "Apa Itu 'Filter Digital'?", "id": "Filter Yang Diimplementasikan Secara Digital." },
  { "en": "Apa Itu 'Koefisien Filter'?", "id": "Konstanta Yang Menentukan Respon Filter." },
  { "en": "Apa Itu 'Implementasi Filter'?", "id": "Struktur Realisasi Filter Digital." },
  { "en": "Apa Itu 'Sinyal Audio'?", "id": "Representasi Elektronik Dari Suara." },
  { "en": "Apa Itu 'Sinyal Video'?", "id": "Representasi Elektronik Dari Gambar Bergerak." },
  { "en": "Apa Itu 'Sinkronisasi Horizontal'?", "id": "Pulsa Sinkronisasi Untuk Tiap Baris Video." },
  { "en": "Apa Itu 'Sinkronisasi Vertikal'?", "id": "Pulsa Sinkronisasi Untuk Tiap Frame Video." },
  { "en": "Apa Itu 'Blanking Interval'?", "id": "Interval Kosong Dalam Sinyal Video." },
  { "en": "Apa Itu 'Sinyal Komposit'?", "id": "Sinyal Yang Menggabungkan Beberapa Informasi." },
  { "en": "Apa Itu 'Sinyal Komponen'?", "id": "Informasi Sinyal Dipisah Menjadi Komponen." },
  { "en": "Apa Itu 'Sinyal I/Q'?", "id": "Representasi Sinyal Passband Di Baseband." },
  { "en": "Apa Itu 'Modulator I/Q'?", "id": "Modulator Yang Gunakan Sinyal I/Q." },
  { "en": "Apa Itu 'Demodulator I/Q'?", "id": "Demodulator Yang Hasilkan Sinyal I/Q." },
  { "en": "Apa Itu 'Ketidakseimbangan I/Q'?", "id": "Ketidaksempurnaan Dalam Sirkuit I/Q." },
  { "en": "Apa Itu 'Sinyal Elektrokardiogram (EKG)'?", "id": "Sinyal Aktivitas Listrik Jantung." },
  { "en": "Apa Itu 'Sinyal Elektroensefalogram (EEG)'?", "id": "Sinyal Aktivitas Listrik Otak." },
  { "en": "Apa Itu 'Sinyal Elektromiogram (EMG)'?", "id": "Sinyal Aktivitas Listrik Otot." },
  { "en": "Apa Itu 'Sinyal Seismik'?", "id": "Sinyal Getaran Bumi." },
  { "en": "Apa Itu 'Sinyal Akustik'?", "id": "Sinyal Yang Berupa Gelombang Suara." },
  { "en": "Apa Itu 'Sinyal Optik'?", "id": "Sinyal Yang Berupa Gelombang Cahaya." },
  { "en": "Apa Itu 'Sinyal Kontrol'?", "id": "Sinyal Yang Mengatur Perilaku Sistem." },
  { "en": "Apa Itu 'Sinyal Error'?", "id": "Selisih Antara Sinyal Referensi Dan Aktual." },
  { "en": "Apa Itu 'Sistem Kontrol'?", "id": "Sistem Yang Mengatur Sistem Lain." },
  { "en": "Apa Itu 'Pabrik (Plant)'?", "id": "Sistem Fisik Yang Ingin Dikontrol." },
  { "en": "Apa Itu 'Aktuator'?", "id": "Perangkat Yang Mengubah Sinyal Jadi Aksi." },
  { "en": "Apa Itu 'Sensor'?", "id": "Perangkat Pengukur Besaran Fisik." },
  { "en": "Apa Itu 'Transduser'?", "id": "Perangkat Pengubah Satu Bentuk Energi." },
  { "en": "Apa Itu 'Pengkondisian Sinyal (Signal Conditioning)'?", "id": "Memproses Sinyal Sebelum Pengukuran." },
  { "en": "Apa Itu 'Isolasi Sinyal'?", "id": "Memisahkan Sinyal Dari Gangguan." },
  { "en": "Apa Itu 'Telemetri'?", "id": "Pengukuran Jarak Jauh." },
  { "en": "Apa Itu 'Aliasing Spasial'?", "id": "Distorsi Spasial Akibat Sampling Rendah." },
  { "en": "Apa Itu 'Pola Moiré'?", "id": "Contoh Efek Aliasing Spasial." },
  { "en": "Apa Itu 'Pita Sisi Ganda (Double-Sideband)'?", "id": "Modulasi Yang Hasilkan Dua Pita Sisi." },
  { "en": "Apa Kepanjangan 'DSB-SC (Double-Sideband Suppressed-Carrier)'?", "id": "Pita Sisi Ganda Pembawa Tertahan." },
  { "en": "Apa Kepanjangan 'SSB (Single-Sideband)'?", "id": "Pita Sisi Tunggal." },
  { "en": "Apa Kepanjangan 'VSB (Vestigial Sideband)'?", "id": "Pita Sisi Sisa." },
  { "en": "Apa Itu 'Sinyal Kuadratur'?", "id": "Pasangan Sinyal Dengan Beda Fasa 90°." },
  { "en": "Apa Itu 'Pendeteksian Koheren'?", "id": "Demodulasi Menggunakan Sinyal Referensi Lokal." },
  { "en": "Apa Itu 'Pendeteksian Non-Koheren'?", "id": "Demodulasi Tanpa Sinyal Referensi Fasa." },
  { "en": "Apa Itu 'Detektor Selubung'?", "id": "Pendeteksi Non-Koheren Sederhana Untuk AM." },
  { "en": "Apa Itu 'Superposisi Koheren'?", "id": "Superposisi Dengan Hubungan Fasa Tetap." },
  { "en": "Apa Itu 'Superposisi Inkoheren'?", "id": "Superposisi Dengan Hubungan Fasa Acak." },
  { "en": "Apa Itu 'Intensitas'?", "id": "Daya Per Satuan Luas." },
  { "en": "Bagaimana 'Intensitas' Terkait Amplitudo?", "id": "Intensitas Sebanding Kuadrat Amplitudo." },
  { "en": "Apa Itu 'Derau Aditif'?", "id": "Derau Yang Ditambahkan Ke Sinyal." },
  { "en": "Apa Itu 'Kanal AWGN'?", "id": "Kanal Dengan Derau Gaussian Putih Aditif." },
  { "en": "Apa Kepanjangan 'AWGN (Additive White Gaussian Noise)'?", "id": "Derau Gaussian Putih Aditif." },
  { "en": "Apa Efek Perkalian Di Domain Waktu?", "id": "Konvolusi Di Domain Frekuensi." },
  { "en": "Apa Itu 'Fungsi Persegi (Rectangular Function)'?", "id": "Pulsa Sederhana Bernilai Satu." },
  { "en": "Apa Transformasi Fourier 'Fungsi Persegi'?", "id": "Fungsi Sinc." },
  { "en": "Apa Itu 'Fungsi Delta Dirac'?", "id": "Impuls Ideal Dengan Area Satu." },
  { "en": "Apa Itu 'Delta Kronecker'?", "id": "Versi Diskrit Dari Fungsi Delta." },
  { "en": "Apa Arti 'Pole' Di Sumbu Imajiner?", "id": "Sistem Stabil Secara Marginal (Berosilasi)." },
  { "en": "Apa Arti 'Zero' Di Titik Asal?", "id": "Sistem Bertindak Sebagai Diferensiator." },
  { "en": "Apa Itu 'Pengkodean Unipolar'?", "id": "Menggunakan Satu Level Tegangan Positif." },
  { "en": "Apa Itu 'Pengkodean Polar'?", "id": "Menggunakan Level Tegangan Positif-Negatif." },
  { "en": "Apa Itu 'Pengkodean Bipolar'?", "id": "Menggunakan Tiga Level Tegangan." },
  { "en": "Apa Kepanjangan 'QPSK (Quadrature Phase-Shift Keying)'?", "id": "Modulasi Geser Fasa Kuadratur." },
  { "en": "Apa Kepanjangan 'BPSK (Binary Phase-Shift Keying)'?", "id": "Modulasi Geser Fasa Biner." },
  { "en": "Apa Itu 'Fungsi Kepadatan Probabilitas (PDF)'?", "id": "Mendeskripsikan Kemungkinan Nilai Sinyal Acak." },
  { "en": "Apa Itu 'Fungsi Distribusi Kumulatif (CDF)'?", "id": "Probabilitas Sinyal Kurang Dari Nilai." },
  { "en": "Apa Itu 'Nilai Harapan (Expected Value)'?", "id": "Rata-rata Teoritis Sinyal Acak." },
  { "en": "Apa Itu 'Standar Deviasi'?", "id": "Akar Kuadrat Dari Varian." },
  { "en": "Apa Itu 'Orde Filter'?", "id": "Jumlah Elemen Penyimpan Energi." },
  { "en": "Apa Itu 'Roll-off' Filter?", "id": "Laju Atenuasi Di Luar Passband." },
  { "en": "Apa Karakteristik 'Filter Butterworth'?", "id": "Respons Paling Datar Di Passband." },
  { "en": "Apa Karakteristik 'Filter Chebyshev'?", "id": "Roll-off Tajam Tapi Punya Riak." },
  { "en": "Apa Karakteristik 'Filter Bessel'?", "id": "Tundaan Grup Paling Konstan." },
  { "en": "Apa Itu 'Jendela (Window) Bartlett'?", "id": "Fungsi Jendela Berbentuk Segitiga." },
  { "en": "Apa Itu 'Jendela (Window) Kaiser'?", "id": "Fungsi Jendela Dengan Parameter Bentuk." },
  { "en": "Apa Itu 'Sinyal Waktu Riil'?", "id": "Sinyal Yang Diproses Saat Terjadi." },
  { "en": "Apa Itu 'Akuisisi Data'?", "id": "Proses Mengukur Dan Merekam Sinyal." },
  { "en": "Apa Itu 'Sinyal Kontrol'?", "id": "Sinyal Pengatur Perilaku Sistem." },
  { "en": "Apa Itu 'Sinyal Umpan Balik'?", "id": "Sinyal Output Yang Kembali Ke Input." },
  { "en": "Apa Itu 'Sinyal Error'?", "id": "Selisih Antara Referensi Dan Umpan Balik." },
  { "en": "Apa Itu 'Sistem Loop Terbuka'?", "id": "Sistem Tanpa Umpan Balik." },
  { "en": "Apa Itu 'Sistem Loop Tertutup'?", "id": "Sistem Dengan Umpan Balik." },
  { "en": "Apa Itu 'Sinyal Biopotensial'?", "id": "Sinyal Listrik Dari Proses Biologis." },
  { "en": "Apa Itu 'Sinyal EOG (Electrooculogram)'?", "id": "Sinyal Listrik Dari Gerakan Mata." },
  { "en": "Apa Itu 'Sinyal ERG (Electroretinogram)'?", "id": "Sinyal Listrik Dari Retina Mata." },
  { "en": "Apa Itu 'Sinyal Suara'?", "id": "Gelombang Tekanan Dalam Medium." },
  { "en": "Apa Itu 'Desibel (dB)'?", "id": "Satuan Logaritmik Untuk Rasio Daya." },
  { "en": "Apa Itu 'Sinyal Seimbang (Balanced)'?", "id": "Sinyal Diferensial Dengan Referensi Ground." },
  { "en": "Apa Itu 'Sinyal Tak Seimbang (Unbalanced)'?", "id": "Sinyal Tunggal Dengan Referensi Ground." },
  { "en": "Apa Itu 'Sinyal Diferensial'?", "id": "Informasi Adalah Selisih Dua Sinyal." },
  { "en": "Apa Itu 'Derau Mode Bersama (Common-mode)'?", "id": "Derau Yang Sama Di Kedua Jalur." },
  { "en": "Apa Kepanjangan 'CMRR (Common-Mode Rejection Ratio)'?", "id": "Rasio Penolakan Mode Bersama." },
  { "en": "Apa Itu 'Sinyal Video Komposit'?", "id": "Luminans Dan Krominans Dalam Satu Sinyal." },
  { "en": "Apa Itu 'Sinyal S-Video'?", "id": "Memisahkan Luminans Dan Krominans." },
  { "en": "Apa Itu 'Sinyal Video Komponen'?", "id": "Memisahkan Menjadi Tiga Komponen." },
  { "en": "Apa Itu 'Sinyal Sinkronisasi'?", "id": "Pulsa Penyelaras Dalam Sinyal Video." },
  { "en": "Apa Itu 'Sinyal Telemetri'?", "id": "Sinyal Pengukuran Dari Jarak Jauh." },
  { "en": "Apa Itu 'Sinyal PWM (Pulse Width Modulation)'?", "id": "Sinyal Digital Dengan Lebar Pulsa Bervariasi." },
  { "en": "Apa Itu 'Sinyal PPM (Pulse Position Modulation)'?", "id": "Sinyal Digital Dengan Posisi Pulsa Bervariasi." },
  { "en": "Apa Itu 'Sinyal PAM (Pulse Amplitude Modulation)'?", "id": "Sinyal Digital Dengan Amplitudo Pulsa Bervariasi." },
  { "en": "Apa Itu 'Tegangan Offset DC'?", "id": "Komponen DC (Direct Current) Pada Sinyal AC." },
  { "en": "Apa Itu 'Kopling AC'?", "id": "Menghubungkan Sirkuit Dengan Blokir DC." },
  { "en": "Apa Itu 'Kopling DC'?", "id": "Menghubungkan Sirkuit Tanpa Blokir DC." },
  { "en": "Apa Itu 'Transformasi' Sinyal?", "id": "Mengubah Sinyal Ke Representasi Berbeda." },
  { "en": "Apa Itu 'Dasar (Basis)' Transformasi?", "id": "Set Fungsi Untuk Merepresentasikan Sinyal." },
  { "en": "Apa Itu 'Ortogonalitas'?", "id": "Sifat Sinyal Yang Tidak Tumpang Tindih." },
  { "en": "Apa Itu 'Proyeksi Sinyal'?", "id": "Memproyeksikan Sinyal Ke Fungsi Dasar." },
  { "en": "Apa Itu 'Sinyal Pita-Terbatas'?", "id": "Sinyal Dengan Frekuensi Maksimum Terbatas." },
  { "en": "Apa Itu 'Sinyal Waktu-Terbatas'?", "id": "Sinyal Dengan Durasi Waktu Terbatas." },
  { "en": "Apa Itu 'Sinyal Kausatif'?", "id": "Sinyal Yang Nol Untuk Waktu Negatif." },
  { "en": "Apa Itu 'Energi Sinyal'?", "id": "Integral Dari Kuadrat Magnitudo." },
  { "en": "Apa Itu 'Daya Sinyal'?", "id": "Rata-rata Waktu Dari Kuadrat Magnitudo." },
  { "en": "Apa Itu 'Sifat Periodisitas' Fourier?", "id": "Sinyal Periodik Punya Spektrum Diskrit." },
  { "en": "Apa Itu 'Gibbs Phenomenon'?", "id": "Overshoot Di Dekat Diskontinuitas." },
  { "en": "Apa Itu 'Jendela (Window)'?", "id": "Fungsi Untuk Mengurangi Fenomena Gibbs." },
  { "en": "Apa Itu 'Sistem LSI (Linear Shift-Invariant)'?", "id": "Sistem LTI Untuk Sinyal Diskrit." },
  { "en": "Apa Itu 'Penundaan Fasa'?", "id": "Pergeseran Fasa Tergantung Frekuensi." },
  { "en": "Apa Itu 'Penundaan Grup'?", "id": "Pergeseran Selubung Sinyal." },
  { "en": "Apa Itu 'Fasa Linier'?", "id": "Penundaan Grup Konstan." },
  { "en": "Apa Itu 'Sinyal Chirp'?", "id": "Sinyal Dengan Frekuensi Yang Berubah." },
  { "en": "Apa Itu 'Sinyal Spread Spectrum'?", "id": "Sinyal Yang Energinya Disebar." },
  { "en": "Apa Itu 'Sinyal Carrier'?", "id": "Sinyal Pembawa Informasi." },
  { "en": "Apa Itu 'Sinyal Baseband'?", "id": "Sinyal Informasi Sebelum Modulasi." },
  { "en": "Apa Itu 'Sinyal Passband'?", "id": "Sinyal Setelah Modulasi." },
  { "en": "Apa Itu 'Sinyal Termodulasi'?", "id": "Sinyal Pembawa Yang Telah Diubah." },
  { "en": "Apa Itu 'Sinyal Termodulasi Amplitudo'?", "id": "Amplitudo Pembawa Berubah." },
  { "en": "Apa Itu 'Sinyal Termodulasi Frekuensi'?", "id": "Frekuensi Pembawa Berubah." },
  { "en": "Apa Itu 'Sinyal Termodulasi Fasa'?", "id": "Fasa Pembawa Berubah." },
  { "en": "Apa Itu 'Sinyal Digital'?", "id": "Sinyal Dengan Nilai Diskrit." },
  { "en": "Apa Itu 'Level Kuantisasi'?", "id": "Nilai Diskrit Dalam Sinyal Digital." },
  { "en": "Apa Itu 'Bit Kuantisasi'?", "id": "Jumlah Bit Per Sampel." },
  { "en": "Apa Itu 'Laju Bit'?", "id": "Total Bit Per Detik." },
  { "en": "Apa Itu 'Laju Simbol'?", "id": "Total Simbol Per Detik." },
  { "en": "Apa Itu 'Sinyal Analog'?", "id": "Sinyal Dengan Nilai Kontinu." },
  { "en": "Apa Itu 'Sinyal Waktu-Kontinu'?", "id": "Sinyal Terdefinisi Di Setiap Waktu." },
  { "en": "Apa Itu 'Sinyal Waktu-Diskrit'?", "id": "Sinyal Terdefinisi Di Waktu Tertentu." },
  { "en": "Apa Itu 'Sinyal Periodik'?", "id": "Sinyal Yang Berulang Teratur." },
  { "en": "Apa Itu 'Sinyal Aperiodik'?", "id": "Sinyal Yang Tidak Berulang." },
  { "en": "Apa Itu 'Sinyal Deterministik'?", "id": "Sinyal Yang Dapat Diprediksi." },
  { "en": "Apa Itu 'Sinyal Acak'?", "id": "Sinyal Yang Tidak Dapat Diprediksi." },
  { "en": "Apa Itu 'Sinyal Genap'?", "id": "Simetris Terhadap Sumbu Vertikal." },
  { "en": "Apa Itu 'Sinyal Ganjil'?", "id": "Simetris Terhadap Titik Asal." },
  { "en": "Apa Itu 'Sinyal Energi'?", "id": "Sinyal Dengan Energi Terbatas." },
  { "en": "Apa Itu 'Sinyal Daya'?", "id": "Sinyal Dengan Daya Terbatas." },
  { "en": "Apa Itu 'Sistem Memori'?", "id": "Output Bergantung Input Sebelumnya." },
  { "en": "Apa Itu 'Sistem Tanpa Memori'?", "id": "Output Bergantung Input Saat Ini." },
  { "en": "Apa Itu 'Sistem Orde Pertama'?", "id": "Sistem Dengan Satu Penyimpan Energi." },
  { "en": "Apa Itu 'Sistem Orde Kedua'?", "id": "Sistem Dengan Dua Penyimpan Energi." },
  { "en": "Apa Karakteristik Sistem 'Orde Kedua'?", "id": "Dapat Berosilasi Dan Teredam." },
  { "en": "Apa Itu 'Sistem Stabil Marginal'?", "id": "Sistem Yang Berosilasi Tanpa Redaman." },
  { "en": "Apa Posisi 'Pole' Sistem Stabil Marginal?", "id": "Tepat Di Sumbu Imajiner." },
  { "en": "Apa Itu 'Sistem Tak Stabil'?", "id": "Output Tumbuh Tanpa Batas." },
  { "en": "Apa Posisi 'Pole' Sistem Tak Stabil?", "id": "Di Setengah Bidang Kanan." },
  { "en": "Apa Itu 'Fungsi Jendela (Window)'?", "id": "Fungsi Untuk Menganalisis Segmen Sinyal." },
  { "en": "Mengapa 'Windowing' Diperlukan Dalam FFT?", "id": "Untuk Mengurangi Kebocoran Spektral." },
  { "en": "Apa Itu 'Jendela Persegi'?", "id": "Jendela Paling Sederhana (Tanpa Pembobotan)." },
  { "en": "Apa Itu 'Sidelobe'?", "id": "Puncak Kecil Di Luar Puncak Utama." },
  { "en": "Apa Efek 'Jendela Persegi' Pada Sidelobe?", "id": "Menghasilkan Sidelobe Yang Tinggi." },
  { "en": "Apa Itu 'Jendela Hamming'?", "id": "Fungsi Jendela Untuk Mengurangi Sidelobe." },
  { "en": "Apa Itu 'Sinyal Waktu-Nyata (Real-time)'?", "id": "Sinyal Diproses Tanpa Penundaan Signifikan." },
  { "en": "Apa Itu 'Pemrosesan Offline'?", "id": "Sinyal Diproses Setelah Direkam." },
  { "en": "Apa Itu 'Proses Stokastik'?", "id": "Nama Lain Untuk Proses Acak." },
  { "en": "Apa Itu 'Fungsi Kepadatan Probabilitas (PDF)'?", "id": "Mendeskripsikan Kemungkinan Amplitudo Sinyal." },
  { "en": "Apa Itu 'Fungsi Distribusi Kumulatif (CDF)'?", "id": "Probabilitas Amplitudo Di Bawah Nilai." },
  { "en": "Apa Itu 'Nilai Rata-rata (Mean)'?", "id": "Komponen DC (Direct Current) Dari Sinyal Acak." },
  { "en": "Apa Itu 'Varian (Variance)'?", "id": "Ukuran Daya AC (Alternating Current) Sinyal Acak." },
  { "en": "Apa Itu 'Distribusi Seragam (Uniform)'?", "id": "Setiap Nilai Punya Probabilitas Sama." },
  { "en": "Apa Itu 'Distribusi Gaussian'?", "id": "Distribusi Probabilitas Berbentuk Lonceng." },
  { "en": "Apa Nama Lain 'Distribusi Gaussian'?", "id": "Distribusi Normal." },
  { "en": "Apa Itu 'Sinyal I.I.D'?", "id": "Independen Dan Terdistribusi Identik." },
  { "en": "Apa Itu 'Teorema Batas Sentral'?", "id": "Jumlah Variabel Acak Cenderung Normal." },
  { "en": "Apa Itu 'Korelasi Silang'?", "id": "Mengukur Kemiripan Dua Sinyal." },
  { "en": "Apa Itu 'Autokorelasi'?", "id": "Korelasi Sinyal Dengan Versi Gesernya." },
  { "en": "Apa Informasi Dari 'Autokorelasi'?", "id": "Mengungkap Periodisitas Dalam Sinyal." },
  { "en": "Apa Itu 'Kovarian'?", "id": "Ukuran Bagaimana Dua Sinyal Bervariasi." },
  { "en": "Apa Beda 'Kovarian' Dan 'Korelasi'?", "id": "Korelasi Adalah Kovarian Yang Dinormalisasi." },
  { "en": "Apa Itu 'Sinyal Stasioner'?", "id": "Sinyal Acak Dengan Statistik Konstan." },
  { "en": "Apa Itu 'Sinyal Ergodik'?", "id": "Rata-rata Waktu Sama Dengan Rata-rata Statistik." },
  { "en": "Apa Itu 'Kepadatan Spektral Daya (PSD)'?", "id": "Distribusi Daya Sinyal Per Frekuensi." },
  { "en": "Apa Satuan 'PSD (Power Spectral Density)'?", "id": "Watt Per Hertz." },
  { "en": "Apa Itu 'Kepadatan Spektral Energi (ESD)'?", "id": "Distribusi Energi Sinyal Per Frekuensi." },
  { "en": "Apa Itu 'Teorema Wiener-Khinchin'?", "id": "Hubungan Antara Autokorelasi Dan PSD." },
  { "en": "Apa Itu 'Bank Filter'?", "id": "Kumpulan Filter Untuk Memisahkan Frekuensi." },
  { "en": "Apa Itu 'Sinyal Multirate'?", "id": "Sinyal Dengan Laju Sampling Bervariasi." },
  { "en": "Apa Itu 'Desimasi'?", "id": "Mengurangi Laju Sampling Sinyal." },
  { "en": "Apa Itu 'Interpolasi'?", "id": "Meningkatkan Laju Sampling Sinyal." },
  { "en": "Apa Itu 'Filter Adaptif'?", "id": "Filter Yang Dapat Menyesuaikan Koefisiennya." },
  { "en": "Apa Itu 'Algoritma LMS (Least Mean Squares)'?", "id": "Algoritma Umum Untuk Filter Adaptif." },
  { "en": "Apa Itu 'Pembatalan Gema (Echo Cancellation)'?", "id": "Aplikasi Umum Filter Adaptif." },
  { "en": "Apa Itu 'Sistem Identifikasi'?", "id": "Proses Membangun Model Matematis Sistem." },
  { "en": "Apa Itu 'Sinyal Pelatihan (Training Signal)'?", "id": "Sinyal Dikenal Untuk Melatih Sistem." },
  { "en": "Apa Itu 'Sinyal I/Q'?", "id": "Representasi Kompleks Sinyal Passband." },
  { "en": "Apa Itu Komponen 'In-phase (I)'?", "id": "Komponen Yang Searah Dengan Pembawa." },
  { "en": "Apa Itu Komponen 'Quadrature (Q)'?", "id": "Komponen Beda Fasa 90 Derajat." },
  { "en": "Apa Itu 'Ketidakseimbangan I/Q'?", "id": "Ketidaksempurnaan Dalam Modulator/Demodulator I/Q." },
  { "en": "Apa Itu 'Sinyal Chirp'?", "id": "Sinyal Dengan Frekuensi Berubah Linier." },
  { "en": "Apa Itu 'Sinyal Spread Spectrum'?", "id": "Sinyal Yang Energinya Disebar Luas." },
  { "en": "Apa Kepanjangan 'DSSS (Direct-Sequence Spread Spectrum)'?", "id": "Spektrum Tersebar Urutan Langsung." },
  { "en": "Apa Kepanjangan 'FHSS (Frequency-Hopping Spread Spectrum)'?", "id": "Spektrum Tersebar Lompatan Frekuensi." },
  { "en": "Apa Itu 'Kode Pseudo-Noise (PN)'?", "id": "Urutan Biner Mirip Derau." },
  { "en": "Apa Itu 'Sinyal Pita-Sempit'?", "id": "Sinyal Dengan Bandwidth Sempit." },
  { "en": "Apa Itu 'Sinyal Pita-Lebar'?", "id": "Sinyal Dengan Bandwidth Lebar." },
  { "en": "Apa Itu 'Kanal Komunikasi'?", "id": "Medium Fisik Transmisi Sinyal." },
  { "en": "Apa Itu 'Model Kanal'?", "id": "Deskripsi Matematis Perilaku Kanal." },
  { "en": "Apa Itu 'Fading'?", "id": "Fluktuasi Kekuatan Sinyal Yang Diterima." },
  { "en": "Apa Itu 'Multipath Fading'?", "id": "Fading Akibat Pantulan Sinyal." },
  { "en": "Apa Itu 'Shadowing'?", "id": "Pelemahan Akibat Objek Besar." },
  { "en": "Apa Itu 'Path Loss'?", "id": "Pelemahan Akibat Jarak Propagasi." },
  { "en": "Apa Itu 'Kanal AWGN'?", "id": "Kanal Dengan Derau Gaussian Putih Aditif." },
  { "en": "Apa Kepanjangan 'AWGN (Additive White Gaussian Noise)'?", "id": "Derau Gaussian Putih Aditif." },
  { "en": "Apa Itu 'Kapasitas Kanal'?", "id": "Laju Data Maksimal Teoritis." },
  { "en": "Apa Itu 'Teorema Shannon-Hartley'?", "id": "Menentukan Kapasitas Kanal AWGN." },
  { "en": "Apa Itu 'Ekualisasi'?", "id": "Proses Mengkompensasi Distorsi Kanal." },
  { "en": "Apa Itu 'Sinyal Suara (Speech)'?", "id": "Sinyal Akustik Dari Ucapan Manusia." },
  { "en": "Apa Itu 'Vokal'?", "id": "Suara Dengan Getaran Pita Suara." },
  { "en": "Apa Itu 'Konsonan'?", "id": "Suara Dengan Hambatan Aliran Udara." },
  { "en": "Apa Itu 'Forman'?", "id": "Puncak Resonansi Dalam Spektrum Vokal." },
  { "en": "Apa Itu 'Analisis Cepstral'?", "id": "Analisis Untuk Memisahkan Sumber-Filter." },
  { "en": "Apa Itu 'Pitch'?", "id": "Persepsi Frekuensi Dasar Suara." },
  { "en": "Apa Itu 'Sinyal Seismik'?", "id": "Sinyal Getaran Yang Merambat Di Bumi." },
  { "en": "Apa Itu 'Gelombang-P'?", "id": "Gelombang Seismik Kompresional (Cepat)." },
  { "en": "Apa Itu 'Gelombang-S'?", "id": "Gelombang Seismik Geser (Lambat)." },
  { "en": "Apa Itu 'Sinyal Elektromiogram (EMG)'?", "id": "Sinyal Listrik Aktivitas Otot." },
  { "en": "Apa Itu 'Sinyal Elektroensefalogram (EEG)'?", "id": "Sinyal Listrik Aktivitas Otak." },
  { "en": "Apa Itu 'Gelombang Otak Alfa'?", "id": "Osilasi Otak Saat Rileks." },
  { "en": "Apa Itu 'Gelombang Otak Beta'?", "id": "Osilasi Otak Saat Fokus." },
  { "en": "Apa Itu 'Gelombang Otak Delta'?", "id": "Osilasi Otak Saat Tidur Lelap." },
  { "en": "Apa Itu 'Gelombang Otak Theta'?", "id": "Osilasi Otak Saat Mengantuk." },
  { "en": "Apa Itu 'Gelombang Otak Gamma'?", "id": "Osilasi Otak Saat Aktivitas Kognitif." },
  { "en": "Apa Itu 'Sinyal Elektrokardiogram (EKG)'?", "id": "Sinyal Listrik Aktivitas Jantung." },
  { "en": "Apa Itu 'Kompleks QRS'?", "id": "Fitur Utama Dalam Sinyal EKG." },
  { "en": "Apa Itu 'Sinyal Radar'?", "id": "Sinyal Elektromagnetik Untuk Deteksi Objek." },
  { "en": "Apa Itu 'Sinyal Sonar'?", "id": "Sinyal Akustik Untuk Deteksi Bawah Air." },
  { "en": "Apa Itu 'Pemrosesan Array Sinyal'?", "id": "Memproses Sinyal Dari Banyak Sensor." },
  { "en": "Apa Itu 'Beamforming'?", "id": "Mengarahkan Sensitivitas Array Sensor." },
  { "en": "Apa Itu 'Sinyal Gambar'?", "id": "Sinyal Dua Dimensi (Spasial)." },
  { "en": "Apa Itu 'Piksel'?", "id": "Elemen Sampel Dari Sinyal Gambar." },
  { "en": "Apa Itu 'Kontras'?", "id": "Perbedaan Antara Nilai Terang Dan Gelap." },
  { "en": "Apa Itu 'Kecerahan'?", "id": "Tingkat Intensitas Cahaya Rata-rata." },
  { "en": "Apa Itu 'Sistem Diskrit'?", "id": "Sistem Yang Memproses Sinyal Diskrit." },
  { "en": "Apa Itu 'Persamaan Beda'?", "id": "Deskripsi Matematis Sistem Diskrit." },
  { "en": "Apa Itu 'Persamaan Diferensial'?", "id": "Deskripsi Matematis Sistem Kontinu." },
  { "en": "Apa Itu 'Diagram Blok'?", "id": "Representasi Grafis Sebuah Sistem." },
  { "en": "Apa Simbol Untuk 'Penjumlah (Summer)'?", "id": "Lingkaran Dengan Tanda Tambah." },
  { "en": "Apa Simbol Untuk 'Pengali (Multiplier)'?", "id": "Segitiga Atau Simbol Kali." },
  { "en": "Apa Simbol Untuk 'Penunda (Delay)'?", "id": "Kotak Dengan Simbol z⁻¹." },
  { "en": "Apa Itu 'Grafik Aliran Sinyal'?", "id": "Representasi Grafis Lainnya Untuk Sistem." },
  { "en": "Apa Itu 'Realisasi Sistem'?", "id": "Struktur Implementasi Sistem Digital." },
  { "en": "Apa Itu 'Realisasi Direct Form I'?", "id": "Implementasi Langsung Dari Fungsi Transfer." },
  { "en": "Apa Itu 'Realisasi Direct Form II'?", "id": "Implementasi Yang Lebih Efisien Memori." },
  { "en": "Apa Itu 'Realisasi Cascade'?", "id": "Menghubungkan Sistem Orde Rendah Seri." },
  { "en": "Apa Itu 'Realisasi Paralel'?", "id": "Menghubungkan Sistem Orde Rendah Paralel." },
  { "en": "Apa Itu 'Transposisi' Sistem?", "id": "Membalik Arah Panah Grafik Aliran." },
  { "en": "Apa Itu 'Kuantisasi Koefisien'?", "id": "Error Akibat Representasi Bit Terbatas." },
  { "en": "Apa Itu 'Overflow'?", "id": "Error Akibat Hasil Melebihi Batas." },
  { "en": "Apa Itu 'Siklus Batas (Limit Cycle)'?", "id": "Osilasi Kecil Dalam Filter IIR." },
  { "en": "Apa Itu 'Teorema Konvolusi'?", "id": "Konvolusi Di Waktu, Perkalian Di Frekuensi." },
  { "en": "Apa Itu 'Teorema Modulasi'?", "id": "Perkalian Di Waktu, Konvolusi Di Frekuensi." },
  { "en": "Apa Itu 'Sinyal Analitik'?", "id": "Sinyal Kompleks Tanpa Frekuensi Negatif." },
  { "en": "Bagaimana Membuat 'Sinyal Analitik'?", "id": "Dengan Transformasi Hilbert." },
  { "en": "Apa Itu 'Selubung Kompleks (Complex Envelope)'?", "id": "Representasi Baseband Sinyal Passband." },
  { "en": "Apa Itu 'Doppler Shift'?", "id": "Pergeseran Frekuensi Akibat Gerak Relatif." },
  { "en": "Apa Itu 'Efek Doppler'?", "id": "Fenomena Yang Menyebabkan Doppler Shift." },
  { "en": "Apa Itu 'Sinyal Chirp'?", "id": "Sinyal Dengan Frekuensi Berubah Linier." },
  { "en": "Di Mana 'Sinyal Chirp' Digunakan?", "id": "Radar Dan Sonar." },
  { "en": "Apa Itu 'Kompresi Pulsa'?", "id": "Teknik Meningkatkan Resolusi Radar." },
  { "en": "Apa Itu 'Fungsi Ambiguitas'?", "id": "Ukuran Resolusi Radar Di Jarak-Doppler." },
  { "en": "Apa Itu 'Pemrosesan Sinyal Statistik'?", "id": "Memproses Sinyal Menggunakan Model Statistik." },
  { "en": "Apa Itu 'Estimator'?", "id": "Aturan Untuk Memperkirakan Parameter." },
  { "en": "Apa Itu 'Estimator Tak Bias'?", "id": "Estimator Yang Rata-ratanya Benar." },
  { "en": "Apa Itu 'Estimator Konsisten'?", "id": "Estimator Yang Membaik Dengan Data." },
  { "en": "Apa Kepanjangan 'MLE (Maximum Likelihood Estimation)'?", "id": "Estimasi Kemungkinan Maksimum." },
  { "en": "Apa Itu 'Filter Wiener'?", "id": "Filter Optimal Untuk Reduksi Derau." },
  { "en": "Apa Itu 'Filter Kalman'?", "id": "Filter Rekursif Untuk Estimasi Keadaan." },
  { "en": "Apa Itu 'Model Keadaan-Ruang (State-Space)'?", "id": "Representasi Sistem Dengan Variabel Keadaan." },
  { "en": "Apa Itu 'Variabel Keadaan'?", "id": "Set Variabel Pendeskripsi Sistem." },
  { "en": "Apa Itu 'Pemrosesan Sinyal Adaptif'?", "id": "Sistem Yang Belajar Dari Sinyal." },
  { "en": "Apa Itu 'Jaringan Saraf Tiruan (JST)'?", "id": "Model Komputasi Terinspirasi Otak." },
  { "en": "Apa Kepanjangan 'ANN (Artificial Neural Network)'?", "id": "Jaringan Saraf Tiruan." },
  { "en": "Apa Itu 'Neuron' Dalam JST?", "id": "Unit Pemrosesan Dasar." },
  { "en": "Apa Itu 'Aktivasi' Neuron?", "id": "Output Dari Sebuah Neuron." },
  { "en": "Apa Itu 'Lapisan (Layer)' Dalam JST?", "id": "Sekelompok Neuron." },
  { "en": "Apa Itu 'Deep Learning'?", "id": "JST (Jaringan Saraf Tiruan) Dengan Banyak Lapisan." },
  { "en": "Apa Itu 'Pemrosesan Bahasa Alami (NLP)'?", "id": "Pemrosesan Komputer Terhadap Bahasa Manusia." },
  { "en": "Apa Kepanjangan 'NLP (Natural Language Processing)'?", "id": "Pemrosesan Bahasa Alami." },
  { "en": "Apa Itu 'Pengenalan Ucapan (Speech Recognition)'?", "id": "Mengubah Ucapan Menjadi Teks." },
  { "en": "Apa Itu 'Sintesis Ucapan (Speech Synthesis)'?", "id": "Menghasilkan Ucapan Buatan Dari Teks." },
  { "en": "Apa Itu 'Visi Komputer (Computer Vision)'?", "id": "Analisis Komputer Terhadap Gambar-Video." },
  { "en": "Apa Itu 'Deteksi Tepi (Edge Detection)'?", "id": "Menemukan Batas Objek Dalam Gambar." },
  { "en": "Apa Itu 'Segmentasi Gambar'?", "id": "Mempartisi Gambar Menjadi Segmen." },
  { "en": "Apa Itu 'Ekstraksi Fitur'?", "id": "Mengidentifikasi Karakteristik Penting Sinyal." },
  { "en": "Apa Itu 'Klasifikasi Pola'?", "id": "Mengelompokkan Sinyal Berdasarkan Fitur." },
  { "en": "Apa Itu 'Clustering'?", "id": "Mengelompokkan Data Tanpa Label." },
  { "en": "Apa Itu 'Sinyal Satu Dimensi (1D)'?", "id": "Sinyal Dengan Satu Variabel (Waktu)." },
  { "en": "Apa Itu 'Sinyal Dua Dimensi (2D)'?", "id": "Sinyal Dengan Dua Variabel (Gambar)." },
  { "en": "Apa Itu 'Sinyal Tiga Dimensi (3D)'?", "id": "Sinyal Dengan Tiga Variabel (Video)." },
  { "en": "Apa Itu 'Transformasi Kosinus Diskrit (DCT)'?", "id": "Transformasi Terkait Fourier Untuk Data Riil." },
  { "en": "Di Mana 'DCT (Discrete Cosine Transform)' Digunakan?", "id": "Kompresi Gambar JPEG." },
  { "en": "Apa Itu 'Kompresi Lossy'?", "id": "Kompresi Dengan Kehilangan Sebagian Informasi." },
  { "en": "Apa Itu 'Kompresi Lossless'?", "id": "Kompresi Tanpa Kehilangan Informasi." },
  { "en": "Apa Itu 'Entropy Coding'?", "id": "Metode Kompresi Lossless." },
  { "en": "Apa Itu 'Kode Huffman'?", "id": "Contoh Entropy Coding." },
  { "en": "Apa Itu 'Sinyal Sinkron'?", "id": "Sinyal Yang Terkait Dengan Sinyal Clock." },
  { "en": "Apa Itu 'Sinyal Asinkron'?", "id": "Sinyal Yang Tidak Terkait Clock." },
  { "en": "Apa Itu 'Sistem Waktu-Berubah (Time-Varying)'?", "id": "Karakteristik Sistem Berubah Seiring Waktu." },
  { "en": "Apa Itu 'Sistem Periodik Linier (LPV)'?", "id": "Sistem Linier Dengan Parameter Periodik." },
  { "en": "Apa Itu 'Sistem Chaotik'?", "id": "Sistem Deterministik Yang Tampak Acak." },
  { "en": "Apa Itu 'Atraktor Aneh (Strange Attractor)'?", "id": "Konsep Dalam Teori Chaos." },
  { "en": "Apa Itu 'Efek Kupu-kupu (Butterfly Effect)'?", "id": "Sensitivitas Tinggi Terhadap Kondisi Awal." },
  { "en": "Apa Itu 'Sinyal Fraktal'?", "id": "Sinyal Dengan Pola Berulang Di Skala." },
  { "en": "Apa Itu 'Dimensi Fraktal'?", "id": "Ukuran Kompleksitas Sinyal Fraktal." },
  { "en": "Apa Itu 'Sinyal EKG (Elektrokardiogram)'?", "id": "Sinyal Listrik Jantung." },
  { "en": "Apa Itu 'Interval PR'?", "id": "Ukuran Waktu Konduksi Jantung." },
  { "en": "Apa Itu 'Segmen ST'?", "id": "Bagian Penting Dalam Analisis EKG." },
  { "en": "Apa Itu 'Variabilitas Detak Jantung (HRV)'?", "id": "Variasi Waktu Antara Detak Jantung." },
  { "en": "Apa Kepanjangan 'HRV (Heart Rate Variability)'?", "id": "Variabilitas Detak Jantung." },
  { "en": "Apa Itu 'Analisis Sinyal Spasial'?", "id": "Menganalisis Sinyal Yang Bervariasi Di Ruang." },
  { "en": "Apa Itu 'Array Sensor'?", "id": "Sekumpulan Sensor Untuk Pengukuran Spasial." },
  { "en": "Apa Itu 'Beamforming'?", "id": "Mengarahkan Sensitivitas Array Sensor." },
  { "en": "Apa Itu 'Estimasi Arah Kedatangan (DOA)'?", "id": "Menentukan Arah Asal Sinyal." },
  { "en": "Apa Kepanjangan 'DOA (Direction of Arrival)'?", "id": "Arah Kedatangan." },
  { "en": "Apa Itu 'Musik'?", "id": "Algoritma Estimasi DOA Resolusi Tinggi." },
  { "en": "Apa Itu 'Sinyal Ganda (Dual Signal)'?", "id": "Konsep Dalam Dualitas Sinyal." },
  { "en": "Apa Itu 'Sistem Ganda (Dual System)'?", "id": "Konsep Dalam Dualitas Sistem." },
  { "en": "Apa Itu 'Hilbert Space'?", "id": "Ruang Vektor Untuk Analisis Sinyal." },
  { "en": "Apa Itu 'Orthogonal Basis'?", "id": "Set Fungsi Dasar Yang Saling Ortogonal." },
  { "en": "Apa Itu 'Sinyal Pita Suara (Voiceband)'?", "id": "Rentang Frekuensi Suara Manusia." },
  { "en": "Apa Itu 'Modem'?", "id": "Modulator-Demodulator." },
  { "en": "Apa Itu 'Sinyal DTMF (Dual-Tone Multi-Frequency)'?", "id": "Sinyal Nada Tombol Telepon." },
  { "en": "Apa Itu 'Cross-talk'?", "id": "Gangguan Antar Kanal Sinyal." },
  { "en": "Apa Itu 'Sinyal Jam (Clock Signal)'?", "id": "Sinyal Periodik Untuk Sinkronisasi." },
  { "en": "Apa Itu 'Tepi Naik (Rising Edge)'?", "id": "Transisi Sinyal Dari Rendah Ke Tinggi." },
  { "en": "Apa Itu 'Tepi Turun (Falling Edge)'?", "id": "Transisi Sinyal Dari Tinggi Ke Rendah." },
  { "en": "Apa Beda 'Sinyal Energi' Dan 'Sinyal Daya'?", "id": "Energi Terbatas, Daya Rata-rata Terbatas." },
  { "en": "Apa Beda 'Sistem Kausal' Dan 'Sistem Stabil'?", "id": "Dua Properti Sistem Yang Berbeda." },
  { "en": "Apa Beda 'Filter Analog' Dan 'Digital'?", "id": "Analog Komponen Fisik, Digital Matematis." },
  { "en": "Apa Hubungan 'Pole' Dan 'Stabilitas Sistem'?", "id": "Lokasi Pole Menentukan Stabilitas." },
  { "en": "Apa Hubungan 'Bandwidth' Dan 'Waktu Naik'?", "id": "Bandwidth Besar, Waktu Naik Cepat." },
  { "en": "Apa Itu 'Fenomena Gibbs'?", "id": "Overshoot Dekat Diskontinuitas Sinyal." },
  { "en": "Apa Itu 'Filter Wiener'?", "id": "Filter Optimal Untuk Mengurangi Derau." },
  { "en": "Apa Itu 'Filter Kalman'?", "id": "Filter Adaptif Untuk Estimasi Keadaan." },
  { "en": "Apa Itu 'Matched Filter'?", "id": "Filter Optimal Untuk Deteksi Sinyal." },
  { "en": "Apa Itu 'Kriteria Nyquist Untuk ISI'?", "id": "Syarat Untuk Transmisi Tanpa ISI." },
  { "en": "Apa Itu 'Sinyal Keluaran Sensor'?", "id": "Sinyal Analog Representasi Besaran Fisik." },
  { "en": "Apa Fungsi 'Amplifier' Dalam Rantai Sinyal?", "id": "Menguatkan Sinyal Lemah Dari Sensor." },
  { "en": "Apa Itu 'Operator Linier'?", "id": "Operator Yang Memenuhi Prinsip Superposisi." },
  { "en": "Apa Itu 'Ruang Vektor' Sinyal?", "id": "Ruang Abstrak Tempat Sinyal Berada." },
  { "en": "Apa Itu 'Produk Dalam (Inner Product)' Sinyal?", "id": "Ukuran Proyeksi Satu Sinyal." },
  { "en": "Apa Itu 'Diagram Konstelasi'?", "id": "Visualisasi Simbol Modulasi Digital." },
  { "en": "Apa Itu 'Diagram Mata (Eye Diagram)'?", "id": "Visualisasi Kualitas Sinyal Digital." },
  { "en": "Apa Beda 'Source Coding' Dan 'Channel Coding'?", "id": "Source Kompresi, Channel Tambah Redundansi." },
  { "en": "Apa Itu 'Polarisasi'?", "id": "Arah Osilasi Gelombang Transversal." },
  { "en": "Apa Beda 'Difraksi' Dan 'Refraksi'?", "id": "Difraksi Menyebar, Refraksi Membelok." },
  { "en": "Apa Itu 'Jendela (Window) Persegi'?", "id": "Fungsi Jendela Paling Sederhana." },
  { "en": "Apa Itu 'Jendela Hamming'?", "id": "Fungsi Jendela Untuk Kurangi Kebocoran." },
  { "en": "Apa Itu 'Sidelobe'?", "id": "Puncak Kecil Di Luar Puncak Utama." },
  { "en": "Apa Itu 'Mainlobe'?", "id": "Puncak Utama Dalam Respons Frekuensi." },
  { "en": "Apa Itu 'Lebar Mainlobe'?", "id": "Ukuran Lebar Puncak Utama." },
  { "en": "Apa Itu 'Sinyal Kausatif'?", "id": "Sinyal Yang Nol Untuk Waktu < 0." },
  { "en": "Apa Itu 'Sinyal Fasa Minimum'?", "id": "Sinyal Dengan Tundaan Energi Terkecil." },
  { "en": "Apa Itu 'Sinyal Fasa Linier'?", "id": "Sinyal Dengan Tundaan Grup Konstan." },
  { "en": "Apa Itu 'Hilbert Transform'?", "id": "Menggeser Fasa Semua Komponen 90 Derajat." },
  { "en": "Apa Itu 'Sinyal Analitik'?", "id": "Sinyal Kompleks Tanpa Frekuensi Negatif." },
  { "en": "Apa Itu 'Amplifikasi'?", "id": "Proses Menguatkan Amplitudo Sinyal." },
  { "en": "Apa Itu 'Atenuasi'?", "id": "Proses Melemahkan Amplitudo Sinyal." },
  { "en": "Apa Itu 'Gain'?", "id": "Faktor Penguatan Atau Pelemahan." },
  { "en": "Apa Itu 'Desibel (dB)'?", "id": "Satuan Logaritmik Untuk Mengukur Gain." },
  { "en": "Apa Itu 'Sistem Stabil BIBO'?", "id": "Bounded-Input, Bounded-Output." },
  { "en": "Apa Itu 'Sistem Stabil Asimtotik'?", "id": "Respons Cenderung Nol Tanpa Input." },
  { "en": "Apa Itu 'Sistem Stabil Marginal'?", "id": "Sistem Yang Berosilasi Tanpa Redaman." },
  { "en": "Apa Itu 'Mode Normal'?", "id": "Pola Getaran Dasar Sistem." },
  { "en": "Apa Itu 'Eigenvalue'?", "id": "Merepresentasikan Skala Mode Normal." },
  { "en": "Apa Itu 'Eigenvector'?", "id": "Merepresentasikan Bentuk Mode Normal." },
  { "en": "Apa Itu 'Sinyal Orto-normal'?", "id": "Sinyal Ortogonal Dengan Energi Satu." },
  { "en": "Apa Itu 'Sinyal Ortogonal'?", "id": "Sinyal Yang Tidak Berkorelasi." },
  { "en": "Apa Itu 'Ruang Sinyal'?", "id": "Representasi Geometris Dari Sinyal." },
  { "en": "Apa Itu 'Dasar (Basis)' Sinyal?", "id": "Set Sinyal Pembentuk Sinyal Lain." },
  { "en": "Apa Itu 'Deret Taylor'?", "id": "Aproksimasi Sinyal Menggunakan Turunan." },
  { "en": "Apa Itu 'Sistem Non-Linier'?", "id": "Sistem Yang Tidak Mematuhi Superposisi." },
  { "en": "Apa Itu 'Linierisasi'?", "id": "Membuat Aproksimasi Linier Sistem Non-Linier." },
  { "en": "Apa Itu 'Bifurkasi'?", "id": "Perubahan Kualitatif Perilaku Sistem." },
  { "en": "Apa Itu 'Chaos'?", "id": "Perilaku Kompleks Dalam Sistem Deterministik." },
  { "en": "Apa Itu 'Fraktal'?", "id": "Struktur Geometris Dengan Pola Berulang." },
  { "en": "Apa Itu 'Sistem Diskrit'?", "id": "Nama Lain Untuk Sistem Waktu-Diskrit." },
  { "en": "Apa Itu 'Persamaan Beda (Difference Equation)'?", "id": "Deskripsi Matematis Sistem Diskrit." },
  { "en": "Apa Itu 'Persamaan Diferensial'?", "id": "Deskripsi Matematis Sistem Kontinu." },
  { "en": "Apa Itu 'Integrasi'?", "id": "Operasi Matematis Penjumlahan Kontinu." },
  { "en": "Apa Itu 'Diferensiasi'?", "id": "Operasi Matematis Laju Perubahan." },
  { "en": "Apa Itu 'Sinyal Vokal'?", "id": "Sinyal Suara Yang Dihasilkan Manusia." },
  { "en": "Apa Itu 'Pita Suara (Vocal Cord)'?", "id": "Sumber Sinyal Vokal Periodik." },
  { "en": "Apa Itu 'Saluran Vokal (Vocal Tract)'?", "id": "Bertindak Sebagai Filter Pembentuk Suara." },
  { "en": "Apa Itu 'Forman'?", "id": "Puncak Resonansi Dalam Spektrum Vokal." },
  { "en": "Apa Itu 'Sibilan'?", "id": "Suara Desis Frekuensi Tinggi." },
  { "en": "Apa Itu 'Sinyal Seismik'?", "id": "Sinyal Getaran Bumi." },
  { "en": "Apa Itu 'Sinyal Biomedis'?", "id": "Sinyal Yang Berasal Dari Sistem Biologis." },
  { "en": "Apa Itu 'Sistem Invertibel'?", "id": "Input Dapat Dipulihkan Dari Output." },
  { "en": "Apa Itu 'Sistem Invers'?", "id": "Sistem Yang Membatalkan Efek Sistem Lain." },
  { "en": "Apa Itu 'Teorema Wiener-Khinchin'?", "id": "Hubungan Antara Autokorelasi Dan PSD." },
  { "en": "Apa Beda 'Stasioner' Dan 'Ergodik'?", "id": "Ergodisitas Implikasikan Stasioner." },
  { "en": "Apa Itu 'Distribusi Gaussian'?", "id": "Distribusi Probabilitas Berbentuk Lonceng." },
  { "en": "Apa Itu 'Garis Fraunhofer'?", "id": "Garis Serapan Dalam Spektrum Matahari." },
  { "en": "Apa Itu 'Koherensi Temporal'?", "id": "Korelasi Fasa Sinyal Seiring Waktu." },
  { "en": "Apa Itu 'Koherensi Spasial'?", "id": "Korelasi Fasa Sinyal Di Ruang." },
  { "en": "Apa Itu 'Panjang Koherensi'?", "id": "Jarak Dimana Sinyal Tetap Koheren." },
  { "en": "Apa Itu 'Polarisasi Linier'?", "id": "Osilasi Gelombang Dalam Satu Bidang." },
  { "en": "Apa Itu 'Polarisasi Sirkular'?", "id": "Vektor Medan Listrik Berputar." },
  { "en": "Apa Kepanjangan 'SWR (Standing Wave Ratio)'?", "id": "Rasio Gelombang Tegangan Berdiri." },
  { "en": "Apa Arti 'SWR (Standing Wave Ratio)' 1:1?", "id": "Transfer Daya Sempurna, Tanpa Pantulan." },
  { "en": "Apa Itu 'Phon'?", "id": "Satuan Kenyaringan Suara Subjektif." },
  { "en": "Apa Itu 'Sone'?", "id": "Satuan Lain Kenyaringan Suara." },
  { "en": "Apa Itu 'Intensitas Akustik'?", "id": "Daya Akustik Per Satuan Luas." },
  { "en": "Apa Penyebab 'Kebocoran Spektral'?", "id": "Efek Jendela (Windowing) Pada Sinyal." },
  { "en": "Apa Itu 'Scalloping Loss'?", "id": "Kerugian Amplitudo Akibat Bin FFT." },
  { "en": "Apa Arti Bagian Riil Frekuensi Kompleks?", "id": "Faktor Peluruhan Atau Pertumbuhan." },
  { "en": "Apa Arti Bagian Imajiner Frekuensi Kompleks?", "id": "Frekuensi Osilasi Sinusoidal." },
  { "en": "Apa Itu 'Fungsi Jendela Hamming'?", "id": "Fungsi Jendela Untuk Kurangi Kebocoran." },
  { "en": "Apa Itu 'Fungsi Jendela Hanning'?", "id": "Fungsi Jendela Populer Lainnya." },
  { "en": "Apa Itu 'Fungsi Jendela Blackman'?", "id": "Fungsi Jendela Dengan Sidelobe Sangat Rendah." },
  { "en": "Apa Itu 'Mode Getaran'?", "id": "Pola Spesifik Getaran Suatu Sistem." },
  { "en": "Apa Itu 'Frekuensi Mode Normal'?", "id": "Frekuensi Osilasi Setiap Mode." },
  { "en": "Apa Itu 'Sistem Waktu-Berubah (Time-Varying)'?", "id": "Perilaku Sistem Berubah Seiring Waktu." },
  { "en": "Apa Itu 'Sistem Kuantum'?", "id": "Sistem Yang Dideskripsikan Mekanika Kuantum." },
  { "en": "Apa Itu 'Sinyal Kuadratik'?", "id": "Sinyal Berbentuk Parabola." },
  { "en": "Apa Itu 'Sinyal Step Satuan'?", "id": "Nama Lain Untuk Fungsi Step." },
  { "en": "Apa Itu 'Sinyal Impuls Satuan'?", "id": "Nama Lain Untuk Fungsi Impuls." },
  { "en": "Apa Itu 'Integral Konvolusi'?", "id": "Rumus Matematis Untuk Konvolusi." },
  { "en": "Apa Itu 'Jeda Grup (Group Delay)'?", "id": "Turunan Fasa Terhadap Frekuensi Sudut." },
  { "en": "Apa Arti 'Jeda Grup' Negatif?", "id": "Puncak Selubung Keluar Sebelum Puncak." },
  { "en": "Apa Itu 'Sinyal Fasa Campuran (Mixed-Phase)'?", "id": "Sinyal Yang Bukan Fasa Minimum/Maksimum." }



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

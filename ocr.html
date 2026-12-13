
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>OCR Kartu Pelajar</title>

  <script src="https://cdn.jsdelivr.net/npm/tesseract.js@5/dist/tesseract.min.js"></script>

  <style>
    body {
      font-family: Arial, sans-serif;
      background: #f1f5f9;
      padding: 15px;
      text-align: center;
      color: #1e293b;
    }

    .box {
      max-width: 500px;
      margin: auto;
      background: white;
      padding: 18px;
      border-radius: 12px;
    }

    video {
      width: 100%;
      margin-top: 15px;
      border-radius: 10px;
      background: black;
    }

    button {
      width: 100%;
      padding: 15px;
      margin-top: 12px;
      border: 0;
      border-radius: 8px;
      background: #166534;
      color: white;
      font-weight: bold;
      font-size: 16px;
    }

    button:disabled {
      opacity: .5;
    }

    #status {
      margin-top: 15px;
      padding: 13px;
      background: #e2e8f0;
      border-radius: 8px;
      line-height: 1.5;
    }

    #hasil {
      font-size: 22px;
      font-weight: bold;
      color: #166534;
      margin-top: 12px;
    }
  </style>
</head>

<body>
<div class="box">

  <h2>SCAN KARTU PELAJAR</h2>
  <p>SMA NEGERI 1 SIMPANG EMPAT</p>

  <video id="video" autoplay playsinline></video>

  <button id="btnBaca" onclick="bacaKartu()">
    BACA NISN
  </button>

  <button onclick="mulaiKamera()" style="background:#2563eb">
    AKTIFKAN KAMERA
  </button>

  <div id="status">
    Tekan AKTIFKAN KAMERA untuk memulai.
  </div>

  <div id="hasil"></div>

</div>

<script>
let stream = null;
let worker = null;
let sedangProses = false;

const video = document.getElementById('video');
const statusBox = document.getElementById('status');
const hasilBox = document.getElementById('hasil');
const tombol = document.getElementById('btnBaca');

async function mulaiKamera() {
  try {
    statusBox.textContent = 'Meminta izin kamera...';

    if (!navigator.mediaDevices ||
        !navigator.mediaDevices.getUserMedia) {
      throw new Error('Browser tidak mendukung kamera.');
    }

    if (stream) {
      stream.getTracks().forEach(t => t.stop());
    }

    stream = await navigator.mediaDevices.getUserMedia({
      video: {
        facingMode: { ideal: 'environment' },
        width: { ideal: 1280 },
        height: { ideal: 720 }
      },
      audio: false
    });

    video.srcObject = stream;
    await video.play();

    statusBox.textContent =
      'Kamera aktif. Letakkan kartu di depan kamera dan pastikan NISN terlihat jelas.';

  } catch (e) {
    statusBox.textContent =
      'Kamera gagal dibuka: ' + e.message;
  }
}

async function bacaKartu() {
  if (sedangProses) return;

  if (!stream || !video.videoWidth) {
    statusBox.textContent = 'Aktifkan kamera terlebih dahulu.';
    return;
  }

  sedangProses = true;
  tombol.disabled = true;
  hasilBox.textContent = '';

  try {
    statusBox.textContent = 'Mengambil gambar kartu...';

    const canvas = document.createElement('canvas');
    const ctx = canvas.getContext('2d');

    canvas.width = video.videoWidth;
    canvas.height = video.videoHeight;

    ctx.drawImage(video, 0, 0, canvas.width, canvas.height);

    statusBox.textContent = 'Membaca tulisan pada kartu...';

    if (!worker) {
      worker = await Tesseract.createWorker('eng', 1, {
        logger: function(info) {
          if (info.status === 'recognizing text') {
            statusBox.textContent =
              'Proses OCR: ' +
              Math.round(info.progress * 100) + '%';
          }
        }
      });

      await worker.setParameters({
        tessedit_char_whitelist: '0123456789',
        tessedit_pageseg_mode: '11'
      });
    }

    const hasilOCR = await worker.recognize(canvas);
    const teks = hasilOCR.data.text || '';

    console.log('Hasil OCR:', teks);

    const angka = teks.match(/\d{10}/g) || [];
    const kandidat = [...new Set(angka)];

    if (kandidat.length === 0) {
      throw new Error(
        'NISN belum terbaca. Dekatkan kartu, perbaiki pencahayaan, lalu coba lagi.'
      );
    }

    if (kandidat.length > 1) {
      throw new Error(
        'Ada beberapa nomor terbaca. Pastikan NISN terlihat jelas dan coba lagi.'
      );
    }

    const nisn = kandidat[0];

    hasilBox.textContent = 'NISN: ' + nisn;
    statusBox.textContent = 'NISN berhasil dibaca. Mengirim ke aplikasi...';

    if (window.opener && !window.opener.closed) {
      window.opener.postMessage({
        type: 'OCR_RESULT',
        nisn: nisn
      }, 'https://script.google.com');

      statusBox.textContent =
        'Berhasil dikirim. Silakan kembali ke aplikasi perpustakaan.';

      stream.getTracks().forEach(t => t.stop());
      stream = null;

      setTimeout(() => window.close(), 1200);

    } else {
      throw new Error('Aplikasi utama tidak ditemukan. Buka OCR dari aplikasi peminjaman.');
    }

  } catch (e) {
    statusBox.textContent = e.message || String(e);
  } finally {
    sedangProses = false;
    tombol.disabled = false;
  }
}

window.addEventListener('beforeunload', function() {
  if (stream) {
    stream.getTracks().forEach(t => t.stop());
  }
});
</script>
</body>
</html>

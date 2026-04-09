<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulir Pengiriman Barang</title>
    <style>
        /* Gaya CSS */
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            background-color: #f8f8f8;
        }

        .container {
            max-width: 650px;
            margin: 0 auto;
            padding: 30px;
            background-color: #ffffff;
            border: 1px solid #ddd;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        h2 {
            border-bottom: 3px solid #007bff;
            padding-bottom: 8px;
            margin-top: 25px;
            color: #333;
        }

        label {
            display: block;
            margin-top: 15px;
            font-weight: bold;
            color: #555;
        }

        input[type="text"] {
            width: 98%;
            padding: 10px 0;
            margin-top: 5px;
            border: none;
            border-bottom: 2px dashed #000;
            box-sizing: border-box;
            background-color: transparent;
            font-size: 16px;
        }

        .buttons {
            margin-top: 40px;
            text-align: center;
        }

        button {
            padding: 12px 20px;
            margin: 0 8px;
            cursor: pointer;
            border: none;
            border-radius: 6px;
            font-weight: bold;
            transition: background-color 0.3s, transform 0.1s;
        }

        button:hover {
            transform: translateY(-2px);
        }

        #whatsappButton {
            background-color: #25D366; 
            color: white;
        }

        #printButton {
            background-color: #007bff; 
            color: white;
        }

        #backButton {
            background-color: #6c757d; 
            color: white;
        }

        /* Gaya khusus untuk saat dicetak */
        @media print {
            .buttons {
                display: none;
            }
            body {
                margin: 0;
                background-color: #fff;
            }
            .container {
                box-shadow: none;
                border: none;
                padding: 0;
            }
            input[type="text"] {
                border-bottom: 1px solid #000; 
            }
        }
    </style>
</head>
<body>

    <div class="container">

        <h2>👤 Data Pengirim:</h2>
        
        <label for="pengirim-nama">Nama:</label>
        <input type="text" id="pengirim-nama" name="pengirim-nama" required>

        <label for="pengirim-alamat">Alamat:</label>
        <input type="text" id="pengirim-alamat" name="pengirim-alamat" required>

        <label for="pengirim-hp">No HP:</label>
        <input type="text" id="pengirim-hp" name="pengirim-hp" required>

        <h2>📦 Data Penerima:</h2>
        
        <label for="penerima-nama">Nama:</label>
        <input type="text" id="penerima-nama" name="penerima-nama" required>

        <label for="penerima-alamat">Alamat:</label>
        <input type="text" id="penerima-alamat" name="penerima-alamat" required>

        <label for="penerima-jenispesanan">Jenis pesanan:</label>
        <input type="text" id="penerima-jenispesanan" name="penerima-jenispesanan" required>

        <label for="penerima-hp">No HP:</label>
        <input type="text" id="penerima-hp" name="penerima-hp" required>

        <hr style="margin: 30px 0;">

        <div class="buttons">
            <button id="whatsappButton" onclick="sendViaWhatsApp()">📲 Kirim via WA</button>
            <button id="printButton" onclick="window.print()">🖨️ Cetak</button>
            <button id="backButton" onclick="window.history.back()">⬅️ Kembali</button>
        </div>
    </div>

    <script>
        function sendViaWhatsApp() {
            // Ambil data dari semua input menggunakan ID yang sudah diseragamkan
            const pNama = document.getElementById('penerima-nama').value;
            const pAlamat = document.getElementById('penerima-alamat').value;
            const pJenisPesanan = document.getElementById('penerima-jenispesanan').value; // Pengambilan data Jenis Pesanan sudah benar
            const pHp = document.getElementById('penerima-hp').value;
            
            const gNama = document.getElementById('pengirim-nama').value;
            const gAlamat = document.getElementById('pengirim-alamat').value;
            const gHp = document.getElementById('pengirim-hp').value;

            // Format pesan
            const message =
                            `*DATA PENGIRIM*\n` +
                            `Nama: ${gNama}\n` +
                            `Alamat: ${gAlamat}\n` +
                            `No HP: ${gHp}\n\n` +             
                            `*DATA PENERIMA*\n` +
                            `Nama: ${pNama}\n` +
                            `Alamat: ${pAlamat}\n` +
                            `Jenis Pesanan: ${pJenisPesanan}\n` +
                            `No HP: ${pHp}\n\n` +
                            `=============================\n` +
                            `TERIMA KASIH sudah pesan di MITRA KAMI,
semoga hewannya pada sehat Aamiin.`;
            
            // Encode pesan
            const encodedMessage = encodeURIComponent(message);

            // GANTI NOMOR INI dengan nomor WA tujuan Anda! (Format: 62xxxxxxxxx)
            const targetNumber = ''; 

            // Buat link WhatsApp dan buka di tab baru
            const waLink = `https://wa.me/${targetNumber}?text=${encodedMessage}`;
            window.open(waLink, '_blank');
        }
    </script>

</body>
</html>

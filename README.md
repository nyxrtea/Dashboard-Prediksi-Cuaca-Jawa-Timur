# Dashboard Prediksi Curah Hujan — Jawa Timur

## Ringkasan Proyek
Dashboard ini adalah aplikasi Streamlit untuk menampilkan prediksi curah hujan provinsi Jawa Timur menggunakan model ordinal (CNN-LSTM) dengan pendekatan sequence-to-sequence. Input utama model adalah citra satelit (Himawari-9) dan data dari AWS (Automatic Weather Stations). Hasil ditampilkan dalam bentuk peta interaktif, tabel, grafik tren, real-time weather, dan opsi ekspor.

Teknologi utama:
- Streamlit (UI)
- Folium + streamlit_folium (peta interaktif)
- TensorFlow / Keras (model)
- GeoPandas (geojson)
- NumPy / Pandas (data)
- Open-Meteo (data cuaca real-time)
- Matplotlib / Altair (visualisasi)

Inti aplikasi: `app.py`

---

## Cara Menjalankan
1. Siapkan virtual environment (direkomendasikan).
2. Install dependensi:
   ```bash
   pip install -r requirements.txt
   ```
   Jika tidak ada `requirements.txt`, minimal install:
   - streamlit, geopandas, folium, streamlit-folium, tensorflow, joblib, matplotlib, altair, scikit-learn, requests, pandas, numpy
3. Pastikan file resource tersedia di folder yang sama:
   - `model_ordinal_final.h5` (model Keras dengan custom layer `Attention`)
   - `X_full_seq2seq.npy` (input sequence dataset)
   - `metadata_full_seq2seq.csv` (metadata timestamp & station)
   - `scaler_jatim_final.pkl` (opsional — scaler untuk inverse transform)
   - `jawa-timur-simplified-topo.json` atau `kabupaten_jatim.geojson` (geojson)
4. Jalankan:
   ```bash
   streamlit run app.py
   ```

---

## Struktur File & Peran Utama
- `app.py` — Aplikasi Streamlit utama. Semua UI, pemanggilan model, pemrosesan prediksi, peta, tabel, grafik, dan export berada di sini.
  - Bagian inisialisasi, CSS, dan set_page_config (awal file).
  - Inisialisasi `st.session_state` dan definisi custom Keras layer `Attention`.
  - `load_resources()` — memuat model, X_full, df_meta, scaler, gdf (geojson). (contoh: di file terlihat pada blok ~baris 93–109)
  - `proses_prediksi()` — logika utama untuk memilih batch berdasarkan tanggal & jam, menjalankan inferensi model, mengonversi probabilitas ke kelas ordinal, menyusun hasil prediksi & aktual, mengisi `st.session_state`. (beberapa bagian penting terlihat di blok ~baris 125–180 dan 165–182)
  - `fetch_real_time_weather(kab)` — memanggil API Open-Meteo untuk data cuaca real-time per kabupaten/kota.
  - UI sidebar — pemilihan peta dasar, daftar kabupaten/kota, input tanggal/waktu, tombol eksekusi prediksi.
  - Tampilan utama: tabs
    - "Peta Prediksi" — peta folium yang menampilkan nilai prediksi per kabupaten.
    - "Real-Time Cuaca" — metrik & chart 12 jam menggunakan Open-Meteo.
    - "Tabel Data" — tabel prediksi & tabel data aktual.
    - "Grafik Tren" — grafik tren prediksi vs aktual per kabupaten (Altair).
    - "Export" — tombol download untuk CSV & grafik.
- Resources (data/model) — tidak termasuk di repo ini (pastikan tersedia):
  - `model_ordinal_final.h5`
  - `X_full_seq2seq.npy`
  - `metadata_full_seq2seq.csv`
  - `scaler_jatim_final.pkl` (opsional)
  - `jawa-timur-simplified-topo.json` atau `kabupaten_jatim.geojson`

---

## Alur Data & Logika Utama
1. Pengguna memilih tanggal & waktu (di sidebar).
2. Tekan tombol "Cari dan Prediksi" → memanggil `proses_prediksi()`.
3. `proses_prediksi()`:
   - Menentukan batch metadata (`df_meta`) untuk timestamp yang dipilih.
   - Mengambil indeks yang sesuai, membentuk `X_batch = X_full[indices]`.
   - Menjalankan `model.predict(X_batch)` menghasilkan `y_probs`.
   - Mengambil nilai historis curah hujan dari `X_batch` (jika ada, dengan inverse transform bila `scaler` tersedia).
   - Mentransformasikan probabilitas ke kelas ordinal dengan fungsi `decode()`/`get_lvl()`.
   - Menyusun dict hasil:
     - `hasil_pred` : { "Kabupaten": {timenode: class_int} }
     - `raw_rain_pred` : { "Kabupaten": {timenode: mm_value} } (nilai mm historis/hasil)
     - `hasil_actual` / `raw_rain_actual` : data aktual bila tersedia
   - Menghitung akurasi (jika y_true tersedia) dan menyimpan semua ke `st.session_state`.
4. UI mengambil `st.session_state` untuk menampilkan peta, tabel, grafik, peringatan dini, dan tombol ekspor.

Waktu (time nodes) yang digunakan dalam kode:
- times_hist = [-60, -50, -40, -30, -20, -10] (riwayat 6 langkah 10 menit)
- times_future = [10, 20, 30, 40, 50, 60] (prediksi 6 langkah ke depan per 10 menit)
- Di UI juga ada pilihan waktu peta (T±n menit)

Format struktur `data_prediksi` (contoh):
```py
{
  "Sidoarjo": { -60: 0, -50: 0, ..., 10: 1, 20: 2, ... },
  "Malang": { ... }
}
```
Keterangan kelas ordinal: 0 = Tidak Hujan, 1 = Ringan, 2 = Lebat

---

## Penjelasan Fungsi / Modul Penting (poin per poin)
- load_resources()
  - Memuat model Keras: `load_model('model_ordinal_final.h5', custom_objects={'Attention': Attention}, compile=False)`
  - Memuat X_full (`.npy`) dan metadata CSV, mengkonversi kolom Tanggal ke datetime.
  - Mencoba memuat `scaler_jatim_final.pkl`.
  - Memuat geojson (preferensi `jawa-timur-simplified-topo.json`, fallback `kabupaten_jatim.geojson`).
  - Menormalkan CRS kalau belum di-set dan menentukan nama kolom kabupaten yang tersedia.
  - Menghasilkan `lookup_dict` untuk mapping station → kabupaten.

- Attention (custom Keras Layer)
  - Custom layer yang dibutuhkan saat load model. Tanpa mendefinisikannya, model tidak akan ter-load.

- proses_prediksi()
  - Fungsi paling krusial: membaca widget Tanggal & Jam, mengambil batch yang sesuai, menjalankan prediksi, menguraikan hasil ke level hujan, menyimpan hasil ke `st.session_state`.
  - Menangani kasus tidak ada data untuk waktu yang dipilih (set `data_prediksi = "KOSONG"`).
  - Menghitung `model_accuracy` menggunakan sklearn jika tersedia ground truth.

- fetch_real_time_weather(kab)
  - Memanggil API Open-Meteo berdasarkan koordinat geometry dari `gdf` untuk kabupaten yang dipilih.
  - Mengambil current weather serta hourly forecast (12 jam ke depan) dan menampilkan metrik serta chart.

- Rendering Peta (Folium)
  - Membangun Folium map dengan berbagai base layers dan GeoJson untuk kabupaten.
  - `get_style(feature, t)` menentukan style polygon berdasarkan prediksi Tn.
  - Menambahkan kontrol, legenda HTML, serta opsi fullscreen.
  - Ditampilkan lewat `st_folium()` untuk integrasi di Streamlit.

- UI & Tabs
  - Metric cards (Jam, Jumlah AWS, Akurasi Model).
  - Tab “Peta Prediksi” menampilkan peringatan dini jika ada kabupaten dengan level `2` (Hujan Lebat).
  - Tab “Real-Time Cuaca” memuat data Open-Meteo per kabupaten terpilih.
  - Tab “Tabel Data” & “Grafik Tren” memvisualisasikan prediksi vs aktual.
  - Tab “Export” menyediakan tombol download CSV/gambar.

---

## Interpretasi Tampilan & Output
- Peta: warna/warna gradien mewakili level prediksi pada waktu yang dipilih (T±n menit). Hover menampilkan nama kabupaten.
- Tabel Prediksi: menampilkan level ordinal untuk setiap waktu pada kolom T{+/-n} menit.
- Tabel Data Aktual: bila data aktual tersedia, ditampilkan untuk perbandingan.
- Grafik Tren: plotting nilai mm prediksi vs aktual; menggunakan Altair untuk interaktivitas.
- Export: CSV berisi prediksi per kabupaten, dan download grafik PNG.

---

## Tips Pengembangan & Perbaikan Umum
- Jika model gagal dimuat:
  - Pastikan `model_ordinal_final.h5` ada, dan custom layer `Attention` didefinisikan sama persis seperti saat training.
- Jika geojson tidak ditampilkan / error CRS:
  - Periksa CRS geojson; kode mencoba set `EPSG:4326` bila kosong.
- Jika `X_full_seq2seq.npy` tidak sesuai shape:
  - Periksa dimensi: seharusnya bentuk (N, timesteps, features). Kode mengakses `X_batch[:, :, -1]` untuk curah hujan history.
- Untuk memperbarui model:
  - Ganti file `.h5` yang relevan dan restart Streamlit.
  - Pastikan nama file & custom layers konsisten.
- Jika API Open-Meteo mengubah format:
  - Periksa keys `current_weather` dan `hourly` serta field `precipitation`, `temperature_2m`, `relative_humidity_2m`.

---

## Troubleshooting Cepat
- Error: `Gagal memuat resource: <error>`
  - Jalankan aplikasi di terminal untuk melihat traceback lengkap. Periksa nama file resource yang hilang.
- Error: `ValueError: Unknown layer: Attention`
  - Pastikan `Attention` class dideklarasikan sebelum pemanggilan `load_model()`.
- Peta tidak muncul atau tampilan rusak:
  - Pastikan `streamlit_folium` terinstall; cek juga CSS custom yang memodifikasi elemen leaflet.
- Export CSV kosong:
  - Pastikan `st.session_state.data_prediksi` tidak `"KOSONG"` dan prediksi sudah di-run untuk waktu yang dipilih.

---

## Checklist untuk Men-deploy / Menjaga Produksi
- Pastikan semua resource (model, npy, csv, geojson) versi yang benar tersedia di server.
- Gunakan environment isolasi (virtualenv / conda) dan simpan `requirements.txt`.
- Pertimbangkan menambahkan logging (file) untuk monitor error dan request API.
- Konfigurasikan cache resource dan ukuran memory sesuai ukuran `X_full` (memori bisa tinggi jika dataset besar).

---

## Link Dashboard Streamlit 
Untuk melihat dan mengeksplorasi dashboard analitik yang telah dideploy, silakan kunjungi tautan berikut:
https://dashboard-prediksi-cuaca-jawa-timur.streamlit.app/

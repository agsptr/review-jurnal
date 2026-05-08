# TinyML pada IoT — Review Jurnal

## Tentang Jurnal
**Judul:** *Implementing TinyML in Internet of Things Devices: A Systematic Literature Review*  
**Jurnal:** Journal of Industrial Information Integration (2026)

---

## Apa itu TinyML?

TinyML (*Tiny Machine Learning*) adalah teknologi *machine learning* yang berjalan langsung pada perangkat kecil seperti:

- Microcontroller (MCU)
- Sensor IoT
- Embedded device

Berbeda dengan AI tradisional yang membutuhkan cloud atau server besar, TinyML memungkinkan proses AI dilakukan langsung di perangkat (*on-device processing*).

### Kelebihan TinyML
- Latensi rendah (*real-time processing*)
- Hemat energi
- Privasi data lebih baik
- Tidak selalu membutuhkan internet

Kutipan jurnal:

> “TinyML… allows data to be processed on the same device where it is collected.”

---

## Metodologi Penelitian

Penelitian ini menggunakan metode:

### Systematic Literature Review (SLR)
Metode penelitian yang digunakan untuk menganalisis banyak penelitian sebelumnya secara sistematis.

### PRISMA Protocol
Standar internasional untuk proses seleksi dan evaluasi paper ilmiah.

Total penelitian:
- 1981 paper dikumpulkan
- 114 paper utama dipilih

---

# Grafik dan Hasil Penting

## 1. Pertumbuhan Penelitian TinyML

![Overall results of the application of the search strategy](images/1.png)

![Frequency of publication of primary studies in the TinyML domain in the IoT](images/2.png)
### Penjelasan
Terjadi peningkatan signifikan jumlah publikasi sejak tahun 2020. Hal ini menunjukkan bahwa TinyML menjadi topik riset yang berkembang sangat cepat.

---

## 2. Algoritma yang Paling Banyak Digunakan

![Distribusi Algoritma TinyML](images/3.png)

### Penjelasan
Deep Learning mendominasi implementasi TinyML, terutama:

- CNN (*Convolutional Neural Network*)
- LSTM (*Long Short-Term Memory*)

### Istilah Penting
#### CNN
Model AI yang sering digunakan untuk:
- pengenalan gambar
- object detection
- computer vision

#### LSTM
Jenis neural network untuk data berurutan seperti:
- suara
- sensor
- time-series

---

## 3. Hardware yang Paling Banyak Digunakan

![Hardware TinyML](images/4.png)

### Penjelasan
Perangkat yang paling banyak digunakan:
- Arduino
- ESP32
- STM32

### Kenapa perangkat ini populer?
Karena:
- murah
- hemat daya
- cocok untuk IoT

### Istilah Penting
#### MCU (*Microcontroller Unit*)
Komputer kecil yang digunakan pada perangkat elektronik dan sensor.

#### ESP32
Microcontroller populer dengan:
- WiFi
- Bluetooth
- konsumsi daya rendah

---

## 4. Aplikasi TinyML

![Aplikasi TinyML](images/5.png)

### Penjelasan
TinyML paling banyak digunakan pada:
- Healthcare
- Monitoring lingkungan
- Security

### Contoh Implementasi
- Monitoring detak jantung
- Deteksi kualitas udara
- Smart agriculture
- Smart city

---

# Tantangan TinyML

## 1. Hardware Terbatas
Perangkat IoT memiliki:
- RAM kecil
- CPU rendah
- daya terbatas

## 2. Security
Penelitian menunjukkan keamanan masih kurang diperhatikan.

> “most primary studies… do not prioritize security.”

## 3. Optimasi Model
Model AI harus diperkecil menggunakan:
- Quantization
- Pruning

### Istilah Penting
#### Quantization
Teknik memperkecil ukuran model AI.

#### Pruning
Menghapus bagian model yang kurang penting agar lebih ringan.

---

# Kesimpulan

TinyML merupakan teknologi yang sangat potensial untuk masa depan IoT karena:

- efisien
- hemat energi
- real-time
- lebih aman untuk privasi data

Namun, masih terdapat tantangan pada:
- security
- optimasi model
- keterbatasan hardware

Secara akademis, jurnal ini sangat baik sebagai referensi untuk memahami perkembangan TinyML dalam IoT.

---

# Sumber

Pino, A. F. S., et al. (2026). *Implementing TinyML in Internet of Things Devices: A Systematic Literature Review*. Journal of Industrial Information Integration, 50, 101065.
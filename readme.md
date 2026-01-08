# Smart Trash - Tong Sampah Pintar Berbasis IoT

## Deskripsi Proyek

Smart Trash adalah sistem tong sampah pintar yang menggunakan teknologi IoT untuk membuka tutup secara otomatis ketika mendeteksi kehadiran pengguna. Sistem ini dirancang untuk meningkatkan higienitas dan kenyamanan dalam pembuangan sampah dengan menghilangkan kebutuhan kontak fisik dengan tutup tong sampah.

## Fitur Utama

- **Deteksi Otomatis**: Menggunakan sensor ultrasonik untuk mendeteksi objek dalam jarak tertentu
- **Pembukaan Otomatis**: Tutup tong sampah membuka secara otomatis ketika pengguna berada dalam jangkauan
- **Penutupan Otomatis**: Tutup menutup kembali setelah pengguna menjauh
- **Operasi Tanpa Sentuh**: Mengurangi risiko kontaminasi dan meningkatkan higienitas

## Komponen Hardware

| Komponen | Spesifikasi | Jumlah |
|----------|-------------|---------|
| Microcontroller | Arduino (Uno/Nano/Mega) | 1 |
| Sensor Ultrasonik | HC-SR04 | 1 |
| Servo Motor | SG90 atau setara | 1 |
| Kabel Jumper | Male-to-Male & Male-to-Female | Secukupnya |
| Breadboard | - | 1 (opsional) |
| Power Supply | 5V | 1 |

## Diagram Koneksi

```
Arduino          HC-SR04
  12    ------>  Trig
  11    ------>  Echo
  5V    ------>  VCC
  GND   ------>  GND

Arduino          Servo Motor
  8     ------>  Signal (Orange/Yellow)
  5V    ------>  VCC (Red)
  GND   ------>  GND (Brown/Black)
```

## Instalasi

### 1. Setup Hardware

1. Hubungkan sensor ultrasonik HC-SR04 ke Arduino:
   - Pin Trig → Pin 12
   - Pin Echo → Pin 11
   - VCC → 5V
   - GND → GND

2. Hubungkan servo motor ke Arduino:
   - Pin Signal → Pin 8
   - VCC → 5V
   - GND → GND

3. Pastikan semua koneksi terpasang dengan benar dan aman

### 2. Setup Software

1. Install Arduino IDE dari [arduino.cc](https://www.arduino.cc/en/software)
2. Buka Arduino IDE
3. Install library Servo (jika belum tersedia):
   - Buka **Sketch** → **Include Library** → **Manage Libraries**
   - Cari "Servo" dan install
4. Copy kode program ke Arduino IDE
5. Pilih board dan port yang sesuai di **Tools**
6. Upload kode ke Arduino

## Cara Kerja

1. **Inisialisasi**: Servo motor diatur pada posisi sudut 10° (tutup tertutup)
2. **Scanning**: Sensor ultrasonik terus-menerus mengukur jarak objek di depannya
3. **Deteksi**: Ketika objek terdeteksi dalam jarak < 20 cm:
   - Servo bergerak ke sudut 180° (tutup terbuka)
   - Tutup tetap terbuka selama 3 detik
4. **Penutupan**: Setelah 3 detik atau ketika tidak ada objek dalam jangkauan, servo kembali ke posisi 0° (tutup tertutup)

## Parameter Konfigurasi

```cpp
int angle = 10;              // Sudut awal servo (posisi tertutup)
const int trigPin = 12;      // Pin trigger sensor ultrasonik
const int echoPin = 11;      // Pin echo sensor ultrasonik
int distance < 20            // Jarak deteksi dalam cm (dapat disesuaikan)
delay(3000)                  // Durasi tutup terbuka dalam milidetik
```

### Kustomisasi

Anda dapat menyesuaikan parameter berikut sesuai kebutuhan:
- **Jarak deteksi**: Ubah nilai `20` pada kondisi `if(distance<20)` untuk mengatur sensitivitas
- **Durasi buka**: Ubah nilai `delay(3000)` untuk mengatur berapa lama tutup tetap terbuka
- **Sudut servo**: Sesuaikan nilai sudut servo untuk posisi buka/tutup yang optimal

## Monitoring

Program mengirimkan data jarak ke Serial Monitor dengan baud rate 9600. Untuk melihat data:

1. Buka Serial Monitor di Arduino IDE (**Tools** → **Serial Monitor**)
2. Set baud rate ke **9600**
3. Lihat pembacaan jarak real-time dalam sentimeter

## Troubleshooting

| Masalah | Solusi |
|---------|--------|
| Servo tidak bergerak | Periksa koneksi power servo dan pastikan mendapat daya yang cukup |
| Deteksi tidak akurat | Pastikan sensor tidak terhalang dan posisi pemasangan sudah benar |
| Tutup tidak menutup | Periksa logika program dan nilai delay |
| Serial Monitor tidak menampilkan data | Pastikan baud rate sudah diset ke 9600 |

## Pengembangan Lebih Lanjut

Beberapa ide pengembangan untuk meningkatkan fungsionalitas:

- Menambahkan sensor kelembaban untuk monitoring kondisi sampah
- Integrasi dengan aplikasi mobile untuk notifikasi
- Penambahan sensor berat untuk monitoring kapasitas
- Implementasi sistem WiFi/Bluetooth untuk IoT monitoring
- Indikator LED untuk status sistem
- Buzzer untuk notifikasi saat penuh

## Lisensi

Proyek ini bersifat open-source dan dapat digunakan untuk keperluan edukasi dan pengembangan.

## Kontributor

- Naufal Zul Faza

## Kontak

Untuk pertanyaan atau saran, silakan hubungi:
- Email: naufalzul45@gmail.com
- GitHub: Naufaliaaa

---

**Catatan**: Pastikan untuk menggunakan power supply yang memadai, terutama jika menggunakan servo motor berukuran besar atau multiple komponen tambahan.
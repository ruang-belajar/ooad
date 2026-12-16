# Studi Perbandingan: Implementasi Sistem Booking Servis Motor Tanpa GRASP Menggunakan Laravel

Untuk memahami manfaat penerapan GRASP, mahasiswa perlu melihat bagaimana sistem yang sama dibangun tanpa menerapkan pola-pola GRASP.

Kita akan menggunakan studi kasus **Sistem Booking Servis Motor** yang sama dengan implementasi sebelumnya. Perbedaannya terletak pada cara pembagian tanggung jawab dan struktur source code.

Tujuan perbandingan ini adalah agar mahasiswa dapat mengidentifikasi kelemahan desain ketika prinsip pembagian tanggung jawab tidak diperhatikan.

## 1. Karakteristik Desain Tanpa GRASP

Pada implementasi ini, kita sengaja membuat desain yang kurang baik dengan karakteristik:

1. Sebagian besar proses bisnis ditempatkan dalam satu Controller.
2. Controller menangani validasi, perhitungan biaya, pembayaran, dan penyimpanan database.
3. Tidak ada pemisahan tanggung jawab yang jelas.
4. Controller bergantung langsung pada implementasi metode pembayaran.
5. Tidak menggunakan Repository.
6. Tidak menggunakan interface untuk abstraksi metode pembayaran.
7. Model hanya digunakan untuk menyimpan data.

**Catatan:** Ini merupakan contoh desain yang sengaja disederhanakan dan kurang baik untuk tujuan pembelajaran, bukan rekomendasi implementasi Laravel.

---

# 2. Struktur Project

Berbeda dengan implementasi sebelumnya, struktur project dibuat lebih sederhana.

```
booking-service/
│
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── BookingController.php
│   │
│   └── Models/
│       ├── Pelanggan.php
│       ├── Kendaraan.php
│       ├── LayananServis.php
│       ├── Booking.php
│       ├── DetailBooking.php
│       └── Pembayaran.php
│
├── resources/
│   └── views/
│       └── booking/
│           ├── create.blade.php
│           └── show.blade.php
│
└── routes/
    └── web.php
```

Kita tetap menggunakan enam tabel database dan migration yang sama dengan project sebelumnya.

Demikian juga, halaman formulir dan halaman detail booking tetap menggunakan file Blade yang sama.

Perubahan utama terdapat pada implementasi Controller dan Model.

# 3. Implementasi Model Tanpa GRASP

Pada desain ini, model hanya digunakan untuk merepresentasikan tabel database. Tidak ada method bisnis khusus untuk menghitung biaya atau membuat detail booking.

### 3.1 Model Booking

File: `app/Models/Booking.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Booking extends Model
{
    protected $fillable = [
        'kode_booking',
        'pelanggan_id',
        'kendaraan_id',
        'tanggal_servis',
        'total_biaya',
        'status'
    ];

    public function pelanggan()
    {
        return $this->belongsTo(Pelanggan::class);
    }

    public function kendaraan()
    {
        return $this->belongsTo(Kendaraan::class);
    }

    public function detail()
    {
        return $this->hasMany(DetailBooking::class);
    }

    public function pembayaran()
    {
        return $this->hasOne(Pembayaran::class);
    }
}
```

Perhatikan bahwa tidak terdapat method:

- `hitungTotal()`
- `tambahLayanan()`

Seluruh proses tersebut akan ditangani oleh Controller.

### 3.2 Model DetailBooking

File: `app/Models/DetailBooking.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class DetailBooking extends Model
{
    protected $table = 'detail_booking';

    protected $fillable = [
        'booking_id',
        'layanan_servis_id',
        'jumlah',
        'harga'
    ];

    public function layanan()
    {
        return $this->belongsTo(
            LayananServis::class,
            'layanan_servis_id'
        );
    }
}
```

Model lainnya tetap menggunakan implementasi sederhana seperti sebelumnya.

---

# 4. Implementasi Controller Tanpa GRASP

Bagian ini merupakan inti dari perbandingan.

Kita akan menempatkan hampir seluruh proses bisnis dalam satu Controller.

File: `app/Http/Controllers/BookingController.php`

```php
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;

use App\Models\Booking;
use App\Models\Pelanggan;
use App\Models\Kendaraan;
use App\Models\LayananServis;
use App\Models\DetailBooking;
use App\Models\Pembayaran;

class BookingController extends Controller
{
    // Menampilkan formulir booking
    public function index()
    {
        $pelanggan = Pelanggan::all();

        $kendaraan = Kendaraan::all();

        $layanan = LayananServis::all();

        return view('booking.create', compact(
            'pelanggan',
            'kendaraan',
            'layanan'
        ));
    }

    // Memproses seluruh transaksi booking
    public function store(Request $request)
    {
        // 1. Validasi data
        $request->validate([
            'pelanggan_id' => 'required|exists:pelanggan,id',

            'kendaraan_id' => 'required|exists:kendaraans,id',

            'tanggal_servis' => 'required|date|after_or_equal:today',

            'layanan' => 'required|array|min:1',

            'layanan.*.id' => 'required|distinct|exists:layanan_servis,id',

            'layanan.*.jumlah' => 'required|integer|min:1',

            'metode_pembayaran' => 'required|in:transfer,ewallet'
        ]);

        // 2. Memeriksa kendaraan
        $kendaraan = Kendaraan::where(
            'id',
            $request->kendaraan_id
        )->where(
            'pelanggan_id',
            $request->pelanggan_id
        )->firstOrFail();

        // 3. Membuat booking
        return DB::transaction(function () use (
            $request,
            $kendaraan
        ) {

            $booking = new Booking();

            $booking->kode_booking =
                'BK-' . strtoupper(Str::random(8));

            $booking->pelanggan_id =
                $request->pelanggan_id;

            $booking->kendaraan_id =
                $kendaraan->id;

            $booking->tanggal_servis =
                $request->tanggal_servis;

            $booking->total_biaya = 0;

            $booking->status = 'menunggu';

            $booking->save();


            // 4. Membuat detail booking
            $total = 0;

            foreach ($request->layanan as $item) {

                $layanan = LayananServis::findOrFail(
                    $item['id']
                );

                $detail = new DetailBooking();

                $detail->booking_id = $booking->id;

                $detail->layanan_servis_id =
                    $layanan->id;

                $detail->jumlah =
                    $item['jumlah'];

                $detail->harga =
                    $layanan->harga;

                $detail->save();


                // 5. Menghitung subtotal
                $subtotal =
                    $layanan->harga * $item['jumlah'];

                // 6. Menghitung total
                $total += $subtotal;
            }


            // 7. Menyimpan total booking
            $booking->total_biaya = $total;

            $booking->save();


            // 8. Memproses pembayaran
            if ($request->metode_pembayaran == 'transfer') {

                $hasilPembayaran =
                    "Pembayaran melalui Transfer Bank sebesar Rp"
                    . number_format($total, 0, ',', '.');

            } elseif ($request->metode_pembayaran == 'ewallet') {

                $hasilPembayaran =
                    "Pembayaran melalui E-Wallet sebesar Rp"
                    . number_format($total, 0, ',', '.');
            }


            // 9. Menyimpan pembayaran
            $pembayaran = new Pembayaran();

            $pembayaran->booking_id = $booking->id;

            $pembayaran->metode =
                $request->metode_pembayaran;

            $pembayaran->jumlah = $total;

            $pembayaran->status = 'menunggu';

            $pembayaran->save();


            // 10. Mengarahkan ke halaman detail
            return redirect()->route(
                'booking.show',
                $booking->id
            )->with('success', 'Booking berhasil dibuat!');
        });
    }


    // Menampilkan detail booking
    public function show($id)
    {
        $booking = Booking::with([
            'pelanggan',
            'kendaraan',
            'detail.layanan',
            'pembayaran'
        ])->findOrFail($id);

        return view('booking.show', compact('booking'));
    }
}
```

Perhatikan bahwa Controller sekarang memiliki banyak tanggung jawab:

|No.|Tanggung jawab|Implementasi|
|---|---|---|
|1|Validasi data|`$request->validate()`|
|2|Memeriksa kendaraan|Query Eloquent|
|3|Membuat booking|`new Booking()`|
|4|Membuat detail booking|`new DetailBooking()`|
|5|Menghitung subtotal|Perkalian harga dan jumlah|
|6|Menghitung total|Penjumlahan subtotal|
|7|Menyimpan total|`$booking->save()`|
|8|Memproses pembayaran|`if-else`|
|9|Menyimpan pembayaran|`new Pembayaran()`|
|10|Mengarahkan halaman|`redirect()->route()`|

Inilah contoh Controller yang memiliki terlalu banyak tanggung jawab.

---

# 5. Implementasi Routes

File: `routes/web.php`

Gunakan routes yang sama dengan implementasi sebelumnya.

```php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\BookingController;

Route::get('/', function () {
    return redirect()->route('booking.index');
});

Route::get('/booking', [BookingController::class, 'index'])
    ->name('booking.index');

Route::post('/booking', [BookingController::class, 'store'])
    ->name('booking.store');

Route::get('/booking/{id}', [BookingController::class, 'show'])
    ->name('booking.show');
```

# 6. Pengujian Program Melalui Browser

Karena struktur database dan halaman Blade tidak berubah, kita dapat menggunakan database serta tampilan dari implementasi sebelumnya.

Jalankan Laravel:

```
cd C:\xampp\htdocs\booking-service
```

Kemudian:

```
php artisan serve
```

Buka browser:

**[http://127.0.0.1:8000/booking](http://127.0.0.1:8000/booking)**

Isi formulir:

|Field|Nilai|
|---|---|
|Pelanggan|Andi|
|Kendaraan|Honda Beat|
|Tanggal Servis|Pilih tanggal mendatang|
|Layanan|Ganti Oli|
|Jumlah|1|
|Layanan|Servis Ringan|
|Jumlah|1|
|Pembayaran|Transfer Bank|

Klik tombol **Buat Booking**.

Hasil yang diharapkan:

```
=================================
       DETAIL BOOKING SERVIS
=================================

Kode Booking : BK-XXXXXXXX
Pelanggan    : Andi
Kendaraan    : Honda Beat
Nomor Polisi : Z 1234 AB

---------------------------------
DAFTAR LAYANAN
---------------------------------

Ganti Oli       Rp 50.000
Servis Ringan   Rp 100.000

---------------------------------
TOTAL           Rp 150.000
---------------------------------

Metode Pembayaran : Transfer
Status Pembayaran : Menunggu
Status Booking    : Menunggu

=================================
BOOKING BERHASIL DIBUAT
=================================
```

Dengan demikian, kedua versi program menghasilkan fungsi dan output yang sama, tetapi memiliki desain internal yang berbeda.

---

# 7. Analisis Kelemahan Desain Tanpa GRASP

Sekarang kita analisis kelemahan dari source code tersebut.

### A. Tidak menerapkan Information Expert

Pada desain tanpa GRASP, perhitungan subtotal dan total dilakukan di Controller.

```php
$subtotal = $layanan->harga * $item['jumlah'];

$total += $subtotal;
```

Masalahnya:

Controller harus mengetahui informasi harga dan jumlah untuk melakukan perhitungan.

Pada desain dengan GRASP, tanggung jawab perhitungan diberikan kepada DetailBooking dan Booking.

### B. Tidak menerapkan Creator

Pada desain tanpa GRASP, Controller membuat objek DetailBooking secara langsung.

```php
$detail = new DetailBooking();

$detail->booking_id = $booking->id;

$detail->layanan_servis_id = $layanan->id;

$detail->save();
```

Masalahnya:

Controller mengetahui detail proses pembuatan dan penyimpanan DetailBooking.

Pada desain dengan GRASP, Booking diberikan tanggung jawab membuat DetailBooking melalui method `tambahLayanan()`.

### C. Tidak menerapkan Controller secara tepat

Perlu diperhatikan bahwa program ini tetap menggunakan class BookingController.

Namun, penggunaan nama Controller tidak otomatis berarti pola GRASP Controller diterapkan dengan baik.

Controller dalam GRASP seharusnya menerima permintaan sistem dan mengoordinasikan objek lain.

Pada contoh ini, Controller justru mengambil alih sebagian besar tanggung jawab objek lain.

### D. Tidak menerapkan Low Coupling

Proses pembayaran dilakukan langsung menggunakan percabangan.

```php
if ($request->metode_pembayaran == 'transfer') {

    $hasilPembayaran = "Pembayaran melalui Transfer Bank";

} elseif ($request->metode_pembayaran == 'ewallet') {

    $hasilPembayaran = "Pembayaran melalui E-Wallet";
}
```

Masalahnya:

Jika ingin menambahkan metode pembayaran QRIS, kita harus mengubah kode Controller.

### E. Tidak menerapkan High Cohesion

Controller memiliki banyak tanggung jawab yang berbeda.

Mulai dari validasi, perhitungan biaya, pembuatan objek, pembayaran, hingga penyimpanan data.

Akibatnya, class menjadi kurang terfokus.

### F. Tidak menerapkan Polymorphism

Penggunaan `if-else` membuat setiap variasi pembayaran harus ditangani secara eksplisit.

Tidak ada interface yang menyamakan kontrak perilaku pembayaran.

### G. Tidak menerapkan Pure Fabrication

Tidak terdapat class khusus untuk mengelola penyimpanan data.

Controller berinteraksi langsung dengan Eloquent Model untuk melakukan seluruh operasi database.

### H. Tidak menerapkan Indirection

Controller mengakses Model secara langsung untuk membuat, menghitung, dan menyimpan data.

Tidak terdapat objek perantara yang memisahkan proses pengendalian dengan mekanisme penyimpanan.

### I. Tidak menerapkan Protected Variations

Tidak ada abstraksi yang melindungi sistem dari perubahan metode pembayaran.

Penambahan metode pembayaran baru mengharuskan perubahan kode Controller.

---

# 8. Tabel Perbandingan Source Code

Berikut perbandingan antara implementasi dengan dan tanpa GRASP.

|Aspek|Tanpa GRASP|Dengan GRASP|
|---|---|---|
|Pembagian tanggung jawab|Banyak tanggung jawab dalam Controller|Tanggung jawab didistribusikan ke beberapa class|
|Perhitungan biaya|Dilakukan Controller|Booking dan DetailBooking|
|Pembuatan detail booking|Dilakukan Controller|Booking|
|Pengendalian proses|Controller menangani hampir semua proses|Controller mengoordinasikan objek lain|
|Ketergantungan|Lebih tinggi|Diupayakan lebih rendah|
|Cohesion|Rendah|Diupayakan tinggi|
|Polymorphism|Menggunakan if-else|Menggunakan interface|
|Penyimpanan data|Langsung melalui Model|Melalui Repository|
|Penambahan metode pembayaran|Mengubah Controller|Menambahkan implementasi interface|
|Pemeliharaan|Relatif lebih sulit|Relatif lebih mudah|

---

# 9. Perbandingan Struktur Class

Perbedaan desain juga dapat dilihat dari struktur class.

### A. Tanpa GRASP

```mermaid
classDiagram
    class BookingController {
        +index()
        +store()
        +show()
        +validasiData()
        +buatBooking()
        +buatDetailBooking()
        +hitungSubtotal()
        +hitungTotal()
        +prosesPembayaran()
        +simpanPembayaran()
    }

    class Booking
    class DetailBooking
    class Pelanggan
    class Kendaraan
    class LayananServis
    class Pembayaran

    BookingController --> Booking
    BookingController --> DetailBooking
    BookingController --> Pelanggan
    BookingController --> Kendaraan
    BookingController --> LayananServis
    BookingController --> Pembayaran
```

Pada diagram tersebut, BookingController memiliki banyak tanggung jawab dan bergantung langsung pada beberapa class.

### B. Dengan GRASP

```mermaid
classDiagram
    class BookingController {
        +index()
        +store()
        +show()
    }

    class Booking {
        +tambahLayanan()
        +hitungTotal()
    }

    class DetailBooking {
        +hitungSubtotal()
    }

    class BookingRepository {
        +simpan()
        +cari()
    }

    class MetodePembayaran {
        <<interface>>
        +bayar()
    }

    class TransferBank
    class EWallet
    class Pembayaran

    BookingController --> Booking
    BookingController --> BookingRepository
    Booking "1" *-- "*" DetailBooking
    Pembayaran --> MetodePembayaran
    MetodePembayaran <|.. TransferBank
    MetodePembayaran <|.. EWallet
```


Pada diagram ini, tanggung jawab lebih terdistribusi dan setiap class memiliki fokus yang lebih jelas.

---

# 10. Bahan Diskusi Mahasiswa

Setelah mempelajari kedua implementasi, berikan pertanyaan berikut kepada mahasiswa.

1. Mengapa Controller pada implementasi tanpa GRASP memiliki terlalu banyak tanggung jawab?
2. Apa keuntungan menempatkan method `hitungTotal()` pada class Booking?
3. Mengapa penggunaan interface pembayaran dapat mengurangi coupling?
4. Apa dampak jika sistem harus menambahkan lima metode pembayaran baru pada implementasi tanpa GRASP?
5. Mengapa pemisahan Repository dapat meningkatkan kualitas desain?
6. Apakah implementasi tanpa GRASP tetap dapat berjalan dengan baik? Jelaskan.
7. Apakah penerapan GRASP selalu membutuhkan lebih banyak class? Jelaskan.

## 11. Kesimpulan Pembelajaran

Hal terpenting yang perlu dipahami mahasiswa adalah bahwa kedua program dapat menghasilkan fungsi yang sama.

Perbedaannya bukan pada hasil yang ditampilkan kepada pengguna, melainkan pada kualitas desain internal perangkat lunak.

**Tanpa GRASP:**

- Implementasi cenderung menumpuk tanggung jawab dalam satu class.
- Ketergantungan antar-komponen lebih sulit dikendalikan.
- Perubahan kebutuhan dapat memerlukan perubahan pada banyak bagian kode.

**Dengan GRASP:**

- Tanggung jawab didistribusikan berdasarkan peran masing-masing class.
- Ketergantungan dapat dikurangi.
- Cohesion dapat ditingkatkan.
- Perubahan dan pengembangan sistem lebih mudah dikelola.

**Poin penting untuk mahasiswa:** GRASP bukan syarat agar program dapat berjalan. GRASP merupakan panduan untuk menghasilkan desain berorientasi objek yang lebih baik. Program tanpa GRASP tetap bisa berfungsi, tetapi ketika kompleksitas sistem meningkat, kelemahan desainnya akan semakin terasa.
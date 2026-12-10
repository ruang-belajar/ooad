Berikut contoh implementasi **Sistem Booking Servis Motor menggunakan PHP Laravel** dengan menerapkan sembilan pola GRASP.

Kita akan menggunakan Laravel sebagai framework, MySQL sebagai database, dan pendekatan MVC (Model-View-Controller).

Contoh ini dirancang sebagai bahan praktikum mahasiswa OOAD agar mereka dapat memahami bagaimana pola GRASP diterapkan dalam aplikasi web yang nyata.

# **1. Deskripsi Studi Kasus**

Sebuah bengkel motor ingin menyediakan layanan booking servis secara online.

Pelanggan dapat:

1. Melihat daftar layanan servis.
2. Memilih kendaraan.
3. Memilih layanan servis.
4. Memilih tanggal servis.
5. Melakukan booking.
6. Memilih metode pembayaran.
7. Melihat status booking.

### **Contoh transaksi**

**Data Booking**

| Informasi         | Nilai            |
| ----------------- | ---------------- |
| ID Booking        | BK001            |
| Pelanggan         | Andi             |
| Kendaraan         | Honda Beat       |
| Nomor Polisi      | Z 1234 AB        |
| Tanggal Servis    | 10 Desember 2026 |
| Layanan 1         | Ganti Oli        |
| Harga             | Rp50.000         |
| Layanan 2         | Servis Ringan    |
| Harga             | Rp100.000        |
| Metode Pembayaran | Transfer Bank    |

**Total Pembayaran**

# **Rp150.000**

Booking berhasil dibuat

# **2. Teknologi yang Digunakan**

| Komponen             | Teknologi     |
| -------------------- | ------------- |
| Backend              | PHP           |
| Framework            | Laravel 12    |
| Database             | MySQL         |
| ORM                  | Eloquent      |
| Arsitektur           | MVC           |
| Desain               | GRASP         |
| Interface pembayaran | PHP Interface |

Contoh menggunakan Laravel 12 dan PHP 8.2 atau lebih baru.

# **3. Struktur Project**

Kita akan menggunakan struktur folder berikut:

```
booking-servis/
│
├── app/
│   ├── Http/
│   │   └── Controllers/
│   │       └── BookingController.php
│   │
│   ├── Models/
│   │   ├── Pelanggan.php
│   │   ├── Kendaraan.php
│   │   ├── LayananServis.php
│   │   ├── Booking.php
│   │   ├── DetailBooking.php
│   │   └── Pembayaran.php
│   │
│   ├── Contracts/
│   │   └── MetodePembayaran.php
│   │
│   ├── Payments/
│   │   ├── TransferBank.php
│   │   └── EWallet.php
│   │
│   └── Repositories/
│       └── BookingRepository.php
│
├── database/
│   └── migrations/
│
└── routes/
    └── web.php
```

Struktur tersebut memisahkan class berdasarkan tanggung jawabnya.

# **4. Membuat Project Laravel**

> Pastikan *php* dan *composer* sudah terpasang di komputer

Jalankan perintah berikut di terminal:

```
composer create-project laravel/laravel booking-servis "^12.0"

cd booking-servis
```

Buat database MySQL:

```
CREATE DATABASE booking_servis;
```

Konfigurasikan file `.env`:

```
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=booking_servis
DB_USERNAME=root
DB_PASSWORD=
```

Buat model dan migration:

```
php artisan make:model Pelanggan -m
php artisan make:model Kendaraan -m
php artisan make:model LayananServis -m
php artisan make:model Booking -m
php artisan make:model DetailBooking -m
php artisan make:model Pembayaran -m
```

# **5. Implementasi Database dan Model**

## **5.1 Model Pelanggan**

Class Pelanggan bertanggung jawab menyimpan informasi pelanggan.

File: `app/Models/Pelanggan.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Pelanggan extends Model
{
    protected $table = 'pelanggan';

    protected $fillable = [
        'nama',
        'no_telepon'
    ];

    public function kendaraan()
    {
        return $this->hasMany(Kendaraan::class);
    }

    public function booking()
    {
        return $this->hasMany(Booking::class);
    }
}
```

## **5.2 Model Kendaraan**

File: `app/Models/Kendaraan.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Kendaraan extends Model
{
    protected $fillable = [
        'pelanggan_id',
        'nomor_polisi',
        'merek'
    ];

    public function pelanggan()
    {
        return $this->belongsTo(Pelanggan::class);
    }

    public function booking()
    {
        return $this->hasMany(Booking::class);
    }
}
```

## **5.3 Model LayananServis**

File: `app/Models/LayananServis.php`

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class LayananServis extends Model
{
    protected $table = 'layanan_servis';

    protected $fillable = [
        'nama_layanan',
        'harga'
    ];
}
```

## **5.4 Model DetailBooking**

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

    // GRASP: Information Expert
    public function hitungSubtotal()
    {
        return $this->harga * $this->jumlah;
    }
}
```

## **5.5 Model Booking**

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

    // GRASP: Information Expert
    public function hitungTotal()
    {
        return $this->detail->sum(
            fn ($item) => $item->hitungSubtotal()
        );
    }
}
```

**Analisis GRASP:**

- `DetailBooking` menghitung subtotal karena memiliki informasi harga dan jumlah.
- `Booking` menghitung total karena memiliki seluruh detail booking.

Dengan demikian, kedua class menerapkan Information Expert.

# **6. Implementasi Creator**

Pola Creator menentukan class yang bertanggung jawab membuat objek lain.

Dalam studi kasus ini, Booking bertanggung jawab membuat DetailBooking.

Kita implementasikan melalui method pada model Booking.

Tambahkan method berikut ke class `Booking`:

```php
// GRASP: Creator
public function tambahLayanan($layanan, $jumlah)
{
    return $this->detail()->create([
        'layanan_servis_id' => $layanan->id,
        'jumlah' => $jumlah,
        'harga' => $layanan->harga
    ]);
}
```

Penggunaan:

```php
$booking->tambahLayanan($layanan, 1);
```

Booking membuat dan mengelola objek DetailBooking.

# **7. Implementasi Polymorphism dan Protected Variations**

Sistem harus mendukung beberapa metode pembayaran.

Kita akan membuat interface agar setiap metode pembayaran memiliki kontrak yang sama.

## **7.1 Interface MetodePembayaran**

File: `app/Contracts/MetodePembayaran.php`

```php
<?php

namespace App\Contracts;

interface MetodePembayaran
{
    public function bayar(float $jumlah): string;
}
```

## **7.2 Class TransferBank**

File: `app/Payments/TransferBank.php`

```php
<?php

namespace App\Payments;

use App\Contracts\MetodePembayaran;

class TransferBank implements MetodePembayaran
{
    public function bayar(float $jumlah): string
    {
        return "Pembayaran melalui Transfer Bank sebesar Rp"
            . number_format($jumlah, 0, ',', '.');
    }
}
```

## **7.3 Class EWallet**

File: `app/Payments/EWallet.php`

```php
<?php

namespace App\Payments;

use App\Contracts\MetodePembayaran;

class EWallet implements MetodePembayaran
{
    public function bayar(float $jumlah): string
    {
        return "Pembayaran melalui E-Wallet sebesar Rp"
            . number_format($jumlah, 0, ',', '.');
    }
}
```

Kedua class memiliki method `bayar()`, tetapi implementasinya berbeda.

**Pola GRASP yang diterapkan:**

- Polymorphism: setiap metode pembayaran mempunyai perilaku berbeda.
- Protected Variations: interface MetodePembayaran melindungi sistem dari perubahan metode pembayaran.
- Low Coupling: class yang menggunakan pembayaran tidak bergantung langsung pada implementasi tertentu.

# **8. Implementasi Pure Fabrication dan Indirection**

Kita akan membuat class BookingRepository.

Class ini bukan representasi objek nyata dalam aktivitas bengkel, melainkan class tambahan untuk mengelola penyimpanan data booking.

File: `app/Repositories/BookingRepository.php`

```php
<?php

namespace App\Repositories;

use App\Models\Booking;

class BookingRepository
{
    public function simpan(Booking $booking)
    {
        return $booking->save();
    }

    public function cari($id)
    {
        return Booking::with([
            'pelanggan',
            'kendaraan',
            'detail'
        ])->findOrFail($id);
    }
}
```

**Pola GRASP yang diterapkan:**

- Pure Fabrication: BookingRepository dibuat khusus untuk menangani penyimpanan dan pengambilan data.
- Indirection: Controller berkomunikasi dengan penyimpanan melalui repository, bukan mengakses mekanisme database secara langsung.

# **9. Implementasi Controller**

Controller menjadi pengendali proses booking.

File: `app/Http/Controllers/BookingController.php`

```php
<?php

namespace App\Http\Controllers;

use App\Models\Booking;
use App\Models\Pelanggan;
use App\Models\Kendaraan;
use App\Models\LayananServis;
use App\Models\Pembayaran;
use App\Payments\TransferBank;
use App\Payments\EWallet;
use App\Repositories\BookingRepository;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Illuminate\Validation\Rule;

class BookingController extends Controller
{
    protected $repository;

    public function __construct(
        BookingRepository $repository
    ) {
        $this->repository = $repository;
    }

    // GRASP: Controller
    public function store(Request $request)
    {
        $data = $request->validate([
            'pelanggan_id' => ['required', 'exists:pelanggan,id'],
            'kendaraan_id' => ['required', 'exists:kendaraan,id'],
            'tanggal_servis' => ['required', 'date'],
            'layanan' => ['required', 'array', 'min:1'],
            'layanan.*.id' => [
                'required',
                'exists:layanan_servis,id'
            ],
            'layanan.*.jumlah' => [
                'required',
                'integer',
                'min:1'
            ],
            'metode_pembayaran' => [
                'required',
                Rule::in(['transfer', 'ewallet'])
            ]
        ]);

        // Memastikan kendaraan milik pelanggan
        $kendaraan = Kendaraan::where('id', $data['kendaraan_id'])
            ->where('pelanggan_id', $data['pelanggan_id'])
            ->firstOrFail();

        return DB::transaction(function () use (
            $data,
            $kendaraan
        ) {

            // Membuat objek Booking
            $booking = Booking::create([
                'kode_booking' => 'BK-' . strtoupper(
                    Str::random(8)
                ),
                'pelanggan_id' => $data['pelanggan_id'],
                'kendaraan_id' => $kendaraan->id,
                'tanggal_servis' => $data['tanggal_servis'],
                'total_biaya' => 0,
                'status' => 'menunggu'
            ]);

            // GRASP: Creator
            foreach ($data['layanan'] as $item) {

                $layanan = LayananServis::findOrFail(
                    $item['id']
                );

                $booking->tambahLayanan(
                    $layanan,
                    $item['jumlah']
                );
            }

            // Menghitung total
            $booking->load('detail');

            $total = $booking->hitungTotal();

            $booking->update([
                'total_biaya' => $total
            ]);

            // Memilih implementasi pembayaran
            $metode = match (
                $data['metode_pembayaran']
            ) {
                'transfer' => new TransferBank(),
                'ewallet' => new EWallet()
            };

            // Menjalankan pembayaran
            $hasilPembayaran = $metode->bayar($total);

            Pembayaran::create([
                'booking_id' => $booking->id,
                'metode' => $data['metode_pembayaran'],
                'jumlah' => $total,
                'status' => 'menunggu'
            ]);

            // GRASP: Indirection dan Pure Fabrication
            $this->repository->simpan($booking);

            return response()->json([
                'message' => 'Booking berhasil dibuat',
                'booking' => $booking,
                'total' => $total,
                'pembayaran' => $hasilPembayaran
            ], 201);
        });
    }
}
```

Perhatikan bahwa contoh di atas merupakan simulasi pembayaran. Pemanggilan `bayar()` belum melakukan transfer uang sungguhan. Dalam aplikasi produksi, proses tersebut harus dihubungkan dengan payment gateway dan status pembayaran hanya diperbarui setelah mendapatkan konfirmasi transaksi yang valid.

# **10. Implementasi Routes**

File: `routes/web.php`

```php
<?php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\BookingController;

Route::post(
    '/booking',
    [BookingController::class, 'store']
);
```

Endpoint untuk membuat booking:

```
POST http://127.0.0.1:8000/booking
```

# **11. Migration Database**

Agar program dapat dijalankan, kita perlu membuat struktur tabel.

Berikut contoh migration untuk tabel booking.

File migration `create_bookings_table.php`:

```php
Schema::create('bookings', function (Blueprint $table) {
    $table->id();
    $table->string('kode_booking')->unique();

    $table->foreignId('pelanggan_id')
        ->constrained('pelanggan');

    $table->foreignId('kendaraan_id')
        ->constrained('kendaraans');

    $table->date('tanggal_servis');
    $table->decimal('total_biaya', 12, 2)->default(0);
    $table->string('status')->default('menunggu');

    $table->timestamps();
});
```

Buat juga tabel `pelanggan`, `kendaraans`, `layanan_servis`, `detail_booking`, dan `pembayarans` dengan foreign key sesuai relasi model.

Setelah migration selesai:

```
php artisan migrate
```

**Catatan teknis:** Nama tabel harus konsisten dengan model dan foreign key. Untuk contoh ini, tabel pelanggan menggunakan nama `pelanggan`, sedangkan tabel kendaraan menggunakan nama default Laravel `kendaraans`.

# **12. Contoh Request API**

Untuk menguji program, gunakan Postman.

**POST /booking**

JSON

Body → raw → JSON

```json
{
  "pelanggan_id": 1,
  "kendaraan_id": 1,
  "tanggal_servis": "2026-12-10",
  "layanan": [
    {
      "id": 1,
      "jumlah": 1
    },
    {
      "id": 2,
      "jumlah": 1
    }
  ],
  "metode_pembayaran": "transfer"
}
```

&#x20;Salin JSON

Contoh response:

```json
{
  "message": "Booking berhasil dibuat",
  "total": 150000,
  "pembayaran": "Pembayaran melalui Transfer Bank sebesar Rp150.000"
}
```

# **13. Pemetaan Sembilan GRASP dalam Laravel**

Bagian ini penting untuk bahan diskusi mahasiswa.

| GRASP                | Implementasi                                 | File                           |
| -------------------- | -------------------------------------------- | ------------------------------ |
| Information Expert   | Menghitung subtotal dan total                | Booking.php, DetailBooking.php |
| Creator              | Membuat DetailBooking                        | Booking.php                    |
| Controller           | Mengendalikan proses booking                 | BookingController.php          |
| Low Coupling         | Menggunakan interface pembayaran             | MetodePembayaran.php           |
| High Cohesion        | Memisahkan fungsi berdasarkan tanggung jawab | Seluruh class                  |
| Polymorphism         | Implementasi metode pembayaran berbeda       | TransferBank.php, EWallet.php  |
| Pure Fabrication     | Class penyimpanan data                       | BookingRepository.php          |
| Indirection          | Repository sebagai perantara                 | BookingController.php          |
| Protected Variations | Abstraksi metode pembayaran                  | MetodePembayaran.php           |

## **14. Analisis untuk Pembelajaran OOAD**

Ada beberapa hal yang perlu diperhatikan mahasiswa:

**Pertama, GRASP bukan framework.** GRASP merupakan panduan untuk menentukan pembagian tanggung jawab. Laravel menyediakan fasilitas teknis untuk mengimplementasikan desain tersebut.

**Kedua, MVC dan GRASP berbeda.**

| MVC                              | GRASP                               |
| -------------------------------- | ----------------------------------- |
| Pola arsitektur aplikasi         | Pola penentuan tanggung jawab       |
| Mengatur Model, View, Controller | Mengatur tanggung jawab antar-objek |
| Membantu struktur aplikasi       | Membantu kualitas desain class      |

**Ketiga, satu class dapat menerapkan lebih dari satu pola GRASP.** Contohnya, Booking dapat menerapkan Information Expert sekaligus Creator.

**Keempat, penggunaan interface tidak otomatis menjamin desain baik.** Mahasiswa tetap perlu mempertimbangkan apakah abstraksi tersebut benar-benar mengurangi coupling dan melindungi variasi yang mungkin terjadi.






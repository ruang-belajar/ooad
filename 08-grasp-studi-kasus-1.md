Berikut contoh implementasi **Sistem Booking Servis Motor menggunakan PHP Laravel** dengan menerapkan sembilan pola GRASP.

Kita akan menggunakan Laravel sebagai framework, MySQL sebagai database, dan pendekatan MVC (Model-View-Controller).

Contoh ini dirancang sebagai bahan praktikum mahasiswa OOAD agar mereka dapat memahami bagaimana pola GRASP diterapkan dalam aplikasi web yang nyata.

---

# 1. Spesifikasi Aplikasi

Aplikasi memungkinkan pelanggan melakukan booking layanan servis motor secara online.

### Fitur aplikasi

1. Menampilkan formulir booking.
2. Memilih pelanggan.
3. Memilih kendaraan.
4. Memilih tanggal servis.
5. Memilih satu atau beberapa layanan servis.
6. Menghitung total biaya secara otomatis di sisi server.
7. Memilih metode pembayaran.
8. Menyimpan transaksi booking.
9. Menampilkan detail booking.

### Contoh transaksi

|Informasi|Nilai|
|---|---|
|Pelanggan|Andi|
|Kendaraan|Honda Beat|
|Nomor Polisi|Z 1234 AB|
|Tanggal Servis|20 Desember 2026|
|Layanan|Ganti Oli|
|Harga|Rp50.000|
|Layanan|Servis Ringan|
|Harga|Rp100.000|
|Metode Pembayaran|Transfer Bank|

Total pembayaran: **Rp150.000**

### Teknologi

|Komponen|Teknologi|
|---|---|
|Bahasa Pemrograman|PHP 8.2+|
|Framework|Laravel 12|
|Database|MySQL|
|Web Server|Apache XAMPP / Laravel Development Server|
|ORM|Eloquent|
|Antarmuka|Blade Template|
|Desain|GRASP|

---

# 2. Persiapan Lingkungan Pengembangan

Pastikan komputer sudah memiliki:

- XAMPP.
- PHP 8.2 atau lebih baru.
- Composer.
- Browser.
- Visual Studio Code (opsional).

Jalankan XAMPP Control Panel dan aktifkan:

- Apache.
- MySQL.

Untuk menjalankan Laravel, kita akan menggunakan `php artisan serve`. Dengan cara ini, Apache tidak wajib digunakan untuk mengakses aplikasi, tetapi MySQL tetap harus aktif.

# 3. Membuat Project Laravel

Buka Command Prompt (CMD).

Masuk ke folder `htdocs`:

```
cd C:\xampp\htdocs
```

Buat project Laravel:

```
composer create-project laravel/laravel booking-service "^12.0"
```

Masuk ke folder project:

```
cd booking-service
```

Periksa versi Laravel:

```
php artisan --version
```

Hasil yang diharapkan:

```
Laravel Framework 12.x.x
```

Struktur folder utama:

```
C:\xampp\htdocs\booking-service
│
├── app
├── bootstrap
├── config
├── database
│   ├── factories
│   ├── migrations
│   └── seeders
├── public
├── resources
│   └── views
├── routes
├── storage
├── .env
├── artisan
└── composer.json
```

---

# 4. Membuat Database MySQL

Buka browser:

[http://localhost/phpmyadmin](http://localhost/phpmyadmin)

Buat database baru dengan nama:

```
booking_servis
```

Selanjutnya, buka file `.env` pada project Laravel.

Lokasi:

```
C:\xampp\htdocs\booking-service\.env
```

Sesuaikan konfigurasi:

```
APP_NAME="Booking Servis"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=booking_servis
DB_USERNAME=root
DB_PASSWORD=
```

Simpan file tersebut.

Kemudian jalankan:

```
php artisan config:clear
```

---

# 5. Membuat Migration Database

Pada bagian ini kita akan membuat enam tabel database.

**Penting:** Buat project baru sesuai langkah sebelumnya. Jangan mencampurkan migration dari project lama agar tidak terjadi duplikasi tabel.

## 5.1 Membuat Migration Pelanggan

Jalankan:

```
php artisan make:migration create_pelanggan_table
```

Buka file yang dibuat di:

`database/migrations/xxxx_create_pelanggan_table.php`

Isi:

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('pelanggan', function (Blueprint $table) {
            $table->id();
            $table->string('nama');
            $table->string('no_telepon');
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('pelanggan');
    }
};
```

## 5.2 Membuat Migration Kendaraan

```
php artisan make:migration create_kendaraans_table
```

Isi:

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('kendaraans', function (Blueprint $table) {
            $table->id();

            $table->foreignId('pelanggan_id')
                ->constrained('pelanggan')
                ->cascadeOnDelete();

            $table->string('nomor_polisi');
            $table->string('merek');

            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('kendaraans');
    }
};
```

## 5.3 Membuat Migration Layanan Servis

```
php artisan make:migration create_layanan_servis_table
```

Isi:

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('layanan_servis', function (Blueprint $table) {
            $table->id();
            $table->string('nama_layanan');
            $table->decimal('harga', 12, 2);
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('layanan_servis');
    }
};
```

## 5.4 Membuat Migration Booking

```
php artisan make:migration create_bookings_table
```

Isi:

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('bookings', function (Blueprint $table) {
            $table->id();

            $table->string('kode_booking')->unique();

            $table->foreignId('pelanggan_id')
                ->constrained('pelanggan');

            $table->foreignId('kendaraan_id')
                ->constrained('kendaraans');

            $table->date('tanggal_servis');

            $table->decimal('total_biaya', 12, 2)
                ->default(0);

            $table->string('status')
                ->default('menunggu');

            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('bookings');
    }
};
```

## 5.5 Membuat Migration Detail Booking

```
php artisan make:migration create_detail_booking_table
```

Isi:

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('detail_booking', function (Blueprint $table) {
            $table->id();

            $table->foreignId('booking_id')
                ->constrained('bookings')
                ->cascadeOnDelete();

            $table->foreignId('layanan_servis_id')
                ->constrained('layanan_servis');

            $table->integer('jumlah');

            $table->decimal('harga', 12, 2);

            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('detail_booking');
    }
};
```

## 5.6 Membuat Migration Pembayaran

```
php artisan make:migration create_pembayarans_table
```

Isi:

```
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('pembayarans', function (Blueprint $table) {
            $table->id();

            $table->foreignId('booking_id')
                ->unique()
                ->constrained('bookings')
                ->cascadeOnDelete();

            $table->string('metode');

            $table->decimal('jumlah', 12, 2);

            $table->string('status')
                ->default('menunggu');

            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('pembayarans');
    }
};
```

### 5.7 Periksa Urutan Migration

Pastikan urutan timestamp file migration sesuai tabel berikut:

|Urutan|Migration|
|---|---|
|1|create_pelanggan_table|
|2|create_kendaraans_table|
|3|create_layanan_servis_table|
|4|create_bookings_table|
|5|create_detail_booking_table|
|6|create_pembayarans_table|

Jangan membuat dua migration dengan fungsi membuat tabel yang sama.

### 5.8 Jalankan Migration

Karena ini project baru, jalankan:

```
php artisan migrate
```

Periksa status:

```
php artisan migrate:status
```

Semua migration seharusnya berstatus `Ran`.

---

# 6. Membuat Model Laravel

Buat enam model:

```
php artisan make:model Pelanggan
php artisan make:model Kendaraan
php artisan make:model LayananServis
php artisan make:model Booking
php artisan make:model DetailBooking
php artisan make:model Pembayaran
```

## 6.1 Model Pelanggan

File: `app/Models/Pelanggan.php`

```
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

## 6.2 Model Kendaraan

File: `app/Models/Kendaraan.php`

```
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

## 6.3 Model LayananServis

File: `app/Models/LayananServis.php`

```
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

## 6.4 Model DetailBooking

File: `app/Models/DetailBooking.php`

```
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

## 6.5 Model Booking

File: `app/Models/Booking.php`

```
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

    // GRASP: Creator
    public function tambahLayanan($layanan, $jumlah)
    {
        return $this->detail()->create([
            'layanan_servis_id' => $layanan->id,
            'jumlah' => $jumlah,
            'harga' => $layanan->harga
        ]);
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

## 6.6 Model Pembayaran

File: `app/Models/Pembayaran.php`

```
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Pembayaran extends Model
{
    protected $fillable = [
        'booking_id',
        'metode',
        'jumlah',
        'status'
    ];

    public function booking()
    {
        return $this->belongsTo(Booking::class);
    }
}
```

---

# 7. Membuat Interface dan Implementasi Pembayaran

Bagian ini menerapkan Polymorphism, Low Coupling, dan Protected Variations.

Buat folder:

```
app/Contracts
```

Buat file `MetodePembayaran.php`:

```
<?php

namespace App\Contracts;

interface MetodePembayaran
{
    public function bayar(float $jumlah): string;
}
```

Buat folder:

```
app/Payments
```

### TransferBank.php

```
<?php

namespace App\Payments;

use App\Contracts\MetodePembayaran;

class TransferBank implements MetodePembayaran
{
    public function bayar(float $jumlah): string
    {
        return "Transfer Bank sebesar Rp" .
            number_format($jumlah, 0, ',', '.');
    }
}
```

### EWallet.php

```
<?php

namespace App\Payments;

use App\Contracts\MetodePembayaran;

class EWallet implements MetodePembayaran
{
    public function bayar(float $jumlah): string
    {
        return "E-Wallet sebesar Rp" .
            number_format($jumlah, 0, ',', '.');
    }
}
```

---

# 8. Membuat Repository

Buat folder:

```
app/Repositories
```

Buat file `BookingRepository.php`:

```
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
            'detail.layanan',
            'pembayaran'
        ])->findOrFail($id);
    }
}
```

Repository merupakan contoh Pure Fabrication. Repository juga menjadi perantara antara Controller dan mekanisme penyimpanan data.

---

# 9. Membuat Controller

Buat controller:

```
php artisan make:controller BookingController
```

File:

`app/Http/Controllers/BookingController.php`

Isi:

```
<?php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;
use Illuminate\Validation\Rule;

use App\Models\Booking;
use App\Models\Pelanggan;
use App\Models\Kendaraan;
use App\Models\LayananServis;
use App\Models\Pembayaran;

use App\Payments\TransferBank;
use App\Payments\EWallet;

use App\Repositories\BookingRepository;

class BookingController extends Controller
{
    protected $repository;

    public function __construct(
        BookingRepository $repository
    ) {
        $this->repository = $repository;
    }

    // Menampilkan formulir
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

    // Memproses booking
    public function store(Request $request)
    {
        $data = $request->validate([
            'pelanggan_id' => [
                'required',
                'exists:pelanggan,id'
            ],

            'kendaraan_id' => [
                'required',
                'exists:kendaraans,id'
            ],

            'tanggal_servis' => [
                'required',
                'date',
                'after_or_equal:today'
            ],

            'layanan' => [
                'required',
                'array',
                'min:1'
            ],

            'layanan.*.id' => [
                'required',
                'distinct',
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

        $kendaraan = Kendaraan::where(
            'id',
            $data['kendaraan_id']
        )->where(
            'pelanggan_id',
            $data['pelanggan_id']
        )->firstOrFail();

        $booking = DB::transaction(function () use ($data) {

            // GRASP: Creator
            $booking = Booking::create([
                'kode_booking' => 'BK-' .
                    strtoupper(Str::random(8)),

                'pelanggan_id' => $data['pelanggan_id'],

                'kendaraan_id' => $data['kendaraan_id'],

                'tanggal_servis' => $data['tanggal_servis'],

                'total_biaya' => 0,

                'status' => 'menunggu'
            ]);

            foreach ($data['layanan'] as $item) {

                $layanan = LayananServis::findOrFail(
                    $item['id']
                );

                $booking->tambahLayanan(
                    $layanan,
                    $item['jumlah']
                );
            }

            // GRASP: Information Expert
            $booking->load('detail');

            $total = $booking->hitungTotal();

            $booking->update([
                'total_biaya' => $total
            ]);

            // Polymorphism
            $metode = match ($data['metode_pembayaran']) {
                'transfer' => new TransferBank(),
                'ewallet' => new EWallet()
            };

            $hasil = $metode->bayar($total);

            Pembayaran::create([
                'booking_id' => $booking->id,
                'metode' => $data['metode_pembayaran'],
                'jumlah' => $total,
                'status' => 'menunggu'
            ]);

            // GRASP: Indirection dan Pure Fabrication
            $this->repository->simpan($booking);

            return $booking;
        });

        return redirect()->route(
            'booking.show',
            $booking->id
        )->with('success', 'Booking berhasil dibuat!');
    }

    // Menampilkan detail booking
    public function show($id)
    {
        $booking = $this->repository->cari($id);

        return view('booking.show', compact('booking'));
    }
}
```

---

# 10. Membuat Halaman Formulir Booking

Buat folder:

```
resources/views/booking
```

Buat file:

`resources/views/booking/create.blade.php`

Gunakan kode berikut:

```
<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">

    <title>Booking Servis Motor</title>

    <style>
        body {
            font-family: Arial;
            background: #f1f5f9;
            padding: 30px;
        }

        .container {
            max-width: 750px;
            margin: auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
        }

        h2 {
            color: #1e40af;
        }

        label {
            display: block;
            margin-top: 15px;
            font-weight: bold;
        }

        input, select {
            width: 100%;
            padding: 10px;
            margin-top: 5px;
            box-sizing: border-box;
        }

        .layanan {
            background: #f8fafc;
            padding: 12px;
            margin-top: 10px;
        }

        .layanan input[type="checkbox"] {
            width: auto;
        }

        .layanan input[type="number"] {
            width: 100px;
        }

        button {
            margin-top: 25px;
            padding: 12px 20px;
            background: #2563eb;
            color: white;
            border: none;
            cursor: pointer;
        }

        .error {
            color: red;
        }
    </style>
</head>

<body>

<div class="container">

    <h2>Booking Servis Motor</h2>

    <p>Silakan isi formulir booking servis motor.</p>

    @if ($errors->any())
        <div class="error">
            <strong>Terjadi kesalahan:</strong>

            <ul>
                @foreach ($errors->all() as $error)
                    <li>{{ $error }}</li>
                @endforeach
            </ul>
        </div>
    @endif

    <form action="{{ route('booking.store') }}"
          method="POST">

        @csrf

        <label>Nama Pelanggan</label>

        <select name="pelanggan_id" required>

            <option value="">Pilih Pelanggan</option>

            @foreach ($pelanggan as $p)

                <option value="{{ $p->id }}"
                    @selected(old('pelanggan_id') == $p->id)>
                    {{ $p->nama }}
                </option>

            @endforeach

        </select>

        <label>Kendaraan</label>

        <select name="kendaraan_id" required>

            <option value="">Pilih Kendaraan</option>

            @foreach ($kendaraan as $k)

                <option value="{{ $k->id }}"
                    @selected(old('kendaraan_id') == $k->id)>
                    {{ $k->nomor_polisi }} - {{ $k->merek }}
                </option>

            @endforeach

        </select>

        <label>Tanggal Servis</label>

        <input type="date"
               name="tanggal_servis"
               min="{{ date('Y-m-d') }}"
               value="{{ old('tanggal_servis') }}"
               required>

        <label>Jenis Layanan Servis</label>

        @foreach ($layanan as $index => $l)

            <div class="layanan">

                <input type="checkbox"
                       name="layanan[{{ $index }}][id]"
                       value="{{ $l->id }}"
                       @checked(old("layanan.$index.id") == $l->id)>

                <strong>{{ $l->nama_layanan }}</strong>

                <br>

                Harga:
                Rp{{ number_format($l->harga, 0, ',', '.') }}

                <br>

                Jumlah:

                <input type="number"
                       name="layanan[{{ $index }}][jumlah]"
                       value="{{ old("layanan.$index.jumlah", 1) }}"
                       min="1">

            </div>

        @endforeach

        <label>Metode Pembayaran</label>

        <select name="metode_pembayaran" required>

            <option value="">Pilih Metode Pembayaran</option>

            <option value="transfer">Transfer Bank</option>

            <option value="ewallet">E-Wallet</option>

        </select>

        <button type="submit">
            Buat Booking
        </button>

    </form>

</div>

</body>
</html>
```

---

# 11. Membuat Halaman Detail Booking

Buat file:

`resources/views/booking/show.blade.php`

Isi:

```
<!DOCTYPE html>
<html lang="id">

<head>
    <meta charset="UTF-8">

    <title>Detail Booking</title>

    <style>
        body {
            font-family: Arial;
            background: #f1f5f9;
            padding: 30px;
        }

        .container {
            max-width: 700px;
            margin: auto;
            background: white;
            padding: 30px;
            border-radius: 10px;
        }

        h2 {
            color: #1e40af;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 20px;
        }

        td, th {
            padding: 12px;
            border-bottom: 1px solid #ddd;
            text-align: left;
        }

        .total {
            font-size: 22px;
            color: #16a34a;
            font-weight: bold;
        }

        .success {
            background: #dcfce7;
            padding: 12px;
            color: #166534;
            margin-bottom: 20px;
        }

        a {
            display: inline-block;
            margin-top: 25px;
            padding: 12px 20px;
            background: #2563eb;
            color: white;
            text-decoration: none;
        }
    </style>

</head>

<body>

<div class="container">

    <h2>Detail Booking Servis</h2>

    @if (session('success'))
        <div class="success">
            {{ session('success') }}
        </div>
    @endif

    <p>
        <strong>Kode Booking:</strong>
        {{ $booking->kode_booking }}
    </p>

    <p>
        <strong>Pelanggan:</strong>
        {{ $booking->pelanggan->nama }}
    </p>

    <p>
        <strong>Kendaraan:</strong>
        {{ $booking->kendaraan->merek }}
    </p>

    <p>
        <strong>Nomor Polisi:</strong>
        {{ $booking->kendaraan->nomor_polisi }}
    </p>

    <p>
        <strong>Tanggal Servis:</strong>
        {{ $booking->tanggal_servis }}
    </p>

    <p>
        <strong>Status:</strong>
        {{ ucfirst($booking->status) }}
    </p>

    <h3>Daftar Layanan</h3>

    <table>

        <thead>
            <tr>
                <th>Layanan</th>
                <th>Jumlah</th>
                <th>Subtotal</th>
            </tr>
        </thead>

        <tbody>

            @foreach ($booking->detail as $detail)

                <tr>

                    <td>
                        {{ $detail->layanan->nama_layanan }}
                    </td>

                    <td>
                        {{ $detail->jumlah }}
                    </td>

                    <td>
                        Rp{{ number_format(
                            $detail->hitungSubtotal(),
                            0,
                            ',',
                            '.'
                        ) }}
                    </td>

                </tr>

            @endforeach

        </tbody>

    </table>

    <h3 class="total">
        Total Pembayaran:
        Rp{{ number_format(
            $booking->total_biaya,
            0,
            ',',
            '.'
        ) }}
    </h3>

    <p>
        <strong>Metode Pembayaran:</strong>
        {{ ucfirst($booking->pembayaran->metode) }}
    </p>

    <p>
        <strong>Status Pembayaran:</strong>
        {{ ucfirst($booking->pembayaran->status) }}
    </p>

    <a href="{{ route('booking.index') }}">
        Booking Lagi
    </a>

</div>

</body>
</html>
```

---

# 12. Membuat Routes

Buka file:

`routes/web.php`

Isi:

```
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

Dengan demikian:

|Method|URL|Fungsi|
|---|---|---|
|GET|`/`|Mengarahkan ke halaman booking|
|GET|`/booking`|Menampilkan formulir|
|POST|`/booking`|Memproses booking|
|GET|`/booking/{id}`|Menampilkan detail booking|

---

# 13. Membuat Data Awal Menggunakan Seeder

Agar formulir dapat digunakan, kita perlu memasukkan data pelanggan, kendaraan, dan layanan servis.

Kita akan menggunakan Seeder agar lebih mudah dan tidak perlu memasukkan data secara manual melalui phpMyAdmin.

Jalankan:

```
php artisan make:seeder BookingSeeder
```

Buka:

`database/seeders/BookingSeeder.php`

Isi:

```
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;
use App\Models\Pelanggan;
use App\Models\Kendaraan;
use App\Models\LayananServis;

class BookingSeeder extends Seeder
{
    public function run(): void
    {
        $andi = Pelanggan::create([
            'nama' => 'Andi',
            'no_telepon' => '08123456789'
        ]);

        $budi = Pelanggan::create([
            'nama' => 'Budi',
            'no_telepon' => '08123456788'
        ]);

        Kendaraan::create([
            'pelanggan_id' => $andi->id,
            'nomor_polisi' => 'Z 1234 AB',
            'merek' => 'Honda Beat'
        ]);

        Kendaraan::create([
            'pelanggan_id' => $budi->id,
            'nomor_polisi' => 'Z 5678 CD',
            'merek' => 'Yamaha NMAX'
        ]);

        LayananServis::create([
            'nama_layanan' => 'Ganti Oli',
            'harga' => 50000
        ]);

        LayananServis::create([
            'nama_layanan' => 'Servis Ringan',
            'harga' => 100000
        ]);

        LayananServis::create([
            'nama_layanan' => 'Servis Lengkap',
            'harga' => 250000
        ]);
    }
}
```

Buka file:

`database/seeders/DatabaseSeeder.php`

Isi:

```
<?php

namespace Database\Seeders;

use Illuminate\Database\Seeder;

class DatabaseSeeder extends Seeder
{
    public function run(): void
    {
        $this->call([
            BookingSeeder::class
        ]);
    }
}
```

Jalankan:

```
php artisan db:seed
```

Sekarang database sudah memiliki data awal.

---

# 14. Menjalankan Aplikasi

Pastikan MySQL XAMPP sudah aktif.

Buka CMD:

```
cd C:\xampp\htdocs\booking-service
```

Jalankan:

```
php artisan serve
```

Jika berhasil, akan muncul:

```
INFO Server running on [http://127.0.0.1:8000]
```

Buka browser:

**[http://127.0.0.1:8000](http://127.0.0.1:8000)**

Browser akan diarahkan ke halaman booking.

---

# 15. Menguji Aplikasi Melalui Browser

Kita akan melakukan pengujian tanpa Postman.

### Pengujian 1: Menampilkan Formulir Booking

Buka:

`http://127.0.0.1:8000/booking`

Formulir akan menampilkan data:

**Pelanggan**

- Andi
- Budi

**Kendaraan**

- Z 1234 AB - Honda Beat
- Z 5678 CD - Yamaha NMAX

**Layanan Servis**

- Ganti Oli - Rp50.000
- Servis Ringan - Rp100.000
- Servis Lengkap - Rp250.000

### Pengujian 2: Membuat Booking

Isi formulir seperti berikut:

|Field|Nilai|
|---|---|
|Pelanggan|Andi|
|Kendaraan|Honda Beat|
|Tanggal Servis|Pilih tanggal mendatang|
|Ganti Oli|Centang|
|Jumlah Ganti Oli|1|
|Servis Ringan|Centang|
|Jumlah Servis Ringan|1|
|Metode Pembayaran|Transfer Bank|

Klik tombol **Buat Booking**.

### Pengujian 3: Melihat Hasil Booking

Jika berhasil, browser akan diarahkan ke halaman detail booking.

Contoh hasil:

```
=================================
       DETAIL BOOKING SERVIS
=================================

Kode Booking : BK-XXXXXXXX
Pelanggan    : Andi
Kendaraan    : Honda Beat
Nomor Polisi : Z 1234 AB

Tanggal Servis : 2026-12-20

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

### Pengujian 4: Memeriksa Database

Buka:

`http://localhost/phpmyadmin`

Pilih database `booking_servis`.

Periksa enam tabel:

|Tabel|Informasi|
|---|---|
|pelanggan|Data pelanggan|
|kendaraans|Data kendaraan|
|layanan_servis|Data layanan|
|bookings|Transaksi booking|
|detail_booking|Detail layanan yang dipesan|
|pembayarans|Informasi pembayaran|

Pastikan data transaksi berhasil tersimpan.

---

# 16. Pemetaan Penerapan Sembilan GRASP

Berikut hubungan implementasi program dengan sembilan pola GRASP.

|No.|Pola GRASP|Implementasi|File|
|---|---|---|---|
|1|Information Expert|Menghitung subtotal dan total biaya|DetailBooking.php, Booking.php|
|2|Creator|Membuat objek DetailBooking|Booking.php|
|3|Controller|Mengendalikan proses booking|BookingController.php|
|4|Low Coupling|Menggunakan abstraksi metode pembayaran|MetodePembayaran.php|
|5|High Cohesion|Memisahkan tanggung jawab setiap class|Seluruh class|
|6|Polymorphism|Implementasi pembayaran berbeda|TransferBank.php, EWallet.php|
|7|Pure Fabrication|Mengelola penyimpanan booking|BookingRepository.php|
|8|Indirection|Repository menjadi perantara akses data|BookingController.php|
|9|Protected Variations|Melindungi variasi metode pembayaran|MetodePembayaran.php|

---

# 17. Troubleshooting

Berikut beberapa kendala yang mungkin terjadi.

|Error|Penyebab|Solusi|
|---|---|---|
|Table pelanggan doesn't exist|Migration pelanggan belum dijalankan|Jalankan `php artisan migrate`|
|Table bookings already exists|Ada migration duplikat|Periksa file migration|
|GET method not supported|Route GET belum terdaftar|Periksa `routes/web.php`|
|Class not found|Namespace atau nama class salah|Periksa namespace dan jalankan `composer dump-autoload`|
|View not found|File Blade tidak berada di lokasi benar|Periksa folder `resources/views/booking`|
|Foreign key constraint fails|Tabel induk atau data relasi belum tersedia|Periksa urutan migration dan foreign key|

**Jika project masih baru dan belum ada data penting**, Anda dapat membangun ulang database dengan:

```
php artisan migrate:fresh --seed
```

Perintah ini menghapus seluruh tabel, menjalankan ulang migration, kemudian memasukkan data awal melalui seeder. Jangan gunakan jika terdapat data yang ingin dipertahankan.

---

# 18. Tugas Pengembangan untuk Mahasiswa

Setelah aplikasi berhasil dijalankan, mahasiswa dapat diberikan tugas pengembangan berikut:

1. Tambahkan metode pembayaran QRIS.
2. Tambahkan class Mekanik.
3. Tambahkan fitur pemilihan mekanik.
4. Tambahkan validasi agar jadwal servis tidak dapat dipesan dua kali.
5. Tambahkan fitur pembatalan booking.
6. Tambahkan fitur perubahan status booking.
7. Buat UML Class Diagram berdasarkan implementasi program.
8. Identifikasi penerapan sembilan pola GRASP pada source code.

---
# 19. Kesimpulan

Melalui project ini, mahasiswa dapat memahami bahwa penerapan GRASP tidak hanya berkaitan dengan teori desain class, tetapi juga dapat diimplementasikan secara langsung dalam aplikasi Laravel.

Hal terpenting yang perlu diperhatikan adalah **setiap class harus memiliki tanggung jawab yang jelas, saling berkolaborasi, dan tidak memiliki ketergantungan yang berlebihan**.

Dengan demikian, mahasiswa tidak hanya belajar membuat aplikasi yang berjalan, tetapi juga belajar menghasilkan desain perangkat lunak berorientasi objek yang baik.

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

---
---


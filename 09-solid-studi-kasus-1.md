# **Studi Kasus Penerapan Prinsip SOLID Menggunakan PHP Laravel**

## **1. Studi Kasus: Sistem Booking Layanan Servis Motor**

Kita akan membuat contoh penerapan kelima prinsip SOLID menggunakan framework **Laravel (PHP)** dengan studi kasus sistem booking layanan servis motor.

Contoh ini dirancang untuk memperlihatkan bagaimana prinsip SOLID diterapkan dalam struktur aplikasi Laravel, khususnya pada Model, Service, Repository, Interface, dan Controller.

## **2. Deskripsi Studi Kasus**

Sebuah bengkel motor ingin mengembangkan aplikasi booking layanan servis motor. Aplikasi tersebut memiliki fitur:
1. Pelanggan dapat melakukan booking layanan servis.
2. Pelanggan dapat memilih jenis layanan servis.
3. Sistem menghitung total biaya booking.
4. Sistem menyimpan transaksi booking ke database.
5. Sistem mengirimkan notifikasi kepada pelanggan.
6. Sistem mendukung beberapa metode pembayaran.

Contoh layanan servis:

| Layanan        | Biaya     |
| -------------- | --------- |
| Servis ringan  | Rp75.000  |
| Ganti oli      | Rp50.000  |
| Servis lengkap | Rp150.000 |
| Tune up        | Rp100.000 |

Sistem dirancang agar nantinya mudah dikembangkan, misalnya menambahkan metode pembayaran baru, layanan servis baru, atau metode notifikasi baru.

## **3. Gambaran Arsitektur Aplikasi**

Sebelum membuat kode program, kita perlu memahami pembagian tanggung jawab setiap komponen.

![](files/Pasted%20image%2020261209062642.png)

Arsitektur yang akan digunakan:

| Komponen     | Tanggung Jawab                                   |
| ------------ | ------------------------------------------------ |
| Model        | Merepresentasikan data dan relasi database       |
| Controller   | Menerima HTTP request dan mengembalikan response |
| Service      | Mengelola proses bisnis aplikasi                 |
| Repository   | Mengelola akses data ke database                 |
| Interface    | Mendefinisikan kontrak layanan                   |
| Notification | Mengirim notifikasi pelanggan                    |
| Payment      | Memproses pembayaran                             |

Kita akan menggunakan pendekatan pemisahan tanggung jawab agar kode lebih terstruktur.

## **4. Struktur Folder Laravel**

Berikut struktur folder yang akan digunakan:

```
app/
│
├── Models/
│   ├── Booking.php
│   ├── Layanan.php
│   └── Pelanggan.php
│
├── Http/
│   └── Controllers/
│       └── BookingController.php
│
├── Interfaces/
│   ├── BookingRepositoryInterface.php
│   ├── NotificationInterface.php
│   └── PaymentInterface.php
│
├── Repositories/
│   └── BookingRepository.php
│
└── Services/
    ├── BookingService.php
    ├── EmailNotificationService.php
    ├── WhatsAppNotificationService.php
    ├── CashPaymentService.php
    └── TransferPaymentService.php
```

# **5. Implementasi Program**

Kita akan membangun aplikasi secara bertahap dengan melihat penerapan masing-masing prinsip SOLID.

## **A. Single Responsibility Principle (SRP)**

S — Single Responsibility Principle

**Konsep:** Setiap kelas hanya memiliki satu tanggung jawab utama.

### **Permasalahan**

Bayangkan kita membuat sebuah kelas `Booking` yang menangani seluruh proses berikut:

- Menyimpan data booking.
    
- Menghitung biaya servis.
    
- Menyimpan data ke database.
    
- Mengirim notifikasi.
    
- Memproses pembayaran.
    

Contoh implementasi yang kurang baik:

```

class Booking
{
    public function tambahLayanan()
    {
        // Menambahkan layanan servis
    }

    public function hitungTotal()
    {
        // Menghitung total biaya
    }

    public function simpan()
    {
        // Menyimpan booking ke database
    }

    public function kirimNotifikasi()
    {
        // Mengirim notifikasi
    }

    public function bayar()
    {
        // Memproses pembayaran
    }
}
```

Kelas tersebut memiliki terlalu banyak tanggung jawab.

Jika terdapat perubahan pada mekanisme pembayaran, kelas `Booking` harus diubah. Begitu pula jika terdapat perubahan pada mekanisme notifikasi.

### **Solusi: Memisahkan Tanggung Jawab**

Kita pisahkan tanggung jawab ke dalam beberapa kelas.

**1. Model Booking**

File: `app/Models/Booking.php`

```php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Booking extends Model
{
    protected $fillable = [
        'pelanggan_id',
        'tanggal_booking',
        'total_biaya',
        'status'
    ];

    public function layanan()
    {
        return $this->belongsToMany(
            Layanan::class,
            'booking_layanan'
        );
    }

    public function pelanggan()
    {
        return $this->belongsTo(Pelanggan::class);
    }
}
```

Model `Booking` bertanggung jawab merepresentasikan data booking dan relasinya.

**2. Model Layanan**

File: `app/Models/Layanan.php`

```php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Layanan extends Model
{
    protected $fillable = [
        'nama_layanan',
        'biaya'
    ];
}
```

Model ini merepresentasikan data layanan servis.

**3. BookingService**

File: `app/Services/BookingService.php`

```php

namespace App\Services;

use App\Models\Booking;
use App\Models\Layanan;

class BookingService
{
    public function hitungTotal(array $layananIds)
    {
        return Layanan::whereIn(
            'id',
            $layananIds
        )->sum('biaya');
    }
}
```

Kelas `BookingService` bertanggung jawab menjalankan logika bisnis terkait booking, dalam contoh ini menghitung total biaya layanan.

**Analisis SRP:**

|Kelas|Tanggung Jawab|
|---|---|
|Booking|Mengelola data booking|
|Layanan|Mengelola data layanan|
|BookingService|Mengelola proses bisnis booking|

Dengan demikian, masing-masing kelas mempunyai tanggung jawab yang lebih jelas.

## **B. Open/Closed Principle (OCP)**

**Konsep:** Kelas harus terbuka untuk pengembangan (_extension_), tetapi tertutup untuk modifikasi (_modification_).

### **Permasalahan**

Sistem booking mendukung beberapa metode pembayaran:
- Tunai.
- Transfer bank.
- E-wallet.

Programmer membuat kode seperti berikut:

```php

class PaymentService
{
    public function bayar($metode, $jumlah)
    {
        if ($metode == 'tunai') {
            echo "Pembayaran tunai";
        }
        elseif ($metode == 'transfer') {
            echo "Pembayaran transfer";
        }
        elseif ($metode == 'ewallet') {
            echo "Pembayaran e-wallet";
        }
    }
}
```

Jika ingin menambahkan metode pembayaran kartu kredit, kita harus memodifikasi kelas `PaymentService`.

### **Solusi: Menggunakan Interface**

**1. Membuat interface PaymentInterface**

File: `app/Interfaces/PaymentInterface.php`

```php

namespace App\Interfaces;

interface PaymentInterface
{
    public function bayar(float $jumlah);
}
```

Interface ini mendefinisikan kontrak bahwa setiap metode pembayaran harus memiliki fungsi `bayar()`.

**2. Membuat kelas pembayaran tunai**

File: `app/Services/CashPaymentService.php`

```php

namespace App\Services;

use App\Interfaces\PaymentInterface;

class CashPaymentService implements PaymentInterface
{
    public function bayar(float $jumlah)
    {
        return "Pembayaran tunai sebesar Rp"
            . number_format($jumlah);
    }
}
```

**3. Membuat kelas pembayaran transfer**

File: `app/Services/TransferPaymentService.php`

```php

namespace App\Services;

use App\Interfaces\PaymentInterface;

class TransferPaymentService implements PaymentInterface
{
    public function bayar(float $jumlah)
    {
        return "Pembayaran transfer sebesar Rp"
            . number_format($jumlah);
    }
}
```

**4. Membuat kelas pembayaran e-wallet**

File: `app/Services/EWalletPaymentService.php`

```php

namespace App\Services;

use App\Interfaces\PaymentInterface;

class EWalletPaymentService implements PaymentInterface
{
    public function bayar(float $jumlah)
    {
        return "Pembayaran e-wallet sebesar Rp"
            . number_format($jumlah);
    }
}
```

**Bagaimana jika ingin menambahkan metode pembayaran kartu kredit?**

Kita cukup membuat kelas baru:

```php

namespace App\Services;

use App\Interfaces\PaymentInterface;

class CreditCardPaymentService implements PaymentInterface
{
    public function bayar(float $jumlah)
    {
        return "Pembayaran kartu kredit sebesar Rp"
            . number_format($jumlah);
    }
}
```

Kita tidak perlu mengubah interface `PaymentInterface` maupun kelas pembayaran lainnya.

**Analisis OCP:**

Penambahan metode pembayaran dilakukan dengan membuat kelas baru yang mengimplementasikan `PaymentInterface`.

![](files/Pasted%20image%2020261209062934.png)


## **C. Liskov Substitution Principle (LSP)**

**Konsep:** Objek dari kelas turunan harus dapat menggantikan objek dari kelas induknya tanpa mengubah kebenaran program.

### **Permasalahan**

Misalnya, sistem memiliki kelas induk `PaymentService` dengan metode `bayar()`.

Kemudian terdapat kelas turunan `CashPayment` dan `TransferPayment`.

Jika salah satu kelas turunan tidak dapat menjalankan metode `bayar()` sesuai kontrak kelas induknya, maka desain tersebut melanggar LSP.

Contoh sederhana:

```php

class PaymentService
{
    public function bayar()
    {
        return "Pembayaran berhasil";
    }
}

class CashPayment extends PaymentService
{
    // Pembayaran tunai
}

class TransferPayment extends PaymentService
{
    public function bayar()
    {
        throw new Exception(
            "Transfer tidak dapat diproses"
        );
    }
}
```

Kelas `TransferPayment` tidak memenuhi perilaku yang dijanjikan kelas induknya.

### **Solusi: Memastikan Kontrak Perilaku**

Dalam contoh Laravel kita, interface `PaymentInterface` menjadi kontrak pembayaran.

Setiap implementasi wajib menyediakan metode `bayar()` dengan perilaku yang sesuai.

```php

interface PaymentInterface
{
    public function bayar(float $jumlah);
}

class CashPaymentService implements PaymentInterface
{
    public function bayar(float $jumlah)
    {
        return [
            'status' => 'success',
            'metode' => 'tunai',
            'jumlah' => $jumlah
        ];
    }
}

class TransferPaymentService implements PaymentInterface
{
    public function bayar(float $jumlah)
    {
        return [
            'status' => 'success',
            'metode' => 'transfer',
            'jumlah' => $jumlah
        ];
    }
}
```

Sekarang kita dapat membuat kode yang menggunakan berbagai implementasi pembayaran:

```

function prosesPembayaran(
    PaymentInterface $payment,
    float $jumlah
) {
    return $payment->bayar($jumlah);
}
```

Penggunaannya:

```

$cash = new CashPaymentService();

$result = prosesPembayaran($cash, 100000);

$transfer = new TransferPaymentService();

$result = prosesPembayaran($transfer, 200000);
```

Kedua objek dapat digunakan sebagai pengganti `PaymentInterface` karena memenuhi kontrak yang sama.

**Analisis LSP:**
- Semua implementasi pembayaran harus menyediakan metode `bayar()`.
- Semua implementasi harus menerima jumlah pembayaran sesuai kontrak.
- Semua implementasi harus menghasilkan perilaku yang sesuai dengan ekspektasi pemanggil.

Perlu dicatat, penggunaan interface saja belum otomatis menjamin LSP. Implementasinya juga harus mematuhi kontrak perilaku.

## **D. Interface Segregation Principle (ISP)**

**Konsep:** Sebuah kelas tidak boleh dipaksa mengimplementasikan metode yang tidak dibutuhkannya.

### **Permasalahan**

Sistem booking ingin menyediakan layanan notifikasi.

Terdapat dua jenis notifikasi:
- Email.
- WhatsApp.

Misalnya kita membuat satu interface besar:

```php

interface NotificationInterface
{
    public function sendEmail($pesan);

    public function sendWhatsApp($pesan);

    public function sendSMS($pesan);
}
```

Kemudian kelas `EmailNotificationService` hanya membutuhkan metode `sendEmail()`.

Namun, kelas tersebut tetap dipaksa mengimplementasikan metode WhatsApp dan SMS.

### **Solusi: Memisahkan Interface**

**1. Interface EmailNotificationInterface**

File: `app/Interfaces/EmailNotificationInterface.php`

```php

namespace App\Interfaces;

interface EmailNotificationInterface
{
    public function sendEmail(string $pesan);
}
```

**2. Interface WhatsAppNotificationInterface**

File: `app/Interfaces/WhatsAppNotificationInterface.php`

```php

namespace App\Interfaces;

interface WhatsAppNotificationInterface
{
    public function sendWhatsApp(string $pesan);
}
```

**3. Implementasi Email**

File: `app/Services/EmailNotificationService.php`

```php

namespace App\Services;

use App\Interfaces\EmailNotificationInterface;

class EmailNotificationService
    implements EmailNotificationInterface
{
    public function sendEmail(string $pesan)
    {
        return "Email terkirim: " . $pesan;
    }
}
```

**4. Implementasi WhatsApp**

File: `app/Services/WhatsAppNotificationService.php`

```php

namespace App\Services;

use App\Interfaces\WhatsAppNotificationInterface;

class WhatsAppNotificationService
    implements WhatsAppNotificationInterface
{
    public function sendWhatsApp(string $pesan)
    {
        return "WhatsApp terkirim: " . $pesan;
    }
}
```

**Analisis ISP:**

| Kelas                       | Interface yang Diimplementasikan |
| --------------------------- | -------------------------------- |
| EmailNotificationService    | EmailNotificationInterface       |
| WhatsAppNotificationService | WhatsAppNotificationInterface    |

Masing-masing kelas hanya mengimplementasikan kontrak yang dibutuhkan.

## **E. Dependency Inversion Principle (DIP)**

**Konsep:** Modul tingkat tinggi tidak boleh bergantung langsung pada modul tingkat rendah. Keduanya harus bergantung pada abstraksi.

### **Permasalahan**

Misalnya, kelas `BookingService` membutuhkan layanan notifikasi.

Programmer membuat ketergantungan langsung seperti berikut:

```php

class BookingService
{
    private $notification;

    public function __construct()
    {
        $this->notification =
            new EmailNotificationService();
    }

    public function prosesBooking()
    {
        $this->notification->sendEmail(
            "Booking berhasil"
        );
    }
}
```

Apa permasalahannya?

Kelas `BookingService` bergantung langsung pada `EmailNotificationService`.

Jika ingin mengganti notifikasi menjadi WhatsApp, kelas `BookingService` harus diubah.

### **Solusi: Menggunakan Dependency Injection**

Kita gunakan interface sebagai abstraksi.

**1. Membuat interface NotificationInterface**

File: `app/Interfaces/NotificationInterface.php`

```php

namespace App\Interfaces;

interface NotificationInterface
{
    public function send(string $pesan);
}
```

**2. Implementasi EmailNotificationService**

```php

namespace App\Services;

use App\Interfaces\NotificationInterface;

class EmailNotificationService
    implements NotificationInterface
{
    public function send(string $pesan)
    {
        return "Email terkirim: " . $pesan;
    }
}
```

**3. Implementasi WhatsAppNotificationService**

```php

namespace App\Services;

use App\Interfaces\NotificationInterface;

class WhatsAppNotificationService
    implements NotificationInterface
{
    public function send(string $pesan)
    {
        return "WhatsApp terkirim: " . $pesan;
    }
}
```

**4. Mengubah BookingService**

File: `app/Services/BookingService.php`

```php

namespace App\Services;

use App\Interfaces\NotificationInterface;

class BookingService
{
    protected $notification;

    public function __construct(
        NotificationInterface $notification
    ) {
        $this->notification = $notification;
    }

    public function prosesBooking()
    {
        return $this->notification->send(
            "Booking servis berhasil dibuat"
        );
    }
}
```

Perhatikan bagian:

```php
public function __construct(
    NotificationInterface $notification
)
```

Di sini `BookingService` tidak bergantung pada kelas konkret, tetapi bergantung pada interface.

Inilah yang disebut **Dependency Injection melalui Constructor**.

### **5. Menghubungkan Interface dengan Laravel Service Container**

Laravel menyediakan fitur Service Container untuk mengelola dependency injection.

Kita dapat melakukan binding interface ke implementasi konkret melalui:

File: `app/Providers/AppServiceProvider.php`

```php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;
use App\Interfaces\NotificationInterface;
use App\Services\EmailNotificationService;

class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(
            NotificationInterface::class,
            EmailNotificationService::class
        );
    }
}
```

Dengan binding tersebut, Laravel akan memberikan objek `EmailNotificationService` ketika membutuhkan `NotificationInterface`.

Jika ingin mengganti implementasi menjadi WhatsApp, cukup ubah binding:

```php
$this->app->bind(
    NotificationInterface::class,
    WhatsAppNotificationService::class
);
```

Kelas `BookingService` tidak perlu diubah.

![](files/Pasted%20image%2020261209063149.png)

# **6. Mengintegrasikan Semua Prinsip SOLID dalam Laravel**

Sekarang kita gabungkan prinsip-prinsip tersebut ke dalam proses booking.

## **6.1 Membuat BookingRepositoryInterface**

File: `app/Interfaces/BookingRepositoryInterface.php`

```php

namespace App\Interfaces;

use App\Models\Booking;

interface BookingRepositoryInterface
{
    public function create(array $data): Booking;

    public function findById(int $id): ?Booking;
}
```

## **6.2 Membuat BookingRepository**

File: `app/Repositories/BookingRepository.php`

```php

namespace App\Repositories;

use App\Models\Booking;
use App\Interfaces\BookingRepositoryInterface;

class BookingRepository implements BookingRepositoryInterface
{
    public function create(array $data): Booking
    {
        return Booking::create($data);
    }

    public function findById(int $id): ?Booking
    {
        return Booking::find($id);
    }
}
```

Repository bertanggung jawab menangani akses data booking.

## **6.3 Membuat BookingService**

File: `app/Services/BookingService.php`

```php

namespace App\Services;

use App\Interfaces\BookingRepositoryInterface;
use App\Interfaces\NotificationInterface;
use App\Models\Layanan;

class BookingService
{
    protected $repository;
    protected $notification;

    public function __construct(
        BookingRepositoryInterface $repository,
        NotificationInterface $notification
    ) {
        $this->repository = $repository;
        $this->notification = $notification;
    }

    public function buatBooking(array $data)
    {
        // Menghitung total biaya
        $total = Layanan::whereIn(
            'id',
            $data['layanan_ids']
        )->sum('biaya');

        // Menyimpan booking
        $booking = $this->repository->create([
            'pelanggan_id' => $data['pelanggan_id'],
            'tanggal_booking' => $data['tanggal_booking'],
            'total_biaya' => $total,
            'status' => 'menunggu'
        ]);

        // Menyimpan layanan yang dipilih
        $booking->layanan()->attach(
            $data['layanan_ids']
        );

        // Mengirim notifikasi
        $this->notification->send(
            "Booking servis berhasil dibuat"
        );

        return $booking;
    }
}
```

Catatan: Untuk aplikasi produksi, proses penyimpanan booking dan layanan sebaiknya dibungkus dengan `DB::transaction()` agar perubahan database bersifat atomik. Pengiriman notifikasi juga idealnya dilakukan setelah transaksi berhasil di-commit.

## **6.4 Membuat BookingController**

File: `app/Http/Controllers/BookingController.php`

```php

namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Services\BookingService;

class BookingController extends Controller
{
    protected $bookingService;

    public function __construct(
        BookingService $bookingService
    ) {
        $this->bookingService = $bookingService;
    }

    public function store(Request $request)
    {
        $data = $request->validate([
            'pelanggan_id' => 'required|integer',
            'tanggal_booking' => 'required|date',
            'layanan_ids' => 'required|array|min:1',
            'layanan_ids.*' => 'required|integer|exists:layanans,id'
        ]);

        $booking = $this->bookingService
            ->buatBooking($data);

        return response()->json([
            'message' => 'Booking berhasil dibuat',
            'data' => $booking
        ], 201);
    }
}
```

Controller hanya bertanggung jawab menerima request, melakukan validasi, memanggil service, dan mengembalikan response.

## **6.5 Binding Repository dan Notification**

File: `app/Providers/AppServiceProvider.php`

```php

namespace App\Providers;

use Illuminate\Support\ServiceProvider;

use App\Interfaces\BookingRepositoryInterface;
use App\Repositories\BookingRepository;

use App\Interfaces\NotificationInterface;
use App\Services\EmailNotificationService;

class AppServiceProvider extends ServiceProvider
{
    public function register(): void
    {
        $this->app->bind(
            BookingRepositoryInterface::class,
            BookingRepository::class
        );

        $this->app->bind(
            NotificationInterface::class,
            EmailNotificationService::class
        );
    }
}
```

## **6.6 Membuat Route**

File: `routes/api.php`

```php

use Illuminate\Support\Facades\Route;
use App\Http\Controllers\BookingController;

Route::post(
    '/booking',
    [BookingController::class, 'store']
);
```

## **6.7 Contoh Request API**

Kita dapat menguji endpoint menggunakan Postman.

POST

**/api/booking**

**Request Body (JSON)**

```json
{
  "pelanggan_id": 1,
  "tanggal_booking": "2026-12-10",
  "layanan_ids": [1, 2]
}
```

**Contoh Response**

```json
{
  "message": "Booking berhasil dibuat",
  "data": {
    "id": 1,
    "pelanggan_id": 1,
    "tanggal_booking": "2026-12-10",
    "total_biaya": 125000,
    "status": "menunggu"
  }
}
```

Contoh respons ilustratif, dengan asumsi layanan ID 1 dan 2 masing-masing berbiaya Rp75.000 dan Rp50.000.

# **7. Analisis Penerapan SOLID pada Sistem Booking**

Berikut pemetaan seluruh prinsip SOLID terhadap komponen Laravel yang sudah dibuat.

|Prinsip|Implementasi|Penjelasan|
|---|---|---|
|SRP|Model, Repository, Service, Controller dipisah|Setiap kelas mempunyai tanggung jawab berbeda|
|OCP|PaymentInterface dan NotificationInterface|Implementasi baru dapat ditambahkan tanpa mengubah pemanggil|
|LSP|CashPaymentService dan TransferPaymentService|Setiap implementasi memenuhi kontrak pembayaran|
|ISP|Interface pembayaran dan notifikasi dibuat spesifik|Kelas hanya mengimplementasikan fungsi yang diperlukan|
|DIP|Constructor Injection dan Service Container|Service bergantung pada interface, bukan kelas konkret|

**Hal penting untuk mahasiswa:** Dalam contoh ini, SRP, OCP, LSP, ISP, dan DIP saling berkaitan. Satu desain yang baik sering kali menerapkan beberapa prinsip SOLID secara bersamaan.

# **8. Latihan Pengembangan untuk Mahasiswa**

Setelah memahami implementasi di atas, mahasiswa dapat diberikan tugas pengembangan berikut.

1. **Menambahkan metode pembayaran**
	- Tambahkan metode pembayaran menggunakan QRIS melalui PaymentInterface. (Prinsip: OCP)
2. **Menambahkan notifikasi SMS**
	- Buat SMSNotificationService dan sesuaikan abstraksi notifikasi. (Prinsip: OCP dan DIP)
3. **Memisahkan interface**
	- Buat interface terpisah untuk notifikasi email, WhatsApp, dan SMS. (Prinsip: ISP)
4. **Memperbaiki struktur kelas**
	- Identifikasi kelas yang memiliki lebih dari satu tanggung jawab dan lakukan refactoring. (Prinsip: SRP)
5. **Menguji implementasi pembayaran**
	- Pastikan setiap metode pembayaran dapat digunakan melalui kontrak yang sama. (Prinsip: LSP)

## **9. Kesimpulan**

Melalui studi kasus sistem booking servis motor, kita dapat memahami bahwa penerapan SOLID bukan sekadar membuat banyak kelas atau interface.

Tujuan utamanya adalah membangun aplikasi dengan pembagian tanggung jawab yang tepat, ketergantungan yang terkontrol, dan struktur yang memungkinkan sistem berkembang tanpa menimbulkan banyak perubahan pada kode yang sudah ada.

**Pesan utama untuk mahasiswa:**
- SRP mengatur pembagian tanggung jawab.
- OCP mengatur bagaimana sistem dikembangkan.
- LSP mengatur hubungan perilaku kelas induk dan turunan.
- ISP mengatur desain interface.
- DIP mengatur arah ketergantungan antarkomponen.

Dengan memahami kelima prinsip tersebut, mahasiswa dapat mulai menerapkan desain perangkat lunak yang lebih baik dalam proyek PHP Laravel maupun framework lainnya.
# GRASP Fundamentals

## 1. Apa itu GRASP?

**GRASP** (_General Responsibility Assignment Software Patterns_) adalah kumpulan prinsip untuk menentukan **objek mana yang seharusnya bertanggung jawab** atas suatu perilaku dalam sistem berorientasi objek.

GRASP bukan framework atau aturan yang kaku. Ia membantu pengembang membuat desain yang:
- Mudah dipahami dan dirawat.
- Memiliki ketergantungan antarclass yang rendah.
- Mudah dikembangkan dan diuji.
- Memiliki pembagian tanggung jawab yang jelas.

Contoh pertanyaan yang dijawab GRASP:

> “Class mana yang sebaiknya menghitung total pesanan?”  
> “Objek mana yang membuat objek pembayaran?”  
> “Di mana logika proses checkout seharusnya ditempatkan?”

---
---
## 2. Konsep Dasar: _Responsibility_

Dalam pemrograman berorientasi objek, _responsibility_ adalah tanggung jawab yang dimiliki oleh sebuah objek untuk melakukan suatu pekerjaan.

Secara umum, terdapat dua jenis tanggung jawab.
1. **Doing Responsibility**: Tanggung jawab untuk melakukan suatu aktivitas atau tindakan. Contoh:
	- Menghitung total pembayaran.
	- Membuat pesanan.
	- Memproses transaksi.
	- Memvalidasi data pengguna.
2. **Knowing Responsibility**: Tanggung jawab untuk mengetahui atau menyediakan informasi tertentu. Contoh:
	- Mengetahui nama pelanggan.
	- Mengetahui harga produk.
	- Mengetahui daftar barang dalam pesanan.
	- Mengetahui status pembayaran.

**Contoh pembagian responsibility**
- **Class: Pelanggan**
	- Mengetahui nama pelanggan.
	- Mengetahui alamat pelanggan.
	- Mengetahui nomor telepon.
- **Class: Pesanan**
	- Mengetahui daftar produk yang dipesan.
	- Menghitung total harga pesanan.
	- Mengetahui status pesanan.

---
---

# 3. Pola-Pola GRASP

## 3.1 Information Expert

> 🔵 Berikan tanggung jawab kepada class yang memiliki informasi paling diperlukan untuk menjalankan tugas tersebut.

Contoh: total pesanan seharusnya dihitung oleh `Order`, karena `Order` memiliki daftar item pesanan.

```java
class Order {
    private List<OrderItem> items;

    public double calculateTotal() {
        double total = 0;
        for (OrderItem item : items) {
            total += item.getSubtotal();
        }
        return total;
    }
}

class OrderItem {
    private Product product;
    private int quantity;

    public double getSubtotal() {
        return product.getPrice() * quantity;
    }
}
```

`OrderItem` menghitung subtotal karena mengetahui produk dan jumlahnya. `Order` menghitung total karena mengetahui seluruh item.

---
## 3.2 Creator

 > 🔵 Class A sebaiknya membuat objek B apabila A:
 >  - Menyimpan atau mengagregasi B.
 >  - Menggunakan B secara dekat.
 >  - Memiliki data yang dibutuhkan untuk membuat B.

Contoh: `Order` membuat `OrderItem` karena menyimpan kumpulan item tersebut.

```java
class Order {
    private List<OrderItem> items = new ArrayList<>();

    public void addProduct(Product product, int quantity) {
        OrderItem item = new OrderItem(product, quantity);
        items.add(item);
    }
}
```

---
## 3.3 Controller

> 🔵 Gunakan objek controller untuk menerima dan mengoordinasikan permintaan dari antarmuka pengguna atau sistem eksternal.

Controller tidak seharusnya memuat seluruh logika bisnis; tugasnya adalah meneruskan proses ke objek domain yang tepat.

**Contoh kasus: Sistem Booking Servis Motor**

Ketika pelanggan menekan tombol Booking Servis, sistem perlu melakukan beberapa proses:
1. Menerima permintaan booking.
2. Memeriksa data pelanggan.
3. Memeriksa ketersediaan jadwal.
4. Membuat data booking.
5. Menyimpan booking.


![](files/08-controller-1.png)

Contoh implementasi:

```java
class BookingController {

    void buatBooking(Pelanggan pelanggan,
                     Jadwal jadwal) {

        Booking booking =
            new Booking(pelanggan, jadwal);

        booking.simpan();
    }
}
```

> Controller menerima permintaan sistem dan mengoordinasikan objek lain untuk menjalankan proses.

---
## 3.4 Low Coupling

> 🔵 Minimalkan ketergantungan antarclass.

Class yang terlalu bergantung pada banyak class lain akan sulit diubah, diuji, dan digunakan kembali.

Kurang baik:

```java
class Order {
    void checkout() {
        Database db = new Database();
        EmailService email = new EmailService();
        PaymentGateway gateway = new PaymentGateway();
        // terlalu banyak ketergantungan langsung
    }
}
```

Lebih baik: gunakan abstraksi atau layanan yang disuntikkan sebagai dependensi.

```java
class PaymentService {
    private PaymentGateway gateway;

    PaymentService(PaymentGateway gateway) {
        this.gateway = gateway;
    }
}
```

---
## 3.5 High Cohesion

> 🔵 Pastikan setiap class memiliki tanggung jawab yang fokus dan saling berkaitan.

Class dengan kohesi tinggi lebih mudah dipahami dan dirawat.

Kurang baik:

```java
class UserManager {
    void login() {}
    void generateInvoice() {}
    void calculateTax() {}
    void sendEmail() {}
}
```

Lebih baik:

```java
class AuthenticationService {
    void login() {}
}

class InvoiceService {
    void generateInvoice() {}
}

class EmailService {
    void sendEmail() {}
}
```

---
## 3.6 Polymorphism

Polymorphism adalah pola yang digunakan ketika terdapat beberapa variasi perilaku dari suatu konsep yang sama.

Alih-alih menggunakan banyak kondisi untuk menentukan perilaku, setiap variasi perilaku diberikan kepada implementasi class masing-masing.

**Contoh kasus: Sistem Pembayaran**
Sistem mendukung beberapa metode pembayaran:
- Transfer Bank
- E-Wallet
- Kartu Kredit

Ketiganya memiliki perilaku yang sama, yaitu melakukan pembayaran, tetapi implementasinya berbeda.

![](files/08-polymorphism.png)

Contoh implementasi:

```java
interface Pembayaran {
    void bayar(double jumlah);
}

class TransferBank implements Pembayaran {
    public void bayar(double jumlah) {
        System.out.println("Transfer bank");
    }
}

class EWallet implements Pembayaran {
    public void bayar(double jumlah) {
        System.out.println("Pembayaran E-Wallet");
    }
}

class KartuKredit implements Pembayaran {
    public void bayar(double jumlah) {
        System.out.println("Pembayaran kartu kredit");
    }
}
```

> Gunakan polymorphism ketika terdapat beberapa variasi perilaku yang memiliki konsep atau antarmuka yang sama.

---

## 3.7 Pure Fabrication

> 🔵 Buat class baru yang tidak mewakili konsep domain secara langsung apabila hal itu menjaga *cohesion* dan mengurangi *coupling*.

Contoh: `Order` tidak perlu menangani penyimpanan ke database. Sebuah `OrderRepository` dapat dibuat khusus untuk tugas tersebut.

```java
class OrderRepository {
    public void save(Order order) {
        // simpan order ke database
    }
}
```

`OrderRepository` adalah _pure fabrication_ karena bukan objek bisnis utama seperti pesanan atau produk, tetapi berguna untuk desain sistem.

---
## 3.8 Indirection

> 🔵 Gunakan objek perantara untuk mengurangi ketergantungan langsung antara dua komponen.


**Contoh kasus: Sistem Pengiriman**

Sistem penjualan perlu mengirimkan informasi pesanan kepada jasa pengiriman.

Jika class `Pesanan` berkomunikasi langsung dengan JNE, J&T, dan SiCepat, maka ketergantungannya akan meningkat.

Solusinya adalah menggunakan class `PengirimanService` sebagai perantara.

```mermaid
flowchart TD
    A["Pesanan"]
    B["PengirimanService<br/>(Perantara)"]

    A --> B

    B --> C["JNE"]
    B --> D["J&T"]
    B --> E["SiCepat"]

    style A fill:#f5f5f7,stroke:#f5f5f7,color:#222
    style B fill:#eaf9f4,stroke:#eaf9f4,color:#222
    style C fill:#f5f5f7,stroke:#f5f5f7,color:#222
    style D fill:#f5f5f7,stroke:#f5f5f7,color:#222
    style E fill:#f5f5f7,stroke:#f5f5f7,color:#222
```

> Gunakan objek perantara untuk mengurangi ketergantungan langsung antara objek yang berkomunikasi.

---
## 3.9 Protected Variations

> 🔵 Lindungi bagian sistem yang berpotensi berubah dengan menggunakan interface atau abstraksi yang stabil.

Contoh: sistem mendukung beberapa pengiriman.

```java
interface ShippingStrategy {
    double calculateCost(double weight);
}

class RegularShipping implements ShippingStrategy {
    public double calculateCost(double weight) {
        return weight * 10000;
    }
}

class ExpressShipping implements ShippingStrategy {
    public double calculateCost(double weight) {
        return weight * 25000;
    }
}
```

> Penggunaan abstraksi melindungi bagian sistem yang berpotensi mengalami perubahan. Jika muncul metode pengiriman baru, cukup tambahkan class baru tanpa mengubah logika utama secara besar-besaran.

---
---
# 4. Ringkasan Pola GRASP

| Pola                 | Fokus Utama                     | Pertanyaan Panduan                                     |
| -------------------- | ------------------------------- | ------------------------------------------------------ |
| Information Expert   | Memberi tugas pada pemilik data | Siapa yang memiliki informasi yang dibutuhkan?         |
| Creator              | Menentukan pembuat objek        | Siapa yang menyimpan atau menggunakan objek baru?      |
| Controller           | Menangani input sistem          | Siapa yang menerima permintaan dari UI?                |
| Low Coupling         | Mengurangi ketergantungan       | Bagaimana class dapat saling tidak terlalu bergantung? |
| High Cohesion        | Menjaga fokus class             | Apakah class ini memiliki tugas yang terlalu beragam?  |
| Polymorphism         | Menangani variasi perilaku      | Apakah perilaku berubah menurut tipe objek?            |
| Pure Fabrication     | Membuat layanan pendukung       | Perlukah class bantuan agar desain lebih rapi?         |
| Indirection          | Menambahkan perantara           | Perlukah mediator untuk mengurangi ketergantungan?     |
| Protected Variations | Mengantisipasi perubahan        | Bagian mana yang kemungkinan akan berubah?             |

---
---
# 5. Studi Kasus: Sistem Booking Servis Motor

Materi ini menggunakan studi kasus **Sistem Booking Layanan Servis Motor** untuk memperlihatkan bagaimana sembilan pola GRASP diterapkan dalam perancangan dan implementasi program berorientasi objek.

Contoh dibuat menggunakan **Java**, dengan pendekatan Object-Oriented Programming (OOP). Setiap pola akan dijelaskan melalui permasalahan, solusi desain, dan contoh source code.

## Deskripsi Studi Kasus

Sebuah bengkel motor ingin mengembangkan sistem booking servis secara online. Sistem memungkinkan pelanggan melakukan pemesanan jadwal servis tanpa harus datang langsung ke bengkel.

### Kebutuhan fungsional
1. Pelanggan dapat melakukan booking servis motor.
2. Pelanggan dapat memilih jenis layanan servis.
3. Sistem dapat memeriksa ketersediaan jadwal servis.
4. Sistem dapat menghitung total biaya servis.
5. Sistem dapat membuat detail booking.
6. Pelanggan dapat memilih metode pembayaran.
7. Sistem dapat memproses pembayaran.
8. Sistem dapat menyimpan data booking.

### Contoh skenario penggunaan

Seorang pelanggan bernama Andi ingin melakukan servis motor dengan rincian:

| Informasi         | Nilai         |
| ----------------- | ------------- |
| Pelanggan         | Andi          |
| Nomor polisi      | Z 1234 AB     |
| Jenis servis      | Ganti oli     |
| Harga servis      | Rp50.000      |
| Jenis servis      | Servis ringan |
| Harga servis      | Rp100.000     |
| Metode pembayaran | Transfer Bank |

Total biaya yang harus dibayar:

$$
Total = 50.000 + 100.000 = Rp150.000
$$

Sistem kemudian membuat booking dan memproses pembayaran melalui metode yang dipilih.

### Identifikasi Class

Berdasarkan kebutuhan sistem, kita mengidentifikasi beberapa class berikut.

| Class             | Tanggung jawab                                    |
| ----------------- | ------------------------------------------------- |
| Pelanggan         | Menyimpan informasi pelanggan                     |
| Kendaraan         | Menyimpan informasi motor                         |
| LayananServis     | Menyimpan informasi layanan dan harga             |
| DetailBooking     | Menyimpan detail layanan yang dipilih             |
| Booking           | Mengelola data booking dan menghitung total biaya |
| JadwalServis      | Memeriksa ketersediaan jadwal                     |
| Pembayaran        | Mengelola proses pembayaran                       |
| BookingController | Mengendalikan proses booking                      |
| BookingRepository | Menyimpan data booking                            |
| MetodePembayaran  | Abstraksi metode pembayaran                       |
| TransferBank      | Implementasi pembayaran transfer bank             |
| EWallet           | Implementasi pembayaran e-wallet                  |

## Penerapan Sembilan Pola GRASP

Kita akan menerapkan setiap pola GRASP pada kasus tersebut.

### Information Expert

**Permasalahan:**
- Sistem harus menghitung total biaya booking berdasarkan seluruh layanan servis yang dipilih pelanggan.
- Class mana yang seharusnya bertanggung jawab menghitung total biaya?

**Analisis:**
- Class Booking memiliki daftar DetailBooking. Sementara itu, setiap DetailBooking memiliki informasi harga layanan dan jumlah layanan.

Dengan demikian:
- DetailBooking bertanggung jawab menghitung subtotal.
- Booking bertanggung jawab menghitung total dari seluruh DetailBooking.

**Source code:**

```
class DetailBooking {
    private LayananServis layanan;
    private int jumlah;

    public DetailBooking(LayananServis layanan,
                         int jumlah) {
        this.layanan = layanan;
        this.jumlah = jumlah;
    }

    public double hitungSubtotal() {
        return layanan.getHarga() * jumlah;
    }
}
```

```
class Booking {
    private List<DetailBooking> daftarDetail =
        new ArrayList<>();

    public void tambahDetail(DetailBooking detail) {
        daftarDetail.add(detail);
    }

    public double hitungTotal() {
        double total = 0;

        for (DetailBooking detail : daftarDetail) {
            total += detail.hitungSubtotal();
        }

        return total;
    }
}
```

**Mengapa termasuk Information Expert?**
- DetailBooking mengetahui layanan dan jumlahnya sehingga dapat menghitung subtotal.
- Booking mengetahui seluruh detail booking sehingga dapat menghitung total biaya.

> **Pola diterapkan** : Information Expert memberikan tanggung jawab kepada class yang memiliki informasi yang diperlukan.

---
### Creator

**Permasalahan:**
- Ketika pelanggan menambahkan layanan servis ke booking, objek `DetailBooking` harus dibuat.
- Class mana yang sebaiknya membuat objek `DetailBooking`?

**Analisis:**
- Class Booking mengelola dan menyimpan kumpulan DetailBooking. Oleh karena itu, Booking merupakan kandidat yang tepat untuk membuat objek DetailBooking.

**Source code:**

```java
class Booking {

    private List<DetailBooking> daftarDetail =
        new ArrayList<>();

    public void tambahLayanan(LayananServis layanan,
                              int jumlah) {

        DetailBooking detail =
            new DetailBooking(layanan, jumlah);

        daftarDetail.add(detail);
    }
}
```

**Mengapa termasuk Creator?**

`Booking` membuat objek `DetailBooking` karena `Booking` mengelola kumpulan objek tersebut.

> **Pola diterapkan :** Creator menentukan class yang tepat untuk membuat objek baru.

---
### Controller

**Permasalahan:**
- Ketika pelanggan menekan tombol Booking, sistem harus menjalankan beberapa proses:
	1. Memeriksa ketersediaan jadwal.
	2. Membuat objek booking.
	3. Menambahkan layanan servis.
	4. Menghitung biaya.
	5. Memproses pembayaran.
	6. Menyimpan booking.
    
**Analisis:**
- Class `BookingController` bertindak sebagai pengendali permintaan dari pengguna.
- Apakah seluruh proses tersebut harus ditulis di antarmuka pengguna? → Tidak. Kita memerlukan objek yang bertanggung jawab mengoordinasikan proses tersebut.

**Source code:**

```java
class BookingController {

    private JadwalServis jadwalServis;
    private BookingRepository repository;

    public BookingController(
        JadwalServis jadwalServis,
        BookingRepository repository
    ) {
        this.jadwalServis = jadwalServis;
        this.repository = repository;
    }

    public void buatBooking(
        Pelanggan pelanggan,
        Kendaraan kendaraan,
        String tanggal
    ) {
        if (!jadwalServis.tersedia(tanggal)) {
            System.out.println("Jadwal tidak tersedia");
            return;
        }

        Booking booking =
            new Booking(pelanggan, kendaraan, tanggal);

        repository.simpan(booking);

        System.out.println("Booking berhasil dibuat");
    }
}
```

**Mengapa termasuk Controller?**

`**BookingController**` menerima permintaan pembuatan booking dan mengoordinasikan objek lain untuk menyelesaikannya.

> **Pola diterapkan :** Controller memisahkan pengendalian proses sistem dari antarmuka pengguna.

---
### Low Coupling

**Permasalahan:**
- Sistem booking harus mendukung beberapa metode pembayaran, misalnya:
	- Transfer Bank.
	- E-Wallet.
	- Kartu Kredit.

Jika class `BookingController` membuat objek TransferBank secara langsung, maka `BookingController` akan bergantung pada implementasi pembayaran tertentu.

Contoh desain yang kurang baik:

```java
class BookingController {
    void bayar() {
        TransferBank transfer = new TransferBank();
        transfer.prosesTransfer();
    }
}
```

Jika metode pembayaran berubah, `BookingController` harus ikut diubah.

**Solusi:**
- Gunakan interface `MetodePembayaran` agar `BookingController` tidak bergantung pada implementasi tertentu.

```
interface MetodePembayaran {
    void bayar(double jumlah);
}
```

Class pembayaran dapat mengimplementasikan interface tersebut.

```java
class TransferBank implements MetodePembayaran {

    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran melalui Transfer Bank: Rp" + jumlah
        );
    }
}
```

```java
class EWallet implements MetodePembayaran {

    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran melalui E-Wallet: Rp" + jumlah
        );
    }
}
```

**Mengapa termasuk Low Coupling?**

`BookingController` cukup mengetahui interface `MetodePembayaran`, tanpa harus mengetahui detail implementasi setiap metode pembayaran.

> **Pola diterapkan :** Mengurangi ketergantungan langsung antar-class.

---
### High Cohesion

**Permasalahan:**

Bayangkan seluruh fungsi sistem ditempatkan dalam satu class.

```java
class SistemBengkel {

    void tambahPelanggan() {}

    void tambahKendaraan() {}

    void buatBooking() {}

    void hitungBiayaServis() {}

    void prosesPembayaran() {}

    void simpanDatabase() {}

    void cetakLaporan() {}
}
```

Class `SistemBengkel` memiliki terlalu banyak tanggung jawab yang berbeda.

Akibatnya:
- Sulit dipahami.
- Sulit dipelihara.
- Sulit dikembangkan.
- Perubahan satu fungsi dapat memengaruhi fungsi lainnya.

**Solusi:**

Pisahkan tanggung jawab berdasarkan fungsinya.

|Class|Tanggung jawab|
|---|---|
|Pelanggan|Mengelola data pelanggan|
|Kendaraan|Mengelola data kendaraan|
|Booking|Mengelola data booking|
|Pembayaran|Mengelola pembayaran|
|BookingRepository|Menyimpan data booking|
|Laporan|Menghasilkan laporan|

Contoh source code:

```java
class Pelanggan {
    private String nama;
    private String noTelepon;

    public Pelanggan(String nama, String noTelepon) {
        this.nama = nama;
        this.noTelepon = noTelepon;
    }
}
```

```java
class Kendaraan {
    private String nomorPolisi;
    private String merek;

    public Kendaraan(String nomorPolisi, String merek) {
        this.nomorPolisi = nomorPolisi;
        this.merek = merek;
    }
}
```

```java
class Pembayaran {
    private MetodePembayaran metode;

    public Pembayaran(MetodePembayaran metode) {
        this.metode = metode;
    }

    public void proses(double jumlah) {
        metode.bayar(jumlah);
    }
}
```

**Mengapa termasuk High Cohesion?**

Setiap class mempunyai tanggung jawab yang saling berkaitan dan tidak mencampur berbagai fungsi yang berbeda.

> **Pola diterapkan:** Menjaga agar setiap class memiliki fokus tanggung jawab yang jelas.

---
### Polymorphism

**Permasalahan:**
- Sistem booking memiliki beberapa metode pembayaran. Setiap metode mempunyai cara pemrosesan yang berbeda.
- Bagaimana sistem dapat menjalankan metode pembayaran yang berbeda tanpa menggunakan banyak percabangan `if-else`?

**Solusi:**

Gunakan Polymorphism melalui interface `MetodePembayaran`.

```java
interface MetodePembayaran {
    void bayar(double jumlah);
}
```

Implementasi pertama:

```java
class TransferBank implements MetodePembayaran {

    @Override
    public void bayar(double jumlah) {
        System.out.println(
            "Memproses transfer bank sebesar Rp" + jumlah
        );
    }
}
```

Implementasi kedua:

```java
class EWallet implements MetodePembayaran {

    @Override
    public void bayar(double jumlah) {
        System.out.println(
            "Memproses pembayaran E-Wallet sebesar Rp" + jumlah
        );
    }
}
```

Implementasi ketiga:

```java
class KartuKredit implements MetodePembayaran {

    @Override
    public void bayar(double jumlah) {
        System.out.println(
            "Memproses pembayaran kartu kredit sebesar Rp" + jumlah
        );
    }
}
```

Penggunaan:

```java
MetodePembayaran metode;

metode = new TransferBank();
metode.bayar(150000);

metode = new EWallet();
metode.bayar(150000);

metode = new KartuKredit();
metode.bayar(150000);
```

Ketiga objek memiliki operasi yang sama, yaitu `bayar()`, tetapi memberikan perilaku yang berbeda.

**Mengapa termasuk Polymorphism?**

Karena satu interface dapat memiliki berbagai implementasi perilaku berdasarkan objek yang digunakan.

> **Pola diterapkan :** Polymorphism memungkinkan variasi perilaku tanpa mengubah kode yang bergantung pada interface.

---
### Pure Fabrication

**Permasalahan:**
- Setelah booking berhasil dibuat, sistem harus menyimpan data booking ke database.

Apakah tanggung jawab menyimpan data harus diberikan kepada class `Booking`? → Tidak harus. `Booking` merupakan class domain yang sebaiknya berfokus pada informasi dan aturan bisnis booking.

**Solusi:**

Buat class tambahan `BookingRepository` untuk menangani proses penyimpanan dan pengambilan data booking.

```
class BookingRepository {

    public void simpan(Booking booking) {
        System.out.println(
            "Booking berhasil disimpan ke database"
        );
    }

    public void cari(String idBooking) {
        System.out.println(
            "Mencari booking: " + idBooking
        );
    }
}
```

**Mengapa termasuk Pure Fabrication?**

`BookingRepository` bukan objek nyata dalam proses servis motor. Class ini dibuat secara khusus untuk menangani tanggung jawab teknis penyimpanan data.

> **Pola diterapkan:** Membuat class tambahan untuk menjaga agar tanggung jawab class domain tetap terfokus.

---
### Indirection

**Permasalahan:**
- `BookingController` membutuhkan data booking dari penyimpanan. Jika `BookingController` berkomunikasi langsung dengan database, maka controller akan memiliki ketergantungan terhadap teknologi database.

**Solusi:**

Gunakan `BookingRepository` sebagai objek perantara.

Contoh source code:

```java
class BookingController {

    private BookingRepository repository;

    public BookingController(BookingRepository repository) {
        this.repository = repository;
    }

    public void simpanBooking(Booking booking) {
        repository.simpan(booking);
    }
}
```

**Mengapa termasuk Indirection?**

BookingController tidak berkomunikasi langsung dengan database. Komunikasi dilakukan melalui BookingRepository sebagai perantara.

> **Pola diterapkan:** Indirection mengurangi ketergantungan langsung antara dua komponen.

---
### Protected Variations

**Permasalahan:**
- Pada masa mendatang, bengkel mungkin menambahkan metode pembayaran baru seperti QRIS atau virtual account.
- Bagaimana agar perubahan tersebut tidak mengharuskan kita mengubah class `BookingController` atau class `Pembayaran`?

**Solusi:**

Gunakan interface `MetodePembayaran` sebagai abstraksi yang stabil.

```java
interface MetodePembayaran {
    void bayar(double jumlah);
}
```

Jika ingin menambahkan QRIS, kita cukup membuat implementasi baru.

```java
class QRIS implements MetodePembayaran {

    @Override
    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran QRIS sebesar Rp" + jumlah
        );
    }
}
```

Class Pembayaran tetap menggunakan interface yang sama:

```java
class Pembayaran {

    private MetodePembayaran metode;

    public Pembayaran(MetodePembayaran metode) {
        this.metode = metode;
    }

    public void proses(double jumlah) {
        metode.bayar(jumlah);
    }
}
```

Penggunaan:

```java
Pembayaran pembayaran =
    new Pembayaran(new QRIS());

pembayaran.proses(150000);
```

**Mengapa termasuk Protected Variations?**

Variasi implementasi metode pembayaran dilindungi oleh interface `MetodePembayaran`. Penambahan metode baru tidak mengharuskan perubahan pada class Pembayaran.

> **Pola diterapkan:** Melindungi bagian sistem yang berpotensi mengalami perubahan melalui abstraksi.

---
### Ringkasan Penerapan Sembilan GRASP

|No.|Pola GRASP|Implementasi dalam sistem|
|---|---|---|
|1|Information Expert|Booking dan DetailBooking menghitung biaya|
|2|Creator|Booking membuat DetailBooking|
|3|Controller|BookingController mengendalikan proses booking|
|4|Low Coupling|Menggunakan interface MetodePembayaran|
|5|High Cohesion|Memisahkan tanggung jawab setiap class|
|6|Polymorphism|TransferBank, EWallet, KartuKredit|
|7|Pure Fabrication|Membuat BookingRepository|
|8|Indirection|Repository menjadi perantara controller dan database|
|9|Protected Variations|Interface melindungi variasi metode pembayaran|

**Catatan pembelajaran:** Beberapa pola GRASP dapat diterapkan pada struktur yang sama. Contohnya, penggunaan interface `MetodePembayaran` dapat mendukung Low Coupling, Polymorphism, dan Protected Variations sekaligus. Pola-pola tersebut bukan fitur Java yang berdiri sendiri, melainkan prinsip untuk mengevaluasi keputusan desain.

---
## Class Diagram

Berdasarkan penerapan sembilan pola GRASP di atas, berikut rancangan hubungan antar-class.

![](files/08-grasp-1.png)

## Implementasi Source Code Lengkap

Berikut contoh program Java yang menggabungkan class-class utama dalam satu file agar mudah dicoba oleh mahasiswa.

**Spesifikasi:**
- Bahasa: Java
- Nama file: `Main.java`
- Tidak memerlukan database atau library tambahan.
- Data disimpan sementara menggunakan koleksi `ArrayList`.
- Menggunakan interface, encapsulation, composition, dan polymorphism.
    

```java

import java.util.ArrayList;
import java.util.List;

// =====================================
// 1. CLASS PELANGGAN
// =====================================
class Pelanggan {
    private String nama;
    private String noTelepon;

    public Pelanggan(String nama, String noTelepon) {
        this.nama = nama;
        this.noTelepon = noTelepon;
    }

    public String getNama() {
        return nama;
    }
}

// =====================================
// 2. CLASS KENDARAAN
// =====================================
class Kendaraan {
    private String nomorPolisi;
    private String merek;

    public Kendaraan(String nomorPolisi, String merek) {
        this.nomorPolisi = nomorPolisi;
        this.merek = merek;
    }

    public String getNomorPolisi() {
        return nomorPolisi;
    }
}

// =====================================
// 3. CLASS LAYANAN SERVIS
// =====================================
class LayananServis {
    private String nama;
    private double harga;

    public LayananServis(String nama, double harga) {
        this.nama = nama;
        this.harga = harga;
    }

    public double getHarga() {
        return harga;
    }

    public String getNama() {
        return nama;
    }
}

// =====================================
// 4. CLASS DETAIL BOOKING
// =====================================
class DetailBooking {
    private LayananServis layanan;
    private int jumlah;

    public DetailBooking(LayananServis layanan, int jumlah) {
        this.layanan = layanan;
        this.jumlah = jumlah;
    }

    public double hitungSubtotal() {
        return layanan.getHarga() * jumlah;
    }

    public void tampilkanDetail() {
        System.out.println(
            layanan.getNama() + " = Rp" + hitungSubtotal()
        );
    }
}

// =====================================
// 5. CLASS BOOKING
// Information Expert + Creator
// =====================================
class Booking {
    private Pelanggan pelanggan;
    private Kendaraan kendaraan;
    private String tanggal;

    private List<DetailBooking> daftarDetail =
        new ArrayList<>();

    public Booking(
        Pelanggan pelanggan,
        Kendaraan kendaraan,
        String tanggal
    ) {
        this.pelanggan = pelanggan;
        this.kendaraan = kendaraan;
        this.tanggal = tanggal;
    }

    // Creator: membuat DetailBooking
    public void tambahLayanan(
        LayananServis layanan,
        int jumlah
    ) {
        DetailBooking detail =
            new DetailBooking(layanan, jumlah);

        daftarDetail.add(detail);
    }

    // Information Expert: menghitung total
    public double hitungTotal() {
        double total = 0;

        for (DetailBooking detail : daftarDetail) {
            total += detail.hitungSubtotal();
        }

        return total;
    }

    public void tampilkanBooking() {
        System.out.println("\n=== DETAIL BOOKING ===");
        System.out.println("Pelanggan: " + pelanggan.getNama());
        System.out.println(
            "Kendaraan: " + kendaraan.getNomorPolisi()
        );
        System.out.println("Tanggal: " + tanggal);

        for (DetailBooking detail : daftarDetail) {
            detail.tampilkanDetail();
        }

        System.out.println("Total: Rp" + hitungTotal());
    }
}

// =====================================
// 6. CLASS JADWAL SERVIS
// =====================================
class JadwalServis {
    public boolean tersedia(String tanggal) {
        // Simulasi pemeriksaan jadwal
        return true;
    }
}

// =====================================
// 7. INTERFACE METODE PEMBAYARAN
// Polymorphism + Protected Variations
// =====================================
interface MetodePembayaran {
    void bayar(double jumlah);
}

// =====================================
// 8. IMPLEMENTASI TRANSFER BANK
// =====================================
class TransferBank implements MetodePembayaran {
    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran melalui Transfer Bank: Rp" + jumlah
        );
    }
}

// =====================================
// 9. IMPLEMENTASI E-WALLET
// =====================================
class EWallet implements MetodePembayaran {
    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran melalui E-Wallet: Rp" + jumlah
        );
    }
}

// =====================================
// 10. CLASS PEMBAYARAN
// Low Coupling
// =====================================
class Pembayaran {
    private MetodePembayaran metode;

    public Pembayaran(MetodePembayaran metode) {
        this.metode = metode;
    }

    public void proses(double jumlah) {
        metode.bayar(jumlah);
    }
}

// =====================================
// 11. CLASS BOOKING REPOSITORY
// Pure Fabrication
// =====================================
class BookingRepository {
    private List<Booking> daftarBooking =
        new ArrayList<>();

    public void simpan(Booking booking) {
        daftarBooking.add(booking);
        System.out.println("Booking berhasil disimpan.");
    }
}

// =====================================
// 12. CLASS BOOKING CONTROLLER
// Controller + Indirection
// =====================================
class BookingController {
    private JadwalServis jadwalServis;
    private BookingRepository repository;

    public BookingController(
        JadwalServis jadwalServis,
        BookingRepository repository
    ) {
        this.jadwalServis = jadwalServis;
        this.repository = repository;
    }

    public void buatBooking(
        Booking booking,
        Pembayaran pembayaran
    ) {
        if (!jadwalServis.tersedia("2026-12-10")) {
            System.out.println("Jadwal tidak tersedia.");
            return;
        }

        booking.tampilkanBooking();

        pembayaran.proses(booking.hitungTotal());

        repository.simpan(booking);

        System.out.println("Booking berhasil diproses.");
    }
}

// =====================================
// 13. MAIN PROGRAM
// =====================================
public class Main {
    public static void main(String[] args) {

        // Membuat data pelanggan
        Pelanggan pelanggan =
            new Pelanggan("Andi", "08123456789");

        // Membuat data kendaraan
        Kendaraan kendaraan =
            new Kendaraan("Z 1234 AB", "Honda");

        // Membuat data layanan
        LayananServis gantiOli =
            new LayananServis("Ganti Oli", 50000);

        LayananServis servisRingan =
            new LayananServis("Servis Ringan", 100000);

        // Membuat booking
        Booking booking =
            new Booking(
                pelanggan,
                kendaraan,
                "10 Desember 2026"
            );

        // Menambahkan layanan
        booking.tambahLayanan(gantiOli, 1);
        booking.tambahLayanan(servisRingan, 1);

        // Membuat metode pembayaran
        MetodePembayaran metode =
            new TransferBank();

        Pembayaran pembayaran =
            new Pembayaran(metode);

        // Membuat repository dan controller
        BookingRepository repository =
            new BookingRepository();

        JadwalServis jadwal =
            new JadwalServis();

        BookingController controller =
            new BookingController(jadwal, repository);

        // Menjalankan proses booking
        controller.buatBooking(booking, pembayaran);
    }
}
```

### Contoh Output Program

Jika program dijalankan, hasilnya adalah:

```
=== DETAIL BOOKING ===
Pelanggan: Andi
Kendaraan: Z 1234 AB
Tanggal: 10 Desember 2026
Ganti Oli = Rp50000.0
Servis Ringan = Rp100000.0
Total: Rp150000.0

Pembayaran melalui Transfer Bank: Rp150000.0
Booking berhasil disimpan.
Booking berhasil diproses.
```

Program tersebut merupakan simulasi konseptual. Penyimpanan repository masih menggunakan memori, dan pemeriksaan jadwal serta pembayaran belum terhubung ke layanan eksternal.

### Cara Menjalankan Program

Anda dapat mencoba program menggunakan salah satu lingkungan berikut:
- IntelliJ IDEA
- NetBeans
- Visual Studio Code dengan Java Extension Pack
- Online compiler seperti [Programiz Java Compiler](https://www.programiz.com/java-programming/online-compiler/?utm_source=chatgpt.com)

Langkah menjalankan:
1. Buat file bernama `Main.java`.
2. Salin seluruh source code ke dalam file tersebut.
3. Jalankan program.
4. Amati hasil proses booking dan pembayaran.
5. Ubah metode pembayaran dari `TransferBank` menjadi `EWallet`, kemudian jalankan kembali.

Contoh perubahan:

```
MetodePembayaran metode = new EWallet();
```

Anda akan melihat bahwa metode pembayaran dapat berubah tanpa harus mengubah class BookingController maupun class Pembayaran.

## Pertanyaan Diskusi

Untuk menguji pemahaman mahasiswa, berikan beberapa pertanyaan berikut:
1. Mengapa proses menghitung total biaya ditempatkan pada class Booking?
2. Mengapa Booking bertanggung jawab membuat objek DetailBooking?
3. Apa keuntungan menggunakan BookingController?
4. Apa yang terjadi jika class BookingController langsung membuat objek TransferBank?
5. Mengapa BookingRepository termasuk Pure Fabrication?
6. Apa perbedaan penerapan Low Coupling dan Protected Variations pada program tersebut?
7. Jika bengkel ingin menambahkan metode pembayaran QRIS, class apa yang harus dibuat atau diubah?
8. Jika sistem ingin menggunakan database MySQL, bagian mana yang perlu dikembangkan?

---
---
# 🎓 Diskusi & Tugas

1. Dalam sistem perpustakaan, class mana yang sebaiknya menghitung denda keterlambatan: `Member`, `Book`, atau `Loan`? Jelaskan dengan prinsip _Information Expert_.
2. Sebuah aplikasi memiliki class `ReportManager` yang membuat laporan, mengirim email, menyimpan data, dan mengatur login. Prinsip GRASP apa yang dilanggar?
3. Rancang interface untuk tiga jenis notifikasi: email, SMS, dan push notification. Pola GRASP apa yang paling relevan?
4. Dalam sistem e-commerce, apakah `Order` sebaiknya langsung berkomunikasi dengan database? Jelaskan menggunakan konsep _Low Coupling_, _Pure Fabrication_, dan _Indirection_.

---
## Studi kasus

Pelajari perbandingan suatu sistem yang dibuat dengan mengimplementasikan GRASP dengan yang tidak.

1. [Sistem Booking Servis Motor menggunakan PHP Laravel (implementasi GRASP)](08-grasp-studi-kasus-1.md)
2. [Sistem Booking Servis Motor menggunakan PHP Laravel (tanpa GRASP)](08-grasp-studi-kasus-2-tanpa.md)

---
---

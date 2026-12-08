# Prinsip SOLID dalam Object-Oriented Programming (OOP)

![](files/09-solid-1.png)

## 1. Pendahuluan

### 1.1 Apa itu SOLID?

**SOLID** merupakan sekumpulan lima prinsip desain dalam pemrograman berorientasi objek (_Object-Oriented Programming_ atau OOP) yang bertujuan menghasilkan perangkat lunak dengan struktur kode yang baik, mudah dipelihara, mudah dikembangkan, dan mudah diuji.

SOLID diperkenalkan dan dipopulerkan oleh **Robert C. Martin (Uncle Bob)**. Kelima prinsip ini membantu programmer merancang kelas dan hubungan antarkelas agar tidak menghasilkan kode yang terlalu kompleks, saling bergantung secara berlebihan, atau sulit dimodifikasi.

SOLID merupakan akronim dari lima prinsip berikut:

|Huruf|Prinsip|Fokus Utama|
|---|---|---|
|S|Single Responsibility Principle|Satu tanggung jawab|
|O|Open/Closed Principle|Terbuka untuk ekstensi, tertutup untuk modifikasi|
|L|Liskov Substitution Principle|Substitusi objek turunan|
|I|Interface Segregation Principle|Antarmuka yang spesifik|
|D|Dependency Inversion Principle|Pembalikan dependensi|

---
### 1.2 Mengapa SOLID Penting?

Dalam pengembangan perangkat lunak, sering ditemukan permasalahan seperti:
1. Satu kelas memiliki terlalu banyak tanggung jawab.
2. Perubahan pada satu bagian program menyebabkan banyak bagian lain harus diubah.
3. Kelas turunan tidak dapat menggantikan kelas induknya dengan baik.
4. Sebuah kelas dipaksa mengimplementasikan metode yang sebenarnya tidak dibutuhkan.
5. Kelas-kelas terlalu bergantung pada implementasi konkret sehingga sulit diuji dan dikembangkan.

Prinsip SOLID membantu mengatasi permasalahan tersebut.

---
### **1.3 Tujuan Penerapan SOLID**

Penerapan prinsip SOLID bertujuan untuk:
- **Maintainability:** Memudahkan pemeliharaan kode program.
- **Extensibility:** Memudahkan penambahan fitur baru.
- **Reusability:** Meningkatkan penggunaan kembali kode.
- **Testability:** Memudahkan pengujian setiap komponen.
- **Flexibility:** Membuat sistem lebih fleksibel terhadap perubahan kebutuhan.
- **Low Coupling:** Mengurangi ketergantungan antarkelas.
- **High Cohesion:** Memastikan setiap kelas memiliki tanggung jawab yang jelas dan saling berkaitan.

---
---
# **2. Single Responsibility Principle (SRP)**

## **2.1 Pengertian**

**Single Responsibility Principle (SRP)** menyatakan bahwa:

> A class should have only one reason to change.

Artinya, sebuah kelas sebaiknya hanya memiliki satu alasan untuk mengalami perubahan.

Prinsip ini menekankan bahwa setiap kelas harus memiliki satu tanggung jawab utama yang jelas.

Perlu diperhatikan bahwa satu tanggung jawab tidak selalu berarti hanya memiliki satu metode. Sebuah kelas boleh memiliki banyak metode selama metode-metode tersebut mendukung satu tanggung jawab yang sama.

---
## **2.2 Permasalahan Tanpa SRP**

Misalnya, terdapat sebuah sistem pengelolaan mahasiswa. Kita membuat kelas `Mahasiswa` yang bertanggung jawab untuk:
- Menyimpan data mahasiswa.
- Menyimpan data nilai mahasiswa.
- Menyimpan data mahasiswa ke database.
- Mencetak laporan mahasiswa.

Contoh implementasi yang kurang tepat:

```java

public class Mahasiswa {
    private String nama;
    private String nim;
    private double nilai;

    public void simpanKeDatabase() {
        // Menyimpan data mahasiswa
    }

    public void cetakLaporan() {
        // Mencetak laporan mahasiswa
    }

    public void hitungNilaiAkhir() {
        // Menghitung nilai akhir
    }
}
```

**Apa permasalahannya?**

Kelas `Mahasiswa` memiliki beberapa tanggung jawab yang berbeda:
1. Mengelola data mahasiswa.
2. Mengelola penyimpanan database.
3. Mengelola pencetakan laporan.
4. Mengelola perhitungan nilai.

Jika terjadi perubahan pada format laporan, kelas `Mahasiswa` harus diubah. Jika terjadi perubahan teknologi database, kelas yang sama juga harus diubah.

Akibatnya, kelas menjadi terlalu banyak memiliki alasan untuk berubah.

---
## 2.3 Penerapan SRP

Solusinya adalah memisahkan tanggung jawab ke dalam beberapa kelas.

![](files/09-solid-6.png)

Contoh implementasi:

**1. Kelas Mahasiswa**

Bertanggung jawab mengelola data mahasiswa.

```java

public class Mahasiswa {
    private String nama;
    private String nim;
    private double nilai;

    public Mahasiswa(String nama, String nim, double nilai) {
        this.nama = nama;
        this.nim = nim;
        this.nilai = nilai;
    }

    public double getNilai() {
        return nilai;
    }

    public String getNama() {
        return nama;
    }

    public String getNim() {
        return nim;
    }
}
```

**2. Kelas MahasiswaRepository**

Bertanggung jawab menyimpan data mahasiswa.

```java

public class MahasiswaRepository {

    public void simpan(Mahasiswa mahasiswa) {
        // Logika penyimpanan ke database
        System.out.println("Data mahasiswa disimpan");
    }
}
```

**3. Kelas LaporanMahasiswa**

Bertanggung jawab membuat laporan mahasiswa.

```java

public class LaporanMahasiswa {

    public void cetak(Mahasiswa mahasiswa) {
        System.out.println("Laporan Mahasiswa");
        System.out.println("Nama: " + mahasiswa.getNama());
        System.out.println("NIM: " + mahasiswa.getNim());
        System.out.println("Nilai: " + mahasiswa.getNilai());
    }
}
```

Dengan pemisahan tersebut, setiap kelas mempunyai tanggung jawab yang lebih spesifik.

---
## 2.4 Manfaat SRP

- Kode lebih mudah dipahami.
- Perubahan pada satu tanggung jawab tidak mengganggu tanggung jawab lainnya.
- Kelas lebih mudah diuji.
- Kode lebih mudah dikembangkan.
- Mengurangi kompleksitas kelas.
    
---
## 2.5 Contoh Penerapan dalam Dunia Nyata

Pada sistem perpustakaan:

| Kelas               | Tanggung Jawab                 |
| ------------------- | ------------------------------ |
| Buku                | Mengelola informasi buku       |
| Peminjaman          | Mengelola transaksi peminjaman |
| PembayaranDenda     | Menghitung dan mengelola denda |
| LaporanPerpustakaan | Membuat laporan perpustakaan   |
| Notifikasi          | Mengirim pemberitahuan         |

Masing-masing kelas memiliki tanggung jawab yang berbeda.

---
---
# 3. Open/Closed Principle (OCP)

## 3.1 Pengertian

**Open/Closed Principle (OCP)** menyatakan bahwa:

> Software entities should be open for extension, but closed for modification.

Artinya, komponen perangkat lunak (kelas, modul, atau fungsi) harus:
- **Open for Extension:** Terbuka untuk penambahan atau pengembangan fungsionalitas baru.
- **Closed for Modification:** Tidak perlu mengubah kode yang sudah ada ketika menambahkan fungsionalitas baru.

Prinsip ini bertujuan agar sistem dapat dikembangkan tanpa harus terus-menerus mengubah kode yang sudah stabil.

---
## 3.2 Permasalahan Tanpa OCP

Misalnya, kita membuat sistem pembayaran yang mendukung beberapa metode pembayaran.

```java

public class Pembayaran {

    public void prosesPembayaran(
        String metode, double jumlah) {

        if (metode.equals("CASH")) {
            System.out.println("Pembayaran tunai: " + jumlah);
        }
        else if (metode.equals("TRANSFER")) {
            System.out.println("Pembayaran transfer: " + jumlah);
        }
        else if (metode.equals("EWALLET")) {
            System.out.println("Pembayaran e-wallet: " + jumlah);
        }
    }
}
```

**Apa permasalahannya?**

Ketika ingin menambahkan metode pembayaran baru, misalnya kartu kredit, programmer harus mengubah kelas `Pembayaran` dengan menambahkan kondisi baru.

Jika metode pembayaran semakin banyak, kode akan semakin panjang dan kompleks.

---
## 3.3 Penerapan OCP

Solusinya adalah menggunakan abstraksi, misalnya interface.

![](files/09-slid-7.png)


**1. Membuat interface Pembayaran**

```java

public interface MetodePembayaran {
    void bayar(double jumlah);
}
```

**2. Membuat implementasi pembayaran tunai**

```java

public class PembayaranTunai
        implements MetodePembayaran {

    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran tunai: " + jumlah
        );
    }
}
```

**3. Membuat implementasi pembayaran transfer**

```java

public class PembayaranTransfer
        implements MetodePembayaran {

    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran transfer: " + jumlah
        );
    }
}
```

**4. Membuat implementasi pembayaran e-wallet**

```java

public class PembayaranEWallet
        implements MetodePembayaran {

    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran e-wallet: " + jumlah
        );
    }
}
```

**5. Membuat kelas proses pembayaran**

```java

public class ProsesPembayaran {

    public void proses(
        MetodePembayaran metode,
        double jumlah) {

        metode.bayar(jumlah);
    }
}
```

**6. Contoh penggunaan**

```java

public class Main {
    public static void main(String[] args) {

        ProsesPembayaran proses =
            new ProsesPembayaran();

        MetodePembayaran metode =
            new PembayaranTunai();

        proses.proses(metode, 100000);

        metode = new PembayaranTransfer();
        proses.proses(metode, 200000);

        metode = new PembayaranEWallet();
        proses.proses(metode, 150000);
    }
}
```

**Bagaimana jika ingin menambahkan pembayaran kartu kredit?**

Kita cukup membuat kelas baru:

```java

public class PembayaranKartuKredit
        implements MetodePembayaran {

    public void bayar(double jumlah) {
        System.out.println(
            "Pembayaran kartu kredit: " + jumlah
        );
    }
}
```

Kita tidak perlu mengubah kelas `ProsesPembayaran`.

Inilah penerapan Open/Closed Principle.

---
## 3.4 Manfaat OCP

- Penambahan fitur lebih mudah.
- Mengurangi risiko kerusakan kode yang sudah berjalan.
- Meminimalkan perubahan pada kelas yang sudah stabil.
- Meningkatkan fleksibilitas sistem.
- Mendukung pengembangan sistem dalam jangka panjang.

---
## 3.5 Contoh Penerapan dalam Dunia Nyata

Pada sistem pengiriman barang, terdapat beberapa jenis layanan:
- Pengiriman reguler.
- Pengiriman ekspres.
- Pengiriman same-day.
- Pengiriman internasional.

Dengan OCP, kita dapat menambahkan jenis layanan baru tanpa harus mengubah logika utama proses pengiriman.

---
---
# 4. Liskov Substitution Principle (LSP)

## 4.1 Pengertian

**Liskov Substitution Principle (LSP)** diperkenalkan oleh Barbara Liskov pada tahun 1987.

Prinsip ini menyatakan bahwa:

> Objects of a superclass should be replaceable with objects of its subclasses without affecting the correctness of the program.

Artinya, objek dari kelas induk harus dapat digantikan dengan objek dari kelas turunannya tanpa menyebabkan perubahan perilaku yang tidak diharapkan atau merusak kebenaran program.

Prinsip ini berkaitan erat dengan konsep inheritance (pewarisan) dalam OOP.

---
## 4.2 Permasalahan Tanpa LSP

Misalnya, kita memiliki kelas induk `Burung` dan kelas turunan `Elang` serta `Penguin`.

Secara umum, burung memiliki kemampuan bergerak dan sebagian besar burung dapat terbang. Namun, penguin tidak dapat terbang.

Contoh implementasi yang kurang tepat:

```java

public class Burung {

    public void terbang() {
        System.out.println("Burung terbang");
    }
}

public class Elang extends Burung {
    // Elang dapat terbang
}

public class Penguin extends Burung {

    @Override
    public void terbang() {
        throw new UnsupportedOperationException(
            "Penguin tidak dapat terbang"
        );
    }
}
```

**Apa permasalahannya?**

Kelas `Penguin` merupakan turunan dari `Burung`, tetapi tidak dapat memenuhi perilaku yang disediakan kelas induknya.

Perhatikan contoh berikut:

```java

public class Main {

    public static void main(String[] args) {

        Burung burung = new Penguin();

        burung.terbang();
    }
}
```

Program akan menghasilkan exception karena objek `Penguin` tidak dapat melakukan operasi `terbang()`.

Artinya, objek turunan tidak dapat menggantikan objek induknya dengan benar.

---
## 4.3 Penerapan LSP

Solusinya adalah merancang hierarki kelas yang sesuai dengan perilaku objek.

![](files/09-solid-2.png)

**1. Membuat kelas induk Burung**

```java

public abstract class Burung {

    public abstract void bergerak();
}
```

**2. Membuat interface Terbang**

```java

public interface Terbang {
    void terbang();
}
```

**3. Membuat kelas Elang**

```java

public class Elang extends Burung
        implements Terbang {

    public void bergerak() {
        System.out.println("Elang bergerak");
    }

    public void terbang() {
        System.out.println("Elang terbang");
    }
}
```

**4. Membuat kelas Penguin**

```java

public class Penguin extends Burung {

    public void bergerak() {
        System.out.println("Penguin berjalan");
    }
}
```

**5. Contoh penggunaan**

```java

public class Main {

    public static void main(String[] args) {

        Burung elang = new Elang();
        Burung penguin = new Penguin();

        elang.bergerak();
        penguin.bergerak();

        Terbang burungTerbang = new Elang();
        burungTerbang.terbang();
    }
}
```

Dengan desain ini:
- Elang merupakan burung yang dapat terbang.
- Penguin merupakan burung yang tidak dapat terbang.
- Keduanya tetap dapat digunakan sebagai objek `Burung`.
- Hanya objek yang mengimplementasikan `Terbang` yang dapat melakukan operasi terbang.

---
## **4.4 Manfaat LSP**

- Menghindari kesalahan dalam penggunaan inheritance.
- Menjaga konsistensi perilaku objek.
- Membuat hierarki kelas lebih tepat.
- Meningkatkan keandalan sistem.
- Mempermudah penggunaan polymorphism.

---

## 4.5 Contoh Penerapan dalam Dunia Nyata

Pada sistem perbankan:

Misalnya, terdapat kelas induk `RekeningBank`.

Turunannya:
- `RekeningTabungan`
- `RekeningGiro`
- `RekeningDeposito`

Semua jenis rekening harus memenuhi kontrak perilaku yang ditentukan oleh kelas induk. Jika kelas induk menyediakan operasi yang tidak relevan bagi salah satu turunannya, desain perlu ditinjau kembali.

---
---
# 5. Interface Segregation Principle (ISP)


## 5.1 Pengertian

**Interface Segregation Principle (ISP)** menyatakan bahwa:

> Clients should not be forced to depend upon interfaces that they do not use.

Artinya, sebuah kelas tidak boleh dipaksa untuk mengimplementasikan metode-metode yang sebenarnya tidak dibutuhkan oleh kelas tersebut.

Prinsip ini menyarankan agar interface yang besar dan memiliki banyak fungsi dipecah menjadi beberapa interface yang lebih kecil dan spesifik.

---
## 5.2 Permasalahan Tanpa ISP

Misalnya, kita membuat sistem perangkat multifungsi yang memiliki kemampuan:
- Mencetak dokumen.
- Memindai dokumen.
- Mengirim faks.

Kita membuat satu interface besar:

```java

public interface MesinMultifungsi {

    void cetak();

    void scan();

    void fax();
}
```

Kemudian kita memiliki printer sederhana yang hanya dapat mencetak dokumen.

```java

public class PrinterSederhana
        implements MesinMultifungsi {

    public void cetak() {
        System.out.println("Mencetak dokumen");
    }

    public void scan() {
        // Tidak digunakan
        throw new UnsupportedOperationException();
    }

    public void fax() {
        // Tidak digunakan
        throw new UnsupportedOperationException();
    }
}
```

**Apa permasalahannya?**

Printer sederhana dipaksa mengimplementasikan metode `scan()` dan `fax()`, padahal perangkat tersebut tidak memiliki kemampuan tersebut.

Akibatnya, terdapat metode yang tidak relevan atau bahkan hanya berisi exception.

---
## 5.3 Penerapan ISP

Solusinya adalah memecah interface besar menjadi beberapa interface yang lebih spesifik.

![](files/09-solid-3.png)

**1. Interface Printer**

```java

public interface Printer {
    void cetak();
}
```

**2. Interface Scanner**

```java

public interface Scanner {
    void scan();
}
```

**3. Interface Fax**

```java

public interface Fax {
    void fax();
}
```

**4. Printer sederhana**

```java

public class PrinterSederhana
        implements Printer {

    public void cetak() {
        System.out.println("Mencetak dokumen");
    }
}
```

**5. Printer multifungsi**

```java

public class PrinterMultifungsi
        implements Printer, Scanner, Fax {

    public void cetak() {
        System.out.println("Mencetak dokumen");
    }

    public void scan() {
        System.out.println("Memindai dokumen");
    }

    public void fax() {
        System.out.println("Mengirim fax");
    }
}
```

Dengan desain tersebut:
- Printer sederhana hanya mengimplementasikan `Printer`.
- Scanner hanya perlu mengimplementasikan `Scanner`.
- Printer multifungsi dapat mengimplementasikan ketiga interface.

Setiap kelas hanya bergantung pada interface yang dibutuhkan.

---
## 5.4 Manfaat ISP

- Menghindari interface yang terlalu besar.
- Mengurangi ketergantungan yang tidak diperlukan.
- Mempermudah implementasi kelas.
- Meningkatkan fleksibilitas desain.
- Memudahkan pemeliharaan dan pengembangan.

---
## 5.5 Contoh Penerapan dalam Dunia Nyata

Pada sistem akademik, kita dapat membuat interface:

| Interface           | Tanggung Jawab            |
| ------------------- | ------------------------- |
| PengelolaNilai      | Mengelola nilai mahasiswa |
| PengelolaPresensi   | Mengelola kehadiran       |
| PengelolaJadwal     | Mengelola jadwal kuliah   |
| PengelolaPembayaran | Mengelola pembayaran      |

Kelas yang hanya bertugas mengelola presensi tidak perlu mengimplementasikan fungsi pengelolaan pembayaran.

---
---
# 6. Dependency Inversion Principle (DIP)

## 6.1 Pengertian

**Dependency Inversion Principle (DIP)** menyatakan bahwa:

> High-level modules should not depend on low-level modules. Both should depend on abstractions.

Artinya:

1. Modul tingkat tinggi (_high-level module_) tidak boleh bergantung langsung pada modul tingkat rendah (_low-level module_).
    
2. Keduanya harus bergantung pada abstraksi.
    
3. Abstraksi tidak boleh bergantung pada detail implementasi.
    
4. Detail implementasi harus bergantung pada abstraksi.
    

Prinsip ini bertujuan mengurangi ketergantungan langsung antara komponen-komponen dalam sistem.

---
### Memahami High-Level dan Low-Level Module

- **High-Level Module:** Komponen yang menjalankan logika bisnis utama aplikasi.
    
- **Low-Level Module:** Komponen yang menangani detail teknis seperti database, file, API, atau layanan eksternal.
    
- **Abstraction:** Kontrak yang menghubungkan keduanya, misalnya interface atau abstract class.
    

---
## 6.2 Permasalahan Tanpa DIP

Misalnya, kita membuat sistem notifikasi yang menggunakan email.

```java

public class EmailService {

    public void kirimEmail(String pesan) {
        System.out.println(
            "Mengirim email: " + pesan
        );
    }
}

public class Notifikasi {

    private EmailService emailService =
        new EmailService();

    public void kirim(String pesan) {
        emailService.kirimEmail(pesan);
    }
}
```

**Apa permasalahannya?**

Kelas `Notifikasi` bergantung langsung pada kelas konkret `EmailService`.

Jika sistem ingin menambahkan pengiriman notifikasi melalui SMS atau WhatsApp, kelas `Notifikasi` perlu dimodifikasi.

Kondisi ini menyebabkan ketergantungan yang tinggi (_tight coupling_).

---
## 6.3 Penerapan DIP

Solusinya adalah menggunakan interface sebagai abstraksi.

![](files/09-solid-4.png)

**1. Membuat interface NotifikasiService**

```java

public interface NotifikasiService {

    void kirim(String pesan);
}
```

**2. Membuat implementasi Email**

```java

public class EmailService
        implements NotifikasiService {

    public void kirim(String pesan) {
        System.out.println(
            "Mengirim email: " + pesan
        );
    }
}
```

**3. Membuat implementasi SMS**

```java

public class SMSService
        implements NotifikasiService {

    public void kirim(String pesan) {
        System.out.println(
            "Mengirim SMS: " + pesan
        );
    }
}
```

**4. Membuat kelas Notifikasi**

```java

public class Notifikasi {

    private NotifikasiService service;

    public Notifikasi(NotifikasiService service) {
        this.service = service;
    }

    public void kirim(String pesan) {
        service.kirim(pesan);
    }
}
```

**5. Contoh penggunaan**

```java

public class Main {

    public static void main(String[] args) {

        NotifikasiService email =
            new EmailService();

        Notifikasi notifikasiEmail =
            new Notifikasi(email);

        notifikasiEmail.kirim(
            "Selamat datang"
        );

        NotifikasiService sms =
            new SMSService();

        Notifikasi notifikasiSMS =
            new Notifikasi(sms);

        notifikasiSMS.kirim(
            "Kode verifikasi Anda: 123456"
        );
    }
}
```

Perhatikan bagian berikut:

```java
public Notifikasi(NotifikasiService service)
```

Kelas `Notifikasi` tidak lagi bergantung pada implementasi konkret `EmailService` atau `SMSService`, tetapi bergantung pada abstraksi `NotifikasiService`.

Objek layanan notifikasi diberikan dari luar melalui constructor. Teknik ini disebut **Dependency Injection (DI)**.

---
## **6.4 Manfaat DIP**

- Mengurangi tight coupling.
- Memudahkan penggantian implementasi.
- Mempermudah pengujian menggunakan mock object.
- Meningkatkan fleksibilitas sistem.
- Mempermudah integrasi dengan layanan eksternal.

---
## 6.5 Contoh Penerapan dalam Dunia Nyata

Pada sistem akademik:

Kelas `PembayaranMahasiswa` tidak seharusnya bergantung langsung pada penyedia pembayaran tertentu.

Sebaiknya, kelas tersebut bergantung pada abstraksi `PaymentGateway`.

Implementasinya dapat berupa:
- PaymentGatewayBank.
- PaymentGatewayEWallet.
- PaymentGatewayVirtualAccount.

Dengan demikian, penyedia layanan pembayaran dapat diganti tanpa harus mengubah logika utama pembayaran mahasiswa.

---
# 7. Perbandingan Kelima Prinsip SOLID

Setelah memahami setiap prinsip, berikut rangkuman perbedaannya.

|Prinsip|Fokus Permasalahan|Solusi|
|---|---|---|
|SRP|Kelas memiliki terlalu banyak tanggung jawab|Pisahkan tanggung jawab ke kelas berbeda|
|OCP|Penambahan fitur mengharuskan modifikasi kode lama|Gunakan abstraksi dan polymorphism|
|LSP|Kelas turunan tidak dapat menggantikan kelas induk dengan benar|Pastikan subclass memenuhi kontrak superclass|
|ISP|Interface terlalu besar dan memaksa implementasi metode yang tidak diperlukan|Pecah interface menjadi lebih kecil|
|DIP|Modul tingkat tinggi bergantung langsung pada kelas konkret|Gunakan abstraksi sebagai penghubung|

---
## 7.1 Hubungan SOLID dengan Konsep OOP

Prinsip SOLID tidak berdiri sendiri. Implementasinya banyak memanfaatkan konsep dasar OOP.

|Konsep OOP|Prinsip SOLID Terkait|
|---|---|
|Encapsulation|SRP|
|Abstraction|OCP, DIP|
|Inheritance|LSP|
|Polymorphism|OCP, LSP|
|Interface|ISP, DIP|

Hubungan tersebut menunjukkan bahwa SOLID merupakan panduan untuk menerapkan konsep OOP dalam desain perangkat lunak yang lebih baik.

---
---
# 8. Studi Kasus Terintegrasi: Sistem Akademik

Untuk memahami penerapan SOLID secara menyeluruh, mari kita gunakan studi kasus sistem akademik perguruan tinggi.

## 8.1 Deskripsi Kasus

Sebuah perguruan tinggi ingin mengembangkan sistem akademik dengan fitur:
1. Pengelolaan data mahasiswa.
2. Pengelolaan nilai mahasiswa.
3. Penyimpanan data ke database.
4. Pembuatan laporan akademik.
5. Pengiriman notifikasi kepada mahasiswa.

Sistem juga direncanakan dapat dikembangkan dengan fitur baru seperti:
- Pengiriman notifikasi melalui email atau SMS.
- Penyimpanan data menggunakan berbagai jenis database.
- Penambahan jenis laporan akademik baru.

---
## 8.2 Rancangan Penerapan SOLID

![](files/09-solid-5.png)

Berikut pembagian tanggung jawab kelas:

|Kelas / Interface|Tanggung Jawab|
|---|---|
|Mahasiswa|Mengelola data mahasiswa|
|NilaiMahasiswa|Mengelola informasi nilai|
|MahasiswaRepository|Menyimpan dan mengambil data mahasiswa|
|LaporanAkademik|Menghasilkan laporan akademik|
|NotifikasiService|Abstraksi layanan notifikasi|
|EmailService|Mengirim notifikasi email|
|SMSService|Mengirim notifikasi SMS|

---
## 8.3 Analisis Penerapan Setiap Prinsip

**SRP:** Kelas Mahasiswa hanya mengelola data mahasiswa. Proses penyimpanan, laporan, dan notifikasi dipisahkan.

**OCP:** Penambahan layanan notifikasi baru dapat dilakukan dengan membuat implementasi baru tanpa mengubah kelas yang menggunakan layanan notifikasi.

**LSP:** Setiap implementasi layanan yang mengikuti kontrak interface harus dapat digunakan sesuai perilaku yang dijanjikan.

**ISP:** Interface dibuat sesuai kebutuhan fungsional, sehingga kelas tidak perlu mengimplementasikan operasi yang tidak relevan.

**DIP:** Kelas yang menjalankan proses akademik bergantung pada interface repository dan notifikasi, bukan pada implementasi database atau layanan notifikasi tertentu.

---
---
# 9. Kesalahan Umum dalam Penerapan SOLID

Meskipun SOLID memberikan banyak manfaat, penerapannya juga perlu memperhatikan konteks dan kompleksitas sistem.

Berikut beberapa kesalahan yang sering dilakukan programmer:

| Kesalahan                   | Penjelasan                                                                 |
| --------------------------- | -------------------------------------------------------------------------- |
| Terlalu banyak kelas        | Setiap metode dibuatkan kelas sendiri tanpa alasan yang kuat               |
| Interface berlebihan        | Membuat interface untuk setiap kelas meskipun tidak dibutuhkan             |
| Inheritance yang dipaksakan | Menggunakan inheritance hanya untuk menggunakan kembali kode               |
| Abstraksi berlebihan        | Membuat desain terlalu kompleks untuk kebutuhan sederhana                  |
| Salah memahami SRP          | Menganggap satu kelas hanya boleh memiliki satu metode                     |
| Salah memahami OCP          | Menganggap semua perubahan harus selalu dilakukan tanpa mengubah kode lama |

**Catatan penting:** SOLID bukan aturan mutlak yang harus diterapkan secara mekanis. Prinsip ini merupakan pedoman desain untuk membantu menentukan struktur perangkat lunak yang tepat sesuai kebutuhan.

---
# 10. Kesimpulan

SOLID merupakan lima prinsip penting dalam desain perangkat lunak berbasis OOP.

Kelima prinsip tersebut saling melengkapi:
1. **SRP:** Setiap kelas memiliki satu tanggung jawab utama.
2. **OCP:** Sistem dapat dikembangkan tanpa harus terus mengubah kode yang sudah ada.
3. **LSP:** Objek turunan harus dapat menggantikan objek induknya dengan benar.
4. **ISP:** Kelas tidak boleh dipaksa bergantung pada metode yang tidak dibutuhkan.
5. **DIP:** Modul tingkat tinggi dan rendah harus bergantung pada abstraksi.

Dengan menerapkan SOLID secara tepat, programmer dapat menghasilkan perangkat lunak yang lebih modular, fleksibel, mudah diuji, dan mudah dipelihara.

---
---
# 11. Perbandingan Prinsip GRASP dan SOLID

GRASP dan SOLID sama-sama digunakan untuk menghasilkan desain perangkat lunak berorientasi objek yang baik. Namun, keduanya memiliki fokus penerapan yang berbeda.

## 1. Perbandingan Utama

| Aspek            | GRASP                                                              | SOLID                                                                    |
| ---------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------ |
| Fokus utama      | Pembagian tanggung jawab kepada class dan objek                    | Kualitas desain class dan hubungan antar-class                           |
| Tujuan           | Menentukan class yang tepat untuk menjalankan suatu tanggung jawab | Menghasilkan struktur kode yang fleksibel, modular, dan mudah dipelihara |
| Pertanyaan utama | Siapa yang seharusnya bertanggung jawab melakukan pekerjaan ini?   | Bagaimana class sebaiknya dirancang agar mudah dikembangkan?             |
| Ruang lingkup    | Distribusi tanggung jawab dan interaksi antar-objek                | Struktur class, abstraksi, pewarisan, dan dependensi                     |
| Jumlah prinsip   | 9 prinsip                                                          | 5 prinsip                                                                |
| Hasil penerapan  | Pembagian tanggung jawab yang tepat dan seimbang                   | Kode yang mudah dikembangkan, diuji, dan dipelihara                      |

---
## 2. Hubungan antara Prinsip GRASP dan SOLID

Beberapa prinsip GRASP memiliki keterkaitan dengan prinsip SOLID.

|GRASP|SOLID|Keterkaitan|
|---|---|---|
|Information Expert|SRP|Mendorong pemberian tanggung jawab berdasarkan informasi yang dimiliki class.|
|Creator|SRP|Membantu menentukan tanggung jawab pembuatan objek.|
|Controller|SRP|Memisahkan penanganan permintaan sistem dari tanggung jawab lainnya.|
|Low Coupling|DIP|Mengurangi ketergantungan antar-class.|
|High Cohesion|SRP|Mendorong class memiliki tanggung jawab yang terfokus.|
|Polymorphism|OCP dan LSP|Memungkinkan variasi perilaku dan penggunaan objek pengganti.|
|Pure Fabrication|SRP dan DIP|Membantu memisahkan tanggung jawab dan mengelola dependensi.|
|Indirection|DIP|Mengurangi ketergantungan langsung melalui perantara.|
|Protected Variations|OCP dan DIP|Melindungi sistem dari dampak perubahan melalui abstraksi.|

_Catatan: Keterkaitan tersebut bersifat konseptual, bukan kesamaan atau hubungan satu banding satu._

---
## 3. Contoh Perbedaan Penerapan

Pada sistem booking servis motor:

| Permasalahan                       | Pendekatan GRASP                                                                                    | Pendekatan SOLID                                                                                                       |
| ---------------------------------- | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Menghitung biaya booking           | Menentukan class Booking sebagai Information Expert karena memiliki informasi layanan yang dipilih. | Menerapkan SRP agar perhitungan biaya memiliki tanggung jawab yang jelas.                                              |
| Memproses pembayaran               | Menentukan class yang bertanggung jawab menangani proses pembayaran.                                | Menerapkan DIP agar BookingService bergantung pada interface PaymentProcessor, bukan implementasi pembayaran tertentu. |
| Mengirim notifikasi                | Menggunakan Pure Fabrication dengan membuat NotificationService.                                    | Menerapkan SRP agar pengiriman notifikasi terpisah dari pengelolaan booking.                                           |
| Menambahkan metode pembayaran baru | Menggunakan Polymorphism untuk menyediakan variasi perilaku pembayaran.                             | Menerapkan OCP agar metode pembayaran baru dapat ditambahkan tanpa mengubah kode utama.                                |

---
## 4. Kesimpulan Perbandingan

Prinsip SOLID menjawab pertanyaan tentang "Siapa yang melakukan?"
- Berfokus pada penentuan dan pembagian tanggung jawab setiap class.

Prinsip GRASP menjawab pertanyaan tentang "Bagaimana merancangnya?"
- Berfokus pada kualitas struktur class agar mudah dikembangkan dan dipelihara.

**Keduanya saling melengkapi.** GRASP membantu menentukan pembagian tanggung jawab objek, sedangkan SOLID membantu memastikan desain class dan hubungan antar-class memiliki kualitas yang baik.

---
---
# 🎓Diskusi & Tugas

Berikut beberapa pertanyaan untuk mengukur pemahaman mahasiswa.

## A. Pertanyaan Pemahaman

1. Apa yang dimaksud dengan prinsip SOLID?
2. Mengapa sebuah kelas sebaiknya hanya memiliki satu tanggung jawab utama?
3. Apa perbedaan antara Open for Extension dan Closed for Modification?
4. Mengapa inheritance yang tidak tepat dapat melanggar Liskov Substitution Principle?
5. Apa perbedaan antara Interface Segregation Principle dan Dependency Inversion Principle?
6. Mengapa penggunaan interface dapat membantu mengurangi coupling?
    

## B. Studi Kasus

**Kasus: Sistem Pemesanan Tiket Bioskop**

Sebuah aplikasi pemesanan tiket bioskop memiliki fitur:
- Memilih film.
- Memilih jadwal tayang.
- Memilih kursi.
- Melakukan pembayaran.
- Mencetak tiket.
- Mengirim notifikasi pemesanan.

Pada implementasi awal, seluruh fungsi tersebut dibuat dalam satu kelas bernama `PemesananTiket`.

Tugas mahasiswa:
1. Identifikasi permasalahan desain berdasarkan prinsip SOLID.
2. Tentukan kelas-kelas yang sebaiknya dibuat.
3. Tentukan interface yang diperlukan.
4. Buat UML Class Diagram berdasarkan rancangan yang telah dibuat.
5. Implementasikan rancangan tersebut menggunakan Java.
6. Jelaskan bagaimana setiap prinsip SOLID diterapkan dalam implementasi.

## C. Studi Kasus: PHP - Laravel

1. [Sistem Booking Layanan Servis Motor](09-solid-studi-kasus-1.md)

---
---

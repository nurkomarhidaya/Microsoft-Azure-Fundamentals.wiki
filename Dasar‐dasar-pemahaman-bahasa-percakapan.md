Dalam modul ini, kami memperkenalkan pemahaman bahasa percakapan, dan menunjukkan cara membuat aplikasi yang memahami bahasa dengan Azure AI Language.

# Tujuan pembelajaran

Dalam modul ini, Anda akan:

* Pelajari apa itu pemahaman bahasa percakapan.
* Pelajari fitur utama, seperti maksud dan ucapan.
* Buat dan publikasikan model pembelajaran mesin bahasa alami.

Pada tahun 1950, matematikawan Inggris Alan Turing merancang Permainan Imitasi, yang dikenal sebagai Tes Turing dan berhipotesis bahwa jika dialog cukup alami, Anda mungkin tidak tahu apakah Anda sedang berbicara dengan manusia atau komputer. Karena kecerdasan buatan (AI) tumbuh semakin canggih, interaksi percakapan semacam ini dengan aplikasi dan asisten digital menjadi semakin umum, dan dalam skenario tertentu dapat menghasilkan interaksi seperti manusia dengan agen AI. Skenario umum untuk solusi semacam ini antara lain mencakup aplikasi dukungan pelanggan, sistem reservasi, dan otomatisasi rumah.

Untuk mewujudkan aspirasi permainan imitasi, komputer tidak hanya perlu dapat menerima bahasa sebagai input (baik dalam format teks atau audio), tetapi juga untuk dapat menafsirkan makna semantik dari input - dengan kata lain, memahami apa yang dikatakan.

Layanan Azure AI Language mendukung pemahaman bahasa percakapan (CLU). Anda dapat menggunakan CLU untuk membuat model bahasa yang menafsirkan arti frasa dalam pengaturan percakapan. Salah satu contoh aplikasi CLU adalah aplikasi yang dapat menghidupkan dan menonaktifkan perangkat berdasarkan ucapan. Aplikasi ini dapat menerima input audio seperti, "Matikan lampu", dan memahami tindakan yang perlu diambilnya, seperti mematikan lampu. Banyak jenis tugas yang melibatkan perintah dan kontrol, percakapan end-to-end, dan dukungan perusahaan dapat diselesaikan dengan fitur CLU Azure AI Language.

# Menjelaskan pemahaman bahasa percakapan

Untuk bekerja dengan pemahaman bahasa percakapan (CLU), Anda perlu mempertimbangkan tiga konsep inti: ucapan, entitas, dan niat.

## Ucapan
Ucapan adalah contoh dari sesuatu yang mungkin dikatakan pengguna, dan yang harus ditafsirkan oleh aplikasi Anda. Misalnya, saat menggunakan sistem otomatisasi rumah, pengguna dapat menggunakan ucapan berikut:

"Nyalakan kipas."

"Nyalakan lampu."

## Entitas

Entitas adalah item yang dirujuk oleh ucapan. Misalnya, kipas dan cahaya dalam ucapan berikut:

"Nyalakan kipas."

"Nyalakan lampu."

Anda dapat menganggap entitas kipas dan cahaya sebagai contoh spesifik dari entitas perangkat umum.

## Maksud

Maksud mewakili tujuan, atau tujuan, yang diungkapkan dalam ucapan pengguna. Misalnya, untuk kedua ucapan yang dipertimbangkan sebelumnya, tujuannya adalah untuk mengaktifkan perangkat; jadi dalam aplikasi CLU Anda, Anda dapat menentukan maksud TurnOn yang terkait dengan ucapan ini.

Aplikasi CLU mendefinisikan model yang terdiri dari maksud dan entitas. Ucapan digunakan untuk melatih model untuk mengidentifikasi maksud yang paling mungkin dan entitas yang harus diterapkan berdasarkan input yang diberikan. Aplikasi asisten rumah yang telah kami pertimbangkan mungkin menyertakan beberapa intent, seperti contoh berikut:

![image](https://github.com/user-attachments/assets/092b6ca9-eb47-4ded-8936-0a89ad38d3f8)

Dalam tabel ada banyak ucapan yang digunakan untuk setiap niat. Maksudnya harus menjadi cara ringkas untuk mengelompokkan tugas ucapan. Yang menarik adalah niat None. Anda harus mempertimbangkan untuk selalu menggunakan maksud Tidak ada untuk membantu menangani ucapan yang tidak memetakan ucapan apa pun yang telah Anda masukkan. Intent None dianggap sebagai fallback, dan biasanya digunakan untuk memberikan respons umum kepada pengguna ketika permintaan mereka tidak cocok dengan intent lainnya.

Setelah menentukan entitas dan maksud dengan ucapan sampel dalam aplikasi CLU Anda, Anda dapat melatih model bahasa untuk memprediksi maksud dan entitas dari input pengguna - meskipun tidak sama persis dengan ucapan sampel. Anda kemudian dapat menggunakan model dari aplikasi klien untuk mengambil prediksi dan merespons dengan tepat.

# Mulai dengan pemahaman bahasa percakapan di Azure

Fitur pemahaman bahasa percakapan (CLU) Azure AI Language memungkinkan Anda menulis model bahasa dan menggunakannya untuk prediksi. Menulis model melibatkan penentuan entitas, niat, dan ucapan. Menghasilkan prediksi melibatkan penerbitan model sehingga aplikasi klien dapat menerima input pengguna dan mengembalikan respons.

## Sumber daya Azure untuk pemahaman bahasa percakapan

Untuk menggunakan kemampuan CLU di Azure, Anda memerlukan sumber daya di langganan Azure Anda. Anda dapat menggunakan jenis sumber daya berikut:

* Azure AI Language: Sumber daya yang memungkinkan Anda membangun aplikasi dengan kemampuan pemahaman bahasa alami terkemuka di industri tanpa keahlian pembelajaran mesin. Anda dapat menggunakan sumber daya bahasa untuk penulisan dan prediksi.
* Layanan Azure AI: Sumber daya umum yang mencakup CLU bersama dengan banyak layanan Azure AI lainnya. Anda hanya dapat menggunakan jenis sumber daya ini untuk prediksi.

Pemisahan sumber daya berguna saat Anda ingin melacak pemanfaatan sumber daya untuk penggunaan Azure AI Language secara terpisah dari aplikasi klien yang menggunakan semua aplikasi layanan Azure AI.

## Authoring publik

Setelah membuat sumber daya penulisan, Anda dapat menggunakannya untuk melatih model CLU. Untuk melatih model, mulailah dengan menentukan entitas dan maksud yang akan diprediksi aplikasi Anda serta ucapan untuk setiap maksud yang dapat digunakan untuk melatih model prediktif.

CLU menyediakan kumpulan komprehensif domain bawaan yang mencakup maksud dan entitas yang telah ditentukan sebelumnya untuk skenario umum; yang dapat Anda gunakan sebagai titik awal untuk model Anda. Anda juga dapat membuat entitas dan niat Anda sendiri.

Saat membuat entitas dan intent, Anda dapat melakukannya dalam urutan apa pun. Anda dapat membuat niat, dan memilih kata-kata dalam ucapan sampel yang Anda tentukan untuk membuat entitas untuk mereka; Atau Anda dapat membuat entitas sebelumnya dan kemudian memetakannya ke kata-kata dalam ucapan saat Anda membuat niat.

Anda dapat menulis kode untuk menentukan elemen model Anda, tetapi dalam banyak kasus, paling mudah untuk menulis model Anda menggunakan [studio Bahasa](https://language.cognitive.azure.com/) - antarmuka berbasis web untuk membuat dan mengelola aplikasi CLU.

## Melatih model

Setelah Anda menentukan maksud dan entitas dalam model Anda, dan menyertakan serangkaian ucapan sampel yang sesuai; Langkah selanjutnya adalah melatih model. Pelatihan adalah proses menggunakan ucapan sampel Anda untuk mengajarkan model Anda agar mencocokkan ekspresi bahasa alami yang mungkin dikatakan pengguna dengan kemungkinan maksud dan entitas.

Setelah melatih model, Anda dapat mengujinya dengan mengirimkan teks dan meninjau maksud yang diprediksi. Pelatihan dan pengujian adalah proses berulang. Setelah melatih model, Anda mengujinya dengan contoh ucapan untuk melihat apakah maksud dan entitas dikenali dengan benar. Jika tidak, lakukan pembaruan, latih ulang, dan uji lagi.

## Memprediksi

Jika Anda puas dengan hasil dari pelatihan dan pengujian, Anda dapat menerbitkan aplikasi Pemahaman Bahasa Percakapan ke sumber daya prediksi untuk dikonsumsi.

Aplikasi klien dapat menggunakan model dengan menyambungkan ke titik akhir untuk sumber daya prediksi, menentukan kunci autentikasi yang sesuai; dan kirimkan input pengguna untuk mendapatkan maksud dan entitas yang diprediksi. Prediksi dikembalikan ke aplikasi klien, yang kemudian dapat mengambil tindakan yang sesuai berdasarkan maksud yang diprediksi.


## Latihan - Gunakan Pemahaman Bahasa Percakapan dengan Language Studio

Jika Anda memiliki langganan Azure, Anda dapat menggunakan [Language Studio](https://language.cognitive.azure.com/) untuk menjelajahi kemampuan Azure AI Language.

Jika belum memilikinya, Anda dapat [mendaftar untuk langganan Azure](https://azure.microsoft.com/free), yang mencakup kredit gratis selama 30 hari pertama.

![image](https://github.com/user-attachments/assets/3713fe1c-4dde-4db8-8c8d-5d3851d198b5)

## Ringkasan

Singkatnya, Anda dapat menggunakan pemahaman bahasa percakapan (CLU) untuk membangun model yang memprediksi maksud dan entitas dari ucapan bahasa alami. Aplikasi klien kemudian dapat menggunakan model terlatih ini untuk merespons input pengguna bahasa alami

Dua hal utama dari modul ini adalah konsep inti CLU (ucapan, niat, dan entitas) dan cara memulai fitur CLU Azure AI Language. Anda dapat menggunakan fitur CLU Azure AI Languages untuk menentukan entitas dan maksud dalam ucapan, dan melatih model bahasa untuk memprediksi maksud dan entitas dari input pengguna.

Anda mengetahui bahwa Anda dapat menggunakan sumber daya Azure AI Language untuk penulisan dan prediksi, atau sumber daya layanan Azure AI untuk membuat prediksi. Selain itu, latihan ini mengajarkan Anda cara menggunakan antarmuka berbasis web Language Studio untuk membuat dan mengelola aplikasi CLU.

Bacaan lebih lanjut:

* [Dokumentasi Azure AI Language dan CLU](https://learn.microsoft.com/en-us/azure/ai-services/language-service/conversational-language-understanding/overview).
* [Apa itu layanan Azure AI?](https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services)
* [Mulai menggunakan Language Studio](https://learn.microsoft.com/en-us/azure/ai-services/language-service/language-studio)





Pelajari cara mengenali dan mensintesis ucapan dengan menggunakan Azure AI Speech.

# Tujuan pembelajaran
Dalam modul ini Anda akan:

* Pelajari tentang pengenalan dan sintesis suara
* Pelajari cara menggunakan Azure AI Speech

# Perkenalan

Kemampuan ucapan AI memungkinkan kita mengelola sistem rumah dan mobil dengan instruksi suara, mendapatkan jawaban dari komputer untuk pertanyaan lisan, menghasilkan teks dari audio, dan banyak lagi.

Untuk mengaktifkan interaksi semacam ini, sistem AI harus mendukung setidaknya dua kemampuan:

* Pengenalan suara - kemampuan untuk mendeteksi dan menafsirkan input lisan
* Sintesis ucapan - kemampuan untuk menghasilkan output lisan

Azure AI Speech menyediakan kemampuan ucapan ke teks, teks ke ucapan, dan terjemahan ucapan melalui pengenalan dan sintesis ucapan. Anda dapat menggunakan model layanan Ucapan bawaan dan kustom untuk berbagai tugas, mulai dari menyalin audio ke teks dengan akurasi tinggi, hingga mengidentifikasi pembicara dalam percakapan, membuat suara kustom, dan banyak lagi. Selanjutnya, Anda akan mempelajari cara kerja kemampuan ucapan AI.

# Memahami pengenalan dan sintesis ucapan

Pengenalan suara mengambil kata yang diucapkan dan mengubahnya menjadi data yang dapat diproses - seringkali dengan menyalinnya menjadi teks. Kata-kata yang diucapkan dapat berupa suara yang direkam dalam file audio, atau audio langsung dari mikrofon. Pola ucapan dianalisis dalam audio untuk menentukan pola yang dapat dikenali yang dipetakan ke kata-kata. Untuk mencapai hal ini, perangkat lunak biasanya menggunakan beberapa model, termasuk:

* Model akustik yang mengubah sinyal audio menjadi fonem (representasi suara tertentu).
* Model bahasa yang memetakan fonem ke kata-kata, biasanya menggunakan algoritma statistik yang memprediksi urutan kata yang paling mungkin berdasarkan fonem.

Kata-kata yang dikenali biasanya dikonversi menjadi teks, yang dapat Anda gunakan untuk berbagai tujuan, seperti:
* Menyediakan teks tertutup untuk video yang direkam atau siaran langsung
* Membuat transkrip panggilan telepon atau rapat
* Dikte catatan otomatis
* Menentukan input pengguna yang dituju untuk pemrosesan lebih lanjut

Sintesis ucapan berkaitan dengan menyuarakan data, biasanya dengan mengubah teks menjadi ucapan. Solusi sintesis ucapan biasanya memerlukan informasi berikut:

* Teks yang akan diucapkan
* Suara yang akan digunakan untuk menyuarakan ucapan

Untuk mensintesis ucapan, sistem biasanya menandai teks untuk memecahnya menjadi kata-kata individual, dan menetapkan suara fonetik untuk setiap kata. Kemudian memecah transkripsi fonetik menjadi unit prosodik (seperti frasa, klausa, atau kalimat) untuk membuat fonem yang akan diubah ke format audio. Fonem ini kemudian disintesis sebagai audio dan dapat ditetapkan suara, kecepatan bicara, nada, dan volume tertentu.

Anda dapat menggunakan output sintesis ucapan untuk berbagai tujuan, termasuk:

* Menghasilkan respons lisan terhadap input pengguna
* Membuat menu suara untuk sistem telepon
* Membaca email atau pesan teks dengan lantang dalam skenario handsfree
* Menyiarkan pengumuman di lokasi umum, seperti stasiun kereta api atau bandara

# Mulai menggunakan ucapan di Azure
Microsoft Azure menawarkan kemampuan pengenalan dan sintesis ucapan melalui layanan Azure AI Speech, yang mendukung banyak kemampuan, termasuk:

* Ucapan ke teks
* Teks ke ucapan

Modul ini mencakup kemampuan ucapan ke teks dan teks ke ucapan. [Modul terpisah](https://learn.microsoft.com/en-us/training/modules/translate-text-with-translation-service/) mencakup terjemahan ucapan di layanan Azure AI.

## Ucapan ke teks

Anda dapat menggunakan API Ucapan ke teks Azure AI untuk melakukan transkripsi audio secara real-time atau batch ke dalam format teks. Sumber audio untuk transkripsi dapat berupa aliran audio real-time dari mikrofon atau file audio.

Model yang digunakan oleh API Ucapan ke teks, didasarkan pada Model Bahasa Universal yang dilatih oleh Microsoft. Data untuk model ini dimiliki Microsoft dan disebarkan ke Microsoft Azure. Model ini dioptimalkan untuk dua skenario, percakapan dan dikte. Anda juga dapat membuat dan melatih model kustom Anda sendiri termasuk akustik, bahasa, dan pengucapan jika model bawaan dari Microsoft tidak menyediakan yang Anda butuhkan.

Transkripsi waktu nyata: Ucapan ke teks waktu nyata memungkinkan Anda mentranskripsikan teks dalam aliran audio. Anda dapat menggunakan transkripsi waktu nyata untuk presentasi, demo, atau skenario lain di mana seseorang berbicara.

Agar transkripsi real-time berfungsi, aplikasi Anda harus mendengarkan audio yang masuk dari mikrofon, atau sumber input audio lainnya seperti file audio. Kode aplikasi Anda mengalirkan audio ke layanan, yang mengembalikan teks yang ditranskripsikan.

Transkripsi batch: Tidak semua skenario ucapan ke teks bersifat real time. Anda mungkin memiliki rekaman audio yang disimpan di berbagi file, server jarak jauh, atau bahkan di penyimpanan Azure. Anda dapat menunjuk ke file audio dengan URI tanda tangan akses bersama (SAS) dan menerima hasil transkripsi secara asinkron.

Transkripsi batch harus dijalankan secara asinkron karena pekerjaan batch dijadwalkan berdasarkan upaya terbaik. Biasanya pekerjaan mulai dieksekusi dalam beberapa menit setelah permintaan, tetapi tidak ada perkiraan kapan pekerjaan berubah ke status berjalan.

## Teks ke ucapan

API teks ke ucapan memungkinkan Anda mengonversi input teks menjadi ucapan yang dapat didengar, yang dapat diputar langsung melalui speaker komputer atau ditulis ke file audio.

Suara sintesis ucapan: Saat Anda menggunakan API teks ke ucapan, Anda dapat menentukan suara yang akan digunakan untuk menyuarakan teks. Kemampuan ini menawarkan fleksibilitas untuk mempersonalisasi solusi sintesis ucapan Anda dan memberinya karakter tertentu.

Layanan ini mencakup beberapa suara yang telah ditentukan sebelumnya dengan dukungan untuk berbagai bahasa dan pengucapan regional, termasuk suara saraf yang memanfaatkan jaringan saraf untuk mengatasi keterbatasan umum dalam sintesis ucapan sehubungan dengan intonasi, menghasilkan suara yang terdengar lebih alami. Anda juga dapat mengembangkan suara kustom dan menggunakannya dengan API teks ke ucapan

## Bahasa yang Didukung

API ucapan ke teks dan teks ke ucapan mendukung berbagai bahasa. Gunakan link di bawah ini untuk menemukan detail tentang bahasa yang didukung:

* [Bahasa ucapan ke teks](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=stt#speech-to-text?azure-portal=true).
* [Bahasa teks ke ucapan](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=tts#text-to-speech?azure-portal=true).

# Menggunakan ucapan Azure AI

Azure AI Speech tersedia untuk digunakan melalui beberapa alat dan bahasa pemrograman termasuk:

* Antarmuka studio
* [Antarmuka Baris Perintah (CLI)](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/spx-overview)
* REST API dan [Kit Pengembangan Perangkat Lunak (SDK)](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/speech-sdk)

## Menggunakan antarmuka studio

Anda dapat membuat proyek Azure AI Speech menggunakan antarmuka pengguna dengan Speech Studio atau Azure AI Studio.

![image](https://github.com/user-attachments/assets/4024f719-294c-4222-95a9-06f6f56a2188)

## Sumber daya Azure untuk Azure AI Speech

Untuk menggunakan Azure AI Speech dalam aplikasi, Anda harus membuat sumber daya yang sesuai di langganan Azure Anda. Anda dapat memilih untuk membuat salah satu jenis sumber daya berikut:

* Sumber daya Ucapan - pilih jenis sumber daya ini jika Anda hanya berencana untuk menggunakan Azure AI Speech, atau jika Anda ingin mengelola akses dan penagihan untuk sumber daya secara terpisah dari layanan lain.
* Sumber daya layanan Azure AI - pilih jenis sumber daya ini jika Anda berencana untuk menggunakan Azure AI Speech dalam kombinasi dengan layanan Azure AI lainnya, dan Anda ingin mengelola akses dan penagihan untuk layanan ini bersama-sama

## Latihan - Jelajahi Ucapan di portal Azure AI Foundry

Jika Anda memiliki langganan Azure, Anda dapat menggunakan [portal Azure AI Foundry](https://ai.azure.com/) untuk menjelajahi kemampuan Azure AI Speech.

Jika belum memilikinya, Anda dapat [mendaftar untuk langganan Azure](https://azure.microsoft.com/free), yang mencakup kredit gratis selama 30 hari pertama.

https://learn.microsoft.com/en-us/azure/ai-studio/

![image](https://github.com/user-attachments/assets/7b16a6c8-e135-4ba2-ab37-17b173e7c962)

## Ringkasan

Dalam modul ini, Anda belajar tentang dua aspek utama teknologi suara: pengenalan suara dan sintesis. Pengenalan suara melibatkan konversi kata-kata yang diucapkan menjadi data, sering ditranskripsikan menjadi teks, menggunakan model akustik dan model bahasa. Teks ini dapat digunakan untuk berbagai tujuan seperti teks tertutup, transkrip, dikte catatan otomatis, dan pemrosesan input pengguna. Sintesis ucapan, di sisi lain, adalah tentang menyuarakan data, biasanya dengan mengubah teks menjadi ucapan. Ucapan yang disintesis dapat digunakan untuk menghasilkan respons lisan, membuat menu suara, membaca email atau teks dengan lantang, dan menyiarkan pengumuman. Anda juga belajar tentang layanan AI Speech Microsoft Azure, yang menyediakan kemampuan pengenalan dan sintesis ucapan melalui fitur seperti API Speech to Text dan Text to Speech.

Kesimpulan utama dari modul ini adalah fungsionalitas layanan Azure AI Speech. API Ucapan ke Teks memungkinkan transkripsi audio secara real-time atau batch ke dalam teks, menggunakan model berdasarkan Model Bahasa Universal yang dilatih oleh Microsoft. Ini dapat digunakan untuk transkripsi waktu nyata selama presentasi atau demo, atau untuk transkripsi batch dari file audio yang disimpan. Text to Speech API mengubah input teks menjadi ucapan yang dapat didengar, yang dapat disesuaikan dengan suara, bahasa, dan pengucapan regional yang berbedaAzure AI Speech adalah alat serbaguna yang dapat diakses melalui berbagai platform seperti Azure AI Speech Studio, Azure AI Studio, Command Line Interface (CLI), REST API, dan Software Development Kit (SDK).






Kemampuan terjemahan otomatis dalam solusi AI memungkinkan kolaborasi yang lebih erat dengan menghilangkan hambatan bahasa.

# Tujuan pembelajaran

Setelah menyelesaikan modul ini, Anda akan memahami cara melakukan terjemahan teks dan ucapan menggunakan Azure AI Translator dan Azure AI Speech.

# Perkenalan

Ketika organisasi dan individu berkolaborasi dengan orang-orang di budaya dan lokasi geografis lain, mereka terus membutuhkan cara untuk menghilangkan hambatan bahasa.

Salah satu solusinya adalah mempekerjakan orang multibahasa untuk menerjemahkan antar bahasa. Namun kelangkaan keterampilan tersebut, dan jumlah kemungkinan kombinasi bahasa dapat membuat pendekatan ini sulit untuk ditingkatkan. Terjemahan otomatis, kadang-kadang dikenal sebagai terjemahan mesin, semakin banyak digunakan untuk memecahkan masalah ini.

Dalam modul ini, kita mengeksplorasi kemampuan terjemahan mesin neural berbasis cloud Azure AI Translator dan Azure AI Speech.

# Memahami konsep terjemahan

Salah satu dari banyak tantangan penerjemahan antar bahasa adalah bahwa kata-kata tidak memiliki penggantian satu lawan satu antar bahasa. Kemajuan terjemahan mesin diperlukan untuk meningkatkan komunikasi makna dan nada antar bahasa.

# Terjemahan literal dan semantik

Upaya awal terjemahan mesin menerapkan terjemahan literal. Terjemahan literal adalah di mana setiap kata diterjemahkan ke kata yang sesuai dalam bahasa target. Pendekatan ini menghadirkan beberapa masalah. Untuk satu kasus, mungkin tidak ada kata yang setara dalam bahasa target. Kasus lain adalah di mana terjemahan literal dapat mengubah arti frasa atau tidak mendapatkan konteks yang benar.

Sistem kecerdasan buatan harus dapat memahami, tidak hanya kata-kata, tetapi juga konteks semantik di mana mereka digunakan. Dengan cara ini, layanan dapat mengembalikan terjemahan yang lebih akurat dari frasa atau frasa input. Aturan tata bahasa, formal versus informal, dan bahasa sehari-hari semuanya perlu dipertimbangkan.

# Terjemahan teks dan ucapan

Terjemahan teks dapat digunakan untuk menerjemahkan dokumen dari satu bahasa ke bahasa lain, menerjemahkan komunikasi email yang berasal dari pemerintah asing, dan bahkan memberikan kemampuan untuk menerjemahkan halaman web di Internet. Sering kali Anda melihat opsi Terjemahkan untuk postingan di situs media sosial, atau mesin pencari Bing dapat menawarkan untuk menerjemahkan seluruh halaman web yang ditampilkan dalam hasil pencarian.

Terjemahan ucapan digunakan untuk menerjemahkan antar bahasa lisan, terkadang secara langsung (terjemahan ucapan-ke-ucapan) dan terkadang dengan menerjemahkan ke format teks perantara (terjemahan ucapan-ke-teks).

# Memahami terjemahan di Azure

Microsoft menyediakan layanan Azure AI yang mendukung terjemahan. Secara khusus, Anda dapat menggunakan layanan berikut:

* Layanan Azure AI Translator, yang mendukung terjemahan teks-ke-teks.
* Layanan Azure AI Speech, yang memungkinkan terjemahan ucapan ke teks dan ucapan ke ucapan.

##  Penerjemah Azure AI

Azure AI Translator mudah diintegrasikan dalam aplikasi, situs web, alat, dan solusi Anda. Layanan ini menggunakan model Neural Machine Translation (NMT) untuk terjemahan, yang menganalisis konteks semantik teks dan menghasilkan terjemahan yang lebih akurat dan lengkap.

Dukungan bahasa: Azure AI Translator mendukung terjemahan teks-ke-teks antara [lebih dari 130 bahasa](https://learn.microsoft.com/en-us/azure/ai-services/Translator/language-support). Saat menggunakan layanan ini, Anda harus menentukan bahasa yang Anda terjemahkan dan bahasa yang Anda terjemahkan menggunakan kode bahasa ISO 639-1, seperti en untuk bahasa Inggris, fr untuk bahasa Prancis, dan zh untuk bahasa Cina. Atau, Anda dapat menentukan varian budaya bahasa dengan memperluas kode bahasa dengan kode budaya 3166-1 yang sesuai - misalnya, en-US untuk bahasa Inggris AS, en-GB untuk bahasa Inggris Inggris, atau fr-CA untuk bahasa Prancis Kanada. Saat menggunakan Azure AI Translator, Anda dapat menentukan satu dari bahasa dengan beberapa ke bahasa, memungkinkan Anda menerjemahkan dokumen sumber secara bersamaan ke dalam beberapa bahasa.

## Ucapan Azure AI

Anda dapat menggunakan Azure AI Speech untuk menerjemahkan audio lisan dari sumber streaming, seperti mikrofon atau file audio, dan mengembalikan terjemahan sebagai teks atau aliran audio. Hal ini memungkinkan skenario seperti teks tertutup waktu nyata untuk pidato atau terjemahan dua arah simultan dari percakapan lisan.

Dukungan bahasa: Seperti Azure AI Translator, Anda dapat menentukan satu bahasa sumber dan satu atau beberapa bahasa target yang harus diterjemahkan sumbernya dengan Azure AI Speech. Anda dapat menerjemahkan ucapan ke lebih [dari 90 bahasa](https://learn.microsoft.com/en-us/azure/ai-services/speech-service/language-support?tabs=stt#speech-translation?azure-portal=true). Bahasa sumber harus ditentukan menggunakan format kode bahasa dan budaya yang diperluas, seperti es-US untuk bahasa Spanyol Amerika. Persyaratan ini membantu memastikan bahwa sumbernya dipahami dengan benar, memungkinkan pengucapan lokal dan idiom linguistik. Bahasa target harus ditentukan menggunakan kode bahasa dua karakter, seperti en untuk bahasa Inggris atau de untuk bahasa Jerman.

# Mulai dengan terjemahan di Azure

Anda dapat menggunakan Azure AI Translator dengan bahasa pemrograman pilihan Anda atau REST API. Anda dapat menggunakan beberapa fiturnya dengan Language Studio.
Anda dapat memulai dengan Azure AI Speech dengan Speech Studio atau bahasa pemrograman pilihan Anda atau REST API.

# Sumber daya Azure untuk Azure AI Translator dan Azure AI Speech

Sebelum Anda dapat menggunakan Azure AI Translator atau Azure AI Speech, Anda harus menyediakan sumber daya yang sesuai di langganan Azure Anda.

Ada jenis sumber daya Penerjemah dan Ucapan khusus untuk layanan ini, yang dapat Anda gunakan jika ingin mengelola akses dan penagihan untuk setiap layanan satu per satu.

Atau, Anda dapat membuat sumber daya layanan Azure AI yang menyediakan akses ke kedua layanan melalui satu sumber daya Azure, mengkonsolidasikan penagihan dan memungkinkan aplikasi untuk mengakses kedua layanan melalui satu titik akhir dan kunci autentikasi.

# Menggunakan Azure AI Translator

Azure AI Translator menyertakan kemampuan berikut:
* Terjemahan teks - digunakan untuk terjemahan teks yang cepat dan akurat secara real time di semua bahasa yang didukung.
* Terjemahan dokumen - digunakan untuk menerjemahkan beberapa dokumen di semua bahasa yang didukung sambil mempertahankan struktur dokumen asli.
* Terjemahan khusus - digunakan untuk memungkinkan perusahaan, pengembang aplikasi, dan penyedia layanan bahasa membangun sistem terjemahan mesin saraf (NMT) yang disesuaikan.

Antarmuka pemrograman aplikasi (API) Azure AI Translator menawarkan beberapa konfigurasi opsional untuk membantu Anda menyempurnakan hasil yang dikembalikan, termasuk:

* Penyaringan kata-kata kotor. Tanpa konfigurasi apa pun, layanan akan menerjemahkan teks input, tanpa memfilter kata-kata kotor. Tingkat kata-kata kotor biasanya spesifik untuk budaya, tetapi Anda dapat mengontrol terjemahan kata-kata kotor dengan menandai teks yang diterjemahkan sebagai tidak senonoh atau dengan menghilangkannya dalam hasil.
* Terjemahan selektif. Anda dapat menandai konten sehingga tidak diterjemahkan. Misalnya, Anda mungkin ingin menandai kode, nama merek, atau kata/frasa yang tidak masuk akal saat dilokalkan.

# Terjemahan ucapan dengan Azure AI Speech

Azure AI Speech mencakup kemampuan berikut:
* Ucapan ke teks - digunakan untuk mentranskripsikan ucapan dari sumber audio ke format teks.
* Teks ke ucapan - digunakan untuk menghasilkan audio lisan dari sumber teks.
* Terjemahan Ucapan - digunakan untuk menerjemahkan ucapan dalam satu bahasa ke teks atau ucapan dalam bahasa lain.

Anda dapat mempelajari selengkapnya tentang Azure AI Speech and Speech Studio dengan modul belajar [Dasar-dasar Azure AI Speech](https://learn.microsoft.com/en-us/training/modules/recognize-synthesize-speech/).

# Latihan - Jelajahi Azure AI Translator

Dalam latihan ini, uji kemampuan Azure AI Translator di portal Microsoft Azure. Prinsip dan fungsionalitas yang sama berlaku dalam solusi dunia nyata, seperti situs web atau aplikasi telepon.

Untuk menyelesaikan lab ini, Anda memerlukan [langganan Azure](https://azure.microsoft.com/free) di mana Anda memiliki akses administratif.

![image](https://github.com/user-attachments/assets/e1c50333-5a66-46f6-8200-d151732c9cf7)

## Ringkasan

Kemampuan untuk mengotomatiskan terjemahan antar bahasa membantu menghilangkan hambatan kolaborasi lintas batas budaya dan geografis.

Azure AI Translator dan Azure AI Speech menyediakan kecerdasan berbasis cloud untuk mendukung terjemahan teks dan ucapan, memungkinkan berbagai skenario untuk terjemahan real-time dan proses batch.

Anda dapat mengetahui selengkapnya tentang penggunaan layanan ini untuk terjemahan di [dokumentasi Azure AI Translator](https://learn.microsoft.com/en-us/azure/ai-services/translator) dan [dokumentasi Azure AI Ucapan](https://learn.microsoft.com/en-us/azure/ai-services/speech-service).


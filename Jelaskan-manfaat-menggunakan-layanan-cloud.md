Modul ini memperkenalkan Anda pada manfaat komputasi awan yang dapat ditawarkan kepada Anda atau organisasi Anda.

## Tujuan pembelajaran
Setelah menyelesaikan modul ini, Anda akan dapat:

* Jelaskan manfaat ketersediaan tinggi dan skalabilitas di cloud.
* Jelaskan manfaat keandalan dan prediktabilitas di cloud.
* Jelaskan manfaat keamanan dan tata kelola di cloud.
* Jelaskan manfaat kemudahan pengelolaan di cloud.

# Menjelaskan manfaat ketersediaan dan skalabilitas tinggi di cloud

Saat membangun atau menerapkan aplikasi cloud, dua pertimbangan terbesar adalah waktu aktif (atau ketersediaan) dan kemampuan untuk menangani permintaan (atau skala).

## Ketersediaan tinggi

Saat Anda menyebarkan aplikasi, layanan, atau sumber daya TI apa pun, sumber daya tersebut tersedia saat dibutuhkan. Ketersediaan tinggi berfokus pada memastikan ketersediaan maksimum, terlepas dari gangguan atau peristiwa yang mungkin terjadi.

Saat merancang solusi, Anda harus memperhitungkan jaminan ketersediaan layanan. Azure adalah lingkungan cloud yang sangat tersedia dengan jaminan waktu aktif tergantung pada layanannya. Jaminan ini adalah bagian dari perjanjian tingkat layanan (SLA).

## Skalabilitas

Manfaat utama lainnya dari komputasi awan adalah skalabilitas sumber daya cloud. Skalabilitas mengacu pada kemampuan untuk menyesuaikan sumber daya untuk memenuhi permintaan. Jika Anda tiba-tiba mengalami lalu lintas puncak dan sistem Anda kewalahan, kemampuan untuk menskalakan berarti Anda dapat menambahkan lebih banyak sumber daya untuk menangani peningkatan permintaan dengan lebih baik.

Manfaat lain dari skalabilitas adalah Anda tidak membayar lebih untuk layanan. Karena cloud adalah model berbasis konsumsi, Anda hanya membayar untuk apa yang Anda gunakan. Jika permintaan turun, Anda dapat mengurangi sumber daya dan dengan demikian mengurangi biaya Anda.

Penskalaan umumnya tersedia dalam dua varietas: vertikal dan horizontal. Penskalaan vertikal difokuskan pada peningkatan atau pengurangan kemampuan sumber daya. Penskalaan horizontal adalah menambah atau mengurangi jumlah sumber daya.

## Penskalaan vertikal

Dengan penskalaan vertikal, jika Anda mengembangkan aplikasi dan membutuhkan lebih banyak daya pemrosesan, Anda dapat meningkatkan skala secara vertikal untuk menambahkan lebih banyak CPU atau RAM ke komputer virtual. Sebaliknya, jika Anda menyadari bahwa Anda telah menentukan kebutuhan secara berlebihan, Anda dapat menurunkan skala secara vertikal dengan menurunkan spesifikasi CPU atau RAM.

## Penskalaan horizontal

Dengan penskalaan horizontal, jika Anda tiba-tiba mengalami lonjakan permintaan yang tajam, sumber daya yang disebarkan dapat diskalakan (baik secara otomatis maupun manual). Misalnya, Anda dapat menambahkan komputer virtual atau kontainer tambahan, memperluas skala. Dengan cara yang sama, jika ada penurunan permintaan yang signifikan, sumber daya yang disebarkan dapat diskalakan (baik secara otomatis atau manual), diskalakan.

# Menjelaskan manfaat keandalan dan prediktabilitas di cloud

Keandalan dan prediktabilitas adalah dua manfaat cloud penting yang membantu Anda mengembangkan solusi dengan percaya diri.

## Keandalan

Keandalan adalah kemampuan sistem untuk pulih dari kegagalan dan terus berfungsi. Ini juga merupakan salah satu pilar dari Microsoft Azure Well-Architected Framework.

Cloud, berdasarkan desainnya yang terdesentralisasi, secara alami mendukung infrastruktur yang andal dan tangguh. Dengan desain terdesentralisasi, cloud memungkinkan Anda untuk menyebarkan sumber daya di wilayah di seluruh dunia. Dengan skala global ini, bahkan jika satu wilayah mengalami peristiwa bencana wilayah lain masih aktif dan berjalan. Anda dapat merancang aplikasi Anda untuk secara otomatis memanfaatkan peningkatan keandalan ini. Dalam beberapa kasus, lingkungan cloud Anda sendiri akan secara otomatis bergeser ke wilayah yang berbeda untuk Anda, tanpa perlu melakukan tindakan dari pihak Anda. Anda akan mempelajari selengkapnya tentang bagaimana Azure memanfaatkan skala global untuk memberikan keandalan nanti dalam seri ini.

## Prediktabilitas

Prediktabilitas di cloud memungkinkan Anda bergerak maju dengan percaya diri. Prediktabilitas dapat difokuskan pada prediktabilitas kinerja atau prediktabilitas biaya. Performa dan prediktabilitas biaya sangat dipengaruhi oleh Microsoft Azure Well-Architected Framework. Sebarkan solusi yang dibangun di sekitar kerangka kerja ini dan Anda memiliki solusi yang biaya dan kinerjanya dapat diprediksi.

## Performa

Prediktabilitas kinerja berfokus pada memprediksi sumber daya yang diperlukan untuk memberikan pengalaman positif bagi pelanggan Anda. Penskalaan otomatis, penyeimbangan beban, dan ketersediaan tinggi hanyalah beberapa konsep cloud yang mendukung prediktabilitas kinerja. Jika Anda tiba-tiba membutuhkan lebih banyak sumber daya, penskalaan otomatis dapat menyebarkan sumber daya tambahan untuk memenuhi permintaan, lalu menskalakan kembali saat permintaan turun. Atau jika lalu lintas sangat terfokus pada satu area, penyeimbangan beban akan membantu mengalihkan beberapa kelebihan beban ke area yang kurang tertekan.

## Biaya

Prediktabilitas biaya difokuskan pada memprediksi atau memperkirakan biaya pengeluaran cloud. Dengan cloud, Anda dapat melacak penggunaan sumber daya secara real time, memantau sumber daya untuk memastikan bahwa Anda menggunakannya dengan cara yang paling efisien, dan menerapkan analitik data untuk menemukan pola dan tren yang membantu merencanakan penyebaran sumber daya dengan lebih baik. Dengan beroperasi di cloud dan menggunakan analitik dan informasi cloud, Anda dapat memprediksi biaya di masa depan dan menyesuaikan sumber daya sesuai kebutuhan. Anda bahkan dapat menggunakan alat seperti Total Biaya Kepemilikan (TCO) atau Kalkulator Harga untuk mendapatkan perkiraan potensi pengeluaran cloud.

# Menjelaskan manfaat keamanan dan tata kelola di cloud

Baik Anda menerapkan infrastruktur sebagai layanan atau perangkat lunak sebagai layanan, fitur cloud mendukung tata kelola dan kepatuhan. Hal-hal seperti templat set membantu memastikan bahwa semua sumber daya yang Anda terapkan memenuhi standar perusahaan dan persyaratan peraturan pemerintah. Selain itu, Anda dapat memperbarui semua sumber daya yang digunakan ke standar baru saat standar berubah. Audit berbasis cloud membantu menandai sumber daya apa pun yang tidak sesuai dengan standar perusahaan Anda dan memberikan strategi mitigasi. Bergantung pada model operasi Anda, patch dan pembaruan perangkat lunak juga dapat diterapkan secara otomatis, yang membantu tata kelola dan keamanan.

Di sisi keamanan, Anda dapat menemukan solusi cloud yang sesuai dengan kebutuhan keamanan Anda. Jika Anda menginginkan kontrol keamanan maksimum, infrastruktur sebagai layanan memberi Anda sumber daya fisik tetapi memungkinkan Anda mengelola sistem operasi dan perangkat lunak yang diinstal, termasuk tambalan dan pemeliharaan. Jika Anda ingin patch dan pemeliharaan ditangani secara otomatis, platform sebagai layanan atau perangkat lunak sebagai penerapan layanan mungkin merupakan strategi cloud terbaik untuk Anda.

Dan karena cloud dimaksudkan sebagai pengiriman sumber daya TI melalui internet, penyedia cloud biasanya sangat cocok untuk menangani hal-hal seperti serangan penolakan layanan terdistribusi (DDoS), membuat jaringan Anda lebih kuat dan aman.

Dengan menetapkan jejak tata kelola yang baik sejak dini, Anda dapat menjaga jejak cloud Anda tetap diperbarui, aman, dan dikelola dengan baik.

# Jelaskan manfaat kemudahan pengelolaan di cloud

Manfaat utama komputasi awan adalah opsi kemudahan pengelolaan. Ada dua jenis kemudahan pengelolaan untuk komputasi awan yang akan Anda pelajari dalam seri ini, dan keduanya merupakan manfaat yang sangat baik.

## Manajemen cloud

Manajemen cloud berbicara tentang mengelola sumber daya cloud Anda. Di cloud, Anda dapat:

* Menskalakan penyebaran sumber daya secara otomatis berdasarkan kebutuhan.
* Sebarkan sumber daya berdasarkan templat yang telah dikonfigurasi sebelumnya, menghilangkan kebutuhan akan konfigurasi manual.
* Pantau kesehatan sumber daya dan ganti sumber daya yang gagal secara otomatis.
* Terima pemberitahuan otomatis berdasarkan metrik yang dikonfigurasi, sehingga Anda mengetahui kinerja secara real time.

## Manajemen di cloud

Manajemen di cloud berbicara tentang bagaimana Anda dapat mengelola lingkungan dan sumber daya cloud Anda. Anda dapat mengelolanya:
* Melalui portal web.
* Menggunakan antarmuka baris perintah.
* Menggunakan API.
* Menggunakan PowerShell.

![image](https://github.com/user-attachments/assets/e882a284-e8af-4190-8dd3-c746b8e83214)

## Ringkasan

Dalam modul ini, Anda belajar tentang beberapa manfaat beroperasi di cloud. Anda belajar tentang ketersediaan dan keandalan yang tinggi, dan cara kerjanya untuk menjaga aplikasi Anda tetap berjalan. Anda juga belajar tentang bagaimana cloud dapat menyediakan lingkungan yang lebih aman. Akhirnya, Anda mengetahui bahwa cloud menyediakan lingkungan yang sangat mudah dikelola untuk sumber daya Anda.

## Tujuan pembelajaran
Anda sekarang seharusnya dapat:

* Jelaskan manfaat ketersediaan tinggi dan skalabilitas di cloud.
* Jelaskan manfaat keandalan dan prediktabilitas di cloud.
* Jelaskan manfaat keamanan dan tata kelola di cloud.
* Jelaskan manfaat kemudahan pengelolaan di cloud.

## Sumber daya tambahan
Sumber daya berikut memberikan informasi lebih lanjut tentang topik dalam modul ini atau terkait dengan modul ini.

* [Bangun solusi hebat dengan Microsoft Azure Well-Architected Framework](https://learn.microsoft.com/en-us/learn/paths/azure-well-architected-framework/) adalah kursus Microsoft Learn yang memperkenalkan Anda pada Microsoft Azure Well-Architected Framework.


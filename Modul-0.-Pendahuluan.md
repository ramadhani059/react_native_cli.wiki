# Definisi React Native
React Native adalah sebuah framework berbasis JavaScript yang digunakan untuk mengembangkan aplikasi mobile di dua sistem operasi secara bersamaan, yaitu Android dan iOS. React Native sendiri pertama kali diluncurkan pada tahun 2015 oleh Facebook dan bersifat open source.

Dalam membuat sebuah aplikasi, kamu harus mempelajari sebuah bahasa pemrograman yang spesifik atau khusus digunakan untuk sebuah platform. Hal tersebut dikarenakan, setiap platform menggunakan bahasa pemrograman yang berbeda-beda untuk membangun sebuah aplikasi. Misalnya kamu berencana untuk membuat aplikasi untuk sistem operasi iOS, maka kamu harus mempelajari dan membuat aplikasi tersebut menggunakan bahasa pemrograman Swift. Sama seperti iOS, sistem operasi Android pun memiliki bahasa pemrograman khusus yaitu Kotlin. Dengan adanya React Native ini, kamu tidak perlu lagi membuat banyak versi dari aplikasi yang kompatibel dengan setiap sistem operasi. Berikut ini adalah cara untuk memulai proyek React Native dengan menggunakan 2 alur kerja yang berbeda :

### 1. Expo Go Quickstart
Expo Go adalah aplikasi mobile yang memungkinkan Anda menjalankan dan menguji proyek React Native yang dibuat menggunakan Expo Managed Workflow tanpa harus melakukan proses build atau kompilasi terlebih dahulu. Dengan menggunakan Expo Go, Anda dapat dengan cepat melihat dan menguji aplikasi React Native Anda di perangkat fisik (baik Android maupun iOS) tanpa memerlukan emulator atau perangkat tambahan.

Dengan menggunakan Expo Go, Anda dapat melakukan hot reloading saat mengedit kode, yang berarti setiap perubahan yang Anda buat akan langsung diterapkan pada aplikasi yang berjalan di perangkat. Ini memungkinkan Anda untuk menguji dan melihat perubahan dengan cepat tanpa harus mengulangi proses build.

Expo Go memudahkan pengembang untuk menguji aplikasi React Native pada perangkat fisik dengan mudah, tanpa perlu pengaturan kompleks untuk emulator atau perangkat virtual. Namun, perlu diingat bahwa Expo Go hanya berfungsi untuk proyek yang menggunakan Expo Managed Workflow. Jika Anda menggunakan React Native CLI (Bare Workflow), Anda harus menggunakan emulator atau perangkat fisik untuk menguji aplikasi.

### 2. React Native CLI Quickstart
React Native CLI (Command Line Interface) adalah alat yang digunakan untuk membuat, mengelola, dan menjalankan proyek React Native di lingkungan pengembangan lokal. Dengan menggunakan React Native CLI, Anda memiliki kontrol lebih tinggi atas proyek Anda dan dapat mengakses semua fitur React Native secara langsung. 

# Kelebihan dari framework react native
### 1. Menghemat biaya
Penggunaan React Native dapat mengurangi biaya pengembangan. Hal itu karena pengembang tidak perlu mencari dua orang developer untuk mengembangkan aplikasi pada sistem operasi iOS dan Android. Dengan begitu anggaran untuk dua orang developer dapat dialokasikan ke keperluan yang lain.

### 2. Menghemat waktu
Kelebihan selanjutnya adalah penggunaan React Native ini dapat menghemat banyak waktu pengembangan aplikasi. Hal tersebut karena kode dari React ini dapat digunakan kembali tanpa harus merubah banyak komponen dari kodenya.

### 3. Memiliki komunitas yang besar
React Native adalah framework JavaScript yang bersifat open source sehingga para pengembang dapat saling berkontribusi selama mengikuti aturan dari komunitas. Komunitas ini dapat menjadi sebuah keuntungan untuk pengembang pemula untuk berbagi pengalaman, belajar, dan meningkatkan kemampuannya. Selain itu, komunitas ini dapat menjadi sumber jawaban untuk memecahkan suatu masalah yang dihadapi saat menggunakan React Native.

# Kekurangan dari framework react native :
### 1. Debugging dan kompabilitas
React Native dapat disebut sebagai framework yang masih muda karena baru berumur sekitar 6 tahun. Karena itu, masih cukup banyak masalah dengan kompatibilitas dan kesulitan dalam melakukan debugging yang dapat ditemukan oleh pengembang. Hal ini dapat menjadi kesulitan untuk pengembang pemula.

### 2. Kinerja
Karena React Native ini digunakan dalam mengembangkan aplikasi untuk beberapa sistem operasi itu sebabnya kinerja dan hasil dari aplikasinya cukup rendah. Hal tersebut berbeda dengan aplikasi yang dikembangkan oleh bahasa pemrograman khusus yang sesuai dengan sistem operasinya. Itu lah sebabnya React Native ini tidak sesuai untuk mengembangkan aplikasi yang membutuhkan kinerja yang tinggi seperti game.

# Perbedaan React Native Expo Go dan React Native CLI
Perbedaan utama antara React Native CLI dan React Native Expo Go terletak pada alur kerja pengembangan, tingkat kendali, dan fitur-fitur yang tersedia. Berikut adalah perbedaan antara keduanya:

### React Native CLI
**1. Kendali dan Fleksibilitas**

React Native CLI memberikan kendali penuh atas proyek React Native. Anda dapat mengakses semua fitur dan perpustakaan React Native langsung dari proyek Anda. Anda dapat mengintegrasikan modul native dan menggunakan fitur-fitur khusus dari platform secara langsung.

**2. Platform-Specific Development**

Dengan React Native CLI, Anda perlu mengatur dan mengelola pengembangan spesifik platform secara terpisah. Misalnya, Anda harus menggunakan Android Studio untuk mengelola proyek Android dan Xcode untuk proyek iOS. Ini memberikan fleksibilitas lebih besar untuk menyesuaikan dan mengoptimalkan aplikasi untuk setiap platform secara terpisah.

**3. Konfigurasi Lebih Lanjut**

Anda dapat mengakses konfigurasi proyek secara langsung dan memodifikasinya sesuai kebutuhan Anda. Ini memungkinkan Anda untuk mengatur lingkungan pengembangan yang lebih kustom dan mengoptimalkan aplikasi sesuai preferensi Anda.

### React Native Expo Go
**1. Pendekatan Siap Pakai**

React Native Expo Go adalah bagian dari alur kerja Expo, yang menyediakan lingkungan pengembangan siap pakai untuk proyek React Native. Expo menyederhanakan banyak aspek pengembangan dan memudahkan pemula untuk memulai dengan cepat tanpa perlu menghadapi konfigurasi rumit.

**2. Keterbatasan Fitur**

Expo Go membatasi akses ke beberapa fitur platform dan modul native tertentu. Jika proyek Anda memerlukan fitur khusus atau modul native yang tidak didukung oleh Expo, Anda mungkin harus beralih ke alur kerja React Native CLI atau mengintegrasikan modul native secara manual.

**3. Mudah Berbagi**

Dengan Expo Go, Anda dapat dengan mudah berbagi prototipe atau aplikasi yang sedang dikembangkan dengan orang lain tanpa harus melewati proses distribusi melalui toko aplikasi.

**4. Layanan Expo**

Expo menyediakan berbagai layanan tambahan, seperti alat untuk mengelola ikon aplikasi, layanan push notifikasi, analitik, dan banyak lagi. Semua ini dapat diakses dengan mudah dalam alur kerja Expo.

### Kesimpulan 
Pilihan antara React Native CLI dan React Native Expo Go tergantung pada kebutuhan proyek dan preferensi pengembang. Jika Anda menginginkan fleksibilitas dan kendali penuh atas proyek Anda serta akses ke fitur-fitur khusus platform, maka React Native CLI adalah pilihan yang tepat. 

Namun, jika Anda ingin memulai dengan cepat dan tidak memerlukan fitur-fitur khusus tertentu, Expo Go dapat menjadi pilihan yang lebih mudah digunakan. Expo Go cocok untuk proyek kecil hingga menengah, sedangkan React Native CLI lebih cocok untuk proyek yang lebih besar dan kompleks.

# Perusahaan yang Menggunakan React Native
Banyak perusahaan teknologi dan non-teknologi yang menggunakan React Native untuk mengembangkan aplikasi mobile mereka. Penggunaan React Native terus berkembang karena memungkinkan pengembang untuk berbagi kode antara platform, sehingga menghemat waktu dan sumber daya dalam pengembangan aplikasi. Beberapa perusahaan besar yang menggunakan React Native antara lain:

**1. Facebook**

**2. Instagram**

**3. Airbnb**

**4. Tesla**

**5. Discord**
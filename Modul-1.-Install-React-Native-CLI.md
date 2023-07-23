# Pendahuluan
Pada modul kali ini kita akan fokus melakukan instalasi dan setup seluruh kebutuhan untuk memulai belajar pemrograman mobile dengan framework react native. Mulai dari install Android Studio, node, JDK, sampai install sebuah project React Native. Kegiatan ini dilakukan agar kita siap untuk belajar React Native dengan komputer / laptop masing-masing. Modul ini dibuat sesuai dengan referensi [Website React Native](https://reactnative.dev/docs/environment-setup).

# Konfigurasi Awal Aplikasi
### Install Chocolatey
1. Buka **Windows PowerShell** sebagai **Administrator** dan jalankan perintah berikut ini :

   ```
   Set-ExecutionPolicy Bypass -Scope Process
   ```

2. Install **Chocolatey** menggunakan PowerShell

   ```
   iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))
   ```

3. Setelah proses instalasi selesai, Anda dapat **memverifikasi instalasi Chocolatey** dengan menjalankan perintah berikut di Command Prompt atau PowerShell:

   ```
   choco -v
   ```

### Install Node dan JDK
1. Buka **Windows PowerShell** sebagai **Administrator** dan jalankan perintah berikut ini :

   ```
   choco install -y nodejs-lts microsoft-openjdk11
   ```

### Install Android Studio
1. Download dan Install melalui link berikut ini : [https://developer.android.com/studio](https://developer.android.com/studio)

2. Setelah menginstall android studio kalian dapat membuka aplikasi tersebut. lalu klik **Configure >> SDK Manager**

3. Pilih tab **"SDK Platforms"** dari dalam SDK Manager, lalu centang kotak di sebelah **"Show Package Details"** di pojok kanan bawah. 

4. Cari dan luaskan entri **Android 13 (Tiramisu)**, lalu pastikan item berikut dicentang:

   * **Android SDK Platform 33**
   * **Intel x86 Atom_64 System Image** or **Google APIs Intel x86 Atom System Image**

5. Selanjutnya, pilih tab **"SDK Platforms"** dan centang kotak di sebelah **"Show Package Details"** di sini juga. 

6. Cari dan luaskan entri **Android SDK Build-Tools**, lalu pastikan **33.0.0** dipilih.

7. Terakhir, klik **"Apply"** untuk mendownload dan menginstal Android SDK dan alat build terkait.

### Konfigurasi ANDROID_HOME di environment variable
1. Buka **environment variable** yang ada pada device windows kalian

2. Klik menu **"Environment Variable.."**

3. Pada tab **"System Variables"**, Klik **New**

4. Tulis **"ANDROID_HOME"** pada kolom **varible name**

5. Pada Kolom **variable value** kalian masukkan link folder SDK kalian, biasanya berada pada folder berikut ini  **"C:\Users\[NAME_USER]\AppData\Local\Android\Sdk"**

6. Klik Oke

### Tambahkan platform-tools ke Path
1. Buka **environment variable** yang ada pada device windows kalian

2. Klik menu **"Environment Variable.."**

3. Pada tab **"System Variables"**, Cari variable "Path" lalu klik

4. Tambahkan link folder platform-tools kalian ke path, biasanya berada pada folder berikut ini **"C:\Users\[NAME_USER]\AppData\Local\Android\Sdk\platform-tools"**

5. Klik Oke

### Buat Project Baru Menggunakan Framework React Native CLI
1. **Install framework React Native CLI secara global** dengan cara buka command prompt

2. Ketikkan perintah berikut ini di command prompt 

   ```
   npm install -g react-native-cli
   ```

3. Jika anda **sudah pernah install** paket react-native-cli global, **harap hapus** karena dapat menyebabkan masalah yang tidak terduga. Jalankan perintah berikut ini : 

   ```
   npm uninstall -g react-native-cli @react-native-community/cli
   ```

4. Jika anda sudah menginstall paket React Native CLI. Selanjutnya anda dapat **membuat project** dengan perintah berikut ini :

   ```
   npx react-native@latest init [NAMA PROJECT]
   ```

5. Anda dapat menjalankan aplikasi anda dengan cara sebagai berikut :

   * **Jalankan Metro** anda dengan menjalankan perintah berikut ini :

     ```
     npm start
     ```

   * **Jalankan aplikasimu** dengan menjalankan perintah berikut ini :

     ```
     npm run android
     ```

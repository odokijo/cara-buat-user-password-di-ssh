# 🔐 Panduan Buat User SSH & Mengatasi Gagal Autentikasi di VPS

Panduan praktis membuat akun SSH baru (*username & password*) di server Linux (Ubuntu, Debian, CentOS, AlmaLinux, Rocky Linux) serta solusi jika koneksi ditolak pada aplikasi tunneling (**HTTP Custom, Dark+, XVEON, NetMod, HTTP Injector, Kentang VPN**, dll.).

> [!NOTE]
> **Prasyarat Akses**
> Jalankan seluruh perintah di bawah ini melalui terminal VPS menggunakan akun `root` atau pengguna dengan hak akses `sudo`.

---

## 🛠️ Langkah 1: Buat User & Password Baru

Ganti `namauser` dengan username yang Anda inginkan:

```bash
sudo adduser namauser
```

1. Masukkan **password baru** lalu ketik ulang untuk konfirmasi (karakter tidak akan muncul di layar saat diketik).
2. Pada bagian informasi tambahan (`Full Name`, `Room Number`, dll.), langsung tekan **Enter** untuk melewati hingga muncul konfirmasi `Is the information correct? [Y/n]`, lalu ketik `y` dan tekan **Enter**.

<details>
<summary>👀 <b>Lihat Contoh Tampilan Output Terminal</b> (Ketuk untuk membuka)</summary>

```text
root@server:~# sudo adduser yttr
info: Adding user `yttr' ...
info: Selecting UID/GID from range 1000 to 59999 ...
info: Adding new group `yttr' (1002) ...
info: Creating home directory `/home/yttr' ...
New password: 
Retype new password: 
passwd: password updated successfully
Changing the user information for yttr
Enter the new value, or press ENTER for the default
        Full Name []: 
        Room Number []: 
Is the information correct? [Y/n] y
```
*(Log terminal disederhanakan agar rapi di layar HP)*.
</details>

---

## 👑 Langkah 2: Beri Hak Akses Sudo (Opsional)

Lewati langkah ini jika user hanya dipakai untuk tunneling/VPN biasa. Jalankan perintah berikut hanya jika user membutuhkan hak administrator (`sudo`):

* **Untuk Ubuntu / Debian:**
  ```bash
  sudo usermod -aG sudo namauser
  ```

* **Untuk CentOS / AlmaLinux / Rocky Linux:**
  ```bash
  sudo usermod -aG wheel namauser
  ```

---

## 🔑 Langkah 3: Aktifkan Login Password SSH

Secara bawaan, penyedia VPS (seperti AWS Lightsail, GCP, dll.) mematikan login berbasis password demi keamanan.

1. Buka file konfigurasi utama SSH:
   ```bash
   sudo nano /etc/ssh/sshd_config
   ```
2. Cari baris `PasswordAuthentication`, hapus tanda `#` di depannya (jika ada), dan pastikan nilainya `yes`:
   ```text
   PasswordAuthentication yes
   ```
3. Simpan perubahan di Nano: tekan **`Ctrl + O`**, lalu **`Enter`**, kemudian keluar dengan **`Ctrl + X`**.
4. Muat ulang layanan SSH:
   ```bash
   sudo systemctl restart ssh
   ```
   *(Catatan: Pada CentOS/RHEL, gunakan nama layanan `sshd`)*.

---

## 🚨 Troubleshooting: Gagal Login di Aplikasi Tunneling

> [!CAUTION]
> **Gejala Error pada HTTP Custom, Dark+, XVEON, NetMod, HTTP Injector, Kentang VPN, dll.:**
>
======================================
> [18:10:21] SSH: Autentikasi kata sandi gagal: Server menolak nama pengguna atau kata sandi.
>
======================================
> Error ini sering terjadi meskipun `/etc/ssh/sshd_config` sudah diubah menjadi `yes`, karena tertimpa oleh file konfigurasi tambahan dari *cloud-init*.

### Cara Mengatasinya:

1. **Cek seluruh file konfigurasi SSH yang memuat pengaturan password:**
   ```bash
   grep -rn "PasswordAuthentication" /etc/ssh/
   ```
========================================
> akan muncul tulisan seperti di bawah ini:
---------------------------------------------------------------------------
text
> /etc/ssh/sshd_config:66:PasswordAuthentication yes
> /etc/ssh/sshd_config:88:
PasswordAuthentication. Depending on your PAM configuration,
> /etc/ssh/sshd_config:92: PAM authentication, then enable this but set PasswordAuthentication
> /etc/ssh/ssh_config:25:  PasswordAuthentication yes
> /etc/ssh/sshd_config.d/60-cloudimg-settings.conf:1:PasswordAuthentication no
> /etc/ssh/sshd_config.backup.uninstall:66:#PasswordAuthentication yes
> /etc/ssh/sshd_config.backup.uninstall:88: PasswordAuthentication.  Depending on your PAM configuration,
> /etc/ssh/sshd_config.backup.uninstall:92: PAM authentication, then enable this but set PasswordAuthentication
=======================================
Jika muncul file seperti ini
> /etc/ssh/sshd_config.d/50-cloud-init.conf atau
> 60-cloudimg-settings.conf dengan nilai no, edit file tersebut dan ubah menjadi yes.
=======================================
2. **Periksa hasil pencarian:**
   Jika muncul file di dalam folder `sshd_config.d/` yang masih bernilai `no` (contohnya `60-cloudimg-settings.conf` atau `50-cloud-init.conf`), file inilah penyebab utamanya:
   ```text
   /etc/ssh/sshd_config:66:PasswordAuthentication yes
   /etc/ssh/sshd_config.d/60-cloudimg-settings.conf:1:PasswordAuthentication no
   ```

3. **Edit file tambahan tersebut:**
   ```bash
   sudo nano /etc/ssh/sshd_config.d/60-cloudimg-settings.conf
   ```
   *(Sesuaikan nama file dengan hasil yang muncul di terminal Anda)*.

4. **Ubah nilainya menjadi `yes`:**
   ```text
   PasswordAuthentication yes
   ```
   Simpan dengan **`Ctrl + O` -> `Enter` -> `Ctrl + X`**.

5. **Restart layanan SSH agar perubahan berlaku:**
   ```bash
   sudo systemctl restart ssh
   ```

> [!TIP]
> **Uji Coba Koneksi**
> Anda dapat mengetes login melalui terminal dengan perintah `ssh namauser@ip_server_anda`
> atau langsung mencoba menghubungkan kembali aplikasi VPN/tunneling Anda.
=======================================
> kembali gunakan httpCustom, dark+ , XVEON apk, netmod, http injector, kentang Vpn DLL
=======================================
> =======================================

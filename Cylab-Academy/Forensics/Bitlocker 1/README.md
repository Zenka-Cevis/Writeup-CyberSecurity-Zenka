# Bitlocker 1 - Forensics

> **Author:** Zenka Yahuda Kurnia Putra <br>
> **Challenge:** BitLocker Disk Encryption, Hash Extraction & Dictionary Attack <br>
> **Tools used:** bitlocker2john, John The Ripper & dislocker <br>
> **Platform:** Cylab Security Academy

---

<img width="832" height="401" alt="image" src="https://github.com/user-attachments/assets/100f8aea-e052-44cb-aed2-faeab639b105" />

---

## Executive Summary

Diberikan sebuah file image disk bernama `bitlocker-1.dd` yang mana volume disk tersebut terenkripsi menggunakan BitLocker. Karena terenkripsi, isi disk ini tidak bisa dibaca langsung. Akan tetapi, password yang digunakan disini lemah dan mudah di brute force menggunakan wordlists, sehingga hash verifikasi password yang tersimpan di metadata volume bisa diekstrak dan di crack secara offline. Setelah mendapatkan passwordnya, volume dibuka menggunakan tool `dislocker`, kemudian di mount, lalu terdapat sebuah flag.txt di dalamnya

---

## Technical Report
Download file imagenya, langkah pertama yang saya lakukan adalah mengecek jenis file nya terlebih dahulu

<img width="1920" height="215" alt="Screenshot From 2026-12-01 15-27-46" src="https://github.com/user-attachments/assets/a9142a42-e398-40c0-bf63-d951bc204b37" />

Dan ternyata memang sebuah image bitlocker dan hasilnya menunjukkan signature -FVE-FS- yang menandakan volume BitLocker tersebut terenkripsi (ada passwordnya)

Disini saya mencoba melihat isi dari image nya menggunakan mmls, tetapi juga ditolak alias ga muncul output apa apa. Karena saya tidak tau password dari bitlocker ini, saya mencoba mengekstrak hash verifikasi password tersebut dari image menggunakan tool `bitlocker2john`, tujuannya nanti adalah melakukan serangan dictionary attack pada hash tersebut untuk mendapatkan passwordnya

<img width="831" height="562" alt="Screenshot From 2026-12-01 15-33-08" src="https://github.com/user-attachments/assets/b6234662-c327-4aa1-9fbe-8d07f2b30b61" />

Setelah mendapatkan hashnya, saya langsung melakukan serangan dictionary attack menggunakan tool `John` 
```text
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt
```

Hasilnya, saya mendapatkan passwordnya yaitu `jacqueline`

<img width="1920" height="586" alt="Screenshot From 2026-12-01 15-33-45" src="https://github.com/user-attachments/assets/de936c2d-f411-467d-a9f1-71998417bd78" /><img width="1076" height="315" alt="Screenshot From 2026-12-01 15-40-02" src="https://github.com/user-attachments/assets/19554985-667b-443e-b90a-6a543c941b85" />

Setelah itu, saya membuat tempat mountnya lalu membuka volume image tersebut menggunakan `dislocker` 

<img width="840" height="143" alt="Screenshot From 2026-12-01 15-50-20" src="https://github.com/user-attachments/assets/5229295b-d5dd-4ca1-87b3-e58215c371b6" />

Proses ini menghasilkan file `dislocker-file` di dalam /mnt/dd_image nya. File tersebut kemudian saya mount sebagai loop device

<img width="840" height="452" alt="Screenshot From 2026-12-01 15-50-57" src="https://github.com/user-attachments/assets/01877625-09de-4561-9e84-e319538f900f" />

Setelah proses mount nya berhasil, saya buka image itu, dan di dalamnya terdapat sebuah flag, jadi saya tinggal buka flagnya dan lab berhasil diselesaikan

<img width="553" height="190" alt="Screenshot From 2026-12-01 15-51-30" src="https://github.com/user-attachments/assets/a65d7e51-1d93-4690-9b1d-a4da8d2c0b8d" />

---

## Conclusion
Kesalahan utama pada challenge ini adalah password yang terlalu mudah, seharusnya victim menggunakan password yang sangat susah dan kuat, supaya ga mudah di brute force seperti pada kasus ini, atau aktifkan TPM & PIN, supaya kunci enkripsi tidak sepenuhnya bergantung pada password yang bisa ditebak

---

## Flag
```text
academy{us3_b3tt3r_p4ssw0rd5_pl5!_3242adb1}

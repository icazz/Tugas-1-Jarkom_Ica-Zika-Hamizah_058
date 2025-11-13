# Tugas 2 Jaringan Komputer: Subnetting & Routing (VLSM, CIDR)

* **Base Network Unik (NRP mod 256):** `10.98.0.0`

---

## Desain Topologi Jaringan

Topologi ini dirancang menggunakan model **Hub-and-Spoke**.

* **Router Kantor Pusat (`R-Pusat`):** Bertindak sebagai *hub* yang melayani 5 jaringan LAN (Sekretariat, Kurikulum, Guru, Sarpras, Server).
* **Router Kantor Cabang (`R-Cabang`):** Bertindak sebagai *spoke* yang melayani 1 jaringan LAN (Pengawas Sekolah).
* **Koneksi WAN:** Kedua router terhubung melalui link Serial (WAN) menggunakan subnet `/30`.

![rangkaian](assets/topologi.png)

---

## 1. Perhitungan VLSM (Variable Length Subnet Mask)

Perhitungan VLSM dilakukan dengan mengurutkan kebutuhan host dari yang terbesar ke yang terkecil untuk mengalokasikan alamat IP dari *base network* `10.98.0.0` secara efisien.

| Nama Jaringan | Kebutuhan Host | Prefix | Network | Mask | Range Host (IP yang bisa dipakai) | Broadcast | Gateway (IP Router) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Sekretariat** | 380 | **/23** | `10.98.0.0` | `255.255.254.0` | `10.98.0.1` - `10.98.1.254` | `10.98.1.255` | `10.98.0.1` |
| **B. Kurikulum** | 220 | **/24** | `10.98.2.0` | `255.255.255.0` | `10.98.2.1` - `10.98.2.254` | `10.98.2.255` | `10.98.2.1` |
| **B. Guru & Tendik** | 95 | **/25** | `10.98.3.0` | `255.255.255.128` | `10.98.3.1` - `10.98.3.126` | `10.98.3.127` | `10.98.3.1` |
| **B. Sarana Prasarana** | 45 | **/26** | `10.98.3.128` | `255.255.255.192` | `10.98.3.129` - `10.98.3.190` | `10.98.3.191` | `10.98.3.129` |
| **B. Pengawas Sekolah** | 18 | **/27** | `10.98.3.192` | `255.255.255.224` | `10.98.3.193` - `10.98.3.222` | `10.98.3.223` | `10.98.3.193` |
| **Server & Admin** | 6 | **/29** | `10.98.3.224` | `255.255.255.248` | `10.98.3.225` - `10.98.3.230` | `10.98.3.231` | `10.98.3.225` |
| **Link WAN (Pusat-Cabang)** | 2 | **/30** | `10.98.3.232` | `255.255.255.252` | `10.98.3.233` - `10.98.3.234` | `10.98.3.235` | (N/A) |

---

## 2. Perhitungan CIDR (Supernetting)

Untuk efisiensi *routing*, semua 5 jaringan LAN di Kantor Pusat diagregasi (di-supernet) menjadi satu rute ringkas.

| Supernet (Agregat) | Mask | Prefix | Range Host (Total) | Broadcast | Jaringan VLSM yang Diagregasi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`10.98.0.0`** | `255.255.252.0` | **/22** | `10.98.0.1` - `10.98.3.254` | `10.98.3.255` | <ul><li>Sekretariat (/23)</li><li>Kurikulum (/24)</li><li>Guru & Tendik (/25)</li><li>Sarana Prasarana (/26)</li><li>Server & Admin (/29)</li></ul> |

---

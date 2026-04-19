> **⚠️ OGohlantirish:** Bu dastur faqat **o'z tarmog'ingizda** sinov va ta'lim maqsadlarida ishlatilishi kerak. Boshqalarning tarmog'ida ruxsatsiz foydalanish qonuniy javobgarlikka olib keladi!

---

## 📋 Tavsif

**IP Zabt Etish** - tarmoqdagi band IP manzillarni zabt etish uchun mo'ljallangan professional Python dasturi. Dastur zamonaviy WPA2/WPA3 himoyalangan tarmoqlarda ham ishlaydigan ikkita kuchli rejimga ega:

- **📡 ARP Flooding Mode** - WPA/WPA2 tarmoqlari uchun (200+ paket/soniya)
- **⚡ Deauthentication Mode** - WPA2/WPA3 tarmoqlari uchun (802.11 deauth hujumi)

---

## ✨ Asosiy Xususiyatlar

| Xususiyat | Tavsif | WPA2 | WPA3 |
|-----------|--------|------|------|
| **ARP Flooding** | 200 paket/s tezlikda ARP spoofing | ✅ | ❌ |
| **Deauth Attack** | Qurilmani tarmoqdaj chiqarish | ✅ | ✅ |
| **Auto IP Config** | Hujumdan keyin avtomatik IP o'rnatish | ✅ | ✅ |
| **Gratuitous ARP** | Tarmoqga o'z egalikni e'lon qilish | ✅ | ✅ |
| **Real-time Log** | Jarayonni real vaqtda kuzatish | ✅ | ✅ |
| **Multi-threading** | GUI ni bloklamaydigan ishchi jarayonlar | ✅ | ✅ |

---

## 🖥️ Tizim Talablari

### 📀 Operatsion Tizim
- ✅ Windows 10 (64-bit)
- ✅ Windows 11 (64-bit)

### 📦 Dasturiy Ta'minot

| Komponent | Versiya | O'rnatish |
|-----------|---------|-----------|
| **Python** | 3.8+ | [python.org](https://www.python.org/) |
| **Npcap** | Latest | [npcap.com](https://npcap.com/) |
| **Scapy** | 2.4.5+ | `pip install scapy` |
| **PyQt6** | 6.0+ | `pip install PyQt6` |

### 🔧 Hardware Talablari
- **Administrator huquqlari** (majburiy)
- **Wi-Fi Adapter** (Deauth rejimi uchun, monitor mode qo'llab-quvvatlashi kerak)

![ARP](image.png)
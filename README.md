# Gömülü Yazılım ve Donanım Temelleri (Embedded 101)

Bu depo; sayısal mantık, elektriksel sinyaller ve gömülü C temellerinden başlayarak mikrodenetleyici mimarisi, haberleşme protokolleri, kesmeler, zamanlayıcılar ve donanımsal hata ayıklama konularını adım adım ele alan modüler bir gömülü sistemler başvuru kaynağıdır.

---

## 📌 Konular ve Başvuru Notları

Her doküman; konunun teorik altyapısını, mikrodenetleyici ve donanım yazmaçları (register) üzerindeki gerçek karşılıklarını ve pratik mühendislik senaryolarını içerir:

| # | Konu Başlığı | Kapsam | Doküman |
|:---:|---|---|---|
| **1** | **Bit, Byte ve Sayı Sistemleri** | Binary, Decimal, Hexadecimal, bit maskeleme ve kaydırma işlemleri | [01_bit_byte_sayi_sistemleri.md](notes/01_bit_byte_sayi_sistemleri.md) |
| **2** | **Lojik Kapılar** | AND, OR, NOT, XOR kapıları, doğruluk tabloları ve donanım mantığı | [02_lojik_kapilar.md](notes/02_lojik_kapilar.md) |
| **3** | **Elektriksel Sinyaller** | HIGH/LOW, yükselen/düşen kenar, kare dalga, PWM ve STEP sinyalleri | [03_elektriksel_sinyaller.md](notes/03_elektriksel_sinyaller.md) |
| **4** | **Programlama Temelleri (Gömülü C)** | Veri tipleri, koşullu ifadeler, döngüler, fonksiyonlar ve diziler | [04_programlama_temelleri.md](notes/04_programlama_temelleri.md) |
| **5** | **Algoritma Kurma** | Problem analizi, durum geçişleri, akış diyagramları ve sözde kod | [05_algoritma_kurma.md](notes/05_algoritma_kurma.md) |
| **6** | **Geliştirme Ortamları ve İşletim Sistemleri** | IDE, VS Code, çapraz derleyici (cross-compiler), Linux ve Ubuntu | [06_gelistirme_ortamlari.md](notes/06_gelistirme_ortamlari.md) |
| **7** | **Mikrodenetleyici Mimarisi** | MCU, CPU, RAM, Flash, GPIO, register yapısı ve firmware kavramları | [07_mikrodenetleyici_mimarisi.md](notes/07_mikrodenetleyici_mimarisi.md) |
| **8** | **Haberleşme Protokolleri (UART, I2C, SPI)** | Seri haberleşme mimarileri, paket anatomisi, hız ve donanım farkları | [08_haberlesme_protokolleri.md](notes/08_haberlesme_protokolleri.md) |
| **9** | **Pointer ve Struct** | Bellek adresleri, pointer aritmetiği, referansla aktarım ve struct yapıları | [09_pointer_ve_struct.md](notes/09_pointer_ve_struct.md) |
| **10** | **Interrupt (Kesme)** | Polling vs. Interrupt, ISR tasarımı, `volatile` ve kritik bölge kavramları | [10_interrupt_kesme.md](notes/10_interrupt_kesme.md) |
| **11** | **Timer ve Zamanlama** | Donanım zamanlayıcıları (PSC/ARR), `millis`, PWM ve bloklamayan kod | [11_timer_ve_zamanlama.md](notes/11_timer_ve_zamanlama.md) |
| **12** | **Debug ve Datasheet Okuma** | SWD/JTAG, breakpoint, pin çoklama, Datasheet ve Reference Manual analizi | [12_debug_ve_datasheet.md](notes/12_debug_ve_datasheet.md) |

---

## 🗺️ Konu Yol Haritası

```mermaid
flowchart LR
    subgraph S1["1. Aşama: Sayısal & Elektriksel"]
        direction TB
        K1["1. Bit, Byte ve Sayı Sistemleri"] --> K2["2. Lojik Kapılar"]
        K2 --> K3["3. Elektriksel Sinyaller"]
    end

    subgraph S2["2. Aşama: Gömülü C & MCU"]
        direction TB
        K4["4. Programlama Temelleri (C)"] --> K5["5. Algoritma Kurma"]
        K5 --> K6["6. Geliştirme Ortamları & İS"]
        K6 --> K7["7. Mikrodenetleyici Mimarisi"]
    end

    subgraph S3["3. Aşama: Haberleşme & Zamanlama"]
        direction TB
        K8["8. Haberleşme (UART/I2C/SPI)"] --> K9["9. Pointer ve Struct"]
        K9 --> K10["10. Interrupt & volatile"]
        K10 --> K11["11. Timer ve PWM"]
    end

    subgraph S4["4. Aşama: Pratik"]
        direction TB
        K12["12. Debug & Datasheet"]
    end

    S1 --> S2 --> S3 --> S4
```

---

## 🗂️ Dizin Yapısı

```text
embedded101/
├── README.md                             # Konu dizini ve yol haritası
└── notes/                                # Konu bazlı modüler başvuru notları
    ├── 01_bit_byte_sayi_sistemleri.md
    ├── 02_lojik_kapilar.md
    ├── 03_elektriksel_sinyaller.md
    ├── 04_programlama_temelleri.md
    ├── 05_algoritma_kurma.md
    ├── 06_gelistirme_ortamlari.md
    ├── 07_mikrodenetleyici_mimarisi.md
    ├── 08_haberlesme_protokolleri.md
    ├── 09_pointer_ve_struct.md
    ├── 10_interrupt_kesme.md
    ├── 11_timer_ve_zamanlama.md
    └── 12_debug_ve_datasheet.md
```

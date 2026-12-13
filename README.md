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
| **13** | **Temel Elektronik** *(Konu 3'ten önce okunmalı)* | Ohm kanunu, gerilim bölücü, LED direnci, pin akım sınırları, ortak GND, pull-up seçimi, multimetre | [13_temel_elektronik.md](notes/13_temel_elektronik.md) |

---

## 🔧 Uygulama Köprüsü: [embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab)

Bu depo **teoriyi** anlatır, [embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab) ise aynı konuları gerçek kartlar üzerinde **uygulatır**. Önerilen çalışma döngüsü:

```text
  101 notunu oku / tekrar et  ──►  Lab projesini yap  ──►  Öğrendiğini 101 notuna geri yaz
          ▲                                                            │
          └────────────────────────────────────────────────────────────┘
```

Aşağıdaki tablo, ilk kart olan **ESP-WROOM-32** projelerini (P1–P12) 101 konularıyla eşleştirir. Diğer kartlar da aynı P1–P8 sırasını izler. Proje ayrıntıları: **[132 Proje Rehberi](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md)**.

| Lab Projesi (ESP32) | Uygulanan 101 Konuları | Eksik Teori (Planlı Not) |
| :--- | :--- | :--- |
| **P1** `01_gpio_blink_and_button` | [03](notes/03_elektriksel_sinyaller.md) pull-up, active-low · [06](notes/06_gelistirme_ortamlari.md) toolchain · [07](notes/07_mikrodenetleyici_mimarisi.md) GPIO modları · [09](notes/09_pointer_ve_struct.md) `gpio_config_t` · [13](notes/13_temel_elektronik.md) LED direnci, pin akımı | — |
| **P2** `02_gpio_interrupt_debounce` | [10](notes/10_interrupt_kesme.md) ISR, `volatile`, kritik bölge · [03](notes/03_elektriksel_sinyaller.md) kenar seçimi · [05](notes/05_algoritma_kurma.md) mod durum makinesi | Debounce ayrıntısı |
| **P3** `03_gptimer_ledc_breathe` | [11](notes/11_timer_ve_zamanlama.md) timer, PWM, bloklamayan kod · [03](notes/03_elektriksel_sinyaller.md) duty · [07](notes/07_mikrodenetleyici_mimarisi.md) alternatif fonksiyon | — |
| **P4** `04_uart_console_adc_meter` | [08](notes/08_haberlesme_protokolleri.md) UART · [04](notes/04_programlama_temelleri.md) dizi/tampon | ADC |
| **P5** `05_i2c_scan_bmp280_oled` | [08](notes/08_haberlesme_protokolleri.md) I2C adres, ACK, pull-up · [09](notes/09_pointer_ve_struct.md) struct · [12](notes/12_debug_ve_datasheet.md) datasheet | — |
| **P6** `06_spi_max7219_dot_matrix` | [08](notes/08_haberlesme_protokolleri.md) SPI · [01](notes/01_bit_byte_sayi_sistemleri.md) bit maskeleme · [12](notes/12_debug_ve_datasheet.md) register tablosu | — |
| **P7** `07_ledc_servo_angle_control` | [03](notes/03_elektriksel_sinyaller.md) darbe genişliği · [11](notes/11_timer_ve_zamanlama.md) PWM hesabı · [13](notes/13_temel_elektronik.md) ayrı besleme, ortak GND | — |
| **P8** `08_hcsr04_distance_matrix_bar` | [03](notes/03_elektriksel_sinyaller.md) darbe · [10](notes/10_interrupt_kesme.md) kenar kesmesi · [11](notes/11_timer_ve_zamanlama.md) süre ölçümü · [13](notes/13_temel_elektronik.md) gerilim bölücü | — |
| **P9** `09_freertos_queue_sensor_hub` | [10](notes/10_interrupt_kesme.md) kritik bölge, yarış durumu · [09](notes/09_pointer_ve_struct.md) mesaj struct'ı | RTOS temelleri |
| **P10** `10_rover_motor_drive_basics` | [02](notes/02_lojik_kapilar.md) H-köprü yön mantığı · [11](notes/11_timer_ve_zamanlama.md) PWM · [13](notes/13_temel_elektronik.md) pil ölçümü | Motor, H-köprü ve güç beslemesi |
| **P11** `11_wifi_rover_teleop_dashboard` | [05](notes/05_algoritma_kurma.md) failsafe akışı · [04](notes/04_programlama_temelleri.md) | — |
| **P12** `12_autonomous_obstacle_avoider` | [05](notes/05_algoritma_kurma.md) durum makinesi · [10](notes/10_interrupt_kesme.md) · [11](notes/11_timer_ve_zamanlama.md) | RTOS temelleri |

> **Planlı yeni notlar:** ADC, RTOS temelleri (görev, kuyruk, mutex), motor/H-köprü ve güç beslemesi. Her biri ilgili lab projesine gelinmeden önce yazılacaktır.

---

## 🗺️ Konu Yol Haritası

```mermaid
flowchart LR
    subgraph S1["1. Aşama: Sayısal & Elektriksel"]
        direction TB
        K13["13. Temel Elektronik"] --> K1["1. Bit, Byte ve Sayı Sistemleri"]
        K1 --> K2["2. Lojik Kapılar"]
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
    ├── 12_debug_ve_datasheet.md
    └── 13_temel_elektronik.md
```

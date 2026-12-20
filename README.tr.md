# Gömülü Yazılım ve Donanım Temelleri (Embedded 101)

[English](README.md) · **Türkçe**

Bu depo; sayısal mantık, temel elektronik ve elektriksel sinyallerden başlayıp gömülü C, mikrodenetleyici mimarisi, kesmeler, zamanlayıcılar, ADC, haberleşme protokolleri, hata ayıklama, RTOS ve motor/güç tasarımına kadar uzanan konuları adım adım ele alan modüler bir gömülü sistemler başvuru kaynağıdır.

---

## 📌 Konular ve Başvuru Notları

Her doküman; konunun teorik altyapısını, mikrodenetleyici ve donanım yazmaçları (register) üzerindeki gerçek karşılıklarını ve pratik mühendislik senaryolarını içerir. Konular **önerilen öğrenme sırasıyla** numaralandırılmıştır:

| # | Konu Başlığı | Kapsam | Doküman |
|:---:|---|---|---|
| **1** | **Bit, Byte ve Sayı Sistemleri** | Binary, Decimal, Hexadecimal, bit maskeleme ve kaydırma işlemleri | [01_bit_byte_sayi_sistemleri.md](notes/01_bit_byte_sayi_sistemleri.md) |
| **2** | **Lojik Kapılar** | AND, OR, NOT, XOR kapıları, doğruluk tabloları ve donanım mantığı | [02_lojik_kapilar.md](notes/02_lojik_kapilar.md) |
| **3** | **Temel Elektronik** | Ohm kanunu, gerilim bölücü, LED direnci, pin akım sınırları, ortak GND, pull-up seçimi, multimetre | [03_temel_elektronik.md](notes/03_temel_elektronik.md) |
| **4** | **Elektriksel Sinyaller** | HIGH/LOW, yükselen/düşen kenar, kare dalga, PWM ve STEP sinyalleri | [04_elektriksel_sinyaller.md](notes/04_elektriksel_sinyaller.md) |
| **5** | **Programlama Temelleri (Gömülü C)** | Veri tipleri, koşullu ifadeler, döngüler, fonksiyonlar ve diziler | [05_programlama_temelleri.md](notes/05_programlama_temelleri.md) |
| **6** | **Algoritma Kurma** | Problem analizi, durum geçişleri, akış diyagramları ve sözde kod | [06_algoritma_kurma.md](notes/06_algoritma_kurma.md) |
| **7** | **Geliştirme Ortamları ve İşletim Sistemleri** | IDE, VS Code, çapraz derleyici (cross-compiler), Linux ve Ubuntu | [07_gelistirme_ortamlari.md](notes/07_gelistirme_ortamlari.md) |
| **8** | **Mikrodenetleyici Mimarisi** | MCU, CPU, RAM, Flash, GPIO, register yapısı ve firmware kavramları | [08_mikrodenetleyici_mimarisi.md](notes/08_mikrodenetleyici_mimarisi.md) |
| **9** | **Pointer ve Struct** | Bellek adresleri, pointer aritmetiği, referansla aktarım ve struct yapıları | [09_pointer_ve_struct.md](notes/09_pointer_ve_struct.md) |
| **10** | **Interrupt (Kesme)** | Polling vs. Interrupt, ISR tasarımı, `volatile`, kritik bölge ve debounce | [10_interrupt_kesme.md](notes/10_interrupt_kesme.md) |
| **11** | **Timer ve Zamanlama** | Donanım zamanlayıcıları (PSC/ARR), `millis` ve taşması, PWM ve bloklamayan kod | [11_timer_ve_zamanlama.md](notes/11_timer_ve_zamanlama.md) |
| **12** | **ADC ve Analog Okuma** | Çözünürlük, referans gerilimi, Nyquist, kaynak empedansı, filtreleme, ESP32 ADC tuzakları | [12_adc_analog_okuma.md](notes/12_adc_analog_okuma.md) |
| **13** | **Haberleşme Protokolleri (UART, I2C, SPI)** | Seri haberleşme mimarileri, paket anatomisi, I2C adres çakışması ve hat tasarımı | [13_haberlesme_protokolleri.md](notes/13_haberlesme_protokolleri.md) |
| **14** | **Debug ve Datasheet Okuma** | SWD/JTAG, breakpoint, pin çoklama, Datasheet ve Reference Manual analizi | [14_debug_ve_datasheet.md](notes/14_debug_ve_datasheet.md) |
| **15** | **RTOS Temelleri (FreeRTOS)** | Görev, zamanlayıcı, öncelik, kuyruk, mutex/semafor, priority inversion, ESP32 ayrıntıları | [15_rtos_temelleri.md](notes/15_rtos_temelleri.md) |
| **16** | **DC Motor, H-Köprü ve Güç Tasarımı** | Motor davranışı, H-köprü, PWM ile hız, motor sürücüleri, güç bütçesi, regülatör, brown-out | [16_motor_hkopru_guc.md](notes/16_motor_hkopru_guc.md) |

> ℹ️ **Numaralandırma değişikliği (2026-12-13):** Konular öğrenme sırasına göre yeniden numaralandırıldı. Eski → yeni: 3 → 4, 4 → 5, 5 → 6, 6 → 7, 7 → 8, 8 → 13, 12 → 14. Konu 3, 12, 15 ve 16 yeni eklendi. `.sinavlar/` altındaki eski sınav kayıtlarında geçen konu numaraları **eski** numaralandırmaya göredir.

---

## 🔧 Uygulama Köprüsü: [embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab)

Bu depo **teoriyi** anlatır, [embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab) ise aynı konuları gerçek kartlar üzerinde **uygulatır**. Önerilen çalışma döngüsü:

> 🤖 Yapay zeka varken kodu neden kendin yazıyorsun? → [Yapay Zeka Devrinde Gömülü Kodu Kendin Yazmak](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/yapay_zeka_devrinde_gomulu_kod.md)

```text
  101 notunu oku / tekrar et  ──►  Lab projesini yap  ──►  Öğrendiğini 101 notuna geri yaz
          ▲                                                            │
          └────────────────────────────────────────────────────────────┘
```

Aşağıdaki tablo, ilk kart olan **ESP-WROOM-32** projelerini (P1–P12) 101 konularıyla eşleştirir. Diğer kartlar da aynı P1–P8 sırasını izler. Proje ayrıntıları: **[132 Proje Rehberi](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md)**.

| Lab Projesi (ESP32) | Uygulanan 101 Konuları | Eksik Teori |
| :--- | :--- | :--- |
| **P1** `01_gpio_blink_and_button` | [04](notes/04_elektriksel_sinyaller.md) pull-up, active-low · [07](notes/07_gelistirme_ortamlari.md) toolchain · [08](notes/08_mikrodenetleyici_mimarisi.md) GPIO modları · [09](notes/09_pointer_ve_struct.md) `gpio_config_t` · [03](notes/03_temel_elektronik.md) LED direnci, pin akımı | — |
| **P2** `02_gpio_interrupt_debounce` | [10](notes/10_interrupt_kesme.md) ISR, `volatile`, kritik bölge · [04](notes/04_elektriksel_sinyaller.md) kenar seçimi · [06](notes/06_algoritma_kurma.md) mod durum makinesi · [10.5](notes/10_interrupt_kesme.md) debounce | — |
| **P3** `03_gptimer_ledc_breathe` | [11](notes/11_timer_ve_zamanlama.md) timer, PWM, bloklamayan kod · [04](notes/04_elektriksel_sinyaller.md) duty · [08](notes/08_mikrodenetleyici_mimarisi.md) alternatif fonksiyon | — |
| **P4** `04_uart_console_adc_meter` | [13](notes/13_haberlesme_protokolleri.md) UART · [05](notes/05_programlama_temelleri.md) dizi/tampon · [12](notes/12_adc_analog_okuma.md) ADC, kalibrasyon | — |
| **P5** `05_i2c_scan_bmp280_oled` | [13](notes/13_haberlesme_protokolleri.md) I2C adres, ACK, pull-up · [09](notes/09_pointer_ve_struct.md) struct · [14](notes/14_debug_ve_datasheet.md) datasheet · [13.7](notes/13_haberlesme_protokolleri.md) adres çakışması | — |
| **P6** `06_spi_max7219_dot_matrix` | [13](notes/13_haberlesme_protokolleri.md) SPI · [01](notes/01_bit_byte_sayi_sistemleri.md) bit maskeleme · [14](notes/14_debug_ve_datasheet.md) register tablosu | — |
| **P7** `07_ledc_servo_angle_control` | [04](notes/04_elektriksel_sinyaller.md) darbe genişliği · [11](notes/11_timer_ve_zamanlama.md) PWM hesabı · [03](notes/03_temel_elektronik.md) ayrı besleme, ortak GND | — |
| **P8** `08_hcsr04_distance_matrix_bar` | [04](notes/04_elektriksel_sinyaller.md) darbe · [10](notes/10_interrupt_kesme.md) kenar kesmesi · [11](notes/11_timer_ve_zamanlama.md) süre ölçümü · [03](notes/03_temel_elektronik.md) gerilim bölücü | — |
| **P9** `09_freertos_queue_sensor_hub` | [10](notes/10_interrupt_kesme.md) kritik bölge, yarış durumu · [09](notes/09_pointer_ve_struct.md) mesaj struct'ı · [15](notes/15_rtos_temelleri.md) görev, kuyruk, mutex | — |
| **P10** `10_rover_motor_drive_basics` | [02](notes/02_lojik_kapilar.md) H-köprü yön mantığı · [11](notes/11_timer_ve_zamanlama.md) PWM · [03](notes/03_temel_elektronik.md) pil ölçümü · [16](notes/16_motor_hkopru_guc.md) H-köprü, PWM, güç · [12](notes/12_adc_analog_okuma.md) pil ölçümü | — |
| **P11** `11_wifi_rover_teleop_dashboard` | [06](notes/06_algoritma_kurma.md) failsafe akışı · [05](notes/05_programlama_temelleri.md) · [12.7](notes/12_adc_analog_okuma.md) Wi-Fi + ADC1 · [16](notes/16_motor_hkopru_guc.md) failsafe fren | — |
| **P12** `12_autonomous_obstacle_avoider` | [06](notes/06_algoritma_kurma.md) durum makinesi · [10](notes/10_interrupt_kesme.md) · [11](notes/11_timer_ve_zamanlama.md) · [15](notes/15_rtos_temelleri.md) görev öncelikleri · [16](notes/16_motor_hkopru_guc.md) tank sürüşü | — |

> ✅ Tüm lab projelerinin ihtiyaç duyduğu teori notları mevcut. Lab ilerledikçe yeni ihtiyaçlar bu tabloya eklenir.

## 🗺️ Konu Yol Haritası

```mermaid
flowchart LR
    subgraph S1["1. Aşama: Sayısal & Elektriksel"]
        direction TB
        K1["1. Bit, Byte ve Sayı Sistemleri"] --> K2["2. Lojik Kapılar"]
        K2 --> K3["3. Temel Elektronik"]
        K3 --> K4["4. Elektriksel Sinyaller"]
    end

    subgraph S2["2. Aşama: Gömülü C & MCU"]
        direction TB
        K5["5. Programlama Temelleri (C)"] --> K6["6. Algoritma Kurma"]
        K6 --> K7["7. Geliştirme Ortamları & İS"]
        K7 --> K8["8. Mikrodenetleyici Mimarisi"]
        K8 --> K9["9. Pointer ve Struct"]
    end

    subgraph S3["3. Aşama: Çevre Birimleri"]
        direction TB
        K10["10. Interrupt & volatile"] --> K11["11. Timer ve PWM"]
        K11 --> K12["12. ADC"]
        K12 --> K13["13. Haberleşme (UART/I2C/SPI)"]
    end

    subgraph S4["4. Aşama: Sistem & Pratik"]
        direction TB
        K14["14. Debug & Datasheet"] --> K15["15. RTOS Temelleri"]
        K15 --> K16["16. Motor, H-Köprü & Güç"]
    end

    S1 --> S2 --> S3 --> S4
```

> 💡 Bu sıra, [embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab) projelerinin sırasıyla örtüşür: P1 GPIO (3–8) → P2 Kesme (10) → P3 Timer (11) → P4 UART + ADC (12–13) → P5–P6 I2C/SPI (13) → P9 RTOS (15) → P10 Rover (16).

---

## 🗂️ Dizin Yapısı

```text
embedded101/
├── README.md                             # Konu dizini ve yol haritası (İngilizce)
├── README.tr.md                          # Konu dizini ve yol haritası (Türkçe)
└── notes/                                # Konu bazlı modüler başvuru notları
    ├── 01_bit_byte_sayi_sistemleri.md
    ├── 02_lojik_kapilar.md
    ├── 03_temel_elektronik.md
    ├── 04_elektriksel_sinyaller.md
    ├── 05_programlama_temelleri.md
    ├── 06_algoritma_kurma.md
    ├── 07_gelistirme_ortamlari.md
    ├── 08_mikrodenetleyici_mimarisi.md
    ├── 09_pointer_ve_struct.md
    ├── 10_interrupt_kesme.md
    ├── 11_timer_ve_zamanlama.md
    ├── 12_adc_analog_okuma.md
    ├── 13_haberlesme_protokolleri.md
    ├── 14_debug_ve_datasheet.md
    ├── 15_rtos_temelleri.md
    └── 16_motor_hkopru_guc.md
```

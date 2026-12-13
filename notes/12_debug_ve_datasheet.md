# 12. Konu: Debug (Hata Ayıklama) ve Datasheet / Register Okuma

Bu doküman; Gömülü sistemlerde Log tabanlı debug (`printf`) ile Donanımsal Debugger (SWD/JTAG) farkını, Breakpoint ve Adımlama (Step Over/Into) mekanizmalarını, Datasheet ile Reference Manual arasındaki farkları, Pin Çoklama (Alternate Function) yapısını ve Register tablolarından adres/bit maskeleme analizini içerir.

---

## 12.1 Hata Ayıklama Yöntemleri: Log/Serial (`printf`) vs. Donanımsal Debugger (SWD/JTAG)

- **Log Tabanlı Debug (`printf` / Serial Monitor):**
  - UART veya USB üzerinden seri hatta metin basarak yazılımın akışını izleme yöntemidir.
  - **Zamanlama Bozumu (Timing Overhead):** UART seri olarak bit bit veri gönderir. $115200\text{ baud}$ hızında $1$ bit $\approx 8.7\text{ }\mu\text{s}$ sürer. $1$ karakter ($10$ bit) yaklaşık $87\text{ }\mu\text{s}$ gerektirir. $15$–$20$ karakterlik bir log mesajı $1.5\text{ ms}$'nin üzerinde süre tüketir. Bu süre, mikrosaniyeler seviyesinde koşan Timer kesmelerini (ISR) ve gerçek zamanlı kontrol döngülerini altüst eder (*Heisenbug*).
  - **Kilitlenme Zaafı:** İşlemci `HardFault` alıp çöktüğünde UART mesajı basılamaz; hatanın kaynağı yakalanamaz.

- **Donanımsal Debugger (SWD / JTAG):**
  - Çekirdeğin içindeki donanımsal hata ayıklama birimine (ARM Cortex-M Debug Access Port) doğrudan bağlanır.
  - **SWD (Serial Wire Debug):** Yalnızca 2 hat kullanır (`SWDIO`: Veri, `SWCLK`: Saat).
  - **Canlı İzleme (Live Watch):** Koda fazladan hiçbir `printf` satırı yazmadan veya kod zamanlamasını değiştirmeden, debugger harici hat üzerinden işlemci çalışırken RAM'deki değişken adreslerini okuyabilir.

```text
  1) Log Tabanlı Debug (printf / UART — Zamanlama Bozar):
     [100us ISR] -> [printf: ~1500us UART Meşgul!] -> Sonraki 14 Timer kesmesi ÇAKIŞIR!

  2) Donanımsal Debugger (SWD — Sıfır Zamanlama Müdahalesi):
     +-------------+  SWDIO / SWCLK   +-----------------------------+
     | PC Debugger |<================>| Cortex-M Debug Access Port  |
     | (Live Watch)|                  | (RAM & Register'ları Okur)  |
     +-------------+                  +-----------------------------+
                                      (CPU kendi zamanında kesintisiz koşar!)
```

### Soru - Cevap ve Hata Analizi
> **Soru:** Hata ayıklarken `printf` kullanılırsa yazılım kodunda ve zamanlamasında ne gibi etkiler oluşur; donanımsal debugger (SWD) kullanıldığında koda dokunmak gerekir mi?  
> **Öğrenci Yanıtı:** `printf` kullanırsak kodun kesmelerine zaman ayırmak gerekecektir (zamanlamayı bozar), ama SWD kullanırsak kodun zamanlamasında hiçbir değişiklik yapmamıza gerek kalmaz.  
> **Değerlendirme:** Doğru.

---

## 12.2 Debug Mekanizmaları: Breakpoint, Step Over, Step Into ve Watch

1. **Breakpoint (Kesme Noktası):** İlgili kod satırında işlemcinin saat darbelerini donanımsal olarak durdurur (`Halt`). İşlemci durduğunda tüm CPU register'ları (`R0-R15`), RAM bellek ve çevre birimi durumları incelenebilir.
2. **Step Into (İçine Gir):** Bulunulan satırda bir fonksiyon çağrısı varsa (örn: `kalibre_et()`), o fonksiyonun gövdesine atlar ve içeride satır satır ilerler.
3. **Step Over (Üzerinden Geç):** Bulunulan satırdaki fonksiyon çağrısını tek hamlede arka planda çalıştırıp tamamlar ve mevcut dosyadaki bir sonraki satıra geçer.
4. **Watch Window (Değişken Takibi):** RAM'deki değişkenlerin anlık değerlerini listelemek ve izlemek için kullanılır.

```text
  Breakpoint (Halt) anında Step Over vs Step Into:
    10: ham_veri = adc_oku();
  ▶ 11: sicaklik = kalibre_et(ham_veri);   <-- [Breakpoint: CPU Burada Durdu]
    12: if (sicaklik > 50) ...
         |
         +--- Step Over ---> Tek hamlede çalışır, doğrudan 12. satıra iner.
         |
         +--- Step Into ---> kalibre_et() fonksiyonunun içine girip satır satır ilerler.
```

### Soru - Cevap
> **Soru:** `float sicaklik = kalibre_et(ham_veri);` satırında durmuşken fonksiyonun iç hesaplamalarını görmek için hangi komut çalıştırılmalıdır? Diğer komuta basılırsa ne olur?  
> **Öğrenci Yanıtı:** `Step Into` kullanılmalıdır; eğer `Step Over` kullanılırsa o kısım atlanır (fonksiyon tek seferde çalışıp bir sonraki satırda durur).  
> **Değerlendirme:** Doğru.

---

## 12.3 Datasheet Anatomisi ve Pinout Okuma

- **Datasheet (Fiziksel & Elektriksel Kimlik):**
  - Çalışma voltajı sınırları ($V_{DD}$), pin başına maksimum akım ($I_{IO}$), toplam akım limiti, güç tüketimi ve sıcaklık aralıkları (**Absolute Maximum Ratings**).
  - Fiziksel kılıf tipleri ve bacak bağlantıları (Pinout).
- **Reference Manual (Yazılımsal & Mimari Kılavuz):**
  - Tüm dahili çevre birimlerinin (Timer, ADC, USART, SPI) çalışma mantığı.
  - Bütün kontrol ve durum yazmaçlarının (`Register`) adresleri, bit tanımları ve reset değerleri.
- **Pin Çoklama (Multiplexing / Alternate Function):**
  - Bacak sayısını optimize etmek için tek bir fiziksel pin birden fazla çevre birimine bağlanabilir (Örn: `PA9` hem GPIO, hem `USART1_TX`, hem `TIM1_CH2` olabilir).
  - Ancak bir fiziksel pin **aynı anda yalnızca tek bir fonksiyona** atanabilir.

```text
  Doküman Seçim Rehberi:
  - Datasheet        : Voltaj (VDD), Pin Akımı (I_IO), Sıcaklık, Kılıf ve Pinout
  - Reference Manual : Çevre Birimi Mimarisi, Register Adresleri ve Bit Tabloları

  Pin Çoklama (Alternate Function MUX — Örn: PA9 Bacağı):
    GPIO Çıkış (AF0)   ───\
    TIM1_CH2 PWM (AF1) ────[ Seçici MUX ]===> Fiziksel Pin (PA9)
    USART1_TX (AF7)    ───/    (Aynı anda yalnızca 1 işlev seçilebilir!)
```

### Soru - Cevap
> **Soru:** 1) GPIO maksimum akım sınırı ve çalışma voltajı için hangi dokümana bakılır? 2) `PA2` pini aynı anda hem buton okuma (GPIO) hem de UART TX olarak kullanılabilir mi?  
> **Öğrenci Yanıtı:** 1) Datasheet'e bakılmalıdır. 2) Hayır, sadece tek bir fonksiyon çalıştırılabilir; ya GPIO ya da UART olacaktır.  
> **Değerlendirme:** Doğru.

---

## 12.4 Register Tabloları Okuma ve Bit Maskeleme

Reference Manual'deki yazmaç tablolarında 4 temel unsur yer alır:
1. **Base Adres + Offset:** Fiziksel adres = $\text{Base} + \text{Offset}$. (Örn: `Base: 0x4001 2400`, `Offset: 0x08` $\to$ Adres: `0x4001 2408`).
2. **Reset Değeri:** Çipe elektrik verildiğinde veya reset atıldığında yazmaçtaki bitlerin başlangıç halidir (Örn: `0x0000 0000` tüm bitlerin `0` başladığını gösterir).
3. **Erişim Türü:** `rw` (Okunabilir / Yazılabilir), `r` (Salt Okunur - Durum Bayrakları).
4. **Bit Maskeleme Operatörleri:**
   - Biti `1` yapmak (Set): `YAZMAC |= (1 << BIT_NO);`
   - Biti `0` yapmak (Clear): `YAZMAC &= ~(1 << BIT_NO);`

```text
  Örnek Register Tablosu: TIMx_CR1 / ADC_CR2
  Fiziksel Adres = Base (0x4001 2400) + Offset (0x08) = 0x4001 2408
  Reset Değeri   = 0x0000 0000 (Enerji verildiğinde tüm bitler 0)

  Bit:  |  31 ... 2  |     1      |     0     |
        +------------+------------+-----------+
  Ad :  |  Reserved  |   CONT     |   ADON    |
  Erişim|     -      |    rw      |    rw     |  (rw: Okunabilir/Yazılabilir)
  Reset |   0...0    |     0      |     0     |  <-- Başlangıçta Kapalı (0)!
        +------------+------------+-----------+
                                        ^
             ADC_CR2 |= (1 << 0); ------+ (Diğer bitleri bozmadan Bit 0'ı 1 yap)
```

### Soru - Cevap ve Hata Analizi
> **Soru:** `TIMx_CR1` tablosunda `Reset Değeri: 0x0000 0000` ve `Bit 0: CEN` ($0$: sayaç durduruldu, $1$: sayaç başlatıldı) verilmiştir.  
> 1) Enerji verildiğinde sayaç saymaya başlar mı?  
> 2) `CEN` bitini `1` yapmak için hangi operatör kullanılır?  
> **Öğrenci Yanıtı:** 1) İlk aşamada "evet başlar" yanıtı verildi. `Reset Değeri: 0x0000 0000` olduğu, dolayısıyla `CEN` bitinin başlangıçta `0` olduğu ve sayacın durduğu rehberlikle açıklandı ve öğrenci tarafından "sayaç durur" olarak düzeltildi. 2) `|=` (OR) operatörü kullanılır.  
> **Değerlendirme:** Tam öğrenme sağlandı.

---

## 12.5 Bölüm Sonu Değerlendirme Testi (Endüstriyel Gaz Kaçak Dedektörü Senaryosu)

1. **Soru ($100\text{ }\mu\text{s}$ Timer Döngüsünde `printf` Hatası ve Çözümü):**
   - **Öğrenci Yanıtı:** 1) Mesajın gönderilmesi milisaniyeler alır; $100\text{ }\mu\text{s}$'de bir kesmeye girildiği için kesmeler çakışır ve sistem kilitlenir. 2) Donanımsal debugger ve SWD arayüzü kullanılmalıdır; SWD ile kodun zamanlaması bozulmaz. *(Tam puan)*
2. **Soru (Breakpoint Sonrası `Step Into` vs. `Step Over`):**
   - **Öğrenci Yanıtı:** 1) `Step Into` kullanılmalıdır. 2) `alarm_kontrol` içine girilmez, fonksiyon tek hamlede çalıştırılıp bir alt satırdaki `if` kısmında durulur. *(Tam puan)*
3. **Soru (Datasheet Seçimi ve Pin Çoklama Sınırı):**
   - **Öğrenci Yanıtı:** 1) Akım ve sıcaklık sınırları için Datasheet'e bakılmalıdır. 2) İkisi bir arada olamaz; bir pin aynı anda yalnızca 1 fonksiyon olarak çalışabilir. *(Tam puan)*
4. **Soru (`ADC_CR2` Base + Offset, Reset Değeri ve Bit İşlemi):**
   - **İlk Yanıt:** 1) `0x4001 2400` (Offset eklenmedi), 2) Bilinmiyor, 3) AND operatörü.
   - **Hata Analizi ve Rehberlik:**
     - $\text{Fiziksel Adres} = \text{Base} (0x4001\,2400) + \text{Offset} (0x08)$ formülü hatırlatıldı.
     - `Reset Değeri: 0x0000 0000` olduğu için başlangıçta `ADON = 0` olduğu gösterildi.
      - Biti `1` yapmak için OR (`X | 1 = 1`), `0` yapmak için AND (`X & 0 = 0`) olduğu hatırlatıldı.
   - **Öğrenci Düzeltmesi:** 1) `0x4001 2408`, 2) Kapalıdır, 3) `|=` (VEYA) operatörü kullanılmalıdır. *(Tam puan - Tam öğrenme doğrulandı)*

---

## 🔧 Uygulamada ([embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md))

- **Tüm projeler:** Pinout ve datasheet okuma.
- **ESP32 P5** `05_i2c_scan_bmp280_oled`: BMP280 datasheet'inden kalibrasyon ve dönüşüm formülü.
- **ESP32 P6** `06_spi_max7219_dot_matrix`: MAX7219 register tablosu (decode mode, intensity, scan limit, shutdown).

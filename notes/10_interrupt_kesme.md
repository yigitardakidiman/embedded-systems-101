# 10. Konu: Interrupt (Kesme) Mekanizması

Bu doküman; Polling (Sürekli Yoklama) ile Interrupt (Donanımsal Kesme) farkını, ISR (Interrupt Service Routine) yazım kurallarını, Bayrak (Flag) mimarisini, `volatile` anahtar kelimesinin derleyici optimizasyonu üzerindeki etkisini, `volatile` ile atomiklik arasındaki farkı (yarış durumu ve kritik bölge), buton debounce yöntemlerini ve gömülü sistemlerde kesme kullanım alanlarını içerir.

---

## 10.1 Polling (Sürekli Yoklama) vs. Interrupt (Kesme)

- **Polling (Sürekli Yoklama):** İşlemcinin `while(1)` döngüsü içinde bir pini veya durumu sürekli kontrol etmesidir.
  - *Dezavantajı:* İşlemci zamanını boşa harcar ve işlemci uzun süren başka bir fonksiyonun içindeyken (örn: ekran çizimi) gelen anlık olayları **kaçırır**.
- **Interrupt (Donanımsal Kesme):** Harici bir pin (EXTI), zamanlayıcı (Timer) veya haberleşme birimi (UART/SPI/I2C) üzerinde bir olay gerçekleştiğinde, donanımın (NVIC) işlemciyi anında uyarmasıdır.
  - İşlemci elindeki işi (`main`) geçici olarak dondurur, **ISR (Kesme Fonksiyonu)** içine gidip acil görevi yapar ve `main` içinde tam kaldığı satırdan çalışmaya devam eder.

```text
  Polling (Sürekli Yoklama):
  main: [Ekran Çizimi (300ms) ........] -> [Buton Oku]  (Anlık sinyal bu arada KAÇTI!)

  Interrupt (Donanımsal Kesme):
  main: [Ekran Çizimi...] --(Kesme!)--+               +--> [Ekran Çizimi Devam...]
                                      |               |
  ISR :                               +-> [Acil Görev]+
```

```mermaid
sequenceDiagram
    participant HW as Donanım (EXTI / Timer)
    participant CPU as Ana Program (main)
    participant ISR as Kesme Fonksiyonu (ISR)

    Note over CPU: Normal while(1) akışı çalışıyor
    HW->>CPU: Kesme Sinyali (IRQ)!
    CPU->>CPU: Mevcut adresi Stack'e kaydet (Dondur)
    CPU->>ISR: ISR içine atla
    ISR->>ISR: Acil müdahale + bayrak = 1
    ISR-->>CPU: Kesmeden dön (RETI)
    Note over CPU: Kaldığı satırdan devam eder
```

### Soru - Cevap
> **Soru:** Bir endüstriyel pres makinesinde Lazer Güvenlik Sensörü ile Sıcaklık Göstergesi görevlerinden hangisi Interrupt, hangisi Polling ile yapılmalıdır?  
> **Öğrenci Cevabı:** Lazer için Interrupt yapmak daha iyi olur çünkü acil bir durumda hemen durması gerekir. Sıcaklık için Polling yapmak yeterli olacaktır.  
> **Değerlendirme:** Tamamen doğru.

---

## 10.2 ISR (Interrupt Service Routine) Mantığı ve Altın Kuralları

Kesme oluştuğunda donanımın otomatik olarak çağırdığı özel fonksiyona **ISR (Interrupt Service Routine)** denir (Örn: `EXTI0_IRQHandler`).

### ISR Yazmanın 3 Altın Mühendislik Kuralı
1. **Çok Kısa ve Hızlı Olmalıdır:** ISR çalışırken ana döngü (`main`) ve düşük öncelikli kesmeler durur.
2. **ISR İçinde ASLA `delay` Kullanılmaz:** ISR içinde bekleme yapmak tüm mikrodenetleyiciyi o süre boyunca kilitler (felç eder).
3. **Bayrak (Flag) Mimarisi Kullanılır:** ISR içinde yalnızca acil donanım müdahalesi yapılır ve bir bayrak değişkeni (`bayrak = 1;`) kaldırılır. Uzun süren işlemler (ekran güncelleme, SMS/Wi-Fi gönderimi) `main` döngüsü içinde bu bayrak kontrol edilerek yürütülür.

```mermaid
flowchart LR
    subgraph ISR_BOX["ISR (Mikrosaniyeler — Hızlı & Kısa)"]
        I1["Acil Donanım Müdahalesi\n(Örn: Motoru Durdur)"] --> I2["bayrak = 1;"]
    end

    subgraph MAIN_BOX["main() while(1) Döngüsü (Uzun İşler)"]
        M1{"if (bayrak == 1)"} -- "Evet" --> M2["Ekran Güncelle / Wi-Fi Gönder"]
        M2 --> M3["bayrak = 0;"]
    end

    I2 -. "Paylaşılan volatile bayrak" .-> M1
```

### Soru - Cevap
> **Soru:**  
> 1) ISR içinde `delay_ms(5000)` ve $3\text{ saniyelik}$ SMS gönderimi yapılmasının hatası nedir?  
> 2) Doğru mimaride (Flag yöntemiyle) işlemler nasıl ayrılmalıdır?  
> **Öğrenci Cevabı:**  
> 1) `delay` ve uzun işlemlerin ISR içerisinde yapılıyor olması hatadır (sistemi kilitler).  
> 2) ISR içinde `bayrak = 1` yapılabilir; SMS gönderme ya da uzun işlemler `main` içerisinde yapılmalıdır.  
> **Değerlendirme:** Tamamen doğru.

---

## 10.3 `volatile` Anahtar Kelimesi ve Kesme Kullanım Alanları

- **Derleyici Optimizasyonu Tuzağı:** Hem ISR'de değiştirilen hem de `main`'de okunan bir global değişkenin başına `volatile` yazılmazsa, derleyici döngü içinde değişkeni kimsenin değiştirmediğini varsayar. Değeri bir kez **CPU yazmacına (register)** yükler ve sonraki her `if` kontrolünde RAM yerine bu yazmaçtaki kopyaya bakar. Hatta kontrolü tamamen silebilir. ISR RAM'deki değeri değiştirse bile `main` bunu göremez.
- **`volatile` Çözümü:**
  ```c
  volatile uint8_t veri_geldi_mi = 0;
  ```
  Derleyiciye şunu söyler: *"Bu değişken senin bilmediğin bir yerden (ISR veya donanım) değişebilir; koddaki her okuma ve yazmayı gerçekten bellekten yap, yazmaçta tutup tekrar kullanma, silme."*

> ⚠️ **Terim Düzeltmesi: Yazmaç ≠ Önbellek.** Buradaki sorun **derleyicinin** değeri CPU yazmacında tutmasıdır. **Önbellek (cache)** ise donanımın RAM ile CPU arasına koyduğu ayrı bir bellektir. Cortex-M0/M3/M4 gibi çoğu mikrodenetleyicide veri önbelleği yoktur. Cortex-M7'de (örn. STM32H7) vardır ve DMA ile birlikte ayrı bir tutarlılık sorunu yaratır. **`volatile` donanım önbelleğini kapatmaz**; yalnızca derleyicinin ürettiği kodu etkiler.

> ⚠️ **`volatile` Neyi YAPMAZ:** İşlemi **atomik** (bölünmez) yapmaz ve kesmeleri engellemez. Bunun sonuçları bir sonraki bölümde (10.4).

```text
  volatile YOKSA (Optimizasyon Tuzağı):
    ISR  ---> [ RAM: bayrak = 1 ]          main() ---> [ CPU Register: 0 ] (Kördür!)
                                                        (RAM'e hiç bakmaz!)

  volatile VARSA (Doğru Davranış):
    ISR  ---> [ RAM: bayrak = 1 ] <====== Her döngüde RAM'den okur ====== main()
```
- **Temel Kesme Kaynakları:**
  1. **EXTI (Harici Pin Kesmesi):** Acil stop butonları, çarpışma sensörleri, enkoderler.
  2. **Haberleşme Kesmeleri (UART/I2C/SPI RX):** Veri paketi geldiği anda işlemciyi uyandırıp veriyi tampona alma.
  3. **Timer (Zamanlayıcı) Kesmeleri:** Belirli zaman aralıklarında (örn: her $1\text{ ms}$'de bir) periyodik görev çalıştırma.

### Soru - Cevap
> **Soru:** ISR içinde `1` yapılan bayrağın `main` içindeki `if` bloğunda hiç algılanmamasının sebebi ve çözümü nedir?  
> **Öğrenci Cevabı:** Değişkenin başına `volatile` ekleyip derleyiciye *"bu değişkeni önbelleğe alma çünkü senin haberin olmadan değişebilir"* dememiz gerekir.  
> **Değerlendirme:** Kusursuz.

> **Düzeltme (2026-12-13):** Çözüm (`volatile`) doğru, ancak kullanılan terim hatalı. Derleyici değişkeni **önbelleğe** değil **CPU yazmacına** alır. Önbellek ayrı bir donanımdır ve `volatile` onu etkilemez (bkz. yukarıdaki terim düzeltmesi).

---

## 10.4 `volatile` ≠ Atomik: Yarış Durumu (Race Condition) ve Kritik Bölge

`volatile` her erişimin bellekten yapılmasını garanti eder, ama bir işlemin **kesintisiz** yapılmasını garanti etmez. C'deki tek bir satır, işlemcide birden fazla komut olabilir ve kesme bu komutların **arasına** girebilir.

### 1. Oku-Değiştir-Yaz (Read-Modify-Write) Yarışı
```c
volatile uint32_t olay_sayaci = 0;

void EXTI0_IRQHandler(void) { olay_sayaci++; }   // ISR: sayacı artırır

int main(void) {
    while (1) {
        olay_sayaci--;   // main: bir olayı işledi, sayacı azaltır
    }
}
```
`olay_sayaci--` işlemci seviyesinde üç adımdır: **LDR** (RAM'den yazmaca oku) → **SUB** (yazmaçta azalt) → **STR** (RAM'e geri yaz).

```text
  Başlangıç: olay_sayaci = 5
  main : LDR r0 <- 5
                          --- KESME! ISR: 5 okur, 6 yazar ---
  main : SUB r0 = 4        (main hâlâ eski 5'ten hesaplıyor!)
  main : STR 4 -> RAM      Sonuç: 4   (Doğrusu 5 olmalıydı: +1 -1)
         => ISR'nin yaptığı artış KAYBOLDU (lost update)
```

### 2. Yırtık Okuma (Torn Read): Değişken İşlemcinin Kelime Boyundan Büyükse
- 8-bit AVR'de `uint16_t`, 32-bit Cortex-M'de `uint64_t` bir değişken **iki ayrı komutla** okunur. Kesme iki okuma arasına girerse alt yarım eski, üst yarım yeni değerden gelir. Ortaya hiç var olmamış bir sayı çıkar.
- Örnek (AVR, `volatile uint16_t ms`): Değer `0x00FF`'ten `0x0100`'e geçerken alt bayt `0xFF` okunur, kesme gelir, sonra üst bayt `0x01` okunur. Sonuç `0x01FF` olur: **256 ms ileri sıçrama**.

### 3. Çözüm: Kritik Bölge (Critical Section)
Paylaşılan değişkene dokunan kısa kod parçası çalışırken kesmeler geçici olarak kapatılır:
```c
uint32_t primask = __get_PRIMASK();  // Kesmeler zaten kapalı mıydı? Durumu sakla
__disable_irq();                     // Kritik bölge başı: kesmeler kapalı
olay_sayaci--;                       // Artık LDR-SUB-STR bölünemez
__set_PRIMASK(primask);              // Eski durumu geri yükle (iç içe kullanımda güvenli)
```
- **Kısa tut:** Kesmeler kapalıyken gelen olaylar bekler. Uzun kritik bölge, kesme gecikmesini (latency) artırır.
- **Doğrudan `__enable_irq()` yerine eski durumu geri yükle:** Kod zaten kesmelerin kapalı olduğu bir yerden çağrıldıysa yanlışlıkla açmamış olursun.
- AVR karşılığı: `ATOMIC_BLOCK(ATOMIC_RESTORESTATE) { ... }` (`<util/atomic.h>`). ESP32 / FreeRTOS karşılığı: `portENTER_CRITICAL()` / `taskENTER_CRITICAL()`.

### 4. Ne Zaman Kritik Bölge GEREKMEZ?
- Değişkeni yalnızca **bir taraf yazıyor, diğeri yalnızca okuyorsa** ve değişken işlemcinin tek komutta okuyup yazabildiği boyuttaysa (Cortex-M'de hizalı 8/16/32-bit, AVR'de 8-bit), `volatile` yeterlidir. Klasik `bayrak = 1` (ISR) → `if (bayrak)` (main) kalıbı budur.
- **Dikkat:** `main` bayrağı sıfırlıyorsa (`bayrak = 0;`) ve ISR bayrak hâlâ `1` iken tekrar tetiklenirse iki olay **tek olay gibi** görünür. Olayları saymak gerekiyorsa bayrak yerine sayaç kullanılır ve azaltma işlemi kritik bölgede yapılır.

```text
  volatile          → "Her seferinde gerçekten bellekten oku/yaz"   (derleyici sorunu)
  Kritik bölge      → "Bu birkaç komutun arasına kesme girmesin"     (eşzamanlılık sorunu)
  İkisi FARKLI sorunları çözer; paylaşılan sayaçlarda ikisi birlikte gerekir.
```

---

## 10.5 Buton Sıçraması (Bounce) ve Debounce

Mekanik bir butona basıldığında metal kontaklar birkaç milisaniye boyunca birbirine çarpıp ayrılır. Pin tek bir temiz kenar yerine **onlarca hızlı kenar** görür. Polling ile yavaş okunduğunda bu fark edilmeyebilir. Ama **kenar kesmesi** (EXTI) her sıçramada ayrı bir kesme üretir ve tek basış birden çok basış gibi sayılır.

```text
  İdeal:      3.3V ‾‾‾‾‾‾‾‾‾|______________________       (tek düşen kenar)
  Gerçek:     3.3V ‾‾‾‾‾‾‾‾‾|_|‾|_||‾|_|_____________     (1–10 ms boyunca sıçrama)
                            └── her biri bir kesme! ──┘
```

Sıçrama süresi butona göre değişir; tipik olarak **1–10 ms**, kötü butonlarda 20 ms'ye kadar çıkabilir.

### 1. Donanımsal Debounce
Pine bir RC filtresi (seri direnç + GND'ye kondansatör) konarak hızlı geçişler yumuşatılır. Gerekirse bir Schmitt tetikleyici girişle birlikte kullanılır. *(Envanterde kondansatör olmadığı için lab'da yazılım yöntemleri kullanılır.)*

### 2. Yazılımsal Debounce: Zaman Damgası Yöntemi (Kesme ile)
ISR, son kabul edilen basıştan bu yana yeterli süre geçmediyse yeni kenarı yok sayar:
```c
#define DEBOUNCE_MS 30
volatile uint32_t son_basis_ms = 0;
volatile uint8_t  buton_bayrak = 0;

void EXTI0_IRQHandler(void) {
    uint32_t simdi = HAL_GetTick();
    if ((uint32_t)(simdi - son_basis_ms) >= DEBOUNCE_MS) {   // Konu 11: taşmaya dayanıklı fark
        son_basis_ms = simdi;
        buton_bayrak = 1;                                     // Gerçek basış
    }
    // Süre dolmadıysa: sıçrama, yok say
}
```
- ✅ Basit, hızlı tepki verir (ilk kenarda kabul eder).
- ⚠️ Sıçramalar süresince ISR yine birçok kez çalışır; yalnızca sonuç süzülür.

### 3. Yazılımsal Debounce: Periyodik Örnekleme Yöntemi (Timer ile)
Buton kesmesi kullanılmaz. Bir timer kesmesi (Konu 11) her 5 ms'de bir pini okur ve son okumaları bir kaydırma yazmacında (Konu 1) biriktirir:
```c
// 5 ms'de bir çağrılır
static uint8_t gecmis = 0xFF;                 // Pull-up: bırakılmışken 1
gecmis = (gecmis << 1) | pin_oku();           // Yeni okumayı sağdan ekle
if (gecmis == 0x00) basili = 1;               // Son 8 okuma (40 ms) hep 0 → kesin basılı
if (gecmis == 0xFF) basili = 0;               // Son 8 okuma hep 1 → kesin bırakılmış
```
- ✅ Gürültüye çok dayanıklıdır, ISR fırtınası olmaz, birden çok butona kolayca genişler.
- ⚠️ Tepki süresi pencere kadar gecikir (burada ≈ 40 ms; insan için fark edilmez).

### 4. Kesmeyi Geçici Kapatma Yöntemi
İlk kenarda ISR butonun kesmesini kapatır ve bir timer başlatır. Timer süresi dolunca (ör. 30 ms) pin okunur ve kesme yeniden açılır. Sıçramalar süresince hiç kesme oluşmaz. RTOS'ta aynı iş, ISR'den bir göreve olay gönderilip görevin bekleyip pini tekrar okumasıyla yapılır (Konu 15).

> **Seçim:** Tek butonlu basit projelerde zaman damgası yeterlidir. Çok sayıda buton veya gürültülü ortam varsa periyodik örnekleme daha sağlamdır.

---

## 10.6 Konu Sonu Değerlendirme Testi (Otonom Fabrika Robotu - AGV Senaryosu)

1. **Soru ($300\text{ ms}$ Haritalama Yapan Robotta Çarpışma Sensörü):**
   - **Öğrenci Yanıtı:** Interrupt yapmak daha iyi olur; çünkü Polling hem verimsizdir hem de haritalama işlemi bitmeden cihaz durmaz, bu da robota veya çarptığı yere zarar verir. *(Tam puan)*
2. **Soru (ISR İçinde Motor Kesme ve $2\text{ Saniyelik}$ Wi-Fi Kaza Raporu):**
   - **Öğrenci Yanıtı:** Raporu ISR içinde göndermek kesmeyi gereksiz yere uzatır ve `main` işlemlerini kilitler. Flag kullanarak kaza raporu göndermeyi `main` içerisine taşımamız gerekir. *(Tam puan)*
3. **Soru (`______ uint8_t kaza_bayragi = 0;` Tanımlaması):**
   - **Öğrenci Yanıtı:** `volatile` yazmalıyız; çünkü yazmazsak compiler bu değişkeni önbelleğe alır ve değişken değiştiğinde program bunu anlamaz. *(Tam puan - 3/3 Hatasız)*

> **Düzeltme (2026-12-13):** Soru 3'te derleyicinin değişkeni "önbelleğe" değil **CPU yazmacına** aldığı belirtilmelidir. Ayrıca `volatile` tek başına yarış durumunu önlemez (bkz. 10.4).

---

## 🔧 Uygulamada ([embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md))

- **ESP32 P2** [`02_gpio_interrupt_debounce`](https://github.com/yigitardakidiman/embedded-systems-lab/tree/main/01_ESP_WROOM_32/01_beginner/02_gpio_interrupt_debounce) ✅: GPIO ISR, `IRAM_ATTR`, ISR → görev bayrak/kuyruk, zaman damgalı debounce (10.5).
- **ESP32 P8** `08_hcsr04_distance_matrix_bar`: Kenar kesmesiyle Echo süresi ölçme.
- **ESP32 P9** `09_freertos_queue_sensor_hub`: Paylaşılan veride yarış durumu, `mutex` / kritik bölge (10.4).

### 🔬 Uygulamadan: ESP-IDF'te kesme + debounce iskeleti (ESP32 P2, 2026-12-19)
- **Kurulum sırası:** `gpio_config_t`'de `.intr_type = GPIO_INTR_NEGEDGE` → `gpio_install_isr_service(0)` (programda bir kez, tüm GPIO kesmelerini dağıtır) → `gpio_isr_handler_add(pin, isr_adi, NULL)` (ISR adı **parantezsiz**: fonksiyonun adresi verilir).
- **`IRAM_ATTR`:** ISR flash yerine dahili RAM'de durur; flash meşgulken gelen kesme çökme yaratmaz.
- **ISR'de debounce:** `esp_timer_get_time()` (µs, `int64_t`) ile `simdi - son_basis >= 30000`. Zaman değişkenleri `int64_t`: `uint32_t` µs ≈ 71.6 dakikada taşar.
- **Bayrak = anahtar, sayaç değil:** `bayrak = 1;` doğru. `bayrak += 1;` iki hızlı basışta 2 olur ve `if (bayrak == 1)` onu kaçırır; `uint8_t` 256'da da sıfıra döner.
- **Gözlem:** P1'de 100 ms polling sıçramayı farkında olmadan süzüyordu; NEGEDGE kesmede ise basılı tutmak yeni kenar üretmediği için mod yalnızca bir kez değişir ([P2](https://github.com/yigitardakidiman/embedded-systems-lab/tree/main/01_ESP_WROOM_32/01_beginner/02_gpio_interrupt_debounce)).

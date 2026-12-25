# 11. Konu: Timer (Zamanlayıcı) ve Zamanlama Mimarisi

Bu doküman; Bloklayan (`delay`) ile Bloklamayan (`millis` / `HAL_GetTick`) kod mimarilerinin farkını, sistem sayacının taşmasını, Donanımsal Timer birimlerinin çalışma yapısını (`PSC`, `CNT`, `ARR`), Timer kesmelerini ve `CCR` yazmacı ile donanımsal PWM üretimini içerir.

---

## 11.1 Bloklayan (`delay`) vs. Bloklamayan (`millis` / `HAL_GetTick`) Kod Mantığı

- **Bloklayan Kod (`delay_ms` / `HAL_Delay`):** İşlemciyi belirtilen süre boyunca olduğu satırda hapseder. Bu süre zarfında `while(1)` içindeki diğer hiçbir görev (sensör okuma, buton kontrolü, haberleşme) çalışamaz.
- **Bloklamayan Kod (`millis()` / `HAL_GetTick()`):** Mikrodenetleyiciye enerji verildiğinden itibaren her $1\text{ ms}$'de bir artan sistem zamanlayıcısını referans alır:
  ```c
  if (su_anki_zaman - son_zaman >= 1000) {
      son_zaman = su_anki_zaman; // Yeni periyot için başlangıç zamanını sıfırla/güncelle
      gorevi_calistir();
  }
  ```
  İşlemci hiç bekleme yapmaz; süre dolmadıysa `if` bloğunu transit geçerek diğer görevleri yürütmeye devam eder.

```text
  Bloklayan Kod (delay_ms):
  Zaman:  0ms         500ms        1000ms       1500ms       2000ms
  CPU  :  [######### CPU KİLİTLİ (delay_ms) #########][Sensör][Ekran]...
          (Bu sırada buton ve sensörler tamamen cevapsızdır!)

  Bloklamayan Kod (millis / HAL_GetTick):
  Zaman:  0ms         500ms        1000ms       1500ms       2000ms
  CPU  :  [Buton][Sensör][Buton][Sensör][Buton][Ekran][Buton][Sensör]...
          (Her milisaniyede tüm görevler akıcı şekilde yürütülür!)
```

### Sayaç Taşması: Neden `simdi - son >= T` Doğru, `simdi >= son + T` Yanlış?
`HAL_GetTick()` / `millis()` değeri `uint32_t` türündedir ve en fazla $2^{32}-1$ olabilir. Her $1\text{ ms}$'de bir arttığı için yaklaşık **49.7 günde** taşar ve `0`'dan yeniden başlar. Cihaz haftalarca açık kalıyorsa bu mutlaka yaşanır.

- **Doğru kalıp (çıkarma):**
  ```c
  uint32_t simdi = HAL_GetTick();
  if ((uint32_t)(simdi - son) >= T) { son = simdi; gorevi_calistir(); }
  ```
  İşaretsiz (`unsigned`) çıkarma $2^{32}$ modunda yapılır. Sayaç taşmış olsa bile `simdi - son` her zaman **gerçekte geçen süreyi** verir.
- **Hatalı kalıp (toplama):**
  ```c
  if (simdi >= son + T) { ... } // YANLIŞ
  ```
  Taşmaya yakın bir anda `son + T` toplaması taşar ve küçük bir sayıya döner. Koşul hemen doğru çıkar, görev **erken** tetiklenir.

**Sayısal örnek** (`T = 1000`):

| Durum | `son` | `simdi` | `simdi >= son + T` | `simdi - son >= T` |
|---|---|---|---|---|
| Taşmadan hemen önce | `0xFFFFFF00` | `0xFFFFFF10` | `son + T` taşar ve `0x2E8` (744) olur, koşul **true** → 16 ms'de erken tetikleme ❌ | Fark 16, koşul **false** ✅ |
| Taşmadan sonra | `0xFFFFFF00` | `0x000002E8` | koşul true | Fark $744 + 256 = 1000$, koşul **true**, tam zamanında ✅ |

> **Kural:** Zaman değişkenleri (`simdi`, `son`, `T`) sayaçla aynı türde (`uint32_t`) olmalı ve karşılaştırma **her zaman fark üzerinden** yapılmalıdır. Daha dar bir tür (`uint16_t`) kullanılırsa integer promotion (bkz. Konu 1.9) yüzünden modüler aritmetik bozulur.

### Soru - Cevap
> **Soru:**  
> 1) Hasta başı monitöründe ekranı güncellemek için `delay_ms(2000)` kullanılırsa kalp atış sensörü ve tuşlara ne olur?  
> 2) `son_zaman = su_anki_zaman;` satırı unutulursa ne olur?  
> **Öğrenci Cevabı:**  
> 1) `delay` koyarsak $2000\text{ ms}$ boyunca başka hiçbir işlemi yapamayız, program sadece orada bekler.  
> 2) Eşitliği koymazsak süre sıfırlama işlemi yapılmaz; belirtilen süreden sonraki her zaman değişiminde `if` içerisine tekrar girer.  
> **Değerlendirme:** Kusursuz.

---

## 11.2 Donanımsal Timer Mimarisi: `PSC`, `CNT` ve `ARR`

Donanımsal Timer, CPU'dan bağımsız olarak arka planda kendi kendine sayan donanımsal kronometredir:
1. **PSC (Prescaler - Ön Bölücü):** Yüksek hızlı ana saati (örn: $72\text{ MHz}$) bölerek sayacın sayma hızını yavaşlatır. Donanım **`PSC + 1`**'e böler; `PSC = 0` bölme yok demektir:
   $$f_{\text{CNT}} = \frac{f_{\text{clock}}}{\text{PSC} + 1}$$
2. **CNT (Counter - Sayaç):** Bölünmüş saat darbeleriyle $0, 1, 2 \dots$ diye yukarı sayan yazmaç.
3. **ARR (Auto-Reload Register - Tavan / Periyot):** Sayaç `0`'dan `ARR`'ye kadar sayar, sonraki darbede `0`'a döner ve update (taşma) kesmesi üretir. Yani bir periyot **`ARR + 1`** sayımdır:
   $$f_{\text{kesme}} = \frac{f_{\text{clock}}}{(\text{PSC} + 1)\,(\text{ARR} + 1)}$$

> ⚠️ **"−1 Kuralı":** $N$'e bölmek istiyorsan yazmaca `N − 1` yazılır. 10 000'e bölmek için `PSC = 9999`, 5000 sayımlık periyot için `ARR = 4999`.

> ⚠️ **16-bit Sınırı:** STM32'de `PSC` her timer'da **16 bittir**. Bu yüzden en fazla `65535` olabilir ve en çok $65536$'ya böler. Çoğu timer'da `ARR` ve `CNT` de 16 bittir (TIM2/TIM5 gibi bazı timer'larda 32 bit). $72\text{ MHz}$'i tek adımda $72\,000$'e bölüp $1\text{ kHz}$ elde etmek **mümkün değildir**: `PSC = 71999` 16 bite sığmaz. Bölme işi PSC ile ARR arasında paylaştırılır.

**Hesap Yöntemi (72 MHz, 500 ms kesme):**
1. Toplam bölme: $72\,000\,000 \times 0.5\text{ s} = 36\,000\,000 = (\text{PSC}+1)(\text{ARR}+1)$
2. Sayacı okunabilir bir hıza indir: $(\text{PSC}+1) = 7200$ → `PSC = 7199` → $f_{\text{CNT}} = 10\text{ kHz}$ (her sayım $0.1\text{ ms}$)
3. Kalan: $(\text{ARR}+1) = 36\,000\,000 / 7200 = 5000$ → `ARR = 4999`
4. Kontrol: İkisi de $\le 65535$ ✅

```text
  Donanımsal Timer Blok Şeması:
  [f_clock: 72 MHz] ---> [÷ (PSC+1) = ÷7200] ---> [10 kHz (0.1 ms)] ---> [CNT: 0, 1, 2 ... 4999]
                         PSC yazmacı = 7199                                      |
                                                     CNT == ARR olduktan sonra <-+
                                                     sonraki darbede 0 + Update Kesmesi

  Sayıcı (CNT) Testere Dişi Grafiği (ARR = 4999 → 5000 sayım = 500 ms):
  ARR (4999) - - - - - /| - - - - - - /| - - - - - - /|
                      / |            / |            / |
    0       ─────────/  ▼───────────/  ▼───────────/  ▼──> Zaman
                     500 ms         1000 ms       1500 ms
                     (IRQ!)         (IRQ!)        (IRQ!)
```

### Soru - Cevap
> **Soru:** $72\text{ MHz}$ ($72\,000\,000\text{ Hz}$) ana saati `PSC` ile $72\,000$'e bölersek `CNT` kaç $\text{Hz}$ (kaç $\text{ms}$) ile sayar ve her $500\text{ ms}$'de bir kesme üretmek için `ARR` kaç yapılmalıdır?  
> **Öğrenci Cevabı:**  
> 1) $1000\text{ Hz}$ olur, bu da $1\text{ ms}$'ye denk gelir.  
> 2) `ARR = 500` yapmalıyız.  
> **Değerlendirme:** Tamamen doğru.

> **Düzeltme (2026-12-13):** Bu soru ve cevap iki noktada hatalıdır. (1) `PSC` 16 bitlik olduğu için en fazla `65535` olabilir; $72\,000$'e bölmek tek adımda mümkün değildir. (2) Donanım `ARR + 1` sayım yapar; 500 sayım için `ARR = 499` yazılmalıdır. Geçerli bir ayar: `PSC = 7199` ($10\text{ kHz}$), `ARR = 4999` → $500\text{ ms}$. Hesap yöntemi için yukarıdaki 11.2 bölümüne bakın.

---

## 11.3 Timer ile Donanımsal PWM Üretimi: `CCR` Yazmacı

Timer donanımı, **`ARR` (Periyot Tavanı)** ve **`CCR` (Capture/Compare Register - Karşılaştırma Yazmacı)** kullanarak CPU'yu hiç yormadan PWM üretir:
- **`CNT < CCR` iken:** Pin çıkışı **HIGH ($3.3\text{V}$)** tutulur.
- **`CNT >= CCR` iken:** Pin çıkışı **LOW ($0\text{V}$)** çekilir.
- **Görev Oranı (Duty Cycle) Formülü:** Bir periyot `ARR + 1` sayımdır ve pin `CCR` sayım boyunca HIGH kalır:
  $$\text{Duty (\%)} = \frac{\text{CCR}}{\text{ARR} + 1} \times 100 \quad \Longleftrightarrow \quad \text{CCR} = (\text{ARR} + 1) \times \frac{\text{Yüzde}}{100}$$
  - `CCR = 0` → %0 (sürekli LOW), `CCR ≥ ARR + 1` → %100 (sürekli HIGH).
  - **Pratik ipucu:** Yüzdeyi tam sayıyla kolay hesaplamak için `ARR + 1`'i yuvarlak bir sayı seç: 1000 adım için **`ARR = 999`**. Bu durumda %75 için `CCR = 750` olur.
- **PWM Frekansı:** $f_{\text{PWM}} = f_{\text{clock}} / ((\text{PSC}+1)(\text{ARR}+1))$. `CCR` yalnızca duty'yi değiştirir, frekansı değiştirmez.

```text
  CNT Sayacı ile Donanımsal PWM Oluşumu (Örn: ARR = 999 → 1000 sayım, CCR = 750 → %75 Duty):
  ARR (999)  - - - - - - - /| - - - - - - - /|
  CCR (750)  - - - - - /|  | - - - - - /|  |
                      / |  |          / |  |
    0        ────────/  |  ▼─────────/  |  ▼────> Zaman
                        |  |            |  |
  PWM Çıkış Pini:       |  |            |  |
  3.3V (HIGH) ███████████  ┌█████████████  ┌──   (CNT < CCR iken HIGH)
  0.0V (LOW)  ──────────┴──┴────────────┴──┴──   (CNT >= CCR iken LOW)
                        |<->|
                        %25 LOW
```

### Soru - Cevap ve Hata Analizi
> **Soru:** `ARR = 1000` iken $\%50$ ve $\%75$ Duty Cycle için hangi yazmaç kaça ayarlanmalıdır?  
> **Öğrenci İlk Yanıtı:** 1) `CCR = 50`, 2) `CCR = 25`.  
> **Hata Analizi ve Rehberlik:**  
> - Değiştirilmesi gereken yazmacın `ARR` değil **`CCR`** olduğu tespiti doğrudur.  
> - Ancak tavanımız `100` değil **`1000`**'dir ve `CCR` doğrudan HIGH kalma süresini belirler.  
> **Öğrenci Düzeltmesi:** 1) `500` yazmamız lazım. 2) `750` olmalıdır. *(Tamamen doğru)*

> **Düzeltme (2026-12-13):** `ARR = 1000` iken periyot 1001 sayımdır; `CCR = 500` gerçekte $500/1001 \approx \%49.95$ verir. Fark küçük ama formül `CCR / (ARR + 1)` olmalıdır. Tam %50 ve %75 için `ARR = 999` seçilip `CCR = 500` ve `CCR = 750` yazılır.

---

## 11.4 Konu Sonu Değerlendirme Testi (Bebek Küvözü Kontrol Kartı Senaryosu)

1. **Soru ($5000\text{ ms}$ Ekran Güncelleme ve Sürekli Solunum/Kalp Takibi):**
   - **Öğrenci Yanıtı:** 1) `delay` kullanırsak `delay` sırasında başka hiçbir işlem devam etmez. 2) `son_zaman = su_anki_zaman;` işlemin sıfırlanması (yeni periyot başlangıcı) için gereklidir. *(Tam puan)*
2. **Soru ($48\text{ MHz}$ Saat, $48\,000$ Bölücü ve $250\text{ ms}$ Kesme Hesabı):**
   - **Öğrenci Yanıtı:** 1) `CNT` $1000\text{ Hz}$ olur, o da $1\text{ ms}$ olur. 2) `ARR = 250` ayarlanmalıdır. *(Tam puan)*
3. **Soru (`ARR = 2000` İken $\%25$ ve $\%80$ Isıtıcı PWM Hesabı):**
   - **Yanıt ve Düzeltme:** $\%80$ için `CCR = 1600` ($2000 \times 0.80$) doğrudan doğru hesaplandı; $\%25$ için `1000` üzerinden düşünülen `250` değeri, `ARR = 2000` üzerinden **`CCR = 500`** olarak düzeltildi. *(Tamamlandı)*

> **Düzeltme (2026-12-13):**
> - **Soru 2:** $48\,000$'e bölmek için yazmaca `PSC = 47999` yazılır (16 bite sığar). 250 sayım için `ARR = 249` olmalıdır, `250` değil.
> - **Soru 3:** `ARR = 2000` iken periyot 2001 sayımdır. Tam %25 ve %80 için `ARR = 1999` seçilirse `CCR = 500` ve `CCR = 1600` doğru olur.

---

## 🔧 Uygulamada ([embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md))

- **ESP32 P3** [`03_gptimer_ledc_breathe`](https://github.com/yigitardakidiman/embedded-systems-lab/tree/main/01_ESP_WROOM_32/01_beginner/03_gptimer_ledc_breathe) ✅: `gptimer` çözünürlük/alarm hesabı (PSC/ARR mantığı), LEDC duty, bloklamayan kod.
- **ESP32 P7** `07_ledc_servo_angle_control`: Servo için 50 Hz PWM ve duty hesabı.
- **ESP32 P8** `08_hcsr04_distance_matrix_bar`: `esp_timer_get_time()` ile µs ölçüm ve sayaç farkı (taşma kuralı).
- **STM32 P3** `03_tim_psc_arr_ccr_pwm`: Bu nottaki PSC/ARR/CCR formüllerinin birebir donanım karşılığı.

### 🔬 Uygulamadan: ESP-IDF'te periyodik timer kesmesi (ESP32 P3, 2026-12-25)
- **PSC/ARR yerine doğrudan değer:** `resolution_hz = 1000000` (PSC = 79 karşılığı) ve `alarm_count = 10000` (ARR = 9999 karşılığı) → 10 ms. ESP-IDF'te +1/−1 hesabı yoktur.
- **Kurulum sırası:** `gptimer_new_timer` → `gptimer_register_event_callbacks` → `gptimer_set_alarm_action` → `gptimer_enable` → `gptimer_start`. Tekrarlaması için `auto_reload_on_alarm = true`.
- **İki ayrı timer:** LEDC'nin timer'ı PWM dalgasını üretir, GPTimer "bir adım at" der. Birbirlerinden bağımsızdırlar.
- **Uç kontrolünde `>=`:** Adım hedefi tam tutturmazsa (adım 7: 994 → 1001) `== 1000` hiç doğru olmaz ([P3](https://github.com/yigitardakidiman/embedded-systems-lab/tree/main/01_ESP_WROOM_32/01_beginner/03_gptimer_ledc_breathe)).

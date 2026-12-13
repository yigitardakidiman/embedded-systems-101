# 15. Konu: RTOS Temelleri (FreeRTOS)

Bu doküman; süper döngü (bare-metal) ile gerçek zamanlı işletim sistemi (RTOS) yaklaşımının farkını, görev (task) kavramını ve durumlarını, zamanlayıcının (scheduler) öncelik mantığını, `vTaskDelay` / `vTaskDelayUntil` farkını, görev başına stack yönetimini, kuyruk (queue) ile veri aktarımını, mutex ve semaforları, öncelik tersine dönmesi (priority inversion) ve kilitlenme (deadlock) gibi tehlikeleri ve ESP32'ye özgü FreeRTOS ayrıntılarını içerir.

> ℹ️ **Kayıt durumu:** Bu not eğitmen oturumundan önce başvuru kaynağı olarak yazıldı. Öğrenci soru-cevap kayıtları konu işlendiğinde eklenecek. Alıştırma cevapları açılır kutularda.

> 📌 **Ön koşul:** Konu 10 (Interrupt, `volatile`, kritik bölge) ve Konu 11 (bloklamayan kod). RTOS, bu iki konudaki sorunlara getirilmiş düzenli bir çözümdür.

---

## 15.1 Süper Döngü mü, RTOS mu?

**Süper döngü (bare-metal):** Bütün işler tek bir `while(1)` içinde sırayla yapılır. Zamanlama bloklamayan kodla (Konu 11), acil olaylar kesmelerle (Konu 10) yönetilir.

```c
while (1) {
    if (simdi - son_sensor >= 100)  sensor_oku();
    if (simdi - son_ekran   >= 500)  ekran_guncelle();
    if (bayrak_buton)                buton_isle();
    wifi_isle();   // ← Bu fonksiyon 300 ms sürerse herkes bekler!
}
```

- ✅ Basit, öngörülebilir, az bellek.
- ❌ Bir işin uzun sürmesi diğer her şeyi geciktirir. İş sayısı arttıkça zaman hesabı karmaşıklaşır.

**RTOS:** Her iş kendi sonsuz döngüsüne sahip ayrı bir **görev** olarak yazılır. **Zamanlayıcı (scheduler)** hangi görevin ne zaman çalışacağına karar verir.

| Ne zaman süper döngü yeter? | Ne zaman RTOS gerekir? |
| :--- | :--- |
| Birkaç basit iş, hepsi kısa | Uzun süren işler var (Wi-Fi, dosya, ekran) |
| Bellek çok kısıtlı (ör. MSP430G2: 512 B RAM) | Farklı aciliyette çok sayıda iş var |
| Zamanlama hesabı elle yönetilebilir | Kablosuz yığınlar (Wi-Fi/BLE) zaten bir RTOS gerektiriyor |

> 💡 **ESP32'de seçim yoktur:** ESP-IDF FreeRTOS üzerinde çalışır. `app_main` bile aslında bir görevdir.

---

## 15.2 Görev (Task), Durumlar ve Zamanlayıcı

Bir görev, kendi stack'i olan ve hiç geri dönmeyen bir fonksiyondur:

```c
void sensor_gorevi(void *arg) {
    while (1) {
        sensor_oku();
        vTaskDelay(pdMS_TO_TICKS(100));   // 100 ms boyunca CPU'yu bırak
    }
}

xTaskCreate(sensor_gorevi, "sensor", 3072, NULL, 5, NULL);
//          fonksiyon      ad        stack  arg  öncelik  tutamaç
```

**Görev durumları:**

```text
                  ┌──────────── Zamanlayıcı seçer ───────────┐
                  ▼                                          │
            [ RUNNING ] ── daha yüksek öncelikli hazır ──► [ READY ]
                  │                                          ▲
   vTaskDelay /   │                                          │ süre doldu /
   kuyruk boş /   ▼                                          │ veri geldi
   mutex dolu  [ BLOCKED ] ──────────────────────────────────┘

            [ SUSPENDED ]  (vTaskSuspend ile elle durdurulmuş)
```

- **Öncelik (priority):** Hazır (READY) görevler arasından **her zaman en yüksek öncelikli** olan çalışır.
- **Kesintili çalışma (preemption):** Daha yüksek öncelikli bir görev hazır olduğu anda, çalışan görev durdurulur.
- **Tick:** Zamanlayıcı periyodik bir timer kesmesiyle çalışır (ESP-IDF'te varsayılan 100 Hz → 10 ms). Gecikmeler tick'in katlarıdır; `vTaskDelay(pdMS_TO_TICKS(5))` 10 ms'lik tick'te 0 tick'e yuvarlanır.
- **Aynı öncelik:** Eşit öncelikli hazır görevler her tick'te sırayla çalışır (time slicing).

> ⚠️ **Açlık (starvation):** Yüksek öncelikli bir görev hiç bloklanmazsa (`while(1)` içinde hiç `vTaskDelay` veya bekleme yoksa) düşük öncelikli görevler **hiç çalışmaz**. ESP32'de bu durum **Task Watchdog** uyarısıyla ortaya çıkar, çünkü IDLE görevi çalışamaz.

---

## 15.3 `vTaskDelay` ve `vTaskDelayUntil`

| | `vTaskDelay(T)` | `vTaskDelayUntil(&son, T)` |
| :--- | :--- | :--- |
| Anlamı | "Şu andan itibaren T bekle" | "Bir önceki uyanıştan itibaren T sonra uyan" |
| Periyot | İş süresi + T (kayar) | Tam T (sabit) |
| Kullanım | Basit bekleme | Sabit periyotlu kontrol döngüleri (PID, örnekleme) |

```text
  vTaskDelay(100):       |iş 20ms|---100ms---|iş 20ms|---100ms---|   → periyot 120 ms (kayar)
  vTaskDelayUntil(100):  |iş 20ms|--80ms--|iş 20ms|--80ms--|        → periyot 100 ms (sabit)
```

> 💡 Rover'daki PID gibi kontrol döngülerinde `vTaskDelayUntil` (ESP-IDF'te `xTaskDelayUntil`) kullanılır. Kontrol hesapları sabit $\Delta t$ varsayar.

---

## 15.4 Her Görevin Kendi Stack'i Vardır

- `xTaskCreate`'teki stack boyutu, o görevin yerel değişkenleri ve fonksiyon çağrıları için ayrılan RAM'dir (Konu 5'teki stack mantığı, görev başına).
- Az verilirse **stack taşması** olur ve sistem çöker ya da rastgele davranır. Çok verilirse RAM boşa gider.
- **Ölçerek ayarla:**
  ```c
  UBaseType_t kalan = uxTaskGetStackHighWaterMark(NULL);  // Hiç kullanılmamış en az stack miktarı
  ```
  Görev bir süre çalıştıktan sonra bu değere bakılır ve stack, biraz pay bırakılarak küçültülür.
- `printf` ve `snprintf` gibi fonksiyonlar beklenenden çok stack kullanır. Büyük dizileri görev içinde yerel tanımlamak yerine `static` veya global tutmak stack'i korur.

---

## 15.5 Kuyruk (Queue): Görevler Arası Güvenli Veri Aktarımı

Görevler arasında global değişken paylaşmak, Konu 10.4'teki yarış durumlarını geri getirir. FreeRTOS'un çözümü **kuyruktur**:

- Veri kuyruğa **kopyalanarak** konur. Gönderen ve alan aynı belleğe dokunmaz.
- Alan görev, kuyruk boşken **bloklanır** ve CPU harcamaz; veri gelince uyanır.

```c
typedef struct { float sicaklik; float basinc; uint32_t zaman_ms; } Olcum_t;   // Konu 9: struct

QueueHandle_t olcum_kuyrugu = xQueueCreate(10, sizeof(Olcum_t));

// Üretici görev
Olcum_t o = { .sicaklik = 24.5f, .basinc = 1013.2f, .zaman_ms = simdi };
xQueueSend(olcum_kuyrugu, &o, pdMS_TO_TICKS(10));        // Kuyruk doluysa en çok 10 ms bekle

// Tüketici görev
Olcum_t gelen;
if (xQueueReceive(olcum_kuyrugu, &gelen, portMAX_DELAY)) { // Veri gelene kadar bloklan
    ekrana_yaz(&gelen);
}
```

**ISR'den kuyruğa yazmak:** ISR içinde bloklayan hiçbir çağrı yapılamaz. Bunun için `FromISR` sürümleri kullanılır:

```c
void IRAM_ATTR buton_isr(void *arg) {
    BaseType_t uyandir = pdFALSE;
    uint32_t olay = 1;
    xQueueSendFromISR(olay_kuyrugu, &olay, &uyandir);
    if (uyandir) portYIELD_FROM_ISR();   // Bekleyen görev daha öncelikliyse hemen ona geç
}
```

> **Kural:** ISR içinde yalnızca adı `...FromISR` ile biten FreeRTOS fonksiyonları kullanılır. Konu 10'daki "ISR kısa olmalı" kuralı aynen geçerlidir. Bayrak yerine kuyruk kullanmak, olayların **kaybolmamasını** da sağlar (Konu 10.4'teki "iki olay tek olay gibi görünür" sorunu).

---

## 15.6 Mutex ve Semafor

**Mutex (karşılıklı dışlama):** Paylaşılan bir **kaynağı** (I2C hattı, UART, ekran) aynı anda yalnızca bir görevin kullanmasını sağlar.

```c
SemaphoreHandle_t i2c_kilidi = xSemaphoreCreateMutex();

if (xSemaphoreTake(i2c_kilidi, pdMS_TO_TICKS(50))) {   // Kilidi al (en çok 50 ms bekle)
    bmp280_oku();                                      // Kritik kısım: I2C işlemi
    xSemaphoreGive(i2c_kilidi);                        // Kilidi MUTLAKA geri ver
}
```

> ⚠️ **Mutex ≠ kritik bölge:** Konu 10.4'teki `__disable_irq()` **bütün kesmeleri** durdurur ve yalnızca birkaç komutluk işler içindir. Mutex ise **yalnızca aynı kaynağı isteyen görevleri** bekletir; diğer görevler ve kesmeler çalışmaya devam eder. Uzun süren işler (I2C transferi) için mutex kullanılır.

**İkili semafor (binary semaphore):** Bir **olay sinyali** içindir. Kaynak korumaz, "bir şey oldu" der. Tipik kullanım: ISR'den görevi uyandırmak (`xSemaphoreGiveFromISR`).

| | Mutex | İkili semafor |
| :--- | :--- | :--- |
| Amaç | Kaynağı korumak | Olay bildirmek |
| Kim alır, kim verir | Aynı görev alır ve verir | Biri verir (çoğunlukla ISR), diğeri alır |
| Öncelik mirası | Var (15.7) | Yok |
| ISR'de kullanım | Kullanılmaz | `GiveFromISR` ile verilir |

---

## 15.7 Tehlikeler: Öncelik Tersine Dönmesi ve Kilitlenme

**Öncelik tersine dönmesi (priority inversion):**

```text
  Düşük (D) mutex'i alır, I2C'de çalışıyor
  Yüksek (Y) aynı mutex'i ister → BLOKLANIR (D'yi bekliyor)
  Orta (O) hazır hale gelir → D'yi kesintiye uğratır (O, D'den yüksek)
  Sonuç: Y, aslında hiç ilgisi olmayan O bitene kadar bekler!
```

- **Çözüm (öncelik mirası, priority inheritance):** Mutex'i tutan düşük öncelikli görev, onu bekleyen en yüksek önceliğe geçici olarak yükseltilir. Böylece O araya giremez. FreeRTOS mutex'leri bunu otomatik yapar; ikili semaforlar **yapmaz**. Bu yüzden kaynak korumak için her zaman mutex kullanılır.
- Bu hata gerçek hayatta yaşanmıştır: 1997'de Mars Pathfinder uzay aracı, öncelik tersine dönmesi yüzünden tekrar tekrar resetlenmiş, sorun uzaktan öncelik mirası açılarak çözülmüştür.

**Kilitlenme (deadlock):** A görevi kilit-1'i alıp kilit-2'yi bekler; B görevi kilit-2'yi alıp kilit-1'i bekler. İkisi de sonsuza kadar bekler.
- **Çözüm:** Birden fazla kilit gerekiyorsa her görev kilitleri **hep aynı sırayla** alır. `portMAX_DELAY` yerine zaman aşımı kullanmak hatayı en azından fark edilir kılar.

---

## 15.8 ESP32'ye Özgü Ayrıntılar

- **İki çekirdek:** ESP32'de FreeRTOS iki çekirdekte birden çalışır (SMP). `xTaskCreatePinnedToCore` ile görev belirli bir çekirdeğe bağlanabilir. Wi-Fi/BLE yığını genelde Core 0'da çalışır, zaman kritik uygulama görevleri Core 1'e konabilir.
- **Kritik bölge:** İki çekirdek olduğu için `__disable_irq` yetmez (diğer çekirdek çalışmaya devam eder). ESP-IDF'te spinlock tabanlı kritik bölge kullanılır:
  ```c
  static portMUX_TYPE kilit = portMUX_INITIALIZER_UNLOCKED;
  portENTER_CRITICAL(&kilit);       // ISR içinde: portENTER_CRITICAL_ISR(&kilit)
  paylasilan_sayac--;
  portEXIT_CRITICAL(&kilit);
  ```
- **Task Watchdog (TWDT):** IDLE görevi uzun süre çalışamazsa uyarı verir. Sebebi neredeyse her zaman hiç bloklanmayan bir görevdir (15.2'deki açlık).
- **Öncelikler:** ESP-IDF'te sayı büyüdükçe öncelik artar. Sistem görevlerinin önceliklerine dikkat etmek gerekir; uygulama görevleri için genelde 1–10 arası yeterlidir.

---

## 🎯 Alıştırmalar

1. Rover'da üç iş var: 20 ms'de bir motor kontrolü (PID), 100 ms'de bir HC-SR04 ölçümü, 500 ms'de bir OLED güncellemesi (≈ 30 ms sürüyor). Hangi göreve en yüksek önceliği verirsin? Motor görevinde hangi gecikme fonksiyonunu kullanırsın?
   <details><summary>Cevap</summary>

   En yüksek öncelik motor kontrolüne, en düşük ekrana verilir (ekranın 30 ms sürmesi motor döngüsünü geciktirmemeli). Sabit periyot gerektiği için motor görevinde `vTaskDelayUntil` / `xTaskDelayUntil` kullanılır.
   </details>

2. Sensör görevi ve ekran görevi global bir `float sicaklik` değişkenini paylaşıyor. Bunun yerine ne önerirsin ve neden?
   <details><summary>Cevap</summary>

   Kuyruk (`xQueueSend` / `xQueueReceive`). Veri kopyalanarak aktarılır, yarış durumu olmaz. Ekran görevi yeni veri gelene kadar bloklanır ve CPU harcamaz.
   </details>

3. Hem BMP280 görevi hem MPU6050 görevi aynı I2C hattını kullanıyor ve arada bir okumalar bozuk geliyor. Sebep ve çözüm?
   <details><summary>Cevap</summary>

   İki görev aynı anda I2C transferi başlatıyor ve transferler iç içe geçiyor. Hat bir mutex ile korunmalı: her transferden önce `xSemaphoreTake`, sonra `xSemaphoreGive`.
   </details>

4. Bir görevin içinde `while(1) { if (bayrak) islem(); }` var ve ESP32 birkaç saniye sonra Task Watchdog uyarısı veriyor. Neden?
   <details><summary>Cevap</summary>

   Görev hiç bloklanmadığı için CPU'yu hiç bırakmıyor; IDLE görevi çalışamıyor (açlık). Çözüm: bayrak yerine kuyruk/semafor ile beklemek (`xQueueReceive(..., portMAX_DELAY)`) ya da en azından döngüye `vTaskDelay` eklemek.
   </details>

5. ISR içinde `xQueueSend(kuyruk, &veri, portMAX_DELAY)` yazılırsa ne olur?
   <details><summary>Cevap</summary>

   ISR bloklanamaz; bu çağrı ISR içinde kullanılamaz ve sistem çöker ya da assert hatası verir. `xQueueSendFromISR` kullanılmalı ve gerekiyorsa `portYIELD_FROM_ISR()` çağrılmalıdır.
   </details>

---

## 🔧 Uygulamada ([embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md))

- **ESP32 P2** `02_gpio_interrupt_debounce`: ISR'den göreve `xQueueSendFromISR` ile olay aktarımı (15.5).
- **ESP32 P9** `09_freertos_queue_sensor_hub`: Görevler, kuyruk, I2C mutex'i, stack ölçümü (15.2–15.6).
- **ESP32 P12** `12_autonomous_obstacle_avoider`: Sensör / karar / motor görevlerinin önceliklendirilmesi, sabit periyotlu kontrol (15.2, 15.3).
- **Pico 2 W P9** `09_multicore_fifo_imu_display`: Çekirdekler arası veri aktarımı ve spinlock (15.8 ile karşılaştır).
- **TM4C P11** `11_cooperative_scheduler`: Bir RTOS'un ne işe yaradığını kendi basit zamanlayıcını yazarak görme (15.1).
- **H723 P12** `12_freertos_trace_profiling`: Öncelik tersine dönmesini izleme (15.7).

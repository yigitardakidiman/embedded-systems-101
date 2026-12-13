# 12. Konu: ADC (Analog-Dijital Dönüştürücü) ile Analog Okuma

Bu doküman; analog sinyalin sayıya nasıl çevrildiğini, çözünürlük ve referans gerilimi ilişkisini, ham değerden gerilim hesabını, örnekleme hızı ve Nyquist kuralını, kaynak empedansı ve örnekleme süresini, gürültüye karşı ortalama/filtre tekniklerini, mikrofon gibi AC sinyallerin ölçümünü ve ESP32 ADC'sinin özel tuzaklarını içerir.

> ℹ️ **Kayıt durumu:** Bu not eğitmen oturumundan önce başvuru kaynağı olarak yazıldı. Öğrenci soru-cevap kayıtları konu işlendiğinde eklenecek. Alıştırma cevapları açılır kutularda.

---

## 12.1 ADC Ne Yapar? Çözünürlük ve LSB

Dijital pin yalnızca **HIGH/LOW** görür (Konu 4). ADC ise pindeki gerilimi bir **sayıya** çevirir.

- **Çözünürlük ($N$ bit):** ADC'nin ölçüm aralığını kaç basamağa böldüğü. $N$ bitlik ADC $2^N$ farklı değer üretir: `0` … `2^N − 1`.
  - 10-bit (AVR, MSP430G2) → 0–1023
  - 12-bit (ESP32, STM32, RP2350, MSP430F5529) → 0–4095
- **LSB (en küçük adım):** Bir sayı artışının karşılık geldiği gerilim:
  $$\text{LSB} = \frac{V_{\text{ref}}}{2^N}$$
  12-bit, $V_{\text{ref}} = 3.3\text{V}$ → $\text{LSB} \approx 0.8\text{ mV}$.
- **Ham değerden gerilime:**
  $$V_{\text{giriş}} \approx \text{ham} \times \frac{V_{\text{ref}}}{2^N}$$
  Bazı kaynaklar paydada $2^N - 1$ kullanır. Aradaki fark 1 LSB'dir ve pratikte önemsizdir.

```text
  12-bit ADC, Vref = 3.3V:
  0V ─────────────────────────────────────── 3.3V
  |  0 | 1 | 2 | ...                  | 4094 | 4095 |
     ↑ her basamak ≈ 0.8 mV
  ham = 2048  →  ≈ 1.65 V
```

> ⚠️ **Tamsayı tuzağı:** `ham * 3300 / 4096` ifadesinde çarpma bölmeden önce yapılmalıdır. `ham / 4096 * 3300` her zaman `0` verir, çünkü tamsayı bölmesi önce yapılır ve küsurat atılır (Konu 5). Ayrıca `ham * 3300` değeri 16 bite sığmaz; değişken en az `uint32_t` olmalıdır.

---

## 12.2 Referans Gerilimi ve Kalibrasyon

ADC ölçümü **referans gerilimine göre** yapar. $V_{\text{ref}}$ yanlışsa bütün ölçümler orantılı olarak yanlıştır.

- Çoğu mikrodenetleyicide $V_{\text{ref}}$ besleme gerilimidir (VDDA). Besleme 3.3V değil 3.2V ise ölçüm %3 kayar.
- **STM32:** Çipin içinde fabrikada ölçülmüş bir referans (**VREFINT**) ve onun kalibrasyon değeri vardır. VREFINT kanalı okunarak gerçek VDDA hesaplanır.
- **ESP32:** Girişte bir **zayıflatıcı (attenuation)** vardır. Bu ayar, ölçülebilen aralığı belirler. ESP-IDF belgelerine göre en yüksek ayarda (12 dB) doğru ölçüm aralığı yaklaşık **0.15V – 2.45V**'tur. ESP32'nin ADC'si doğrusal değildir; uçlara yakın ölçümler sapar. Bu yüzden **`adc_cali` kalibrasyon şeması** kullanılarak doğrudan mV okunmalıdır.

> **Kural:** Ham değeri elle gerilime çevirmeden önce, çipin bir kalibrasyon mekanizması olup olmadığını datasheet'te veya SDK belgesinde ara (Konu 14).

---

## 12.3 Örnekleme Hızı, Nyquist ve Aliasing

- **Örnekleme hızı ($f_s$):** Saniyede kaç ölçüm alındığı.
- **Nyquist kuralı:** Bir sinyali doğru yakalamak için örnekleme hızı, sinyaldeki en yüksek frekansın **en az iki katı** olmalıdır:
  $$f_s > 2 \times f_{\max}$$
- **Aliasing (katlanma):** Kural bozulursa yüksek frekanslı sinyal, gerçekte olmayan **düşük frekanslı** bir sinyal gibi görünür. Bunun yazılımda düzeltilmesi mümkün değildir. Önlemek için ya örnekleme hızı yükseltilir ya da ADC'den önce analog alçak geçiren filtre konur.

| Sinyal | Tipik $f_{\max}$ | Gerekli $f_s$ |
| :--- | :--- | :--- |
| Sıcaklık, pil gerilimi | < 1 Hz | 10 Hz bile fazlasıyla yeter |
| Konuşma (ses) | ≈ 4 kHz | ≥ 8 kHz (pratikte 16 kHz) |
| Müzik | ≈ 20 kHz | ≥ 40 kHz (CD: 44.1 kHz) |

> ⚠️ **Zamanlama:** Sabit örnekleme hızı için ADC'yi `while(1)` içinde "boş kaldıkça" okumak yetmez, çünkü örnek aralıkları değişir ve frekans hesapları bozulur. Doğrusu, örnekleri bir **timer kesmesiyle** (Konu 11) ya da timer tetiklemeli ADC + DMA ile almaktır.

---

## 12.4 Kaynak Empedansı ve Örnekleme Süresi

ADC'nin girişinde küçük bir **örnekleme kondansatörü** vardır. Dönüşümden önce bu kondansatör, ölçülen gerilime kadar dolmalıdır.

- Kaynak düşük dirençliyse (ör. op-amp çıkışı, MAX4466) kondansatör hızlı dolar.
- Kaynak **yüksek dirençliyse** (ör. 100k–300k'lık pil bölücüsü, Konu 3.2) kondansatör yavaş dolar ve ölçüm **düşük çıkar**.
- **Çözümler:**
  1. Örnekleme süresini (sampling time) uzatmak. STM32'de her kanal için ayarlanır.
  2. Bölücü çıkışı ile GND arasına bir kondansatör (ör. 100 nF) koymak. Bu kondansatör ADC için "küçük bir depo" görevi görür. *(Envanterde kondansatör yok; bu iş için 100 nF seramik kondansatör alınması önerilir.)*
  3. Birkaç ölçüm alıp ilkini atmak.

---

## 12.5 Gürültü ve Filtreleme

ADC okumaları her zaman birkaç LSB titrer (besleme gürültüsü, parazit, çipin kendi gürültüsü). Yavaş değişen sinyallerde yazılımla temizlenir:

1. **Basit ortalama:** $N$ ölçüm al, topla, $N$'e böl. $N$ 2'nin kuvveti seçilirse bölme işlemi kaydırma olur (`toplam >> 4` = 16'ya bölme).
2. **Kayan ortalama (moving average):** Son $N$ ölçümü bir dairesel tamponda (Konu 5) tut, her yeni ölçümde en eskisini çıkar ve yenisini ekle.
3. **Üstel filtre (IIR, alçak geçiren):** Bellek gerektirmez, tek değişkenle çalışır:
   ```c
   // k büyüdükçe daha düzgün ama daha yavaş tepki
   filtreli += (ham - filtreli) / k;          // float ile
   filtreli_q += ham - (filtreli_q >> 3);     // tamsayı ile, k = 8 (sonuç: filtreli_q >> 3)
   ```
4. **Oversampling:** Daha fazla örnek alıp ortalamak, gürültüyü azaltır ve etkin çözünürlüğü biraz artırır.

> ⚠️ Filtre **gecikme** ekler. Acil durum algılamada (ör. aşırı akım) fazla filtrelenmiş sinyal geç tepki verir.

---

## 12.6 AC Sinyal Ölçümü: Mikrofon (MAX4466)

MAX4466 gibi mikrofon yükselteçlerinin çıkışı, sessizken besleme geriliminin **yarısında** durur (DC ofset, 3.3V beslemede ≈ 1.65V). Ses bu değerin etrafında yukarı aşağı salınır.

```text
  3.3V ┤
       │     /\        /\
 1.65V ┤----/--\--/\--/--\----   ← DC ofset (sessizlik)
       │        \/  \/
   0V  ┤
```

- **Tek ölçüm anlamsızdır.** "Ses ne kadar yüksek?" sorusu bir **pencere** (ör. 50 ms) üzerinden cevaplanır:
  - **Tepeden tepeye (peak-to-peak):** Penceredeki `max − min`. Basit ve VU metre için yeterli.
  - **RMS:** Önce ofset çıkarılır, sonra karelerin ortalamasının karekökü alınır. Daha doğru bir enerji ölçüsüdür.
- Örnekleme hızı 12.3'teki Nyquist kuralına uymalıdır. Konuşma için en az 8 kHz gerekir.

---

## 12.7 ESP32 ADC Tuzakları

| Tuzak | Açıklama | Çözüm |
| :--- | :--- | :--- |
| **ADC2 + Wi-Fi** | Wi-Fi sürücüsü ADC2'yi kullanır. Wi-Fi açıkken ADC2 pinleri okunamaz veya hata döner. | Analog ölçümleri **ADC1** pinlerine bağla (GPIO 32–39). |
| **Doğrusal olmama** | Uç değerlere yakın ölçümler sapar. | 12.2'deki aralıkta kal, `adc_cali` ile mV oku. |
| **Yalnızca giriş pinleri** | GPIO 34–39 yalnızca giriştir ve dahili pull-up/pull-down içermez. | ADC için idealdir; buton için harici pull-up gerekir. |
| **Gürültü** | Wi-Fi yayını sırasında okumalar titrer. | 12.5'teki ortalama/filtre. |

> 💡 **Rover için önemli:** P11'de Wi-Fi açıkken pil gerilimi ölçülecekse bölücü mutlaka bir **ADC1** pinine bağlanmalıdır.

---

## 🎯 Alıştırmalar

1. 10-bit ADC'li ve $V_{\text{ref}} = 5\text{V}$ olan CRIUS kartında ham değer `512`. Giriş gerilimi yaklaşık kaç volttur? Bir LSB kaç mV'tur?
   <details><summary>Cevap</summary>

   $\text{LSB} = 5 / 1024 \approx 4.9\text{ mV}$. $V \approx 512 \times 4.9\text{ mV} \approx 2.5\text{V}$.
   </details>

2. `uint16_t ham = 3000; uint16_t mv = ham / 4096 * 3300;` satırının sonucu nedir? Nasıl düzeltilir?
   <details><summary>Cevap</summary>

   `3000 / 4096` tamsayı bölmesinde `0` olur, sonuç `0`. Doğrusu: `uint32_t mv = (uint32_t)ham * 3300 / 4096;` → ≈ 2416 mV. Çarpma önce yapılmalı ve ara sonuç 32 bite sığmalı.
   </details>

3. MAX4466 ile konuşma seviyesini ölçmek istiyorsun. Örnekleri `while(1)` içinde her döngüde bir okumak yerine neden timer kullanmalısın? En az kaç Hz örnekleme gerekir?
   <details><summary>Cevap</summary>

   Döngü süresi değişken olduğu için örnek aralıkları düzensiz olur. Konuşma için $f_{\max} \approx 4\text{ kHz}$ → Nyquist gereği $f_s > 8\text{ kHz}$. Timer kesmesi (veya timer tetiklemeli ADC) sabit aralık sağlar.
   </details>

4. 300k/100k bölücüyle pil ölçüyorsun ve okumalar multimetreye göre sürekli birkaç yüz mV düşük çıkıyor. Olası neden ve iki çözüm?
   <details><summary>Cevap</summary>

   Kaynak empedansı yüksek; ADC'nin örnekleme kondansatörü tam dolmuyor (12.4). Çözüm: örnekleme süresini uzatmak, bölücü çıkışına 100 nF kondansatör koymak veya ilk ölçümü atıp birkaç ölçümün ortalamasını almak. Ayrıca ESP32 kalibrasyonunun kullanıldığından emin ol.
   </details>

5. ESP32'de Wi-Fi panelli rover yapıyorsun. Pil bölücüsünü GPIO 4'e (ADC2) bağladın ve okumalar hata veriyor. Neden?
   <details><summary>Cevap</summary>

   Wi-Fi sürücüsü ADC2'yi kullanıyor. Bölücüyü ADC1 pinlerinden birine (GPIO 32–39) taşımak gerekir.
   </details>

---

## 🔧 Uygulamada ([embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md))

- **ESP32 P4** `04_uart_console_adc_meter`: `adc_oneshot` + `adc_cali` ile mV okuma, MAX4466 seviyesi (12.1, 12.2, 12.6).
- **ESP32 P10** `10_rover_motor_drive_basics`: Pil gerilimini bölücüyle ölçme, kaynak empedansı (12.4).
- **ESP32 P11** `11_wifi_rover_teleop_dashboard`: Wi-Fi açıkken yalnızca ADC1 kullanımı (12.7).
- **Pico 2 W P10** `10_dma_adc_audio_scope`: Sabit örnekleme hızı, DMA ve Nyquist (12.3).
- **STM32 P4** `04_lpuart_printf_adc14`: VREFINT ile gerçek VDDA hesabı (12.2).

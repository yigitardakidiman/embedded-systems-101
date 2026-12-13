# 16. Konu: DC Motor, H-Köprü ve Güç Tasarımı

Bu doküman; redüktörlü DC motorun temel davranışını (hız, tork, kalkış akımı), transistör/MOSFET ile tek yönlü anahtarlamayı ve flyback diyotunu, H-köprünün çalışma mantığını ve yasaklı durumları, PWM ile hız kontrolünü, yaygın motor sürücülerinin (L298N, TB6612FNG) farkını, pil ve regülatör seçimiyle güç bütçesini ve motor gürültüsünün mikrodenetleyiciyi resetlemesini önleme yollarını içerir.

> ℹ️ **Kayıt durumu:** Bu not eğitmen oturumundan önce başvuru kaynağı olarak yazıldı. Öğrenci soru-cevap kayıtları konu işlendiğinde eklenecek. Alıştırma cevapları açılır kutularda.

> 📌 **Ön koşul:** Konu 2 (lojik kapılar), Konu 3 (Ohm kanunu, pin akım sınırları, ortak GND), Konu 4 ve 11 (PWM).

---

## 16.1 Redüktörlü DC Motor Nasıl Davranır?

- **Hız ≈ gerilim:** Motora uygulanan gerilim arttıkça hız artar. Rover setindeki motorlar **6V'ta yaklaşık 250 RPM** (redüktör çıkışında) verecek şekilde tasarlanmıştır.
- **Tork ≈ akım:** Motor zorlandıkça (yokuş, engel, halı) daha çok akım çeker.
- **Kalkış / kilitlenme akımı (stall current):** Motor dururken ya da kilitliyken akımı yalnızca sargı direnci sınırlar, bu yüzden en yüksek akım bu anda çekilir. Küçük redüktörlü motorlarda bu değer **boştaki akımın birkaç katı ile 10 katı** arasında olabilir (tipik olarak yüzlerce mA ile 1 A arası).
- **Zıt EMK (back-EMF):** Dönen motor bir jeneratör gibi kendi gerilimini üretir ve bu gerilim uygulanan gerilime karşı koyar. Motor hızlandıkça akım bu yüzden düşer.
- **Redüktör (dişli kutusu):** Motorun yüksek devrini düşürür, torku artırır.

> 💡 **Ölçerek öğren:** Rover motorlarının datasheet'i yoksa multimetreyi akım modunda seri bağlayıp (Konu 3.8) boşta ve tekeri elle tutarak akımı ölç. Güç tasarımı bu sayılarla yapılır.

---

## 16.2 Tek Yönlü Anahtarlama: Transistör / MOSFET ve Flyback Diyotu

Bir motoru tek yönde açıp kapatmak için pin, motoru doğrudan değil bir **anahtarı** kontrol eder (Konu 3.5):

```text
  V_motor (+) ──────┬──────────┐
                    │          │
                 [Motor]    ─┴─ Flyback diyotu (katot V+ tarafında)
                    │       ─┬─
                    ├──────────┘
                    │
  GPIO ──[ R ]── Gate/Base  N-MOSFET / NPN  (low-side anahtar)
                    │
  GND ──────────────┴───── (MCU GND ile ortak)
```

- **Low-side anahtar:** Anahtar motor ile GND arasındadır. Pin HIGH olunca anahtar iletir ve motor döner. HW-070 modülü de bu yapıdadır.
- **Flyback diyotu:** Motor bobini akım aniden kesilince ters yönde yüksek bir gerilim darbesi üretir. Diyot bu enerjiye güvenli bir yol açar ve anahtarı korur. Motor sürücü modüllerinde bu koruma genelde içeride bulunur.
- **MOSFET seçerken:** 3.3V ile tam iletime geçen bir **"logic-level"** MOSFET gerekir. Datasheet'teki $R_{DS(on)}$ değerinin 3.3V (veya 2.5V) kapı gerilimi için verilmiş olmasına bak.

Bu yapı yalnızca **tek yönde** döndürür. Yön değiştirmek için H-köprü gerekir.

---

## 16.3 H-Köprü: İki Yönde Sürme

Dört anahtar, motoru "H" harfinin ortasına alır. Çapraz anahtarlar birlikte açılarak motordan geçen akımın yönü değiştirilir:

```text
         V_motor                      İleri (S1 + S4 açık):   Geri (S2 + S3 açık):
     ┌─────┴─────┐
    S1           S2                   V+ → S1 → Motor(+→−)    V+ → S2 → Motor(−→+)
     ├──[Motor]──┤                         → S4 → GND              → S3 → GND
    S3           S4
     └─────┬─────┘
          GND
```

| S1 | S2 | S3 | S4 | Sonuç |
| :-: | :-: | :-: | :-: | :--- |
| 1 | 0 | 0 | 1 | İleri |
| 0 | 1 | 1 | 0 | Geri |
| 0 | 0 | 1 | 1 | Fren (motor uçları kısa devre edilir, hızla durur) |
| 0 | 0 | 0 | 0 | Boşta (coast, motor kendiliğinden yavaşlar) |
| **1** | 0 | **1** | 0 | ⛔ **KISA DEVRE (shoot-through):** V+ doğrudan GND'ye bağlanır |

> ⚠️ **Shoot-through:** Aynı koldaki iki anahtar (S1+S3 veya S2+S4) aynı anda açılırsa besleme kısa devre olur ve sürücü yanar. Hazır sürücü modülleri bunu kendi içindeki lojik ile engeller; kullanıcı yalnızca `IN1/IN2` girişlerini sürer. Bu, Konu 2'deki lojik kapıların doğrudan bir uygulamasıdır.

**Sürücü girişleri (tipik):** Her motor kanalı için iki yön girişi (`IN1`, `IN2`) ve bir hız/etkinleştirme girişi (`EN` / `PWM`).

| IN1 | IN2 | L298N (EN = 1) | TB6612FNG (PWM = 1) |
| :-: | :-: | :--- | :--- |
| 1 | 0 | İleri | İleri |
| 0 | 1 | Geri | Geri |
| 1 | 1 | Fren | Kısa fren |
| 0 | 0 | Fren | Dur (boşta) |
| EN/PWM = 0 | | Boşta | Kısa fren |

> ⚠️ **Fren/boşta davranışı sürücüden sürücüye değişir.** Tablo örnek amaçlıdır; kendi sürücünün datasheet'indeki doğruluk tablosuna bak (Konu 14).

---

## 16.4 PWM ile Hız Kontrolü

Sürücünün `EN`/`PWM` girişine PWM verilir. Motor, ortalama gerilimle dönüyormuş gibi davranır (Konu 4.4):

$$V_{\text{ortalama}} \approx V_{\text{motor}} \times \text{duty}$$

- **Frekans seçimi:** Düşük frekanslarda (birkaç yüz Hz) motor duyulur şekilde öter. 20 kHz üzerinde ses duyulmaz, ama sürücünün desteklediği en yüksek frekansa dikkat edilmelidir (L298N gibi yavaş sürücülerde birkaç kHz daha güvenlidir). Tipik başlangıç: **1–20 kHz**.
- **Ölü bölge (deadband):** Düşük duty'lerde motor sürtünmeyi yenemez ve dönmez, sadece ısınır. Bir minimum duty (ör. %25–35) altında motor kapatılır.
- **Rampa:** Duty'yi bir anda %0'dan %100'e çıkarmak büyük bir kalkış akımı çeker ve besleme gerilimini düşürür (16.7). Duty birkaç yüz ms içinde kademeli artırılır.
- **Gerilim sınırı:** 6V motoru 9V pille sürerken duty, $6/9 \approx \%67$ ile sınırlanırsa motora ortalama 6V düşer. Sürücünün kendi gerilim düşümü (16.5) de hesaba katılır.
- **Yön değiştirme:** Tam hızda giderken doğrudan ters yöne geçmek çok büyük akım çeker. Önce fren veya kısa bir dur, sonra ters yön.

**Tank sürüşü (rover):** Her taraftaki iki motor paralel bağlanır. Sol ve sağ taraf ayrı kanallardan sürülür:

| Hareket | Sol | Sağ |
| :--- | :--- | :--- |
| İleri | İleri, %X | İleri, %X |
| Sağa dön (yerinde) | İleri | Geri |
| Sağa dön (yumuşak) | İleri, %X | İleri, %X'ten az |

---

## 16.5 Yaygın Motor Sürücüleri: L298N ve TB6612FNG

| | L298N | TB6612FNG |
| :--- | :--- | :--- |
| Anahtar türü | Bipolar transistör | MOSFET |
| Sürücü üzerindeki gerilim düşümü | Yüksek (toplam ≈ 2V veya daha fazla) | Düşük |
| Sürekli akım (kanal başına, yaklaşık) | ≈ 2 A | ≈ 1.2 A |
| Motor gerilimi (yaklaşık) | 5 – 35V | En çok ≈ 13.5V |
| Verim / ısınma | Düşük verim, soğutucu gerekir | Yüksek verim, az ısınır |
| Lojik seviye | Çoğu modül 3.3V girişi HIGH olarak kabul eder | 3.3V ile uyumlu |
| Modül özelliği | Çoğu modülde 5V regülatör (jumper ile) | Ayrı lojik besleme (VCC) ister |

> 💡 **Rover etkisi:** L298N ile 9V'luk pil, sürücüdeki ≈ 2V düşüm nedeniyle motorlara ≈ 7V olarak ulaşır. Bu, 6V motorlar için fazla değildir. TB6612 ile neredeyse 9V'un tamamı ulaşır, bu yüzden duty sınırı (16.4) gerekir.

> ⚠️ Envanterdeki "Motor Sürücüsü"nün modeli belirtilmemiş. Üzerindeki entegrenin adını oku ve onun datasheet'ine göre bağla.

---

## 16.6 Güç Bütçesi, Pil ve Regülatör

**Güç bütçesi:** Her parçanın çektiği akımı topla ve kaynağın bunu verip veremeyeceğine bak.

| Tüketici | Tipik akım (yaklaşık) |
| :--- | :--- |
| ESP32 (Wi-Fi yayını sırasında) | Ortalama ≈ 100–250 mA, kısa tepelerde daha fazla |
| SG90 servo | Boşta ≈ 10 mA, hareket ≈ 100–250 mA, zorlanınca ≈ 650 mA |
| Rover motoru (×4) | Her biri boşta ≈ 100–200 mA, kalkış/kilitlenme ≈ 1 A'e kadar (ölçülmeli) |
| Sensörler, OLED, LED'ler | Toplam ≈ 10–50 mA |

**Pil:**
- 6×AA alkalin ≈ 9V (yeni ≈ 9.6V). Alkalin piller yüksek akımda gerilimlerini hızla kaybeder; motorlar kalkarken pil gerilimi belirgin şekilde düşer.
- 6×AA şarjlı NiMH ≈ 7.2V. Yüksek akımda daha kararlıdır.

**Regülatör (mikrodenetleyiciyi beslemek için):**
- **Lineer regülatör (LDO, ör. AMS1117):** Fazla gerilimi **ısıya** çevirir:
  $$P_{\text{ısı}} = (V_{\text{giriş}} - V_{\text{çıkış}}) \times I$$
  9V → 3.3V, 250 mA: $(9 - 3.3) \times 0.25 \approx 1.4\text{ W}$. Küçük bir LDO için bu çok fazladır; regülatör aşırı ısınır ve korumaya geçer.
- **Anahtarlamalı regülatör (buck):** Gerilimi verimli şekilde düşürür (%80–90). Pilden 5V/3.3V üretmek için doğru seçimdir.
- **Pratik çözüm:** ESP32 kartını pilin 9V'u yerine **5V**'tan besle (L298N modülünün 5V çıkışı, ayrı bir buck dönüştürücü veya HW-131'in 5V çıkışı). Kartın kendi regülatörü 5V → 3.3V düşümünü rahatça karşılar.

> ⚠️ HW-131 (breadboard güç modülü) üzerindeki regülatörler sınırlı akım verir ve lineer olduğu için 9–12V girişte çok ısınır. Servo veya motor gibi yüksek akımlı yükler için uygun değildir.

---

## 16.7 Gürültü ve Brown-out: Motorlar Neden MCU'yu Resetler?

Motor kalkarken veya yön değiştirirken çektiği ani akım, pilin iç direnci ve kablolar üzerinde gerilim düşümü yaratır. Mikrodenetleyicinin beslemesi bir an için çöker ve **brown-out dedektörü** çipi resetler. Belirti: Motor her kalktığında ESP32 yeniden başlar.

**Önlemler (etkiliden aza):**
1. **Beslemeleri ayır:** Motorlar pilden ve sürücüden, mikrodenetleyici ayrı bir regülatörden beslensin. GND'ler **tek bir noktada** birleşsin (yıldız topraklama).
2. **Rampa kullan** (16.4): Ani akım darbesini yazılımla küçült.
3. **Kondansatörler:** Sürücünün besleme girişine büyük bir elektrolitik kondansatör (≈ 100–470 µF), her mikrodenetleyici ve modül besleme pinine 100 nF seramik kondansatör (dekuplaj), motor uçlarına 100 nF seramik kondansatör (fırça gürültüsü). *(Envanterde kondansatör yok; bunların alınması önerilir.)*
4. **Kabloları kısa tut,** motor kablolarını sinyal kablolarından uzak geçir, mümkünse çiftleri birbirine bük.

---

## 🎯 Alıştırmalar

1. `IN1 = 1`, `IN2 = 0` iken rover ileri gidiyor. Sola yerinde dönmek için sol ve sağ kanalların `IN1/IN2` değerleri ne olmalı?
   <details><summary>Cevap</summary>

   Sol taraf geri (`IN1 = 0, IN2 = 1`), sağ taraf ileri (`IN1 = 1, IN2 = 0`).
   </details>

2. TB6612FNG ile 9V'luk pilden 6V motorları sürüyorsun. Motora ortalama en çok 6V gitmesi için en yüksek duty yaklaşık kaç olmalı?
   <details><summary>Cevap</summary>

   $6 / 9 \approx \%67$. Pil yeniyken (≈ 9.6V) $6 / 9.6 \approx \%62$; güvenli bir sınır olarak %60–65 seçilebilir.
   </details>

3. ESP32 kartını 9V pilden kartın üzerindeki AMS1117 regülatörüyle beslemek istiyorsun. Wi-Fi açıkken 250 mA çekiliyorsa regülatörde ne kadar güç ısıya dönüşür? Bu neden sorun?
   <details><summary>Cevap</summary>

   $(9 - 3.3) \times 0.25 \approx 1.4\text{ W}$. Küçük bir SOT-223 regülatör için çok fazla: aşırı ısınır, ısıl korumaya girer ve gerilim kesilir. Kartı 5V'tan (buck dönüştürücü veya sürücünün 5V çıkışı) beslemek gerekir.
   </details>

4. Rover her ileri kalkışta ESP32 resetleniyor. En olası sebep nedir? Yazılımla ve donanımla birer çözüm öner.
   <details><summary>Cevap</summary>

   Kalkış akımı besleme gerilimini çökertiyor ve brown-out reseti oluşuyor. Yazılım: PWM rampası. Donanım: MCU ile motor beslemesini ayırmak, sürücü girişine büyük kondansatör eklemek, GND'yi tek noktada ortaklamak.
   </details>

5. `IN1` ve `IN2` doğrudan bir H-köprünün dört transistörünü sürseydi (koruma lojiği olmasaydı) hangi durum sürücüyü yakardı?
   <details><summary>Cevap</summary>

   Aynı koldaki üst ve alt anahtarın aynı anda iletime geçmesi (shoot-through), beslemeyi doğrudan GND'ye kısa devre eder. Hazır sürücüler bunu iç lojikle engeller.
   </details>

---

## 🔧 Uygulamada ([embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md))

- **ESP32 P10** `10_rover_motor_drive_basics`: H-köprü girişleri, PWM ile hız, rampa, duty sınırı, besleme ayrımı (16.3–16.7).
- **ESP32 P11** `11_wifi_rover_teleop_dashboard`: Bağlantı koparsa motorları durdurma (fren/boşta seçimi, 16.3).
- **ESP32 P12** `12_autonomous_obstacle_avoider`: Tank sürüşü ile dönüş, yön değiştirmeden önce durma (16.4).
- **TM4C P12** `12_rover_gyro_heading_pid`: Sol/sağ duty farkıyla düz gitme (16.4).
- **WB55 P10** `10_ble_rover_remote`, **Pico P12** `12_wifi_udp_rover_gamepad`: Aynı sürüş katmanının farklı kartlarda yeniden yazılması.

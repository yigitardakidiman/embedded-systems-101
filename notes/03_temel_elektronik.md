# 3. Konu: Temel Elektronik (Breadboard'a Dokunmadan Önce)

Bu doküman; gerilim, akım ve direnç ilişkisini (Ohm kanunu), gerilim bölücüyü, LED için akım sınırlama direnci hesabını, mikrodenetleyici pinlerinin akım sınırlarını, motor/servo gibi yüklerin neden doğrudan pine bağlanmadığını, ortak toprak (GND) kavramını, pull-up direnç değeri seçimini ve multimetre ile temel ölçümleri içerir.

> ℹ️ **Kayıt durumu:** Bu not eğitmen oturumundan önce başvuru kaynağı olarak yazıldı. Konu 2026-12-18 tarihinde öğrenciyle işlendi; soru-cevap kaydı "📝 Ders Kaydı" bölümündedir. Bölüm sonundaki alıştırmaların cevapları açılır kutularda.

---

## 3.1 Gerilim, Akım, Direnç ve Ohm Kanunu

- **Gerilim (V, Volt):** İki nokta arasındaki elektriksel "basınç farkı". Her zaman **iki nokta arasında** ölçülür; "pinin gerilimi" dendiğinde ikinci nokta GND'dir.
- **Akım (I, Amper):** Devreden birim zamanda geçen yük miktarı, yani "akış". Gömülü sistemlerde genelde **mA** (miliamper) mertebesindedir.
- **Direnç (R, Ohm Ω):** Akıma karşı gösterilen zorluk.
- **Ohm Kanunu:**
  $$V = I \times R \quad\Longleftrightarrow\quad I = \frac{V}{R} \quad\Longleftrightarrow\quad R = \frac{V}{I}$$
- **Güç:** Bir elemanın ısıya çevirdiği enerji:
  $$P = V \times I = I^2 \times R = \frac{V^2}{R}$$
  Breadboard'da kullanılan standart dirençler genelde **1/4 W (250 mW)** dayanıklıdır. LED devrelerinde harcanan güç birkaç mW olduğu için sorun olmaz, ama hesabı bilmek gerekir.

- **Seri bağlantı:** Dirençler toplanır, $R_{\text{toplam}} = R_1 + R_2$. Aynı akım hepsinden geçer.
- **Paralel bağlantı:** $\frac{1}{R_{\text{toplam}}} = \frac{1}{R_1} + \frac{1}{R_2}$. İki eşit direnç paralel bağlanırsa sonuç yarıya iner. Aynı gerilim hepsinin üzerindedir.

```text
  Seri (akım aynı):                    Paralel (gerilim aynı):
  ──[ R1 ]──[ R2 ]──                   ──+──[ R1 ]──+──
   R_toplam = R1 + R2                    +──[ R2 ]──+
                                        R_toplam = (R1·R2)/(R1+R2)
```

> 💡 **Envanter ipucu:** Elde `2kΩ` yok, ama iki `1kΩ` seri bağlanınca `2kΩ` olur. İki `10kΩ` paralel bağlanınca `5kΩ` olur.

---

## 3.2 Gerilim Bölücü (Voltage Divider)

İki seri direnç, giriş gerilimini oranlarına göre böler:

$$V_{\text{çıkış}} = V_{\text{giriş}} \times \frac{R_2}{R_1 + R_2}$$

```text
  V_giriş ──[ R1 ]──+──[ R2 ]── GND
                    |
                 V_çıkış  (R2 üzerindeki gerilim)
```

**Gömülü sistemlerdeki iki ana kullanım:**
1. **5V sinyali 3.3V'a indirmek (seviye düşürme):** HC-SR04'ün `Echo` çıkışı 5V'tur. 3.3V'luk bir mikrodenetleyici pini 5V'a dayanamayabilir.
   - $R_1 = 1\text{k}\Omega$, $R_2 = 2\text{k}\Omega$ (iki `1kΩ` seri) → $5 \times \frac{2}{3} = 3.33\text{V}$ ✅
2. **ADC ile yüksek gerilim ölçmek:** Örneğin 9V'luk pil, ADC'nin doğru ölçebildiği aralığa indirilir (ESP32'de ≈ 2.45V'a kadar). Yazılımda okunan değer bölme oranıyla geri çarpılır.

> ⚠️ **Yükleme etkisi:** Bölücünün çıkışına bağlanan devre de akım çeker ve oranı bozar. Mikrodenetleyici girişleri çok az akım çektiği için sorun olmaz. Ama bölücü **güç kaynağı olarak kullanılmaz**: bir modülü bölücüden beslemek yanlıştır, onun için regülatör gerekir.

> ⚠️ **Değer seçimi:** Çok küçük dirençler sürekli boşa akım harcar ($I = V/(R_1+R_2)$). Çok büyük dirençler ise gürültüye açık olur ve ADC örneklemesini zorlaştırır. Sinyal seviyesi düşürmek için 1k–10k, pil ölçmek için 100k mertebesi tipiktir.

---

## 3.3 LED ve Akım Sınırlama Direnci

LED bir **diyottur** ve direnç gibi davranmaz. Üzerindeki gerilim kabaca sabit kalır; bu gerilime **ileri yön gerilimi ($V_f$)** denir. LED doğrudan bir pine bağlanırsa akımı sınırlayan hiçbir şey olmaz ve LED, pin ya da ikisi birden zarar görür. Bu yüzden LED'e **seri bir direnç** bağlanır:

$$R = \frac{V_{\text{kaynak}} - V_f}{I_{\text{LED}}}$$

| LED Rengi | Tipik $V_f$ |
| :--- | :--- |
| Kırmızı | ≈ 1.8 – 2.1 V |
| Sarı | ≈ 2.0 – 2.2 V |
| Yeşil (standart) | ≈ 2.0 – 2.4 V (parlak/saf yeşil ≈ 3.0 V) |
| Mavi / Beyaz | ≈ 2.9 – 3.3 V |

Kesin değer LED'in kendi datasheet'inde yazar. Bilinmiyorsa tablodaki değerler hesap için yeterlidir.

**Örnek (3.3V GPIO, kırmızı LED, $V_f = 2.0\text{V}$):**
- `220Ω` ile: $I = (3.3 - 2.0) / 220 \approx 5.9\text{ mA}$ ✅ (gösterge LED'i için yeterince parlak)
- `330Ω` ile: $I \approx 3.9\text{ mA}$ ✅ (biraz daha sönük)

> ⚠️ **Mavi LED + 3.3V tuzağı:** $V_f \approx 3.1\text{V}$ iken direnç üzerinde sadece $\approx 0.2\text{V}$ kalır. `220Ω` ile akım $\approx 0.9\text{ mA}$ olur ve LED çok sönük yanar ya da hiç yanmaz. Bu bir yazılım hatası değildir. Ya daha küçük direnç (ör. `100Ω`, envanterde yok) ya da 5V + transistör gerekir.

```text
  Doğru bağlantı (pin kaynak / source):     Alternatif (pin batırıcı / sink, active-LOW):
  GPIO ──[ 220Ω ]──►|── GND                 3.3V ──[ 220Ω ]──►|── GPIO
          (pin=1 → LED yanar)                        (pin=0 → LED yanar)
  ►| : LED (anot uzun bacak → katot kısa bacak)
```

---

## 3.4 Mikrodenetleyici Pin Akım Sınırları

GPIO pini bir **sinyal** çıkışıdır, güç kaynağı değildir. Her mikrodenetleyicinin datasheet'inde iki sınır vardır:
1. **Pin başına sınır:** Tek bir pinden çekilebilecek (source) veya pine akıtılabilecek (sink) akım.
2. **Toplam sınır:** Tüm pinlerin toplamı (VDD/GND hatlarının taşıyabileceği akım).

Bu değerler datasheet'te **"Absolute Maximum Ratings"** (aşılırsa kalıcı hasar) ve **"DC Characteristics"** (garanti edilen çalışma koşulları) tablolarındadır. Mutlak maksimuma yakın çalışmak **tasarım hatasıdır**.

| Mikrodenetleyici | Pin başına (yaklaşık) | Not |
| :--- | :--- | :--- |
| ESP32 | Varsayılan sürüş gücü ≈ 20 mA, en fazla ≈ 40 mA | Sürüş gücü yazılımla ayarlanır (`gpio_set_drive_capability`) |
| STM32 (çoğu seri) | Mutlak maks. ≈ 25 mA; lojik seviyeler ≈ 8 mA'de garanti | Toplam VDD akımına ayrıca bak |
| ATmega2560 (AVR) | Mutlak maks. 40 mA; önerilen ≈ 20 mA | Port grupları ve toplam için ayrı sınırlar var |
| RP2350 (Pico 2) | Sürüş gücü 2 / 4 / 8 / 12 mA seçilir | Varsayılan 4 mA |
| MSP430G2553 | ≈ 6 mA'de lojik seviyeler garanti | Tüm çıkışların toplamı ≈ 48 mA |

> **Kural:** Bir pinden **birkaç mA** çek. Bir LED olur; motor, röle, buzzer, LED şeridi olmaz. Daha fazlası için pin bir **anahtarı** (transistör/MOSFET) ya da bir **sürücüyü** kontrol eder.

> ⚠️ Tablodaki değerler yaklaşık ve örnek amaçlıdır. Kullandığın çipin datasheet'indeki tabloyu oku (Konu 14).

---

## 3.5 Motor, Servo ve Benzeri Yükler Neden Doğrudan Pine Bağlanmaz?

1. **Akım:** Küçük bir DC motor bile kalkışta yüzlerce mA çeker. SG90 servo zorlandığında ≈ 650 mA'e çıkabilir. Bu, pin sınırının 10–30 katıdır.
2. **Endüktif geri tepme:** Motor ve röle bobinleri akım kesildiğinde ters yönde yüksek bir gerilim darbesi üretir. Bu darbe korumasız bir pini yakabilir. Sürücü devrelerde bu yüzden **flyback (serbest geçiş) diyotu** bulunur.
3. **Gürültü ve gerilim çökmesi:** Motorun ani akım çekişi besleme hattını anlık olarak düşürür ve mikrodenetleyici **resetlenebilir** (brown-out).

**Çözüm:** Pin yalnızca **kontrol sinyali** üretir. Güç ayrı bir kaynaktan gelir:

```text
  MCU pin ──(sinyal: yön + PWM)──► [ Motor Sürücüsü / H-köprü ] ──► Motor
                                          ▲
  Pil / HW-131 (güç) ─────────────────────┘
  GND ────────────── ortak ───────────────┘   (bkz. 3.6)
```

SG90 servonun sinyal ucu doğrudan GPIO'ya bağlanır, çünkü bu uç yalnızca bilgi taşır. Servonun **besleme ucu (kırmızı)** ise ayrı bir 5V kaynağa bağlanır. Motor sürücüleri, H-köprü ve güç tasarımı ileride ayrı bir notta ele alınacak (planlı).

---

## 3.6 Ortak Toprak (GND)

Gerilim her zaman iki nokta arasında ölçülür. Mikrodenetleyicinin "3.3V = HIGH" dediği şey, **kendi GND'sine göre** 3.3V'tur. İki devre farklı kaynaklardan besleniyorsa ve GND'leri bağlı değilse, aralarındaki sinyalin ortak bir referansı yoktur:

- Sinyal rastgele okunur ya da hiç okunmaz.
- Akımın geri dönüş yolu olmadığı için devre beklenmedik yollardan (bazen pinlerin içinden) tamamlanmaya çalışır.

> **Kural:** Bir sinyal teliyle birbirine bağlanan **her** modülün GND'si ortak olmalıdır: mikrodenetleyici, sensör, servo kaynağı, motor sürücüsü, pil. Ayrı beslenen bir servo veya motor için de bu geçerlidir.

> ⚠️ **Breadboard tuzağı:** Bazı breadboard'larda kenardaki güç rayları **ortadan ikiye bölünmüştür**. Rayın bir yarısına verilen GND diğer yarısına gitmez. Şüphede multimetreyle süreklilik (continuity) testi yap.

---

## 3.7 Pull-up Direnci Değeri Nasıl Seçilir?

Konu 4'te pull-up direncinin neden gerektiği anlatıldı. Değerin kendisi de önemlidir:

- **Buton için:** Butona basıldığında akım $3.3\text{V} / R$ kadar boşa harcanır.
  - `10kΩ` → $0.33\text{ mA}$ ✅ (standart seçim)
  - `1kΩ` → $3.3\text{ mA}$ (gereksiz tüketim, pille çalışan cihazda kötü)
  - `1MΩ` → $3.3\text{ µA}$ (tüketim çok az ama hat gürültüye çok açık; uzun kabloda yanlış okumalar)
  - Mikrodenetleyicilerin **dahili** pull-up'ı genelde 30–50 kΩ civarındadır ve kısa kablolu bir buton için yeterlidir.
- **I2C için (Konu 13):** SDA/SCL hatları open-drain'dir ve hattı HIGH'a çeken tek şey pull-up direncidir. Hat kapasitansı ($C_b$) ile birlikte bir RC devresi oluşur ve yükselme süresi kabaca $t_r \approx 0.85 \times R \times C_b$ olur.
  - **Üst sınır (hız):** I2C standardı yükselme süresini sınırlar: Standard-mode (100 kHz) için ≤ 1000 ns, Fast-mode (400 kHz) için ≤ 300 ns. Örnek: $C_b = 100\text{ pF}$, $R = 4.7\text{k}\Omega$ → $t_r \approx 400\text{ ns}$. Bu 100 kHz için uygun, 400 kHz için fazla yavaş.
  - **Alt sınır (akım):** Cihazlar LOW çekerken ≈ 3 mA batırabilir: $R_{\min} = (3.3 - 0.4) / 3\text{ mA} \approx 970\Omega$.
  - Pratikte 3.3V'ta **2.2k–4.7k** arası kullanılır. Birçok sensör modülünde pull-up zaten takılıdır; birden fazla modül aynı hatta bağlanınca dirençler **paralel** olur ve toplam değer düşer.

---

## 3.8 Multimetre ile Temel Ölçümler

| Ölçüm | Nasıl bağlanır? | Ne zaman? |
| :--- | :--- | :--- |
| **Gerilim (V)** | Ölçülen elemana **paralel** (iki noktaya dokundur) | Besleme geldi mi, pin HIGH mı, bölücü doğru mu? |
| **Akım (A)** | Devreyi açıp **seri** bağla; prob ayrı (mA/A) soketinde | LED veya modülün gerçek tüketimi |
| **Direnç (Ω)** | Eleman **devrede enerjisizken** | Direnç değerini doğrulama (renk kodu yerine) |
| **Süreklilik (bip)** | Enerjisiz devrede iki uç arası | Kopuk kablo, breadboard rayı, lehim kontrolü |

> ⚠️ **En yaygın hata:** Prob akım soketindeyken gerilim ölçmeye çalışmak. Akım modunda multimetre neredeyse kısa devredir. Kaynağa paralel bağlanırsa kaynağı kısa devre eder ve multimetrenin sigortasını attırır.

---

## 📝 Ders Kaydı: Soru-Cevap (2026-12-18, Oturum 4)

| # | Bölüm | Soru Özeti | Öğrenci Cevabı | Değerlendirme |
|---|---|---|---|---|
| 1 | 3.1 | Ohm'u I için düzenle; 3.3V, 1 kΩ → akım | `I = V / R`, 3.3 mA | Doğru |
| 2 | 3.2 | 5V, 1k + 2k seri: toplam R, akım, 2k üzerindeki gerilim | 3 kΩ, 1.67 mA, 3.34 V | Doğru (formül öğrencinin hesabından kuruldu) |
| 3 | 3.2 | Dirençler ters takılırsa pin kaç V görür, sorun mu? | 1.67 V, 2.5 V altında HIGH okunmaz | Doğru; V_IH kavramı eklendi |
| 4 | 3.3 | 3.3V, kırmızı LED (V_f = 2.0V), 10 mA → R | İlk: "hesabı yapamadım". İki adıma bölündü: 1.3 V kalır → `R = V / I`, 130 Ω | Rehberlikle doğru; standart değer seçimi anlatıldı |
| 5 | 3.3 | Aynı LED, 220 Ω → akım | 1.3 V, 5.9 mA | Doğru, ipucusuz |
| 6 | 3.4–3.5 | 6V / 200 mA motor neden doğrudan GPIO'ya bağlanmaz? | Pin ~20 mA, motor 200 mA; pin 3.3V, motor 6V | Doğru; geri EMK eklendi |
| 7 | 3.6 | Servo ayrı 5V'tan beslenmiş, GND bağlanmamış → titriyor | "GND olmadığı için ölçüm yapamaz" | Doğru yönde; referans ve akım dönüş yolu tamamlandı |
| 8 | 3.7 | Pull-up 330 Ω / 10 kΩ basılı akım, hangisi? | 10 mA, 0.33 mA, 10k (daha az akım) | Doğru |
| 9 | 3.7 | Pull-up 1 MΩ olursa? | "Floating olmaz mı tekrardan" | Doğru; yavaş kenar (I2C) eklendi |
| 10 | 3.8 | Akım modunda probları pile dokundurmak | "Direnç az, kısa devre gibi olur" | Doğru |

**Gözlem:** Kavramlar hızlı oturdu. Zorlanılan tek yer, iki adımlı hesapta (önce gerilim farkı, sonra Ohm) adımları kendiliğinden ayırmak oldu.

### Bölüm Sonu Alıştırmaları (2026-12-18)

| # | Öğrenci Cevabı | Değerlendirme |
|---|---|---|
| 1 | 1.1V / 5 mA → 220 Ω | Doğru, ipucusuz |
| 2 | 1/110 A; mA'ya çevirmesi istenince 9.09 mA, güvenli | Doğru (birim çevirisi istenerek tamamlandı) |
| 3 | 2.5V, sınırın hemen üstünde, güvenli değil | Doğru, ipucusuz |
| 4 | Öğrenci örnek istedi; farklı sayılarla (12V, 3.3V sınır, 10k) örnek çözüldü. Sonra: 0.255, R1 = 300k, R2 = 100k, 2.4V, 24 µA | Örnek sonrası doğru |
| 5 | 3.3 mA; 10k veya dahili pull-up | Doğru, ipucusuz |
| 6 | Servo 5V ve yüksek akım ister; HW-131 5V'tan beslenir, GND'ler ortak | Doğru (sinyal → GPIO açıkça söylenmedi) |

---

## 🎯 Alıştırmalar

1. 3.3V'luk bir GPIO'dan yeşil bir LED'i ($V_f = 2.2\text{V}$) yaklaşık 5 mA ile sürmek için kaç ohm direnç gerekir? Envanterdeki hangi direnç uygun?
   <details><summary>Cevap</summary>

   $R = (3.3 - 2.2) / 0.005 = 220\Omega$. Envanterdeki `220Ω` birebir uygun.
   </details>

2. 5V ile çalışan CRIUS kartında kırmızı LED ($V_f = 2.0\text{V}$) `330Ω` ile bağlanırsa akım kaç mA olur? Pin sınırı için güvenli mi?
   <details><summary>Cevap</summary>

   $I = (5 - 2) / 330 \approx 9.1\text{ mA}$. ATmega2560 için önerilen ≈ 20 mA sınırının altında, güvenli.
   </details>

3. HC-SR04'ün 5V `Echo` çıkışı için iki `1kΩ` ile ($R_1 = R_2 = 1\text{k}\Omega$) bölücü kurulursa ESP32 pinine kaç volt gelir? ESP32 bunu güvenle HIGH okur mu? (ESP32 datasheet'inde $V_{IH,\min} = 0.75 \times V_{DD}$)
   <details><summary>Cevap</summary>

   $5 \times 1/2 = 2.5\text{V}$. $V_{IH,\min} = 0.75 \times 3.3 \approx 2.48\text{V}$. 2.5V bu sınırın hemen üzerinde: çalışabilir ama hiç pay yok, gürültü ve tolerans hatalı okumaya yol açar. Doğrusu $R_2 = 2\text{k}\Omega$ (iki `1kΩ` seri) → 3.33V. *Not: Konu 4'teki 2.0V eşiği genel bir örnektir; gerçek eşik her çipin datasheet'inde ayrı yazar.*
   </details>

4. Rover'ın 6xAA pilini (≈ 9V, yeni pillerle ≈ 9.6V) ESP32 ADC'si ile ölçmek istiyorsun. ESP-IDF belgelerine göre ESP32 ADC'si en yüksek zayıflatma ayarında ≈ 2.45V'a kadar doğru ölçer. Envanterdeki dirençlerle uygun bir bölücü kur. Bölücü pilden ne kadar akım çeker?
   <details><summary>Cevap</summary>

   Oran ≤ 2.45 / 9.6 ≈ 0.26 olmalı. $R_1 = 300\text{k}\Omega$ (üç `100kΩ` seri), $R_2 = 100\text{k}\Omega$ → oran 0.25 → $9.6 \times 0.25 = 2.4\text{V}$ ✅. Akım: $9.6 / 400\text{k}\Omega \approx 24\text{ µA}$, pil için ihmal edilebilir. Yazılımda okunan gerilim 4 ile çarpılır.
   </details>

5. Bir buton harici `1kΩ` pull-up ile bağlanmış ve cihaz pille çalışıyor. Butona basılı tutulduğunda ne kadar akım boşa gider? Bunun yerine ne önerirsin?
   <details><summary>Cevap</summary>

   $3.3 / 1000 = 3.3\text{ mA}$. `10kΩ` (0.33 mA) veya dahili pull-up kullanılmalı.
   </details>

6. SG90 servonun kırmızı (besleme) ucunu ESP32 kartının 3.3V pinine bağlamak neden yanlıştır? Doğru bağlantıda GND nasıl olmalı?
   <details><summary>Cevap</summary>

   Servo 5V ister ve hareket anında yüzlerce mA çeker. Kartın regülatörü bunu karşılayamaz, gerilim çöker ve ESP32 resetlenebilir. Servo HW-131'in 5V çıkışından beslenir. Sinyal ucu GPIO'ya gider. HW-131 GND'si ile ESP32 GND'si **ortaklanır**.
   </details>

---

## 🔧 Uygulamada ([embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab/blob/main/00_docs/proje_semasi_ve_132_proje_rehberi.md))

- **ESP32 P1** [`01_gpio_blink_and_button`](https://github.com/yigitardakidiman/embedded-systems-lab/tree/main/01_ESP_WROOM_32/01_beginner/01_gpio_blink_and_button) ✅: LED akım sınırlama direnci (3.3), pin akım sınırı (3.4), buton pull-up değeri (3.7).
- **ESP32 P5** `05_i2c_scan_bmp280_oled`: Aynı hatta iki modülün pull-up dirençlerinin paralel olması (3.7).
- **ESP32 P7** `07_ledc_servo_angle_control`: Servonun ayrı kaynaktan beslenmesi ve ortak GND (3.5, 3.6).
- **ESP32 P8** `08_hcsr04_distance_matrix_bar`: 5V → 3.3V gerilim bölücü (3.2).
- **ESP32 P10** `10_rover_motor_drive_basics`: Motorların sürücü üzerinden beslenmesi, pil gerilimini ADC ile ölçme (3.2, 3.5).

### 🔬 Uygulamadan: Breadboard'da "değiyor gibi görünen" bağlantı (ESP32 P1, 2026-12-19)
- **Belirti:** Kod çalışıyor ama LED hiç yanmıyor.
- **Sebep:** LED bacağı direncin satırı yerine **bir yandaki satıra** takılmıştı. Gözle bağlı görünür ama elektriksel olarak bağlı değildir. Breadboard'da yalnızca **aynı numaralı satırın, oluğun aynı tarafındaki 5 deliği** birbirine bağlıdır.
- **Eleme testi:** LED'in kablosu GPIO'dan alınıp kartın **3V3** pinine takıldı. Yine yanmayınca sorunun yazılımda değil devrede olduğu kesinleşti. Problemi ikiye bölüp hangi yarıda olduğunu bulmak, en hızlı hata ayıklama yöntemidir (Konu 14).

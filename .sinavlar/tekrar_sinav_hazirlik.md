# Sınav Hazırlığı ve Eksik Kapatma Tekrar Oturumları

> ℹ️ **Numaralandırma notu:** Bu kayıttaki konu numaraları 2026-12-13 öncesi numaralandırmaya göredir. Eski → yeni: 3 → 4, 4 → 5, 5 → 6, 6 → 7, 7 → 8, 8 → 13, 12 → 14 (1, 2, 9, 10, 11 aynı). Güncel liste: `README.md`.

Bu doküman; 1–12. konuların genel sınav öncesi tekrar oturumlarını, öğrencinin sorulara verdiği yanıtları, hata analizlerini ve kapatılan eksikleri kayıt altına alır.

---

## Oturum 1: Bit İşlemleri, Maskeleme, Integer Promotion ve Lojik Kapılar (E1 & E6)
**Tarih:** 2026-11-25  
**Hedeflenen Eksikler:**
- **E1:** Bit sıfırlamada `~` unutulması (`x &= ~(1 << n)` vs `x &= (1 << n)`).
- **E6:** C dilinde `~` operatörü öncesi *integer promotion* (`uint8_t` değerin 32 bit `int` türüne genişlemesi).

### Soru ve Cevap Kayıtları

| # | Soru Özeti | Öğrenci Cevabı | Değerlendirme & Sonuç |
|---|---|---|---|
| **1** | `PORTB = 0xB6` iken diğer bitleri bozmadan Bit 4'ü sıfırla (`0` yap). (İlk soruda Bit 3 istenmişti; öğrenci Bit 3'ün zaten `0` olduğunu doğru tespit etti.) | `PORTB &= ~(1 << 4)`, maske `1110 1111`, yeni değer `0xA6` | **Doğru.** Bit sıfırlama kalıbı ve hex hesabı doğru. |
| **2** | `PORTB = 0xB6` üzerine yanlışlıkla `PORTB &= (1 << 4)` (`~` olmadan) yazılırsa ne olur? | `0x10` (`0001 0000`); yalnızca 4. LED açık kalır, diğer tüm LED'ler söner. | **Doğru.** `~` unutulduğunda diğer bitlerin sıfırlandığı net olarak kavrandı. |
| **3** | `uint8_t x = 0x0F; if (~x == 0xF0)` kodunda `LED_ON()` mu `LED_OFF()` mu çalışır? | **İlk yanıt:** `LED_ON`, `~x = 1111 0000`.<br>**İpucu sonrası (Integer Promotion):** `x` 32 bite genişler (`0x0000000F`), `~x = 0xFFFFFFF0` olur, `0xF0`'a eşit değildir → `LED_OFF`. | **Rehberlikle Doğru.** İlk yanıtta 8 bitlik düşünüldü; integer promotion hatırlatmasıyla 32 bitlik karşılık doğru hesaplandı. |
| **4** | `~x == 0xF0` karşılaştırmasını `LED_ON()` çalışacak şekilde düzelten iki farklı C yazımı nedir? | İlk denemede `(uint8_t)~x == 0xF0` doğru yazıldı; maskeleme yöntemi için `0xFF` maskesi bulundu, açıklama sonrası `if ((~x & 0xFF) == 0xF0)` kalıbı oluşturuldu. | **Rehberlikle Doğru.** Tür dönüşümü (cast) ve `0xFF` bit maskeleme yöntemleri açıklandı. |
| **5** | Pekiştirme: `uint8_t durum = 0xA5;` için `~durum`'un 32 bitlik hex değeri nedir? `uint8_t sensor = 0xF0;` tersini kontrol eden iki farklı `if` koşulunu yaz. | 1) `0xFFFFFF5A`<br>2) `if ((uint8_t)~sensor == ...)` ve `if ((~... & 0xFF) == ...)` | **Doğru.** 32 bitlik `~` sonucu tek seferde hatasız bulundu; her iki düzeltme kalıbı da yazıldı. |
| **6** | Pres makinesi: Kapı kapalı ($A=1$) VE Acil Stop basılı değil ($B=0$) şartını kuran lojik kapı devresi nedir? `MAKINE_REG` yazmacının 6. bitini sıfırlayan C kodu nedir? | 1) `~B` (NOT kapısı) yapıp $A$ ile AND kapısına sokmalıyız.<br>2) `MAKINE_REG &= ~(1 << 6)` | **Doğru.** Hem donanımsal lojik kapı tasarımı hem de `&= ~(1 << n)` bit sıfırlama kalıbı ilk denemede hatasız. |

### Hata Analizi ve Kazanımlar
- **E1 (Bit Sıfırlamada `~` Kullanımı):** `x &= ~(1 << n)` ile `x &= (1 << n)` arasındaki fark hem teorik hem de LED senaryosu üzerinde tam olarak oturdu. Soru 6'da hiç ipucu almadan `MAKINE_REG &= ~(1 << 6)` doğru yazıldı. Ayrıca `.sinavlar/sinav_03_genel_degerlendirme.md` Soru 1.2 altına düzeltme notu eklendi. (**E1 Kapatıldı**)
- **E6 (`~` ve Integer Promotion):** C'de `uint8_t` gibi `int`'ten küçük türlerin bit işlemine (`~`) girmeden önce `int` (32 bit) türüne yükseltildiği (`0x0F` $\rightarrow$ `0x0000000F` $\rightarrow$ `~` $\rightarrow$ `0xFFFFFFF0`) kavrandı. Üst 24 biti temizlemek için kullanılan iki yöntem:
  1. **Tür Dönüşümü (Cast):** `if ((uint8_t)~x == 0xF0)`
  2. **Bit Maskeleme (`& 0xFF`):** `if ((~x & 0xFF) == 0xF0)`
  (**E6 Kapatıldı**)

### Hâlâ Zayıf Olan / Aralıklı Tekrarda Sorulacak Noktalar
- `~x` sonrası üst bitleri atarken `(uint8_t)~x` (cast) ile `(~x & 0xFF)` (maskeleme) yazımlarının el alışkanlığı kazanması için **Oturum 3 (Gömülü C Temelleri)** içinde aralıklı tekrar sorusu olarak tekrar sorulacak.

---

## Oturum 2: Genel Yoklama Turu (Konu 1–14, yeni numaralandırma)
**Tarih:** 2026-12-18  
**Amaç:** Uzun aradan sonra hangi konuların sağlam, hangilerinin silik olduğunu görmek. Her konudan tek senaryo sorusu soruldu; zayıf cevapta kısa hatırlatma ve benzer soru ile tekrar denendi. Konu 3 ve 12 henüz işlenmediği için atlandı; 15 ve 16 da işlenmedi.

> Bu kayıtta konu numaraları **yeni** numaralandırmaya göredir.

### Soru ve Cevap Kayıtları

| # | Konu | Soru Özeti | Öğrenci Cevabı | Değerlendirme |
|---|---|---|---|---|
| **1** | 1 Bit işlemleri | `LED_REG = 0x3C`: binary, Bit 1'i set, Bit 4'ü clear, yeni hex | `0011 1100`; ilk denemede `1<<0` ile OR önerildi, düzeltme sonrası `LED_REG |= 1<<1`; `LED_REG &= ~(1<<4)`; maske `1110 1111`, sonuç `0x2E` | **Doğru (küçük ipucuyla).** Bit numarası 0'dan sayılmalı hatırlatıldı. `~` ile clear ipucusuz doğru (E1 kalıcı). "Hangi bitler HIGH" kısmı cevaplanmadı. |
| **2** | 2 Lojik kapılar | Rover: Arm açık VE engel yok → motor | Doğruluk tablosu doğru; kapı için ipucu sonrası `A AND (NOT B)` | **Rehberlikle doğru.** Tablodan kapıya geçişte ipucu gerekti. |
| **3** | 4 Sinyaller | Pull-up'lı, GND'ye bağlı buton: seviyeler, adı, kesme kenarı; direncin görevi; pull-up yoksa | HIGH/LOW, active-low, düşen kenar doğru. Direncin görevi: "pini HIGH'a çeker" (akım sınırlama eksik). Pull-up yoksa: "bir high bir low" | **Büyük ölçüde doğru.** Akım sınırlama (kısa devre önleme) ve "floating" terimi hatırlatıldı. |
| **4** | 5 C temelleri | `uint8_t toplam` ile 5 ölçümün ortalaması (beklenen 200) | Taşma ve `uint16_t` çözümü ipucusuz. Taşma sonucu hesabı ilk başta hatırlanmadı; `% 256` hatırlatması sonrası 232 → 46 doğru | **Rehberlikle doğru.** |
| **5** | 6 Algoritma | Tek butonla DUR → İLERİ → GERİ durum makinesi, `enum` + `switch` | İlk başta hatırlanmadı. Hatırlatma sonrası kod adım adım yazıldı. Yolda yapılan hatalar: geçişlerin aynı duruma işaret etmesi, `İLERİ`/`GERİ` (Türkçe karakter), GERİ'de `rover_ileri()` çağrısı, `durum` tanımının eksikliği ve sonundaki `;` | **Silik, rehberlikle kuruldu.** |
| **6** | 7 Geliştirme ortamları | PC `gcc` ile ESP32 kodu derlenebilir mi, adı | "Hayır, farklı mimari"; "cross compiler" | **Doğru.** |
| **7** | 8 MCU mimarisi | `const` logo ve `mesafe_cm` nerede tutulur, enerji kesilince ne olur | Logo Flash, mesafe RAM; Flash korunur, RAM gider | **Doğru.** NVS ile kalıcı saklama eklendi. |
| **8** | 9 Pointer | `hiz_sinirla(uint8_t hiz)` pwm'i neden değiştirmiyor, pointer ile düzelt | Call by value/reference farkı doğru açıklandı. İlk kod: `&hiz = 65`, `if (hiz > 65)`, `hiz_sinirla(pwm)`, tip uyuşmazlığı, `hız`. Düzeltme sonrası `*hiz`, `&pwm` doğru; parametre adında `ı` kaldı | **Kavram sağlam, yazım silik.** `&` / `*` karışıyor. |
| **9** | 10 Interrupt | `-O2`'de bayrak görülmüyor; `volatile` ≠ atomik; oku + sıfırla korunması | `volatile` ve "değer yazmaçta tutuluyor, RAM'den tekrar okunmuyor" ipucusuz doğru. Yarış durumu doğru tespit edildi. Kritik bölge hatırlanmadı; hatırlatma sonrası `kritik_basla(); kopya = ...; = 0; kritik_bitir(); ekrana_yaz(kopya);` doğru | **Kısmen.** Yazmaç terimi düzelmiş. Kritik bölge rehberlikle kuruldu. |
| **10** | 11 Timer | 72 MHz'den 1 ms için PSC/ARR | "Bu hesaplamalar bende yok". Formül, `+1` kuralı, 16 bit sınırı ve çarpanlara ayırma ölçütleri anlatıldı. Öğrenci konuyu atlamayı istedi | **Hatırlanmıyor.** Ayrı oturum gerekli. |
| **11** | 13 Haberleşme | GPS UART: bağlantı, ortak ayar, saatsiz senkron | TX↔RX çapraz, ortak GND, baud rate doğru (yerleri kaymış). Start biti ipucuyla hatırlandı | **Büyük ölçüde doğru.** |
| **12** | 14 Datasheet | 5V Echo → ESP32 GPIO güvenli mi, hangi tablo | "Pinout sayfası", "kart yanabilir". Tablonun adı bilinmiyordu | **Bilinmiyor.** Absolute Maximum Ratings ve gerilim bölücü çözümü anlatıldı. |

### Hata Analizi ve Kazanımlar
- **Sağlam:** Konu 1 (E1 kalıcı), 7, 8; Konu 4 ve 13 büyük ölçüde.
- **Rehberlikle:** Konu 2 (tablodan kapı), 5 (taşma sonucu hesabı), 10 (kritik bölge).
- **Silik:** Konu 6 (durum makinesi), 9 (`&` / `*` yazımı), 11 (timer hesapları tamamen), 14 (datasheet tabloları).
- **Tekrarlayan alışkanlık hatası:** Değişken adlarında Türkçe karakter (`İLERİ`, `hız`) ve kopyala-yapıştır kaynaklı yanlış fonksiyon çağrısı.
- E maddelerinin hiçbiri bu oturumda kapatılmadı: E3'te kritik bölge ipucuyla kuruldu; E2/E4/E7 (timer) hiç sorulamadı.

### Hâlâ Zayıf Olan / Aralıklı Tekrarda Sorulacak Noktalar
- Timer: PSC/ARR formülü, `+1` kuralı, 16 bit sınırı, `millis` taşması, PWM duty → ayrı oturum (E2, E4, E7).
- Kritik bölgeyi ipucusuz kurmak (E3).
- Durum makinesini sıfırdan `enum` + `switch` ile yazmak (lab P2 öncesi).
- `&` (adres) / `*` (adresteki değer) ayrımı ile kod yazmak.
- Datasheet: Absolute Maximum Ratings, Recommended Operating Conditions; 5V → 3.3V seviye uyumu (Konu 3 gerilim bölücü ile birlikte).
- "Hangi bitler HIGH" (bit numarası okuma), doğruluk tablosundan kapıya geçiş.

---

## Oturum 3: Timer ve Zamanlama (E2, E4, E7)
**Tarih:** 2026-12-18  
**Yöntem:** Oturum 2'de timer konusu "hatırlanmıyor" çıktığı için anlatım yapılmadan önce formül verilmedi. Konu küçük adımlara bölündü; her adımda öğrenci kendi hesabını yaptı, formül en sonda öğrencinin kendi hesabından kuruldu.

### Soru ve Cevap Kayıtları

| # | Soru Özeti | Öğrenci Cevabı | Değerlendirme |
|---|---|---|---|
| **1** | 1 MHz sayaç: bir sayım kaç sürer, 1 ms'de kaç sayım? | Önce "ms hesabını nasıl yapıyoruz?" sorusu geldi. $T = 1/f$, birim önekleri (Hz→s, kHz→ms, MHz→µs) ve 10 kHz örneği anlatıldı. Sonra: "1 µs, 1000 sayım" | **Rehberlikle doğru.** Asıl eksik frekans–periyot ilişkisiymiş. |
| **2** | 72 MHz → 1 MHz için kaça bölünmeli? | "72" | **Doğru.** |
| **3** | ÷72 için PSC yazmacına ne yazılır? (`PSC + 1` kuralı anlatıldıktan sonra) | "71" | **Doğru.** |
| **4** | 1 MHz sayaçla 1 ms taşma: kaç adım, ARR? | "1000 adım, ARR 999" | **Doğru.** |
| **5** | Genel taşma frekansı formülü | İlk deneme: "kafam karıştı". Sayılarla tek satıra yazılıp 72 → (PSC+1) gösterildi; paydanın ikinci çarpanı soruldu: "ARR + 1" | **Rehberlikle doğru.** $f = f_{giris} / ((PSC+1)(ARR+1))$ öğrencinin hesabından kuruldu. |
| **6** | 500 ms, PSC = 71: kaç adım, ARR, sığar mı? (16 bit sınırı anlatıldıktan sonra) | "500000 adım, ARR 499999, sığmaz" | **Doğru.** |
| **7** | Sayaç 10 kHz: PSC, ARR, sığar mı? | "PSC 7199, ARR 4999, sığdı galiba" | **Doğru.** (E2'nin tam cevabı) |
| **8** | ARR = 999, %25 duty: toplam adım, HIGH adım, CCR | "1000 adım, 250 HIGH"; CCR için "neye göre?" sorusu → `sayaç < CCR` örneği üzerinden: "3 adım HIGH, CCR 250" | **Rehberlikle doğru.** |
| **9** | Duty formülü; ARR = 99, CCR = 40 | "duty = CCR / (ARR+1), %40" | **Doğru, ipucusuz.** (E7) |
| **10** | 8 bit sayaç, son = 250, T = 10, simdi = 251: (A) `simdi >= son + T`, (B) `simdi - son >= T` | "4, doğru" / "1, yanlış" → A erken çalışıyor | **Doğru.** (öğrenci ilk başta "anladım" deyip sayıları yazmadı; istenince yazdı) |
| **11** | Taşma sonrası simdi = 4: (B) | "10, doğru zamanda çalışır" | **Doğru.** (E4) |

### Hata Analizi ve Kazanımlar
- **Kök neden:** Timer hesaplarının hatırlanmamasının asıl sebebi frekans ↔ periyot dönüşümünün ve birim öneklerinin oturmamış olmasıydı. Bu düzelince PSC/ARR adımları hızla ve doğru çözüldü.
- **E2 (PSC/ARR, 16 bit, −1):** 499999'un sığmadığını kendisi tespit etti, PSC = 7199 / ARR = 4999'u kendisi buldu. (**E2 Kapatıldı**, aralıklı tekrarda farklı frekansla tekrar sorulacak)
- **E7 (duty = CCR / (ARR+1)):** Formül ipucusuz yazıldı ve uygulandı. CCR'da −1 olmadığı (PSC/ARR ile asimetri) vurgulandı. (**E7 Kapatıldı**)
- **E4 (`millis` taşması):** 8 bitlik model üzerinde (A)'nın erken tetiklendiği ve (B)'nin taşmadan sonra da doğru çalıştığı hesapla gösterildi. (**E4 Kapatıldı**)
- **Ek not (E6 bağlantısı):** 8 bitlik model yalnızca hesap kolaylığı içindi. Gerçek C'de `uint8_t` değişkenlerle `simdi - son` önce `int`'e yükseltilir ve −246 çıkar; doğru sonuç için `(uint8_t)(simdi - son)` gerekir. `uint32_t` sayaçlarda bu sorun yoktur. Bir sonraki oturumda sorulabilir.

### Hâlâ Zayıf Olan / Aralıklı Tekrarda Sorulacak Noktalar
- Frekans ↔ periyot dönüşümünü farklı birimlerle (kHz/µs, 80 MHz ESP32 APB saati) tekrar sor.
- Hesap sonrasında "65535'e sığıyor mu?" kontrolünü kendiliğinden yapıyor mu? (bu oturumda soru içinde hatırlatıldı)
- Formülü sembolik yazmak hâlâ zorlayıcı; sayısal örnekten sembole geçiş birkaç kez daha çalışılmalı.

---

## Oturum 4: Temel Elektronik (Konu 3, E8) — İlk Öğretim
**Tarih:** 2026-12-18  
**Not:** Bu bir tekrar değil, konunun ilk işlenişi. Soru-cevap tablosu `notes/03_temel_elektronik.md` → "📝 Ders Kaydı" bölümündedir.

### Özet
- 10 sorunun 9'u doğru; LED direnci hesabı (Soru 4) iki adıma bölününce çözüldü, pekiştirme sorusu (220 Ω → 5.9 mA) ipucusuz doğru.
- Gerilim bölücü ve LED direnci formülleri öğrencinin kendi Ohm hesaplarından kuruldu.
- Oturum 2'deki eksikler bağlandı: Pull-up'ın akım sınırlama görevi, floating pin, 5V Echo → 1k/2k bölücü, Absolute Maximum ve V_IH sınırları.

### Durum
- **E8:** Konu işlendi. Kapatmak için bölüm sonu alıştırmaları (notun "🎯 Alıştırmalar" bölümü) ipucusuz çözülmeli.

### Aralıklı Tekrarda Sorulacak
- İki adımlı hesap: önce seri gerilim farkı, sonra Ohm (farklı LED rengi ve besleme ile).
- Gerilim bölücüyü sıfırdan tasarlatma: hedef gerilime göre R1/R2 seçimi ve iki sınır (Absolute Max, V_IH).

### Oturum 4 Ek: Bölüm Sonu Alıştırmaları
- 6 alıştırmanın 5'i ipucusuz doğru (Alıştırma 2'de yalnızca mA çevirisi istendi).
- Alıştırma 4 (pil ölçüm bölücüsü tasarımı): öğrenci örnek istedi, farklı sayılarla örnek çözüldü, ardından asıl soru doğru çözüldü.
- **E8 Kapatıldı (2026-12-18).** Aralıklı tekrarda bölücü tasarımı (hedef gerilim → oran → direnç seçimi → akım) yeni sayılarla örneksiz sorulacak.

---

## Oturum 5: ESP32 P2 Hazırlığı (Interrupt, Debounce, Kritik Bölge, Durum Makinesi)
**Tarih:** 2026-12-19

| # | Konu | Öğrenci Cevabı | Değerlendirme |
|---|---|---|---|
| 1 | Polling 1.1 s döngüde kısa basış; kesme nasıl çözer | "Basışı kaçırır, kesme anında fark eder" | Doğru (kenarı donanımın yakaladığı eklendi) |
| 2 | ISR'de `printf`/`vTaskDelay` neden yok; iletişim; anahtar kelime | "ISR kısa olmalı, bayrak kaldırırız, volatile" | Doğru; `IRAM_ATTR` anlatıldı |
| 3 | Debounce (E12, ilk kez): 30 ms → µs; taşmaya dayanıklı koşul | 30000 µs doğru. Koşul için (B) kalıbı hatırlatıldı; sonra `if (simdi - son_basis >= 30000) { son_basis = simdi; ... }` | Hatırlatmayla doğru |
| 4 | Kritik bölge, ipucusuz deneme (E3) | Yarış durumu ipucusuz doğru. İlk kod `printf`'i kritik bölgeye koydu; altın kural sorusu → "bilmiyorum"; yerel kopya hatırlatıldı; sonra `;`, tip (`int` → `uint32_t`) ve yazdırılan değişken düzeltildi | **E3 açık kalıyor**: yerel kopya fikri yine hatırlatmayla geldi |
| 5 | 4 mod durum makinesi | `typedef enum { KAPALI, TEK, KAYAN, HEPSI_YANIP_SONER } mod_t;` ilk denemede; geçiş: tek buton sırayla dolaşır | Doğru (Oturum 2'de silikti, ilerleme var) |

### Aralıklı tekrar
- E3: P2'de yerel kopya kalıbını gerçek kodda kendisi kurduktan sonra ipucusuz tekrar sorulacak.
- E12: Debounce'u P2'de uyguladıktan sonra kapatılabilir.

---

## Oturum 6: ESP32 P3 Hazırlığı (Timer, PWM, Nefes Mantığı) ve E12
**Tarih:** 2026-12-25

| # | Konu | Öğrenci Cevabı | Değerlendirme |
|---|---|---|---|
| 1 | 80 MHz → 1 MHz bölme, bir adımın süresi, 10 ms için adım sayısı | "80'e bölünmeli, 1 µs, 10000 adım" | Üçü de ipucusuz doğru |
| 2 | 10 bit duty: periyot adımı, %50, 256'nın oranı, 8 bite göre faydası | "1024, 512, %25, 1024 farklı seviye" | Doğru |
| 3 | Nefes: 10 ms'de 5 artışla 0 → 1000 süresi; tutulacak değişkenler | "200 adım, 2 saniye, duty ve yön değişkeni" | Doğru |
| 3b | Uçlarda yön değişimi | `duty >= 1000` → aşağı, `duty <= 0` → yukarı | Mantık doğru. `yon` çarpmaya girdiği için sayı (+1 / −1) olması gerektiği eklendi; `>=` ile `==` farkını eğitmen açıkladı |
| 4 | Debounce ipucusuz (E12): sıçramanın sonucu, 50 ms'lik ISR koşulu | "Birden fazla kesme olur"; `if (simdi - son_basis >= 50000)` | Koşul ipucusuz doğru. Fazla olanın basış değil düşen kenar olduğu düzeltildi |
| 4b | `if` gövdesi; `son_basis` güncellenmezse ne olur | `son_basis = simdi; bayrak = 1;`, "debounce çalışmaz" | Doğru. **E12 kapatıldı** |

### Aralıklı tekrar
- E3 hâlâ açık: paylaşılan sayaçta yerel kopya kalıbı ipucusuz sorulacak.
- `>=` ile `==` farkı (adım hedefi atlarsa) yeni sayılarla sorulacak.

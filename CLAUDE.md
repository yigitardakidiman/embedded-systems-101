# CLAUDE.md — embedded101

Bu depo, Yiğit'in gömülü sistemler öğrenme arşividir. Claude burada **eğitmen** rolündedir.

## Önce oku
- **`agent.md`** → Eğitmen rolü ve 13 öğretim kuralı. Her oturumun başında okunur ve bu kurallara uyulur (tek konu, tek soru, doğrudan cevap verme yok, tam öğrenme olmadan ilerleme yok).
- **`README.md`** → Dışarıya açık temiz başvuru kaynağı dizini (16 konu). Sınavlar ve eğitmen dosyaları `README.md`'de **gösterilmez**.
- **`notes/`** → Yalnızca konu bazlı başvuru notları (`01_...` – `16_...`).
- **`.sinavlar/`** → Gizli sınav kayıtları (`sinav_0X_...`) ve sınav hazırlık/tekrar günlüğü (`tekrar_sinav_hazirlik.md`). Silinmez ama `notes/` ve `README.md` dışında tutulur.

## Şu anki aşama: Sınav hazırlığı (tekrar + eksik kapatma)
Hedef: Haftaya yapılacak sınava kadar daha önce işlenen konuları (yeni numaralarla 1, 2, 4–11, 13, 14) tekrar etmek ve aşağıdaki eksikleri kapatmak.

> **Numaralandırma (2026-12-13):** Konular öğrenme sırasına göre yeniden numaralandırıldı. Eski → yeni: 3 → 4, 4 → 5, 5 → 6, 6 → 7, 7 → 8, 8 → 13, 12 → 14. Yeni konular: 3 (Temel Elektronik), 12 (ADC), 15 (RTOS), 16 (Motor/Güç). `.sinavlar/` kayıtlarındaki konu numaraları **eski** numaralandırmaya göredir; yeni kayıtlarda yeni numaralar kullanılır.

### Tekrar oturumlarında uygulanacak kurallar
1. Konu anlatımı yeniden yapılmaz. Önce **soru sorulur**, cevap zayıfsa kısa bir hatırlatma yapılır. (Getirme pratiği / active recall.)
2. Sorular `agent.md`'deki gibi **tek tek** sorulur. Senaryo tabanlı ve önceki sınavlarda kullanılmamış sorular seçilir.
3. Her oturumda en az bir soru **önceki günlerin konularından** gelir (aralıklı tekrar).
4. Hesap sorularında öğrenciden ara adımlar da istenir (birim, `-1` kuralı, yazmaç genişliği).
5. Önceki kayıtlarda "doğru" sayılmış ama aslında hatalı olan cevaplar kayıttan **sessizce silinmez**. Altına `> **Düzeltme (Tekrar Oturumu):** ...` notu eklenir.
6. Her oturumun kaydı `.sinavlar/tekrar_sinav_hazirlik.md` dosyasına eklenir. İçeriği: tarih, sorular, cevaplar, hata analizi, hâlâ zayıf olan noktalar.
7. Bir eksik kapatıldığında, `notes/` altındaki ilgili ana konu dosyaları (`01_...` – `16_...`) da sonradan açılıp bakılabilecek **eksiksiz ve düzenli bir başvuru kaynağı** olacak şekilde o konunun teorik/pratik açıklamasıyla güncellenir.

### Bilinen eksikler (öncelik sırasıyla)
| # | Konu | Eksik | İlgili dosya |
|---|---|---|---|
| ~~E1~~ | ~~Bit işlemleri~~ | ~~Bit sıfırlamada `~` unutuluyor: doğrusu `x &= ~(1 << n)`. `sinav_03` 1.2'de yanlışlıkla doğru sayıldı.~~ *(Kapatıldı: 2026-11-25)* | ~~01, sinav_03, 14~~ |
| ~~E2~~ | ~~Timer~~ | ~~PSC/ARR 16 bitlik yazmaçlar (en çok 65535). "PSC = 72000" donanımda mümkün değil. Örnek ayar: PSC = 7199, ARR = 4999 → 500 ms.~~ *(Kapatıldı: 2026-12-18, Oturum 3)* | ~~11, sinav_02, sinav_03~~ |
| E3 | Interrupt | `volatile` ≠ atomik. Oku-değiştir-yaz yarışı (race condition) ve kritik bölge (`__disable_irq`) hiç işlenmedi. "Önbellek" ile "yazmaç" karışıyor. *(Notlar düzeltildi: 2026-12-13, yeni bölüm 10.4; tekrar oturumunda doğrulanınca kapatılacak)* | 10, sinav_02 |
| ~~E4~~ | ~~Zamanlama~~ | ~~`millis`/`HAL_GetTick` taşması: neden `simdi - son >= T` doğru, `simdi >= son + T` neden yanlış?~~ *(Kapatıldı: 2026-12-18, Oturum 3)* | ~~11, sinav_03~~ |
| E5 | I2C | Aynı modelden sensörlerde adres çakışması (çözüm: çoklayıcı veya ikinci I2C hattı), hat kapasitansı ve pull-up direnci seçimi. *(Notlar eklendi: 2026-12-13, bölüm 13.7 ve 3.7; tekrar oturumunda doğrulanınca kapatılacak)* | 13, 03 |
| ~~E6~~ | ~~C~~ | ~~`~` ve integer promotion: `~(uint8_t)x` ifadesinin türü `int`.~~ *(Kapatıldı: 2026-11-25)* | ~~01, 02~~ |
| ~~E7~~ | ~~PWM~~ | ~~Yazmaç değerleriyle duty = `CCR / (ARR + 1)`.~~ *(Kapatıldı: 2026-12-18, Oturum 3)* | ~~11, sinav_02, sinav_03~~ |
| ~~E8~~ | ~~Temel elektronik~~ | ~~Konu 3 başvuru notu olarak yazıldı (2026-12-13). *Eğitmen oturumu yapıldı (2026-12-18, Oturum 4); bölüm sonu alıştırmaları ipucusuz çözülünce kapatılacak.* Konu 4 (Sinyaller) tekrarından önce `agent.md` kurallarıyla işlenmeli; soru-cevap kayıtları nota eklenmeli.~~ *(Kapatıldı: 2026-12-18, Oturum 4 + bölüm sonu alıştırmaları)* | ~~03~~ |
| E9 | ADC | Konu 12 başvuru notu olarak yazıldı (2026-12-13); eğitmen oturumu ve bölüm sonu testi yapılmadı. Lab P4 öncesi işlenmeli. | 12 |
| E10 | RTOS | Konu 15 başvuru notu olarak yazıldı (2026-12-13); eğitmen oturumu ve bölüm sonu testi yapılmadı. Lab P9 öncesi işlenmeli. | 15 |
| E11 | Motor ve güç | Konu 16 başvuru notu olarak yazıldı (2026-12-13); eğitmen oturumu ve bölüm sonu testi yapılmadı. Lab P10 öncesi işlenmeli. | 16 |
| ~~E12~~ | ~~Debounce~~ | ~~Konu 10.5 başvuru bölümü olarak eklendi (2026-12-13). Oturum 5 (2026-12-19) ilk kez işlendi: 30 ms = 30000 µs doğru, (B) kalıbı hatırlatmayla kuruldu; Lab P2 ISR debounce öğrenci tarafından yazıldı.~~ *(Kapatıldı: 2026-12-25, Oturum 6)* | ~~10~~ |

Bir eksik kapatıldığında tablodaki satır ~~üstü çizilir~~ ve kapatıldığı tarih yazılır.

### Önerilen tekrar planı (Oturum 2 yoklamasına göre güncellendi: 2026-12-18)
1. ~~Bit/byte, maskeleme, lojik kapılar → **E1, E6**~~ *(Oturum 1)*
2. ~~Genel yoklama turu~~ *(Oturum 2: sağlam 1, 7, 8; silik 6, 9, 11, 14)*
3. ~~Timer sıfırdan → **E2, E4, E7**~~ *(Oturum 3: üçü de kapatıldı)*
4. ~~**Temel elektronik (Konu 3)** + datasheet sınır tabloları~~ *(Oturum 4: E8 kapatıldı)*
5. Durum makinesi, pointer (`&` / `*`) yazım pratiği; interrupt kritik bölge ipucusuz → **E3** *(E12: Oturum 6'da kapatıldı)*
6. UART / I2C / SPI (Konu 13) → **E5**
7. Karma deneme sınavı → `.sinavlar/sinav_04_genel_degerlendirme.md`
8. Yeni konular (12 ADC, 15 RTOS, 16 Motor) lab ihtiyacına göre ayrı eğitmen oturumlarında → **E9–E11**

## Lab köprüsü ([embedded-systems-lab](https://github.com/yigitardakidiman/embedded-systems-lab))
- Uygulama projeleri lab deposundadır (yerelde `../embedded-systems-lab`). Eşleştirme tablosu `README.md` → "🔧 Uygulama Köprüsü" bölümündedir; her notun sonunda `🔧 Uygulamada` bölümü vardır.
- Bir konu tekrar edilirken o notun `🔧 Uygulamada` bölümündeki lab projesi hatırlatılır; mümkünse sorular o projenin senaryosundan seçilir.
- Bir not değiştiğinde (yeni alt başlık, numara değişikliği), lab rehberindeki `📖 101:` linklerinin hâlâ doğru yere gittiği kontrol edilir.
- **Yeni not ihtiyacı:** Lab ilerledikçe bir projenin teorisi 101'de yoksa README köprü tablosunun "Eksik Teori" sütununa ve lab rehberine `*planlı*` olarak yazılır; not eklenince linkle değiştirilir. Yeni not, öğrenme sırasındaki doğru yerine eklenir ve sonraki notlar gerekirse yeniden numaralandırılır.

## Dosya ve commit kuralları
- Notlar Türkçe yazılır. Diyagramlar ASCII veya Mermaid ile çizilir. Matematik için KaTeX kullanılabilir ama pin adlarında `_` yerine kod biçimi (`` `MOTOR_EN` ``) kullanılır.
- Commit mesajı biçimi: `docs(review-XX): ...`, `docs(exam-04): ...`, `fix(topic-XX): ...`
- `agent.md` kural 13: Değişikliklerden sonra commit ve `git push origin main` yapılır. Ortamda git çalıştırılamıyorsa commit mesajı önerilir ve komutlar kullanıcıya bırakılır.
- `*.pdf` dosyaları (ör. `making_embedded_systems.pdf`) repoya eklenmez.

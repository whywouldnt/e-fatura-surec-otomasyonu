<div align="center">

<img src="assets/hero.svg" alt="Defterden faturaya, tek mesajla — e-Fatura Süreç Otomasyonu" width="100%">

<br/>

[![Durum](https://img.shields.io/badge/durum-canlıda%20·%20ilk%20gerçek%20kesim%20Aralık%202026-22c55e?style=flat-square)](#-yol-haritası)
[![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Telegram](https://img.shields.io/badge/Telegram-Bot%20API-2CA5E0?style=flat-square&logo=telegram&logoColor=white)](https://core.telegram.org/bots/api)
[![UBL-TR](https://img.shields.io/badge/UBL--TR-2.1-0f766e?style=flat-square)](#-teknoloji)
[![Testler](https://img.shields.io/badge/testler-845%20geçiyor-22c55e?style=flat-square&logo=pytest&logoColor=white)](#-sayılarla)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)](#-teknoloji)
[![Docker](https://img.shields.io/badge/Docker-7%2F24-2496ED?style=flat-square&logo=docker&logoColor=white)](#-altyapı)

**[Nasıl çalışır](#-nasıl-çalışır) · [Mimari](#-mimari) · [Güvenlik ağı](#-güvenlik-ağı) · [Altyapı](#-altyapı) · [Yol haritası](#-yol-haritası) · [İletişim](#-iletişim)**

</div>

---

## 🥖 Hikâye

Bu proje bir **aile fırınının** ay başı derdinden doğdu.

Fırın her gün onlarca bakkala, markete ve büfeye ekmek dağıtıyor. Teslimatlar bir **çetele defterine** el yazısıyla işleniyor. Her ayın ilk haftası, geçen ayın tamamı tek tek faturaya dönüşmek zorunda: portala gir, alıcıyı bul, VKN'yi kontrol et, kalemleri yaz, KDV'yi hesapla, kaydet… her esnaf için yeniden.

Bu iş saatler alıyor ve hata affetmiyor. Kesilmiş bir faturayı geri almak zahmetli, numaralar müteselsil, bir kuruşluk fark bile sorun.

**Bu bot o saatleri bir mesaja indiriyor:** aklındakini yaz ya da deftere bakıp sesli mesajla oku. Gerisini bot hazırlar, sen yalnızca onaylarsın.

Fırınla başladı, bugün su bayisi, yumurta, mermer ve berber gibi farklı KDV düzenine sahip sektörlere ve birden fazla firmayı yöneten mali müşavirlere de hizmet verecek şekilde genişledi.

---

## 💬 Nasıl çalışır

<div align="center">
<img src="assets/sohbet.svg" alt="Telegram sohbeti: serbest metinden iki alıcılı fatura taslağına, onay butonları ve '/' komut menüsü" width="100%">
</div>

<br/>

| | |
|:--|:--|
| **1 · Gönder** | Serbest bir mesaj (`yıldız 1200 ekmek 8,5 tl, çınar 400 simit`) ya da bir **sesli mesaj**. Yazım hatası, kısaltma, Türkçe karakter eksikliği sorun değil. |
| **2 · Kontrol et** | Bot esnafı rehberden bulur, e-Fatura mı e-Arşiv mi olduğunu belirler, KDV'yi hesaplar ve tarihi dönem sonuna (önceki ayın son günü) ayarlar. Sonuç tek bir **taslak kartında** görünür. |
| **3 · Onayla** | `✅ Onayla ve Kes` ile faturalar UBL-TR 2.1 olarak işletmenin entegratörüne (Veriban, Uyumsoft ya da İzibiz) gider. PDF'ler ve muhasebeciye hazır **icmal (CSV)** aynı sohbete döner. |

> Bot sohbette `/` yazıldığında tüm komutları açıklamalarıyla listeler. Yöneticinin menüsünde maliyet ve numara yönetimi komutları da görünür; müşterilerinkinde görünmez.

---

## 🏗 Mimari

<div align="center">
<img src="assets/akis.svg" alt="İşlem hattı: girdi → LLM ayrıştırma → deterministik hesap → insan onayı → entegratör SOAP" width="100%">
</div>

<br/>

Temel tasarım kararı şu: **Yapay zeka yalnızca okur, hiçbir zaman hesaplamaz.**

LLM'in işi dağınık girdiyi şemaya bağlı yapılandırılmış veriye çevirmekle bitiyor. Esnaf eşleştirme, ürün bazlı KDV oranı, matrah ve toplam tamamen deterministik Python kodunda (`Pydantic v2` + `decimal.Decimal`, `ROUND_HALF_UP`) yapılıyor. Böylece aynı girdi her zaman aynı kuruşu verir. Model yanılsa bile hata taslak kartında görünür ve onaydan geçemez.

<details>
<summary><b>Entegratör bağlantısının ayrıntıları</b></summary>

<br/>

- **Üç entegratör, tek akış.** Veriban, Uyumsoft ve İzibiz destekleniyor. Numara, hesap, onay ve hata kuralları tek bir ortak tabanda; her entegratör yalnızca gönderim, sorgu, PDF ve iptal kısmını kendi diliyle yazıyor. Yeni bir entegratör eklemek bu küçük katmanı yazmak kadar.
- **Doğrudan SOAP.** Tarayıcı otomasyonu yok. Bot, entegratörlerin resmi SOAP uç noktalarıyla asenkron `httpx` üzerinden konuşuyor. İlk sürümdeki tarayıcı robotu (Playwright) tamamen kaldırıldı.
- **Çift oturum.** e-Fatura ve e-Arşiv için ayrı oturumlar tutuluyor. Süre dolunca kilit altında yenileniyor ve istek kesintisiz tekrarlanıyor.
- **Mükellef sorgusu.** Alıcının e-Fatura mükellefi olup olmadığı ve GİB posta kutusu etiketi canlı sorgulanıyor, önbellekte tutuluyor.
- **Paketleme.** UBL-TR 2.1 XML hazırlanıyor, ZIP'leniyor, MD5 alınıyor ve Base64 ile aktarılıyor. Ardından kuyruk durumu üstel beklemeyle izleniyor.
- **Belirsizliğe karşı dürüstlük.** Sunucu yanıtı kesinleşmezse fatura `PENDING` olarak işaretleniyor ve **asla otomatik tekrar kesilmiyor**. Çift fatura, gecikmiş faturadan çok daha kötü.
- **Müteselsil numara.** Kesin retlerde numara sayaca iade ediliyor. Sunucuya ulaşmış olabilecek faturaların numarası korunuyor. Yıl geçişinde seri `…2027000000001`'den otomatik başlıyor.
- **Uçtan uca test.** Üç entegratörün de test ortamında uçtan uca kesim, sorgu ve rehber senkronu doğrulandı.

</details>

---

## ✨ Öne çıkanlar

<table>
<tr>
<td width="50%" valign="top">

### 🎙 Yazı ve ses
Serbest metni ve sesli mesajı (konuşmadan metne) aynı akışla okur. Bir ayın çetelesi tek sesli mesajla okunur, her esnafa ayrı fatura çıkar. Esnafın gündelik takma adlarını ("bizim köşedeki bakkal") resmi ünvan ve VKN ile eşleştirir.

</td>
<td width="50%" valign="top">

### 🧮 Kuruşu kuruşuna
Ürün bazlı KDV tablosu (`/kdv`) ve `Decimal` aritmetiği. Çok faturalı paketlerde her açıklama yalnızca kendi faturasına yazılır.

</td>
</tr>
<tr>
<td valign="top">

### 📇 Kendi rehberini kurar
`/rehber_guncelle` son bir yılın faturalarından esnaf rehberini senkronize eder. Rehberde olmayan alıcı GİB'den sorgulanır ve **onay kartıyla** eklenir; bot kimseyi kendiliğinden kaydetmez.

</td>
<td valign="top">

### 🔁 Hataya affedici
Portalda silinen taslağın numarası `/numara_geri` ile geri alınır. `/iptal` yalnızca o sohbetin taslaklarını temizler. `/fatura_bul Ahmet Bakkal mart` geçmiş PDF'leri getirir.

</td>
</tr>
<tr>
<td valign="top">

### 📊 Muhasebeciye hazır
PDF'ler `YYYY-MM/` altında ünvana göre kataloglanır. Excel'de doğrudan açılan UTF-8 BOM icmal ve JSON üretilir.

</td>
<td valign="top">

### 💸 Maliyetini bilir
Her LLM çağrısı token bazında sayılır. `/kullanim` aylık maliyeti işletme başına gösterir, fiyatlandırmanın temeli de bu.

</td>
</tr>
<tr>
<td valign="top">

### 🏪 Sektöre göre profil
Fırın, su bayi, yumurta, mermer, berber: her sektörün kendi ürün sözlüğü ve KDV oranları var. Yeni sektör bir profil eklemek kadar kolay.

</td>
<td valign="top">

### 👔 Mali müşavir modu
Tek bot, birden çok firma. `/firma` ile hangi mükellef adına çalışılacağı seçilir; her firmanın ayarı, rehberi ve numarası ayrı tutulur.

</td>
</tr>
</table>

---

## 🛡 Güvenlik ağı

Resmi bir belge kesen yazılımda "çoğunlukla doğru" yeterli değil. Bu yüzden her katmanın bir freni var:

| Risk | Önlem |
|:--|:--|
| Yabancı biri bota yazar | Yalnızca beyaz listedeki Telegram kimlikleri yanıt alır, gerisi sessizce yok sayılır |
| Aynı fatura iki kez kesilir | Asenkron kilit + çift tıklama koruması + belirsiz durumda `PENDING` (tekrar yok) |
| Yanlış fatura doğrudan GİB'e gider | **Taslak modu**: e-Fatura portalda taslak olarak bekler, insan kesinleştirir |
| Otonom modda yanlış kesim | Onaysız kesim yalnızca rehberde tam eşleşme, tutar mutabakatı ve üst limit birlikte sağlanınca; biri eksikse taslak kartına düşer |
| Yanlış kişi rehbere girer | Yeni alıcı kaydı her zaman onay kartından geçer; nihai tüketici TCKN'si kimlik sayılmaz |
| Geliştirme sırasında gerçek istek atılır | **DRY_RUN**: entegratöre hiç istek gitmez, yalnızca yerel XML üretilir |
| Gizli anahtar günlüğe sızar | Token maskeleme ve buna özel regresyon testi |
| Bot sessizce çöker | Docker healthcheck + heartbeat + hata anında yöneticiye Telegram uyarısı |
| Veri kaybı | Kritik dosyaların günlük döner yedeği |
| Zararlı arşiv | Zip-Slip ve symlink korumalı güvenli ayıklama |

---

## ☁ Altyapı

<div align="center">
<img src="assets/altyapi.svg" alt="Linux sanal sunucuda her işletme için ayrı Docker konteyneri; Telegram ve entegratör bağlantıları" width="100%">
</div>

<br/>

- **Çok kiracılı ama izole:** Her işletmenin kendi Telegram botu, kendi `.env`'i ve kendi `data/` klasörü var. Bir müşterinin verisi diğerine hiçbir yoldan ulaşamaz.
- **Tek komutla yeni müşteri:** `yeni_musteri.sh` klasörü ve şablonu güvenli varsayılanlarla (DRY_RUN + taslak) hazırlar. `guncelle_hepsi.sh` tüm kopyaları tek seferde günceller.
- **Sıfır bütçeye sığdırılmış:** Bulut sağlayıcının ücretsiz katmanındaki bir VM, ücretsiz disk ve otomatik bütçe uyarısı. Aylık altyapı gideri yalnızca genel IP adresi (~4 $).
- **Sertleştirilmiş sunucu:** fail2ban, otomatik güvenlik güncellemeleri, salt-okunur deploy anahtarı.
- **Yönetim:** Her kopyada durum paneli; sunucuda tüm işletmeleri tek ekrandan izleyen, yalnızca SSH tüneliyle erişilen yönetim konsolu.

---

## 🔧 Teknoloji

| Katman | Kullanılan |
|:--|:--|
| Arayüz | `python-telegram-bot` (asenkron), inline onay kartları, rol bazlı komut menüsü |
| Okuma | LLM ile şemaya bağlı JSON (Groq ana sağlayıcı; MiMo ve Gemini alternatif), Whisper ile konuşmadan metne |
| Çekirdek | Python 3.12, Pydantic v2, `decimal.Decimal` |
| Entegrasyon | Veriban, Uyumsoft ve İzibiz SOAP (`httpx`), UBL-TR 2.1, e-Fatura + e-Arşiv |
| Çalıştırma | Docker, Docker Compose, healthcheck, Linux VM, FastAPI yönetim konsolu |
| Kalite | pytest (birim, entegrasyon, güvenlik regresyonu), GitHub Actions CI, entegratör test ortamlarında e2e |

---

## 📈 Sayılarla

<div align="center">

| **845** | **~16.000** | **~18.000** | **3** | **5** | **3** |
|:--:|:--:|:--:|:--:|:--:|:--:|
| otomatik test | satır uygulama kodu | satır test kodu | entegratör | sektör profili | kullanıcı adımı: gönder, kontrol et, onayla |

</div>

---

## 🗺 Yol haritası

| | Aşama | Durum |
|:--:|:--|:--|
| ✅ | Serbest metinden fatura taslağı | Tamam |
| ✅ | Tarayıcı robotundan resmi SOAP entegrasyonuna geçiş | Tamam |
| ✅ | Veriban test ortamında uçtan uca doğrulama | Tamam |
| ✅ | 7/24 bulut sunucu, izleme, yedek, sertleştirme | Tamam |
| ✅ | Rol bazlı `/` komut menüsü | Tamam |
| ✅ | Sesli mesajdan fatura | Tamam |
| ✅ | Durum paneli ve tüm işletmeleri izleyen yönetim konsolu | Tamam |
| ✅ | Fırın dışı sektörler (su bayi, yumurta, mermer, berber) | Tamam |
| ✅ | Mali müşavir modu: tek bot, çok firma | Tamam |
| ✅ | **İlk gerçek kesim:** fırının Kasım faturaları canlı sistemde kesildi | Tamam · Aralık 2026 |
| ✅ | Uyumsoft ve İzibiz desteği: tek akış, üç entegratör | Tamam · Aralık 2026 |
| 🔜 | Çetele fotoğrafından fatura taslağı | Yakında |

---

## 🔒 Kaynak kodu hakkında

> [!NOTE]
> Bu depo bir **vitrin**. Botun kaynak kodu, gerçek bir işletmenin verisiyle çalıştığı için özel (kapalı) bir depoda tutuluyor. Mimari, teknik ayrıntı ya da demo için iletişime geçebilirsiniz.

---

## 📬 İletişim

Kendi işletmeniz için denemek, işbirliği ya da sadece mimari hakkında konuşmak isterseniz:

- **GitHub:** [@whywouldnt](https://github.com/whywouldnt)
- **Talep / soru:** [Issue açın](https://github.com/whywouldnt/e-fatura-surec-otomasyonu/issues)
- **E-posta:** [alirizaicenn@gmail.com](mailto:alirizaicenn@gmail.com)

---

<details>
<summary><b>🇬🇧 In English</b></summary>

<br/>

**From a handwritten ledger to an official e-invoice, in one message.**

A Telegram bot built for a family bakery in Türkiye. The bakery delivers bread to dozens of small shops and logs every delivery by hand. Once a month, all of it must become official e-invoices (e-Fatura / e-Arşiv).

You send a free-form text or voice message. An LLM extracts structured data. All matching, VAT and totals are computed by deterministic Python (`Decimal`); **the AI reads, the code calculates**. A human approves a draft card with one tap, and the invoices go to the business's integrator (Veriban, Uyumsoft or İzibiz) over SOAP as UBL-TR 2.1, with PDFs and an accountant-ready CSV summary sent back to the chat.

- Safety first: allow-listed users, draft mode, dry-run mode, `PENDING` state instead of ever re-issuing on an ambiguous response, sequential-number protection
- Each business runs as its own isolated Docker container on a hardened Linux VM, provisioned by a single script, for about $4/month of infrastructure
- Sector profiles (bakery, water, eggs, marble, barber) and an accountant mode: one bot, many client companies
- 845 automated tests in GitHub Actions CI, plus end-to-end checks against each integrator's test environment
- Status: live. The first real invoicing run was completed in December 2026. Reading photos of the handwritten ledger is coming next

Source code is private; this repository is a showcase.

</details>

<div align="center">
<br/>
<sub>Tasarım ve geliştirme: <b>whywouldnt</b> · 2026</sub>
</div>

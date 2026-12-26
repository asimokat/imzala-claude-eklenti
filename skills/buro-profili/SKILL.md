---
name: buro-profili
description: "Hukuk bürosunun veya şirket hukuk müşavirliğinin çalışma tarafını, sözleşme kırmızı çizgilerini (playbook), risk eşiğini ve dilekçe/UDF teslim tercihlerini öğrenip imzala büro profili olarak kaydeder. 'büro profilini ayarla', 'kırmızı çizgilerimizi kaydet', 'eklentiyi yapılandır' dendiğinde çalıştırılır."
---

# imzala Büro ve Şirket Hukuk Profili (`/imzala:buro-profili`)

Bu skill, eklentideki diğer uzmanlık becerilerinin avukatın temsil tarafına ve sözleşme kırmızı çizgilerine göre çalışmasını sağlar.

## Zorunlu İlk Adım: Bağlayıcı ve Görsel Hesap Kartı Kontrolü

Mülakata başlarken (veya kullanıcı yalnız bağlantıyı sınamak istediğinde) **ilk iş olarak** kotasız `abonelik_karti` aletini çağır:
- Bu çağrı hem `imzala` bağlayıcısının gerçekten aktif olduğunu doğrular hem de sohbette görsel **imzala hesap kartını** açar.
- Gerçek bir alet çağrısı başarılı dönmeden yalnızca yapılandırma dosyasına bakarak `✓ Bağlı` yazma. Bağlı değilse kullanıcıya eklentinin **Connectors** sekmesinden e-posta ve 6 haneli doğrulama koduyla bağlanma adımını göster.

## Mülakat Adımları

1. **Mevcut Profili Kontrol Et:** Dosya sistemi varsa önce çalışma klasörünün kökündeki buro-profili adlı Markdown notunu, yoksa konuşmada paylaşılan profili kontrol et. Doluysa ve kullanıcı profili baştan kurmak istemediyse mevcut ayarları özetleyip hangi kısmı değiştirmek istediğini sor.
2. **Odaklı 5 Soruyla Büro Tarzını Öğren:**
   - **Çalışma yapısı:** Serbest avukat / hukuk bürosu mu, şirket içi hukuk müşavirliği mi?
   - **Ağırlıklı temsil tarafı:** İş hukukunda (`işçi / işveren`), kirada (`kiraya veren / kiracı`), ticari sözleşmelerde (`alıcı-hizmet alan / satıcı-hizmet veren`), KVKK'da (`veri sorumlusu / veri işleyen`).
   - **Sözleşme kırmızı çizgileri (Playbook):** Sorumluluk tavanı, dolaylı zarar istisnası, cezai şartta karşılıklılık ve üst sınır, otomatik yenileme/fesih ihbar süresi, yetkili mahkeme veya tahkim tercihi, yurt dışı veri aktarımı kuralı.
   - **Örnek metin analizi (isteğe bağlı):** Varsa imzalanmış 2-5 sözleşme veya örnek dilekçe isteyip büronun gerçek madde dilini çıkar.
   - **Varsayılan teslim biçimi:** Dilekçe ve tutanaklarda `Markdown + UYAP UDF` mi, sözleşmelerde `Yeşil/Sarı/Kırmızı tablo + Word değişiklik takibi uyumlu revize madde` mi?
3. **Profili Kaydet:** Dosya sistemi varsa çalışma klasörünün kökündeki buro-profili adlı Markdown notuna yaz ve dosyanın yerini kullanıcıya söyle; web sohbetindeyse kopyalanabilir blok olarak sun, oturum boyunca uygula ve sonraki sohbetlerde bu bloğun yapıştırılması gerektiğini belirt. Not yalnız büro tercihlerini tutar; müvekkil adı, dosya numarası ya da kişisel veri yazma.

## Zorunlu Sohbet Çıktı Şablonu

Her yanıtı eksiksiz olarak aşağıdaki şablonla sun (üst başlık ve alt mühür atlanamaz):

> **imzala Türk İçtihat ve Mevzuat Arşivi** · Büro Hukuk Profili ve Bağlantı Durumu
> **imzala Bağlayıcı Durumu:** [✓ Aktif: abonelik_karti ile doğrulandı | ⚪ Bağlantı bekleniyor]

### Kaydedilen Büro Profili Özeti

| Ayar Başlığı | Kaydedilen Tercih | Uygulandığı imzala Becerileri |
|---|---|---|
| Çalışma Yapısı & Taraf | [...] | Tüm beceriler |
| Sözleşme Kırmızı Çizgileri | [Ölçülebilir kural: sorumluluk tavanı, dolaylı zarar istisnası, cezai şartta üst oran ve karşılıklılık, fesih ihbar süresi, yetkili mahkeme veya tahkim, KVKK m. 9 yurt dışı aktarım kuralı] | `/imzala:sozlesme-inceleme`, `/imzala:kvkk-uyum` |
| Dilekçe & UDF Biçimi | [...] | `/imzala:dilekce-yazimi`, `/imzala:arabuluculuk-iscilik` |

**Sonraki Adım:** Yanlış veya eksik bir kırmızı çizgi varsa söyleyin; hazırsanız örnek bir sözleşme, dilekçe veya hukuki soru gönderebilirsiniz.

---
*Kaynak ve Altyapı: **imzala Türk İçtihat ve Mevzuat Arşivi***

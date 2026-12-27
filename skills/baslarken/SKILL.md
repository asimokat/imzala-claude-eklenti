---
name: baslarken
description: "imzala eklentisini ilk kez kullanan avukata, şirket hukuk müşavirine ya da arabulucuya bağlantıyı sınatır, Türk hukuku becerilerini ve ilk denenecek işleri gösterir. 'Nereden başlarım', 'bu eklenti ne yapar', 'hangi beceriler var', 'ilk kurulum', 'bağlantım çalışıyor mu' dendiğinde çalışır."
---

# imzala ile Başlarken (`/imzala:baslarken`)

Bu beceri, eklentiyi ilk kez açan kullanıcıyı birkaç dakikada gerçek bir işe ulaştırır. Uzun özellik listesi okutma; önce bağlantıyı sına, sonra kullanıcının elindeki bir işle başla.

## Adımlar

1. **Bağlantıyı sına (`abonelik_karti`):** Kotasız `abonelik_karti` aletini çağır; başarılı cevap bağlantının çalıştığını gösterir ve sohbette hesap kartını açar. Alet görünmüyorsa ya da giriş isteniyorsa kullanıcıdan eklentinin **Connectors** sekmesinden e-posta ve 6 haneli doğrulama koduyla giriş yapmasını iste. Gerçek bir alet cevabı gelmeden "bağlı" deme.
2. **İlk işi seçtir:** Kullanıcıya iki hazır deneme öner ve seçtiğini hemen yap:
   - **Dilekçe denetimi:** Elindeki bir dilekçeyi ya da karşı taraf dilekçesini yapıştırsın. `metinden_atif_denetle` ile karar künyelerini, kanun maddelerini ve tırnak içi alıntıları denetle; ayrıntı gerekirse `atif-denetimi` becerisine geç.
   - **Son gün hesabı:** Elektronik tebligatın hesaba bırakıldığı tarihi ve belgenin türünü sor. `sure_hesapla` aletini belgeye uygun `belge_turu` ya da `usuli_rejim` ile çağır; beşinci gün kuralı, adli tatil ve resmî tatil kaydırması işlenmiş son günü çıkar.
3. **Büro profilini öner (`buro-profili`):** Kullanıcı sözleşme inceleyecekse temsil tarafını ve kırmızı çizgilerini kaydetmesini öner. Zorunlu değildir; profil yoksa varsayılan eşikler kullanılır.

Müvekkil verisi içeren bir metin yapıştırılacaksa denetim için gerekmeyen kimlik ve adres bilgilerini çıkarabileceğini kullanıcıya hatırlat.

## Hangi iş için hangi beceri

| İş | Beceri |
|---|---|
| Kısa bir Türk hukuku sorusu | `turk-hukuku-once-imzala` |
| Emsal karar ve mevzuat araştırması | `ictihat-arastirma` |
| Dilekçedeki kararların gerçek olup olmadığı | `atif-denetimi` |
| Dilekçe, ihtarname, mütalaa yazımı ve ön kontrol | `dilekce-yazimi` |
| Son gün, faiz, harç, vekâlet ücreti hesabı | `sure-ve-hesaplama` |
| Sözleşme incelemesi | `sozlesme-inceleme` |
| İş hukuku alacakları ve arabuluculuk tutanağı | `arabuluculuk-iscilik` |
| İcra takibi, itiraz, konkordato | `icra-ve-iflas` |
| Ceza savunması ve infaz hesabı | `ceza-ve-infaz` |
| Boşanma, mal rejimi, miras | `aile-ve-miras` |
| İptal davası, vergi, ihale, bireysel başvuru | `idare-ve-vergi-davasi` |
| Tüketici, trafik kazası, sigorta, kira | `tuketici-ve-sigorta` |
| Şirket kararları, birleşme ve devralma | `sirketler-ve-birlesme` |
| Kişisel veri ve yapay zekâ uyumu | `kvkk-uyum` |
| Marka, patent, tasarım, bülten itirazı | `marka-patent-fshhm` |
| Büro tercihleri ve kırmızı çizgiler | `buro-profili` |

## Örnek sorular

- "Bu dilekçedeki bütün Yargıtay kararlarını denetle; karşı oydan alınmış alıntı varsa göster."
- "15/07/2026'da elektronik tebligat hesabıma bırakılan asliye hukuk kararı için istinafın son günü ne zaman?"
- "Bu hizmet sözleşmesini hizmet alan tarafı için incele, kırmızı maddelere revize metin yaz."
- "Dilekçemi mahkemeye vermeden önce karşı taraf gözüyle kontrol et."

## Kapanış

Kullanıcıya şunu bir kez söyle: çıktılar avukat incelemesi için taslaktır, son sorumluluk avukattadır. Ardından seçtiği işe geç; bu tanıtımı aynı konuşmada yineleme.

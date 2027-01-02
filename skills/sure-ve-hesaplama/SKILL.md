---
name: sure-ve-hesaplama
description: "Türk hukukunda UETS ve adli tatil dahil usul ve icra süreleri (istinaf, temyiz, ödeme emrine itiraz, haciz/satış isteme), dönem kırılımlı yasal/ticari/avans faizi, TBK m.100 kısmi ödeme, icra kapak, AAÜT vekâlet ücreti, yargı harcı ve gider avansı, mal rejimi (katılma/DAPA), miras payı, TRH-2010 aktüerya, zamanaşımı ve 5275 ceza infaz/yatar hesabı sorulduğunda imzala deterministik motoruyla hesaplar."
---

# imzala Deterministik Süre, İcra, Tazminat, Miras ve İnfaz Hesaplama (`/imzala:sure-ve-hesaplama`)

Bu skill, tek satırlık bir *"İstinaf son günü ne zaman?"* veya *"İcra kapak / faiz / vekâlet ücreti / yatar hesabı yap"* sorusunda bile zihinden tahmini hesap yapılmasını önler ve her sonucu **imzala** görsel hesaplama kartı + kaynak damgalı tabloyla sunar.

## Zorunlu Deterministik Motor Kuralı

Hiçbir tarihi, faiz oranını, harcı, tarife dilimini, miras kesrini veya infaz yatar süresini hafızadan hesaplama; doğrudan aşağıdaki `imzala` aletlerini çağır (bu çağrılar sohbette otomatik olarak görsel **imzala hesaplama kartını** açar):

1. **Usul, İcra ve Vergi Süreleri (`sure_hesapla`):**
   - HMK, CMK, İYUK, VUK/6183 ve İİK (`m. 62, 78, 89, 106, 168`) süreleri; elektronik tebligat (`UETS +5 gün`), adli tatil (20 Temmuz ile 31 Ağustos arası, süre uzaması ve adli tatile tabi olmayan işler ayrımı), mali tatil, arabuluculukta duran gün (`duran_gun`), hafta sonu ve 2035'e kadar resmî/dinî bayram kaydırmaları.
   - **Usul rejimini her çağrıda yaz.** `usuli_rejim` ve `belge_turu` boşsa araç altı usule göre hesaplar, en erken günü verir ve öbür usullerin günlerini ayrıca yazar. Yanlış rejim yazmak daha risklidir: başka kanundaki sürede `hmk` yazılırsa adli tatile rastlayan son gün eylüle kayar ve geç bir tarih çıkar. Adli tatil uzaması yalnız HMK'nın tayin ettiği süreler içindir (`HMK m. 104`). Seçim:
     - `hmk`: cevap, hukuk istinafı ve temyizi. İşçinin açtığı dava, nafaka, velayet, ihtiyati tedbir gibi `HMK m. 103` işlerinde `adli_tatil_istisna=true` ekle.
     - `cmk`: ceza kanun yolları. `iyuk`: idari dava. `vuk`: vergi idaresindeki süreler. `iik`: icra ve iflas süreleri.
     - `idari`: başka kanundaki dava açma, hak düşürücü süre, ihbar ve başvuru süreleri (ör. işe iade, genel kurul kararının iptali, tahliye taahhüdü, KVKK, TÜRKPATENT ve YİDK).
   - **Hazır kod varsa `belge_turu` alanına yaz;** süre, rejim ve kanun maddesi araçtan gelir: `hmk_istinaf`, `is_istinaf` (iş mahkemesi), `hmk_temyiz`, `cmk_itiraz`, `cmk_istinaf`, `cmk_temyiz`, `iik_adi_itiraz`, `iik_kambiyo_itiraz`, `iik_haciz_isteme_78`, `iik_satis_isteme_106`, `iik_kiymet_sikayet`, `iik_ihbarname_89_1`, `iik_menfi_tespit_89_3`, `icra_mah_istinaf`, `iyuk_iptal_tam_yargi`, `iyuk_vergi_dava`, `aym_bireysel`; vergi ve SGK belgelerinde `vergi_ceza_ihbarnamesi`, `odeme_emri_vergi`, `odeme_emri_sgk`, `sgk_idari_para_cezasi`.
   - Tebliğ şeklini `teblig_turu` alanıyla bildir. `uets` seçilince beş günlük ekleme araçta yapılır; tarihe ayrıca gün ekleme. AYM bireysel başvuruda otuz gün, e-tebligatın açıldığı gün ile adrese ulaştığı günü izleyen beşinci günden hangisi erkense o günden işler (`7201 s.K. m. 7/a`): `teblig_tarihi` alanına o günü yaz, `teblig_turu` alanını `normal` bırak.
   - Tebliğ tarihi, tebliğ usulü ya da işin adli tatile tabi olup olmadığı belirsizse her ihtimali ayrı hesapla, **erken olan son günü** esas al ve belirsizliği kullanıcıya açıkça söyle.
2. **19 Modlu Hukuk ve Ceza Hesap Motoru (`hukuk_hesapla`):**
   - `faiz`: 3095 yasal/ticari avans, 6183 gecikme zammı, VUK gecikme/pişmanlık faizi ve TBK m. 100 kısmi ödeme mahsubu.
   - `icra_kapak`: İcra dosyası anapara, işlemiş faiz, tahsil harcı, cezaevi harcı ve icra vekâlet ücreti kapak hesabı.
   - `vekalet` ve `harc`: yürürlükteki AAÜT vekâlet ücreti (seri dava, usulden ret, kısmi kabul dahil) ile yürürlükteki başvuru/peşin karar harcı ve gider avansı. Aletin hangi yılın tarifesini kullandığını çıktıdan oku ve cevapta yaz; dava ya da takip tarihi başka yıla aitse bunu belirt.
   - `mal_rejimi` ve `miras`: TMK m. 218-241 edinilmiş mallara katılma/DAPA + 2. HD kredili mal oranı; TMK m. 495-506 yasal miras ve saklı pay tam kesirleri.
   - `aktuerya` ve `zamanasimi`: TRH-2010 iş göremezlik/destekten yoksun kalma aktüerya hesabı; TCK m. 66-68, TBK ve KTK m. 109 zamanaşımı.
   - `kira_artis`, `iscilik`, `arabuluculuk`, `bordro`, `adat`, `kurumlar_vergisi`, `smm`, `tevkifat`.
   - `infaz`, `infaz_ictima`, `infaz_lehe`: 5275 s. CGTİK koşullu salıverilme, denetimli serbestlik, mahsup, içtima ve lehe infaz karşılaştırması.
3. **Resmî Oran, Kur, Endeks ve Cetveller (`veri_getir`):**
   - TCMB avans/reeskont faiz tarihçesi ve 43 döviz kuru, TÜİK TÜFE/ÜFE serileri ve 25 resmî rakam cetveli (`cetvel`).

## Zorunlu Sohbet Çıktı Şablonu (Atlanamaz)

Her kritik rakamın ve tarihin hemen yanına **`[imzala Süre Motoru]`**, **`[imzala Hesap Motoru]`** veya **`[imzala Resmî Cetvel]`** etiketini yapıştır (etiketi yalnız paragraf sonuna bırakma):

> **imzala Türk İçtihat ve Mevzuat Arşivi** · Deterministik Süre ve Hukuk Hesaplaması *(Avukat incelemesi için taslaktır)*
> **Çalışan imzala Motoru:** [`sure_hesapla` / `hukuk_hesapla (<mod>)` / `veri_getir`] · **Yasal Dayanak:** [Kanun ve Madde]

### Hesaplama Sonucu ve Kırılım Tablosu

| Hesap Kalemi / Aşama | Girdi / Dönem / Oran | Hesaplanan Değer | imzala Doğrulama Kaynağı |
|---|---|---|---|
| [Ana Sonuç / Kesin Son Gün] | [...] | **[GG/AA/YYYY veya Tutar TL / Kesir]** `[imzala Süre / Hesap Motoru]` | [`sure_hesapla` / `hukuk_hesapla`] |
| [Alt Kalem / Tatil Kaydırması / Faiz Dilimi] | [...] | **[Değer]** `[imzala Hesap Motoru]` | [Resmî Tarife / Cetvel, `imzala`] |

### Usul ve Uygulama Notları
- [Tatil kaydırması, UETS 5. gün kuralı, harç/tarife istisnası veya dikkat edilecek usul uyarısı]

---
*Kaynak ve Hesaplama: **imzala Türk İçtihat ve Mevzuat Arşivi** (Deterministik Hukuk Motoru)*

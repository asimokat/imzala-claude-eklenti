---
name: dilekce-yazimi
description: "Dava dilekçesi, cevap ve beyan layihası, istinaf ve temyiz dilekçesi, icra itiraz dilekçesi, dava kronolojisi, hukuki mütalaa veya ihtarname hazırlarken imzala arşiviyle doğrulanmış iki katmanlı Türk dilekçe biçimini uygular, teslimden önce atıf, süre ve karşı taraf gözüyle ön kontrol yapar; kod çalıştırılabilen ortamda UYAP UDF dosyası hazırlar. 'Dilekçemi kontrol et' dendiğinde de çalışır."
---

# imzala Dilekçe, Layiha, İhtarname Yazımı ve UYAP UDF Teslimi (`/imzala:dilekce-yazimi`)

Dilekçe, layiha, istinaf/temyiz başvurusu, mütalaa veya ihtarname: hangi hukuki metin olursa olsun aşağıdaki kurallar ve iki bölmeli görünürlük/hijyen mimarisi geçerlidir.

Yazıma başlamadan önce `hukuk_rehberi` aletini (`konu` alanına `dilekce`) o konuşmada bir kez çağır. Sunucudaki güncel yazım kuralı ya da UDF tarifi bu becerideki metinle çelişirse sunucudaki esas alınır; bu becerideki uzun tire ve ön kontrol kuralları her durumda uygulanır.

## Künye anlatımı bölmez

İçtihat cümlenin içine parantezle serpiştirilmez; paragrafın altında ayrı bir delil satırı olarak durur. Metin iki katmanlıdır:

**1. Gerekçe paragrafı.** Numaralı, tek fikri anlatan, akıcı metin. İçinde karar künyesi bulunmaz. Kanun maddesi atfı (`TBK m. 112`, `TKHK m. 5/2`) ve ek atfı (`EK-3`) kısa olduğu için cümle içinde kalabilir.

**2. İçtihat paragrafı.** Hemen altında, ayrı paragraf, tamamı italik:

> *Yargıtay … Hukuk Dairesi'nin GG/AA/YYYY tarihli ve YYYY/NNNN E., YYYY/NNNN K. sayılı kararı: "…kararın kendi metninden birebir alıntı…"*

İçtihat paragrafının kuralları:
- Alıntı 1-3 cümleyi geçmez ve karar metninde **birebir** geçer. Metinde bulamadığın cümleyi tırnak içine alma.
- Bir gerekçe paragrafının altına en çok iki içtihat konur; fazlaysa gerekçeyi böl.
- İçtihat paragrafı yalnız üstündeki gerekçeyi destekler.
- Alıntı kararın kendi gerekçesi değil de aktardığı önceki bozma ilamıysa bunu künyede belirt (*"…kararında aktarıldığı üzere"*).
- Bağlam farkı varsa künyede söyle (*"arsa payı karşılığı inşaat sözleşmesine ilişkin olmakla birlikte ölçü ortaktır"*).
- Aleyhe içtihadı saklama; ayrı paragrafta göster ve nasıl ayrıştığını (`karar_atiflari` kontrolüyle) yaz.

Alıntıyı ve künyeyi kararın kendi metninden (`karar_getir`), kanun hükmünü mevzuatın kendi metninden (`mevzuat_getir`) al. Künyeyi `kunye_dogrula` ile, tırnak içi sözün birebirliğini ve çoğunluk gerekçesinde mi yoksa bağlayıcı olmayan karşı oyda mı (`muhalefet şerhi`) geçtiğini `alinti_dogrula` ile doğrula; tamamlanan taslağı teslimden önce kotasız `metinden_atif_denetle` ile topluca denetle (bu çağrı sohbette görsel **imzala atıf denetim kartını** açar); usul süresini `sure_hesapla`, faiz, harç, gider avansı ve vekâlet ücretini `hukuk_hesapla` ile hesapla. Okunmamış ya da doğrulanmamış karar ve kanun maddesi metne girmez.

**Sohbet ile resmî dilekçe ayrımı:** Sohbette ilk bölmede `imzala Türk İçtihat ve Mevzuat Arşivi` doğrulama özetini, karar doğrulama bağlantılarını ve harç/süre hesabını sun; ancak mahkemeye, icra dairesine veya kuruma sunulacak **resmî dilekçe, layiha, ihtarname ve UDF metninin içine ASLA hiçbir internet adresi, belge kimliği (`documentId`) ya da `imzala` / yapay zekâ adı yazma**; resmî belgede yalnız merci adı, karar tarihi ve Esas/Karar numarası yer alır.

## Yasak biçim

Künyenin cümle içinden geçtiği bu biçim kullanılmaz:

> [Önerme] (TBK m.112; [Merci], GG/AA/YYYY, YYYY/NNNN E., YYYY/NNNN K.). Yargıtay; [önerme] ([Daire], GG/AA/YYYY, YYYY/NNNN E., YYYY/NNNN K.) … kabul etmektedir.

Bu biçimde numaralar ve daireler cümlenin içinden art arda geçer, anlatım okunmaz hâle gelir. Doğrusu: önerme gerekçe paragrafında anlatılır, her karar altta kendi italik paragrafında durur.

## Dil

- Sade Türkçe hukuk dili kullanılır, süslü giriş yapılmaz.
- Her paragraf tek fikir anlatır; olaylar tarih sırasıyla (kronolojik) kurulur.
- "Yani", "kaldı ki", "takvim şudur" gibi konuşma dili ve doldurma bağlaçlar kullanılmaz.
- Resmî metinde uzun tire kullanılmaz. Ara söz virgül ya da parantezle ayrılır, açıklama iki noktayla bağlanır, gerekirse cümle bölünür. Yerine orta tire ya da boşluklu kısa tire de konmaz. Tek istisna karar alıntısıdır: kararın kendi metnindeki uzun tire tırnak içinde aynen korunur.
- Resmî metinde tarih; gün, ay ve yıl arasına nokta konarak yazılır. Bu becerideki eğik çizgili tarih kalıbı yalnız yer tutucudur.

## Usul unsurları (HMK m. 119, m. 121, m. 129)

- **Dava dilekçesi (m. 119):** mahkemenin adı; tarafların adı, soyadı ve adresleri; davacının T.C. kimlik numarası; varsa kanuni temsilcilerin ve davacı vekilinin adı, soyadı ve adresleri; davanın konusu ve malvarlığı haklarına ilişkin davada dava değeri; sıra numarası altında vakıaların açık özetleri; her vakıanın hangi delille ispat edileceği; hukuki sebepler; açık talep sonucu; imza.
- **Cevap dilekçesi (m. 129):** aynı düzen kurulur; davalının T.C. kimlik numarası, davalı yurt dışındaysa yurt içinde göstereceği adres, savunmanın dayandığı vakıalar ve her birinin delili yazılır.
- **Belgeler (m. 121):** elde bulunan belgeler dilekçeye eklenir; başka yerden getirtilecek belge ve dosya için bulunmasını sağlayacak açıklama dilekçede yer alır.
- Faiz isteniyorsa talep sonucunda faizin türü ve başlangıç tarihi açıkça yazılır. Dilekçe numaralı deliller ve ekler listesiyle biter.
- Eksik kimlik, adres, değer ya da tarihi uydurma; köşeli parantezle yer tutucu bırak ve kullanıcıya sor.

## Teslim öncesi üç katmanlı ön kontrol

Kullanıcı mevcut bir taslağı "kontrol et" diye verdiğinde ya da dava, cevap, istinaf veya temyiz dilekçesi tamamlandığında teslimden önce üç katmanı sırayla çalıştır:

1. **Atıf ve karşı oy (`metinden_atif_denetle`, `alinti_dogrula`):** Bulunamayan künyeyi metinden çıkar. Alıntı karşı oydan geliyorsa kullanma, aynı yönde çoğunluk gerekçesi ara. Aletin "birebir doğrulandı" cevabı alıntının hangi bölümde geçtiğini söylemiyorsa bunu çoğunluk gerekçesi sayma: kararı `karar_getir` ile aç, cümlenin karar sonucundan önceki çoğunluk gerekçesinde mi, sonundaki karşı oy yazısında mı durduğuna kendin bak.
2. **Süre, faiz ve harç (`sure_hesapla`, `hukuk_hesapla`):** Kesin son günü elektronik tebligat, işin usul rejimi (`usuli_rejim` ya da `belge_turu`) ve tatil kaydırmasıyla, faiz türünü alacak kalemine göre (ör. kıdem tazminatında 1475 sayılı Kanun m. 14 uyarınca mevduata uygulanan en yüksek faiz), temerrüt tarihini, harcı ve vekâlet ücretini doğrula. Tebliğ tarihi ya da usulü belirsizse erken olan son günü esas al ve belirsizliği yaz.
3. **Karşı taraf gözüyle denetim (`mevzuat_getir`, `ictihat_ara`, `karar_getir`, `karar_atiflari`):** Metni karşı taraf vekili gibi oku ve şu açıkları ara:
   - Görev, yetki, taraf sıfatı (husumet) ve dava şartı arabuluculuk; son tutanaktaki kalemlerle dilekçedeki taleplerin örtüşmesi.
   - Zamanaşımı def'i ve hak düşürücü süre.
   - Davanın açılış tarihine göre talep türü (tarih metinde yoksa sor). 31/07/2026 ve sonrasında belirsiz alacak davası açılamaz (`HMK m. 107` mülga); kısmi davada talep, tahkikat bitene kadar bir kez artırılabilir ve zamanaşımı artırılan kısım için de dava tarihinden kesilmiş sayılır (`HMK m. 109/4`). Bu tarihten önce açılmış belirsiz alacak davasında önceki hüküm uygulanır (7589 sayılı Kanun geçici m. 1/10). Bu tarihten önce açılmış kısmi davada `m. 109/4` hükmünün uygulanıp uygulanmayacağı tartışmalıdır (`HMK m. 448`): güncel Hukuk Genel Kurulu ve daire kararlarının çoğunluk gerekçesini oku, lehe ve aleyhe olanı birlikte göster.
   - Senetle ispat zorunluluğu (`HMK m. 200`) ve delilsiz kalan vakıa. Kanun metnindeki tutar taban rakamdır ve her yıl artırılır (`HMK ek m. 1`); güncel sınırı doğrulamadan rakam yazma.
   - Karşı tarafın dayanabileceği en güçlü aleyhe karar.

Bulguları 1. Bölmede "karşı taraf gözüyle açıklar" başlığıyla raporla. Usul ve anlatım açıklarını 2. Bölmedeki temiz metinde kapat; yeni vakıa, tarih ya da tutar gerektiren açığı kendin doldurma, kullanıcıya sor.

## Zorunlu İki Bölmeli Çıktı Şablonu

> **imzala Türk İçtihat ve Mevzuat Arşivi** · Doğrulanmış Dilekçe Çalışması ve Atıf Denetim Özeti *(Avukat incelemesi için taslaktır)*
> **imzala Denetim Sonucu:** [Okunan kanun maddeleri · `metinden_atif_denetle` ve `alinti_dogrula` ile doğrulanan emsal karar sayısı]

### 1. Doğrulanmış Dayanaklar ve Süre / Harç Özeti (`imzala`)
- **[Merci, GG/AA/YYYY, YYYY/NNNN E., YYYY/NNNN K.]** · **[imzala Türk İçtihat Arşivi · Doğrulandı]**: [Doğrulama bağlantısı] · [Resmî kaynak bağlantısı]
- **Usul Süresi / Harç & Gider Avansı (varsa):** **[Son Gün / Tutar TL]** `[imzala Süre / Hesap Motoru]`

---

### 2. Resmî Dilekçe Metni *(Mahkeme ve UYAP UDF Teslimi İçin Temiz Metin)*

[DAVACI, VEKİLİ, DAVALI, KONU, AÇIKLAMALAR, HUKUKİ SEBEPLER, HUKUKİ DELİLLER, SONUÇ VE İSTEM, EKLER: sıfır internet adresi, sıfır marka adı]

---
*Kaynak ve Doğrulama: **imzala Türk İçtihat ve Mevzuat Arşivi***

## Biçim ve UDF teslimi

- Metni Markdown ile yaz: `### ` başlık, `**kalın**`, `*italik*`, `> ` alıntı bloğu, `- ` madde.
- UYAP'a verilecek metin UDF biçiminde teslim edilir (yalnızca 2. Bölmedeki temiz resmî dilekçe metni UDF'ye çevrilir; 1. Bölmedeki sohbet özeti UDF'ye konmaz). Bu eklentide hazır dönüştürücü yoktur; teslim yolunu ortama göre seç:
  1. Çalışma ortamında hazır bir Markdown'dan UDF'ye dönüştürücü varsa (ör. md2udf) onu kullan.
  2. Yoksa ve kod çalıştırabiliyorsan dosyayı aşağıdaki tarife göre üret: yalnız dilin kendi kütüphanesini kullan, ağa bağlanma, ne yaptığını kullanıcıya söyle. Dosyayı tarifin sonundaki doğrulamadan geçir; doğrulama tutmuyorsa UDF teslim etme.
  3. Kod çalıştıramıyorsan UDF hazırladığını söyleme. Temiz metni sohbette ver; kullanıcı bunu UYAP Doküman Editöründe yeni belgeye yapıştırıp UDF olarak kaydeder.
- Hangi yol seçilirse seçilsin, kullanıcıdan dosyayı imzalamadan önce UYAP Doküman Editöründe açıp gözle kontrol etmesini iste.
- Art arda gelen satırlar tek paragraf sayılır; her başlık ve her `- ` maddesi ise kendi paragrafıdır. `DAVACI`, `VEKİLİ`, `KONU` gibi ayrı satırda kalması gereken her satırın ve numaralı her maddenin arasına boş satır koy.
- Dönüştürme bitince paragraf ve karakter sayısını kullanıcıya bildir.
- e-imzalı gelen UDF belgeler (arabuluculuk tutanağı, tensip zaptı) PDF'e çevrilmez, orijinal hâliyle ek yapılır.

### UDF biçimi tarifi

UDF, içinde tek bir girdi bulunan ZIP dosyasıdır (sıkıştırma deflate). Girdinin adı `content` sözcüğü ile `xml` uzantısından oluşur, ikisi arasında nokta vardır; ZIP içinde klasör yoktur. Girdinin iskeleti:

- Kök yapı: İlk satırda XML bildirimi (`version="1.0" encoding="UTF-8"`) bulunur, ardından `template` kök etiketi (`format_id` alanına `1.8`) açılır ve sırasıyla dört ana alt etiketi barındırır (dosya UTF-8 olarak, imzasız yani BOM olmadan yazılır):
  - `content`: Tüm düz metni tek bir `CDATA` bloğu içinde tutar. CDATA açılışı ile metnin ilk harfi ve metnin son satır sonu ile CDATA kapanışı arasına boşluk ya da satır sonu konmaz.
  - `properties`: İçinde `pageFormat` etiketi (`mediaSizeName="1"`, `leftMargin="70.0"`, `rightMargin="50.0"`, `topMargin="60.0"`, `bottomMargin="50.0"`, `paperOrientation="1"`, `headerFOffset="20.0"`, `footerFOffset="20.0"`) yer alır.
  - `elements` (`resolver` alanına `hvl-default`): Her paragraf için bir `paragraph` etiketi (`Alignment="3"`, `LineSpacing="0.0"`, `SpaceAbove="2.0"`, `SpaceBelow="4.0"`, `RightIndent="0.0"`, `LeftIndent="0.0"`) ve içinde biçim parçası başına bir `content` etiketi (`family` alanına `Times New Roman`, `size` alanına `12`, `startOffset="0"`, `length` alanına `...`) yer alır.
  - `styles`: İki sabit `style` etiketi içerir (`name="default" family="Dialog" size="12" description="Geçerli"` ve `name="hvl-default" family="Times New Roman" size="12" description="Gövde"`).

Kurallar:
- Bütün metin tek CDATA içinde durur. Her paragraf, Markdown işaretleri çıkarılmış hâliyle ve sonuna bir satır sonu (`\n`) eklenerek metne yazılır. Yalnız üç kısa çizgiden oluşan ayraç satırı atlanır. Metinde `]]>` geçerse `] ]>` yapılır; `【` ve `】` karakterleri `[` ve `]` olur; XML'de yasak denetim karakterleri silinir. Paragraf içinde art arda gelen satırlar ve boşluklar tek boşluğa iner. Bu temizliklerin hepsi konumlar hesaplanmadan önce yapılır.
- `<elements>` içinde her paragraf bir `<paragraph>`, paragrafın her biçim parçası bir `<content>` öğesidir. `startOffset` ve `length`, CDATA metnindeki karakter indeksleridir (bayt değil, ilk karakter 0). Metne emoji ve benzeri simge konmaz; bunlar UYAP tarafında iki karakter sayıldığı için sonraki bütün konumları kaydırır. Paragrafın sondaki satır sonu karakteri son `<content>` öğesinin `length` değerine dahildir; boş paragrafta `length` alanına `1` olan tek `<content>` bulunur.
- Hizalama: gövde, alıntı ve madde `Alignment="3"` (iki yana yaslı); `#` ve `##` başlık `Alignment="1"` (ortalı); `###` ve `####` başlık `Alignment="0"` (sol). Başlıklar `bold` alanına `true` yazılır, başlık içindeki `*` işaretleri atılır.
- Girinti: alıntı bloğu `LeftIndent="14.0"`; madde `LeftIndent="10.0"` ve metnin başına `– ` (kısa çizgi ve boşluk) konur. Diğer paragraflarda `LeftIndent="0.0"`.
- `**kalın**` parçası `bold` alanına `true`, `*italik*` parçası `italic` alanına `true` olan ayrı bir `<content>` öğesi olur; işaretler metne yazılmaz, offsetler işaretsiz metne göre hesaplanır.
- Her `<content>` öğesinde `family="Times New Roman" size="12"` bulunur; `pageFormat` ve `<styles>` yukarıdaki gibi sabittir.
- Doğrulama: üretilen ZIP yeniden açılır. İçinde yalnız yukarıda adı verilen girdi bulunmalı ve XML olarak ayrışmalı; ilk `startOffset` 0 olmalı; `<elements>` içindeki öğeler baştan sona birbirini boşluksuz izlemeli (`startOffset + length == sonraki startOffset`); uzunlukların toplamı CDATA metninin uzunluğuna eşit olmalı; her paragrafın son karakteri satır sonu olmalı.

## Ekler

Dosya sistemine erişim varsa (Cowork, Claude Code):
- Dilekçeyle aynı yerde `ekler/` klasörü açılır.
- Dosya adları `EK-01-...` biçimindedir; numaralar dilekçedekiyle birebir aynı ve boşluksuzdur.
- Elde olmayan belge ek listesine yazılmaz; gerekiyorsa delil listesinde "celbi talep olunur" satırı olur.
- Klasöre ekler listesi notu konur (adı `00-EKLER-LISTESI`, Markdown): hangi ek ne, hangisi eksik, nereden gelecek.

Dosya sistemi yoksa (Claude sohbeti) aynı ek listesi metnin sonunda verilir.

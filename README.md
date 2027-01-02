# imzala: Claude eklentisi

**GÜNLÜK GÜNCELLENİR, HEP TAZE:** yeni kararlar ve Resmî Gazete her gün arşive eklenir.

Bu eklenti imzala.net Türk İçtihat ve Mevzuat Arşivini Claude'a bağlar ve avukatlar, şirket hukuk müşavirleri, marka/patent vekilleri ile arabulucular için Türk hukukunun tüm ana dallarını kapsayan **17 hazır beceri** sunar. Arşivde 11,7 milyon Türk yargı ve düzenleyici kurul kararı, madde madde yürürlükteki mevzuat, kararlar arası çift yönlü atıf ağı, usul/icra süresi ve 19 modlu hukuk/vergi/aktüerya/infaz hesaplayıcıları, doktrin künyeleri, Resmî Gazete tam metni, TÜRKPATENT bültenleri, WIPO MGS mal/hizmet tablosu, kanun maddesi haritası ile TCMB/TÜİK/GİB verisi ve 25 resmî rakam cetveli bulunur.

## Eklentide ne var

| Parça | Komut / Çağrı | Ne yapar |
|---|---|---|
| `imzala` bağlayıcısı | Otomatik (MCP + Görsel Kart) | imzala.net uzak MCP sunucusuna bağlanır. 28 alet ve etkileşimli doğrulama/hesaplama kartları sunar (27'si salt okunurdur). |
| `baslarken` | `baslarken` | İlk kullanımda bağlantıyı sınar, iki hazır deneme önerir ve hangi iş için hangi becerinin kullanılacağını gösterir. |
| `turk-hukuku-once-imzala` | Otomatik | Türk hukukuyla ilgili her soruda (yargı yolu, süre, içtihat, mevzuat, harç, marka/patent) cevaptan önce arşive bakılmasını sağlar; ezberden cevap verilmesini önler. |
| `buro-profili` | `buro-profili` | Büro veya şirket müşavirliğinin temsil tarafını, sözleşme kırmızı çizgilerini (playbook) ve teslim tercihlerini öğrenip kaydeder. |
| `ictihat-arastirma` | `ictihat-arastirma` | Kelime ve anlam aramasını birlikte çalıştırır; karar ve kanun maddesi okunmadan atıf yapmaz, künyeyi doğrular ve atıf ağını tarar. |
| `atif-denetimi` | `atif-denetimi` | Karşı taraf dilekçesi, bilirkişi raporu veya taslaktaki karar künyelerini, alıntıları ve karşı oy (muhalefet şerhi) tuzaklarını yakalar; mahkemeye hazır itiraz bölümü üretir. |
| `sozlesme-inceleme` | `sozlesme-inceleme` | Sözleşmeleri TBK, TTK, İşK, TKHK ve KVKK emredici hükümleri ile Yargıtay kararlarına göre Yeşil/Sarı/Kırmızı risk sistemiyle inceler; Word değişiklik takibi uyumlu revize madde yazar. |
| `sirketler-ve-birlesme` | `sirketler-ve-birlesme` | 6102 s. TTK A.Ş./Ltd. yönetim kurulu ve genel kurul kararları, TTK m. 376 borca batıklık, Rekabet Kurumu birleşme/devralma ve veri odası (due diligence) kaynaklı tablo incelemesi yapar. |
| `kvkk-uyum` | `kvkk-uyum` | 6698 s. KVKK ve Kurul kararlarına göre DPA, aydınlatma/açık rıza metni, güncel m. 9 yurt dışı aktarım, ilgili kişi başvurusu ve yapay zekâ uyumu inceler. |
| `arabuluculuk-iscilik` | `arabuluculuk-iscilik` | İş, ticaret, tüketici ve kirada dava şartı kontrolü, duran süreler, kıdem/ihbar/fazla çalışma/tarife hesabı ve İİK m. 38 icra edilebilir anlaşma tutanağı üretir. |
| `icra-ve-iflas` | `icra-ve-iflas` | 2004 s. İİK ilamsız/kambiyo/kira tahliye takipleri, ödeme emrine itiraz süreleri, itirazın iptali (%20 inkâr tazminatı), İİK m. 89 haciz ihbarnamesi, konkordato ve icra kapak hesabı yapar. |
| `ceza-ve-infaz` | `ceza-ve-infaz` | 5237 s. TCK suç unsurları, 5271 s. CMK tutukluluk/adli kontrol itirazı, savunma, TCK zamanaşımı ve 5275 s. CGTİK koşullu salıverilme / denetimli serbestlik / lehe yatar hesabı yapar. |
| `aile-ve-miras` | `aile-ve-miras` | 4721 s. TMK boşanma protokolü, velayet/nafaka/ziynet, TMK m. 218-241 mal rejimi (katılma/DAPA/2. HD kredili mal) ve TMK m. 495-506 miras/saklı pay hesabı yapar. |
| `idare-ve-vergi-davasi` | `idare-ve-vergi-davasi` | 2577 s. İYUK iptal/tam yargı davaları, yürütmenin durdurulması (m. 27), KİK ihale şikâyeti, vergi ihbarnamesi/özelge ve AYM bireysel başvuru (30 gün) süreçlerini yürütür. |
| `tuketici-ve-sigorta` | `tuketici-ve-sigorta` | 6502 s. TKHK tüketici hakem heyeti sınırları, Reklam Kurulu, KTK trafik kazası, Sigorta Tahkim, TRH-2010 aktüerya tazminatı ve kira tespit/tahliye davalarını yürütür. |
| `marka-patent-fshhm` | `marka-patent-fshhm` | 6769 s. SMK, TÜRKPATENT bülten taraması ve itiraz süreleri, WIPO MGS mal/hizmet Türkçesi, yayına/YİDK'ya itiraz ve FSHHM hükümsüzlük/tecavüz davalarını yürütür. |
| `sure-ve-hesaplama` | `sure-ve-hesaplama` | UETS ve adli tatil dahil usul/icra süreleri ile 19 modlu deterministik hukuk/vergi/infaz hesaplarını tek komutta çalıştırır. |
| `dilekce-yazimi` | `dilekce-yazimi` | İki katmanlı Türk dilekçe biçimini (sohbette doğrulanmış kaynak özeti, resmî metinde sıfır internet adresi/marka hijyeni) ve UYAP UDF dosya biçimi tarifini içerir; teslimden önce atıf, süre ve karşı taraf gözüyle üç katmanlı ön kontrol yapar. |

## Kullanım

Eklentiyi Claude'un eklenti dizininden (veya Claude Cowork / Claude Code üzerinden) ekleyin. Bağlayıcı ilk kullanımda imzala.net hesabıyla giriş ister; her kullanıcı kendi hesabıyla bağlanır. İlk kullanımda `baslarken` komutu bağlantıyı sınar ve ilk işi seçtirir; `buro-profili` komutuyla büronuzun çalışma tarafını ve sözleşme kırmızı çizgilerini tanımlayabilirsiniz. Eklentinin tüm çıktıları avukat incelemesi için hazırlanmış taslak niteliğindedir.

## Ne gönderir, ne saklar

- Eklenti yalnız imzala.net MCP sunucusuna bağlanır. Yerel sunucu içermez.
- Eklenti program içermez; yalnız Markdown ve JSON dosyalarından oluşur (depodaki otomatik denetim tanımı eklentinin parçası değildir, bilgisayarınızda çalışmaz). UDF dönüştürme için skill'de yalnız biçim tarifi vardır.
- Aletler arşive veri yazmaz. Derin araştırma aleti dışındaki 27 alet salt okunurdur; derin araştırma aleti bir rapor işi başlatır ve aylık kotadan düşer.
- Arama ve hesaplama aletlerinin sorgu metni sunucuda kaydedilmez. Günlükte yalnız hesap kimliği, alet adı, istemci yazılımının adı, süre, cevap boyutu, hata durumu ve kota sayaçları tutulur (90 gün).
- Tek istisna derin araştırmadır: sorunun ilk 300 karakteri iş kaydına yazılır ve araştırma Google Gemini ile yürütülür.
- Privacy policy / gizlilik bildirimi: [Privacy policy](https://imzala.net/api-gizlilik)

## Ücret

Hizmet ücretlidir. Her yeni hesap 14 günlük denemeyle başlar.

## English

This plugin connects Claude to the imzala.net Turkish case-law and legislation archive, updated daily: 11.7 million court and regulatory-board decisions, article-level legislation, a bidirectional decision citation graph, deterministic procedural-deadline and legal-fee/interest calculators, doctrine citations, the Official Gazette full text, TÜRKPATENT bulletins, WIPO MGS Turkish goods/services terms, a statute-article map, and central-bank, statistics, and tax data. Built on the imzala.net remote MCP server (28 tools, 27 of them read-only, plus interactive MCP Apps verification and calculation cards), it ships 17 Turkish legal skills: getting started (`baslarken`), an archive-first rule for every Turkish-law question (`turk-hukuku-once-imzala`), practice profile interview (`buro-profili`), case-law & statute research (`ictihat-arastirma`), citation & dissenting-opinion verification (`atif-denetimi`), Green/Yellow/Red contract triage & redlining (`sozlesme-inceleme`), corporate & M&A diligence (`sirketler-ve-birlesme`), KVKK data protection & AI compliance (`kvkk-uyum`), mandatory mediation & labor law (`arabuluculuk-iscilik`), enforcement & bankruptcy (`icra-ve-iflas`), criminal defense & sentence execution (`ceza-ve-infaz`), family, matrimonial property & inheritance (`aile-ve-miras`), administrative, tax & Constitutional Court litigation (`idare-ve-vergi-davasi`), consumer, insurance/actuarial & lease disputes (`tuketici-ve-sigorta`), IP, TÜRKPATENT bulletins & IP Court litigation (`marka-patent-fshhm`), deterministic deadlines & 19-mode calculations (`sure-ve-hesaplama`), and Turkish petition drafting with a pre-filing check and the UYAP UDF format specification (`dilekce-yazimi`). Every output is a draft for attorney review. The plugin ships no executable programs, only Markdown and JSON files. The service is paid and starts with a 14-day trial. The content is in Turkish.

## Güvenlik bildirimi

Bu eklentide ya da bağlandığı sunucuda bir güvenlik veya gizlilik açığı bulursanız herkese açık kayıt açmadan gizlilik bildirimindeki iletişim kanalı üzerinden bildirin. Eklenti yerel sunucu ve çalıştırılabilir program içermez.

## Sürüm notları

- **0.5.4:** Resmî rakam cetveli sayısı 25'e eşitlendi; TÜRKPATENT portföy bülten taramasına ilanen tebligat bülteni kategorisi eklendi.
- **0.5.3:** Sunucu araç sayısı 28'e eşitlendi; çok katmanlı TÜRKPATENT marka, coğrafi işaret ve tasarım portföy bülten taraması `marka-patent-fshhm` becerisine bağlandı.
- **0.5.2:** Değerlendirme ve iş akışı dosyaları çalışma deposuna ayrılarak eklenti paketi sadeleştirildi.
- **0.5.1:** Otomatik dizin denetimi uyumu için paket içi simge dosyası ve kurulum kod blokları kaldırıldı.
- **0.5.0:** `baslarken` ve `turk-hukuku-once-imzala` becerileri eklendi. Dilekçeye üç katmanlı ön kontrol ve usul unsurları, sözleşme incelemesine müzakere kararı ayrımı ve ölçülebilir varsayılan eşikler geldi. UDF tarifi onarıldı. Tüketici hakem heyeti sınırı ile KVKK para cezaları için doğru kaynağa yönlendirme yapıldı. Ceza muhakemesinde itiraz süresi, işe iade ve sınai mülkiyet itiraz maddeleri düzeltildi.
- **0.4.0:** Çekişmeli dilekçe ön kontrolü, sözleşmede yapısal kırılma kontrolü, kısa anlaşma notundan tutanağa geçiş ve dış belgelere karşı güvenlik kuralı eklendi.
- **0.3.3:** Beceriler kod bloğu ve ayar yolu içermeyen sade Markdown biçimine getirildi.
- **0.3.0:** Beceri sayısı 15'e çıktı; sohbet özeti ile resmî metin ayrımı bütün becerilere yerleşti.
- **0.2.4:** Alıntı doğrulama ve metinden atıf denetimi eklendi.

## Lisans

MIT, bkz. [LICENSE](LICENSE). Lisans yalnız bu depodaki eklenti dosyalarını kapsar; imzala.net hizmeti ve arşiv içeriği imzala.net kullanım koşullarına tabidir.

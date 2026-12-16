# imzala: Claude eklentisi

**GÜNLÜK GÜNCELLENİR, HEP TAZE:** yeni kararlar ve Resmî Gazete her gün arşive eklenir.

Bu eklenti imzala.net Türk İçtihat ve Mevzuat Arşivini Claude'a bağlar ve avukatlar, şirket hukuk müşavirleri, marka/patent vekilleri ile arabulucular için Türk hukukunun tüm ana dallarını kapsayan **15 hazır uzmanlık becerisi** ve **4 denetim alt-ajanı** sunar. Arşivde 11,7 milyon Türk yargı ve düzenleyici kurul kararı, madde madde yürürlükteki mevzuat, kararlar arası çift yönlü atıf ağı, usul/icra süresi ve 19 modlu hukuk/vergi/aktüerya/infaz hesaplayıcıları, doktrin künyeleri, Resmî Gazete tam metni, TÜRKPATENT bültenleri, WIPO MGS mal/hizmet tablosu, kanun maddesi haritası ile TCMB/TÜİK/GİB verisi ve 22 resmî rakam cetveli bulunur.

## Eklentide ne var

| Parça | Komut / Çağrı | Ne yapar |
|---|---|---|
| `imzala` bağlayıcısı | Otomatik (MCP + Görsel Kart) | imzala.net uzak MCP sunucusuna bağlanır. 26 alet ve etkileşimli doğrulama/hesaplama kartları sunar (25'i salt okunurdur). |
| `buro-profili` | `/imzala:buro-profili` | Büro veya şirket müşavirliğinin temsil tarafını, sözleşme kırmızı çizgilerini (playbook) ve teslim tercihlerini öğrenip kaydeder. |
| `ictihat-arastirma` | `/imzala:ictihat-arastirma` | Kelime ve anlam aramasını birlikte çalıştırır; karar ve kanun maddesi okunmadan atıf yapmaz, künyeyi doğrular ve atıf ağını tarar. |
| `atif-denetimi` | `/imzala:atif-denetimi` | Karşı taraf dilekçesi, bilirkişi raporu veya taslaktaki karar künyelerini, alıntıları ve karşı oy (muhalefet şerhi) tuzaklarını yakalar; mahkemeye hazır itiraz bölümü üretir. |
| `sozlesme-inceleme` | `/imzala:sozlesme-inceleme` | Sözleşmeleri TBK, TTK, İşK, TKHK ve KVKK emredici hükümleri ile Yargıtay kararlarına göre Yeşil/Sarı/Kırmızı risk sistemiyle inceler; Word değişiklik takibi uyumlu revize madde yazar. |
| `sirketler-ve-birlesme` | `/imzala:sirketler-ve-birlesme` | 6102 s. TTK A.Ş./Ltd. yönetim kurulu ve genel kurul kararları, TTK m. 376 borca batıklık, Rekabet Kurumu birleşme/devralma ve veri odası (due diligence) kaynaklı tablo incelemesi yapar. |
| `kvkk-uyum` | `/imzala:kvkk-uyum` | 6698 s. KVKK ve Kurul kararlarına göre DPA, aydınlatma/açık rıza metni, güncel m. 9 yurt dışı aktarım, ilgili kişi başvurusu ve yapay zekâ uyumu inceler. |
| `arabuluculuk-iscilik` | `/imzala:arabuluculuk-iscilik` | İş, ticaret, tüketici ve kirada dava şartı kontrolü, duran süreler, kıdem/ihbar/fazla çalışma/tarife hesabı ve İİK m. 38 icra edilebilir anlaşma tutanağı üretir. |
| `icra-ve-iflas` | `/imzala:icra-ve-iflas` | 2004 s. İİK ilamsız/kambiyo/kira tahliye takipleri, ödeme emrine itiraz süreleri, itirazın iptali (%20 inkâr tazminatı), İİK m. 89 haciz ihbarnamesi, konkordato ve icra kapak hesabı yapar. |
| `ceza-ve-infaz` | `/imzala:ceza-ve-infaz` | 5237 s. TCK suç unsurları, 5271 s. CMK tutukluluk/adli kontrol itirazı, savunma, TCK zamanaşımı ve 5275 s. CGTİK koşullu salıverilme / denetimli serbestlik / lehe yatar hesabı yapar. |
| `aile-ve-miras` | `/imzala:aile-ve-miras` | 4721 s. TMK boşanma protokolü, velayet/nafaka/ziynet, TMK m. 218-241 mal rejimi (katılma/DAPA/2. HD kredili mal) ve TMK m. 495-506 miras/saklı pay hesabı yapar. |
| `idare-ve-vergi-davasi` | `/imzala:idare-ve-vergi-davasi` | 2577 s. İYUK iptal/tam yargı davaları, yürütmenin durdurulması (m. 27), KİK ihale şikâyeti, vergi ihbarnamesi/özelge ve AYM bireysel başvuru (30 gün) süreçlerini yürütür. |
| `tuketici-ve-sigorta` | `/imzala:tuketici-ve-sigorta` | 6502 s. TKHK tüketici hakem heyeti sınırları, Reklam Kurulu, KTK trafik kazası, Sigorta Tahkim, TRH-2010 aktüerya tazminatı ve kira tespit/tahliye davalarını yürütür. |
| `marka-patent-fshhm` | `/imzala:marka-patent-fshhm` | 6769 s. SMK, TÜRKPATENT bülten taraması ve itiraz süreleri, WIPO MGS mal/hizmet Türkçesi, yayına/YİDK'ya itiraz ve FSHHM hükümsüzlük/tecavüz davalarını yürütür. |
| `sure-ve-hesaplama` | `/imzala:sure-ve-hesaplama` | UETS ve adli tatil dahil usul/icra süreleri ile 19 modlu deterministik hukuk/vergi/infaz hesaplarını tek komutta çalıştırır. |
| `dilekce-yazimi` | `/imzala:dilekce-yazimi` | İki katmanlı Türk dilekçe biçimini (sohbette doğrulanmış kaynak özeti, resmî metinde sıfır internet adresi/marka hijyeni) ve UYAP UDF dosya biçimi tarifini içerir. |
| 4 Uzman Alt-Ajan | `kunye-denetcisi`, `ictihat-arastirmacisi`, `sozlesme-denetcisi`, `hesap-ve-sure-denetcisi` | Ana sohbet bağlamını şişirmeden salt okunur atıf denetimi, emsal araştırması, uzun sözleşme taraması ve deterministik süre/hesap kontrolü yapar. |

## Kullanım

Eklentiyi Claude'un eklenti dizininden (veya Claude Cowork / Claude Code üzerinden) ekleyin. Bağlayıcı ilk kullanımda imzala.net hesabıyla giriş ister; her kullanıcı kendi hesabıyla bağlanır. İlk kurulumdan sonra `/imzala:buro-profili` komutuyla büronuzun çalışma tarafını ve sözleşme kırmızı çizgilerini tanımlayabilirsiniz. Eklentinin tüm çıktıları avukat incelemesi için hazırlanmış taslak niteliğindedir.

## Ne gönderir, ne saklar

- Eklenti yalnız imzala.net MCP sunucusuna bağlanır. Yerel sunucu içermez.
- Eklenti program içermez; yalnız Markdown, JSON ve simge dosyasından oluşur. UDF dönüştürme için skill'de yalnız biçim tarifi vardır.
- Aletler arşive veri yazmaz. Derin araştırma aleti dışındaki 25 alet salt okunurdur; derin araştırma aleti bir rapor işi başlatır ve aylık kotadan düşer.
- Arama ve hesaplama aletlerinin sorgu metni sunucuda kaydedilmez. Günlükte yalnız hesap kimliği, alet adı, istemci yazılımının adı, süre, cevap boyutu, hata durumu ve kota sayaçları tutulur (90 gün).
- Tek istisna derin araştırmadır: sorunun ilk 300 karakteri iş kaydına yazılır ve araştırma Google Gemini ile yürütülür.
- Privacy policy / gizlilik bildirimi: [Privacy policy](https://imzala.net/api-gizlilik)

## Ücret

Hizmet ücretlidir. Her yeni hesap 14 günlük denemeyle başlar.

## English

This plugin connects Claude to the imzala.net Turkish case-law and legislation archive, updated daily: 11.7 million court and regulatory-board decisions, article-level legislation, a bidirectional decision citation graph, deterministic procedural-deadline and legal-fee/interest calculators, doctrine citations, the Official Gazette full text, TÜRKPATENT bulletins, WIPO MGS Turkish goods/services terms, a statute-article map, and central-bank, statistics, and tax data. Built on the imzala.net remote MCP server (26 tools, 25 of them read-only, plus interactive MCP Apps verification and calculation cards), it ships 15 comprehensive Turkish legal practice-area skills — practice profile interview (`buro-profili`), case-law & statute research (`ictihat-arastirma`), citation & dissenting-opinion verification (`atif-denetimi`), Green/Yellow/Red contract triage & redlining (`sozlesme-inceleme`), corporate & M&A diligence (`sirketler-ve-birlesme`), KVKK data protection & AI compliance (`kvkk-uyum`), mandatory mediation & labor law (`arabuluculuk-iscilik`), enforcement & bankruptcy (`icra-ve-iflas`), criminal defense & sentence execution (`ceza-ve-infaz`), family, matrimonial property & inheritance (`aile-ve-miras`), administrative, tax & Constitutional Court litigation (`idare-ve-vergi-davasi`), consumer, insurance/actuarial & lease disputes (`tuketici-ve-sigorta`), IP, TÜRKPATENT bulletins & IP Court litigation (`marka-patent-fshhm`), deterministic deadlines & 19-mode calculations (`sure-ve-hesaplama`), and Turkish petition drafting with UYAP UDF specification (`dilekce-yazimi`) — plus four read-only audit/research subagents. Every output is a draft for attorney review. The plugin ships no executable programs, only Markdown, JSON, and icons. The service is paid and starts with a 14-day trial. The content is in Turkish.

## Lisans

MIT, bkz. [LICENSE](LICENSE). Lisans yalnız bu depodaki eklenti dosyalarını kapsar; imzala.net hizmeti ve arşiv içeriği imzala.net kullanım koşullarına tabidir.

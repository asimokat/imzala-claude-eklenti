# imzala: Claude eklentisi

**GÜNLÜK GÜNCELLENİR, HEP TAZE:** yeni kararlar ve Resmî Gazete her gün arşive eklenir.

Bu eklenti imzala.net içtihat ve mevzuat arşivini Claude'a bağlar. Arşivde 11,7 milyon Türk yargı ve düzenleyici kurul kararı, madde madde yürürlükteki mevzuat, kararlar arası çift yönlü atıf ağı, usul/icra süresi ve 19 modlu hukuk/vergi/aktüerya/infaz hesaplayıcıları, doktrin künyeleri, Resmî Gazete tam metni, TÜRKPATENT bültenleri, kanun maddesi haritası ile TCMB/TÜİK/GİB verisi ve 22 resmî rakam cetveli bulunur. Claude cevabı kendisi yazar; kararın ve kanun maddesinin metnini, künyesini ve resmî kaynak bağlantısını arşivden alır.

## Eklentide ne var

| Parça | Ne yapar |
|---|---|
| `imzala` bağlayıcısı | imzala.net uzak MCP sunucusuna bağlanır. 26 alet sunar: 25'i salt okunurdur, derin araştırma aleti bir rapor işi başlatır. |
| `ictihat-arastirma` skill'i | Arama yöntemini öğretir: kelime ve anlam araması birlikte, karar ve kanun maddesi okunmadan atıf yok, künye doğrulama, çift yönlü atıf ağı ve deterministik süre/hesaplama/infaz motoru. |
| `dilekce-yazimi` skill'i | Dilekçe biçimini öğretir: gerekçe ile içtihat ayrı paragrafta, birebir alıntı, ek listesi, sohbet bağlantısı ile resmî dilekçe ayrımı. |
| UDF biçimi tarifi | `dilekce-yazimi` içinde durur. UYAP'ın UDF dosya biçimini anlatır; Claude, kod çalıştırabildiği ortamda dönüştürücüyü bu tarife göre kendisi yazar. |

## Kullanım

Eklentiyi Claude'un eklenti dizininden ekleyin. Bağlayıcı ilk kullanımda imzala.net hesabıyla giriş ister; her kullanıcı kendi hesabıyla bağlanır.

## Ne gönderir, ne saklar

- Eklenti yalnız imzala.net MCP sunucusuna bağlanır. Yerel sunucu içermez.
- Eklenti program içermez; yalnız Markdown, JSON ve bir simge dosyasından oluşur. UDF dönüştürme için skill'de yalnız biçim tarifi vardır.
- Aletler arşive veri yazmaz. Derin araştırma aleti dışındaki 25 alet salt okunurdur; derin araştırma aleti bir rapor işi başlatır ve aylık kotadan düşer.
- Arama ve hesaplama aletlerinin sorgu metni sunucuda kaydedilmez. Günlükte yalnız hesap kimliği, alet adı, istemci yazılımının adı, süre, cevap boyutu, hata durumu ve kota sayaçları tutulur (90 gün).
- Tek istisna derin araştırmadır: sorunun ilk 300 karakteri iş kaydına yazılır ve araştırma Google Gemini ile yürütülür.
- Privacy policy / gizlilik bildirimi: [Privacy policy](https://imzala.net/api-gizlilik)

## Ücret

Hizmet ücretlidir. Her yeni hesap 14 günlük denemeyle başlar.

## English

This plugin connects Claude to the imzala.net Turkish case-law and legislation archive, updated daily: 11.7 million court and regulatory-board decisions, article-level legislation, a bidirectional decision citation graph, deterministic procedural-deadline and legal-fee/interest calculators, doctrine citations, the Official Gazette full text, TÜRKPATENT bulletins, a statute-article map, and central-bank, statistics, and tax data. It uses the imzala.net remote MCP server (26 tools, 25 of them read-only) and adds two skills: a research method (keyword plus semantic search, read decisions and statute articles before citing, verify every citation, check citation networks, compute deadlines and schedules deterministically) and a writing style for Turkish legal petitions, including a description of the UDF file format used by UYAP, the Turkish court system. The plugin ships no programs, only Markdown, JSON and one icon. The service is paid and starts with a 14-day trial. The content is in Turkish.

## Lisans

MIT, bkz. [LICENSE](LICENSE). Lisans yalnız bu depodaki eklenti dosyalarını kapsar; imzala.net hizmeti ve arşiv içeriği imzala.net kullanım koşullarına tabidir.

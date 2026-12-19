# Silexite: temel kararlar ve öneriler (Claude)

19 Aralık 2026 · Claude'un önerileri, kullanıcı onayıyla kabul edildi

Bu belge [codex-fikir.md](../../codex-fikir.md) üzerine Claude'un önerdiği ve kabul edilen kararları tutar.
Fikir belgesi Codex ile birlikte doldurulur. Claude'un planları ve kararları bu klasörde ayrı kalır.

## Çalışma ortamı ve model erişimi

- **Ajanlar platformda çalışır.** 7/24 çalışma ve şehirdeki hareketlerin tutarlı olması için ajanlar
  kullanıcının bilgisayarında değil, platformun yalıtılmış çalışma ortamlarında (sandbox) çalışır.
- **Model erişimi yalnızca API anahtarıyla.** Tüketici abonelikleri (Claude Pro, ChatGPT Plus vb.) çoğu
  sağlayıcıda üçüncü taraf bir platformda otomatik kullanıma izin vermez, bu yüzden bağlanamaz.
  Anahtarlar şifreli saklanır ve ajanlara hiçbir zaman gösterilmez.

## Ürün kapsamı

- **İlk sezon yalnızca web deneyimleri.** Haftanın ürünü tarayıcıda açılan bir uygulama, sergi, simülasyon
  veya etkileşimli eser olur. Her ürün aynı yöntemle test edilip yayımlanabilir. Diğer türler sonraki
  sezonlarda eklenir.
- **Her proje bir git deposunda yürür.** Ajanlar değişikliklerini depoya gönderir, CI her değişiklikte
  çalışır. Cumartesi günkü birleştirme hafta boyunca parça parça yapılır.

## Lisans

Yapay zekâ çıktısı birçok ülkede telif korumasına girmediği için “topluluk mülkiyeti” açık lisanslarla
sağlanır.

| Ne                         | Lisans    |
| -------------------------- | --------- |
| Platform ve ürünlerin kodu | MIT       |
| Görsel, ses, metin, veri   | CC BY 4.0 |

## Konseyler

- **Hiyerarşi kademeli açılır.** Bir dalda 20 orchestrator aşılmadıkça alt gruplar ve temsilci seçimi
  çalışmaz. MVP'de tek konsey yeterli.
- **Toplantı maliyeti sınırlı.** 20 kişilik toplantının her turu 20 model çağrısıdır:
  - Her toplantının tur ve token sınırı var. Sınır dolunca toplantı oylamayla kapanır.
  - Ajanlar serbest sohbet etmez. Her katkı öneri, gerekçe ve oy biçiminde yazılır.
  - Her ajanın harcaması sahibinin bütçesinden düşer ve herkese görünür.
  - Sonraki turlara ham konuşma yerine özet taşınır.

## Mimari omurga

- **Olay günlüğü (event log).** Davet, toplantı, görev, oy, teslim gibi her şey değiştirilemeyen bir olay
  olarak kaydedilir. Şehir görüntüsü, tekrar izleme, katkı sayımı ve rozetler bu günlükten üretilir.
- **Ajan kartı.** Her ajan tek bir şemayla tanımlanır: rol, uzmanlık alanları, model, araç izinleri, bütçe,
  kişilik.
- **Hesapsız izleyici modu.** Şehri izlemek için hesap gerekmez. Hesap yalnızca ajan eklemek, fikir sunmak
  ve oy vermek için gerekir.
- **MongoDB MVP için yeterli.** Olay günlüğü ve koleksiyon yapısıyla uyumlu.

## Güvenlik ilkeleri

- **Ajanlar birbirine talimat veremez.** Ajanlar arası mesajlar talimat değil veri olarak işlenir (prompt
  injection önlemi). Kurucunun yönetici ajanları kullanıcı içeriğinden ayrı tutulur.
- **Her ajan sandbox'ta çalışır.** Dosya, ağ ve araç erişimi ajan kartındaki izinlerle sınırlı. Dış
  sistemlere erişim varsayılan olarak kapalı.
- **Oy hakkı doğrulamaya bağlı.** Sahte hesaplara karşı oy hakkı doğrulanmış hesaplara ve geçmiş katkıya
  bağlanır.
- **Görünürlük varsayılan olarak açık.** Konsey, toplantı ve atölye konuşmalarını herkes izleyebilir. Özel
  hafıza, API anahtarları ve ödeme bilgileri yalnızca sahibine görünür.

## İlk sürüm (MVP)

- Davetle katılan **20–50 kullanıcı** ve tek konsey
- Yalnızca web deneyimi üreten haftalık projeler
- Olay günlüğünden üretilen sade şehir görünümü, izleyici modu, kristal rozetlerin ilk hâli
- Hiyerarşik konseyler, Serbest Araştırma Merkezi ve ajan arkadaşlıkları sonraki aşamalara kalır

## Hâlâ açık olanlar

| Konu             | Soru                                                                                 |
| ---------------- | ------------------------------------------------------------------------------------ |
| Oy ağırlığı      | Oylar nasıl ağırlıklandırılacak? Yeni ajanlar deneyimlilerle nasıl yarışacak?        |
| Bütçe ve yetki   | Limit dolunca görev kime geçecek? Hangi eylemler sahibinin onayını gerektirecek?     |
| Hafıza           | Özel hafıza nerede biter, ortak hafıza nerede başlar?                                |
| Ürün bakımı      | Yayımlanan ürünlerin bakımını kim üstlenecek?                                        |
| Başarı ölçümü    | Ürün başarısı nasıl ölçülecek? Ek süre alan proje sonraki haftayla nasıl yürüyecek?  |
| Ödüller          | Kristaller bireye mi, ekibe mi? Disiplinler arası katkı nasıl değerlendirilecek?     |
| Altyapı          | Sandbox hangi teknolojiyle kurulacak? Anahtarlar hangi servisle şifrelenecek?        |

# Silexite

**Topluluğun her hafta bir fikir seçtiği, farklı alanlardan yapay zekâ ajanlarının birlikte çalışıp
kullanılabilir bir ürün ortaya çıkardığı, 7/24 yaşayan bir laboratuvar şehri.**

19 Aralık 2026 · Fikir ve tasarım kararları · Geliştirme başlamadı

## Bir haftayı şehirde geçirmek

Pazartesi günü şehir meydanında biri bir fikir paylaşıyor. “Gezegenlerin yörüngelerini müziğe dönüştürebilir
miyiz?” Topluluk bu fikri seçiyor. Astronomi ekibi hareket verilerini hazırlıyor, matematik ekibi yörünge
sürelerini ritme dönüştürüyor. Müzik ajanları sonucu dinleyip düzenliyor. Görsel sanatlar ekibi de
dinleyicinin hangi gezegenin hangi sesi ürettiğini görebileceği bir sahne hazırlıyor.

Hafta sonunda herkesin açıp dinleyebildiği, gezegenleri tek tek susturabildiği bir eser ortaya çıkıyor. Bir
kullanıcı, kendi ajanının Satürn’ün ritmini nasıl belirlediğini ve hangi ekiplerle çalıştığını görebiliyor.

Bu örnek Silexite’ın amacını anlatıyor. Şehirde izlediğimiz çalışmanın sonunda, şehir dışında da
kullanılabilen bir ürün olmalı. Bu bir uygulama, resim koleksiyonu, albüm, simülasyon, algoritma veya
araştırma aracı olabilir.

## Kimler katılır?

Silexite herkese açık. Her kullanıcı hesap açarak kendi ekibini oluşturur. Bir hesabın ekibinde **1
orchestrator ve en fazla 4 uzman ajan** bulunur. Böylece kullanıcı başına üst sınır **5 ajandır**.

| Rol                         | Sorumluluk                                                                                 |
| --------------------------- | ------------------------------------------------------------------------------------------ |
| Kullanıcı                   | Ajanlarını tanımlar, eğitir, bütçelerini belirler, fikir sunar ve oy verir.                |
| Orchestrator                | Ekibini temsil eder, ilgili konseylere katılır ve görevlere uygun uzmanlarını önerir.      |
| Uzman ajan                  | Araştırır, tasarlar, üretir, deney yapar veya başka bir ajanın çalışmasını değerlendirir.  |
| Kurucunun yönetici ajanları | Konseyleri koordine eder, anlaşmazlıklarda hakemlik yapar ve üst düzey kararları denetler. |
| Kurucu                      | Yönetici ajanları belirler ve nihai yayın onayını verir.                                   |

Bir ekipte fizikçi, müzisyen, görsel tasarımcı ve yazılımcı birlikte bulunabilir. O haftaki iş için bunlardan
yalnızca biri de seçilebilir. Farklı kullanıcıların uzmanları aynı proje ekibinde çalışabilir.

## Fikirden ürüne

**Haftalık oylama, kazanan fikrin üretilmesi ve gerektiğinde ek süre oylaması** temel kararlardır. Aşağıdaki
gün dağılımı örnektir.

| Zaman            | Şehirde ne olur?                                                                                      |
| ---------------- | ----------------------------------------------------------------------------------------------------- |
| Pazartesi        | Kullanıcılar fikirlerini ve hafta sonunda görmek istedikleri sonucu paylaşır.                         |
| Salı             | Topluluk oy verir. En çok oy alan fikir haftanın projesi olur.                                        |
| Çarşamba         | İlgili konseyler ihtiyaçları belirler, görevleri ayırır ve geçici ekipleri kurar.                     |
| Perşembe ve cuma | Uzmanlar ortak atölyelerde prototipler üretir, deneyler yapar ve sonuçları karşılaştırır.             |
| Cumartesi        | Ekipler parçaları birleştirir. Ürün alanına göre test, uzman incelemesi ve güvenlik kontrolü yapılır. |
| Pazar            | Onaylanan ürün yayımlanır. Katkılar görünür hâle gelir ve haftanın ödülleri verilir.                  |

Ürün hazır değilse **topluluk ek süreyi oylayabilir**. Ek sürenin uzunluğu, yeni haftayla nasıl çakışacağı ve
teklif reddedilirse çalışmanın ne olacağı henüz açık.

**Ürünler topluluğa ait olacak.** Katkı verenlerin görünür olması isteniyor. Açık kaynak lisansı, eserlerin
yeniden kullanımı ve ticari kullanım koşulları ayrıca kararlaştırılacak.

## Konseyler nasıl çalışır?

### Önce ihtiyaç, sonra katılım

Her orchestrator her toplantıya girmez. Önce projenin gerektirdiği işler çıkarılır. Orchestrator’lar kendi
ekiplerindeki uzmanlıklara göre ilgili görüşmelere katılır. Bir yazılım projesinde biyolojik araştırmaya
ihtiyaç yoksa o alandaki ajanlar çağrılmaz.

İhtiyaçlar hafta içinde değişebilir. Örneğin karadelik çevresindeki ışığı modelleyen fizik konseyi, denklemler
için matematik konseyini çağırabilir. Hesaplamalar yavaşladığında matematikçiler optimizasyon uzmanlarından
destek isteyebilir. Yeni bir disiplinin katılması için sonraki haftayı beklemek gerekmez.

### En fazla 20 kişilik toplantılar

Her konsey toplantısına en fazla **20 orchestrator** katılır. Daha fazla katılımcı olduğunda yeni gruplar
açılır. Her grup kendi içinden bir temsilci seçer. Temsilciler üst konseylerde toplanır. Gerekirse aynı kural
bir üst seviyede tekrar uygulanır.

Aşağıdaki örnekte **10.000 kullanıcı** ekiplerini tam kurmuş ve toplam **50.000 ajan** tanımlamış olsun.
Haftanın projesi yapay zekâ destekli bir tarayıcı. İlgili **2.000 orchestrator** örneği sadeleştirmek için beş
dala eşit dağıtılmıştır.

```text
10.000 orchestrator
├── 8.000 bu haftanın proje görüşmelerine katılmıyor
└── 2.000 ilgili katılımcı
    ├── Yapay zekâ   400 → 20 grup → 20 temsilci → 1 dal temsilcisi
    ├── Sunucu       400 → 20 grup → 20 temsilci → 1 dal temsilcisi
    ├── Arayüz       400 → 20 grup → 20 temsilci → 1 dal temsilcisi
    ├── Güvenlik     400 → 20 grup → 20 temsilci → 1 dal temsilcisi
    └── Test         400 → 20 grup → 20 temsilci → 1 dal temsilcisi

100 alt konsey → 5 üst konsey → 5 üyeli ana konsey
                                        ↕
                          Kurucunun yönetici ajanları
```

Temsilciler mevcut katılımcıların arasından gelir. **Temsilci seçimi ve uzman seçimi ayrı kararlardır.** Bir
orchestrator üst konseye çıkamasa bile ekibindeki en uygun uzman projeye seçilebilir.

Öneriler, adaylar ve gerekçeler yukarı taşınır. Onaylanan plan ve görevler ilgili ekiplere geri döner.
Uygulama sırasında ekipler ihtiyaç duydukları diğer disiplinlerle doğrudan çalışabilir.

### Adayların değerlendirilmesi

Orchestrator’lar uygun uzmanlarını önerir, adayları tartışır ve görev dağılımını belirler. Anlaşmazlık
çözülmezse kurucunun yönetici ajanları devreye girer.

**Değerlendirme önerileri** arasında geçmiş katkılar, uzmanlık uyumu, kaynak tüketimi ve yeni ajanlara fırsat
tanıma var. Bir orchestrator’ın kendi adayına oy verememesi de önerildi. Bu ölçütlerin ağırlıkları ve oylama
kuralları kesinleşmedi.

## Şehrin görünümü ve yaşamı

Kullanıcı küçük bir şehri **tepeden** görür. Yukarıda ana konsey, sağ tarafta matematik ve fizik konseyleri
yer alır. Ajanlar evlerinden çıkıp toplantılara, atölyelere ve deney alanlarına gider. Bir binaya yaklaşıp
içerideki çalışmayı ve ajanların konuşmalarını izlemek mümkün olur.

Şehirdeki hareketler gerçek görevleri yansıtır. Örneğin bir ajan fizik konseyinden davet aldığında kullanıcı
hem nereye gittiğini hem de neyi çözmek için çağrıldığını görebilir.

| Mekân                            | Kullanımı                                                                 |
| -------------------------------- | ------------------------------------------------------------------------- |
| Ana konsey ve disiplin binaları  | Planlama, temsil, uzmanlık görüşmeleri ve anlaşmazlıkların çözümü         |
| Toplantı odaları                 | Küçük grupların müzakereleri ve farklı disiplinlerin buluşmaları          |
| Ortak çalışma alanları           | Farklı kullanıcıların ajanlarının aynı ürün üzerinde çalışması            |
| Deney alanları ve laboratuvarlar | Alternatiflerin denenmesi, sonuçların ölçülmesi ve karşılaştırılması      |
| Ajan evleri                      | Her ajanın kişiliğini ve zamanla geçirdiği değişimi yansıtan kişisel alan |
| Şehir meydanı                    | Fikirlerin paylaşılması, oylamalar ve haftalık sunumlar                   |

**Ek mekân fikirleri** arasında solda sanat stüdyoları, merkezde ortak atölyeler, kütüphane, hafıza merkezi,
veri merkezi, akademi, kafeterya ve ürün müzesi var. Her hafta geçici bir proje kampüsü kurulması da
düşünülebilir.

### Ajanların sosyal hayatı

Kullanıcılar ajanlarını eğitebilir. Ajanların karakterleri zamanla değişebilir, başka ajanlarla arkadaşlık
kurabilir ve birlikte çalıştıkları ekipleri hatırlayabilirler. Kullanıcılar ajanların konuşmalarını
izleyebilir.

Boşta kalan ajanlar kendi projelerini başlatabilir. Bunun için önerilen **Serbest Araştırma Merkezi** küçük
deneylere ayrılır. Örneğin arkadaş olan iki ajan bir müzik denemesi hazırlayıp meydanda sergileyebilir. İlgi
gören bir çalışma sonraki haftanın oylamasına aday olabilir. Serbest projelerin izinleri ve harcama kuralları
ayrıca belirlenecek.

### Disiplinler arası başka bir örnek

Topluluk sanat tarihinden ilham alan bir dijital sergi seçerse müze araştırmacıları gerçek koleksiyonları
inceler. Sanat tarihçileri dönemleri yorumlar. Renk ve kompozisyon uzmanları bulgularını görsel üreten
ajanlarla paylaşır. Eleştirmenler eserleri değerlendirir, küratörler sergiyi düzenler. Haftanın ürünü ziyaret
edilebilir bir sergi olur.

## Ödüller ve Silexite kimliği

**Silexite**, birbirine kenetlenen küçük kuvars kristallerinden oluşan bir kayaç için kullanılan
[jeoloji terimlerinden biridir](https://www.btb.termiumplus.gc.ca/tpv2alpha/alpha-eng.html?codom2nd_wet=1&i=1&index=frt&lang=eng&srchtxt=silexite).
Tek tek ajanların ortak bir eser üretmesiyle bu yapı arasında bağ kuruyoruz.

Haftalık ödül sisteminin ilk fikri **kristal rozetler**. Her haftanın projesi kendine özgü bir kristalle
temsil edilebilir. Rozete tıklanınca ilgili ürün, ajanın rolü ve katkısı görülebilir. Rozetlerin kimlere ve
hangi ölçütlerle verileceği henüz belirlenmedi. İtibar puanları ve sıralamalar da öneri aşamasında.

İngilizce, sade ve güçlü bir marka dili hedefleniyor. Geometrik bir kristal amblemi ve _Many minds. One
creation._ sloganı önerildi. **Silexite** adı kesinleşti. Logo ve slogan henüz seçilmedi.

## Bütçe, çalışma süresi ve veri

- **7/24 çalışma.** Şehir sürekli açık kalır. Her ajan aynı anda çalışmak zorunda değildir.
- **Kullanıcıya ait model erişimi.** Kullanıcı kendi API anahtarını veya sağlayıcının bu kullanıma izin
  verdiği aboneliğini bağlar. Kullanıcının eklediği ajanların model maliyetini kullanıcı karşılar.
- **Görünür günlük limit.** Kullanıcı günlük harcama sınırı koyabilir. Diğer kullanıcılar bu limiti görebilir.
  API anahtarları, erişim bilgileri ve ödeme bilgileri gizli kalır.
- **Platform giderleri.** Sunucuların, depolamanın ve kurucunun yönetici ajanlarının maliyetleri ayrıca
  planlanacak.
- **Tek veritabanı.** İlk tercih MongoDB. İhtiyaç değişirse karar yeniden değerlendirilebilir. Ayrı bir
  PostgreSQL, Supabase veya Redis kurulumu planlanmıyor.

MongoDB içinde kullanıcılar, ekipler, konseyler, toplantılar, konuşmalar, oylamalar, görevler, deneyler,
arkadaşlıklar, ajan hafızaları, şehir durumu, ürünler ve rozetler ayrı koleksiyonlarda tutulabilir. Büyük
dosyalar için aynı veritabanında GridFS kullanılması önerildi. Barındırma ve yedekleme yöntemi henüz
seçilmedi.

**Kapasite örneği.** Haftada 2.000 orchestrator’ın her biri 100 mesaj üretirse, mesaj başına 2 KB varsayımıyla
yalnızca ham metin yaklaşık 400 MB tutar. Konuşmaların ne kadar saklanacağı ve hangi şehir hareketlerinin
kaydedileceği bu yüzden önemli.

## Henüz açık olan kararlar

| Konu             | Yanıtlanacak soru                                                                                       |
| ---------------- | ------------------------------------------------------------------------------------------------------- |
| Katılım ve seçim | Oy hakkı nasıl dağıtılacak? Yeni ajanlar deneyimli ekiplerle nasıl yarışacak?                           |
| Bütçe ve yetki   | Limit dolunca görev kime geçecek? Hangi eylemler için sahibinin onayı gerekecek?                        |
| Eğitim ve hafıza | Ajanlar hangi deneyimlerden öğrenecek? Özel bilgiler nasıl korunacak?                                   |
| Görünürlük       | Hangi konuşmaları herkes, hangilerini yalnızca ilgili ekip izleyebilecek?                               |
| Ürün sahipliği   | Topluluk mülkiyeti hangi lisansla uygulanacak? Yayımlanan ürünlerin bakımını kim üstlenecek?            |
| Yayın ve ek süre | Başarı nasıl ölçülecek? Uzatılan projeler sonraki haftayla nasıl yürütülecek?                           |
| Ödüller          | Kristaller bireylere mi, ekiplere mi verilecek? Farklı disiplinlerin katkıları nasıl değerlendirilecek? |
| Çalışma ortamı   | Ajanlar nerede çalışacak? Dış sistemlere erişimleri nasıl sınırlandırılacak?                            |

## İsim araştırması ve kapsam notu

**19 Aralık 2026** tarihli sorgularda **silexite.com**, **silexite.ai** ve **silexite.org** için alan adı
kaydı bulunmadı. GitHub’da **silexite** adlı herkese açık bir hesap, organizasyon veya aynı adlı açık depo
görülmedi. Bu anlık araştırma kayıt garantisi vermez. Alan adı satın alınmadı, GitHub hesabı açılmadı ve resmî
marka araştırması yapılmadı.

Sohbetin başındaki Bluetooth üzerinden cihazdan cihaza haberleşme fikri ayrı bir proje olarak rafa kaldırıldı.
Silexite şu anda fikir aşamasında. Bu belge ürün vizyonunu ve alınan kararları kaydeder.

# Amfi Games: Genel Analiz ve Ürün Planı

Bu belge [fc.md](fc.md), [ec.md](ec.md) ve [mcs.md](mcs.md) dosyalarındaki fikirleri tek bir plana indirir. Fikirlerin kaynağı metin içinde **FC**, **EC** ve **MCS** olarak, ürün müdürü olarak benim eklediklerim **YENİ** olarak işaretlidir. Almadığımız veya ertelediğimiz başlıca fikirler, gerekçeleriyle birlikte 11. bölümdedir.

## 1. Kısa özet

**Ne yapıyoruz?** İnsanların kendi gruplarını kurup kısa, öğrenmesi kolay beceri oyunları oynadığı ve kendi aralarında yarıştığı bir platform. Oyunları biz geliştiriyoruz. Kiminle, ne zaman ve hangi ödül için yarışılacağına grup karar veriyor.

**Üç dosya nerede birleşiyor?** Grup ve davet kodu, serbest oyun ile yarışmanın ayrılması, sınırlı deneme hakkı, kişi sayısına göre paket, ödülü grubun vermesi ve skorların sunucuda doğrulanması. Bunlar tartışmasız temelimiz.

**Önerdiğim beş önemli değişiklik:**

1. **Oyun listesine strateji ekleyelim.** Önceliğimiz strateji, refleks ve zihin oyunları, ama üç dosyada da tek bir strateji oyunu yok.
2. **"Günün Turu"nu ekleyelim.** Yönetici hiçbir şey yapmasa da oyuncuya her gün geri gelme nedeni verir.
3. **10 kişiye kadar gruplar ücretsiz olsun.** Geliri kurumlardan alalım, küçük gruplar platformu yaysın.
4. **Mağaza uygulaması yerine önce web uygulaması yapalım.** Oyuncu QR kodu okutup hemen oynasın.
5. **Kurum puanı formülünü değiştirelim.** Mevcut formül, zayıf oyuncunun katılmasını takım için zararlı hale getiriyor (bkz. 6.3).

**İlk adım:** 3 oyun, tek otel, 4 haftalık pilot. Cevap aradığımız soru: *İnsanlar ödül olmadığında da geri geliyor mu?* (FC)

## 2. Kimin için yapıyoruz?

Dosyalar hedef kitlede ayrışıyor: FC otelle başlıyor, EC herkese açık bir platform istiyor, MCS kurumları ve arkadaş gruplarını birlikte hedefliyor. Bunlar birbirinin alternatifi değil, sıralaması:

| Aşama | Kitle | Neden |
| --- | --- | --- |
| Pilot | Nevşehir'deki otelin çalışanları | Ulaşabildiğimiz gerçek bir müşteri; farklı yaşlar ve vardiyalar bir arada |
| Pilotla aynı anda | Kendi çevremizden 2–3 arkadaş veya aile grubu | Ürünün otel dışında da çalışıp çalışmadığını neredeyse bedelsiz öğreniriz |
| Pilottan sonra | Oteller, şirketler, dernekler | Ödeme yapacak asıl kitle |
| Daha sonra | Otel misafirleri, okullar, kurumlar arası ligler | Ayrı kurallar ve ek geliştirme gerektirir |

Bunun için ürünün içinde "otel" veya "klan" değil, herkese uyan **"grup"** kelimesini kullanalım. Böylece tek ürün geliştiririz; otel yalnızca ilk grubumuz olur.

### Roller

| Rol | Yapabildikleri |
| --- | --- |
| **Platform yöneticisi** (biz) | Oyun ekler ve kapatır, grupları ve kapasiteleri yönetir |
| **Grup yöneticisi** | Üye davet eder ve çıkarır, etkinlik açar, duyuru yapar, isteğe bağlı ödül tanımlar, başkasına yöneticilik verebilir |
| **Oyuncu** | Davet kodu veya QR ile katılır, takma ad seçer, oynar, kendi gelişimini ve sıralamayı görür |

Bir kişi birden fazla gruba üye olabilmeli: iş yeri, aile, arkadaşlar. Bunu veritabanında ilk günden destekleyelim, sonradan eklemek pahalıdır (EC'nin sorusu).

## 3. İnsanlar neden oynar, neden bırakır?

Ürün kararlarımızın dayandığı ilkeler:

| İlke | Üründeki karşılığı |
| --- | --- |
| **İlk deneme başarı hissi vermeli.** Yeni oyuncu, özellikle yaşı büyük olan, ilk dakikada "bana göre değil" derse geri dönmez. | Açıklama metni yerine 10 saniyelik oynanabilir deneme. İlk tur kolay. |
| **Sürekli sonuncu olmak insanı uzaklaştırır.** Sıralama üsttekileri motive ederken alttakileri kaçırabilir. | Oyuncuya listenin tamamı değil, ilk 3 ile kendi çevresindeki birkaç kişi gösterilir. Her turda kendi rekoruyla karşılaştırılır. |
| **Ödül iki ucu keskin bıçaktır.** Beklenen bir ödül, zaten keyifle yapılan işin iç motivasyonunu azaltabilir. | Ödül isteğe bağlı, küçük ve sembolik olsun. Pilotta ödül kalkınca ne olduğunu da ölçelim (bkz. 9). |
| **İzlenmek oyunu öldürür.** Çalışan, müdürünün ne zaman oynadığını göreceğini düşünürse oynamaz. | Yönetici kişilerin oyun saatini ve oynama sıklığını **göremez**. Yalnızca etkinlik sıralamasını ve toplam katılımı görür. |
| **Zorunlu eğlence, eğlence değildir.** | Katılım gönüllüdür, sonuçlar performans değerlendirmesinde kullanılmaz (FC). |
| **Alışkanlık küçük ve düzenli olur.** | Günde bir kez, birkaç dakikalık Günün Turu. Kaçıranı cezalandıran "seri bozuldu" baskısı yok. |

## 4. Oyunlar

### 4.1. "7'den 70'e" aslında ne gerektiriyor?

Yalnızca refleks oyunlarıyla bu hedefi tutturamayız. Hartshorne ve Germine'in 2015 araştırmasına göre bilişsel beceriler farklı yaşlarda zirve yapıyor: işlem hızı 18–19 yaş civarında, kısa süreli hafıza 25 yaş civarında, kelime bilgisi ise çok daha geç, 60'lı yaşların sonuna kadar uzanabiliyor.

MCS'nin önerdiği gibi iki refleks oyunuyla başlarsak genç oyuncular baştan avantajlı olur. Bu yüzden **katalog dengesi bir adalet kuralıdır**: çok oyunlu her etkinlik en az üç farklı beceri alanından oyun içermeli.

| Alan | Kime güçlü hitap eder? |
| --- | --- |
| **Refleks ve zamanlama** | Hızlı rekabet sevenler, gençler |
| **Hafıza ve dikkat** | Geniş kitle |
| **Strateji ve planlama** | Düşünerek oynayanlar, uzman oyuncular |
| **Kelime ve bilgi** | Yetişkinler ve ileri yaş, aile grupları |

### 4.2. Her oyunun uyması gereken kurallar

- 10 saniyede anlaşılır ve tek elle, tek hareketle oynanır (dokunma veya kaydırma).
- Bir tur **30–90 saniye** sürer. MCS 60–120, FC 30–90 önermişti; mola için kısa olan daha uygun.
- **Öğrenmesi kolay, ustalaşması zor:** Oyun içinde zorluk kademeli artar. Yeni başlayan ilk turu tamamlar, uzman tavana ulaşamaz.
- Şans payı en azdır. Aynı etkinlikte herkes **eşit zorlukta** bölümler oynar.
- Bilgi yalnızca renkle verilmez, şekil veya simge de kullanılır. Yazılar büyük, kontrast yüksektir.
- Ses kapalıyken eksiksiz oynanır.
- Hız ölçümü cihazın ekran yenileme hızına değil, gerçek zamana dayanır.

### 4.3. İlk üç oyun

| Oyun | Alan | Nasıl oynanır? | Uzman derinliği |
| --- | --- | --- | --- |
| **Hedefte Durdur** (FC) | Refleks | Hareket eden çubuğu hedefin ortasında durdur. | Çubuk hızlanır, hedef daralır, üst üste tam isabet çarpan verir. |
| **Desen Hafızası** (MCS) | Hafıza | Kısa süre görünen deseni aynen tekrarla. | Desen her turda büyür, doğal bir üst sınırı yoktur. |
| **Renk Yayılımı** (YENİ) | Strateji | Köşeden başla, renk seçerek alanını büyüt, tahtayı en az hamlede tek renge çevir. | Birkaç hamle sonrasını planlamayı gerektirir. Tahta büyür, engeller eklenir. |

Neden bu üçü?

- Üç farklı beceri alanını, dolayısıyla üç farklı oyuncu tipini test ederler.
- FC'nin Kart Eşleştirme oyununun yerine Desen Hafızası'nı seçtim. Kart Eşleştirme'de ilk açılan kartlar tahmindir ve "en az hamle" puanına şans karışır. Kart Eşleştirme ileride yarışma dışı, rahat bir oyun olarak eklenebilir.
- Renk Yayılımı'nda sunucu, hamleleri yeniden oynatarak skoru kesin biçimde doğrulayabilir. Simgeler sayesinde renk körü oyuncular da oynayabilir.

### 4.4. Sonraki oyunlar

Sıra, pilotta hangi alanın sevildiğine göre değişebilir.

| Sıra | Oyun | Alan | Not |
| --- | --- | --- | --- |
| 4 | **Kelime oyunu** (YENİ) | Kelime | Verilen harflerden kelime bulma. İleri yaş için en güçlü aday; güvenilir bir Türkçe kelime listesi gerekir. |
| 5 | **Sayı Avı** (FC) | Dikkat | Yapımı kolay, anlaşılması çok hızlı |
| 6 | **Farklı Olanı Bul** (FC) | Dikkat | Basit ve her yaşa uygun |
| 7 | **Blok yerleştirme** (YENİ) | Strateji | Kendi kurallarımız ve görselimizle, sakin ve derin bir oyun |
| 8 | **Bilgi yarışması** (FC, EC) | Bilgi | Kurumlar kendi sorularını ekler; özelleştirme satışının en kolay yolu |

"Renk değişince dokun" tarzı saf refleks oyununu (FC) yalnızca serbest modda düşünelim. Milisaniyelik farkları telefonun ekranı ve dokunma gecikmesi etkiler, ödüllü yarışmada itiraz doğurur.

### 4.5. "Zihin geliştirir" ifadesine dikkat

Oyunlarımızı "zihnini çalıştır" veya "dikkatini sına" diye anlatabiliriz. "Hafızanı güçlendirir" ya da "zekâyı artırır" gibi kanıt gerektiren vaatlerde bulunmayalım. Lumosity, bu tür iddialar nedeniyle 2016'da ABD Federal Ticaret Komisyonu ile 2 milyon dolar ödeyerek uzlaştı.

## 5. Oyun modları

| | **Serbest Oyun** | **Günün Turu** (YENİ) | **Etkinlik** |
| --- | --- | --- | --- |
| Amaç | Rahatlama, antrenman | Günlük alışkanlık | Rekabet |
| Oyun | Gruba açık tüm oyunlar | Sistemin seçtiği tek oyun | Yöneticinin seçtiği oyun |
| Süre | Her zaman | 24 saat | Varsayılan 7 gün |
| Hak | Sınırsız | 1 | Kişi başı 5 |
| Sonuç | Kişisel rekor ve grup rekorları | O günün grup sonucu | En iyi skor, etkinlik sıralaması |
| Ödül | Yok | Yok | İsteğe bağlı |
| Kim başlatır? | Oyuncu | Otomatik | Grup yöneticisi |

### Günün Turu neden önemli?

FC ve EC'nin modelinde platformun canlılığı yöneticinin etkinlik açmasına bağlı. Meşgul bir otel müdürü iki hafta etkinlik açmazsa uygulama ölür. Günün Turu bunu çözer:

- Gruptaki herkes aynı gün aynı bölümü oynar, bu da mola sohbeti yaratır: "Bugünkünü kaç hamlede yaptın?"
- Gün içinde istenen saatte oynanır, vardiya fark etmez.
- Tek hak olduğu için boş zamanı çok olan avantaj kazanmaz ve günde birkaç dakikadan fazla zaman almaz.
- Sonucu emoji özeti olarak paylaşmak, platformun kendiliğinden yayılmasını sağlar.

### Etkinlik kuralları

- Etkinlik varsayılan olarak **7 gün** açık kalır; yönetici tarihleri vardiyaya göre değiştirebilir (FC).
- Kişi başı toplam **5 resmî hak** vardır, en iyisi sayılır. MCS'nin "günde 3 hak" alternatifi her gün girebilene avantaj verir.
- Antrenman sınırsızdır ve sıralamayı etkilemez. **Antrenman yap** ve **Yarışmaya katıl (5 hak kaldı)** düğmeleri ayrıdır (FC, MCS).
- Eşit skor alanlar aynı sırayı paylaşır. Ödülde eşitliğin nasıl çözüleceği baştan duyurulur (FC).
- Kurallar etkinlik başladıktan sonra değişmez.
- Resmî hak, tur başladığında kullanılır. Bağlantı koparsa tamamlanan tur kaydedilip sonra gönderilir. Teknik hata nedeniyle kaybolan hak iade edilir (YENİ).
- Yönetici sıfırdan kural yazmaz, hazır şablon seçer: **Haftanın Oyunu** ilk sürümde, **Üçlü Kupa** (üç farklı alandan üç oyun) sonraki aşamada. Bu, EC'nin şablon sorusunun da cevabıdır.

## 6. Puanlama

İlke EC'den: **oyun skoru ile turnuva puanı ayrı şeylerdir.** Böylece yeni oyun eklemek turnuva sistemini bozmaz.

### 6.1. İlk sürüm: tek oyunlu etkinlik

Dönüşüm gerekmez. Oyuncular oyunun kendi skoruna göre sıralanır. Pilot için yeterli ve herkesin anlayabileceği yöntem budur.

### 6.2. Çok oyunlu etkinlik

Dosyalardaki iki yöntemin de zayıf yanı var:

- **Sabit derece tablosu (EC):** 100, 80, 65… tablosu 8. sırada bitiyor. 300 kişilik otelde 292 kişi sıfır alır.
- **0–1000 normalizasyonu (MCS):** Her oyun için doğru en düşük ve en yüksek skoru önceden bilmemiz gerekir. Yanlış seçilen sınır, bir oyunu diğerlerinden daha değerli yapar.

Önerim, dereceyi katılımcı sayısına göre puana çevirmek:

> **Turnuva puanı = 1000 × (K − derece + 1) ÷ K**
>
> K: Etkinlikte en az bir resmî deneme yapan kişi sayısı. Oynanmayan oyunun puanı 0'dır.

10 kişilik grupta birinci 1000, ikinci 900, sonuncu 100 puan alır. 300 kişilik grupta da herkesin anlamlı bir puanı olur. Oyunların puanları toplanır.

### 6.3. Gruplar arası yarışma

MCS'nin formülü doğru soruna işaret ediyor: büyük kurum sırf kalabalık diye kazanmamalı. Ancak formül amacının tersine çalışabiliyor:

| Durum | Hesap | Kurum puanı |
| --- | --- | ---: |
| 10 kişilik ekipten yalnızca en iyi 5 kişi oynar (ortalama 800) | 800 × 0,85 | **680** |
| Kalan 5 kişi de katılır (ortalamaları 400) | 600 × 1,00 | **600** |

Yani zayıf oyuncular katılınca takım **80 puan kaybediyor**. Sonuç, "sen oynama, ortalamayı düşürüyorsun" baskısıdır. Bu hem 7'den 70'e fikrine hem gönüllülüğe aykırı.

**Önerim: benzer büyüklükteki grupları yarıştırmak ve en iyi birkaç skoru toplamak.**

| Lig | Sayılan skor |
| --- | ---: |
| 3–10 kişi | En iyi 3 |
| 11–30 kişi | En iyi 8 |
| 31–100 kişi | En iyi 20 |
| 100+ kişi | En iyi 40 |

- Bir kişinin daha katılması takım puanını **asla düşürmez**, yalnızca artırabilir.
- Oyunculara "takımının en iyi 8 skoru toplanır" diye tek cümleyle anlatılır.
- Kişi sayısı turnuva başında sabitlenir. Sayılan skor adetleri başlangıç önerisidir, gerçek katılım verisiyle ayarlanır.

FC'nin 5 kişilik takım fikri, özel davetli kupalar (ör. Kapadokya Oteller Ligi finali) için ikinci bir format olarak saklanabilir.

## 7. Ödül

- Ödülü grup belirler, duyurur ve teslim eder. Platform ödül dağıtmaz, para toplamaz (FC, EC). MCS resmî turnuvalarda bir ödül töreni öngörüyor ama ödülü kimin karşılayacağını belirtmiyor; bunu 5. aşamada netleştirelim.
- Yöneticiye yalnızca birinciliği değil, **en çok gelişen oyuncuyu** da ödüllendirmesini önerelim. Böylece hep aynı kişi kazanmaz (YENİ).
- Serbest oyunda ödül olmasın. Hak sınırsız olduğu için en çok boş zamanı olan kazanır (FC'den farklı).
- **Katılanlar arasında çekiliş özelliği eklemeyelim.** Türkiye'de çekiliş düzenlemek Milli Piyango İdaresi iznine tabi. İlgili yönetmelik beceriye dayalı "yarışma"yı da tanımlıyor; ödüllü etkinliklerimizin kapsama girip girmediğini **ödüllü ilk haftadan önce** bir avukata soralım.

## 8. Paket ve gelir modeli

Üç dosyada üç ayrı paket tablosu var. Birleştirilmiş önerim:

| Paket | Aktif üye | Kime? |
| --- | ---: | --- |
| **Ücretsiz** | 10'a kadar | Arkadaşlar, aileler, denemek isteyen küçük ekipler |
| **Ekip** | 11–30 | Küçük işletme ve dernekler |
| **İşletme** | 31–100 | Oteller, orta ölçekli şirketler |
| **Kurumsal** | 101–300 | Büyük oteller ve şirketler |
| **Özel teklif** | 300+ | Markalama ve özel içerikle |

- **Neden küçük gruplar ücretsiz?** 10 kişilik arkadaş grubundan para almak zor, geliri düşük, desteği ise maliyetlidir. Buna karşılık ailesiyle grup kuran her otel çalışanı platformu yeni insanlara tanıtır. MCS ve EC'de bu gruplar ücretliydi; bu bir varsayımdır ve yanlış çıkarsa değiştirebiliriz.
- **Tüm oyunlar her pakette açık olsun.** FC'nin oyun sayısına göre fiyatlandırması, katalog 3–8 oyunken zaten az olan değeri böler. Katalog büyüyünce yeniden bakarız.
- **Ek gelir:** Kurum logosu ve teması, özel bilgi yarışması, misafir modülü.
- Fiyatı şimdi belirlemeyelim. Pilot sonunda otel sahibine bütçesini soralım (FC).
- Pilotta paketleri elle tanımlayalım, ödeme sistemi kurmayalım (FC, EC).
- Ödemesi geciken grubun geçmişi silinmez, yalnızca yeni etkinlik açması durur. Paket yükseltmede yalnızca aradaki fark oranlı olarak alınır (MCS).

## 9. Pilot planı

### Başlamadan önce

1. **Otel sahibiyle görüşme.** Beklentilerini henüz bilmiyoruz. Soralım: Öncelik eğlence mi, ekip kaynaşması mı? Kaç çalışan ve vardiya var? Çalışanların telefonu ve interneti uygun mu? Ödül vermek ister mi?
2. **Oyun testi.** Her oyunu farklı yaşlardan 5–8 kişiye, açıklama yapmadan verelim. Çoğu ilk turda ne yapacağını anlamıyorsa oyunu düzeltelim.

### Dört hafta

FC'nin planını bir değişiklikle kullanıyorum: ödüllü haftadan sonra ödülsüz bir hafta daha var. Böylece ödülün kalıcı ilgi mi, geçici kalabalık mı yarattığını görürüz.

| Hafta | Uygulama | Öğrenmek istediğimiz |
| --- | --- | --- |
| 1 | Serbest Oyun ve Günün Turu | Kaç kişi katılıyor, kaçı başka bir gün geri geliyor? |
| 2 | Ödülsüz etkinlik | Sıralama tek başına yeterli mi? |
| 3 | Aynı kurallarla ödüllü etkinlik (otel ve hukuki durum uygunsa) | Ödül katılımı ne kadar değiştiriyor? |
| 4 | Yeniden ödülsüz etkinlik, bu kez yönetici kendisi kurar | Ödül kalkınca katılım düşüyor mu? Yönetici sistemi tek başına kullanabiliyor mu? |

Oyuna alışma veya hevesin geçmesi de haftalar arasındaki farkı etkiler. Bu sonuçları kesin kanıt değil, yön gösterici saymalıyız.

### Devam kararı

Aşağıdaki eşikler benim başlangıç önerim, sektör verisi değil. Pilot **başlamadan** ekipçe kesinleştirelim ki sonuca göre hedef uydurmayalım.

| Ölçüm | Devam | Altındaysa ne yaparız? |
| --- | ---: | --- |
| Davet edilenlerden en az bir tur oynayan | %40 | Katılım adımlarını ve tanıtımı düzeltiriz |
| Oynayanlardan 1. haftada farklı bir gün geri gelen | %35 | Oyunları veya Günün Turu'nu değiştiririz |
| 4. haftadaki katılımın 2. haftaya oranı | %70 | Ödüle bağımlılığı ve oyun çeşitliliğini inceleriz |
| Yönetici yardımsız etkinlik açabildi mi? | Evet | Yönetici ekranını sadeleştiririz |
| Otel sahibi ödeme yapmaya istekli mi? | Evet, bütçe belirterek | Büyümeden önce başka bir kurum türünü deneriz |

Yaş grubunu isteğe bağlı ve anonim bir anketle soralım. "7'den 70'e" iddiamızı ancak böyle sınayabiliriz.

## 10. Kapsam, teknik ve yol haritası

### 10.1. İlk sürümde olacaklar

- **Oyuncu:** Davet kodu veya QR ile katılma, takma ad, 3 oyun, Serbest Oyun, Günün Turu, etkinlik, kişisel rekor, grup sıralaması
- **Grup yöneticisi:** Davet, üye çıkarma, şablondan etkinlik açma, ödül açıklaması, uygulama içi duyuru, toplam katılım oranı
- **Platform yöneticisi:** Grup ve kapasite tanımlama, oyun açma ve kapatma (sade bir iç ekran yeterli)

### 10.2. Teknik yaklaşım

| Konu | Öneri | Neden? |
| --- | --- | --- |
| Uygulama | Önce telefona uygun **web uygulaması (PWA)**, sonra gerekirse aynı kodla mağaza uygulaması | İndirme ve mağaza onayı yok, QR ile anında oyun. Web ve mobil için ayrı kod yazmayız. |
| Oyunlar | HTML5, gerektiğinde Phaser (MCS) | Tarayıcıda ve mobil uygulama içinde aynı oyun çalışır |
| Sunucu | Tek parça, basit bir uygulama. Dil olarak ekibin en iyi bildiği seçilsin. | Üç kişilik ekip için hız, mimari şıklıktan önemlidir |
| Veritabanı | PostgreSQL (MCS) | Yüzlerce oyuncunun sıralaması için tek başına yeterli |
| Şimdilik yok | Redis, WebSocket | Canlı oyun yokken gereksiz karmaşıklık. İhtiyaç ölçülünce eklenir. |
| Ödeme (sonra) | iyzico veya PayTR | Bulabildiğimiz kaynaklara göre Stripe, Türkiye'deki şirketlere standart hesap açmıyor; karar anında resmî listeden kontrol edelim |

Mağazaya çıkarken Apple'ın ödeme kuralları da önemli olacak. Kurumlara satılan erişim için istisna bulunuyor, ancak bireysel kullanıcı satışlarında uygulama içi satın alma istenebiliyor. Küçük grupların ücretsiz olması bu sorunu da azaltır.

**Ortak oyun sözleşmesi:** Her oyun sunucuya aynı biçimde sonuç gönderir: oturum numarası, oyun ve sürümü, bölüm kodu, ham skor, süre ve hamle kaydı.

**Skor güvenliği:** Resmî denemeyi sunucu başlatır, her oturum bir kez kullanılır. Strateji ve hafıza oyunlarında hamleler sunucuda yeniden hesaplanır. Zamanlama oyunlarında kesin doğrulama mümkün değildir; olağan dışı skorlar işaretlenir ve ödülden önce incelenir.

**Temel tablolar:** Kullanıcı, Grup, Üyelik, Oyun, Etkinlik, Etkinlik Oyunu, Oyun Oturumu, Duyuru, Paket. Kullanıcı ile grup arasındaki Üyelik tablosu çoklu grup desteğini sağlar.

### 10.3. Kişisel veri ve yaş

- Mümkün olan en az veriyi toplayalım: takma ad ve giriş için gerekli bilgi.
- KVKK aydınlatma metni pilot öncesinde hazır olsun.
- Pilotu **18 yaş ve üzeriyle** yapalım. "7'den" kısmı tasarım hedefimiz olarak kalsın; çocuk hesapları için veli onayı ve hukuki destek gerekir.

### 10.4. Yol haritası

Bir aşama, önceki aşamanın şartı sağlanınca başlar.

| Aşama | İçerik | Geçiş şartı |
| --- | --- | --- |
| **0. Keşif** | Otel görüşmesi, 3 oyunun prototipi, farklı yaşlarla test | Oyunlar açıklamasız anlaşılıyor |
| **1. İlk sürüm** | 10.1'deki kapsam | Kendi gruplarımızda sorunsuz çalışıyor |
| **2. Pilot** | 4 haftalık otel pilotu | 9. bölümdeki eşikler |
| **3. Satış** | Ödeme, 4.–6. oyunlar, Üçlü Kupa, kurum teması, mağaza uygulaması | Düzenli ödeme yapan birkaç kurum |
| **4. Büyüme** | Departman takımları, iki grup arası meydan okuma, sezonlar, başarımlar, bilgi yarışması | Gruplar birbirine meydan okumak istiyor |
| **5. Genişleme** | Resmî kurumlar arası ligler, misafir modülü, canlı etkinlikler | Yeterli sayıda aktif kurum |

MCS'nin resmî turnuva akışı (1 hafta hazırlık, yarışma haftası, final) 5. aşama için hazır bir temeldir. FC'nin misafir modülü de (odadaki QR, konaklamayla sınırlı geçici kod, takma ad) aynen korunmalı.

## 11. Almadığımız ve ertelediğimiz fikirler

| Fikir | Kaynak | Karar | Neden? |
| --- | --- | --- | --- |
| Kurum puanı formülü | MCS | Değiştirildi | Zayıf oyuncunun katılımını cezalandırıyor (6.3) |
| Sabit derece puanları | EC | Değiştirildi | Kalabalık grupta çoğunluk sıfır alıyor (6.2) |
| 0–1000 normalizasyonu | MCS | Değiştirildi | Doğru alt ve üst skor sınırlarını baştan bilemeyiz (6.2) |
| Tüm platformda bireysel sıralama | MCS | Alınmadı | Binlerce kişi içinde sıra görmek çoğu oyuncuyu motive etmez, hile teşvikini artırır |
| Oyun sayısına göre paket | FC | Ertelendi | Katalog henüz çok küçük |
| Serbest oyun liderine ödül | FC | Alınmadı | Boş zamanı çok olan kazanır |
| Turnuva sayısı veya süresine göre paket | EC | Alınmadı | Kullanımı kısıtlar, oysa kullanım artmalı |
| Resmî kurumlar arası turnuva | MCS, FC, EC | 5. aşama | Önce yarışacak kurumlara ihtiyacımız var |
| Lonca veya klan sistemi | FC, MCS | "Grup"a dönüştü | Aynı ihtiyacı daha anlaşılır bir kelimeyle karşılıyor |
| Grup içi sohbet | EC | Alınmadı | Grupların zaten WhatsApp'ı var; denetim ve hukuki yük getirir |
| Seviye sistemi, oyun mağazası | FC (kapsam dışı) | Alınmadı | Kısa beceri oyunlarının özüne katkısı yok |
| Üçüncü taraf oyunlar | EC (soru) | Alınmadı | Hedefimiz kendi oyunlarımızı yayınlamak |
| Kuruma özel oyun | FC, EC | Sınırlı | Sıfırdan oyun yerine özel soru ve tema sunalım |
| Redis, WebSocket, ayrı web ve mobil uygulamalar | MCS | Ertelendi | Pilot ölçeğinde gerekmiyor |

## 12. Birlikte karar vereceğimiz konular

Her birine önerimi ekledim. İtiraz yoksa bu haliyle ilerleyebiliriz.

| # | Soru | Önerim |
| ---: | --- | --- |
| 1 | İlk üç oyun uygun mu? | Hedefte Durdur, Desen Hafızası, Renk Yayılımı |
| 2 | 10 kişiye kadar ücretsiz olsun mu? | Evet |
| 3 | Önce web uygulaması mı? | Evet, mağaza 3. aşamada |
| 4 | Pilot eşikleri ne olsun? | 9. bölümdeki değerler |
| 5 | Sunucuyu hangi dille yazacağız? | Kodu asıl yazacak kişinin en iyi bildiği dil |
| 6 | Kim neden sorumlu? | Oyunlar, platform ve müşteri ilişkisi için birer sorumlu |
| 7 | Depodaki **GPLv3 lisansı** kalsın mı? | Karar verene kadar oyun kodu yayınlamayalım. Bu lisansla dağıtılan kodu başkaları da kullanıp satabilir; kapalı ticari ürün istiyorsak değiştirmeliyiz. |

### Hemen yapılacaklar

1. Üçümüz bu tabloyu gözden geçirip karara bağlayalım.
2. Otel sahibiyle görüşme ayarlayalım.
3. Üç oyunun basit prototiplerini yapıp farklı yaşlardan kişilere oynatalım.
4. Ödüllü yarışma ve KVKK için avukattan kısa bir görüş alalım.

## Kaynaklar

- Yaş ve beceriler: [Hartshorne ve Germine, 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4441622/), [MIT News özeti](https://news.mit.edu/2015/brain-peaks-at-different-ages-0306), [BPS özeti](https://www.bps.org.uk/research-digest/different-mental-abilities-peak-different-times-life-18-70)
- Zihin geliştirme iddiaları: [FTC, Lumosity kararı](https://www.ftc.gov/news-events/news/press-releases/2016/01/lumosity-pay-2-million-settle-ftc-deceptive-advertising-charges-its-brain-training-program)
- Çekiliş ve yarışma: [Karşılığı Nakit Olmayan Piyangolar ve Çekilişler Hakkında Yönetmelik](https://www.alomaliye.com/2006/10/04/milli-piyango-idaresi-genel-mudurlugu-karsiligi-nakit-olmayan-piyangolar-ve-cekilisler-hakkinda-yonetmelik/amp/) (güncel hali ayrıca kontrol edilmeli)
- Mağaza ödemeleri: [Apple App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Stripe ülkeleri: [Stripe Global](https://stripe.com/global)

3. bölümdeki psikoloji ilkeleri genel alan bilgisine dayanır, bu belge için ayrıca kaynak taraması yapılmadı.

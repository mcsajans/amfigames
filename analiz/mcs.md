1. Proje Özeti ve Vizyon

Amfi Games; şirketlerin, sivil toplum kuruluşlarının (STK), otellerin, derneklerin ve arkadaş gruplarının web ve mobil tabanlı olarak bir araya gelip oyun oynayabileceği, sosyalleşebileceği ve rekabet edebileceği B2B ve B2C hibrit bir oyun ve turnuva platformudur.

Temel Hedefler

Kapsayıcılık ("7'den 70'e"): Yaş veya oyun tecrübesi fark etmeksizin herkesin kolayca kavrayıp oynayabileceği, öğrenmesi kolay ama ustalaşması keyifli oyunlar sunmak.

Oyun Odağı: Şans faktörünün en aza indirildiği; refleks, dikkat, el-göz koordinasyonu ve yetenek odaklı mini oyunlar geliştirmek.

Kurumsal ve Topluluk Etkileşimi: Kurum içi motivasyonu artırmak (gamification) ve Amfi Games tarafından düzenlenen kurumlar arası (B2B) resmi turnuvalarla marka bilinirliğini büyütmek.

2. Kullanıcı Rolleri ve Yetki Matrisi

Sistem temel olarak 3 ana rol üzerine kurgulanacaktır:

Rol

Tanım

Temel Yetkiler

Platform Admin (Amfi Games)

Sistemin sahibi ve yöneticisi.

Tüm kurumları yönetme, yeni oyun ekleme, resmi kurumlar arası turnuva oluşturma, abonelik paketlerini düzenleme.

Oluşum / Klan Admini

Paketi satın alan kişi (İK yöneticisi, dernek başkanı, grup lideri vb.).

Ödeme ve abonelik yönetimi, ekibe üye davet etme/çıkarma, oynanacak oyunları seçme, iç turnuva/etkinlik başlatma, kurum içi raporları görme.

Oyuncu (Üye)

Bir oluşuma/klana dahil olan son kullanıcı.

Seçilen oyunları oynama, pratik (egzersiz) moduna katılma, resmi turnuvalarda yarışma, liderlik tablolarını görüntüleme.

3. Abonelik ve Paket Sistemi (SaaS Modeli)

Oluşum adminleri, ekiplerindeki kişi sayısına göre düzenli abonelik (aylık/yıllık) satın alır. Ödeme sorumluluğu tamamen Oluşum Adminine aittir.

Paket 1 (Başlangıç): 1 - 10 Kişi (Arkadaş grupları, küçük ekipler)

Paket 2 (Standart): 11 - 30 Kişi (Butik ajanslar, küçük dernekler)

Paket 3 (Profesyonel): 31 - 50 Kişi (Orta ölçekli şirketler, otel ekipleri)

Paket 4 (Kurumsal): 50 - 100 Kişi (Büyük şirket departmanları, büyük STK'lar)

Paket 5 (Enterprise / Teklif Alın): 100+ Kişi (Özel fiyatlandırma, özel turnuva ve markalama seçenekleri)

Not: Bir kurum paketi yükselttiğinde (upgrade) aradaki fark oranlı olarak hesaplanmalıdır. Ödemesi geciken klanların yeni oyun başlatma yetkisi askıya alınır, ancak geçmiş skorları korunur.

4. Platform Akışı ve Turnuva Mekanizması

Platformda iki farklı oyun modu bulunur:

A. Oluşum İçi Serbest Mod

Klan admini, kütüphaneden istediği oyunları seçer ve aktif hale getirir.

Ekip üyeleri belirlenen zaman aralığında bu oyunları oynayarak kurum içi liderlik tablosunda yarışır.

B. Amfi Games Resmi Turnuvaları (Kurumlar Arası)

Amfi Games'in organize ettiği büyük etkinliklerdir. Adil rekabet için 3 aşamalı bir takvim uygulanır:

Kayıt ve Hazırlık (1 Haftalık Egzersiz Süresi):

Turnuvaya katılan kurumlara oyunlara alışmaları için 1 hafta (7 gün) boyunca sınırsız Egzersiz/Pratik Modu açılır.

Kritik Kural: Egzersiz modunda alınan puanlar genel liderlik tablosuna veya turnuva skoruna etki etmez. Sadece oyuncunun kendi gelişimini görmesini sağlar.

Resmi Yarışma Haftası:

Belirlenen tarih/saat aralığında rekabet başlar.

Her oyuncunun belirlenen sayıda (örneğin günde 3 hak veya turnuva boyunca 5 hak) resmi deneme hakkı olur.

Final ve Ödül Töreni:

Liderlik tabloları kilitlenir, kazanan bireyler ve kurumlar açıklanır.

5. Adil Puanlama ve Liderlik Tablosu Algoritması

Platformda hem 10 kişilik bir ekibin hem de 100 kişilik bir şirketin yarışabilmesi için sadece "toplam puan" almak adaletsiz olur. Bu nedenle Bireysel Puan ve Kurumsal Ortalama Puan olmak üzere iki katmanlı bir sistem kullanılmalıdır.

5.1. Bireysel Oyun Puanı (Normalize Edilmiş Skor)

Farklı refleks ve yetenek oyunlarının skor aralıkları farklı olacağı için (örneğin bir oyunda 50 puan, diğerinde 10.000 puan) tüm oyunlar $0$ ile $1000$ arasına normalize edilmelidir:

$$
P_{\text{bireysel}} = \text{round}\left( \left( \frac{S_{\text{oyuncu}} - S_{\text{min}}}{S_{\text{max}} - S_{\text{min}}} \right) \times 1000 \right)
$$

$S_{\text{oyuncu}}$: Oyuncunun o oyunda elde ettiği ham skor.

$S_{\text{min}}$ ve $S_{\text{max}}$: Oyunun belirlenen referans en düşük ve en yüksek skor eşikleri.

5.2. Kurumsal (Klan) Puanı (Katılım ve Başarı Dengesi)

Kurumlar arası yarışmada sadece en iyi 1 kişinin puanı veya sadece tüm çalışanların toplamı değil, hem başarıyı hem de ekip içi katılımı ödüllendiren bir formül kullanılmalıdır:

$$
P_{\text{kurum}} = \left( \frac{\sum_{i=1}^{k} P_i}{k} \right) \times \left( 0.7 + 0.3 \times \frac{k}{N} \right)
$$

$P_i$: Oyunu oynayan $i$-inci oyuncunun en yüksek bireysel puanı.

$k$: Kurumda o oyuna aktif katılım sağlayan oyuncu sayısı.

$N$: Kurumun paketteki toplam üye sayısı.

Bu formül neden idealdir?

100 kişilik bir şirketten sadece 5 kişi oynayıp yüksek puan alırsa katılım çarpanı ($\frac{k}{N}$) düşük kalır.

10 kişilik bir ekipte 10 kişi de oynarsa tam katılım bonusunu ($0.7 + 0.3 = 1.0$) alır. Böylece küçük ve büyük kurumlar adil bir şekilde yarışır.

5.3. Liderlik Tablosu Türleri

Kurum İçi Liderlik Tablosu: Aynı klanın üyeleri kendi aralarında sıralanır (Haftalık / Aylık / Tüm Zamanlar).

Bireysel Genel Sıralama: Tüm platformdaki oyuncuların en iyi dereceleri.

Kurumlar Arası (B2B) Lig Tablosu: $P_{\text{kurum}}$ formülüne göre sıralanan şirketler, oteller ve STK'lar.

6. Oyun Tasarımı ve Kapsayıcılık Kriterleri ("7'den 70'e")

Geliştirilecek her oyun aşağıdaki standartlara uymalıdır:

Tek El / Basit Kontrol: Mobilde dokunma/kaydırma, webde fare/boşluk tuşu gibi en temel kontrollerle oynanabilmeli.

Kısa Oturum Süresi: Bir oyun turu ortalama 60 - 120 saniye sürmeli (molalarda ve etkinliklerde hızlıca oynanabilir olmalı).

Görsel Netlik: Yüksek kontrastlı, renk körü dostu ve okunaklı arayüzler kullanılmalı.

Örnek Oyun Konseptleri:

Refleks: Değişen renklere/şekillere doğru anda basma (Renk Yakalama / Zamanlama Barı).

Hafıza ve Dikkat: Kısa süreli gösterilen desenleri veya nesneleri eşleştirme.

El-Göz Koordinasyonu: Ekrandaki hedefleri süre bitmeden doğru sırayla takip etme/vurma.

7. Teknik Mimari Önerisi (AI Geliştirme Rehberi)

Bu projeyi web ve mobilde hızlıca ayağa kaldırmak için AI araçlarıyla çalışırken aşağıdaki teknoloji yığını (Tech Stack) referans alınabilir:

Frontend (Web & Mobil): React / Next.js (Web) ve React Native veya Flutter (Mobil). Oyun motoru olarak 2D hafif web oyunları için Phaser.js veya HTML5 Canvas (WebView ile mobilde kolay entegrasyon).

Backend & API: Node.js (NestJS) veya Go / Python (FastAPI). Gerçek zamanlı skor ve liderlik tablosu güncellemeleri için WebSocket (Socket.io).

Veritabanı:

Ana veriler (Kullanıcılar, Klanlar, Abonelikler): PostgreSQL

Yüksek hızlı Liderlik Tabloları (Sorted Sets): Redis

Ödeme Altyapısı: Abonelik yönetimi için Stripe (Global) veya İyzico / PayTR (Türkiye).

8. İlk Aşama (MVP) Yol Haritası

AI destekli geliştirme yaparken projeyi şu sırayla (Adım Adım) parçalayarak geliştirmek önerilir:

[ ] Veritabanı Şeması: Users, Organizations, Subscriptions, Games, GameSessions, Tournaments tablolarının oluşturulması.

[ ] Kimlik Doğrulama & Yetkilendirme: Admin ve Oyuncu rollerinin JWT ile kurgulanması, davet linki ile klana katılma.

[ ] Abonelik Sistemi: 1-10, 11-30 vb. paket limitlerinin backend tarafında kontrol edilmesi.

[ ] İlk 2 Refleks Oyunu: Ortak bir postMessage veya REST API köprüsüyle skorları güvenli şekilde backend'e ileten 2 adet mini oyun.

[ ] Puanlama Servisi & Redis Liderlik Tablosu: Normalize edilmiş skor ve kurumsal ortalama hesaplama servislerinin yazılması.

[ ] 1 Haftalık Egzersiz Modu: Turnuva tarihine göre isPracticeMode bayrağının yönetilmesi.

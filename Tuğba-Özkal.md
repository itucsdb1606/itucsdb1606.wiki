# **ARA AŞAMA 1**


Kişiler kısmı siteye üye olan isimlerin gösterileceği yerdir. Listede bulunan üyelerin özet bilgileri gösterilecek olup oradan profil erişimleri sağlanacaktır. Kişisel bilgileri, ilgi alanları, deneyimleri, başarıları, hobileri gibi içerikleri barındıracak olan sayfaya bağlantı sağlanacaktır. Kişiler buradan arkadaş ekleyebilirler ya da şirket sahipleri uygun profildeki kişilerle iletişime geçebilir. İlgili sayfanın ekran görüntüsü:

![kişiler sayfası](http://i.hizliresim.com/nE3GpB.png)

Profil resmi eklemeyenler için default resim hazırlanmıştır.

Fotoğraf eklemeyenler için Gimp'te çizilen resim:
![default](http://i.hizliresim.com/X9vNBR.png)

Kişiler sayfasında kişi listesi html'in temel tablo özellikleri kullanılarak hazırlanmıştır. Tablo elemanlari henüz database bağlantısı olmadığı için manuel olarak girilmiştir.

Sayfanın ana düzeni kisiler.css isimli dosyada belirlenmiştir. Tablo elemanları örnek olması amaçlı konulmuştur, proje ilerledikçe detaylı ve anlamlı bağlantılar oluşturulacaktır.


# **ARA AŞAMA 3**

CREATE TABLE komutu kullanılarak kişiler tablosu oluşturuldu. Kişiler tablosunun nitelikleri:
* adı-soyadı
* yaşı
* yaşadığı yer
* nerede çalıştığı
* okuduğu üniversite

Tabloya INSERT INTO ile 3 çoklu eklendi. Bunlar:
* _INSERT INTO KISILER (ISIM, RESIM, MEKAN, YAS, UNIVERSITE, WORK) VALUES ('Tugba Ozkal', 'profil1.jpg' ,'Afyonkarahisar', 22, 1, 1);_
* _INSERT INTO KISILER (ISIM, MEKAN, YAS, UNIVERSITE, WORK) VALUES ('Cagri Gokce', 'Ankara', 22, 2, 2);_
* _INSERT INTO KISILER (ISIM, RESIM, MEKAN, YAS, UNIVERSITE, WORK) VALUES ('Furkan Evirgen', 'profil2.jpg','Istanbul', 26, 2, 1); INSERT INTO KISILER (ISIM, RESIM, MEKAN, YAS, UNIVERSITE, WORK) VALUES ('Kemal Hazım Ekenel', 'ekenel.png','Istanbul', 38, 2, 1);_
* _INSERT INTO KISILER (ISIM, RESIM, MEKAN, YAS, UNIVERSITE, WORK) VALUES ('Jeo Kaeser', 'kaeser.jpg','Almanya', 59, 2, 1);_

Örnek kişi çoklusu:

![kisi](http://i.hizliresim.com/vXEVQR.png)

# **ARA AŞAMA 4**

Add, delete, update ve search fonksiyonları eklendi.

Kişiler sayfası görünümü:
![kisiler sayfasi](http://i.hizliresim.com/jX5r0j.png)

Arama sonucu:

![arama sonucu](http://i.hizliresim.com/g25pzQ.png)

Kişi güncelleme sayfası:

![guncelleme](http://i.hizliresim.com/NlqNVN.png)


# **ARA AŞAMA 5**

Bu aşamada dış anahtar özelliği kullanılarak şirketler ve üniversiteler sayfalarıyla bağlantı sağlandı. Bu özelliğe göre yeni kişi ekleme, kişi güncelleme, kişi silme ve kişi arama özellikleri modifiye edilerek yeniden çalışır vaziyete getirildi. Dış anahtarla diğer tablolardan çekilen bilgiler seçenek özelliği kullanılarak ilgili satırda bağlantı sağlanılan tablonun tüm içeriğinin görüntülenmesi sağlandı. 

Kişiler sayfası genel görünüm:

![Kişiler Sayfası Genel Görünüm](http://i.hizliresim.com/GPvlZy.png)


Yeni kişi ekleme sayfası Üniversiteler seçeneği:

![Yeni Kişi Ekleme Sayfası Üniversiteler Seçeneği](http://i.hizliresim.com/l3kVNk.png)


Yeni kişi ekleme şirketler seçeneği:

![Yeni Kişi Ekleme Sayfası Şirketler Seçeneği](http://i.hizliresim.com/m4GnNV.png)


Kişi güncelleme sayfası:

![Kişi Güncelleme Sayfası](http://i.hizliresim.com/jX4opJ.png)


Kişi arama sonucu:

![Kişi Arama Sonucu](http://i.hizliresim.com/Pn5gzN.png)

Bağlantılar sağlanırken ON UPDATE CASCADE ve ON DELETE CASCADE komutlarıyla ilgili tablodaki değişikliklerin kişiler tablosuna da yansıması sağlandı.
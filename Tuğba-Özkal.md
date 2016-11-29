# **ARA AŞAMA 1**


Kişiler kısmı siteye üye olan isimlerin gösterileceği yerdir. Listede bulunan üyelerin özet bilgileri gösterilecek olup oradan profil erişimleri sağlanacaktır. Kişisel bilgileri, ilgi alanları, deneyimleri, başarıları, hobileri gibi içerikleri barındıracak olan sayfaya bağlantı sağlanacaktır. Kişiler buradan arkadaş ekleyebilirler ya da şirket sahipleri uygun profildeki kişilerle iletişime geçebilir. İlgili sayfanın ekran görüntüsü:

![kişiler sayfası](http://i.hizliresim.com/nE3GpB.png)

Profil resmi eklemeyenler için default resim hazırlanmıştır.

Kişiler sayfasında kişi listesi html'in temel tablo özellikleri kullanılarak hazırlanmıştır. Tablo elemanlari henüz database bağlantısı olmadığı için manuel olarak girilmiştir.

Sayfanın ana düzeni kisiler.css isimli dosyada belirlenmiştir. Tablo elemanları örnek olması amaçlı konulmuştur, proje ilerledikçe detaylı ve anlamlı bağlantılar oluşturulacaktır.

# **ARA AŞAMA 4**

Add, delete, update ve search fonksiyonları eklendi.

update fonksiyonu;

### def update_sirketler(cursor, id, sirket):
###             query="""
###             UPDATE SIRKET
###             SET NAME=INITCAP(%s),
###             DATE=%s,
###             LOCATION=INITCAP(%s),
###             CEO_ID=%s,
###             WORK_AREA=%s,
###             PHOTO=%s
###             WHERE ID=%s
###             """
###             cursor.execute(query,(sirket.name, sirket.date, sirket.location, sirket.ceo_id, sirket.work_area, sirket.photo, id))




# **ARA AŞAMA 5**

Bu aşamada dış anahtar özelliği kullanılarak şirketler ve üniversiteler sayfalarıyla bağlantı sağlandı. Bu özelliğe göre yeni kişi ekleme, kişi güncelleme, kişi silme ve kişi arama özellikleri modifiye edilerek yeniden çalışır vaziyete getirildi. Dış anahtarla diğer tablolardan çekilen bilgiler seçenek özelliği kullanılarak ilgili satırda bağlantı sağlanılan tablonun tüm içeriğinin görüntülenmesi sağlandı. 

![Kişiler Sayfası Genel Görünüm](http://i.hizliresim.com/GPvlZy.png)

![Yeni Kişi Ekleme Sayfası Üniversiteler Seçeneği](http://i.hizliresim.com/l3kVNk.png)

![Yeni Kişi Ekleme Sayfası Şirketler Seçeneği](http://i.hizliresim.com/m4GnNV.png)

![Kişi Güncelleme Sayfası](http://i.hizliresim.com/jX4opJ.png)

![Kişi Arama Sonucu](http://i.hizliresim.com/Pn5gzN.png)

Bağlantılar sağlanırken ON UPDATE CASCADE ve ON DELETE CASCADE komutlarıyla ilgili tablodaki değişikliklerin kişiler tablosuna da yansıması sağlandı.
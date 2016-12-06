# Ara Aşama 2
Projenin ilk aşamasında grup üyeleri arasında varlık dağılımı yapıldı. Öneriler, Makaleler ve İş ilanları varlıklarını gerçekleme görevini ben aldım. Ara aşama 2 de bu varlıklar arasından iş ilanlarını seçtim. İş ilanları sayfasında işe alınacak elemanın pozisyon bilgisi, şirket adı, şirket lokasyonu, başvuru sayısı ve ilan tarihine yer verdim. 
İş ilanları sayfasının  ekran görüntüsü:
![is ilanlari](https://s16.postimg.org/saa028yet/isilanlari.png)
## Ara Aşama 3
İşilanları varlığı için "CREATE TABLE" ve "INSERT INTO" komutları eklendi. İş ilanları varlığı için veritabanı oluşturuldu. Vagrant kurulumu sağlanamadığı için Postgresql kuruldu. Local olarak Postgresql ve pgAdmin III programları kullanıldı.
### **isilanlari.py**
İlk olarak Isilanlari adında bir class oluşturuldu.  Pozisyon, sirket adı, lokasyon bilgisi, basvuru sayısı ve ilan tarihi bu class altında tutuluyor. İşilanları varlığı için "CREATE TABLE" komutuyla 'init_isilanlari_db' fonksiyonu altında tablo oluşturuldu. “INSERT INTO” komutuyla 'insert_isilanlari' fonksiyonu oluşturulan bu tabloya örnek değerlerin atanmasını sağladı. Bu fonksiyonların çalıştırılmasından sonra verileriyle birlikte oluşan tablo, pgAdmin III ile gözlemlendi.
### **server.py**
İşilanları web adresi için veritabanını oluşturan "/isilanlari/initdb" web adresiyle bağlantı oluşturuldu. " /isilanlari" adresi için SELECT query ile bu tablodan okunan değerler isilanlari.html dosyasına gönderildi. Gerekli host, port ve dbname bilgileri sağlandı. 
### **isilanlari.html**
İşilanları bilgileri, veritabanından dinamik olarak alınacak şekilde düzenlendi. Sayfa dizaynı değiştirildi.
![aşama3](https://s11.postimg.org/5wnbs00nn/a_ama3.png)
## Ara Aşama 4
İş ilanları varlığı için ekleme (ADD), silme (DELETE), güncelleme (UPDATE), seçme (SEARCH) işlemleri tamamlandı. 
### ADD ve SEARCH Metodları
isilanlari.html dosyası içerisindeki form ile ekleme işlemi yapıldı. Arama bölümü de isilanlari.html dosyasına eklendi.
![aşama4](https://s21.postimg.org/cey94uv1z/a_ama4.png)
Arama sonuçlarının gösterilmesi için ilan_ara.html dosyası oluşturuldu. Örnek bir ilan arama sonucu: 
![sonuc](https://s18.postimg.org/ehhb179i1/sonuc.png)
### UPDATE ve DELETE Metodları
Güncelleme işleminin yapılması için ilan_guncelle isimli bir html dosyası oluşturuldu. isilanlari.html dosyasına, iş ilanları güncelleme sayfasına geçmek için 'Ilani Duzenle' isimli bir link eklendi.  İş ilanları güncelleme sayfasına güncelleme ve silme işlemleri için yeni bir form ve button eklendi.
![güncelleme](https://s11.postimg.org/sh25xv1xf/g_ncelleme.png)
## Ara Aşama 5
Bu aşamada bir dış anahtar ile iki varlığın bağlantısı sağlanıp ekleme, silme, güncelleme ve arama işlemleri gerçekleştirildi. İşilanları varlığında önceden char olarak tanımlanmış olan SIRKETNAME değişkeni integer olarak değiştirilip, şirket tablosunun ID sütununa başvuruldu. ON UPDATE CASCADE ve ON DELETE CASCADE komutlarıyla sirket tablosunun name sütununda yapılacak silme ve güncelleme işlemlerinin isilanlari tablosuna da yansıtılması sağlandı. Oluşturulan değişken:
**SIRKETNAME INTEGER NOT NULL REFERENCES SIRKET(ID) ON DELETE CASCADE ON UPDATE CASCADE**

İşilanları varlığının veritabanı tablosu aşağıda gösterilmiştir. sirketname değişkenine default değerler atanmıştır.

![table5](https://s18.postimg.org/44w3xcpuh/table5.png)

Isilanlari tablosunun dış anahtarı kullanılarak sirket tablosuna join işlemi yapıldı ve isim değerleri sirket tablosunun name sütunundan alındı. SQL sorgu yapısı:

**SELECT I.ID, S.NAME, I.POZISYON, I.LOKASYON, I.BASVURU, I.TARIH FROM ISILANLARI AS I, SIRKET AS S WHERE((I.SIRKETNAME = S.ID))**

### ADD Metodu
Yeni bir işilanı ekleme işleminde dış anahtar ile bağlantı oluşturulan sirket tablosundan alınacak şirket ismi için seçenek bölümü eklendi.
![ilanekle5](https://s18.postimg.org/57dldzci1/ilanekle5.png)
### UPDATE Metodu
Bu kısımda add metodundaki gibi seçenek bölümü kullanılarak şirket varlığından alınan farklı bir şirket ismiyle ilan güncellenebilir ve istenilen ilan silinebilir.
![güncelleme5](https://s17.postimg.org/3nj0meb67/g_ncelleme5.png)
SEARCH metodunun ekran görüntüsüne ara aşama 4 de yer verilmiştir.

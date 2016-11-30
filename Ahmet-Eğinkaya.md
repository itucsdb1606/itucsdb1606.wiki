## _**egnkya**_
##  **ARA AŞAMA 2**
Projemizin ikinci aşamasında dağıtımını daha önce yaptığımız varlıklardan kendi payıma düşen Şirketler varlığını gerçekleştirdim. Bunun gerçeklerken sirketler.html dosyasını oluşturdum ve genel site dizaynına uygun olacak şekilde bu sirketler.html dosyasnı düzenledim. Dosyalar üzerinde gerçekleştirdiğim olaylar aşağıda anlatılmıştır.

### sirketler.html
Projemizde kullanacağımız şirketler bölümünü bu kısımda oluşturdum.İçeriği dinamik olacak şekilde yazdım.Her şirket için şirket adı, şirket logosu, çalışma alanı, şirketin lokasyonu ve şirketin kuruluş yılını içeren bölgelerini oluşturdum. 
![ekran resmi](http://i.hizliresim.com/A3dz5Q.png)

Html yapısını oluştururken home.html dosyasındaki template yapılarını kullandım. Dosya içerisinde {% block .. %} yapılarından faydalandım. Template'in içeriği manuel olarak dolduruldu ancak daha sonra veritabanımızı oluşturduğumuzda bu bilgiler veritabanından dinamik olarak alınacaktır.

### home.html
Ana sayfa da Populer Şirketler adı altında önemli bir kaç şirketin genel bilgilerinin tutulacağı kısım eklendi. Şu an için rastgele doldurulmuş olan kısım daha sonra düzenlenecektir.
![ekran2](http://i.hizliresim.com/J3yDPB.png)

##  **ARA AŞAMA 3**
Vagrant ve virtualbox kurulumunu yapıldı. Proje içerisindeki SQL hazırlama komutunu proje takımım ile birlikte ekledim. Bluemix ile veritabanı bağlantısı da bu aşamada yapıldı. Dosyalar üzerinde yapılan değişiklikler maddeler halinde açıklanmıştır.

### server.py
Veritabanı bağlantısını bu dosya içerisinde proje grubu ile birlikte düzenlendi. Benim bölümüm olan Şirketler web adresi için veritabanını oluşturan "/sirketler/initdb" web adresi için bağlantısı oluşturuldu.  Sonrasında "/sirketler" adresi için SELECT query'si ile bu tablodan okunan değerleri html dosyasına gönderildi.

### sirketler.py
Bu dosya içerisinde sirket tablosunu oluşturan ve tabloyu örnek veriler ile dolduran fonksiyonlar hazırlandı. Sonra get_sirket_page fonksiyonu ana fonksiyon gibi çalışıp başlangıç bağlantılarını yaptıktan sonra  "CREATE TABLE" query'si ile init_sirket_db ve "INSERT" query'si ile insert_sirket fonksiyonlarını çağırarak tablo oluşturulmasını ve içlerinin doldurulması sağlandı.

### sirketler.html
Burada daha onca elle eklenmiş olan sirket bilgilerini, artık databaseden alacak şekilde düzenlendi. Genel gösterim şekli ve tablo dizaynları korundu.

##  **ARA AŞAMA 4**
Add, Delete, Update ve Search metodlari eklendi.

### Ekleme
Ekleme işlemi için sayfanın altına ekleme bölümü eklendi. 
![ekle](http://i.hizliresim.com/Nlq6GP.png)

### Güncelleme
Güncelleme işlemi için Şirketi Düzenle butonuna basılarak güncelleme sayfasına yönlendirilir. Bu sayfada bilgiler otomatik olarak gelmektedir. Değişiklik yapılan kısım güncellenir.

![düzenle ](http://i.hizliresim.com/X9v73R.png)

Güncelleme Sayfası ekran görüntüsü şekildeki gibidir.
![güncel](http://i.hizliresim.com/GPYQ46.png)
### Silme
Silme işlemi şirket bilgilerini düzenle sekmesi altında şirketi sil butouna basılarak yapılır.
![güncel](http://i.hizliresim.com/GPYQ46.png)
### Arama
Arama işlemi için sitenin altına arama bölümü eklendi. Aranan şirket bu bölüme yazılarak aranır. 
![ara](http://i.hizliresim.com/1VYO2A.png)

Örnek bir arama sonucu şu şekildedir.  

![sonuc](http://i.hizliresim.com/1Vym7D.png)

##  **ARA AŞAMA 5**
Bu aşamada iki varlığın bir dış anahtar ile bağlantısı sağlandı ve bu bağlantıyla birlikte ekleme, silme, güncelleme ve arama fonksiyonlarında gerekli değişiklikler yapıldı.**"SELECT S.ID,S.NAME,S.DATE,S.LOCATION,K.ISIM, S.WORK_AREA,S.PHOTO FROM KISILER AS K RIGHT JOIN SIRKET AS S ON S.CEO_ID = K.ID"** kodu kullanılarak Şirket tablosuna Kişiler tablosunun katılması işlemi gerçeklendi. Düzenlenen tablonun database görüntüsü şu şekildedir:
![database](http://i.hizliresim.com/2n2znd.png)

Yeni oluşturulan değişken **"CEO_ID INTEGER NOT NULL REFERENCES KISILER(ID) ON DELETE CASCADE ON UPDATE CASCADE DEFAULT 1"**şeklinde tanımlanmıştır.
### Ekleme
Yeni bir şirket eklemek istenildiğinde dış anahtar bağıntısı ile bağlantı oluşturulan kişiler tablosundan şirketin ceo'sunun seçilebileceği bir sekme eklendi. 
![Şirket ekleme](http://i.hizliresim.com/41Lo4J.png)
### Güncelleme
Var olan bir şirket bilgileri güncellenmek istenildiğinde şirket bilgilerinin altında bulunan "Şirketi Düzenle" butonuno basılarak şirket güncelleme sayfasına yönlendirilir. Resimdeki sayfada değiştirilmek istenilen bilgiler girildikten sonra "Şirketi Güncelle" butonuna basılarak yeni bilgiler girilmiş olur.
![Şirket güncelleme](http://i.hizliresim.com/BvZQVj.png)
### Silme
Silme işlemi de yukarıdaki resimde görüldüğü üzere, "Şirketi Düzenle" butonuna basıp güncelleme sayfasına aktarıldıktan sonra Şirketi Sil butonuna basılarak şirket silinebilir.
### Arama
Arama işlemi sitenin altında bulunan arama bölümünden yapılır. 
![ara](http://i.hizliresim.com/1VYO2A.png)
Örnek bir arama sonucu aşağıdaki gibidir.

![Sonuc](http://i.hizliresim.com/adorjz.png)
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
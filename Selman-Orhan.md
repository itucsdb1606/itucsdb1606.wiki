# Selman Orhan (_orhanse_)
## **Ara Aşama 2**

ConnectLife projesinin ilk aşamasında proje grubumuzla varlık dağılımı yaptık ve Üniversiteler, projeler ve ilgi alanları varlıklarını gerçekleme görevini ben üstlendim. Ara aşama 2 bölümünde her grup üyesinden bir varlık olacak şekilde bir html sayfasının dizayn edilmesi istenmişti. Ben de kendi varlıklarımdan **Üniversiteler** varlığı için bir sayfa düzenledim. oluşturduğum sayfa üzerinde genel olarak aşağıda ki düzenlemeleri yaptım.


### Universiteler.html
Sayfamızda kullandığımız üniversiteler için bir sayfa oluşturdum. Genel kararlaştırdığımız home.html ile uyumlu ve ileride yapacağımız sistemlerle uyumlu olsun diye genel başlık ve bölümleri dinamik hazırladım. Bunun için de Bootstrap Grid yapılarını kullandım. Her sutuna bir üniversite gelecek şekilde birden fazla sütün hazırladım. Her sütunda üniversite adı, kuruluş yılı ve bulunduğu lokasyon ve üniversite logosu gibi bilgiler bulunuyor. Üniversite hakkında daha fazla bilgi edinmek için de bir **Daha Fazla** butonu yer alıyor.

![ekran resmi](http://i.hizliresim.com/jBG6BG.png)

Universiteler.html dosyasını hazırlarken home sayfasınında hazırlanmış template ve ve home.css dosyasının style değerlerini kullandım. Bu .css dosyasına erişmek için de kendi html sayfamın içeriğine {% block .. %} gibi yapılar ekledim. templatimin içeriğini manuel olarak doldurdum daha sonra veritabanımızı oluşturduğumuzda bu bilgiler veritabanından dinamik olarak alınacaktır.

### home.html 
Ana sayfa da üniversiteler hakkındaki son haberlerin gösterildiği bir bölüm ekledim. Yalnız bu bölüm girdisi daha veri tabanımız olmadığından çöp bilgiyle doldurdum. İleride bu bölüme veritabanından dinamik olarak veri aktarılacak. Anasayfada her önemli varlık hakkında bir bölüm oluşturmaya çalıştık, böylelikle önemli varlık hakkında anasayfamızda bilgiler vermeyi hedefliyoruz. Anasayfanın düzenlemesinde proje grubuma yardımcı oldum.

![anasayfa resmi](http://i.hizliresim.com/2jVaaq.png)

### universiteler.css

universiteler.html dosyasının css stilleri için bu dosyayı oluşturdum ama Kullandığım stiller Anasayfa ile uyumlu olduğu için stil verilerini **home.css** dosyasından alıyorum. İleride proje geliştirdikçe bu dosyayı kullanmayı amaçlıyorum.

## **Ara Aşama 3**

Bu aşamada varlıklarım için **CREATE TABLE** ve **INSERT INTO** metodlarını ekledim. Bunun için varlıklarım olan üniversiteler için database oluşturdum. Local olarak vagrant database ve virtual box programlarını kullandım. Ayrıca Bluemix üzerinde de ElephantSQL eklentisini kurarak Database'imizi çalıştırdık. Kendi üniversiteler varlığım için yeni bir python sayfası oluşturdum ve html sayfasında bilgilerin databaseden okunması için bazı düzenlemeler yaptım.

##University.py

Burada öncelikle University isimli bir class oluşturdum. Bu class, University tablosundaki üniversite adı, kuruluş tarihi, lokasyon bilgisi, kısa bilgi ve fotoğraf gibi verileri tutuyor. _init_universities_db_ fonksiyonu University varlığım için, **CREATE TABLE** metodunu kullanarak tablo oluşturuyor. _insert_university_ fonksiyonu ise **INSERT INTO** metodunu kullanarak yaratılan bu tabloyu verilen başlangıç değerlerinin atamasını yapıyor. Son olarak _get_university_page_ fonksiyonu ana fonksiyon gibi çalışıp başlangıç bağlantılarını yaptıktan sonra _init_universities_db_ ve _insert_university_ fonksiyonlarını çağırarak tablo oluşturulmasını ve içlerinin doldurulmasını sağlıyor.

##Server.py

Bu sayfaya **ElephantSQL** ile ilgili kodlar eklendi. Gereklikli host ve port bilgileri sağlandı. Yerel database portumuz 5432 olduğu için bağlantılar bu porta göre ayarlandı. Data sonra kendi varlığım olan universiler altında _get_niversity_page_ fonksiyonu çağrıldı.

##universiteler.html

Burada daha onca elle eklenmiş olan üniversiteler bilgilerini, artık databaseden alacak şekilde düzenlendi. Genel gösterim şekli ve tablo dizaynları korundu.

## **Ara Aşama 4**
Add, Delete, Update ve Search metodlari eklendi.

**ADD Metodu**
![ADD metodu](http://i.hizliresim.com/PQLmAQ.png)

**SEARCH Metodu**
![SEARCH metodu](http://i.hizliresim.com/40BXQQ.png)

**UPDATE ve DELETE Metodu**
![UPDATE ve DELETE metodlari](http://i.hizliresim.com/B8p3g9.png)

## **Ara Aşama 5**
Bu aşamada iki varlık arasında dış anahtar kullanılarak ekleme-silme-güncelleme ve seçme işlemleri yapıldı ve arayüzler ilgili seçeneğe göre düzeltildi.
RECTOR_ID INTEGER NOT NULL REFERENCES KISILER(ID) ON DELETE CASCADE ON UPDATE CASCADE
kodu kullanılarak oluşturalan bu değişken

K.ISIM FROM KISILER AS K RIGHT JOIN UNIVERSITY AS U ON U.RECTOR_ID = K.ID
kullanılarak sağdan bağlanma yöntemiyle kişiler taplosunun ID değişkenine bağlanıyor. Ekleme, silme, güncelleme gibi işlemler de kişiler tablosundan belirlenen çoklunun isim değişkenini alıyor.
![UNIVERSITY TAPLOSU](http://i.hizliresim.com/5L8lJl.png)

**ADD Metodu**
![ADD METODU](http://i.hizliresim.com/1VYWg1.png)

Bu kısımda Universite taplosuna rector_id dış anahtarı eklendi. Bu dış anahtarla kişiler tablosuna right join yapıldı. Böylelikle kişiler tablosundan Üniversite tablosu için rektor değişkeni alındı.

**SEARCH Metodu**
![SEARCH METODU](http://i.hizliresim.com/1VYWaA.png)
 
Bu kısımda universite ismine göre arama yapılıyor. Çıkan sonuçta rektör kişinin rektör id'si olarak sonuç bulunuyor.

**UPDATE Metodu**

![Update Metodu](http://i.hizliresim.com/B8p3g9.png)

Bu kısımda add kısmına benzer olarak university_id kullanılarak var olan bir üniversite çoklusu güncelleniyor. Rektör verisi alınırken dış anahtar başvurusu yapılıyor.
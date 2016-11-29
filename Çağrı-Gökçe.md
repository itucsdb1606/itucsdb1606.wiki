# Çağrı Gökçe(150120004)

***

## Ara Aşama 2
_ConnectLife_ projesinin ilk aşamasında proje grubumuzla varlık dağılımı yaptık ve Gruplar, Yetenekler ve Paylaşımlar varlıklarını gerçekleme görevini ben üstlendim. Ara aşama 2 bölümünde projemiz için gruptaki her üyeden bir adet web sayfasının dizaynı gerçeklenmesi istendi. Bu aşamada _Gruplar_ adlı yeni bir sayfa oluşturdum ve içeriğini düzenledim. Dosyalar üzerinde yaptığım düzenlemeler başlıklar halinde listelenmiştir.  
 
**gruplar.html** - Proje yapımızda kullanacağımız grupları içeren sayfayı oluşturdum. _Bootstrap Grid_ yapıları aracılığı ile bir satıra 4 farklı sütun gelecek bir şekilde grup yerleşimlerini yaptım. Gerçekleme aşamasında içeriğini dinamik bir şekilde doldurmak amacıyla belli bir şablon oluşturdum. Her grup için Başlık, Açıklama ve Grup Resmi bölgelerini oluşturdum. Ayrıca kullanıcıların gruplara katılması amacıyla buton elemanı ekledim.

![connect life gruplar](https://s18.postimg.org/4stk54mx5/gruplar.jpg)

Html yapısını oluştururken home.html dosyasında hazırlanmış _Jinja 2_ template yapılarını kullandım. Dosya içerisinde sayfa başlığı, sayfa içeriği ve .css dosyasının eklenmesi için hazırlanmış _{% block .. %}_ yapılarından faydalandım. Grup varlığı için oluşturduğum template yapı aşağıdaki gibidir. Varlıklar gerçeklendiğinde bu yapı dinamik olarak veritabanından veri alınarak doldurulacaktır. 

    
     
     <!-- Grup Başlığı -->

     <h2>Yazılım & Teknoloji </h2>

     <!-- Grup Açıklaması -->

     <p>Yazılım mühendisleri ve teknolojiyi takip edenler için oluşturulmuş bir topluluk. Sen de bize katıl!</p>

     <!-- Grup Resmi -->

     <img style= "width:300px;heigth=300px"src = "static/images/software.jpg" class="img-responsive">

     <!-- Gruba Katıl Butonu -->

     <button type="button" class="btn btn-success">Katıl!</button>

**home.html** - Ana sayfa içerisinde sidebar kısmına gruplarla ilgili bir bölüm ekledim. Bu bölüm sayesinde Grup tablosundan popüler içeriklerin çekilip kullanıcıya hızlıca sunulma imkanı oluştu. Sidebar kısmı yeterince büyük olmadığında burada grup açıklaması ve resmi değerleri için yer olmadı. Yalnızca grup isimlerini bu bölüme ekledim. Varlıkların veritabanı yapısını gerçeklediğimizde bu bölümde grup linklerinin de olacağı şeklinde planladım. Sidebar bölümü dışında anasayfa template düzenlemesinde proje grubuma yardımcı oldum.

![Gruplar sidebar](https://s4.postimg.org/65bqkkx9p/side_Grup.jpg)

**gruplar.css** - Gruplar.html template dosyasının _css_ stillerini bu bölümde yazmak üzere bu dosyayı oluşturdum. Ancak sayfa içinde yaptığım stil düzenlemeleri ana tema ile uyumlu olduğundan ve inline _<style>_ tagları ile ufak değişiklikleri yapmayı tercih ettiğimden dolayı bu dosyanın kullanımına gerek kalmadı. İleride yapılabilecek değişiklikler için grup reposunda saklanmaya devam ediyor.


## Ara Aşama 3
Bu aşamada öncelikle gerekli kurulumları yaptım. Vagrant ve virtualbox kurulumunu yaptıktan sonra vagrant ile ilgili bağlantı hatası aldım. Postgresql'i kurmayı denedim ve localhost'u bu şekilde çalıştırabildim. Ardından pgAdmin 3 programını kurarak veritabanı üzerinde yapılan değişiklikleri gözlemledim. Proje içerisindeki SQL hazırlama komutunu proje takımım ile birlikte ekledim. Bluemix ile veritabanı bağlantısı da bu aşamada yapıldı. Dosyalar üzerinde yapılan değişiklikler maddeler halinde açıklanmıştır.

**server.py** - Veritabanı bağlantısını bu dosya içerisinde proje grubu ile birlikte düzenledik. Benim bölümüm olan Gruplar web adresi için veritabanını oluşturan "/gruplar/initdb" web adresi için bağlantıyı oluşturdum. Bu bağlantı içerisinde veritabanında gruplar tablosunu oluşturan ve bu tabloya örnek değer atayan fonksiyonu ekledim. Sonrasında "/gruplar" adresi için SELECT query'si ile bu tablodan okunan değerleri html dosyasına gönderdim.

**gruplar.py** - Bu dosya içerisinde gruplar tablosunu oluşturan ve tabloyu örnek veriler ile dolduran fonksiyonları hazırladım. "CREATE TABLE" query'si ile Gruplar tablosunu oluşturdum ve "INSERT" query'si ile bu tabloya örnek değerleri ekledim. Bu bölümdeki fonksiyonlar çalıştırıldığında oluşan tabloyu PgAdmin3 ile gözlemledim.

![gruplar](https://s12.postimg.org/fg0ez9fal/gruplar.jpg)

**gruplar.html** - Bu dosya içerisinde Gruplar tablosundan alınan bilgileri dinamik olarak listeledim. Bunu yapmak için Jinja2 fonksiyonlarından {% for ... in Gruplar %} yapısını kullandım. Bu aşama sonunda "/gruplar" adresinde dinamik olarak listelenmiş grup bilgileri ve resimleri oluştu. 

## Ara Aşama 4

Bu bölümde gerçeklediğim varlık olan Gruplar için istenen ekleme(INSERT), silme(DELETE), güncelleme(UPDATE) ve seçme(SELECT ve SEARCH) işlemlerini uyguladım. Bunun için öncelikle veritabanı query komutları içeren fonksiyonlar hazırladım ve @app.route yönlendirmelerimin altında bu fonksiyonları çağırdım. Gruplar sayfasında Ekle ve Ara fonksiyonları, Güncelleme sayfasında Silme ve Güncelleme işlemleri yapıldı. Bu aşamada yapılan işlemler maddeler halinde yazılmıştır.

**Ekleme(INSERT)** - Ekleme işlemi /gruplar.html sayfası içerisindeki form ile yapılmaktadır.Bunun için öncelikle gruplar.py dosyasında "INSERT" querysi içeren add_gruplar fonksiyonu oluşturdum ve bunu server.py'daki /gruplar route'u içinde çağırdım. Bu route'da önceden form bulunmadığından POST metodunu ekledim. Kullanıcılardan aldığım input verilerini önce Gruplar adlı bir nesneye atarak hazırladığım fonksiyona gönderdim. Ekleme işlemi sonucunda veritabanı tablosunda yeni bir kayıt oluşturdum ve gruplar sayfasında listelendi.

 ![grup ekle](https://s22.postimg.org/kxlwaoaap/grupekle.jpg)

**Güncelleme(UPDATE)** - Güncelleme işleminin yapılması için öncelikle /gruplar/<grup_id> route'si ve grup_guncelle isimli bir html sayfası oluşturdum. Gruplar sayfasında kayıtlar listelenirken grup güncellemesini yapılacağı bir "Duzenle" isimli bir link ekledim. 

![image](https://s14.postimg.org/9gksxx0oh/duzenle.jpg)

Düzenle linkine tıklandığında grup id'si gönderilerek güncelleme sayfası açılıyor. Bu sayfada "UPDATE" querysinin olduğu fonksiyon çalıştırılarak kullanının yapıldığı düzenlemeler veritabanı üzerine kaydediliyor.

![guncelleme](https://s14.postimg.org/d4ol231g1/guncelle.jpg)

**Silme(DELETE)** - Grup güncelleme sayfasına yeni bir form ve button ekledim ve route bölümünde farklı bir post metodu çağırıldığında silme işlemi yapılmasını sağladım. Grup güncelleme sayfasında bulunan Sil butonuna basıldığında düzenlenmekte olan grup siliniyor. Silme ve güncelleme işlemlerini yaparken database sorgusunda grup ID'lerinden faydalandım.

**Arama(SELECT)** - Gruplar tablosunun başlık sütununda arama yapılmasını sağladım. Arama çubuğunu gruplar.html dosyasına ekledim ve /gruplar route'u içerisine yeni bir post kontrol sorgusu ekledim. "Search" olarak gönderilen post metodu sonucunda veritabanındaki grup başlıkları üzerinden arama yapılıyor.

![arama](https://s21.postimg.org/6uh6gh6t3/arama.jpg)

Arama sonuçlarının gösterilmesi için grup_ara.html dosyası oluşturdum. Bulduğum arama sonuçlarını bu sayfaya gönderdim ve listeledim. Aranan sorguyu da sayfaya göndererek "{{Sorgu}} için arama sonucu:" şeklinde kullanıcıyı bilgilendirdim.

![arama](https://s11.postimg.org/ivuxef85v/arama_sonucu.jpg)

## Ara Aşama 5

Bu aşamada iki varlığı bir dış anahtar(foreign key) ile bağladım ve INSERT(ekleme), DELETE(silme), UPDATE(güncelleme) ve SELECT(seçme) işlemlerini gerçekleştirdim. Kendi gerçeklediğim varlıklardan olan GRUPLAR varlığına site içerisindeki bir diğer varlık olan KİŞİLER tablosunu işaret eden bir dış anahtar tanımladım. Varlık içerisinde tanımladığım bağıntı aşağıdaki gibidir.

    KISILER_ID INTEGER NOT NULL REFERENCES KISILER(ID) ON DELETE CASCADE ON UPDATE CASCADE

Kisiler_Id isimli bu bağıntı, kişiler tablosunun ID kısmına referans oluşturuyor. Silme ve Güncelleme işlemleri sonucunda tabloları sistemin otomatik güncellemesi için CASCADE komutunu kullandım. Anahtarı ekledikten sonra create ve insert komutlarımı güncelledim. Bu tablonun dış anahtar eklendikten sonraki hali resimdeki gibidir.

![arama](https://s15.postimg.org/abir11jnf/baginti.jpg)

Dış anahtar bağlantısı tamamlandıktan sonra tablo için yaptığım işlemlere dış anahtarı da ayrıca ekledim. Ödevde belirtildiği gibi kullanıcıya id değeri yerine isim değeri sunulması için Gruplar tablosunun dış anahtarını kullanarak Kişiler tablosuna join işlemi yaptım ve isim değerlerini doğru sütündan aldım. Bu işlem içn kullandığım SQL Query yapısı aşağıdaki gibidir.

    SELECT G.ID,G.BASLIK,G.ZAMAN,G.ACIKLAMA,G.ICERIK,G.RESIM,K.ISIM FROM KISILER AS K RIGHT JOIN GRUPLAR AS G ON G.KISILER_ID = K.ID

Grup ekleme ve güncelleme işlemlerinde de kullanıcıya çoktan seçmeli bir yapı sunulması için Bootstrap içerisindeki Option form kontrol yapısını kullandım. Hedef tablo olan Kişiler tablosundan tüm isimler ve Id değerlerini çektim ve kullanıcının seçtiği isme göre verilen Id değerini kaynak tablodaki dış anahtar için güncellendim. Bu şekilde kullanıcıya id değerleri yerine isim değerleri yansıtıldı ve veritabanı işlemleri doğru bir şekilde tamamlandı. Bu işlem için kullandığım form yapısı ve seçim için kullanılan formun ekran görüntüsü verilmiştir.

    {%for id, isim in kisiler%}
	    <option value = "{{id}}" >{{isim}}</option>
    {%endfor%}

![option](https://s16.postimg.org/5ibssuodx/kisi.jpg)

Grupların bağlı olduğu Kişiler üzerinde yapılan bir silme işleminde o kişiye dış anahtarla bağlı grubun dış anahtarı "None" şeklinde değişiyor. Dış anahtar tanımında ON DELETE CASCADE yazıldığından, kişi silindiğinde bağlı gruptaki gerekli dış anahtar da güncelleniyor. Eğer ON DELETE RESTRICT yapısını kullansaydık Kişiler tablosundan kişi silinemezdi. Güncelleme işleminde ise Kişiler tablosunda yaptığımız isim değişiklikleri dış anahtar ile aynı satır bağıntısına denk geldiğinden JOIN querysi sonucunda GRUPLAR için de güncellenmiş oluyor. Eğer ID değerlerini güncellemek istersek ON UPDATE CASCADE yapısından dolayı kişiler tablosunda da güncelleme gerçekleşiyor. Dış anahtar hedefinde yapılan delete işlemi sonucunda oluşan "None" güncellemesinin ekran görüntüsü aşağıda verilmiştir. Update işlemi sonucunda yalnızca isim güncellendiğinden ekran görüntüsü eklenmemiştir.

![silme](https://s17.postimg.org/scn4kpysv/none.jpg)

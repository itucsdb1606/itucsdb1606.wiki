# Selman Orhan (_orhanse_)
## **Ara Aşama 2**

ConnectLife projesinin ilk aşamasında proje grubumuzla varlık dağılımı yaptık ve Üniversiteler, projeler ve ilgi alanları varlıklarını gerçekleme görevini ben üstlendim. Ara aşama 2 bölümünde her grup üyesinden bir varlık olacak şekilde bir html sayfasının dizayn edilmesi istenmişti. Ben de kendi varlıklarımdan **Üniversiteler** varlığı için bir sayfa düzenledim. oluşturduğum sayfa üzerinde genel olarak aşağıda ki düzenlemeleri yaptım.


### Universiteler.html
Sayfamızda kullandığımız üniversiteler için bir sayfa oluşturdum. Genel kararlaştırdığımız home.html ile uyumlu ve ileride yapacağımız sistemlerle uyumlu olsun diye genel başlık ve bölümleri dinamik hazırladım. Bunun için de Bootstrap Grid yapılarını kullandım. Her sutuna bir üniversite gelecek şekilde birden fazla sütün hazırladım. Her sütunda üniversite adı, kuruluş yılı ve bulunduğu lokasyon ve üniversite logosu gibi bilgiler bulunuyor. Üniversite hakkında daha fazla bilgi edinmek için de bir **Daha Fazla** butonu yer alıyor.

![ekran resmi](http://i.hizliresim.com/jBG6BG.png)

Universiteler.html dosyasını hazırlarken home sayfasınında hazırlanmış template ve ve home.css dosyasının style değerlerini kullandım. Bu .css dosyasına erişmek için de kendi html sayfamın içeriğine {% block .. %} gibi yapılar ekledim. templatimin içeriğini manuel olarak doldurdum daha sonra veritabanımızı oluşturduğumuzda bu bilgiler veritabanından dinamik olarak alınacaktır.

### home.html 
Ana sayfa da üniversiteler hakkındaki son haberlerin gösterildiği bir bölüm ekledim. Yalnız bu bölüm girdisi daha veri tabanımız olmadığından çöp bilgiyle doldurdum. İleride bu bölüme veritabanından dinamik olarak veri aktarılacak. Anasayfada her önemli varlık hakkında bir bölüm oluşturmaya çalıştık, böylelikle önemli varlık hakkında anasayfamızda bilgiler vermeyi hedefliyoruz. Anasayfanın düzenlemesinde proje grubuma yardımcı oldum.

![anasafta resmi](http://i.hizliresim.com/2jVaaq.png)

### universiteler.css

universiteler.html dosyasının css stilleri için bu dosyayı oluşturdum ama Kullandığım stiller Anasayfa ile uyumlu olduğu için stil verilerini **home.css** dosyasından alıyorum. İleride proje geliştirdikçe bu dosyayı kullanmayı amaçlıyorum.
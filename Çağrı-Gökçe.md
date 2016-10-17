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


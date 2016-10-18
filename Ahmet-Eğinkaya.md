## _**egnkya**_
##  **ARA AŞAMA 2**
Projemizin ikinci aşamasında dağıtımını daha önce yaptığımız varlıklardan kendi payıma düşen Şirketler varlığını gerçekleştirdim. Bunun gerçeklerken sirketler.html dosyasını oluşturdum ve genel site dizaynına uygun olacak şekilde bu sirketler.html dosyasnı düzenledim. Dosyalar üzerinde gerçekleştirdiğim olaylar aşağıda anlatılmıştır.

### sirketler.html
-Projemizde kullanacağımız şirketler bölümünü bu kısımda oluşturdum.İçeriği dinamik olacak şekilde yazdım.Her şirket için şirket adı, şirket logosu, çalışma alanı, şirketin lokasyonu ve şirketin kuruluş yılını içeren bölgelerini oluşturdum. 
![ekran resmi](http://i.hizliresim.com/A3dz5Q.png)

Html yapısını oluştururken home.html dosyasındaki template yapılarını kullandım. Dosya içerisinde {% block .. %} yapılarından faydalandım. Template'in içeriği manuel olarak dolduruldu ancak daha sonra veritabanımızı oluşturduğumuzda bu bilgiler veritabanından dinamik olarak alınacaktır.

### home.html
Ana sayfa da Populer Şirketler adı altında önemli bir kaç şirketin genel bilgilerinin tutulacağı kısım eklendi. Şu an için rastgele doldurulmuş olan kısım daha sonra düzenlenecektir.
![ekran2](http://i.hizliresim.com/J3yDPB.png)
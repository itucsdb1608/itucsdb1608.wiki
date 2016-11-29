## Proje Ara Aşama 5
### Foreign Key ile ekleme-silme-güncelleme-seçme işlemleri

1. **Link : [http://itucsdb1608.mybluemix.net/admin/blog](http://itucsdb1608.mybluemix.net/admin/blog)**

Yönetici panelinde bulunan Profl Bloglama kısmıyla ilgili foreign key veritabanı işlemleri yaptım. Kullanıcı yönetim panelinden Blog Ekler, ve bu eklediği blog yazısı kullanıcının profil sayfasında gözükür.
**işlemler senkronize bir şekilde gerçekleşir, LOGIN tablosu ile PROFILE tablosu arasında.**
**işlemler LOGIN tablosunda alınan user_name 'e göre yapılır.**

Eğer ki manuel olarak kullanıcı adının girildiğini düşünürsek;
kullanıcı adı LOGIN tablosunda yoksa ve biz olmayan bir kullanıcı adı ile ekleme yaparsak,
HATA verecektir, ve ekleme işlemi gerçekleşmeyecek. çünkü conflict var, senkronize olduklarından dolayı.
işlemin gerçekleşmemesi gerekir.

![](http://image.prntscr.com/image/28df445dcf3d403e956e691547234784.png)

![](http://image.prntscr.com/image/b1da59d8853242e79a0981c13fbd4473.png)


LOGIN tablosuyla ilişkili Foreign Key tanımlandı
benim tanımladığım PROFILE tablosuyla LOGIN tablosu ilişkilendirildi.
buna bağlı olarak Ekleme, silme, seçme ve güncelleme işlemleri yapılarak
yeniden düzenlendi. ON DELETE CASCADE ve ON UPDATE CASCADE komutları ile
Foreign Key için tablolar arası senkronizasyon sağlandı.
Session ve buna bağlı işlemler eklendi ve giriş yapan kullanıcı doğrudan
kendi adına işlemler yapacak. ve tüm bu veritabanı işlemlerine bağlı
olarak html sayfaları düzenlendi. Test edilip doğru çalıştığı
gözlemlendi.


Kullanıcı ilgili blog yazısına güncelle dediğin artık Blog_id girmeden direk otomatik olarak algılanıp URL kısmına yazılacak ve ilgili kayıt update edilecek. dolayısıyla, user_name foreign key olarak LOGIN tablosundan alınmıştı.

![](http://image.prntscr.com/image/7433002367ce4c30a104b90ef3d5f8ea.png)

Aynı şekilde silme işlemi içinde, kulanıcı sil butonuna bastığında ilgili kayıdın ID numarasını girmeden direk ilgili kayıt silinecektir.

_Session olayı eklendi, ve kullanıcı giriş yaptığı andan itibaren ,_

**** session['name'] = username**** olarak hafızaya alıyor. ve sadece giriş yapan kullanıcı kendi adıyla paylaşım yapabiliyor,
ve ekstaradan kullanıcı adı girmesine gerek yok.

![](http://image.prntscr.com/image/4aa6d7e0d0b3424fb834326cf4ccdefe.png)


### **uygun görsel elemanlarını da kullandım ve şöyle yaptım kendim;**
### **Kullanıcı giriş yapar, giriş yapan kişinin session ile LOGIN tablosunda user_name'i alınır. ve alınan bu user_name foreign key ile bağlı olduğu PROFILE tablosunun kayıt ekleme işleminde direk kullanıcıya kullanıcı adınızı girin demeden eklenir, profesyonel olarak.**

![](http://image.prntscr.com/image/8a5f002b5b39443891b4bc3a97fdc7bc.png)

Ve ayrıca kullanıcı **Link : [http://itucsdb1608.mybluemix.net/admin/blog](http://itucsdb1608.mybluemix.net/admin/blog)** sayfasında iken en üst sağda bulunan kullanıcı adına tıkladığında sonra Çıkış yapa tıkladığında session(name)'si boşaltılacak. ve çıkış yapmış olacak.

Ayrıntılı Yönetim paneli Profil Blog sayfası açıklama

![](http://image.prntscr.com/image/93926a6607254dd7805b023e2708819a.png)


ve son olarak eklenen Bloglar kullanıcın profil sayfasında Bloglama kısmında gözükür..

![](http://image.prntscr.com/image/aef32434d5454052a96fb9fb214d8531.png)


## Proje Ara Aşama 4
### Basit ekleme-silme-güncelleme-seçme işlemleri

* Sayfa Linki : [http://itucsdb1608.mybluemix.net/profile](http://itucsdb1608.mybluemix.net/profile)

Profil sayfasında bulunan Bloglama kısmıyla ilgili veritabanı işlemleri yaptım. Kullanıcı yönetim panelinden Blog Ekler, ve bu eklediği blog yazısı kullanıcının profil sayfasında gözükür.

![](http://image.prntscr.com/image/2fb58f50747d4421aaccf61064740271.png)

Profil sayfasının aşağısında bulunan bloglama kısmında kullanıcı Blog Ekle linkine bastığında, yönetim paneline gider.
ya da kullanıcı direk aşağıdaki linke basarakta ekleme güncelleme silme işlemlerini yönetebilir.

1. **Link : [http://itucsdb1608.mybluemix.net/admin/blog](http://itucsdb1608.mybluemix.net/admin/blog)**

![](http://image.prntscr.com/image/bf61cc4952864f8eb587307f22e9e49f.png)

**Kullanıcı Bloglama sayfasında ilgili bloğun en sağ kısmında bulunan ayarlar simgesine tıkladığında karşısına düzenle ve sil butonları çıkacaktır. burda ilgili linke tıkladıktan sonra ;**
**Silmek ya da güncellemek istediği bloğun ID numarası girmesi yeterlidir. gerekli işlemler yapılır.**

![](http://image.prntscr.com/image/fb0db360f5fa446fbaede56a06158211.png)

Veritabanı ile ilgili kodlama yaptığım .py dosyaları sırasıyla şunlardır, zaten commit listesinden de gözüküyor.

1. **connect_db.py** (4 temel işlem için database işlemleri için postgresql komutlarının yazılması)
2. **page_handlers.py** (gerekli html sayfalarının oluşturulup database ile ilişkilendirilmesi)
3. **profile.py** (bloglama veritabanı tablosunun tanıtılması)
4. **server.py** (bloglama için oluşturduğum 'profile' değişkenin tanımlanması)

Bu da kendi profil sayfam için oluşturduğum database işlemleri ile ilgili kodların bir kısmı ile ilgili ScrenShoot

![](http://image.prntscr.com/image/b1490bc0ecf3486f82cdc147218124de.png)



## Önceki Aşamalar (Genel Bilgilendirme)

* Kullanıcı, diğer kullanıcının profillerini ziyaret edebilir; 
ayrıca bu profil üzerinden arkadaş olarak ekleyebilir, ve o kullanıcının fotoğrafını, hakkındaki
diğer bilgilerine erişebilir. 
* Paylaştığı herhangi bir şeyi görebilir, o kullanıcıya mesaj gönderebilir.
* Ayrıca Klasik bir CV görüntüsü de elde edilmiş olunuyor., böylelikle mevcut BeeLink üzerinde bulunan iş başvurularına, başvurabilir. ya da en çok görüntülenen profillerden kendi sıralamasına bakabilir kullanıcı

![](http://image.prntscr.com/image/98fd74b91ab3411daf7cc44533c45f5c.png)

* Ayrıca Kullanıcıların kendi kişisel bilgilerini girebildiği kişisel yetenekler diller ilgi alanları , mesaj atma da var.

![](http://image.prntscr.com/image/57d62cd6c6ac4719bbacad8dadb009be.png)

* Ayrıca kullanıcı isterse blog yazısı yazabilir ve galeri kısmından fotoğraf upload edebilir. böylelikle bu bilgiler kişinin profil sayfasında görüntülenecektir.

![](http://image.prntscr.com/image/cb95af5ceffc4da09f69a975f09c8adc.png)

** henüz database bağlantısı olmadığı için veriler manuel olarak girilmiştir.**

* Ayrıca Profil Sayfasının sol üst köşesinde bulunan bildirim çubuğuna tıkladığımızda da gerekli kullanıcı etkileşim yolları gözükmektedir.
Arkadaş ekle, Gelen mesajlar, Bildirimler
* Eğer bildirim varsa bildirim ikonu içi dolu olacaktır, şayet hiç bildirim yoksa içi boş olacaktır.

![](http://image.prntscr.com/image/ab7e7caba7004730befcd314d73433ee.png)
![](http://image.prntscr.com/image/8ba38fe45dd042489570af1703867a8c.png)

* Kullanıcıların profillerindeki bilgilerini girebileceği düzenleyebileceği silebileceği yönetim paneli sayfasının tasarımı ve kodlanması vb. sayfaların yapılması yönetim panelinde.

1. **Link : [http://itucsdb1608.mybluemix.net/admin/kisisel](http://itucsdb1608.mybluemix.net/admin/kisisel)**

![](http://image.prntscr.com/image/a5cc4379a16f48f3b584659636e93203.png)
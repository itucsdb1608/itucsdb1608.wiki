# Milestone 4 Ekran Görüntüsü

[Burada](http://itucsdb1608.mybluemix.net/signup), kullanıcı bilgilerini girdikten sonra kaydol butonuna basarak,
INSERT INTO fonksiyonu ile veri tabanına bilgileri kaydedilir.
![](http://image.prntscr.com/image/8da47897afbc413b94e2c79e3ef37d9e.png)

[Burada](http://itucsdb1608.mybluemix.net/aboutus), SELECT fonksiyonu ile veritabanından alınan kayıt
bilgileri burada sergilenir.
![](http://image.prntscr.com/image/ec73b15bbcb24c6a8c6bc0781345d3ba.png)

Site veritabanına birkaç kullanıcı daha eklenir.
![](http://image.prntscr.com/image/bc0341aa26f543829b14b24728378588.png)

[Burada](http://itucsdb1608.mybluemix.net/user/update), kullanıcı bilgilerini kullanıcı adı
aracılığı ile yeni bilgilerini güncelleyerek UPDATE fonksiyonu ile veri tabanı güncellenir.
![](http://image.prntscr.com/image/206772b03fad4bca84e83f87cd2f67bc.png)
![](http://image.prntscr.com/image/c7e196fcb90441ef9c71bb3397015cc2.png)

[Burada](http://itucsdb1608.mybluemix.net/user/remove), kullanıcı bilgilerini kullanıcı
adı aracılığı ile bilgilerini silebilir ve DELETE fonksiyonu ile bilgiler veritabanından silinir.
![](http://image.prntscr.com/image/82d80ca942d041cda8cbe062cdaaf220.png)
![](http://image.prntscr.com/image/6743ae32ed894d709a707bbb2922241a.png)

# Milestone 4 Kodlar

**connect_db.py**

Burada, kişi eklemek ve kişiye ait bilgileri kolayca elde etmek için Person sınıfı oluşturulmuştur.
create_login() fonksiyonu ile tablo oluşturulmuş; add_to_login() fonksiyonu ile yeni kayıt eklenmiştir.
records_from_login() fonksiyonu ile veritabanından veriler alınmış; update_to_login() fonksiyonu ile
veritabanı güncellenmiştir. remove_from_login() fonksiyonu ile kullanıcı adı parametresi ile
kayıt veritabanından silinmiştir. 
![](http://image.prntscr.com/image/f29ce74cde3b42149eb52d571bbb48a5.png)

![](http://image.prntscr.com/image/e1da3a46460c45ca94713dc46be357f0.png)

**page_handlers.py**

GET, POST methodları yardımı ile; sign_up() fonksiyonu siteden girilen veriyi veritabanına
aktarmakta; aboutus() fonksiyonu veritabanındaki verileri siteye yansıtmakta; remove_user() fonksiyonu
siteden girilen kullanıcı adı parametresi ile veritabanından kayıt silimesine yardımcı olmakta;
update_user() fonksiyonu ile siteden girilen verileri veritabanının güncellenmesine yardımcı olmaktadır.

![](http://image.prntscr.com/image/b8709c761d414e5cacb935ab2a713ec5.png)

![](http://image.prntscr.com/image/32db034561d44ea7a6099c9606fb7869.png)

**Site Kodları**

[Update Sayfası](https://github.com/itucsdb1608/itucsdb1608/blob/master/templates/update.html)
![](http://image.prntscr.com/image/8819223cc1864b1a8892b2c7bb5fb9fd.png)

[Remove Sayfası](https://github.com/itucsdb1608/itucsdb1608/blob/master/templates/remove.html)
![](http://image.prntscr.com/image/762e7912aad046fbb4b74e789fec886f.png)

[Giriş Yap Sayfası](https://github.com/itucsdb1608/itucsdb1608/blob/master/templates/girisyap.html)
![](http://image.prntscr.com/image/8ec94d42602f458ea5c8f3d1aae8f680.png)

# Milestone 1 Ekran Görüntüsü

İlk olarak [Home Page](http://itucsdb1608.mybluemix.net/) ele alınırsa; kullanıcının siteye girdiği zaman ilk karşılaşacağı sayfadır. Bu sayfa üzerinden site hakkında bilgi alma, kaydolma veya giriş yapma sayfasına yönlenebilir.
Dizayn css üzerinden yapılmaktadır.
![](http://image.prntscr.com/image/017df6ea67c146d99d68dabad10dcdd9.png)


Ayrıca, [Sign In](http://itucsdb1608.mybluemix.net/signin)
daha önceden siteye üye olan kullanıcı bu sayfa üzerinden kullanıcı adını ve
parolasını girerek site üzerinde profiline girip erişebilir ve daha sonra
kullancı profili yetkisi dahilinde işlemler yapabilir.Veritabanı olmadığı için 
sadece kalıp dosya olarak durmaktadır.
![](http://image.prntscr.com/image/36beaf20dc9c43c98bb7f4d242a2fa8e.png)


Ve, [Sign Up](http://itucsdb1608.mybluemix.net/signup)
bu sayfa kullanıcıların bilgilerini girerek kaydolması işlemini yapmaktadır. Kullanıcı
kaydolmak için adı, soyadı, e-posta adresi, parolası ve kullanıcı adını girerek
kaydolma işlemini tamamlayarak profil oluşturuldu. Fakat kaydol işlemi yapılırken
doğrulama için 2 defa parola girilmesi gerekmektedir. Veritabanı olmadığı için sadece kalıp
dosya olarak durmaktadır.
![](http://image.prntscr.com/image/ce736bb3a73642c398035dee667ca4c5.png)

# Ara Aşama 2
## Kullancıların Birbiriyle Mesajlaşma Sistemi

Kullanıcıların birbiri arasında mesajlaşması ve bu mesajların uzun sürmesi 
halinde bir sonraki sayfaya aktarılması ve böylece kullanıcıların 
birbirleriyle daha önceki konuşmalarını görebilmesi gerçekleştirildi.  
Ancak bu veriler kalıcı bir şekilde depolanmamaktadır. Nedeni ise henüz 
veritabanı bulunmamasıdır.

Sayfa Linki : [http://itucsdb1608.mybluemix.net/messages](http://itucsdb1608.mybluemix.net/messages)

![](http://image.prntscr.com/image/bf0194907c5a49e7b45ab519e75cb9d9.png)

## Ara Aşama 4
İlk başta databasede herhangi bir girdi yok bu yüzden bir girdi(insert) yapalım.
![](http://image.prntscr.com/image/d1a67425337d4a22b6eddd66736d1ff1.png)

Ekledikten sonra eğer tüm Tüm mesaj listesine tıklarsak karşımaza tüm kayıtlı olan veriler çıkar.
![](http://image.prntscr.com/image/239f998f5e9c4dfd90653962ce8d01db.png)

Daha sonra var olan kayıdı silelim.Silme işlemini doğru bir şekilde yapabilmek için silinmek istenen mesajın altındaki yere UserName'i girmek gereklidir.
![](http://image.prntscr.com/image/33bda93dc97c4f59812b7f3dc2ddb9c6.png)

Eğer tekrar databasedeki verileri sıralamak istersek listenin boş olduğunu göreceğiz.

Şimdi ise Update işlemini inceleyecek olursak, var olan kayıdın altına doğru UserName girilmeli ve daha sonra 
mesajın son hali girilir.
![](http://image.prntscr.com/image/1d7fd22db865405bbed91c76ae5bea4c.png)

Şimdi tekrar verilere bakarsak, güncellendiği görülecektir.
![](http://image.prntscr.com/image/8109e2dd337a4cf6a16c5d3173ad019f.png)

Buradan sonra artık kodların ekran alıntıları olacaktır.

İlk olarak page_handlers'taki fonksiyonlarla birlikte HTML ile program arasında bağlantı kuruldu.
![](http://image.prntscr.com/image/1e519ad3451a4853a7e20b34f67dcaf1.png)

Personal_message adında bir class oluşturuldu.
![](http://image.prntscr.com/image/75e1fbd237ea45dcbda1f0dacb2919cf.png)

connect_db.py'da ise gerekli SQL komutlarını çalıştırmak için Insert, Update, Delete ve Select 
fonksiyonları oluşturuldu.
![](http://image.prntscr.com/image/40ae4dcb3b1f48e9aa5ae44c27ac5768.png)
![](http://image.prntscr.com/image/94de740440c3425889377d2552cc7935.png)


## Ara Aşama 5

İlk başta sitenin görünümü
![](http://image.prntscr.com/image/ac5ec6680c694c0486517b33205035fe.png)
Kullanıcılar arası mesajlaşma kısmını girilebilmesi için başta http://itucsdb1608.mybluemix.net/pmgiris sayfasına gelinmelidir. Daha sonra yukarıdaki fotoğrafta görüldüğü gibi user giriş kısmına mert@ girilerek mesaj yollanabilir. 

![](http://image.prntscr.com/image/05131dcf476e46cc9d89074516f2fe00.png)
![](http://image.prntscr.com/image/aca8ed02ebbd45d59b9fd92a28e8fcd6.png)

page_handlers.py'teki fonksiyonlar

![](http://image.prntscr.com/image/0dd9b06a20e84ecca61537441797b61a.png)
![](http://image.prntscr.com/image/973a6e33bd544aa7a065000820be5813.png)

connected_db.py'deki fonksiyonlar

![](http://image.prntscr.com/image/4ad8abde6c134617b1716a593a617435.png)
![](http://image.prntscr.com/image/cb4d1e06612648e9b09e172a59dbbe71.png)
![](http://image.prntscr.com/image/118bafe5723a4734974d923535219898.png)

mesajgirisi.html olusturuldu bunun kodları 
![](http://image.prntscr.com/image/4afa987ca8b2412d8347aa63a77a6a74.png)
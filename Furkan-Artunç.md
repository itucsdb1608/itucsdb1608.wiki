Kullanıcı bu sayfada diğer kullanıcıların görebileceği şekilde paylaşım yapabilir
ve diğer kullanıcıların paylaştığı gönderileri görebilir ve beğenebilir. Ayrıca
bu sayfa en popüler profilleri görebilir.
![](http://image.prntscr.com/image/fb7856cabe0440ef87cad44db4b8093e.png)
Ayrıca en popüler kullanıcılar ve paylaş sistemi
![](http://image.prntscr.com/image/fd1e3b796fbf45adafe5130a94e4ff44.png)
# Milestone 4 Screenshots
Adding Messages and showing them by select from database:
![](https://cloud.githubusercontent.com/assets/14649905/19947477/feb3c2a6-a150-11e6-9204-abfe74ed0ba6.png)
![](https://cloud.githubusercontent.com/assets/14649905/19947478/feb5cfce-a150-11e6-8c76-1587300c2e4a.png)
![](https://cloud.githubusercontent.com/assets/14649905/19947479/feca9300-a150-11e6-89d8-8560c3bd2bb9.png)
![](https://cloud.githubusercontent.com/assets/14649905/19947481/fed45066-a150-11e6-8fc9-c95071a401b2.png)
![](https://cloud.githubusercontent.com/assets/14649905/19947480/fed22048-a150-11e6-9cec-a7cf3d5044ba.png)
Delete and update messages:
![](https://cloud.githubusercontent.com/assets/14649905/19951968/4e724ede-a16a-11e6-943d-85c0a918d7f2.png)
![](https://cloud.githubusercontent.com/assets/14649905/19951969/4e7f0d36-a16a-11e6-8be7-c099ebc962c6.png)
![](https://cloud.githubusercontent.com/assets/14649905/19951970/4e834108-a16a-11e6-93cd-aae6a2948cb4.png)
![](https://cloud.githubusercontent.com/assets/14649905/19951972/4e8615cc-a16a-11e6-8ca6-42288239598f.png)
![](https://cloud.githubusercontent.com/assets/14649905/19951971/4e84f7be-a16a-11e6-8988-577a00d7533c.png)
![](https://cloud.githubusercontent.com/assets/14649905/19952034/be5bd4e0-a16a-11e6-8fb3-721dbb121de0.png)
![](https://cloud.githubusercontent.com/assets/14649905/19952036/be752526-a16a-11e6-8d0b-fba371854256.png)
![](https://cloud.githubusercontent.com/assets/14649905/19952035/be70319c-a16a-11e6-80a5-2d7a058be90c.png)
![](https://cloud.githubusercontent.com/assets/14649905/19952038/be7881c6-a16a-11e6-9659-da7ab3b227eb.png)
![](https://cloud.githubusercontent.com/assets/14649905/19952037/be76f3c4-a16a-11e6-8e0e-ae06955fdc4f.png)
# Milestone 5 Screenshots
Initialization function for message table is updated and new user table added to connect messages and users. Unfortunately, my friend who should handle users table has not finished his work;therefore, I opened a user table to connect to messages.
![](https://cloud.githubusercontent.com/assets/14649905/20703467/63f91bf6-b624-11e6-8e77-f3896977daa3.png)
A function to get users from user table is added:
![](https://cloud.githubusercontent.com/assets/14649905/20703464/63ed88cc-b624-11e6-987e-d7037f265eb3.png)
For the below methods if a given user name is not in the users table , message won't be added to messages table because user name is a foreign key.I gave two default users in this table(user1,user2). In here it supposed that I have a users table and opened sessions for users in this table then add the message with respect to these users;however, sessions were not handled by responsible person so it is not a improved solution.
Messages added to database:
![](https://cloud.githubusercontent.com/assets/14649905/20703465/63f4018e-b624-11e6-8487-34128e564bd9.png)
Users in users table:
![](https://cloud.githubusercontent.com/assets/14649905/20703468/6442e466-b624-11e6-8a03-e80126633255.png)
Updated page handlers:
![](https://cloud.githubusercontent.com/assets/14649905/20703466/63f4184a-b624-11e6-954c-a5f015c19cc1.png)
Delete a message:
![](https://cloud.githubusercontent.com/assets/14649905/20773844/68d4996e-b75c-11e6-8ee4-877174720f51.png)
Deleted:
![](https://cloud.githubusercontent.com/assets/14649905/20773841/68c9e8a2-b75c-11e6-87fd-726f7ebf10e2.png)
Update a message:
![](https://cloud.githubusercontent.com/assets/14649905/20773845/68df20a0-b75c-11e6-8983-4affb1dfd390.png)
Update page:
![](https://cloud.githubusercontent.com/assets/14649905/20773846/68ed009e-b75c-11e6-815a-fe8cdcd7e872.png)
Updated:
![](https://cloud.githubusercontent.com/assets/14649905/20773847/6902f78c-b75c-11e6-8416-07ba5a9f919a.png)
Try to add message with username not in table(without user1 and user2):
It won't change anything on user interface and not add message to table 
![](https://cloud.githubusercontent.com/assets/14649905/20773836/6885b006-b75c-11e6-885d-321ca02bc03f.png) 
Add a message owned by a valid user:
![](https://cloud.githubusercontent.com/assets/14649905/20773837/68995ca0-b75c-11e6-914f-32738da094fe.png)
![](https://cloud.githubusercontent.com/assets/14649905/20773838/68a3ae62-b75c-11e6-9c0b-6f6d189fd69c.png)
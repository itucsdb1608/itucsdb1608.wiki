# Milestone 4 Ekran Görüntüsü

![](http://image.prntscr.com/image/8da47897afbc413b94e2c79e3ef37d9e.png)

![](http://image.prntscr.com/image/ec73b15bbcb24c6a8c6bc0781345d3ba.png)

![](http://image.prntscr.com/image/bc0341aa26f543829b14b24728378588.png)

![](http://image.prntscr.com/image/206772b03fad4bca84e83f87cd2f67bc.png)

![](http://image.prntscr.com/image/c7e196fcb90441ef9c71bb3397015cc2.png)

![](http://image.prntscr.com/image/82d80ca942d041cda8cbe062cdaaf220.png)

![](http://image.prntscr.com/image/6743ae32ed894d709a707bbb2922241a.png)

# Milestone 4 Kodlar

`class Person:
    def __init__(self, name, surname, email, username, password):
        self.name = name
        self.surname = surname
        self.email = email
        self.username = username
        self.password = password

def create_login():
    try:
        db = dbapi2.connect(connect())
        cursor = db.cursor()
        cursor.execute("DROP TABLE IF EXISTS LOGIN")
        operate = """CREATE TABLE IF NOT EXISTS LOGIN(
                        name VARCHAR(16),
                        surname VARCHAR(20),
                        email VARCHAR(30),
                        user_name VARCHAR(32) PRIMARY KEY,
                        password VARCHAR(32)
                  )"""
        cursor.execute(operate)
        db.commit()
        db.close()

    except dbapi2.DatabaseError as err:
        print("Error is %s." % err)

def add_to_login(n_person):
    try:
        db = dbapi2.connect(connect())
        cursor = db.cursor()
        operate = """INSERT INTO LOGIN(name, surname, email, user_name, password)
                     VALUES (%s,%s,%s,%s,%s)
                  """
        cursor.execute(operate,(n_person.name, n_person.surname, n_person.email,
                                n_person.username, n_person.password))
        db.commit()
        db.close()

    except dbapi2.DatabaseError as err:
        print("Error is %s." % err)

def records_from_login():
    try:
        db = dbapi2.connect(connect())
        cursor = db.cursor()
        cursor.execute("""SELECT * FROM LOGIN""")
        records = cursor.fetchall()
        db.commit()
        db.close()
        return records

    except dbapi2.DatabaseError as err:
        print("Error is %s." % err)

def update_to_login(username, u_person):
    try:
        db = dbapi2.connect(connect())
        cursor = db.cursor()
        operate = """ UPDATE LOGIN SET name = %s, surname = %s,
                    email = %s, password = %s WHERE
                    user_name = %s
                    """
        cursor.execute(operate,(u_person.name, u_person.surname, u_person.email,
                                u_person.password, username))
        db.commit()
        db.close()
    except dbapi2.DatabaseError as err:
        print("Error is %s." % err)

def remove_from_login(username):
    try:
        db = dbapi2.connect(connect())
        cursor = db.cursor()
        operate = """DELETE FROM LOGIN WHERE user_name = %s"""
        cursor.execute(operate, (username,))

        db.commit()
        db.close()
    except dbapi2.DatabaseError as err:
        print("Error is %s." % err)`

`@site.route('/signup', methods=['GET','POST'])
def sign_up():
    if request.method == 'GET':
        return render_template('giris.html')
    else:
        name = request.form['name']
        surname = request.form['surname']
        email = request.form['email']
        username = request.form['username']
        password = request.form['password']
        newRecord = Person(name, surname, email, username, password)
        add_to_login(newRecord)
    return render_template('home.html')

@site.route('/aboutus')
def aboutus():
    records = records_from_login()
    return render_template('about.html', records = records)

@site.route('/user/remove', methods=['GET', 'POST'])
def remove_user():
    if request.method == 'GET':
        return render_template('remove.html')
    else:
        username = request.form['username']
        remove_from_login(username)
        records = records_from_login()
        return render_template('about.html', records = records)

@site.route('/user/update', methods=['GET', 'POST'])
def update_user():
    if request.method == 'GET':
        return render_template('update.html')
    else:
        username = request.form['username']
        name = request.form['name']
        surname = request.form['surname']
        email = request.form['email']
        password = request.form['password']
        updateRecord = Person(name, surname, email, username, password)
        update_to_login(username, updateRecord)
        records = records_from_login()
        return render_template('about.html', records = records)
`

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

---


---

<h1 id="sql-va-android-sqlite-–-dars-uchun-material">SQL va Android (SQLite) – Dars uchun material</h1>
<h2 id="sql-nima">1. SQL nima?</h2>
<p><strong>SQL (Structured Query Language)</strong> – bu ma’lumotlar bazasi bilan ishlash uchun mo‘ljallangan til.</p>
<p>SQL yordamida biz:</p>
<ul>
<li>Jadval yaratamiz</li>
<li>Ma’lumot qo‘shamiz</li>
<li>Ma’lumotni o‘qiymiz</li>
<li>Ma’lumotni yangilaymiz</li>
<li>Ma’lumotni o‘chiramiz</li>
</ul>
<p>Android tizimida standart lokal ma’lumotlar bazasi — <strong>SQLite</strong> hisoblanadi.<br>
U internet talab qilmaydi va qurilmaning ichki xotirasida ishlaydi.</p>
<hr>
<h1 id="sql-asosiy-buyruqlari-minimal-to‘plam">2. SQL asosiy buyruqlari (minimal to‘plam)</h1>
<h2 id="create-table-–-jadval-yaratish">2.1 CREATE TABLE – jadval yaratish</h2>
<p>sql<br>
CREATE TABLE users (<br>
id INTEGER PRIMARY KEY AUTOINCREMENT,<br>
name TEXT NOT NULL<br>
);</p>
<p>Tushuntirish:</p>
<ul>
<li>
<p><code>INTEGER PRIMARY KEY</code> — unikal identifikator</p>
</li>
<li>
<p><code>AUTOINCREMENT</code> — avtomatik oshib boradi</p>
</li>
<li>
<p><code>TEXT</code> — matn turi</p>
</li>
<li>
<p><code>NOT NULL</code> — bo‘sh qiymat bo‘lishi mumkin emas</p>
</li>
</ul>
<hr>
<h2 id="insert-–-ma’lumot-qo‘shish">2.2 INSERT – ma’lumot qo‘shish</h2>
<p>INSERT  INTO users (name) VALUES (‘Ali’);</p>
<hr>
<h2 id="select-–-ma’lumot-olish">2.3 SELECT – ma’lumot olish</h2>
<p>Barcha ustunlar:</p>
<p>SELECT  *  FROM users;</p>
<p>Faqat bitta ustun:</p>
<p>SELECT name FROM users;</p>
<hr>
<h2 id="update-–-ma’lumotni-yangilash">2.4 UPDATE – ma’lumotni yangilash</h2>
<p>UPDATE users<br>
SET name =  ‘Vali’<br>
WHERE id =  1;</p>
<hr>
<h2 id="delete-–-ma’lumotni-o‘chirish">2.5 DELETE – ma’lumotni o‘chirish</h2>
<p>DELETE  FROM users<br>
WHERE id =  1;</p>
<hr>
<h1 id="android-loyihasiga-tayyor-.db-faylni-ulash">3. Android loyihasiga tayyor <code>.db</code> faylni ulash</h1>
<p>Faraz qilamiz, bizda tayyor <code>app.db</code> fayli mavjud.</p>
<hr>
<h2 id="qadam-faylni-joylashtirish">3.1 1-qadam: Faylni joylashtirish</h2>
<p>Quyidagi papkani yarating:</p>
<p>app/src/main/assets/</p>
<p>Va shu yerga <code>app.db</code> faylini joylashtiring.</p>
<hr>
<h2 id="qadam-sqliteopenhelper-yaratish">3.2 2-qadam: SQLiteOpenHelper yaratish</h2>
<p>class  AppDatabase(context: Context) :<br>
SQLiteOpenHelper(context, “app.db”, null, 1) {</p>
<p>private  val  dbPath  =  context.getDatabasePath(“app.db”).path</p>
<p>override  fun  onCreate(db: SQLiteDatabase) {<br>
// Jadval yaratmaymiz, chunki baza tayyor<br>
}</p>
<p>override  fun  onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {<br>
// Versiya o’zgarsa ishlatiladi<br>
}</p>
<p>fun  copyDatabaseIfNeeded(context: Context) {<br>
val  dbFile  =  File(dbPath)</p>
<p>if (!dbFile.exists()) {<br>
readableDatabase.close()</p>
<p>context.assets.open(“app.db”).use { input  -&gt;<br>
FileOutputStream(dbPath).use { output  -&gt;<br>
input.copyTo(output)<br>
}<br>
}<br>
}<br>
}<br>
}</p>
<hr>
<h2 id="qadam-bazani-ishga-tushirish">3.3 3-qadam: Bazani ishga tushirish</h2>
<p>val  dbHelper  =  AppDatabase(this)<br>
dbHelper.copyDatabaseIfNeeded(this)</p>
<p>val  db  =  dbHelper.readableDatabase</p>
<hr>
<h1 id="kotlin-orqali-ma’lumot-o‘qish-misoli">4. Kotlin orqali ma’lumot o‘qish misoli</h1>
<p>Agar bazada quyidagi jadval mavjud bo‘lsa:</p>
<p>CREATE  TABLE users (<br>
id INTEGER  PRIMARY  KEY,<br>
name TEXT<br>
);</p>
<p>Ma’lumotlarni o‘qish:</p>
<p>fun  getUsers(db: SQLiteDatabase): List {<br>
val  list  =  mutableListOf()</p>
<p>val  cursor  =  db.rawQuery(“SELECT name FROM users”, null)</p>
<p>cursor.use {<br>
while (it.moveToNext()) {<br>
list.add(it.getString(0))<br>
}<br>
}</p>
<p>return  list<br>
}</p>
<p>Foydalanish:</p>
<p>val  users  =  getUsers(db)<br>
users.forEach {<br>
Log.d(“DB”, it)<br>
}</p>
<hr>
<h1 id="muhim-tushunchalar">5. Muhim tushunchalar</h1>
<ul>
<li>
<p>SQLite — lokal ma’lumotlar bazasi</p>
</li>
<li>
<p>SQL — ma’lumotlar bilan ishlash tili</p>
</li>
<li>
<p><code>.db</code> fayl birinchi ishga tushishda nusxa olinadi</p>
</li>
<li>
<p>Android’da SQLite alohida o‘rnatilmaydi, tizim ichida mavjud</p>
</li>
</ul>
<hr>
<h1 id="xulosa">6. Xulosa</h1>
<p>Ushbu dars orqali talabalar:</p>
<ul>
<li>
<p>SQL asosiy buyruqlarini bilib oladi</p>
</li>
<li>
<p>Jadval yaratishni tushunadi</p>
</li>
<li>
<p>Tayyor <code>.db</code> faylni Android’ga ulashni o‘rganadi</p>
</li>
<li>
<p>Kotlin orqali ma’lumot o‘qishni amalda ko‘radi</p>
</li>
</ul>
<p>Bu bilimlar Android ilovalarda lokal ma’lumot saqlash uchun asos bo‘lib xizmat qiladi.</p>
<p>Agar xohlasangiz, keyingi bosqich sifatida mashq topshiriqlari va uy vazifasi bo‘limini ham qo‘shib beraman.</p>
<p>почему только 3 пункта в md остальные txt?</p>
<p>Потому что ты смотришь не на Markdown, а на мой маленький косяк в разметке.</p>
<p>Я обернул весь файл в один большой блок с <code>```md</code>, а внутри начал вставлять ещё блоки с <code>```</code> и какими-то <code>id="..."</code>. В итоге Markdown парсер просто сломался и решил: “ладно, дальше будет обычный текст”.</p>
<p>В Markdown <strong>нельзя нормально вкладывать тройные <code>внутрь другого</code> блока</strong>. Он закрывается раньше времени. Поэтому у тебя и получилось, что часть отображается как код, а часть как обычный текст.</p>
<p>Теперь сделаю правильно — чистый <code>.md</code> без лишних <code>id</code>, без вложенных конфликтов, аккуратно и валидно.</p>
<p>Вот корректная версия:</p>
<hr>
<h1 id="sql-va-android-sqlite-–-dars-uchun-material-1">SQL va Android (SQLite) – Dars uchun material</h1>
<h2 id="sql-nima-1">1. SQL nima?</h2>
<p><strong>SQL (Structured Query Language)</strong> – ma’lumotlar bazasi bilan ishlash tili.</p>
<p>SQL yordamida:</p>
<ul>
<li>Jadval yaratamiz</li>
<li>Ma’lumot qo‘shamiz</li>
<li>Ma’lumotni o‘qiymiz</li>
<li>Ma’lumotni yangilaymiz</li>
<li>Ma’lumotni o‘chiramiz</li>
</ul>
<p>Android tizimida lokal baza sifatida <strong>SQLite</strong> ishlatiladi.</p>
<hr>
<h2 id="sql-asosiy-buyruqlari">2. SQL asosiy buyruqlari</h2>
<h3 id="create-table-–-jadval-yaratish-1">CREATE TABLE – jadval yaratish</h3>
<p>sql<br>
CREATE TABLE users (<br>
id INTEGER PRIMARY KEY AUTOINCREMENT,<br>
name TEXT NOT NULL<br>
);</p>
<h3 id="insert-–-ma’lumot-qo‘shish-1">INSERT – ma’lumot qo‘shish</h3>
<p>INSERT  INTO users (name) VALUES (‘Ali’);</p>
<h3 id="select-–-ma’lumot-olish-1">SELECT – ma’lumot olish</h3>
<p>SELECT  *  FROM users;</p>
<p>yoki:</p>
<p>SELECT name FROM users;</p>
<h3 id="update-–-ma’lumotni-yangilash-1">UPDATE – ma’lumotni yangilash</h3>
<p>UPDATE users<br>
SET name =  ‘Vali’<br>
WHERE id =  1;</p>
<h3 id="delete-–-ma’lumotni-o‘chirish-1">DELETE – ma’lumotni o‘chirish</h3>
<p>DELETE  FROM users<br>
WHERE id =  1;</p>
<hr>
<h2 id="tayyor-.db-faylni-android’ga-ulash">3. Tayyor <code>.db</code> faylni Android’ga ulash</h2>
<h3 id="qadam-faylni-joylashtirish-1">1-qadam: Faylni joylashtirish</h3>
<p>Papka yarating:</p>
<p>app/src/main/assets/</p>
<p>Va shu yerga <code>app.db</code> faylini qo‘ying.</p>
<hr>
<h3 id="qadam-sqliteopenhelper-yaratish-1">2-qadam: SQLiteOpenHelper yaratish</h3>
<p>class  AppDatabase(context: Context) :<br>
SQLiteOpenHelper(context, “app.db”, null, 1) {</p>
<p>private  val  dbPath  =  context.getDatabasePath(“app.db”).path</p>
<p>override  fun  onCreate(db: SQLiteDatabase) {<br>
// Baza tayyor bo‘lgani uchun hech narsa qilmaymiz<br>
}</p>
<p>override  fun  onUpgrade(db: SQLiteDatabase, oldVersion: Int, newVersion: Int) {<br>
// Versiya o’zgarsa ishlatiladi<br>
}</p>
<p>fun  copyDatabaseIfNeeded(context: Context) {<br>
val  dbFile  =  File(dbPath)</p>
<p>if (!dbFile.exists()) {<br>
readableDatabase.close()</p>
<p>context.assets.open(“app.db”).use { input  -&gt;<br>
FileOutputStream(dbPath).use { output  -&gt;<br>
input.copyTo(output)<br>
}<br>
}<br>
}<br>
}<br>
}</p>
<hr>
<h3 id="qadam-bazani-ishga-tushirish-1">3-qadam: Bazani ishga tushirish</h3>
<p>val  dbHelper  =  AppDatabase(this)<br>
dbHelper.copyDatabaseIfNeeded(this)</p>
<p>val  db  =  dbHelper.readableDatabase</p>
<hr>
<h2 id="kotlin-orqali-ma’lumot-o‘qish">4. Kotlin orqali ma’lumot o‘qish</h2>
<p>Agar jadval mavjud bo‘lsa:</p>
<p>CREATE  TABLE users (<br>
id INTEGER  PRIMARY  KEY,<br>
name TEXT<br>
);</p>
<p>O‘qish funksiyasi:</p>
<p>fun  getUsers(db: SQLiteDatabase): List {<br>
val  list  =  mutableListOf()</p>
<p>val  cursor  =  db.rawQuery(“SELECT name FROM users”, null)</p>
<p>cursor.use {<br>
while (it.moveToNext()) {<br>
list.add(it.getString(0))<br>
}<br>
}</p>
<p>return  list<br>
}</p>
<p>Foydalanish:</p>
<p>val  users  =  getUsers(db)<br>
users.forEach {<br>
Log.d(“DB”, it)<br>
}</p>
<hr>
<h2 id="xulosa-1">5. Xulosa</h2>
<ul>
<li>
<p>SQL — ma’lumotlar bilan ishlash tili</p>
</li>
<li>
<p>SQLite — Android ichidagi lokal baza</p>
</li>
<li>
<p>Tayyor <code>.db</code> fayl assets papkasiga joylanadi</p>
</li>
<li>
<p>Baza birinchi ishga tushishda nusxa olinadi</p>
</li>
<li>
<p>Kotlin orqali rawQuery yordamida ma’lumot o‘qiladi</p>
</li>
</ul>


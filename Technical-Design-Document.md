<a href="https://drive.google.com/file/d/19ZFa_mUqNHZwAzbW5fii4ExXk5VQHS4V/view?usp=sharing"> Download File TDD Disini! </a>
# 1.	Introduction <br>
Incremental Games adalah sebuah game casual yang dimana memiliki goals yaitu mengupgrade setiap resource yang ada untuk selalu memajukan progress-nya. Cara meningkatkan progressnya agar bisa ke level selanjutnya adalah dengan melakukan tap tap untuk mendapatkan gold atau upgrade agar mendapat gold otomatis. <br>
## 1.1	Purpose & objective <br>
Game incremental ini ditarget untuk gamer yang hanya ingin bermain saat bersantai, saat sempat, namun tidak ingin kehilangan momentum dan tetap mendapat flow bermain. Objective permainan ini adalah mengumpulkan resource yang berbentuk gold yang bisa digunakan untuk upgrade ke tingkat, dan benefit selanjutnya.<br>
## 1.2	Project Scope <br>
Pada Game ini akan diimplementasikan beberapa fitur. Yaitu: <br>
-	Fitur auto Collect Gold
-	Fitur Tap for Gold
-	Fitur Upgrade 
-	Fitur penyimpanan local
-	Fitur Penyimpanan berbasis Cloud

# 2.	Technical Overview <br>
## 2.1	Target System Requirements <br>
-	Platform/OS: Android 4.1 API level 16
-	RAM : 512MB
## 2.2	Tools Used
| Users | Tool | Use |
| ------ | ------ | ------ |
| prog | Unity | 2018.3.3f1 | 
| prog | java SDK | JDK & JRE 1.8.0_301-b09 |
| prog | Firebase | - |<br>

## 2.3	Engines & Middleware <br>
Game ini dibuat menggunakan unity game engine project 2D (Unity2D), dan menggunakan Firebase sebagai database(Cloud storage). <br>

## 2.4	File Format <br>
| Type | Extension | Description |
| ------ | ------ | ------ |
| Asset | .png | Asset Sprite / Gambar | 
| Code | .cs | Extensi C# |
| Audio | .mp3 | Audio untuk suara bg dan clicking |<br>

## 2.5. Technical Code <br>
### 2.5.1 Technical Specification <br> 

| Type | Description |
| ------ | ------ |
| Platform | Android Mobile | 
| Programming Language | C# |<br>

# 3.	Technical Feature <br>
## 3.1. Auto Collect Gold <br>
Koin akan menambah sendiri dikarenakan sudah diatur dengan 10% perdetik pendapatan Gold. <br>
### 3.1.1. Implementation 1 – Game Manager <br>
Game manager yang telah di set akan mengerjakan fungsi auto-collect tiap detik. Dalam functionnya, sudah ada penghitung gold dan juga ada ditambahkan ke property total gold.<br>
### 3.1.2 Selected Implementation<br>
Karena hanya hanya ada 1 implement, maka gunakan yang pertama<br>
## 3.2 Tap for Gold<br>
Pemain melakukan tapping pada area coin/yang telah disediakan untuk mendapatkan gold<br>
### 3.2.1 implementation 1 – Tap Area<br>
Tap Area diberikan agar dapat responsive dalam melakukan clicking<br>
### 3.2.2 Selected Implementation<br>
Mengunakan tap area agar feels bermain semakin terasa<br>


# 4.	Technical Design<br>
## 4.1. Class Diagram<br>
## 4.2. Activity Diagram<br>

# 5.	Administrative Data<br>
## 5.1. Database<br>
| Item | Value | Note |
| ------ | ------ | ------ |
| Google Firebase | andififian@gmail.com | Akun yang digunakan untuk firebase | 
| username | andi | Username untuk akun firebase |
| Password | ifian | Password untuk akun Firebase |<br>


# 6.	Reusable Codes<br>
-	GameManager.cs -> digunakan untuk pengaturan button, upgrade
-	AchievementController.cs -> mengatur popup tingkatan, menambah notifikasi, dan kelas tingkat achievement
-	TapText.cs -> digunakan untukl mengatur text saat clicking coin (saya kucing) tengah
-	ResourceController.cs -> digunakan untuk mengatur prefabs, info gold dan collect
-	AnalysisManager.cs -> digunakan untuk analsia siapa saja pengunjung game. 

## 6.1. Module<br>
### 6.1.1. Description<br>
Modul ini dibuat untuk menggambarkan penugasan game incremental yang telah saya buat.<br>

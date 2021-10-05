# Technical Design Document
## [Incremental Game]
# Content Version History
| Time           | Version | Author                     | Changes                        |
| -------------- | ------- | -------------------------- | ------------------------------ |
| 09 - 09 - 2021 | 0.0     | Evander Christian Dumalang | Initial Document               |
| 10 - 09 - 2021 | 1.0     | Evander Christian Dumalang | Incremental Game Finishing     |
| 30 - 09 - 2021 | 1.1     | Evander Christian Dumalang | Adding Save on Local Device    |
| 31 - 09 - 2021 | 1.2     | Evander Christian Dumalang | Adding Save via Cloud Firebase |
# Table of Content
*  Template Version history
*  Content Version History
*  Table of Content
1. Introduction 
-  1.1 Purpose & Objective
-  1.2 Project Scope
2. Technical Overview 
-  2.1 Target System Requirements
-  2.2 Tools Used
-  2.3 Engines & Middleware
-  2.4 File Format
-  2.5 Technical Code
3. Technical Feature
-  3.1 Auto Collect
-  3.2 Saving Data
4. Technical Design
-  4.1 System Architecture
-  4.2 Class Diagram
-  4.3 Database Diagram
5. Administrative Data
-  5.1 Server
-  5.2 Database
-  5.3 Other
6. Reusable Codes
-  6.1 FB Module
-  6.2 Blablabla Module
7. Other Notes
# 1. Introduction
Incremental game merupakan game casual idle clicker di mana pemain diharuskan untuk menekan coin berkali-kali untuk menambahkan jumlah coin yang dimiliki juga dengan meningkatkan level pada game, pemain akan mendapatkan lebih banyak coin pada game. Game ini akan mengsimulasikan ilmu fisika (physics) di dalamnya, serta mengimplementasikan konsep inheritance dalam Object-Oriented Programming (OOP).
## 1.1 Purpose & Objective
Incremental game ditargetkan untuk pemain casual, terutama untuk pemain yang sibuk dan hanya bisa bermain disela-sela kesibukan aktifitas para pemain.
Target utama game ini adalah untuk mendapatkan coin yang banyak serta untuk menaikkan level skill di game agar mendapatkan coin yang lebih banyak lagi.
## 1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Membuat bagian di mana pemain dapat tapping secara terus menerus
* Membuat auto collect coin pada game
* Membuat UI untuk coin dan auto collect
* Membuat unlock level dan level pada game
* Membuat achievement
* Save local dan cloud
# 2. Technical Overview
## 2.1 Target System Requirements
Platform/OS: Android 9 API level 28
RAM: 512 MB
## 2.2 Tools Used
| Users    | Tool                         | Use             |
| -------- | ---------------------------- | --------------- |
| **Prog** | Unity                        | Ver 2018.3.3f1  |
| **Prog** | Firebase                     | Ver 8.3.0       |
| **Prog** | Visual Studio Community 2019 | Ver 16.11.2     |
## 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. Physics dalam game pun akan menggunakan fitur Physics2D dari Unity untuk mempermudah pengerjaan, serta menggunakan Firebase untuk storage save files dan analytics untuk analisis penggunaan aplikasi.
## 2.4 File Format
| File Type     | Extension     | Use                   |
| ------------- | ------------- | --------------------- |
| Asset         | .png          | Image used in game    |
| Code Script   | .cs           | Game Script           |
| Unity Package | .unitypackage | Unity Package         |
| Json          | .json         | File Setting Firebase |
## 2.5 Technical Code
### Technical specification
| Type                 | Description    | 
| -------------------- | -------------- | 
| Platform             | Android Mobile | 
| Programming Language | C#             | 
# 3. Technical Feature
## 3.1 Auto Collect
_Auto Collect_ dibuat untuk mengumpulkan koin secara otomatis tanpa menekan koin utama
### 3.1.1 Solution 1
_Auto collect_ akan secara otomatis menambah jumlah koin yang dimiliki pemain tiap detiknya secara terus menerus ketika pemain aktif
### 3.1.2 Solution 2
_Auto collect_ bisa ditingkatkan dengan mengikuti level dari pemain makin tinggi maka akan makin besar jumlah koin yang bisa dikumpulkan secara otomatis
### 3.1.3 Selected Implemetation
Solusi kedua lebih meningkatkan semangat pemain untuk menaikkan level dibandingkan solusi pertama dimana solusi pertama memiliki jumlah pasti dalam mengumpulkan koin
## 3.2 Saving Data
Menyimpan data agar ketika game dimainkan pemain tidak mengulang dari awal
### 3.2.1 Solution 1
Menyimpan data secara luring langsung dalam perangkat sehingga cepat digunakkan
### 3.2.2 Solution 2
Menyimpan data secara daring agar data aman sehingga tidak terjadi masalah pada data
### 3.2.3 Selected Implemetation
Solusi pertama dan kedua sangat bagus karena ketika luring file tetap bisa disimpan, dan akan diupload ketika daring
# 4. Technical Design
## 4.1 Class Diagram
## 4.2 Activity Diagram
# 5. Administrative Data
## 5.1 Server
## 5.2 Database
## 5.3 Other
# 6. Reusable Codes
## 6.1 Modul A
## 6.2 Modul B
# 7. Other Notes


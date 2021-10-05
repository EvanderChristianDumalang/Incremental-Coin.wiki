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
## Template Version history
## Content Version History
## Table of Content
### Introduction
### Technical Overview
Target System Requirements
Tools Used
Engines & Middleware
File Format
Technical Code
### Technical Feature
Feature
Feature
### Technical Design
System Architecture
Class Diagram
Database Diagram
### Administrative Data
Server
Database
Other
### Reusable Codes
FB Module
Blablabla Module
### Other Notes
# Introduction
Incremental game merupakan game casual idle clicker di mana player diharuskan untuk menekan coin berkali-kali untuk menambahkan jumlah coin yang dimiliki juga dengan meningkatkan level pada game, player akan mendapatkan lebih banyak coin pada game. Game ini akan mengsimulasikan ilmu fisika (physics) di dalamnya, serta mengimplementasikan konsep inheritance dalam Object-Oriented Programming (OOP).
## Purpose & Objective
Incremental game ditargetkan untuk pemain casual, terutama untuk pemain yang sibuk dan hanya bisa bermain disela-sela kesibukan aktifitas para pemain.
Target utama game ini adalah untuk mendapatkan coin yang banyak serta untuk menaikkan level skill di game agar mendapatkan coin yang lebih banyak lagi.
## Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Membuat bagian di mana player dapat tapping secara terus menerus
* Membuat auto collect coin pada game
* Membuat UI untuk coin dan auto collect
* Membuat unlock level dan level pada game
* Membuat achievement
* Save local dan cloud
# Technical Overview
## Target System Requirements
Platform/OS: Android 9 API level 28
RAM: 512 MB
## Tools Used
| Users    | Tool                         | Use             |
| -------- | ---------------------------- | --------------- |
| **Prog** | Unity                        | Ver 2018.3.3f1  |
| **Prog** | Firebase                     | Ver 8.3.0       |
| **Prog** | Visual Studio Community 2019 | Ver 16.11.2     |
## Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine. Physics dalam game pun akan menggunakan fitur Physics2D dari Unity untuk mempermudah pengerjaan, serta menggunakan Firebase untuk storage save files dan analytics untuk analisis penggunaan aplikasi.
## File Format
| File Type     | Extension     | Use                   |
| ------------- | ------------- | --------------------- |
| Asset         | .png          | Image used in game    |
| Code Script   | .cs           | Game Script           |
| Unity Package | .unitypackage | Unity Package         |
| Json          | .json         | File Setting Firebase |
## Technical Code
### Technical specification
| Type                 | Description    | 
| -------------------- | -------------- | 
| Platform             | Android Mobile | 
| Programming Language | C#             | 

# TDD Incremental Game
## Content Version History
Time : 30 Desember 2021

Version : 0.0

Author : Muhammad Khalish Zhafran

Changes : Initial Document
## 1. Introduction
Incremental Game adalah sebuah simulasi fitur dalam sebuah game dimana kita menambahkan coin dengan cara menekan icon coin yang ada, dan kita juga dapat membuka sebuah achievement atau penghargaan ketika coin yang kita miliki telah mencapai batas untuk membuka achievement.
### 1.1 Purpose & Objective
Incremental Game dibuat untuk simulasi dasar dalam pembuatan sistem achievement, penambahan coin player dan juga meningkatkan kemampuan player.
### 1.2 Project Scope
Pada game ini akan diimplementasikan fitur-fitur berikut:
* Penambahan coin tiap detik dengan jumlah yang relatif berdasarkan level dari kemampuan yang dimiliki player.
* Menambah coin secara manual dengan menekan icon coin.
* Meningkatkan kemampuan player.
* Membuka achievement ketika player telah mencapai target yang ditentukan.
## 2. Technical Overview
### 2.1 Target System Requirements
Platform/OS: Android 4.1 API level 16

RAM: 512MB
### 2.2 Tools Used
1. User : Programmer

   Tool : Java SDK

   Use  : jdk-8u311 and ndk-r16b
2. User : Programmer

   Tool : Unity

   Use  : ver. 2018.3.3f1
### 2.3 Engines & Middleware
Game ini akan dibuat dengan menggunakan Unity2D game engine.
### 2.4 File Format
1. Asset : .png -> Image used in game
2. Code Script : .cs -> Game script
### 2.5 Technical Code
####  2.5.1 Technical Spesification
1. Platform : Android Mobile
2. Programming Language : C#
## 3. Technical Feature
### 3.1 Increment Coin secara default
Pada game, coin milik player akan bertambah tiap detik dengan jumlah yang relatif berdasarkan kemampuan yang telah dimiliki oleh player.
#### 3.1.1 Solution 1
Menambahkan fitur untuk increment coin tiap detiknya.
#### 3.1.2 Selected Implementation
Membuat script untuk mengatur jumlah coin yang akan bertambah tiap detiknya sesuai dengan level dari kemampuan yang telah dimiliki player.
### 3.2 Menambah Coin
Pada game, player bisa menambahkan coin secara manual dengan menekan area tertentu.
#### 3.2.1 Solution 1
Menambahkan fitur tambah coin secara manual
#### 3.2.2 Selected Implementation
Membuat script untuk mengatur penambahan coin ketika player menekan area tertentu.
### 3.3 Meningkatkan Level
Pada game, player bisa meningkatkan level untuk menambah jumlah coin yang akan bertambah.
#### 3.3.1 Solution 1
Menambahkan fitur peningkatan level.
#### 3.3.2 Selected Implementation
Membuat script untuk mengatur penaikan level ketika suatu tombol di klik.
### 3.4 Membuka Achievement
Pada game, player mendapatkan sebuah achievement atau penghargaan ketika telah membuka kemampuan yang baru.
#### 3.4.1 Solution 1
Menambahkan fitur pemberian achievement.
#### 3.4.2 Selected Implementation
Membuat script untuk mengatur pemberian achievement kepada player atas kemampuan baru yang telah dimilikinya.
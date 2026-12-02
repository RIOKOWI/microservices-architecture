# MICROSERVICES ARCHITECTURE

# Kenapa Perlu Belajar Microservices?
- Kekinian
- Ekosistem Pendukung(docker, kubenetes, kafka, elasticsearh, dll)
- Banyak Digunakan di Tech Company
- Sudah Jadi Pengetahuan Wajib untuk Senior Engineer

---

# Arsitektur Monolith
## Apa itu Arsitektur Monolith?
- Single Deployment Unit
- Dimana semua fitur dibuat dalam sebuah aplikasi besar

## Arsitektur Monolith
[arch\monolith-arch.excalidraw.png](arch\monolith-arch.excalidraw.png)

# Mulailah dari Aplikasi Monolith
- kalo bikin awal aplikasi pakai arsitektur monolith dulu
- kalo dibutuhin baru di buat microservice

## Kelebihan Arsitektur Monolith
- Mudah di Develop
- Mudah di Deploy
- Mudah di Test
- Mudah di Scale

## Masalah di Arsitektur Monolith
- Mengintimidasi Developer yang baru bergabung
- Scaling development dengan banyak Developer agak menyulitkan
- Butuh kontrak panjang dengan teknologi yang digunakan (bahasa pemrograman, database, dan lain-lain)
- Scaling pada bagian tertentu tidak bisa dilakukan
- Running app Monolith sangat berat(bisa sampai 15 menit restart app kalau app sudah gede banget)

## SOURCE
[https://www.youtube.com/watch?v=CHBfpPMILaQ&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=2](https://www.youtube.com/watch?v=CHBfpPMILaQ&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=2)

---

# Arsitektur Microservices
## Apa itu Arsitektur Microservices
- Aplikasi-aplikasi kecil yang saling bekerja sama.
- Fokus mengerjakan satu pekerjaan dengan baik
- Independent, dapat di deploy dan diubah tanpa tergantung dengan aplikasi lain
- Setiap komponen pada sistem dibuat dalam service
- Komunikasi antar service biasanya melalui network-call(http api, dll)

## Arsitektur Microservices
[arch\microcervices-arch.excalidraw.png](arch\microcervices-arch.excalidraw.png)

## Kelebihan Arsitektur Microservices
- Mudah dimengerti, karena relative kecil ukuran service nya
- Lebih mudah di develop, di maintain, di test dan di deploy
- Lebih mudah bergonta-ganti teknologi
- Mudah di scale sesuai kebutuhan
- Bisa dikerjakan dalam tim-tim kecil

## Masalah di Arsitektur Microservices
- Distributed system
- Komunikasi antar service yang rawan error
- Testing interaksi antar service lebih sulit

## Pembagian Aplikasi Microservices
[arch\microcervices-arch.excalidraw.png](arch\microcervices-arch.excalidraw.png)
- per tim pegang 1 service/business domain

## Seberapa Kecil Aplikasi Microservices?
- Single responsibility
- Sekecil mungkin sehingga bisa dimengerti oleh satu orang
- Bisa di kerjakan sejumlah X developer


## Kapan pilih arsitektur?
### Monolith
- Simplicity
- Consistency
- Easy to Refactor

### Microservices
- Partial Deployment
- Availability
- Multiple Platform
- Easy to Scale

## SOURCE
[https://www.youtube.com/watch?v=W96gPBQ0blE&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=3](https://www.youtube.com/watch?v=W96gPBQ0blE&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=3)

---

# Database per Service
- tiap service punya database masing masing

## Decentralized Database
[arch\database-per-service.excalidraw.png](arch\database-per-service.excalidraw.png)


## Kenapa Harus Database per Service?
- Memastikan bahwa antar service tidak ketergantungan
- Tiap service bisa menggunakan aplikasi database sesuai dengan kebutuhan
- Service tidak perlu tahu kompleksitas internal database service lain

## Contoh Database per Service
[arch\database-per-service.excalidraw.png](arch\database-per-service.excalidraw.png)

## SOURCE
[https://www.youtube.com/watch?v=W4G-cr5m5Do&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=4](https://www.youtube.com/watch?v=W4G-cr5m5Do&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=4)

---

# Shared Database

## Shared Database
[arch\shared-database.excalidraw.png](arch\shared-database.excalidraw.png)

## Kapan Harus Shared Database?
- Ketika melakukan transisi dari aplikasi Monolith ke Microservices
- Ketika bingung memecahkan data antar Service
- Ketika dikejar waktu, sehingga tidak ada waktu untuk bikin API

## Contoh Shared Database
[arch\shared-database.excalidraw.png](arch\shared-database.excalidraw.png)

## SOURCE
[https://www.youtube.com/watch?v=jYuo2_DMasI&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=5](https://www.youtube.com/watch?v=jYuo2_DMasI&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=5)

---

# NoSQL
## Apa itu NoSQL?
- NoSQL bukanlah NO (TIDAK/BUKAN) SQL
- NoSQL singkatan dari Not Only SQL
- yang berarti bukan sql saja yang bisa di buat database/simpan data

## Jenis-Jenis NoSQL
- Document Oriented Database
- Key-Value  Database
- Column Families Database
- Graph Database
- Search Database
- Time Series Database
- Dan lain-lain

## Contoh NoSQL Database
- MongoDB : Document Oriented Database 
- Elasticsearch : Search Database
- Redis : Key-Value Database
- Apache Cassandra : Column Families Database
- Neo4J : Graph Database
- InfluxDB : Time Series Database

## Kenapa Butuh Tahu NoSQL?
- Agar bisa disesuaikan dengan kebutuhan
- Bisa mencari alternatif cara mengolah data
- Mempercepat dalam proses penulisan atau pencarian

## Contoh Kasus
[arch\nosql-case.excalidraw.png](arch\nosql-case.excalidraw.png)

## SOURCE
[https://www.youtube.com/watch?v=Pw34eg_6ve4&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=6](https://www.youtube.com/watch?v=Pw34eg_6ve4&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=6)

---

# Remote Procedure Invocation

## Ketika Service butuh Data Service Lain
[arch\remote-procedure-invocation.excalidraw.png](arch\remote-procedure-invocation.excalidraw.png)

## Komunikasi Antar Service
- Idealnya komunikasi dilakukan melalui RPI (Remote Procedure Invocation) atau RPC (Remote Procedure Call)
- Tidak direkomendasikan komunikasi dilakukan via database

## Contoh Remote Procedure Invocation
- RESTful API (HTTP)
- gRPC
- Apache Thrift 
- SOAP
- Java RMI
- Corba (Common Object Request Broker Architecture)
- dan lain-lain

## Ketika Service butuh Data Service Lain
[arch\remote-procedure-invocation.excalidraw.png](arch\remote-procedure-invocation.excalidraw.png)


## Keuntungan Menggunakan RPI
- Sederhana dan Mudah
- Biasanya digunakan untuk komunikasi Request - Reply
- Biasanya digunakan untuk proses Sync (yang butuh menunggu jawaban)

## SOURCE
[https://www.youtube.com/watch?v=Rsi8mxVX70M&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=7](https://www.youtube.com/watch?v=Rsi8mxVX70M&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=7)

---

# Messaging
## Ketika Service butuh Data Service Lain
[arch\messagging.excalidraw.png](arch\messagging.excalidraw.png)

## Komunikasi Menggunakan RPI
[arch\messagging.excalidraw.png](arch\messagging.excalidraw.png)

## Masalah di Komunikasi RPI
- Proses lama (pada Email Service dan SMS Service)
- Mengirim data yang sama berkali-kali (pada Finance Service dan Report Service)
- Membuat Paralel Process sangat rumit

## Komunikasi dengan Cara Messaging 
- Messaging biasanya digunakan untuk komunikasi Async
- Async artinya komunikasi dilakukan tanpa harus menunggu selesai di proses
- Dalam async, kadang tidak perlu peduli balasan dari service yang dituju
- Biasanya komunikasi Messaging membutuhkan Message Channel sebagai jembatan untuk mengirim dan menerima data
- Direkomendasikan menggunakan aplikasi Message Broker untuk melakukan management Message Channel

## Komunikasi Menggunakan Messaging
[arch\messagging.excalidraw.png](arch\messagging.excalidraw.png)

## Contoh Message Broker
- Redis (PubSub)
- Apache Kafka
- RabbitMQ
- NSQ
- Google PubSub
- Amazon Web Service SQS
- dan lain-lain

## Keuntungan Menggunakan Messaging
- Proses lebih cepat karena tidak harus menunggu response
- Service pengirim data tidak perlu peduli terhadap penerima data

## Rekomendasi
- get data pakai rpi
- post data secara async pakai messaging

## SOURCE
[https://www.youtube.com/watch?v=IgJ8RBsRGoM&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=8](https://www.youtube.com/watch?v=IgJ8RBsRGoM&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=8)

---

# Type of Microservices
## Tipe Microservices
- Stateless Microservice
- Persistence Microservice
- Aggregation Microservices

## Stateless Microservices
- Biasanya tidak memiliki database
- Digunakan untuk melakukan tugas sederhana
- Biasa digunakan juga sebagai utility untuk microservice lain
- Tidak bergantung dengan microservice lain

## Contoh Stateless Microservices
[arch\type-of-microservice.excalidraw.png](arch\type-of-microservice.excalidraw.png)


## Persistence Microservices
- Biasanya memiliki database 
- Bisa juga disebut sebagai Master Data Microservice
- Biasa digunakan untuk mengolah data di database (CRUD)

## Contoh Persistence Microservices
[arch\type-of-microservice.excalidraw.png](arch\type-of-microservice.excalidraw.png)

## Aggregation Microservices
- Tergantung dengan microservice lain
- Biasa digunakan sebagai pusat business logic aplikasi
- Boleh memiliki database ataupun tidak
- Tidak bisa berdiri sendiri

## Contoh Aggregation Microservices
[arch\type-of-microservice.excalidraw.png](arch\type-of-microservice.excalidraw.png)

## Contoh Kasus
[arch\type-of-microservice.excalidraw.png](arch\type-of-microservice.excalidraw.png)

## SOURCE
[https://www.youtube.com/watch?v=SFkPLgpFiT4&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=9](https://www.youtube.com/watch?v=SFkPLgpFiT4&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=9)

---

# Service Orchestration
## Service Orchestration
- Sebelumnya kita sudah bahas tentang tipe Aggregation Microservices
- Cara Aggregation Microservices berkomunikasi dengan Microservices lain, jika menggunakan Remote Procedure Invocation, maka dinamakan Service Orchestration Pattern
- Dalam Service Orchestration Pattern, Aggregation Microservices bertugas untuk mengatur alur business logic sistem.

## Contoh Service Orchestration
[arch\orchestration.excalidraw.png](arch\orchestration.excalidraw.png)

## Keuntungan Service Orchestration
- Mudah dibuat, karena kode business logic akan terpusat di Aggregation Microservices
- Mudah dimengerti, karena kode business logic akan terpusat di Aggregation Microservices

## Kekurangan Service Orchestration
- Aggregation Microservices terlalu ketergantungan dengan Microservices lain
- Aggregation Microservices akan lebih lambat karena harus terkoneksi dengan Microservices lain
- Aggregation Microservices akan lebih mudah error jika di Microservices lain terdapat masalah
- Jika perlu Microservices baru, perlu dilakukan perubahan di Aggregation Microservices


## SOURCE
[https://www.youtube.com/watch?v=WTLGEsmKves&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=10](https://www.youtube.com/watch?v=WTLGEsmKves&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=10)


---

# Service Choreography
## Service Choreography
- Service Choreography berbeda dengan Service Orchestration. 
- Dalam Service Choreography, komunikasi Aggregation Service dengan Microservices lainnya menggunakan Messaging.
- Dalam Service Orchestration, Aggregation Microservice adalah service yang sangat kompleks dan mengerti semua alur business logic, sedangkan berbeda dengan Service Choreography, semua Microservices dituntut untuk menjadi pintar, tidak hanya diperintah oleh Aggregation Microservices.

## Contoh Service Choreography
[arch\choreography.excalidraw.png](arch\choreography.excalidraw.png)

## Keuntungan Service Choreography
- Aggregation Microservices tidak tergantung dengan Microservices lainnya
- Aggregation Microservice akan lebih cepat, karena tidak perlu berkomunikasi dengan Microservices lainnya
- Jika ada Microservice baru, Aggregation Microservice tidak perlu melakukan perubahan lagi

## Kekurangan Service Choreography
- Lebih sulit di-debug ketika terjadi masalah
- Business logic akan terdistribusi di semua Microservices, sehingga sulit untuk dimengerti secara keseluruhan
- bergantung banget dengan message broker, pilihlah message broker yang bagus dan scalable

## Rekomendasi
- kalo tim masih sedikit belum ada yang senior pake service orchestration dan sebaliknya

## SOURCE
[https://www.youtube.com/watch?v=zgu2r3_2i_E&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=11](https://www.youtube.com/watch?v=zgu2r3_2i_E&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=11)

---

# API  Gateway
## Mengekspos Microservices
[arch\api-gateway.excalidraw.png](arch\api-gateway.excalidraw.png)

## Masalah Mengekspos Microservices
- Semua service bisa diakses dari luar
- Jika butuh Autentikasi, harus diimplementasikan di semua service
- Rawan terjadi kebocoran data

## API Gateway
- API Gateway adalah aplikasi yang bertugas sebagai gerbang dari luar ke dalam
- Luar adalah akses dari internet, dan Dalam adalah aplikasi microservices
- API Gateway bertugas sebagai proxy server ke semua aplikasi microservices
- Aplikasi microservices hanya bisa diakses dari luar melalui API Gateway

## API Gateway
- API Gateway adalah aplikasi yang bertugas sebagai gerbang dari luar ke dalam
- Luar adalah akses dari internet, dan Dalam adalah aplikasi microservices
- API Gateway bertugas sebagai proxy server ke semua aplikasi microservices
- Aplikasi microservices hanya bisa diakses dari luar melalui API Gateway

## API Gateway
[arch\api-gateway.excalidraw.png](arch\api-gateway.excalidraw.png)

## Keuntungan API Gateway
- Lebih aman karena satu gerbang
- Service tidak perlu mengimplementasikan proses Autentikasi, cukup dilakukan di API Gateway
- API Gateway juga bisa digunakan sebagai load balancer
- Bisa digunakan sebagai rate limiter
- Bisa digunakan sebagai pengaman sehingga error dari service tidak terekspos

## Contoh API Gateway
- Nginx
- Apache HTTPD
- Kong
- Netflix Zuul
- Spring Cloud Gateway

## SOURCE
[https://www.youtube.com/watch?v=6qzD87wQTDA&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=12](https://www.youtube.com/watch?v=6qzD87wQTDA&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=12)


--- 

# Authentication & Authorization
## Bagaimana Mengamankan Microservices?
[arch\auth.excalidraw.png](arch\auth.excalidraw.png)

## Authentication dan Authorization
Authentication :
- Memvalidasi kredensial  untuk memverifikasi pemilik identitas
- Contoh proses Authentication adalah proses login menggunakan username dan password, dan banyak yang lainnya.

Authorization :
- Authorization adalah proses yang dilakukan setelah proses Authentication
- Memvalidasi apakah pemilik identitas memiliki hak akses untuk mengakses resource yang diminta
- Contoh proses Authorization adalah Access-Control List, dan banyak yang lainnya.

## Auth Service
[arch\auth.excalidraw.png](arch\auth.excalidraw.png)

## Integrasi dengan Auth Service
[arch\auth.excalidraw.png](arch\auth.excalidraw.png)

## API Gateway sebagai Middleware
[arch\auth.excalidraw.png](arch\auth.excalidraw.png)

## Teknologi Pendukung
- Secure Cookie
- Oauth
- JSON Web Token
- Basic Auth
- API Key / Secret Key

## SOURCE
[https://www.youtube.com/watch?v=JZ8CW5tgXuY&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=13](https://www.youtube.com/watch?v=JZ8CW5tgXuY&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=13)

--- 


# Backend for Frontend

## Permasalahan Banyak Jenis Frontend
[arch\be-4-fe.excalidraw.png](arch\be-4-fe.excalidraw.png)

## Permasalahan Banyak Jenis Frontend
- Tiap frontend punya mekanisme autentikasi berbeda
- Kecepatan bandwidth tiap frontend berbeda
- API yang dibutuhkan tiap frontend berbeda
- Semua kebutuhan jenis frontend harus diimplementasikan di satu API Gateway


## Backend for Frontend
- Backend for Frontend adalah menyediakan backend khusus untuk frontend tertentu
- Biasanya satu backend akan melayani satu frontend secara specific
- Makin banyak jenis frontend, makin banyak backend yang dibuat


## Backend for Frontend
[arch\be-4-fe.excalidraw.png](arch\be-4-fe.excalidraw.png)

## Keuntungan Backend for Frontend
- Pengembangan backend untuk tiap frontend bisa terisolasi satu sama lain
- Logic untuk frontend tidak tercampur di satu backend

## GraphQL : Alternative Backend for Frontend
- GraphQL adalah query language untuk API 
- GraphQL dapat digunakan untuk memanipulasi response API secara runtime
- Frontend bebas menentukan data apa aja yang ingin didapatkan
- Backend hanya perlu menyediakan data lengkap, dan Frontend bisa dengan bebas menentukan data apa aja yang diinginkan.


## GraphQL : Alternative Backend for Frontend
[arch\be-4-fe.excalidraw.png](arch\be-4-fe.excalidraw.png)


## Kekurangan Menggunakan GraphQL
- Butuh melakukan development GraphQL Server di Backend
- Butuh melakukan development GraphQL Client di Frontend

## Rekomendasi
- kalo tim banyak pakai yang isolation backend
- kalo tim dikit pakai graphql

## SOURCE
[https://www.youtube.com/watch?v=xd3SDxCd38U&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=14](https://www.youtube.com/watch?v=xd3SDxCd38U&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=14)

---

# CQRS (Command Query Responsibility Segregation)

## Persistence Microservices
[arch\cqrs.excalidraw.png](arch\cqrs.excalidraw.png)

## Command Query Responsibility Segregation
- CQRS adalah proses membedakan operasi Command dan operasi Query
- Operasi Command adalah operasi mengubah data (Create, Update, Delete)
- Operasi Query adalah operasi mengambil data (Get, Search) 
- Dalam CQRS, biasanya service atau database dibedakan untuk kebutuhan Command dan kebutuhan Query

## CQRS
[arch\cqrs.excalidraw.png](arch\cqrs.excalidraw.png)

## Keuntungan CQRS
- Bisa memilih database berbeda yang optimal untuk proses Command dan Query, sehingga operasi Command dan Search bisa lebih cepat, karena database nya sudah disesuaikan dengan kebutuhan
- Membedakan model untuk Command dan Query di aplikasi akan lebih mudah dibanding digabung di satu model yang sama untuk proses Command dan Query
- Performa aplikasi akan lebih baik, karena kita membedakan component untuk Command dan Query


## CQRS Menggunakan Messaging
[arch\cqrs.excalidraw.png](arch\cqrs.excalidraw.png)

## Keuntungan CQRS Menggunakan Messaging
- Aplikasi Command dan Query terpisah, sehingga bisa dikerjakan oleh tim yang berbeda secara paralel
- Aplikasi Command tidak perlu pusing memikirkan struktur data Aplikasi Query, hanya cukup mengirim datanya ke Message Broker
- Scaling aplikasi bisa sesuai dengan kebutuhan, baik itu Command atau Query
- Jika Aplikasi Query sedang stop atau error, data dari Aplikasi Command akan tetap aman tersimpan di Message Broker
- Mekanisme retry akan lebih mudah dilakukan jika melalui Message Broker

## SOURCE
[https://www.youtube.com/watch?v=eei78T5Nz-U&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=15](https://www.youtube.com/watch?v=eei78T5Nz-U&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=15)


---


# Server Side Discovery
## Komunikasi Antar Microservices
[arch\ssd.excalidraw.png](arch\ssd.excalidraw.png)

## Server Side Discovery
- Membuat server khusus sebagai router atau load balancer ke service
- Client hanya butuh terkoneksi ke router atau load balancer
- Jika jumlah node service bertambah atau berkurang, router yang hanya perlu dirubah, client tidak perlu berubah

## Server Side Discovery
[arch\ssd.excalidraw.png](arch\ssd.excalidraw.png)


## Contoh Router atau Load Balancer
- Nginx
- Apache HTTPD
- Traefik
- dll

## Kekurangan Server Side Discovery
[arch\ssd.excalidraw.png](arch\ssd.excalidraw.png)

## Kekurangan Server Side Discovery
- Tiap service harus memiliki router atau load balancer
- Agar tidak terjadi single point of failure, maka router atau load balancer harus di setup sebanyak 2 instance
- Cost biaya akan lebih mahal, karena 1 service harus menjalankan 2 router


## SOURCE
[https://www.youtube.com/watch?v=3yBWxHh2PU4&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=16](https://www.youtube.com/watch?v=3yBWxHh2PU4&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=16)

---


# Client Side Discovery
## Kekurangan Server Side Discovery
- Tiap service harus memiliki router atau load balancer
- Agar tidak terjadi single point of failure, maka router atau load balancer harus di setup sebanyak 2 instance
- Cost biaya akan lebih mahal, karena 1 service harus menjalankan 2 router

## Client Side Discovery
- Client side discovery adalah solusi agar client harus bisa tahu lokasi semua lokasi service yang akan dituju
- Tidak perlu lagi ada router atau load balancer untuk berkomunikasi dengan Service lain
- Semua logic untuk mendistribusikan traffic harus dilakukan di client atau service yang akan melakukan request

## Client Side Discovery
[arch\csd.excalidraw.png](arch\csd.excalidraw.png)

## Kekurangan Client Side Discovery
- Client harus tahu lokasi semua service
- Jika jumlah node service bertambah atau berkurang, client harus diubah untuk lokasi baru nya
- Jika client salah mengimplementasikan logic untuk load balancer, maka traffic ke service yang dituju bisa tidak merata pembagiannya

## Rekomendasi
- jika budget gak masalah pakai server side discovery
- jika budget terbatas pakai client side discovery

## SOURCE
[https://www.youtube.com/watch?v=TFLw28SIH7o&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=17](https://www.youtube.com/watch?v=TFLw28SIH7o&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=17)

---

# Service Registry
## Kekurangan Client Side Discovery
- Client harus tahu lokasi semua service
- Jika jumlah node service bertambah atau berkurang, client harus diubah untuk lokasi baru nya
- Jika client salah mengimplementasikan logic untuk load balancer, maka traffic ke service yang dituju bisa tidak merata pembagiannya

## Service Registry
- Service Registry  adalah aplikasi yang digunakan sebagai tempat untuk menyimpan semua informasi yang berhubungan dengan lokasi service
- Semua service akan meregistrasikan alamat lokasi nya di Service Registry  ketika pertama kali nyala
- Semua service akan laporan ke Service Registry  jika akan berhenti beroperasi, sehingga Service Registry  akan menghilangkan informasi service tersebut agar tidak mendapat traffic dari service yang bertanya

## Registrasi ke Service Registry
[arch\service-registry.excalidraw.png](arch\service-registry.excalidraw.png)


## Bertanya ke Service Registry
[arch\service-registry.excalidraw.png](arch\service-registry.excalidraw.png)


## Health Check di Service Registry
[arch\service-registry.excalidraw.png](arch\service-registry.excalidraw.png)

## Contoh Aplikasi Service Registry
- Hashicorp Consul [https://www.consul.io/](https://www.consul.io/)
- Netflix Eureka [https://github.com/Netflix/eureka](https://github.com/Netflix/eureka)


## SOURCE
[https://www.youtube.com/watch?v=TFLw28SIH7o&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=17](https://www.youtube.com/watch?v=TFLw28SIH7o&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=17)

---

# Centralized Configuration

## Dimana Menyimpan Konfigurasi?
- Konfigurasi adalah sesuatu yang tidak asing lagi saat membuat aplikasi
- Tiap aplikasi biasanya memiliki konfigurasi, seperti konfigurasi database misalnya
- Pertanyaannya, dimana sebaiknya menyimpan konfigurasi? Agar mudah untuk di maintain dan digunakan oleh aplikasi kita?

## Contoh Lokasi Konfigurasi
- Database
- File
- Environment Variable


## Centralized Configuration
- Centralized Configuration adalah pattern dimana kita menyimpan semua konfigurasi di sebuah aplikasi atau service
- Service yang butuh konfigurasi akan bertanya ke aplikasi tersebut untuk mendapatkan data konfigurasinya


## Mendapatkan Konfigurasi
[arch\centralized-configuration.excalidraw.png](arch\centralized-configuration.excalidraw.png)

## Contoh Aplikasi Centralized Configuration
- Hashicorp Consul [https://www.consul.io/](https://www.consul.io/)
- Hashicorp Vault [https://www.vaultproject.io/](https://www.vaultproject.io/)
- Etcd [https://etcd.io/](https://etcd.io/)
- Zookeeper [https://zookeeper.apache.org/](https://zookeeper.apache.org/)
- Doozerd [https://github.com/ha/doozerd](https://github.com/ha/doozerd)


## SOURCE
[https://www.youtube.com/watch?v=0Ipubljd2ZU&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=19](https://www.youtube.com/watch?v=0Ipubljd2ZU&list=PL-CtdCApEFH-MtoBwQ0F3xNG21yjt5Kvs&index=19)

---

## SLIDE
[https://docs.google.com/presentation/d/1lKnpXhljmYwKgdnb1K8GDrpCYuao_ZHHGn24gX_um2M/](https://docs.google.com/presentation/d/1lKnpXhljmYwKgdnb1K8GDrpCYuao_ZHHGn24gX_um2M/)

---

# BACKPRESSURE
## BACKPRESSURE
- Backpressure adalah mekanisme untuk mengendalikan laju data/request ketika consumer tidak mampu memprosesnya secepat producer mengirimkannya.
- misal aplikasi cuma bisa proses request 50/rps tetapi client mengirim 100/rps terus menerus
- setengah reqquest dari client akan di proses di detik pertama dan sisanya di detik selanjutnya, seperti itu terus
- study case aplikasi yang traffic nya tinggi, tiket konser


## MULTI THREADED
- solusi pertama jika aplikasi traffic nya tinggu coba naikan dulu jumlah thread nya
- misal client 100/rps bikin thread 20 ++ jangan di pas in sama expectasi request
- problem nya jika cpu nya 10 core thread 100, thread juga akan ngantri menggunakan cpu yang tersedia, jadi solusi multi thread untuk manggil database atau manggil api third party(payment gateway)

## HORIZONTAL SCALING
- solusi paling gampang tapi nambah biaya yaitu dengan menambah server
- kenapa gak vertical, karena tidak sesuai ekspetasi performa nya dan kalo 1 server mati ya app nya gabisa jalan
- kalau horizontal masih ada server yang nyala jika server lain mati
- problemnya di budget

## QUEUE
- problem jika request langsung masuk ke beberapa thread yaitu jika ada lonjakan request sedikit saja, lonjakan yang baru tidak akan mendapatkan thread
- jadi solusi nya implemen queue/antrian sebelum masuk ke thread
- semua request -> masuk ke antrean -> masing masing thread nya mengambil request di antrean lalu di proses
- "simpan dulu, nanti diproses."

## REJECT
- reject request jika melebihi kapasitas yang kita miliki dengan implement rate limiter
- gak semua request boleh di reject, reject pada saat client get data terus menerus saja


## MESSAGE BROKER
- konsep ini lebih mirip queue tetapi dengan aplikasi yang terpisah
- jadi jika ada proses secara asynchronous/tidak secara real time kita bisa implement message broker ini
- ketika aplikasi kita mati, client masih bisa mengirim request nya ke aplikasi message broker dan jika aplikasi kita sudah hidup baru ambil data dan proses dari message broker
- dan bisa di scale app kita menjadi banyak untuk consume message broker yang sama

contoh di file :
[arch\backpressure.excalidraw.png](arch\backpressure.excalidraw.png)

## SOURCE
[https://youtu.be/NlFAbaugfRc](https://youtu.be/NlFAbaugfRc)

---

# CIRCUIT BREAKER
## LATAR BELAKANG
- gimana kalo app kita mengirim banyak request (100/rps) ke app third party (20/rps) tetapi app third party tidak sanggup?
- aplikasi kita response time nya ikut lambat dan bisa down

## CIRCUIT BREAKER
- gimana caranya aplikasi kita bisa mengirim request terus ke app 3rd party tanpa membebani kedua belah response app
- kita implemen batasan threshold response time di app kita, misal kita set batas di app kita 5 second
- ketika response app third party melebihi batasan response time app kita / > 5 second, kita buka circuit breaker nya dan kita drop request dan kembalikan response ke user, untuk menghindari downtime di app kita 

## CARA KERJA CIRCUIT BREAKER
- kondisi awal circuit breaker ialah tertutup, tetapi jika ada masalah ia terbuka
- implement threshold app kita yaitu 5 second dan durasi/time window threshold 10 second, jadi jika response terus terusan 5 second selama 10 second, circuit breaker akan terbuka
- bagusnya implemen fallback ke 3rd party kedua jika request ke 3rd party pertama gagal
- dan implemen time window saat circuit breaker terbuka misal 60 second, jadi reuqest tidak bisa di kirim selama 60 second
- dan setelah 60 second circuit breaker di buka tidak langsung di tutup karna kita tidak tahu app 3rd party sudah normal belum
- jadi implemen half open/setengah terbuka circuit breakernya setelah time window 60 second circuit breaker terbuka
- half open circuit breaker untuk mencoba mengirim 10% request ke 3rd party app yang bersmasalah, nah dari 10% request dengan time window 10 second jika response time request di bawah 5 second terus menerus selama 10 second, maka 3rd part app sudah normal dan circuit breaker kembali di tutup, tetapi jika response timenya masih di atas 5 second selama 10 second status circuit breaker akan kembali ke buka


## MEMBUAT CIRCUIT BREAKER
- jangan implemen atau membuat code manual untuk implement circuit breaker(kecuali mau yg challenging)
- gunakan library yang tersedia pada masing masing bahasa/framework, sudah ada banyak librarynya

contoh di file :
[arch\circuit-breaker.excalidraw.png](arch\circuit-breaker.excalidraw.png)

## SOURCE
[https://youtu.be/qKA8f9kWxGw](https://youtu.be/qKA8f9kWxGw)

---

# TIMEOUT
## TIMEOUT
- timeout adalah batas waktu untuk app kita menyerah pada saat menunggu response 
- network tidak reliable, mungkin saja database sudah meresponse tetapi network yang gangguan dan app kita masih terus menuunggu response yang dibawa network
- ketika bikin app dan terkoneksi ke app lain atau manapun kita harus set timeout
- cara menentukan waktu time out:
- kalo app kita ke db kita terserah waktu time out set berapa
- tetapi jika app kita terkoneksi ke 3rd party app, kita harus bertanya ke pihak 3rd party app timeout nya berapa lama
- intinya kalo terkoneksi ke 3rd party app timeout dari pihak 3rd party app dan app kita harus di atas waktu batasan timeout dari pihak ketiga 
- 3rd party app(timeout 30s). app kita(timeout 35s)


contoh di file :
[arch\timeout.excalidraw.png](arch\timeout.excalidraw.png)

## SOURCE
[https://youtu.be/V5GYEYHQUnQ](https://youtu.be/V5GYEYHQUnQ)

---























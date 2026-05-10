# Prompt Generate Gambar TA POME

Dokumen ini berisi prompt terarah untuk membuat ulang gambar pada folder `gambar/` agar konsisten dengan isi dokumen TA dan implementasi aktual backend POME. Acuan utama dokumen ini adalah:

- Dokumen TA: `/var/www/pome/docs/please-ta-selesai`
- Backend POME: `/var/www/pome/services/pome-be`
- Portal SSO: `/var/www/portal`

Tujuan gambar adalah mendukung penulisan ilmiah, sehingga semua visual harus bersifat teknis, jelas, mudah dibaca saat dicetak, dan tidak terlihat seperti ilustrasi promosi.

## Prinsip Umum Semua Gambar

Gunakan prinsip berikut untuk seluruh prompt:

- Gaya visual: diagram akademik modern, vector-style, white background, flat design, rounded rectangles, thin consistent strokes, no 3D, no cartoon, no decorative background.
- Orientasi: landscape untuk diagram arsitektur dan alur sistem, portrait hanya jika hirarki terlalu tinggi.
- Resolusi: minimal 300 DPI, lebar minimal 2400 px untuk gambar yang masuk LaTeX, lebih baik 3840 px atau setara A4 landscape.
- Rasio: 16:9 untuk arsitektur sistem, 4:3 untuk diagram konseptual, 1:1 hanya untuk diagram hirarki sederhana.
- Bahasa label: Bahasa Indonesia dengan istilah teknis Inggris yang memang umum, misalnya `Identity Provider`, `Resource Server`, `JWT`, `RBAC`, `tenant_id`.
- Teks harus tajam dan terbaca. Jika generator gambar sulit menulis teks dengan benar, hasilkan layout visualnya dahulu, lalu perbaiki label secara manual di diagrams.net, Figma, Illustrator, Inkscape, atau draw.io.
- Hindari logo resmi vendor jika tidak diperlukan. Gunakan ikon generik untuk database, server, sensor, cloud, browser, user, queue, dan monitoring.
- Jangan menampilkan token, secret, IP internal, credential, atau data pengguna nyata.
- Konsistenkan warna: sensor oranye, edge device abu-abu/biru muda, backend hijau, frontend cyan, PostgreSQL biru, InfluxDB ungu, security merah/magenta, observability kuning, ML ungu gelap.

## Istilah Wajib Konsisten

Gunakan istilah berikut secara konsisten antar-gambar:

- `Sistem Monitoring POME`
- `IoT Portal / Identity Provider`
- `POME Frontend (Next.js)`
- `POME Backend (Go/Gin)`
- `Kong API Gateway`
- `Flow Service (Go)`
- `ML Inference Service (Python gRPC)`
- `PostgreSQL (relational data)`
- `InfluxDB (time-series data)`
- `Redis cache`
- `RabbitMQ event queue`
- `MQTT / Mosquitto broker`
- `Raspberry Pi edge device`
- `HTTP/Webserver`, `WebSocket`, `MQTT`, `FCP`, `CoAP`
- `JWT claims: user_id, tenant_id, role_id, role_type, is_super_admin`
- `RBAC permission check`
- `Tenant isolation via tenant_id`
- `Tag-based tenant isolation in InfluxDB`
- `Clean Architecture adaptation`

## Pilahan File Gambar

Gambar yang direkomendasikan dibuat ulang karena harus selaras dengan backend aktual:

- `Integrated Software Architecture Diagram.png`
- `Diagram_OAuth_OIDC_Flow.png`
- `Diagram_RBAC_Hierarchy.png`
- `Diagram_Multi_Tenant_Isolation.png`
- `Arsitektur-Sistem Monitoring-POME.png`
- `Diagram_Hybrid_Database_Architecture.png`
- `Diagram_SSO-OIDC_Authentication_Flow.png`

Gambar yang perlu divalidasi ulang agar sesuai isi Bab 3:

- `Diagram_Tahapan_Penelitian.png`

Gambar yang sebaiknya dibuat jika ingin menambahkan atau mengganti diagram polyglot persistence:

- `Polyglot_Architecture.png`

Gambar yang tidak menjadi prioritas ilmiah saat ini:

- `Contoh_Arsitektur.png`
- `data_architecture_options.png`
- `roketluarangkasa.jpg`

Gambar yang harus diganti manual, bukan AI generatif:

- `elon.jpg`, karena ini placeholder foto biografi penulis.

## Prompt 01: Arsitektur Sistem Monitoring POME

Target file:

`gambar/Arsitektur-Sistem Monitoring-POME.png`

Dipakai pada:

`bab/3-metodologi/04-rancangan-arsitektur-sistem.tex`

Caption LaTeX:

`Rancangan Arsitektur Sistem Monitoring POME`

Tujuan gambar:

Menjelaskan arsitektur end-to-end dari sensor POME sampai dashboard, termasuk edge device, multi-protocol ingestion, backend Go/Gin, SSO Portal, hybrid database, flow service, ML inference, dan observability.

Prompt utama:

```text
Buat diagram arsitektur sistem akademik untuk "Sistem Monitoring POME" dalam gaya vector clean architecture, white background, landscape 16:9, resolusi tinggi untuk publikasi ilmiah. Diagram harus menunjukkan alur dari kiri ke kanan.

Bagian kiri: area "Lapangan / Kolam POME" berisi ikon sensor kualitas air: pH, suhu, TDS, turbidity/kekeruhan, dissolved oxygen (DO), ammonia/amonia. Sensor terhubung ke "Raspberry Pi Edge Device" sebagai gateway akuisisi data. Di dekat edge device tampilkan tahap "validasi awal, normalisasi, buffering lokal".

Dari Raspberry Pi ke cloud tampilkan jalur multi-protokol dengan panah terpisah dan label: HTTP/Webserver, WebSocket, MQTT, FCP, CoAP. Tampilkan MQTT menuju "MQTT / Mosquitto Broker" sebelum masuk ke backend. Gunakan garis solid untuk request-response, garis dashed untuk event/push/asynchronous.

Bagian tengah: area "Cloud Server" dengan beberapa layanan. Tampilkan "Kong API Gateway" sebagai pintu masuk eksternal menuju "POME Backend (Go/Gin)" dan "POME Frontend (Next.js Dashboard)". Tampilkan "IoT Portal / Identity Provider" sebagai service terpisah yang menangani login, tenant, role, dan penerbitan token.

Di dalam kotak "POME Backend (Go/Gin)" tampilkan struktur berlapis: Presentation Layer (routes, controllers), Middleware Layer (JWT auth, tenant isolation, RBAC), Domain Layer (sensor service, hardware node service, monitoring service, protocol manager, scheduler), Data Layer (repositories, entities, migrations). Beri label "Clean Architecture adaptation" dan panah dependensi dari outer layer ke inner domain.

Bagian kanan bawah: tampilkan penyimpanan data. "PostgreSQL" untuk tenant, user profile, RBAC, hardware node, sensor metadata, monitoring job, protocol configuration, audit log. "InfluxDB" untuk sensor readings, water_quality measurement, telemetry, protocol metrics, time-series trend. "Redis" untuk cache permission/session/fallback. Gunakan warna PostgreSQL biru, InfluxDB ungu, Redis merah.

Bagian kanan atas: tampilkan integrasi layanan. "Flow Service (Go)" untuk orchestration dan automation. "ML Inference Service (Python gRPC)" untuk prediksi/anomaly detection/image inference. "RabbitMQ Event Queue" untuk event async. Hubungkan POME Backend ke Flow Service via REST/HTTP, ke ML Service via gRPC, ke RabbitMQ via publish/consume.

Bagian bawah: tampilkan "Dashboard & Analytics" yang menerima data dari POME Frontend dan API backend untuk monitoring real-time, grafik historis, laporan, dan alert.

Tambahkan lapisan melintang transparan bernama "Observability" yang mencakup backend dan service: structured logging, X-Correlation-ID, OpenTelemetry tracing, Prometheus metrics, Grafana dashboard, circuit breaker.

Tambahkan boundary keamanan di sekitar API backend: "JWT claims: user_id, tenant_id, role_id, role_type, is_super_admin" lalu "RBAC permission check" lalu "tenant_id filter". Tampilkan bahwa POME Backend bertindak sebagai Resource Server dan IoT Portal sebagai Identity Provider.

Gunakan label Bahasa Indonesia yang ringkas, ikon teknis generik, panah rapi, dan legenda kecil untuk solid arrow = synchronous REST/gRPC, dashed arrow = asynchronous event/push. Jangan gunakan ilustrasi kartun, jangan gunakan dekorasi berlebihan, jangan gunakan teks acak.
```

Negative prompt:

```text
cartoon, 3D render, photorealistic server room, cyberpunk, decorative background, unreadable small text, random English labels, fake logos, wrong protocol names, missing tenant_id, missing RBAC, missing IoT Portal, missing PostgreSQL, missing InfluxDB, mixed up frontend and backend, secrets or tokens visible
```

Checklist validasi:

- Ada empat kelompok utama: sensor/edge, cloud services, storage, dashboard.
- `IoT Portal / Identity Provider` terpisah dari `POME Backend`.
- `POME Backend` jelas sebagai `Resource Server`.
- Protokol sensor sesuai Bab 3: HTTP/Webserver, WebSocket, MQTT, FCP, CoAP.
- Database hybrid menampilkan PostgreSQL dan InfluxDB dengan tanggung jawab berbeda.
- Ada security boundary: JWT, RBAC, tenant isolation.
- Ada observability plane.

## Prompt 02: Arsitektur Hybrid Database

Target file:

`gambar/Diagram_Hybrid_Database_Architecture.png`

Dipakai pada:

`bab/3-metodologi/04-rancangan-arsitektur-sistem.tex`

Caption LaTeX:

`Arsitektur Hybrid Database`

Tujuan gambar:

Menjelaskan pemisahan tanggung jawab PostgreSQL dan InfluxDB pada sistem POME, termasuk validasi metadata sebelum penulisan time-series, isolasi tenant, dan jalur query dashboard.

Prompt utama:

```text
Buat diagram akademik "Arsitektur Hybrid Database Sistem Monitoring POME" dengan gaya vector technical diagram, white background, landscape, high resolution. Diagram harus menekankan pemisahan data relasional dan time-series.

Bagian kiri: tampilkan "POME Backend (Go/Gin)" sebagai application layer. Di dalamnya tampilkan modul: controller, service, repository, data router. Tambahkan middleware kecil di atasnya: JWT auth, RBAC, tenant isolation.

Dari backend bercabang ke dua database utama.

Cabang kanan atas: "PostgreSQL (Relational Database)" warna biru. Tampilkan data yang disimpan: tenants, users, roles, permissions, hardware_nodes, sensors, sensor_attributes, protocol_configurations, monitoring_jobs, alert_rules, audit_logs. Beri label: ACID transaction, referential integrity, indexed tenant_id.

Cabang kanan bawah: "InfluxDB (Time-Series Database)" warna ungu. Tampilkan data yang disimpan: water_quality readings, timestamp, pH, temperature, TDS, turbidity, DO, ammonia, hardware telemetry, protocol metrics, trend history. Tampilkan struktur: measurement = water_quality, tags = tenant_id + device_id + location + parameter_type, fields = value + unit + quality_flag, timestamp = RFC3339. Beri label: high write throughput, time-series query, retention/downsampling.

Di antara backend dan PostgreSQL tampilkan panah solid "metadata validation" dan "tenant-aware query". Di antara backend dan InfluxDB tampilkan panah tebal "sensor reading write" dan "time-series query". Sebelum menulis ke InfluxDB, tampilkan langkah kecil: "validate device_id and tenant_id in PostgreSQL".

Tampilkan "Redis cache" sebagai cache validasi metadata dan permission, terhubung ke backend. Tampilkan "RabbitMQ buffer / retry queue" sebagai antrian ketika InfluxDB tidak tersedia. Tambahkan ikon "Circuit Breaker" untuk kondisi PostgreSQL down, InfluxDB down, atau kedua database down.

Bagian bawah: tampilkan "Dashboard & Analytics" yang melakukan join di application layer: PostgreSQL untuk metadata, InfluxDB untuk metrics/time-series. Tulis label "Join dilakukan di application layer, bukan replikasi antar database".

Tambahkan boundary "Multi-Tenant Isolation" yang memperlihatkan tenant_id dari JWT masuk ke query PostgreSQL dan menjadi tag tenant_id di InfluxDB. Tampilkan dua tenant contoh sebagai warna berbeda tetapi tetap berada pada database shared yang sama, tidak perlu separate database.

Gunakan tata letak rapi dengan legenda: solid arrow = synchronous metadata/query, dashed arrow = async buffering/retry. Hindari terlalu banyak teks; gunakan label pendek dan jelas.
```

Negative prompt:

```text
single database only, separate database per tenant as final design, missing tenant_id, missing InfluxDB tags, missing PostgreSQL metadata validation, random database tables not related to POME, cartoon style, dark background, unreadable labels
```

Checklist validasi:

- PostgreSQL dan InfluxDB tidak digambarkan sebagai replikasi satu sama lain.
- Validasi `device_id` dan `tenant_id` lewat PostgreSQL terlihat sebelum write ke InfluxDB.
- InfluxDB menunjukkan tag-based tenant isolation.
- Dashboard melakukan join di application layer.
- Redis dan queue/circuit breaker muncul sebagai mekanisme resilien.

## Prompt 03: SSO-OIDC Authentication Flow POME

Target file:

`gambar/Diagram_SSO-OIDC_Authentication_Flow.png`

Dipakai pada:

`bab/3-metodologi/05-rancangan-otentikasi-dan-otorisasi.tex`

Caption LaTeX:

`Alur Otentikasi SSO dengan OpenID Connect`

Tujuan gambar:

Menjelaskan flow SSO aktual antara Portal dan POME. Portal bertindak sebagai Identity Provider dan service SSO, sedangkan POME Backend menukar authorization code dan menerbitkan token POME.

Prompt utama:

```text
Buat sequence diagram akademik "Alur Otentikasi SSO dengan OpenID Connect untuk POME" dalam gaya vector clean sequence diagram, white background, landscape 16:9, high resolution. Diagram harus mudah dibaca di dokumen ilmiah.

Gunakan aktor vertikal dari kiri ke kanan: User/Browser, Portal FE (Next.js), Portal Frontend API / BFF, Portal User Management, Portal SSO Service, Service Registry, SSO DB + Redis Cache, POME FE (Next.js), POME Backend (Go/Gin).

Tampilkan alur utama bernomor:

1. User login di Portal FE.
2. Portal FE mengirim POST /api/v1/auth/login ke Portal User Management.
3. Portal User Management mengembalikan Portal JWT access_token berisi user_id, tenant_id, role_id, role_type, scope, exp.
4. User memilih service POME di dashboard Portal.
5. Portal FE mengirim POST /api/v1/sso/redirect?service=pome ke Portal Frontend API / BFF dengan Bearer Portal JWT.
6. BFF memanggil Portal SSO Service: POST /api/v1/sso/convert-jwt.
7. Portal SSO Service memvalidasi JWT, mengecek tenant-service access, mengambil service-specific role dari user_service_roles, dan resolve service pome melalui Service Registry.
8. Portal SSO Service membuat session_id, authorization_code, state, sso_token, expires_at; simpan sso_session ke SSO DB dan cache Redis key sso_session:<session_id>.
9. Portal SSO Service mengembalikan target_url, authorization_code, state, api_endpoint ke BFF.
10. BFF mengembalikan redirect_url ke Portal FE.
11. Browser redirect ke POME FE: /sso/callback?code=<authorization_code>&state=<state>.
12. POME FE meminta POME Backend menukar code dan state.
13. POME Backend memanggil Portal SSO Service: POST /api/v1/sso/exchange-code menggunakan internal system token.
14. Portal SSO Service mengembalikan user_info, tenant_id, tenant_name, role_id, role_type, target_service=pome, session_id, sso_token.
15. POME Backend memvalidasi target_service=pome, tenant_id wajib untuk non-superadmin, role_type wajib, lalu membuat POME JWT Bearer token.
16. POME Backend mengembalikan POME access_token ke POME FE.
17. POME FE mengakses API POME dengan Authorization: Bearer <POME JWT>.
18. POME Backend menjalankan JWT Auth, Tenant Isolation, RBAC Permission Check, lalu memproses resource request.

Tambahkan catatan visual kecil: authorization_code TTL singkat, SSO token short-lived, POME Backend adalah Resource Server, Portal adalah Identity Provider. Tampilkan claim penting dalam kotak kecil: user_id, tenant_id, role_id, role_type, is_super_admin.

Gunakan garis solid untuk request HTTP, panah dashed untuk browser redirect, warna merah/magenta untuk boundary security, warna biru untuk Portal, warna hijau untuk POME. Pastikan teks endpoint akurat dan tidak terlalu kecil.
```

Negative prompt:

```text
generic OAuth only, missing convert-jwt, missing exchange-code, browser directly calling internal exchange-code, missing service registry, missing sso_sessions, missing tenant_id, missing role_type, POME issuing Portal JWT, Portal and POME shown as one service, unreadable sequence labels
```

Checklist validasi:

- Ada `convert-jwt` di Portal SSO Service.
- Ada redirect ke `POME FE /sso/callback?code=...&state=...`.
- `exchange-code` dilakukan oleh `POME Backend`, bukan langsung oleh browser.
- Ada `target_service=pome`.
- Ada klaim `tenant_id`, `role_id`, `role_type`, `is_super_admin`.
- Akhir flow menghasilkan `POME JWT`, bukan hanya Portal JWT.

## Prompt 04: Integrated Software Architecture / Clean Architecture Backend

Target file:

`gambar/Integrated Software Architecture Diagram.png`

Dipakai pada:

`bab/2-tinjauan-pustaka/04-prinsip-rekayasa-perangkat-lunak.tex`

Caption LaTeX:

`Diagram Arsitektur Perangkat Lunak Terintegrasi`

Tujuan gambar:

Menjelaskan penerapan Clean Architecture yang disesuaikan dengan struktur aktual backend POME: presentation-layer, domain-layer, data-layer, pkg, dependency injection, dan repository pattern.

Prompt utama:

```text
Buat diagram akademik "Adaptasi Clean Architecture pada POME Backend" dalam gaya vector layered architecture diagram, white background, high resolution, landscape 4:3. Diagram harus menampilkan bahwa implementasi POME adalah adaptasi Clean Architecture dalam struktur Go modern, bukan diagram generik murni.

Tampilkan empat area utama dari luar ke dalam atau atas ke bawah:

1. Presentation Layer: Gin routes, HTTP controllers, JSON request/response, REST API endpoints.
2. Cross-cutting Middleware: JWT authentication, tenant isolation, RBAC permission check, request logging, correlation ID.
3. Domain Layer: business services, repository interfaces, protocol manager, monitoring service, scheduler, RBAC service, validation rules.
4. Data / Infrastructure Layer: PostgreSQL repositories, InfluxDB repositories, Redis cache, RabbitMQ messaging, MQTT broker, ML gRPC client, HTTP clients, SQL migrations, entities.

Tampilkan dependency rule dengan panah jelas: outer layer depends inward, domain service depends on repository interface, concrete repository implements interface. Beri label "Dependency Rule" dan "Constructor-based Dependency Injection in main.go".

Tambahkan kotak kecil contoh domain POME: Sensor Service, Hardware Node Service, Monitoring Job Service, Protocol Manager, Auth/RBAC Service. Tambahkan kotak penyimpanan: PostgreSQL untuk metadata/RBAC/job, InfluxDB untuk time-series sensor readings.

Tampilkan external actors di sisi kiri: POME Frontend, IoT Portal SSO, Raspberry Pi edge devices. Tampilkan external systems di sisi kanan: Flow Service, ML Inference Service, MQTT/Mosquitto, RabbitMQ. Hubungkan ke backend melalui interface yang sesuai.

Gunakan warna: presentation biru muda, middleware magenta, domain hijau, data/infrastructure ungu/abu-abu. Gunakan ikon minimal dan label pendek. Jangan tampilkan kode, cukup nama lapisan dan tanggung jawab.
```

Negative prompt:

```text
generic onion only without POME terms, missing presentation-layer, missing domain-layer, missing data-layer, dependency arrow wrong direction, controller directly accessing database, service depending on concrete database, decorative 3D icons, unreadable text
```

Checklist validasi:

- Menyebut `POME Backend (Go/Gin)`.
- Lapisan sesuai folder aktual: `presentation-layer`, `domain-layer`, `data-layer`, `pkg`.
- Ada middleware auth, RBAC, tenant isolation.
- Ada repository interface dan implementasi PostgreSQL/InfluxDB.
- Arah dependensi tidak bertentangan dengan Clean Architecture.

## Prompt 05: OAuth 2.0, OIDC, dan JWT Konseptual

Target file:

`gambar/Diagram_OAuth_OIDC_Flow.png`

Dipakai pada:

`bab/2-tinjauan-pustaka/06-otentikasi-dan-otorisasi.tex`

Caption LaTeX:

`Alur Otentikasi OAuth 2.0 dan JWT`

Tujuan gambar:

Memberi gambaran teori OAuth 2.0/OIDC/JWT yang menjadi dasar desain SSO POME, tanpa terlalu masuk detail implementasi Portal custom.

Prompt utama:

```text
Buat diagram konseptual akademik "Alur OAuth 2.0, OpenID Connect, dan JWT" dalam gaya clean vector flowchart, white background, 4:3, high resolution. Diagram harus menjelaskan teori autentikasi dan otorisasi yang dipakai pada sistem POME.

Tampilkan aktor utama: Resource Owner/User, Client Application, Authorization Server / Identity Provider, Resource Server / API, Protected Resource. Tambahkan label contoh untuk POME: Client Application = POME Frontend, Authorization Server = IoT Portal, Resource Server = POME Backend.

Tampilkan alur Authorization Code Flow with PKCE:

1. User membuka Client Application.
2. Client membuat code_verifier dan code_challenge.
3. Browser redirect ke Authorization Server dengan client_id, redirect_uri, scope, state, code_challenge.
4. User login dan consent.
5. Authorization Server redirect kembali dengan authorization_code dan state.
6. Client menukar authorization_code + code_verifier ke token endpoint.
7. Authorization Server mengembalikan ID Token, Access Token JWT, Refresh Token.
8. Client memanggil Resource Server dengan Authorization: Bearer JWT.
9. Resource Server memvalidasi signature, exp, issuer, audience, scope/role.
10. Resource Server mengembalikan protected data jika valid.

Tambahkan visual isi JWT sebagai kotak kecil: header, payload claims, signature. Di payload tampilkan claims relevan: sub/user_id, tenant_id, role_id, role_type, exp, iss, aud, scope. Tambahkan catatan: ID Token untuk identitas, Access Token untuk akses API, Refresh Token untuk pembaruan token.

Gunakan panah bernomor, warna biru untuk autentikasi, hijau untuk akses API, magenta untuk token/security. Buat label pendek dan mudah dibaca.
```

Negative prompt:

```text
implicit flow only, password grant as main flow, no PKCE, no JWT claims, no resource server validation, missing ID token, confusing authentication and authorization, random security icons, unreadable text
```

Checklist validasi:

- Ada Authorization Server/IdP, Client, Resource Server.
- Ada authorization code dan PKCE.
- Ada JWT dengan header, payload, signature.
- Ada validasi token di Resource Server.
- Label contoh POME tidak bertentangan dengan diagram SSO aktual.

## Prompt 06: Hirarki RBAC POME

Target file:

`gambar/Diagram_RBAC_Hierarchy.png`

Dipakai pada:

`bab/2-tinjauan-pustaka/07-kontrol-akses-berbasis-peran.tex`

Caption LaTeX:

`Hirarki Peran RBAC pada Sistem Monitoring POME`

Tujuan gambar:

Menjelaskan hirarki role dan scope permission pada sistem POME, dari Super Admin sampai user operasional, dengan tenant boundary yang jelas.

Prompt utama:

```text
Buat diagram hirarki RBAC akademik untuk "Sistem Monitoring POME" dengan gaya vector organizational hierarchy, white background, high resolution, rasio 4:3 atau 1:1. Diagram harus sederhana, jelas, dan cocok untuk Bab Tinjauan Pustaka.

Tampilkan struktur utama tiga tingkat:

Tingkat 1 paling atas: "Super Admin" dengan scope "Global / semua tenant". Permission utama: manage tenants, manage all users, global configuration, audit read, bypass tenant restriction terkontrol.

Tingkat 2: "Admin / Tenant Admin" dengan scope "Satu tenant". Permission utama: manage tenant users, manage hardware nodes, manage sensors, configure protocols, manage monitoring jobs, view analytics.

Tingkat 3: "User / Operator / Viewer" dengan scope "Data tenant sendiri". Permission utama: view sensor data, view dashboard, run permitted monitoring jobs, export reports sesuai izin.

Tambahkan panel samping kecil "Implementasi POME Backend" yang menampilkan mapping role dari Portal SSO ke internal RBAC: SUPER_ADMIN -> super_admin, ADMIN/OWNER/TENANT_ADMIN -> tenant_admin, MANAGER/OPERATOR -> tenant_operator, LAB -> tenant_lab, USER/VIEWER -> viewer.

Tambahkan panel "Permission Check" dengan contoh permission granular: sensor.read, sensor.create, node.read, job.execute, monitoring.results.read, tenant.roles.manage, system.settings.manage. Tampilkan bahwa setiap request melewati JWT Auth -> Load Permissions -> RequirePermission.

Tambahkan visual tenant boundary: Tenant A dan Tenant B sebagai dua kotak terpisah; Admin dan User hanya berada di dalam tenant masing-masing; Super Admin berada di atas kedua tenant.

Gunakan warna merah/magenta untuk security, biru untuk role, hijau untuk permission allowed, abu-abu untuk restricted. Jangan terlalu ramai; fokus pada hirarki dan scope.
```

Negative prompt:

```text
flat roles with no hierarchy, no tenant boundary, super admin restricted to one tenant, user can manage tenants, missing permission examples, missing Portal role mapping, cartoon characters, complicated unreadable matrix
```

Checklist validasi:

- Super Admin berada di scope global.
- Admin berada di scope tenant.
- User/Viewer tidak digambarkan mengelola tenant/user global.
- Ada contoh permission granular sesuai backend.
- Ada mapping role dari Portal ke POME internal RBAC.

## Prompt 07: Multi-Tenant Isolation

Target file:

`gambar/Diagram_Multi_Tenant_Isolation.png`

Dipakai pada:

`bab/2-tinjauan-pustaka/08-arsitektur-multi-tenant.tex`

Caption LaTeX:

`Perbandingan Pendekatan Isolasi Data Multi-Tenant`

Tujuan gambar:

Membandingkan model isolasi data multi-tenant dan menyorot pendekatan yang dipakai POME: shared table dengan `tenant_id`, tenant-aware repository, dan tag-based isolation di InfluxDB.

Prompt utama:

```text
Buat diagram perbandingan akademik "Pendekatan Isolasi Data Multi-Tenant" dalam gaya vector comparison diagram, white background, landscape 16:9, high resolution.

Tampilkan tiga kolom pendekatan:

Kolom 1: "Separate Database". Gambar Tenant A Database dan Tenant B Database terpisah. Label: isolasi kuat, biaya operasional tinggi, scaling kompleks.

Kolom 2: "Separate Schema". Gambar satu PostgreSQL instance dengan schema tenant_a dan schema tenant_b. Label: isolasi menengah, migrasi schema lebih kompleks.

Kolom 3: "Shared Table + tenant_id". Gambar satu database dengan tabel bersama yang memiliki kolom tenant_id. Beri highlight sebagai "Pendekatan POME". Label: efisien untuk SaaS/IoT, butuh enforcement di aplikasi dan database.

Di bawah kolom 3 tambahkan detail implementasi POME:

JWT claims dari Portal membawa tenant_id, role_id, role_type -> Middleware Tenant Isolation menaruh tenant_id ke request context -> Service melakukan validasi tenant -> Repository menambahkan WHERE tenant_id = ? -> PostgreSQL memakai index, foreign key, trigger, dan fungsi validasi tenant -> InfluxDB menyimpan tenant_id sebagai tag pada measurement water_quality.

Tampilkan dua tenant contoh dengan warna berbeda: Tenant A hanya dapat membaca data A, Tenant B hanya data B. Tampilkan Super Admin sebagai aktor global dengan jalur bypass terkontrol dan audit log.

Tambahkan kotak "Lapisan Pertahanan" berisi: token validation, RBAC permission check, tenant-aware query, database constraint/trigger, audit log. Gunakan ikon shield untuk security boundary.

Gunakan layout komparatif bersih, label singkat, panah jelas, dan warna konsisten. Jangan membuat kesan bahwa POME menggunakan separate database per tenant sebagai desain final.
```

Negative prompt:

```text
only separate database, no tenant_id, no JWT claim, no repository filter, no InfluxDB tag isolation, tenants mixed without boundary, super admin unrestricted without audit, random SaaS icons, hard-to-read dense text
```

Checklist validasi:

- Tiga pendekatan dibandingkan.
- Pendekatan POME diberi highlight pada `Shared Table + tenant_id`.
- Ada alur `JWT tenant_id -> middleware -> service -> repository -> DB`.
- InfluxDB memakai tag `tenant_id`.
- Ada Super Admin bypass terkontrol.

## Prompt 08: Tahapan Penelitian R&D

Target file:

`gambar/Diagram_Tahapan_Penelitian.png`

Dipakai pada:

`bab/3-metodologi/02-tahapan-dan-teknik-pengumpulan-data.tex`

Caption LaTeX:

`Diagram Tahapan Penelitian R&D`

Tujuan gambar:

Menjelaskan alur metodologi penelitian dari studi literatur sampai evaluasi sistem.

Prompt utama:

```text
Buat diagram metodologi penelitian akademik "Tahapan Penelitian R&D Sistem Monitoring POME" dengan gaya clean vector process diagram, white background, landscape 16:9, high resolution. Diagram harus cocok untuk Bab Metodologi dan tidak terlalu teknis seperti diagram arsitektur sistem.

Tampilkan empat fase besar secara berurutan dari kiri ke kanan:

1. Perencanaan dan Studi Literatur. Isi kecil: identifikasi masalah monitoring POME, kajian IoT dan sensor kualitas air, kajian microservices, SSO/OIDC, RBAC, hybrid database, DevOps/CI/CD.

2. Perancangan Sistem. Isi kecil: rancangan arsitektur cloud-edge, rancangan multi-protokol sensor, rancangan database PostgreSQL + InfluxDB, rancangan SSO/RBAC/multi-tenant, rancangan REST API.

3. Implementasi dan Integrasi. Isi kecil: pome-be Go/Gin, pome-fe Next.js, Flow Service Go, ML Inference Python gRPC, Docker/Kubernetes, MQTT/RabbitMQ/Redis, integrasi Portal SSO.

4. Pengujian dan Evaluasi. Isi kecil: unit test, API test, pengujian keamanan OWASP, pengujian kinerja protokol, evaluasi DORA metrics, analisis hasil monitoring.

Tambahkan output di bawah setiap fase: dokumen kebutuhan, desain arsitektur, prototipe sistem, hasil evaluasi. Tambahkan panah iteratif kecil dari fase 4 kembali ke fase 2 untuk menunjukkan perbaikan iteratif/incremental.

Gunakan warna berbeda per fase, ikon sederhana, teks ringkas. Hindari gambar laboratorium realistis atau foto.
```

Negative prompt:

```text
waterfall rigid only, no iteration, too many paragraphs, unrelated space/rocket images, cartoon scientist, dark background, tiny unreadable labels
```

Checklist validasi:

- Ada 4 fase utama.
- Ada output tiap fase.
- Ada loop iteratif dari evaluasi ke perancangan.
- Istilah sesuai Bab 3.

## Prompt 09: Polyglot Persistence Architecture

Target file yang disarankan:

`gambar/Polyglot_Architecture.png`

Status:

Belum dirujuk langsung oleh `main.tex`, tetapi ada spesifikasi di `gambar/README_Polyglot_Architecture.md`. Gunakan jika ingin menambah diagram atau mengganti diagram data architecture yang belum dipakai.

Tujuan gambar:

Menjelaskan konsep polyglot persistence pada POME: beberapa jenis storage dipilih sesuai karakteristik data dan query.

Prompt utama:

```text
Buat diagram arsitektur "Polyglot Persistence pada Sistem Monitoring POME" dalam gaya modern academic vector diagram, white background, landscape 16:9, high resolution.

Bagian kiri: "IoT Sensors dan Raspberry Pi Edge" dengan sensor pH, temperature, DO, TDS, turbidity, ammonia. Tampilkan protokol masuk: MQTT, HTTP/Webserver, WebSocket, FCP, CoAP.

Bagian tengah: "Application Server / POME Backend (Golang + Gin)" dengan sub-komponen API Gateway, business logic, data router, protocol manager, validation service. Tampilkan bahwa backend menentukan storage berdasarkan karakteristik data.

Bagian kanan: tampilkan beberapa storage:

PostgreSQL (RDBMS) untuk device config, tenant, user profile, RBAC, alert rules, metadata, audit log, monitoring jobs. Label: strong consistency, ACID, relational integrity.

InfluxDB (TSDB) untuk sensor readings, water_quality measurement, raw data, aggregate metrics, protocol metrics, trend analytics. Label: high write throughput, time-series query, downsampling/retention.

Redis Cache untuk permission cache, validation cache, session/cache fallback. Label: low latency.

RabbitMQ Event Queue untuk async event processing, retry buffer, alert event. Label: asynchronous reliability.

Object Storage / Cloudinary-compatible storage untuk image capture atau image detection assets jika ditampilkan. Label: binary media storage.

Bagian bawah: "Dashboard & Analytics" membaca metadata dari PostgreSQL dan metrics dari InfluxDB, lalu melakukan join di application layer. Tambahkan "Alert Engine" yang membaca rules dari PostgreSQL dan real-time data dari InfluxDB, output ke notification/email/webhook.

Tampilkan alur bernomor: 1 sensor data masuk, 2 metadata validated in PostgreSQL, 3 telemetry written to InfluxDB, 4 cache/read optimization in Redis, 5 async event to RabbitMQ, 6 dashboard query and alert evaluation.

Gunakan warna konsisten: PostgreSQL biru, InfluxDB ungu, Redis merah, RabbitMQ oranye, backend hijau, dashboard cyan. Gunakan legend solid arrow = sync query/write, dashed arrow = async event.
```

Negative prompt:

```text
all data in one database, missing Redis, missing RabbitMQ, no data router, no distinction relational versus time-series, random cloud vendors, unreadable labels, over-decorated UI mockup
```

Checklist validasi:

- Menjelaskan mengapa setiap storage dipakai.
- Tidak membuat PostgreSQL dan InfluxDB terlihat saling mereplikasi.
- Dashboard join terjadi di application layer.
- Ada flow sensor data dan alert.

## Prompt 10: Data Architecture Options

Target file opsional:

`gambar/data_architecture_options.png`

Status:

Tidak ditemukan dirujuk di LaTeX utama. Gunakan hanya jika ingin menambahkan subbagian yang membandingkan alternatif arsitektur data sebelum memilih hybrid/polyglot database.

Prompt utama:

```text
Buat diagram perbandingan "Alternatif Arsitektur Data untuk Monitoring IoT POME" dalam gaya academic comparison, white background, landscape 16:9.

Tampilkan empat opsi: single relational database, single time-series database, relational + time-series hybrid, full polyglot persistence. Untuk setiap opsi tampilkan kelebihan, kelemahan, dan kecocokan untuk POME.

Highlight opsi terpilih: relational + time-series hybrid / polyglot persistence. Jelaskan singkat bahwa PostgreSQL dipakai untuk metadata, RBAC, tenant, configuration, audit; InfluxDB dipakai untuk sensor readings dan telemetry; Redis untuk cache; RabbitMQ untuk async events.

Gunakan ikon generik dan label pendek. Jangan membuat diagram terlalu penuh.
```

Negative prompt:

```text
choosing single database as final POME design, no pros cons, no PostgreSQL, no InfluxDB, unreadable table, decorative infographic with no technical content
```

## Prompt 11: Foto Biografi Penulis

Target file:

`gambar/elon.jpg`

Status:

Placeholder template. Jangan gunakan AI generatif untuk mengganti foto ini jika dokumen TA mensyaratkan foto penulis asli.

Instruksi penggantian:

```text
Gunakan foto formal penulis/mahasiswa yang asli, rasio potret, pencahayaan terang, wajah jelas, latar netral, resolusi cukup untuk cetak. Simpan sebagai gambar/elon.jpg atau ubah referensi LaTeX ke nama file baru yang lebih sesuai, misalnya gambar/foto-penulis.jpg.
```

Checklist validasi:

- Foto adalah penulis asli.
- Tidak memakai tokoh publik atau gambar template.
- Resolusi cukup untuk ukuran `0.3\textwidth` di LaTeX.

## Prompt Negatif Global

Gunakan prompt negatif berikut jika generator gambar mendukung negative prompt:

```text
cartoon, mascot, anime, 3D render, photorealistic people, decorative background, dark theme, cyberpunk, low resolution, blurry text, misspelled labels, random icons, fake company logos, secrets, API keys, JWT tokens, IP addresses, unrelated rocket image, unrelated factory photo, confusing arrows, inconsistent colors, too many small labels, generic cloud architecture not specific to POME
```

## Checklist Akhir Sebelum Gambar Dipakai di TA

Pastikan setiap gambar memenuhi poin berikut:

- Nama komponen sama dengan istilah dalam dokumen TA.
- Alur data dan alur autentikasi tidak bertentangan dengan implementasi `pome-be` dan `/var/www/portal`.
- Teks terbaca ketika gambar dimasukkan dengan `width=0.85\textwidth` sampai `0.95\textwidth`.
- Gambar tidak mengandung token, credential, IP internal, atau informasi sensitif.
- Gambar memiliki caption yang selaras dengan LaTeX.
- Resolusi cukup untuk PDF akhir dan tidak pecah saat diperbesar.
- Jika diagram dibuat oleh AI image generator, cek ulang semua ejaan label secara manual.

## Rekomendasi Workflow Produksi Gambar

Workflow paling aman untuk penulisan ilmiah:

1. Gunakan prompt di dokumen ini untuk menghasilkan draft layout.
2. Perbaiki label dan panah secara manual di diagrams.net, Figma, Inkscape, atau Illustrator.
3. Export ke PNG 300 DPI atau SVG/PDF jika template LaTeX mendukung.
4. Simpan ke folder `gambar/` dengan nama file yang sama agar LaTeX tidak perlu diubah.
5. Compile ulang `main.tex` dan cek daftar gambar serta keterbacaan caption.

# Spring Boot JWT Authentication – Learning Project

Bu proje, **Spring Boot**, **Spring Security** ve **JWT (JSON Web Token)** kullanarak basit ama kapsamlı bir kimlik doğrulama sistemini öğretmek amacıyla hazırlanmıştır. Projede **register**, **login**, **JWT token üretimi**, **rol tabanlı yetkilendirme** ve **korumalı endpoint erişimi** gibi temel konular adım adım uygulanmıştır.

Proje, JWT ve Spring Security kavramlarını öğrenebilmek adına hazırlanmıştır. Tüm dosya ve sınıfların açıklamaları ile birlikte kullanımı da anlatılmıştır.
Bu proje JWT Authentication kullanan bir Blog uygulamasının kullanıcı kayıt + giriş kısmıdır.
```
Proje:
✔ Kullanıcıyı register eder
✔ Kullanıcıyı login yapar
✔ Kullanıcıya JWT token üretir
✔ Token'ı doğrular
✔ Token geçerliyse endpoint’e erişim sağlar
✔ Token geçerli değilse erişimi engeller

-Bu yapıyı 3 büyük katman yürütüyor:
Security (JWT + Spring Security)
Config (güvenlik ayarları + şifre hashing + JWT properties)
Controller + Service + DTO (register & login)’
```
---

## 🔹 Özellikler

- Kullanıcı kayıt (register) ve giriş (login) işlemleri
- JWT token üretimi ve doğrulama
- Korumalı endpoint’ler (sadece giriş yapmış kullanıcılar erişebilir)
- Roller ile kullanıcı yetkilendirme (USER, ADMIN)
- Şifrelerin **hashlenmesi (BCrypt)**
- Entity → DTO dönüşümleri
- Spring Security yapılandırması ve filtre zinciri
- Minimal ve anlaşılır kod yapısı


---

## 📁 Proje Yapısı

### 1️⃣ **Entity’ler**

#### **User.java**
- Kullanıcı bilgilerini tutar: `userName`, `email`, `password`
- `roles` alanı ile kullanıcıya atanmış rolleri tutar
- `BaseEntity` sınıfından miras alır (createdAt ve updatedAt otomatik)
- Bir kullanıcı birden fazla role sahip olabilir
- Bu roller doğrudan tutulmaz; her rol ilişkisi UserRole tablosunda karşılık bulur.
- Bir kullanıcı silindiğinde, ona bağlı tüm UserRole kayıtları otomatik olarak silinir (cascade = CascadeType.ALL, orphanRemoval = true).
```
User 1 --- * UserRole
```

#### **Role.java**
- Sistemdeki roller: USER, ADMIN vb.
- `users` alanı ile bu role sahip kullanıcıları tutar
- Bir rol birçok kullanıcıya atanabilir
- Bir rolün hangi kullanıcılarda kullanıldığını yine UserRole üzerinden takip ederiz
```
Role 1 --- * UserRole
```

#### **UserRole.java**
- **User ↔ Role** : User ile Role arasındaki çoktan çoğa ilişkinin karşılığı olan ara tablodur.
- Her UserRole kaydı bir kullanıcı ve bir role bağlıdır
- `assignedAt` ile rolün atanma zamanı, `active` ile rolün aktifliği kontrol edilir
- Bu tabloyu kullanmamızın nedeni: Gerekirse ileride başka bilgiler eklemek için ekstra kolonlara ihtiyaç duymamızdır
- UserRole içinde:
- Her kayıt bir kullanıcıya bağlıdır (@ManyToOne User)
- Her kayıt bir role bağlıdır (@ManyToOne Role)
- Yani her satır “User X → Role Y” bilgisini temsil eder.
```
User * --- * Role
   \         /
    \       /
     \     /
    UserRole
```

#### **BaseEntity.java**
- Her tabloya otomatik olarak şu kolonları ekler : Ortak kolonlar: `createdAt`, `updatedAt`
- Hibernate’in `@CreationTimestamp` ve `@UpdateTimestamp` anotasyonları ile otomatik tarih/saat kaydı
- Amacı: Audit (izleme) yapmak, yani kayıt ne zaman oluşturuldu / güncellendi.



erDiagram

    USERS ||--o{ USER_ROLES : "has"
    ROLES ||--o{ USER_ROLES : "assigned to"

    USERS {
        Long user_id PK
        String userName
        String email
        String password
        LocalDateTime createdAt
        LocalDateTime updatedAt
    }

    ROLES {
        Long role_id PK
        String roleName
        LocalDateTime createdAt
        LocalDateTime updatedAt
    }

    USER_ROLES {
        Long id PK
        Long user_id FK
        Long role_id FK
        LocalDateTime assignedAt
        Boolean active
        LocalDateTime createdAt
        LocalDateTime updatedAt
    }

```
┌────────────┐       ┌──────────────┐       ┌────────────┐
│   users     │ 1   * │  user_roles  │ *   1 │   roles     │
├────────────┤       ├──────────────┤       ├────────────┤
│ user_id PK │◀─────▶│ user_id  FK  │       │ role_id PK │
│ userName   │       │ role_id  FK  │◀─────▶│ roleName   │
│ email      │       │ assignedAt   │       │            │
│ password   │       │ active       │       │            │
└────────────┘       └──────────────┘       └────────────┘
```
---

### 2️⃣ **DTO’lar- Gelen/Giden Veri Modelleri**

#### **UserCreateDto**
- Kullanıcı kayıt formundan gelen veri: `userName`, `email`, `password`
- Validation ile boş, kısa veya hatalı veri engellenir

#### **UserLoginDto**
- Login formu verisi: `email`, `password`
- Validation ile boş veya hatalı email kontrolü yapılır

#### **UserResponseDto**
- Kullanıcı bilgilerini frontend’e dönerken şifre gizlenmiş olarak gönderir
- İçerir: `userId`, `userName`, `email`, `roles`

#### **RoleDto**
- Admin paneli veya rol listeleme için
- İçerir: `roleId`, `roleName`

#### **AuthResponse**
- JWT token ve kullanıcı bilgisi birlikte frontend’e döner
- İçerir: `message`, `token`, `UserResponseDto`

---

### 3️⃣ **Repository’ler**

#### **UserRepository**
- `JpaRepository` kullanır, temel CRUD metodları otomatik
- `findByEmailWithRoles()` özel sorgusu ile User ve ilişkili roller tek sorguda çekilir
- `existsByEmail()` ve `existsByUserName()` ile kayıt kontrolü

#### **RoleRepository**
- Rol bulma veya oluşturma
- `findByRoleName(String roleName)` metoduyla var olan rolü kontrol eder

#### **UserRoleRepository**
- Kullanıcı ve rol arasındaki ilişkiyi yönetir
- `findByUserAndActiveTrue(User user)` ile aktif rolleri getirir
- `findByUserAndRoleRoleName(User user, String roleName)` ile spesifik rol kontrolü

---

### 4️⃣ **Service’ler**

#### **RoleService & RoleServiceImpl**
- Sistemde rol yoksa oluşturur, varsa DB’den getirir
- Kullanıcı rol atama sırasında kullanılır

#### **UserService & UserServiceImpl**
- **Register**:
  - Email kontrolü, DTO → Entity dönüşümü
  - Şifre hash’leme (BCrypt)
  - Default rol atanır (`USER`)
  - Entity → DTO dönüşümü ile cevap döner
- **Login**:
  - Email ile kullanıcı bulunur
  - Şifre kontrol edilir
  - Rol bilgileri alınır ve DTO olarak döner

```
🔵 UserServiceImpl → register() Akışı

1. DTO’dan gelen veriyi alır email daha önce var mı kontrol eder

2. User entity oluşturur

3. Şifreyi BCrypt ile hash’ler

4. User’ı kaydeder

5. Varsayılan USER rolünü getirir (yoksa oluşturur)

6. UserRole kaydı oluşturur

7. UserRole kaydını kaydeder

8. Cevap olarak UserResponseDto döner

Kısa akış:
DTO → Entity → DB → UserRole → DTO

Bu sayede kayıt olan her kullanıcıya otomatik USER rolü atanır.

🔵UserServiceImpl → login() Akışı

1. Kullanıcıyı email ile bulur
(JOIN FETCH sayesinde roller de birlikte gelir → çok önemli!)

2. Şifre kontrolü yapar

3. Roller toplanır → Set<String>

4. UserResponseDto döner

JOIN FETCH sorgusu ile Lazy loading hataları (session closed) engelleniyor.
```
---

```
🔐 Bu projede güvenlik şu şekilde işler:

Client → /blogapp/auth/login
→ UserService.login()
→ UserDetailsService.loadUserByUsername()
→ AuthenticationManager doğrulama
→ JwtUtil.generateToken()
→ Client token alır
→ Client her istekte token gönderir
→ JwtFilter token’ı doğrular
→ Token doğruysa kullanıcı SecurityContext’e eklenir
→ Korumalı endpoint'lere erişir

```
Bu akışın her bölümünü sağlayan sınıfları açıklayalım.

### 5️⃣ **Security Katmanı**

#### **CustomUserDetails**
- `UserDetails` implementasyonu
- Entity’den Spring Security formatına dönüştürür
- Roller `GrantedAuthority` olarak eklenir
- Hesap durumu metodları (`isEnabled`, `isAccountNonLocked`) her zaman true
```
🔹 CustomUserDetails — User Entity → Security User
Spring Security'nin istediği kullanıcı formatı şudur:
-username
-password (HASH)
-authorities (roller)
-accountNonExpired
-accountNonLocked
-credentialsNonExpired
-enabled

Senin User entity bu formatta değil → Bu sınıf convert ediyor.

✔ getAuthorities()
Role nesnelerini → Spring Security formatına çevirir:
ROLE_ADMIN
ROLE_USER
```
#### **CustomUserDetailsService- DB’den kullanıcıyı çeken yer**
- `UserDetailsService` implementasyonu
- Spring Security login aşamasında email’e göre kullanıcıyı bulur
- Kullanıcıyı `CustomUserDetails` ile döndürür
```
🔹Spring Security login sırasında otomatik olarak:
- loadUserByUsername(email) metodunu çağırır.

Bu sınıf:
-Email ile user’ı bulur
-User yoksa hata fırlatır
-User’ı CustomUserDetails içine sarar ve döner

Bu olmazsa:
❌ Login olmaz
❌ Token oluşturulamaz
❌ JwtFilter kullanıcıyı doğrulayamaz
```
#### **JwtUtil- JWT işlemlerinin merkezi**
- JWT token üretimi ve doğrulama
- Token içine kullanıcı bilgisi ve roller eklenir
- Token süresi kontrolü ve expiration kontrolü yapılır
- Bu sınıf: ✔ Token oluşturur ✔ Token içindeki bilgileri okur ✔ Token’ın süresi dolmuş mu bakar ✔ Token sahte mi kontrol eder ✔ Token geçerli mi kontrol eder
- Önemli metotlar:
  
```
🔹 generateToken()

- Login/Register sonrası kullanıcıya token üretir.

userName → token’ın subject’i olur.
issuedAt → oluşturulma zamanı
expiration → bitiş zamanı
signature → gizli anahtar ile imza

🔹 extractUsername(token)

- Token’ın içindeki subject bilgisini okur.

🔹 isTokenValid(token, username)

Token:

- Sahte değil mi?

- Süresi dolmadı mı?

- Subject, DB’deki kullanıcıyla eşleşiyor mu? kontrol eder.

🔹 extractAllClaims(token)

- Token’ı tamamen çözer → payload içindeki tüm bilgileri çıkartır.

```

#### **JwtFilter**
- Bu sınıf HER HTTP isteğinde otomatik çalışır
- Authorization header’dan token’ı alır
- Token geçerliyse kullanıcı bilgilerini SecurityContext’e ekler
- Spring Security filtre zincirine eklenir
- Aldığı görev: 
```
✔ Client'tan "Authorization: Bearer token" header’ını okur
✔ Token varsa → validate eder
✔ Token geçerliyse:

-Kullanıcıyı DB’den çeker
-Kullanıcının rollerini alır
-SecurityContext'e kullanıcıyı ekler. Artık kullanıcı "giriş yapılmış" sayılır

❗ Token geçersizse → SecurityContext boş kalır. Korumalı endpoint’lere erişemez.
```
---


### 6️⃣ **Config Sınıfları**

#### **SecurityConfig**
- Bu sınıf projenin güvenlik ayarlarını belirler
- Endpoint izinlerini belirler
  - `/blogapp/auth/**` → Herkese açık
  - Diğerleri → giriş gerektirir
- JWT filtresini filtre zincirine ekler. Her istek önce JwtFilter’den geçiyor
- Session yönetimi `STATELESS`

#### **SecurityBeansConfig**
- `PasswordEncoder` bean sağlar
- Şifreleri BCrypt ile hashler (BCryptPasswordEncoder → şifre hashing)
- Bu olmazsa:
❌ Şifre hashlenmez
❌ Kullanıcı login olamaz
❌ Spring Security hata verir

#### **JwtProperties**
- `application.yml` içindeki JWT ayarlarını (`secret`, `expiration`) alır

---

### 7️⃣ **Controller’lar**

#### **AuthController**
- `POST /register`: kullanıcı kaydeder ve token döner
- `POST /login`: kullanıcıyı doğrular ve token döner
```
🔹 POST /register
UserService.register() çalışır
Yeni kullanıcı oluşturulur
Token üretilir
UserResponseDto + token döner

🔹 POST /login
UserService.login() çalışır
Kullanıcı doğrulanır
Token üretilir
UserResponseDto + token döner
```
#### **ProtectedController**
- `GET /api/protected`: sadece giriş yapmış kullanıcılar görebilir
- Bu endpoint'e erişebildiğin zaman → JWT tamamen çalışıyor demektir.

---
#### **TÜM PROJENİN GENEL ÇALIŞMA AKIŞI**
```
🔵 REGISTER
client → /auth/register →
→ UserCreateDto
→ UserService.register()
→ Şifre hashlenir
→ Roller atanır
→ User kaydedilir
→ JwtUtil token üretir
→ AuthResponse döner

🟢 LOGIN
client → /auth/login →
→ AuthenticationManager
→ CustomUserDetailsService.loadUserByUsername()
→ PasswordEncoder.matches() → şifre doğru mu?
→ JwtUtil token üretir
→ AuthResponse döner

🟣 KORUMALI ENDPOINT’E ERİŞME

Client header gönderir:
Authorization: Bearer {token}

Spring Security akışı:
→ JwtFilter çalışır
    → Token var mı?
    → Token geçerli mi?
    → Kullanıcı DB’den bulunur
    → SecurityContext’e eklenir
→ ProtectedController çalışır
```
---
## 🛠 Kurulum ve Çalıştırma

1. Projeyi klonlayın:

```bash
git clone https://github.com/<username>/springboot-jwt-authentication-learn.git
cd springboot-jwt-authentication-learn
```

2. PostgreSQL Veritabanını Hazırlayın
- Bu projede PostgreSQL kullanabilirsiniz.
- PostgreSQL’inizi başlatın.
- Yeni bir veritabanı oluşturun:
```
CREATE DATABASE blogapp;
```

- application.yml dosyanıza kendi PostgreSQL bilgilerinizi girin:
```
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/blogapp
    username: < >
    password: <sifre>
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

jwt:
  secret: "EnAz32KarakterliGizliJWTKey_YoksaCalismaz"
  expiration: 3600000  # 1 saat
```
⚠️ jwt.secret kısmının en az 32 karakter olması gerekir.
⚠️ ddl-auto: update tablo oluşturmayı otomatik yapar.


3. Maven Bağımlılıklarını Yükleyin
```
mvn clean install
```
4. Uygulamayı Başlatın
```
mvn spring-boot:run
```

## 📬 Postman ile API Testi

▶️ 1. Register İsteği
```
POST /blogapp/auth/register
```
Body → raw → JSON
```
{
  "userName": "eda",
  "email": "eda@example.com",
  "password": "123456"
}
```
- Başarılı olursa JWT token döner.

▶️ 2. Login İsteği
```
POST /blogapp/auth/login
```
- Body (JSON):
```
{
  "email": "eda@example.com",
  "password": "123456"
}
```
- Response içinde tekrar token gelir.


▶️ 3. Korumalı Endpoint’e Erişim
```
GET /api/protected
```
- Headers:
```
Authorization: Bearer <JWT_TOKEN>
```

- Eğer token doğruysa:
```
Bu endpoint giriş yapmış kullanıcılar tarafından görülebilir!
```

-Bu adımlarla proje tamamen ayağa kalkar ve Spring Security + JWT yapısını Postman üzerinden test edebilirsiniz.


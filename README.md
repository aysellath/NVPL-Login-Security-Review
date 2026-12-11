# NV ProjectLab --- Login Security Review

**Hazırladı:** Aysel Lətifova

Bu hesabat NV ProjectLab kibertəhlükəsizlik təcrübə proqramının **Login
Security Review (NVPL-CY-01)** tapşırığı çərçivəsində hazırlanmışdır.

## Layihə haqqında

Hesabatın məqsədi login sistemində ən azı üç zəifliyi müəyyən etmək,
onları təhlükəsiz və təcrid olunmuş lab mühitində sübut etmək, hər
birinin riskini qiymətləndirmək və texniki həll yolları təklif etməkdir.

Test üçün açıq mənbəli **OWASP Juice Shop** tətbiqi seçilmişdir. Juice
Shop lokal və təcrid olunmuş Docker mühitində işlədilmişdir.

## Aşkarlanmış zəifliklər

  №    Zəiflik                                 Risk səviyyəsi     CVSS v3.1
  ---- --------------------------------------- ---------------- -----------
  01   SQL Injection (Authentication Bypass)   Critical                 9.1
  02   Weak Password Hashing (Unsalted MD5)    Medium                   4.4
  03   Missing Brute-force Protection          Medium                   5.3

### 1. SQL Injection (Authentication Bypass)

**Təsirlənən endpoint:** `POST /rest/user/login`

Login formunun `email` sahəsinə daxil edilən məlumat birbaşa SQL
sorğusuna əlavə olunduğundan SQL Injection zəifliyi yaranır.

**Sınaq payload-u:**

``` text
Email: ' OR 1=1--
Password: x
```

Sorğu göndərildikdə server `200 OK` cavabı və etibarlı JWT token
qaytarmışdır. Cavabda `admin@juice-sh.op` hesabının görünməsi şifrə
yoxlanılmadan admin hesabına giriş əldə edildiyini göstərmişdir.

**Risk:** Şifrəni bilmədən admin daxil olmaqla istifadəçi hesabına giriş
əldə etmək mümkündür.

**CVSS v3.1:** 9.1 (Critical)

**OWASP Top 10 (2021):** A03:2021 -- Injection

**Bərpa:** Dəyərlər SQL sorğusunun mətninə birbaşa əlavə edilməməli,
parametrləşdirilmiş sorğu (parameterized query / prepared statement)
vasitəsilə ayrıca göndərilməlidir. Hesabatda Sequelize üçün düzəldilmiş
kod nümunəsi təqdim edilmişdir.

### 2. Weak Password Hashing (Unsalted MD5)

Tətbiq istifadəçi şifrələrini açıq mətn şəklində saxlamır, lakin duzsuz
MD5 alqoritmi ilə hash edir. MD5 köhnəlmiş və sürətli alqoritm
olduğundan brute-force və hazır hash lüğətləri ilə hücumlara açıqdır.

**Sübut:** Test üçün `aysel@test.com` istifadəçisi yaradılmış, SQLite
verilənlər bazasından password dəyəri əldə edilmişdir:

``` text
51fa5f42a4dc2821930a0a9196a59959
```

Hash CrackStation vasitəsilə yoxlanılmış və `ays123` şifrəsinə uyğun
olduğu müəyyən edilmişdir.

**Risk:** Verilənlər bazası sızdığı halda istifadəçi şifrələri bərpa
oluna bilər. Eyni şifrəni istifadə edən fərqli istifadəçilərin hash-ləri
də eyni olacaq.

**CVSS v3.1:** 4.4 (Medium)

**OWASP Top 10 (2021):** A02:2021 -- Cryptographic Failures

**Bərpa:** MD5 əvəzinə şifrələrin saxlanması üçün nəzərdə tutulmuş
bcrypt, Argon2 və ya scrypt alqoritmlərindən istifadə olunmalıdır.
Hesabatda bcrypt ilə düzəldilmiş kod nümunəsi təqdim edilmişdir.

### 3. Missing Brute-force Protection

Login sistemində təkrarlanan uğursuz giriş cəhdlərinə qarşı effektiv
məhdudiyyət, gecikmə və ya əlavə yoxlama mexanizmi müşahidə
edilməmişdir.

**Risk:** Avtomatlaşdırılmış şifrə təxmin etmə və dictionary hücumları
asanlaşır. Xüsusilə admin kimi yüksək imtiyazlı hesablar üçün hesabın
ələ keçirilməsi riski yaranır.

**CVSS v3.1:** 5.3 (Medium)

**OWASP Top 10 (2021):** A07:2021 -- Identification and Authentication
Failures

**Bərpa:** Çoxqatlı müdafiə tətbiq olunmalıdır. Hesabatda IP və hesab
üzrə ayrıca rate limiting nümunəsi verilmişdir.

## Düşünmə hissəsi

**Sual:** Hücumçu dəqiqədə 1000 şifrə yoxlamağa çalışır, lakin real
istifadəçi şifrəsini iki dəfə səhv yazanda bloklanmamalıdır. Bunu necə
həll edərik?

Bu tapşırığın həlli tək bir mexanizmlə deyil, bir-birini tamamlayan bir
neçə qatın birləşməsi ilə mümkündür. Əsas prinsip budur: nə yalnız
IP-ni, nə də yalnız hesabı bloklamaq kifayət etmir --- hər ikisinin öz
çatışmazlıqları var.

### Niyə tək bir mexanizm kifayət etmir?

-   **Yalnız IP-ni bloklamaq:** Hücumçu VPN, proxy və ya botnet istifadə
    edərək IP-ni dəyişə və müdafiəni yan keçə bilər.
-   **Yalnız hesabı bloklamaq:** Hücumçu bilərəkdən qurbanın hesabını
    bir neçə səhv cəhdlə kilidləyərək əsl istifadəçini sistemdən
    kənarlaşdıra bilər. Bu, Denial of Service formasıdır.

### Təklif olunan çoxqatlı yanaşma

**1. Hesab + IP üzrə uğursuz cəhd sayğacı (progressive tracking)**

Hər uğursuz login cəhdi həm hesab (email), həm də göndərən IP üzrə
ayrıca, qısa müddətli yaddaşda (məsələn Redis, TTL ilə) qeyd olunur. Bu,
sayğacın avtomatik unudulmasını (məsələn, 15 dəqiqədən sonra
sıfırlanmasını) təmin edir ki, real istifadəçi uzunmüddətli
cəzalanmasın.

**2. Mütərəqqi gecikmə (progressive delay / exponential backoff)**

İlk 1--2 səhv cəhddə heç bir gecikmə olmamalıdır. Bu, real istifadəçinin
adi səhv yazma hallarını sərbəst buraxır. 3-cü cəhddən etibarən server
cavabını qəsdən gecikdirməyə başlayır (məsələn, 1s → 2s → 4s → 8s).
İnsan üçün bu gecikmə hiss olunmur, lakin avtomatlaşdırılmış skript üçün
dəqiqədə 1000 cəhd fiziki olaraq mümkünsüz olur.

**3. CAPTCHA (müəyyən həddən sonra)**

Məsələn, 5-ci uğursuz cəhddən sonra CAPTCHA tələb olunur. Bu,
avtomatlaşdırılmış skriptləri demək olar ki, tam dayandırır, real
istifadəçi üçün isə yalnız əlavə bir addımdır, bloklanma deyil.

**4. Müvəqqəti hesab kilidlənməsi (temporary soft lockout)**

10--15 uğursuz cəhddən sonra hesaba qısa müddətli (məsələn, 15--30
dəqiqə) giriş məhdudlaşdırılır. Bu, avtomatik aradan qalxan və inzibatçı
müdaxiləsi tələb etməyən "soft" lockout olmalıdır. Əks halda, bu
mexanizm özü DoS vasitəsinə çevrilə bilər.

**5. Çoxfaktorlu autentifikasiya (MFA)**

Şifrə tapılsa belə, əlavə təsdiq addımı (SMS kodu, autentifikasiya
tətbiqi) tələb olunması hesabın tam ələ keçirilməsinin qarşısını alır.
Bu, brute-force hücumunun uğur ehtimalını əlavə bir qat daha azaldır.

**6. Monitorinq və xəbərdarlıq (logging & alerting)**

Qısa müddətdə çoxsaylı uğursuz cəhdlər (xüsusilə fərqli hesablara qarşı
eyni IP-dən və ya credential stuffing nümunəsi) SIEM və ya loglama
sisteminə yazılmalı və təhlükəsizlik komandasına real vaxt xəbərdarlığı
göndərilməlidir ki, hücum erkən aşkarlansın.

### Nəticə

Real istifadəçi şifrəsini 1--2 dəfə səhv yazanda heç bir maneə ilə
qarşılaşmır: gecikmə, CAPTCHA və kilidlənmə tətbiq olunmur. Lakin
hücumçu dəqiqədə 1000 cəhd göndərməyə çalışanda artan gecikmə, CAPTCHA
və müvəqqəti kilidlənmənin birləşməsi onun real sürətini dəqiqədə bir
neçə cəhdə qədər aşağı salır. Bu da brute-force hücumunu praktiki
baxımdan mənasız edir.

## İstifadə olunan texnologiyalar

-   OWASP Juice Shop
-   Docker
-   Buraxılış və sorğuların izlənməsi üçün brauzerin Network paneli
-   SQLite
-   CrackStation
-   Sequelize
-   bcrypt
-   Express rate limit

## Nəticə

Bu təhlükəsizlik yoxlaması zamanı OWASP Juice Shop tətbiqinin login
sistemində üç zəiflik aşkarlanmış və sübutlanmışdır: SQL Injection
vasitəsilə autentifikasiyanın tam yan keçilə bilməsi (Critical),
şifrələrin zəif və duzsuz MD5 alqoritmi ilə saxlanılması (Medium) və
brute-force hücumlarına qarşı müdafiənin olmaması (Medium).

Bu üç zəiflik bir-birini gücləndirən zəncir təşkil edir. SQL Injection
vasitəsilə verilənlər bazasına çıxış əldə edilməsi zəif hash alqoritmi
sayəsində istifadəçi şifrələrinin bərpasına imkan yarada bilər.
Brute-force müdafiəsinin olmaması isə şifrə təxmin etmə yolu ilə
hesabların ələ keçirilməsini asanlaşdırır.

Təklif olunan həll yolları --- parametrləşdirilmiş sorğular, müasir hash
alqoritmləri (bcrypt/Argon2) və çoxqatlı brute-force müdafiəsi --- bu
zəiflikləri aradan qaldırmağa yönəlib.

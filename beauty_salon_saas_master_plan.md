# BEAUTY SALON SAAS - MASTER PLAN

## 1. ÜRÜN VİZYONU & TİCARİ STRATEJİ

Amaç: Güzellik salonları ve kuaförler için modern, temalı, çok kiracılı (multi-tenant) randevu ve işletme yönetim sistemi geliştirmek.

Hedef: 
- SaaS modeliyle satılabilir ürün
- White-label tema desteği
- Ölçeklenebilir mimari
- Abonelik tabanlı gelir modeli

### 1.1 Müşteri Edinme Kanalları (Growth Hooks)
Sistemin en değerli noktası salon sahibine iş getirmesi olmalıdır:
- **Instagram / Facebook Book Now Butonu Entegrasyonu** ve **Google My Business Booking Link** özellikleri ürünün en büyük satış argümanı olacaktır.

---

## 2. TEKNOLOJİ MİMARİSİ

### Frontend
- Next.js (TypeScript)
- TailwindCSS
- TanStack Query
- Zod Validation
- Framer Motion
- UI Bileşenleri (Örn: shadcn/ui)
- date-fns
  
### Backend
- NestJS
- Prisma ORM
- PostgreSQL
- JWT Authentication
- Role-Based Access Control (RBAC)
- date-fns

### Desktop
- Electron (Web panel wrapper)

### Cache, Queue & Storage
- Redis & BullMQ
- AWS S3 / Cloudflare R2 / Supabase Storage (Salon logoları, müşteri öncesi/sonrası resimleri vb. medyalar için)

### Hosting
- Docker
- VPS / Cloud (AWS, DigitalOcean)
- Nginx reverse proxy

---

## 3. MULTI-TENANT MİMARİ & VERİ İZOLASYONU

Her tabloda `salon_id` bulunur.

**Veri İzolasyonu (Multitenancy Security):**
PostgreSQL tarafında Row Level Security (RLS) kullanılmalı veya Prisma seviyesinde global bir middleware/extension ile `salon_id` filtresinin her sorguya otomatik eklenmesi garanti altına alınmalıdır.

Subdomain yapısı: `salonadi.platformadi.com`
Premium pakette: Custom domain desteği

---

## 4. VERİTABANI TASARIMI

### salons
- id
- name
- subscription_plan
- is_active
- created_at

### salon_settings
- salon_id
- primary_color
- secondary_color
- logo_url
- font_family
- border_radius
- dark_mode_enabled

### users
- id
- salon_id
- role (owner, employee, customer, guest)
- name
- phone
- email
- password
- is_verified

### employees
- id
- user_id
- permissions (JSON)

### services
- id
- salon_id
- name
- duration
- price
- is_active

### working_hours
- salon_id
- day_of_week
- start_time
- end_time
- is_special_day
- special_date

### appointments
- id
- salon_id
- customer_id
- employee_id
- status (pending, approved, cancelled, completed)
- start_at
- end_at
- tracking_code
- cancelled_reason
- updated_by
- created_at

*(Performans Notu: Tarih aralıklarıyla veritabanında doğru Index'lerin oluşturulması şarttır. `CREATE INDEX idx_appointments_date ON appointments (salon_id, start_at, end_at);`)*

### appointment_services
- id
- appointment_id
- service_id
- price_at_time
- duration_at_time

### payments
- id
- appointment_id
- total_price
- payment_method (Online, Kredi Kartı, Nakit vs.)
- created_by

### notifications
- id
- salon_id
- type (sms, email, in_app, whatsapp)
- payload (JSON)
- status

### audit_logs
- id
- salon_id
- user_id
- action
- entity
- entity_id
- created_at

---

## 5. RANDEVU MOTORU

**Adımlar:**
1. Müşteri hizmet seçer
2. Gün ve saat seçer
3. Sistem sadece çalışma saatini kontrol eder
4. Randevu sırasında "Kredi kartı ile %20 kapora" opsiyonu sunularak (No-Show engellemek adına) tahsilat yapılabilir.
5. Takip numarası üretilir
6. Randevu "pending" olarak kaydedilir ve onay/blokaj sürecine girer.
7. Bildirim gönderilir

**Çakışma Yönetimi (Concurrency Control):**
Rezervasyon başladığı an (ödeme veya onay adımındayken) takvimde 5 dakikalık geçici bir "blokaj (lock)" oluşturmak için Redis tabanlı bir locking mekanizması veya PostgreSQL transaction izolasyonları (Pessimistic Locking) kullanılmalıdır.

**Onay aşamasında:**
- Çalışan atanır
- Çakışma kontrolü yapılır (Uyarı verilir)
- Onaylanırsa status = approved

**Tamamlama:**
- Hizmetler düzenlenebilir
- Ek hizmet eklenebilir
- Ödeme (Kalan Tutar) kaydedilir
- status = completed

---

## 6. TEMA SİSTEMİ

CSS Variables yaklaşımı:
` :root { --primary-color: #C2185B; --border-radius: 12px; } `

Her salon kendi tema ayarına sahiptir. White-label görünüm desteklenir.

---

## 7. YETKİ SİSTEMİ

RBAC + Permission Bazlı

Örnek izinler: 
- can_cancel_appointment
- can_edit_appointment
- can_view_reports
- can_manage_employees

---

## 8. PAKETLEME VE ABONELİK SİSTEMİ (Gelir Optimizasyonu)

### Basic
- 2 çalışan
- Randevu sistemi
- Tema yok

### Pro
- Sınırsız çalışan
- Tema özelleştirme
- SMS ve WhatsApp Text bildirimleri

### Premium
- Custom domain
- AI destekli WhatsApp Botu ile Randevu Alma
- Gelişmiş raporlama

---

## 9. DETAYLI VE ÇEVİK YOL HARİTASI (Agile Master Roadmap)

### Faz 0: Temel Atma ve DevOps (Hafta 1-2)
- GitHub/GitLab reposunun Turborepo/Nx ile Monorepo (Frontend + Backend ortak cüzdan) olarak kurulması.
- Docker ortamlarının (`docker-compose`) tek tuşla kalkacak hale getirilmesi.
- Prisma şemasının oluşturulması (Storage ve Ödeme ekleri ile).
- Lint, Prettier ve Husbandry hook'larının kurulması.

### Faz 1: Çekirdek Sistem (MVP) (Hafta 3-8)
- Super Admin: SaaS yönetimi ve tenant tanımı.
- Tenant Authentication (JWT, NextAuth).
- Katalog & Personel: Hizmet/Personel girişleri.
- Randevu Engine (V1): Çalışma saati bazlı, basit form ile randevu alma.
- Takvim Görünümü: React Big Calendar / FullCalendar.
*(Faz 1 sonunda 5 pilot salona sistemi kullandırarak canlı veri ile stres testi yapılmalıdır.)*

### Faz 2: Karlılık ve Ciro Artırıcı Özellikler (Hafta 9-12)
- Ödeme ve Kapora Sistemi (Iyzico / Stripe).
- B2C Randevu Portalı (Tema V1).
- İletişim/Bildirimler: BullMQ ile SMS/E-posta kuyruğu.
- Kurallar & Yetkiler (RBAC ince ayarları).

### Faz 3: SaaS Gelir Mekanizması ve Büyüme (Hafta 13-16)
- Abonelik Modülü (Billing Engine) - Salonlardan periyodik tahsilat.
- Custom Domain (White-label) otomasyonu.
- Temel Finansal Raporlar ve İstatistik grafikleri.
- Audit Logging.

### Faz 4: Pazarlama, Retansiyon ve İleri Seviye (Gelecek Vizyonu)
- Meta Cloud API ile WhatsApp Entegrasyonu.
- Kampanya ve Promosyon Modülü (Yield Management).
- Müşteri Sadakati (CRM).
- Gelişmiş Kasa Modülü (POS).

---

## 10. GELİR MODELİ & ÖDEME ALTYAPISI

- Aylık abonelik (SaaS Tahsilatı)
- Yıllık abonelik (indirimli)
- SMS / WhatsApp paketi ek satışı
- Müşteriden Alınan Kaporalar (Pazaryeri modelinde komisyon keserek veya direkt salona aktararak - Iyzico Pazaryeri/Stripe Connect vb.)

---

## 11. GÜVENLİK VE RİSKLER (ÖNLEMLER)

- **JWT Authentication ve OTP doğrulama**
- **Rate limiting ve KVKK/GDPR uyumluluğu**

### Mimari Riskler ve Çözümleri:
1. **Vendor Lock-in (Vercel/AWS Bağımlılığı):**
   Next.js tarafında Vercel kullanmak ilk başta hızlıdır, ancak çok büyüdüğünde trafik ve "Serverless Function" maliyetleri artacaktır. Mimari ilk günden standart bir VPS uzerinde (Docker ve Node.js runtime) çalışabilecek şekilde dizayn edilmeli (Örneğin standalone Next.js build kullanılarak Node.js pod'larında çalıştırılması).

2. **Önyüz (Frontend) Çokluğu:**
   Hem SaaS yönetim paneli (Super Admin), hem Salon Paneli, hem de Müşteri Randevu ekranı olacak. Kodu tekrar etmemek için Tailwind ve UI bileşenlerini (Örn: shadcn/ui) bir npm paketi veya Turborepo "packages/ui" dizini olarak tüm projelere ortak servis etmelisiniz.

3. **Performans Sorunları:**
   "Takvim" modülü çok yoğun veri okuma gerektirir (Tüm randevuları çek). Tarih aralıklarıyla (`start_at` ve `end_at`) veritabanında doğru Index'lerin oluşturulması şarttır.
   `CREATE INDEX idx_appointments_date ON appointments (salon_id, start_at, end_at);`

---

## 12. PAZARA ÇIKIŞ STRATEJİSİ

1. 5 pilot salon ile beta testi.
2. Referans sayfası oluşturma.
3. Sosyal medya reklamları (Instagram / FB Booking butonları vurgulanarak).
4. Demo booking sayfası.
5. Ücretsiz 14 gün deneme süreci.

---

# SONUÇ

Bu sistem doğru mimari ile kurulduğunda:
- Kesintisiz gelir üreten bir SaaS'a dönüşebilir.
- Franchise zincirlerine satılabilir.
- Global pazara açılabilir (Dil ve timezone destekleri ile).
- White-label çözüm olabilir.

Bu doküman, teknik ve ticari optimizasyonları yapılmış, ölçeklenebilir ürünün temel blueprint'idir.

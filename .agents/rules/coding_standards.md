# Beauty Salon SaaS - Proje Kodlama Standartları (Antigravity Rules)

Bu doküman, Beauty Salon SaaS projesinde yapay zeka ajanının (Antigravity) ve diğer geliştiricilerin uyması zorunlu olan temel kodlama ve mimari kurallarını içerir. `beauty_salon_saas_master_plan.md` dosyası baz alınarak oluşturulmuştur.

## 1. Temel Kurallar ve Mimari (Core Principles)
* **Single Responsibility Principle (SRP):** Bir fonksiyon veya sınıf **yalnızca tek bir işlem** yapmalıdır. Farklı sorumluluklar birbirine karıştırılmamalıdır.
* **Don't Repeat Yourself (DRY):** Aynı işi yapan kod blokları veya fonksiyonlar **kesinlikle tekrar yazılmayacaktır**. Ortak mantıklar yardımcı (utils) veya paylaşılan (shared) modüllere taşınmalıdır.
* **Modüler Mimari:** Projenin karmaşıklığını yönetmek için kod blokları her zaman küçük, test edilebilir ve mantıksal modüller (monorepo/packages/apps mantığında) halinde ayrıştırılacaktır.
* **Nesne Tabanlı Programlama (OOP):** Nesne tabanlı programlama prensipleri uygulanacaktır (Interface, class tabanlı servisler, encapsulation ve polymorphism gibi yapılar özellikle NestJS tarafında aktif şekilde kullanılacaktır).

## 2. TypeScript ve Tip Güvenliği
* **Zorunlu TypeScript:** Tüm projede istisnasız dil TypeScript'tir.
* **`any` Kullanımı Yasaktır:** Projede hiçbir değişken, parametre veya dönüş tipi için `any` **kullanılmayacaktır**. Tip bilinmiyorsa `unknown` kullanılmalı ve type-guard ile daraltılmalıdır.
* **Geri Dönüş Tipleri (Return Types):** Tüm fonksiyonların, metotların, hook'ların ve API uç noktalarının geri dönüş tipleri **açık bir şekilde yazılmak zorundadır**.
  
  ```typescript
  // ❌ YANLIŞ: Geri dönüş tipi belirsiz
  const calculateTotal = (price: number, tax: number) => {
    return price + tax;
  };

  // ✅ DOĞRU: Geri dönüş tipi net belirtilmiştir
  const calculateTotal = (price: number, tax: number): number => {
    return price + tax;
  };
  ```

## 3. İsimlendirme, Yorumlar ve Global Kurallar
* **Kod İsimlendirmeleri (İngilizce):** Sınıf, değişken, sabit, ve fonksiyon isimleri her zaman **İngilizce** olacaktır (Örn: `SalonService`, `getAppointments`).
* **Dosya İsimlendirmeleri:** Projedeki tüm dosya isimleri belli bir standarta (**kebab-case**) bağlı kalmak zorundadır. Farklı dosya isimlendirme senaryolarına (PascalCase vb.) projenin kök yapısında izin verilmeyecektir. Örnek: `user-profile.component.tsx`, `appointment.service.ts`.
* **Dokümantasyon (Türkçe):** Fonksiyonların, sınıfların ve karmaşık algoritmaların ne iş yaptığını anlatan bütün açıklamalar ve JSDoc yorumları **Türkçe** olarak yazılacaktır.
* **Multi-Tenant Uyumu:** Veritabanına veri yazarken veya veri okurken (Prisma & PostgreSQL), sorgular her zaman `salon_id` dikkate alınarak gerçekleştirilecek, tenant izolasyonu riske atılmayacaktır.

---
> **Antigravity Ajanı İçin Öz Kontrol (Self-Check) Listesi:**
> Kod yazarken veya düzenlerken aşağıdaki maddeleri doğrula:
> - [ ] Fonksiyon/metod sadece tek bir iş mi yapıyor?
> - [ ] Aynı kodu daha önce yazdım mı? Yazdıysam ortaklaştır.
> - [ ] `any` kullandım mı? Evetse hemen düzelt.
> - [ ] Yazdığım fonksiyonun geri dönüş tipini belirttim mi?
> - [ ] Kod Nesne Tabanlı Programlama prensiplerine ve projenin genel Modüler/Katmanlı mimarisine uyuyor mu?

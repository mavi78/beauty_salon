---
description: Kullanıcının ham fikirlerini profesyonel, optimize edilmiş promptlara dönüştüren ve çift onaylı implementasyon akışı sunan geliştirici workflow.
---

# 🎯 Prompt Geliştirici & İmplementasyon Workflow

Bu workflow, kullanıcının verdiği ham veya taslak prompt'u analiz eder, proje bağlamıyla birleştirir, profesyonel bir prompt üretir ve **kullanıcı onayı aldıktan sonra** kodlamaya geçer.

> **Temel Felsefe:** Hiçbir kod yazılmadan önce iki onay kapısından geçilir — birincisi prompt onayı, ikincisi implementasyon planı onayı.

---

## Adım 1: Ham Prompt'u Al ve Proje Bağlamını Analiz Et

Kullanıcının verdiği ham prompt'u oku. Aşağıdaki iki katmanlı analizi **zihinsel olarak** uygula (kullanıcıya gösterme):

### A) Prompt Kalite Kontrolü

- **Amaç** net mi? (Ne yapılmak isteniyor?)
- **Hedef kitle / persona** belirtilmiş mi?
- **Çıktı formatı** tanımlı mı? (liste, paragraf, tablo, kod, UI bileşeni vb.)
- **Kapsam / sınırlar** var mı? (Ne dahil, ne hariç?)
- **Ton ve stil** belirli mi? (resmi, samimi, teknik vb.)
- **Bağlam** yeterli mi? (Arka plan bilgisi var mı?)

### B) Proje Bağlam Kontrolü

- Mevcut **master plan** ile uyumlu mu?
- Projenin **teknoloji stack**'i (Next.js, NestJS, Prisma, TailwindCSS vb.) dikkate alınmış mı?
- Mevcut **dosya/dizin yapısı** incelendi mi? (Etkilenecek dosyalar belirlenmeli)
- **Breaking change** riski var mı?
- Projenin hangi **fazına** (Faz 0-4) ait bir istek bu?

---

## Adım 2: Netleştirme Soruları Sor (Gerekirse)

Analiz sonucunda eksik veya belirsiz nokta varsa, kullanıcıya **en fazla 3-5 kısa ve net soru** sor.

**Kurallar:**

- Sadece kritik eksiklikleri sor, gereksiz soru sorma.
- Soruları numaralı liste olarak sun.
- Her soru tek satır olsun.
- Varsa, önerilen seçenekleri parantez içinde belirt.
- Eğer prompt zaten yeterince net ise → bu adımı atla, doğrudan Adım 3'e geç.

**Örnek sorular:**

1. Bu özellik hangi kullanıcı rolüne yönelik? (owner, employee, customer)
2. Çıktı formatı ne olmalı? (API endpoint, UI bileşeni, veritabanı migration, tam modül)
3. Bu özellik master plan'daki hangi faza ait? (Faz 1 MVP mi, yoksa Faz 2+ mı?)

---

## Adım 3: Geliştirilmiş Prompt'u Üret ve Sun

Kullanıcının cevaplarını, orijinal prompt'u ve proje bağlamını birleştirerek **geliştirilmiş prompt**'u oluştur.

**Prompt yapısı şu sırayı takip etmeli:**

```
1. ROL        → Kime hitap ediyorsun (persona tanımı)
2. GÖREV      → Ne yapılacak (ana talimat)
3. BAĞLAM     → Proje bilgisi + arka plan (master plan referansı dahil)
4. TEKNOLOJİ  → Kullanılacak stack ve araçlar
5. FORMAT     → Çıktı formatı ve yapısı
6. KISITLAR   → Sınırlar, kaçınılacaklar, uyulacak kurallar
7. KABUL KRİTERLERİ → Bu prompt'un başarılı sayılması için neler olmalı
8. ÖRNEKLER   → Girdi/Çıktı örnekleri (varsa)
```

**Kurallar:**

- Prompt'u markdown code block içinde sun.
- Gereksiz tekrar ve dolgu cümle kullanma.
- Açık, ölçülebilir ve test edilebilir talimatlar yaz.
- Token verimliliği için kısa ve öz tut ama anlam kaybetme.
- Proje kodlama standartlarını prompt'a dahil et:
  - Değişken/fonksiyon/sınıf isimleri → **İngilizce**
  - Kod yorumları ve JSDoc → **Türkçe**
  - `any` tipi kullanımından kaçınılmalı
  - Fonksiyonlar maks. 50 satır

**İsteğe bağlı:** Kullanıcı isterse aynı amaç için **2 farklı yaklaşım/varyasyon** sunulabilir.

---

## Adım 4: ✅ Prompt Onayı (İlk Onay Kapısı)

Prompt'u sunduktan sonra kullanıcıya açıkça sor:

> **Bu prompt ihtiyacını karşılıyor mu?**
>
> - ✅ Onayla → Adım 5'e geç
> - 🔄 Revizyon iste → Geri bildirimi al, prompt'u güncelle, tekrar sun
> - ❌ İptal → Workflow sonlanır

**Bu adım geçilmeden kesinlikle kod yazılmaz.**

---

## Adım 5: İmplementasyon Planı Oluştur

Onaylanan prompt doğrultusunda, kodlama öncesi detaylı bir **implementasyon planı** hazırla.

**Plan şu bilgileri içermeli:**

### A) Etki Analizi

| Bilgi                     | Detay                                          |
| ------------------------- | ---------------------------------------------- |
| **Etkilenen dosyalar**    | Değişecek/oluşturulacak dosyaların tam listesi |
| **Yeni bağımlılıklar**    | Eklenecek npm paketleri (varsa)                |
| **Breaking change riski** | Var/Yok + açıklama                             |
| **Tahmini iş büyüklüğü**  | Küçük / Orta / Büyük                           |

### B) Dosya Bazlı Değişiklik Planı

Her dosya için yapılacak değişikliği kısaca açıkla:

```
📁 dosya/yolu/dosya.ts
   └─ [YENİ | GÜNCELLEME | SİLME] → Kısa açıklama

📁 başka/dosya.ts
   └─ [GÜNCELLEME] → Kısa açıklama
```

### C) Uygulama Sırası

Dosyaların hangi sırayla kodlanacağını belirt (bağımlılık sırasına göre).

### D) Test Stratejisi

Yapılan değişikliklerin nasıl doğrulanacağını kısaca açıkla.

---

## Adım 6: ✅ İmplementasyon Onayı (İkinci Onay Kapısı)

İmplementasyon planını sunduktan sonra kullanıcıya açıkça sor:

> **Bu implementasyon planını onaylıyor musun?**
>
> - ✅ Onayla → Adım 7'ye geç (kodlamaya başla)
> - 🔄 Düzenleme iste → Planı güncelle, tekrar sun
> - ❌ İptal → Workflow sonlanır

**Bu adım geçilmeden kesinlikle kod yazılmaz.**

---

## Adım 7: Kodlama

Onaylanan implementasyon planına sadık kalarak kodlamayı gerçekleştir.

**Kodlama kuralları:**

- Plandaki **uygulama sırasını** takip et.
- Projenin mevcut **mimari ve stil** kurallarına uy.
- Her dosya değişikliği sonrası kısa bir açıklama yaz.
- İsimlendirme: Sınıf, değişken, fonksiyon → **İngilizce**
- Kod yorumları ve JSDoc blokları → **Türkçe**
- `any` tipinden kaçın, tip güvenliğini koru.
- Fonksiyonları maks. **50 satır** tut.
- `.env` veya API anahtarlarını asla hardcode yapma.
- Yeni paket eklemeden önce kullanıcıdan onay al.
- Terminal komutlarını çalıştırmadan önce kullanıcıya göster ve onay al.

**Kodlama tamamlandığında:**

> Tüm değişiklikler tamamlandı. Test etmeni öneriyorum. Sorun veya ekleme yapmak istersen söyle.

---

## Hızlı Referans

### İyi Prompt Prensipleri

| Prensip               | Açıklama                                                               |
| --------------------- | ---------------------------------------------------------------------- |
| **Spesifik ol**       | "İyi bir metin yaz" ❌ → "200 kelimelik SEO uyumlu blog girişi yaz" ✅ |
| **Rol ata**           | "Sen deneyimli bir NestJS backend geliştiricisisin..."                 |
| **Format belirt**     | "Cevabı 5 maddelik liste olarak ver"                                   |
| **Negatif talimat**   | "Teknik jargon kullanma", "`any` tipi kullanma"                        |
| **Örnek ver**         | Girdi/Çıktı çifti ile beklentiyi netleştir                             |
| **Kabul kriteri koy** | "Başarılı = tüm testler geçiyor + TypeScript hatası yok"               |

### Proje Teknoloji Stack Referansı

| Katman          | Teknoloji                                                                        |
| --------------- | -------------------------------------------------------------------------------- |
| **Frontend**    | Next.js (TypeScript), TailwindCSS, TanStack Query, Zod, Framer Motion, shadcn/ui |
| **Backend**     | NestJS, Prisma ORM, PostgreSQL, JWT Auth, RBAC                                   |
| **Cache/Queue** | Redis, BullMQ                                                                    |
| **Storage**     | AWS S3 / Cloudflare R2 / Supabase Storage                                        |
| **Desktop**     | Electron                                                                         |
| **DevOps**      | Docker, Nginx, Turborepo/Monorepo                                                |

### Workflow Akış Özeti

```
Ham Prompt → Analiz → [Sorular?] → Gelişmiş Prompt
                                        │
                                   ✅ ONAY 1
                                        │
                                İmplementasyon Planı
                                        │
                                   ✅ ONAY 2
                                        │
                                     Kodlama
```

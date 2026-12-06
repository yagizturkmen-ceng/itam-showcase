# ITAM — IT Asset Management

**Kurumsal BT varlık, lisans ve destek talebi yönetim sistemi**

![Vue](https://img.shields.io/badge/Vue-3.5-42b883?logo=vuedotjs&logoColor=white)
![Vuetify](https://img.shields.io/badge/Vuetify-3-1867C0?logo=vuetify&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express-339933?logo=nodedotjs&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?logo=jsonwebtokens&logoColor=white)
![Source](https://img.shields.io/badge/source-private-lightgrey)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-red)

ITAM, bir BT departmanının donanım envanterini, yazılım lisanslarını, OT (operasyonel teknoloji) cihazlarını, çalışan zimmetlerini ve destek taleplerini tek bir panelden yönetmesi için geliştirilmiş tam yığın (full-stack) bir web uygulamasıdır.

> Bu depo projenin **vitrin** sayfasıdır. Kaynak kodu özel bir depoda tutulmaktadır; inceleme talepleri için iletişime geçebilirsiniz.

---

## Ekran Görüntüleri

### Giriş ve Dashboard

| Giriş | Dashboard |
|---|---|
| ![Giriş ekranı](docs/screenshots/login.png) | ![Dashboard](docs/screenshots/dashboard.png) |

### Varlık ve Lisans Yönetimi

| Donanım Varlıkları | Yazılım Lisansları |
|---|---|
| ![Donanım varlıkları](docs/screenshots/assets.png) | ![Yazılım lisansları](docs/screenshots/licenses.png) |

### Helpdesk

![Helpdesk](docs/screenshots/helpdesk.png)

---

## Özellikler

**Varlık Yönetimi**
- Donanım envanteri: arama, filtreleme, sıralama, detay ve ekleme/düzenleme
- Yaşam döngüsü durumları: *Deployed, Ready, Pending, In Service, Disabled, Scrapped*
- Kategori ve model yönetimi, OT cihazları için ayrı envanter
- Çalışana zimmet ve yazdırılabilir zimmet formu

**Lisans ve Sarf Malzemesi**
- Lisans anahtarı, koltuk (seat) kullanımı ve abonelik takibi
- Süre sonu ve az kullanım uyarıları, sarf malzemesi stok takibi

**Çalışanlar ve Destek**
- Çalışan kayıtları, departman ve rol bilgileri
- Kanban görünümlü helpdesk: *Open → In Progress → Resolved*
- Profil üzerinden varlık ve yazılım geri alma (revoke)

**Raporlama ve Arayüz**
- Özet kartlar, durum grafikleri ve sistem uyarıları içeren dashboard
- Excel, PDF ve Word (.docx) dışa aktarma, Excel'den içe aktarma
- Açık / koyu / sistem teması, bildirim merkezi, global arama, denetim kaydı

**Güvenlik**
- JWT tabanlı kimlik doğrulama
- Rol tabanlı erişim (SuperAdmin / Admin)
- Sekme kapanınca temizlenen oturum yönetimi

---

## Mimari

```
┌──────────────────────┐        HTTP / JSON        ┌──────────────────────────┐
│   Frontend (SPA)     │  ───────────────────────▶ │   Backend (REST API)     │
│ Vue 3 · Vuetify ·    │   Authorization: Bearer   │ Node.js · Express ·      │
│ Pinia · Vue Router   │ ◀───────────────────────  │ JWT · generic CRUD       │
└──────────────────────┘                           └──────────────────────────┘
```

- **Frontend:** Bileşen tabanlı Vue 3 SPA, Pinia ile durum yönetimi, Axios API katmanı, lazy-loaded rotalar
- **Backend:** Kaynak bazlı REST endpoint'leri (`assets`, `licenses`, `consumables`, `users`, `tickets`, `reports`, `settings`, `profile`, `notifications`), JWT middleware, merkezi hata yönetimi
- **Geliştirme süreci:** İlk sürüm React + TypeScript ile yazıldı, ardından Vue 3 + Vuetify'a taşınıp Node.js API ile tam yığın hale getirildi

---

## Teknolojiler

| Katman | Teknolojiler |
|---|---|
| Frontend | Vue 3, Vuetify 3, Pinia, Vue Router, Axios, Vite |
| İlk sürüm | React 19, TypeScript, Vite |
| Backend | Node.js, Express, JSON Web Token, CORS, Morgan |
| Dışa aktarma | docx, SheetJS (xlsx), yazdırma tabanlı PDF |

---

## Geliştirici

**Yağız Türkmen** — Bilgisayar Mühendisliği, Beykent Üniversitesi
GitHub: [@yagizturkmen-ceng](https://github.com/yagizturkmen-ceng)

---

## Lisans

Telif hakkı (c) 2026 Yağız Türkmen. **Tüm hakları saklıdır.**

Bu depodaki görseller ve metinler yazılı izin olmadan kopyalanamaz, değiştirilemez veya dağıtılamaz. Ayrıntılar için [LICENSE](LICENSE) dosyasına bakın.

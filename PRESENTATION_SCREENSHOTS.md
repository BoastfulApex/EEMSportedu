# KpiSportedu — yillik taqdimot uchun skrinshot (rasm) qo'llanmasi

Bu hujjat loyihani taqdimotda ko'rsatish uchun **qaysi sahifa / ekrandan, qaysi rol bilan, nimani ko'rsatib** skrinshot olish kerakligini aytadi.
Domen: `https://kpi.sportedu.uz` (production). Quyidagi yo'llar shu domenga qo'shiladi.

---

## 0. Skrinshot olishdan oldin tayyorgarlik

1. **Real shaxsiy ma'lumotni yashiring.** F.I.Sh, telefon, Telegram ID, tinglovchi/xodim yuz rasmlari — taqdimotda ko'rsatilsa blur qiling yoki test hisoblardan foydalaning (`Test Kadr Admin`, `Test O'quv Admin`, `Monitoring Admin`).
2. **Ekran o'lchami:** brauzer 1920×1080, zoom 100%, yorug' (light) tema. Bitta uslub: hamma rasm bir xil o'lchamda bo'lsin.
3. **Bot skrinshotlari:** telefonda Telegram, tungi/kunduzgi rejim bir xil bo'lsin. Telefon holat satri (batareya, vaqt) toza bo'lsin.
4. **Ma'lumot to'la bo'lsin:** bo'sh jadval chiroyli chiqmaydi. Joriy oy uchun guruhlar, davomat, hodisalar to'ldirilgan holatda oling.
5. **Fayl nomi:** `NN_rol_sahifa.png` (masalan `07_edu_guruhlar.png`) — tartibni saqlaydi.

---

## 1. Umumiy ko'rinish (tizim nima qiladi)

| № | Nima ko'rsatiladi | Qayerdan | Izoh |
|---|---|---|---|
| 1.1 | Kirish sahifasi | `/login/` | Loyiha logotipi, "Biometrik Davomat" |
| 1.2 | Dashboard (bosh sahifa) | `/` | Umumiy statistika kartalari |
| 1.3 | Chap menyu (sidebar) rol bo'yicha | har qanday sahifa, chap panel | Rol farqini ko'rsatish: org_admin / HR / O'quv / Monitoring |

**Taqdimot slayd g'oyasi:** "3 ta foydalanuvchi guruhi — xodimlar, tinglovchilar, adminlar — bitta tizimda".

---

## 2. Telegram bot va Face ID (eng muhim, "wow" qismi)

Rasmlarni **telefonda** oling. Har biri alohida slayd bo'la oladi.

| № | Ekran | Qanday olinadi |
|---|---|---|
| 2.1 | Botga `/start` bosilgandagi menyu (xodim) | Xodim akkaunti bilan botni oching: `[🪪 Face ID] [📊 Hisobotlar]` |
| 2.2 | Botga `/start` (tinglovchi) | Tinglovchi akkaunti: asosiy inline klaviatura |
| 2.3 | Edu admin menyusi | Edu admin akkaunti: `[📋 Davomat] [👤 Ro'yxat] [🪪 Face ID] [📊 Hisobotlar]` |
| 2.4 | **Face ID WebApp — kirish** | Tugmani bosing: kamera oynasi, "🔓 Kirish", "Face ID orqali kirish" tugmasi |
| 2.5 | Jonlilik tekshiruvi | "👁 Ko'zingizni bir necha marta yuming…" yozuvi chiqqan paytda |
| 2.6 | Joylashuv aniqlanmoqda / yuborilmoqda | Yuklanish holati |
| 2.7 | **Muvaffaqiyatli natija** | "✅ Kirish qayd etildi: 08:42 — [lokatsiya]", "📍 Lokatsiyadan: N m" |
| 2.8 | **Rad etilgan holat (xato ko'rsatish)** | Lokatsiyadan uzoqda turib urining: "Siz «…» lokatsiyasiga yaqin emassiz" — xavfsizlikni ko'rsatadi |
| 2.9 | Chiqish (check-out) ekrani | `?action=check_out` — "Chiqish qayd etildi" |
| 2.10 | HR admin xabari (rasm bilan) | HR adminning Telegram'iga kelgan xabar: xodim, vaqt, lokatsiya, rasm |
| 2.11 | Xodimning o'z hisoboti | Botdagi "📊 Hisobotlar" natijasi |

WebApp manzillari (faqat Telegram ichida ochiladi):
- Xodim: `/web_app/`
- HR admin (xodim nomidan qayd): `/web_app/hr-admin/web-app/`
- Tinglovchi: `/students/web_app/`
- O'quv admin (tinglovchi nomidan qayd): `/students/edu-admin/web-app/`

**Slayd g'oyasi:** "Yuz + GPS + jonlilik: soxta davomat imkonsiz" — 2.4, 2.5, 2.7, 2.8 ni yonma-yon qo'ying.

---

## 3. HR admin paneli (xodimlar bo'limi)

Rol: `hr_admin` yoki `org_admin`.

| № | Sahifa | URL | Nimani ko'rsatish |
|---|---|---|---|
| 3.1 | Xodimlar ro'yxati | `/employees/` | Jadval, qidiruv, har qatorda 📷 tugma |
| 3.2 | Xodim qo'shish / tahrirlash | `/employees_create/`, `/employees/<id>` | Forma |
| 3.3 | **Kirish-chiqish nazorati** | `/attendance-events/` | Rasm miniaturasi, kirish/chiqish belgisi, vaqt, lokatsiya + masofa, kim tasdiqlagani. **Asosiy rasmlardan biri** |
| 3.4 | Rasmni kattalashtirish oynasi | `/attendance-events/` da rasm ustiga bosing | Modal oyna |
| 3.5 | Ish jadvallari | `/schedules/` | Shablonlar ro'yxati |
| 3.6 | Jadval shabloni | `/schedules/<id>/` | Hafta kunlari, soatlar, tushlik |
| 3.7 | Xodim kunlik kalendari | `/employees/<id>/calendar/` | Rangli kunlar, qo'shimcha smena |
| 3.8 | Dam olish kunlari | `/public-holidays/` | Bayramlar ro'yxati |
| 3.9 | Maosh sozlamalari | `/salaries/` | Soat va oylik |
| 3.10 | Hisobotlar sanasi tanlash | `/report/` | Sana oralig'i |
| 3.11 | **Xodimning kunlik hisoboti (rasm bilan)** | `/employees/<id>/report/` | Kirish/chiqish ustunlarida rasm miniaturasi + lokatsiya |
| 3.12 | Oylik umumiy hisobot | `/report/monthly/` | Jadval |
| 3.13 | Excel hisobot | `/report/download/` | Yuklangan Excel faylni ochib, ekran rasmini oling |

---

## 4. O'quv admin paneli (guruhlar va tinglovchilar)

Rol: `edu_admin` yoki `org_admin` (filial tanlangan holda).

| № | Sahifa | URL | Nimani ko'rsatish |
|---|---|---|---|
| 4.1 | **Guruhlar ro'yxati** | `/students/groups/` | Guruh, yo'nalish, tinglovchilar soni, "Lokatsiya biriktirilgan" belgisi. Yil/oy filtri bilan |
| 4.2 | **LMS'dan import oynasi** | `/students/groups/` → "LMS'dan import" | 2 qadamli modal: 1) Guruhlar, 2) Kunlik biriktiruvlar |
| 4.3 | Import natijasi xabari | import bosilgandan keyin | "N ta yangi guruh… M ta yangi yo'nalish yaratildi" |
| 4.4 | **LMS binolarni moslashtirish** | `/students/lms/location-matching/` | LMS binosi ↔ KPI lokatsiyasi, "Moslashtirilgan" belgilari |
| 4.5 | Yo'nalishlar | `/students/directions/` | Import orqali kelgan yo'nalishlar |
| 4.6 | Smenalar | `/students/smenas/` | Para vaqtlari |
| 4.7 | **Guruh dars jadvali (kalendar)** | `/students/groups/<id>/schedule/` | Har kun uchun smena va lokatsiya (yashil kataklar). Bitta guruh tanlang |
| 4.8 | Limit sanasi bannerlari | shu sahifada 🚩 tugmasi | "Limit hisoblash boshlanishi: DD.MM.YYYY dan…" |
| 4.9 | Guruh tinglovchilari | `/students/groups/<id>/students/` | Ro'yxat, tinglovchi rasmi (avatar), muqobil / masofaviy belgisi |
| 4.10 | Taklif havolalari | `/students/invites/` | Guruhga qo'shilish havolasi |
| 4.11 | Tinglovchilar hisoboti | `/students/reports/` | Hisobot |
| 4.12 | Telegram ID tozalash | `/students/telegram-reset/` | Ro'yxat |
| 4.13 | Lokatsiyalar (GPS) | `/superadmin/locations/` | Xarita nuqtalari / koordinata |

---

## 5. Monitoring bo'limi

Rol: `monitoring` yoki `org_admin`.

| № | Sahifa | URL | Nimani ko'rsatish |
|---|---|---|---|
| 5.1 | **Monitoring dashboard** | `/monitoring/` | Jami qoldirilgan soat (joriy oy), umumiy ko'rsatkichlar |
| 5.2 | Limit sozlamalari | `/monitoring/limit/` | Maksimal qoldirish soati |
| 5.3 | **Limitdan oshganlar** | `/monitoring/exceeded/` | Ikki bo'lim: 🔴 oshganlar / 🟡 qolganlar. Bu — "qaror qabul qilish" slaydi |
| 5.4 | Guruhlar ro'yxati | `/monitoring/groups/` | Guruh tanlash |
| 5.5 | **Guruh hisoboti** | `/monitoring/groups/<id>/report/` | Dars bo'yicha davomat jadvali, sinov kunlari (sariq, 🧪) |
| 5.6 | Guruh hisoboti Excel | `/monitoring/groups/<id>/report/export/` | Excel ko'rinishi |
| 5.7 | Tinglovchi batafsil hisoboti | `/monitoring/students/<id>/report/` | Bitta tinglovchi: kechikish, qoldirilgan paralar |
| 5.8 | Umumiy hisobotlar | `/monitoring/reports/` | Yo'nalish / guruh / oy bo'yicha filtrlar |

---

## 6. Tashkilot (superadmin / org_admin) paneli

Rol: `org_admin`. Sidebar'da "Tashkilot" bo'limi ko'rinadi (filial tanlanmagan "Superadmin" rejimi).

| № | Sahifa | URL | Nimani ko'rsatish |
|---|---|---|---|
| 6.1 | Filial tanlash menyusi | yuqori o'ng profil menyusi | "Filial tanlang" ro'yxati |
| 6.2 | Filiallar | `/superadmin/filials/` | Ro'yxat |
| 6.3 | Lokatsiyalar | `/superadmin/locations/` | GPS koordinatali joylar |
| 6.4 | Administratorlar | `/superadmin/admins/` | Rollar ro'yxati |
| 6.5 | Administrator yaratish | `/superadmin/admins/create/?role=edu_admin` | Rol tanlash |
| 6.6 | Taklif havolalari | `/superadmin/referral-links/` | Filial bo'yicha |
| 6.7 | Django admin: Kirish-chiqish hodisalari | `/admin/main/attendanceevent/` | Rasm miniaturasi, `person_type` filtri |
| 6.8 | Django admin: Integratsiya kalitlari | `/admin/superadmin/integrationclient/` | Faqat kalit prefiksi ko'rinadi (to'liq kalit saqlanmaydi) — xavfsizlik slaydi uchun |

---

## 7. LMS integratsiyasi (yangi — albatta ko'rsating)

Bu yil qo'shilgan eng muhim yangilik: o'quv jadvali tizimi (**SportEdu Jadval / LMS**) bilan ulanish.

| № | Ekran | Qayerdan | Izoh |
|---|---|---|---|
| 7.1 | Integratsiya sxemasi | **Rasm emas — chizma** (pastdagi 8-bo'limga qarang) | LMS ↔ KPI ma'lumot oqimi |
| 7.2 | LMS'dan guruhlar importi | 4.2 + 4.3 | Bir tugma = 18 guruh |
| 7.3 | LMS'dan kunlik biriktiruv importi | 4.2, 2-qadam | Yuzlab darsga smena va lokatsiya avtomatik |
| 7.4 | Natija: kalendar to'lgan | 4.7 | "Avval qo'lda kiritilar edi" — oldin/keyin taqqoslash |
| 7.5 | LMS jurnal sahifasi (davomat ko'rinishi) | LMS tizimining o'qituvchi jurnali | Faqat KPI'da "kelgan" tinglovchilar tanlanadi (LMS tomonidan olinadi) |
| 7.6 | API javobi namunasi | `GET /api/integration/attendance/?group_code=…&date=…` | Terminal yoki Postman skrinshoti, `checked_in: true/false` |

---

## 8. Chizma (diagramma) sifatida tayyorlanadigan slaydlar

Skrinshot emas, lekin taqdimotda shart. Figma / draw.io / PowerPoint SmartArt'da chizing:

1. **Umumiy arxitektura:** Telegram bot + WebApp ↔ Django (DRF) ↔ PostgreSQL; yon tomonda LMS.
2. **Davomat oqimi (kirish):** WebApp ochish → yuz + GPS → imzo tekshiruvi (Telegram `initData`) → yuz tanish → lokatsiya 150 m → yozuv → HR adminga xabar.
3. **Rollar xaritasi:** org_admin / hr_admin / edu_admin / monitoring / xodim / tinglovchi — kim nima qila oladi.
4. **Xavfsizlik qatlami:** initData HMAC imzosi, API kalitlar (hash), IP cheklov, throttling.
5. **Ma'lumot modeli:** `Attendance` (kunlik xulosa) + `AttendanceEvent` (har bir kirish/chiqish alohida, rasm va lokatsiya bilan).

---

## 9. Taqdimot tartibi bo'yicha tavsiya (slayd rejasi)

1. Muammo: qo'lda davomat, soxta kirish, nazoratsizlik → 1.1, 1.2
2. Yechim: Telegram + Face ID + GPS → 2.4, 2.5, 2.7, 2.8
3. Xodimlar nazorati (HR) → 3.3, 3.11
4. Tinglovchilar va o'quv jarayoni → 4.1, 4.7, 4.9
5. Monitoring va limit → 5.1, 5.3, 5.5
6. LMS integratsiyasi (yangilik) → 4.2, 4.4, 7.x
7. Xavfsizlik → 8-bo'limdagi 4-chizma, 2.8, 6.8
8. Natijalar / raqamlar → dashboard (1.2), monitoring dashboard (5.1)
9. Keyingi reja

---

## 10. Raqamlar (skrinshotdan tashqari, slaydga matn sifatida)

Taqdimotdan oldin bazadan aniq raqamlarni oling va slaydga yozing (taxmin yozmang):

- Xodimlar soni, tinglovchilar soni, guruhlar soni (joriy yil)
- Jami kirish/chiqish hodisalari (`AttendanceEvent` soni)
- Rasm bilan saqlangan hodisalar ulushi
- LMS'dan import qilingan guruh va dars soni (masalan: 18 guruh, 402 dars — sentabr 2026)
- Limitdan oshgan tinglovchilar soni (joriy oy)

Raqamni olish: Django admin (`/admin/`) yoki `python manage.py shell` orqali `Model.objects.count()`.

---

## 11. Yuborishdan oldingi tekshiruv ro'yxati

- [ ] Rasmlarda haqiqiy telefon raqamlar, Telegram ID, parol yo'q
- [ ] Yuz rasmlari blur qilingan yoki test akkaunt
- [ ] Barcha rasm bir xil tema va o'lchamda
- [ ] Har rasm tagida qisqa izoh (nima ko'rsatilayotgani)
- [ ] API kalit (to'liq) hech bir skrinshotda ko'rinmaydi
- [ ] `.env` mazmuni (bot tokeni, DB paroli) hech qayerda ko'rinmaydi

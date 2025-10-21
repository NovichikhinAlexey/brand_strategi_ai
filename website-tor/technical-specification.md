# Техническое задание на разработку сайта

> Статус: в разработке

## 1. Цели сайта

- [ ] Продажи (e-commerce / lead gen)
- [ ] Лиды (заявки, консультации)
- [ ] Подписки (SaaS)
- [ ] Инвесторы (привлечение финансирования)
- [ ] Комьюнити (формирование сообщества)
- [ ] Другое: _______

---

## 2. Информационная архитектура

### Основные разделы

- **Home** — главная страница
- **Product** — описание продукта/услуги
- **Solutions** — решения по сегментам
- **Case Studies** — кейсы и результаты клиентов
- **Pricing** — ценообразование
- **Blog/Resources** — блог, статьи, ресурсы
- **About** — о компании/команде
- **Contacts** — контакты, форма связи
- **Careers** — карьера (опционально)
- **Partners** — партнёры (опционально)
- **Investors** — для инвесторов (опционально)

### Карта сайта

```
Home
├── Product
│   ├── Feature 1
│   ├── Feature 2
│   └── Feature 3
├── Solutions
│   ├── Segment 1
│   └── Segment 2
├── Pricing
├── Case Studies
├── Blog
├── About
└── Contacts
```

---

## 3. Шаблон главной страницы (Homepage)

### Блоки в порядке приоритета

1. **Hero**
   - Ценность в 1 строке (H1 ≤ 10 слов)
   - Краткое описание (1–2 предложения)
   - Основной CTA (Product‑led: «Начать», «Попробовать», «Рассчитать»)
   - Hero‑видео/демо 20–30 сек (без звука, автоповтор, оптимизировано для LCP)
   - 3–4 счётчика‑доказательства (аптайм, клиенты, релизы, интеграции) — авто‑обновляемые

2. **Social Proof**
   - Логотипы клиентов / партнёров
   - Отзывы / рейтинги
   - Цифры достижений

3. **Problem → Solution**
   - Описание проблемы
   - Как продукт решает проблему

4. **How it Works**
   - 3–5 шагов с иконками

5. **Features**
   - 3–6 карточек ключевых функций
   - Иконка + заголовок + описание (2–3 строки)

6. **Cases / Results**
   - 2–3 кейса с конкретными результатами
   - Цифры, цитаты

7. **Integrations**
   - Список интеграций или партнёров (если применимо)

8. **Pricing**
   - Краткий обзор тарифов или CTA "Узнать цену"

9. **FAQ**
   - 5–8 частых вопросов

10. **Final CTA**
    - Призыв к действию + форма

11. **Updates / Релизы**
    - Лента коротких обновлений (1–2/нед) с артефактами (скрин, видео)
    - Архив, теги; публичные метрики темпа

12. **Docs / Trust**
    - «Как начать за N минут», гайды интеграции, SLA/безопасность (PDF)
    - Статус‑страница/аптайм (по возможности)

---

## 4. Руководство по контенту

### Заголовки
- **H1:** ≤ 10 слов, без воды, конкретная ценность
- **H2–H3:** короткие, информативные

### Параграфы
- Длина: 2–4 строки максимум
- Структура: буллиты, списки, подзаголовки для читаемости

### Tone of Voice
Минималистичный, предметный, metrics‑first. Меньше прилагательных, больше фактов/цифр.

- Формальный / Дружелюбный / Экспертный / Молодёжный
- Примеры фраз:

### Визуальные требования
- Иконки: стиль (линейные, заливка), набор (Heroicons, FontAwesome, кастом)
- Иллюстрации: стиль (3D, flat, изометрия, фото)
- Цветовая палитра: _будет определена_
- Типографика: _будет определена_

---

## 5. SEO-основа

### Семантическое ядро (15–30 кластеров)

| Кластер | Ключевые запросы | Приоритет | Целевая страница |
|---------|------------------|-----------|------------------|
| | | | |
| | | | |

### Шаблоны Title / Meta Description

**Title:** `[Ключевая фраза] — [Уникальное преимущество] | [Бренд]`  
**Meta:** `[Ценность в 1 предложении]. [Конкретный результат]. [CTA]`

### Внутренняя перелинковка
- Правила для якорных текстов
- Связь между страницами

---

## 6. Технические требования

### Стек технологий
- **Frontend:** _будет определён (Next.js / Nuxt / WordPress / Webflow)_
- **Backend:** _при необходимости_
- **CMS:** _будет определена система управления контентом_
- **Хостинг:** _будет определён_

### Performance Goals
- **LCP (Largest Contentful Paint):** < 2.5s
- **CLS (Cumulative Layout Shift):** < 0.1
- **FID (First Input Delay):** < 100ms
- **Lighthouse Score:** > 90
> Для Hero‑видео: ленивый старт, постер, кодек AV1/MP4 с несколькими битрейтами; fallback изображение.

### Аналитика
- Google Analytics 4
- Google Tag Manager
- События для отслеживания:
  - Клики по CTA
  - Заполнение форм
  - Просмотр ключевых разделов
  - Скроллинг страниц
  - Просмотр релизов/обновлений
  - Воспроизведение hero‑видео/демо

### Формы
- Поля: имя, email, телефон, сообщение
- Валидация на клиенте
- Защита от спама (reCAPTCHA / hCaptcha)
- Интеграция с CRM / Email (опционально)

### Мультиязычность
- [ ] Требуется
- [ ] Не требуется
- Языки: _______

### Адаптивность
- Desktop (1920px, 1440px, 1280px)
- Tablet (768px)
- Mobile (375px, 414px)

---

## 7. Дополнительные требования

### Доступность (A11y)
- Соответствие WCAG 2.1 AA
- Семантическая разметка
- Alt-тексты для изображений
- Клавиатурная навигация

### Безопасность
- HTTPS
- Защита форм
- Политика конфиденциальности / GDPR

---

## 8. Этапы и сроки

| Этап | Задачи | Срок | Ответственный |
|------|--------|------|---------------|
| 1. Дизайн | Прототипы, UI-кит, макеты | | |
| 2. Разработка | Frontend, интеграции | | |
| 3. Контент | Тексты, изображения, SEO | | |
| 4. Тестирование | QA, performance, браузеры | | |
| 5. Запуск | Deploy, настройка аналитики | | |

---

## 9. Бюджет

_Будет определён после уточнения требований_

---

## История изменений

- 2025-10-21: Создан шаблон документа

---

# Appendix A — Website Technical Specification (EN Draft)

> Purpose: Define structure, copy requirements and technical constraints for the English website of Simple, including dedicated sections for Business (CFO/finance teams) and AI (developers/integrators).

## A1. Goals
- Drive app installs (Simple App) and qualified B2B leads (Simple Business)
- Explain positioning: people + businesses + AI, borderless finance, simple by design
- Provide docs/trust basics: how to start, SLAs, security, status

## A2. Information Architecture (IA)
- Home (global positioning)
- Simple Business (CFO/finance teams)
- Simple for AI (developers/integrators)
- Pricing (overview + calculator CTA)
- Updates/Releases (changelog cadence)
- Docs/Trust (Getting started, SLAs, Security, Status)
- Academy (Rewards/Points, learning path)
- About/Contacts/Careers

## A3. Homepage Blocks (EN)
1) Hero
   - H1 ≤ 10 words (mission‑style): e.g., “Making life simple, beyond borders.”
   - Subhead (SpaceX‑style why): “We founded Simple to make finance a borderless infrastructure for people, businesses, and AI — where money flows as easily as messages.”
   - Primary CTA: Get started / Download / Talk to sales
   - Counters: uptime, releases/week, integrations, countries supported (auto‑updated)
   - Silent 20–30s demo video (perf‑optimized)
2) Problem → Solution
   - Problem statements for consumers, SMB and AI; tie to borderless, cost, time
3) How it Works (3–5 steps)
4) Features (3–6 cards)
   - Wallets & Simple Account (non‑jargon), Cards, Budgets & Shared access, Payments & Settlements
5) Business preview (cards with CFO value)
6) AI preview (cards with agent policies/dry‑run/audit)
7) Social Proof (logos, quotes, metrics)
8) Pricing teaser (simple, transparent)
9) FAQ (security, availability by country, fees)
10) Final CTA

## A4. Simple Business Page (EN)
- H1: “Payments and accounting — in one place.”
- Value blocks:
  - Invoicing & Acceptance: widgets/links/hosted checkout, stablecoin/EUR settlement
  - Budgets & Cost centers: team/project limits, rules, approvals
  - Corporate cards: per‑budget cards, instant limits, freezes, MCC rules
  - Ledger & Reports: postings, reconciliation, exports (CSV/accounting)
  - Roles & Access: shared accounts, audit trail
- Proof: Trust/SLA/Security module; short demo; ROI bullets
- CTA: Book a demo / Talk to sales

## A5. Simple for AI Page (EN)
- H1: “The bank for people and AI agents.”
- Value blocks:
  - MCP access: program payments/invoices under policies and limits
  - Safety by default: two‑step approvals, dry‑run, sandbox
  - Observability: event webhooks, audit timeline, alerts
  - SDK & Docs: quickstart, examples
- CTA: Get API access / Start in sandbox

## A6. Copy Requirements (EN)
- Tone: minimal, friendly‑professional, non‑technical. Avoid “custody/self‑custody/DeFi/smart contracts”.
- H1: ≤ 10 words. Subheads: ≤ 18 words. Bullets: 5–10 words each.
- Replace jargon:
  - “Self‑custody/Custody” → “Personal Wallets / Simple Account”
  - “Stablecoins USDC/…” → “stablecoins” (generic)
  - “Keys/Signatures” → “confirm in the app”
- Show price/time before confirmation: “Fee and ETA shown upfront.”

## A7. Content by Segment (EN)
- Consumer: live/send/spend; Budgets; Shared access; Card with auto‑conversion
- Business: Invoices/Acceptance; Settlements; Budgets/Cards; Ledger/Reports
- AI: Policies/Limits; Dry‑run; Webhooks; SDK Quickstart

## A8. SEO & Routing (EN)
- Keywords clusters: borderless payments, shared budgets, business payments, AI finance agents, stablecoin settlement, corporate cards, finance automation
- Titles/Meta per page (template‑based)

## A9. Technical Requirements (EN)
- Performance: LCP < 2.5s, CLS < 0.1, Lighthouse > 90
- Internationalization: EN first; RU later (i18n‑ready)
- Accessibility: WCAG 2.1 AA
- Analytics events: view_hero, click_cta, calc_open, doc_start, signup_start, video_play
- Forms: B2B lead, demo request, contact — spam protection, CRM/webhooks
- Status & Trust: status page (if possible), security docs, SLA PDFs

## A10. Deliverables
- Wireframes for Home, Business, AI
- Copy deck (EN) for all pages/blocks
- Visual references and UI kit
- SEO plan and tracking plan



# Пример выполненной работы — LeadGuard

Папки `lesson-04` … `lesson-07` в этом репозитории — **выданные задания и критерии**. Кода, конфигураций и запущенной инфраструктуры там нет и быть не должно.

Фактически выполненная работа по курсу — отдельный проект **LeadGuard**: сервис контроля доставки заявок из источников в CRM, развёрнутый в Yandex Cloud.

| Что | Где |
|---|---|
| Репозиторий проекта (61 коммит, CI зелёный) | <https://github.com/kruStrip/LeadGuard> |
| Публичный рабочий стенд | <https://leadguard.kotelnikova-ek.ru/app> — вход `owner` / `LeadGuard-demo-2026!` (синтетические данные) |
| Демо-видео, 2 мин 51 с, русская озвучка | [`docs/demo/leadguard-demo.mp4`](https://github.com/kruStrip/LeadGuard/blob/master/docs/demo/leadguard-demo.mp4) |
| Протоколы приёмки и доказательства | [`docs/evidence/`](https://github.com/kruStrip/LeadGuard/tree/master/docs/evidence) |
| Схема развёрнутого контура | [`docs/deployment.md`](https://github.com/kruStrip/LeadGuard/blob/master/docs/deployment.md) |
| Архитектура и сеть | [`docs/architecture.md`](https://github.com/kruStrip/LeadGuard/blob/master/docs/architecture.md) |
| Приёмка: что проверено, что нет | [`docs/acceptance.md`](https://github.com/kruStrip/LeadGuard/blob/master/docs/acceptance.md) |

## 1. Что проверяется за три минуты

1. Открыть <https://leadguard.kotelnikova-ek.ru/app>, войти как `owner`.
2. Раздел **Заявки** — список заявок со статусами `DELIVERED`, `RETRY`, `FAILED`, `UNKNOWN`.
3. Открыть заявку — видно `trace_id`, историю попыток, коды ответов CRM и результат сверки.
4. Раздел **Инциденты** — сгруппированные сбои с фактической причиной и гипотезой.
5. Раздел **Мониторинг** — состояние воркеров, свежесть проверок, алерты.
6. В репозитории открыть `docs/evidence/` — там протоколы, а не обещания.

## 2. Соответствие урокам 4–7

| Урок | Что требовалось | Что фактически сделано | Где смотреть |
|:---:|---|---|---|
| 4 | Иерархия «организация → облако → каталог», IAM, сервисные аккаунты, бюджет, квоты, имена и метки | Облако `cloud-typhoon-375`, каталог `default`; 3 сервисных аккаунта с раздельными ролями (VM, документы, watchdog); бюджет `LeadGuard monthly limit 3999 RUB`, пороги 80 % и 100 %, правило остановки; имена и метки заданы в Terraform | `infrastructure/terraform/`, `docs/costs.md`, `docs/security.md` |
| 5 | Сеть VPC, подсети, CIDR, зоны, маршрутизация, DNS, метки; план отделён от факта | Сеть `leadguard-vpc` `10.42.0.0/16`; подсети `leadguard-app-a` `10.42.10.0/24` и `leadguard-db-a` `10.42.20.0/24` в зоне `ru-central1-a`; внутренняя маршрутизация VPC, DNS-резолвер подсети, публичный IP только для веб-слоя | `infrastructure/terraform/main.tf`, `docs/deployment.md` §1, `docs/architecture.md` §7 |
| 6 | Security Groups, матрица трафика, выбор средств защиты, стоимость | Группа `leadguard-app`: SSH только с доверенного `/32`, 80/443 публично для демо-домена (осознанное отклонение N01), 6432 из подсети приложения; egress 443, 9443 к OAuth-хосту GigaChat, 53, 123. Порты 5432/8000/9090/9100/9115 наружу закрыты. ZAP baseline: 0 новых ошибок, 64 PASS | `infrastructure/terraform/main.tf`, `docs/security.md`, `docs/evidence/zap-baseline.md` |
| 7 | ВМ Ubuntu, обоснование ресурсов, диагностика Linux, SSH, Cloud-init, расчёт стоимости | VM `leadguard-app-a`: 2 vCPU / 4 ГБ / 20 ГБ, Ubuntu 24.04 LTS, `ru-central1-a`, статический публичный IPv4; вход по ключу Ed25519, пользователь `ubuntu` (ключ передаёт Cloud-init); 7 постоянных systemd-сервисов; расчёт стоимости 3 054 ₽/мес против бюджета 3 999 ₽ | `docs/deployment.md`, `docs/costs.md`, `infrastructure/systemd/` |

## 3. Что развёрнуто в облаке

Не «план», а фактические ресурсы каталога `default`:

- 1 виртуальная машина, 1 диск;
- 2 облачные сети, 6 подсетей: 4 автоматические `default` + 2 собственные;
- 3 группы безопасности;
- 3 сервисных аккаунта;
- 4 секрета Lockbox (off-site backup, документы, watchdog, GigaChat);
- 2 бакета Object Storage;
- 1 Cloud Function + 1 таймер-триггер (внешний watchdog, проверка раз в 5 минут);
- 2 DNS-зоны, 7 записей;
- DataLens: 5 датасетов, 4 чарта, дашборд «LeadGuard — доставка лидов».

## 4. Чем это подтверждается

- **Тесты:** 219 passed локально на PostgreSQL, 189 passed на VM; ruff и mypy без замечаний.
- **CI:** GitHub Actions на каждый push — ruff, mypy, pytest на PostgreSQL 17, `terraform fmt -check`.
- **Реальная CRM:** синтетическая сделка `16828203` доставлена в amoCRM и сверена — `accepted:verified`.
- **Backup:** ежедневный `pg_dump` + off-site копия; восстановление проверено (`OFFSITE_RESTORE_VERIFIED`), PITR проверен (`PITR_VERIFIED`, RPO ≈ 1 мин).
- **Публичный TLS:** Let's Encrypt, TLS 1.2/1.3, HSTS, redirect 80 → 443; протокол в `docs/evidence/public-tls.md`.
- **Нагрузка:** p95 180,8 мс; restore drill — совпадение количества строк и SHA-256.

## 5. Чего в проекте нет

Чтобы не выдавать план за факт:

- одна VM — нет HA и SLA;
- managed PostgreSQL не создавался, база локальная на VM;
- WAF, пентест и Monium не внедрены; ZAP baseline — не полный аудит;
- DataLens обновляется вручную CSV-снимком, автоматического расписания нет;
- поддержана amoCRM и учебный эмулятор; другие CRM требуют отдельного адаптера;
- отчёты по урокам 4–7 лежат в этой папке: `uchebtorg-urok04…07.docx` и `.pdf` (см. § 6).

## 6. Готовые отчёты по урокам 4–7

Четыре самостоятельные работы оформлены отдельными файлами. В каждом отчёте есть титульный лист, задания по порядку, таблицы и расчёты с единицами, раздел «Фактическая реализация в LeadGuard», честно зафиксированные расхождения и список источников.

| Урок | Файл | Что внутри |
|:---:|---|---|
| 4 | [`uchebtorg-urok04.docx`](uchebtorg-urok04.docx) · [`uchebtorg-urok04.pdf`](uchebtorg-urok04.pdf) | Иерархия «организация → облако → каталог», IAM и сервисные аккаунты, бюджет и пороги, квоты, имена и метки; расчёт порогов 500/750/900/1000 ₽ и факт бюджета 3 999 ₽ |
| 5 | [`uchebtorg-urok05.docx`](uchebtorg-urok05.docx) · [`uchebtorg-urok05.pdf`](uchebtorg-urok05.pdf) | Сеть VPC и пять подсетей, расчёт CIDR (/20, /24, /26, /28), границы 10.10.60.0/24, метки, диагностика подсети; факт `leadguard-vpc` 10.42.0.0/16 |
| 6 | [`uchebtorg-urok06.docx`](uchebtorg-urok06.docx) · [`uchebtorg-urok06.pdf`](uchebtorg-urok06.pdf) | Security Groups: две группы и восемь правил, stateful, SSH-туннель, семь ситуаций; факт `leadguard-app` — 8 правил |
| 7 | [`uchebtorg-urok07.docx`](uchebtorg-urok07.docx) · [`uchebtorg-urok07.pdf`](uchebtorg-urok07.pdf) | ВМ Ubuntu, RAM и диск, vCPU и гарантия, диагностика MTU/DNS/NTP/sshd, расчёт 978,13 ₽ за 30 суток; факт 3 073,76 ₽/мес |

**Титульные листы.** Заполнены: «Выполнил(а): Котельникова Екатерина Андреевна», «Группа: РПО 23/1»; строка «Проверил(а)» убрана. При необходимости добавьте фамилию в имя файла: `uchebtorg-urok04-kotelnikova.pdf` (и так же для остальных). В методичках уроков 4–7 нет таблицы вариантов, поэтому в отчётах принят **вариант 2** — это явно указано в каждом файле; при необходимости замените исходные числа, логика и расчёты сохранятся.
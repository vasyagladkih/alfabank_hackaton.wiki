# Модель данных и схема базы данных (PostgreSQL)

> В соответствии с регламентом форматирования, описание схемы реляционной базы данных представлено исключительно в виде стандартных Markdown-таблиц.

---

## 1. Таблица `client_profiles` (Профили клиентов банка)

Хранит информацию о действующих клиентах малого и микробизнеса, открывших расчетный счет в Альфа-Банке.

| Колонка | Тип данных | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | `PRIMARY KEY` | Уникальный суррогатный идентификатор клиента |
| `user_id` | `VARCHAR(64)` | `NOT NULL, UNIQUE` | Логин пользователя в системе аутентификации |
| `inn` | `VARCHAR(12)` | `NOT NULL, UNIQUE` | ИНН индивидуального предпринимателя или организации |
| `ogrn` | `VARCHAR(15)` | `NOT NULL` | ОГРН / ОГРНИП организации |
| `company_name` | `VARCHAR(255)` | `NOT NULL` | Полное официальное наименование юридического лица |
| `account_number`| `VARCHAR(20)` | `NOT NULL, UNIQUE` | Номер основного расчетного счета в Альфа-Банке |
| `account_opened_at`| `TIMESTAMP WITH TIME ZONE`| `NOT NULL` | Дата открытия расчетного счета в банке |
| `avg_monthly_turnover_rub`| `NUMERIC(15, 2)`| `NOT NULL` | Среднемесячный кредитовый оборот за 6 месяцев |
| `current_balance_rub`| `NUMERIC(15, 2)`| `NOT NULL` | Текущий доступный остаток на расчетном счете |
| `created_at` | `TIMESTAMP WITH TIME ZONE`| `NOT NULL DEFAULT NOW()`| Время создания записи в АБС |

---

## 2. Таблица `credit_applications` (Кредитные заявки)

Основная операционная таблица кредитного конвейера, фиксирующая состояния и параметры заявки на всех этапах.

| Колонка | Тип данных | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | `PRIMARY KEY` | Уникальный номер кредитной заявки |
| `client_id` | `BIGINT` | `NOT NULL, REFERENCES client_profiles(id)` | Ссылка на профиль заемщика |
| `requested_amount_rub` | `NUMERIC(15, 2)` | `NOT NULL` | Запрошенная клиентом сумма кредита |
| `requested_term_months`| `INT` | `NOT NULL` | Запрошенный срок кредитования в месяцах |
| `status` | `VARCHAR(32)` | `NOT NULL` | Статус заявки (`DRAFT`, `SCORING`, `MANUAL_REVIEW`, `OFFER_PROPOSED`, `APPROVED`, `SIGNED`, `DISBURSED`, `REJECTED`) |
| `approved_amount_rub` | `NUMERIC(15, 2)` | `NULL` | Итоговая одобренная банком сумма (с учетом контр-оффера) |
| `approved_term_months` | `INT` | `NULL` | Итоговый одобренный срок кредитования |
| `approved_rate_percent`| `NUMERIC(5, 2)` | `NULL` | Утвержденная годовая процентная ставка |
| `scoring_score` | `INT` | `NULL` | Интегральный скоринговый балл (0–850) |
| `calculated_pdn_percent`| `NUMERIC(5, 2)` | `NULL` | Расчетный показатель долговой нагрузки (ПДН) |
| `rejection_reason` | `VARCHAR(255)` | `NULL` | Причина отказа при отклонении заявки |
| `consents_signed` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Отметка о согласии на обработку данных и запрос БКИ |
| `signed_at` | `TIMESTAMP WITH TIME ZONE` | `NULL` | Время подписания договора кодом ПЭП |
| `disbursed_at` | `TIMESTAMP WITH TIME ZONE` | `NULL` | Время фактического зачисления средств на р/с |
| `created_at` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL DEFAULT NOW()` | Время регистрации заявки в системе |
| `updated_at` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL DEFAULT NOW()` | Время последнего изменения состояния |

---

## 3. Таблица `payment_schedules` (Графики аннуитетных платежей)

Хранит детализированный график платежей для одобренных и выданных кредитных заявок.

| Колонка | Тип данных | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | `PRIMARY KEY` | Уникальный идентификатор строки графика |
| `application_id` | `BIGINT` | `NOT NULL, REFERENCES credit_applications(id)` | Ссылка на кредитную заявку |
| `payment_number` | `INT` | `NOT NULL` | Порядковый номер платежа (от 1 до n) |
| `payment_date` | `DATE` | `NOT NULL` | Плановая дата списания платежа |
| `total_payment_rub` | `NUMERIC(15, 2)` | `NOT NULL` | Совокупный аннуитетный платеж за период |
| `principal_rub` | `NUMERIC(15, 2)` | `NOT NULL` | Доля платежа, идущая на погашение основного долга |
| `interest_rub` | `NUMERIC(15, 2)` | `NOT NULL` | Доля платежа, идущая на уплату процентов |
| `remaining_principal_rub`| `NUMERIC(15, 2)` | `NOT NULL` | Остаток ссудной задолженности после платежа |

---

## 4. Таблица `credit_bureau_cache` (Кредитные отчеты БКИ)

Имитация внешнего шлюза Бюро кредитных историй (в соответствии с 218-ФЗ).

| Колонка | Тип данных | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | `PRIMARY KEY` | Идентификатор записи кредитного отчета |
| `inn` | `VARCHAR(12)` | `NOT NULL, UNIQUE` | ИНН заемщика, по которому получен отчет |
| `bki_score` | `INT` | `NOT NULL` | Индивидуальный кредитный рейтинг бюро (0–1000) |
| `active_loans_count` | `INT` | `NOT NULL` | Число активных кредитов в сторонних банках |
| `total_monthly_payment_rub`| `NUMERIC(15, 2)`| `NOT NULL`| Совокупный ежемесячный платеж по сторонним кредитам |
| `total_outstanding_debt_rub`| `NUMERIC(15, 2)`| `NOT NULL`| Совокупный остаток задолженности в других банках |
| `max_overdue_days_historical`| `INT` | `NOT NULL` | Максимальная длительность просрочки за 24 месяца |
| `fetched_at` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL DEFAULT NOW()` | Время синхронизации кредитного отчета |

---

## 5. Таблица `fns_compliance_cache` (Сведения реестров ФНС и госорганов)

Имитация интеграции с сервисами «Прозрачный бизнес», ЕГРЮЛ и реестром банкротств.

| Колонка | Тип данных | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | `PRIMARY KEY` | Идентификатор записи проверки комплаенс |
| `inn` | `VARCHAR(12)` | `NOT NULL, UNIQUE` | ИНН проверяемого юридического лица |
| `tax_blocks_exist` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Наличие блокировок счетов по ст. 76 НК РФ |
| `is_bankrupt` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Отметка о процедуре банкротства в Федресурсе |
| `is_liquidating` | `BOOLEAN` | `NOT NULL DEFAULT FALSE` | Отметка о нахождении в стадии ликвидации |
| `director_changed_recently`| `BOOLEAN` | `NOT NULL DEFAULT FALSE`| Смена генерального директора менее 60 дней назад |
| `arbitration_cases_count` | `INT` | `NOT NULL DEFAULT 0` | Число незавершенных арбитражных дел в качестве ответчика |
| `fetched_at` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL DEFAULT NOW()` | Время получения сведений |

---

## 6. Таблица `risk_decisions_audit` (Журнал решений и аудит)

Фиксирует подробный протокол принятия каждого решения для соответствия требованиям риск-менеджмента и регулятора.

| Колонка | Тип данных | Ограничения | Описание |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | `PRIMARY KEY` | Уникальный номер записи аудита |
| `application_id` | `BIGINT` | `NOT NULL, REFERENCES credit_applications(id)` | Ссылка на рассмотренную заявку |
| `actor` | `VARCHAR(64)` | `NOT NULL` | Субъект решения (`SYSTEM_SCORING` или логин андеррайтера) |
| `decision` | `VARCHAR(32)` | `NOT NULL` | Решение (`AUTO_APPROVE`, `MANUAL_APPROVE`, `COUNTER_OFFER`, `REJECT`) |
| `score_value` | `INT` | `NULL` | Скоринговый балл на момент вынесения вердикта |
| `triggered_flags` | `TEXT` | `NULL` | Перечень сработавших стоп-факторов или предупреждений |
| `comment` | `TEXT` | `NULL` | Экспертное заключение андеррайтера |
| `decided_at` | `TIMESTAMP WITH TIME ZONE` | `NOT NULL DEFAULT NOW()` | Дата и время фиксации вердикта |

---

## 7. Индексы базы данных для оптимизации запросов

Для обеспечения высокой скорости обработки очередей конвейера сформированы следующие индексы:

1. `idx_credit_applications_client_id` ON `credit_applications(client_id)` — быстрый выбор всех заявок клиента.
2. `idx_credit_applications_status` ON `credit_applications(status)` — выборка пула заявок андеррайтера (`MANUAL_REVIEW`).
3. `idx_payment_schedules_app_id` ON `payment_schedules(application_id)` — получение графика платежей по заявке.
4. `idx_bki_cache_inn` ON `credit_bureau_cache(inn)` — моментальный поиск кредитного отчета по ИНН.
5. `idx_fns_cache_inn` ON `fns_compliance_cache(inn)` — поиск комплаенс-проверок по ИНН.

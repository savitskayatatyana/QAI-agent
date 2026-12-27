---
name: release-regression
description: Проведение предрелизного регресса (release_regression) по Fix Version и безопасного пострелизного смоука на продакшене (post_release_smoke, Read-Only + контролируемые тесты под выделенным тестовым аккаунтом с обязательным Cleanup).
---

# Skill: Release Regression & Post-Release Production Smoke

## Purpose

Этот навык регламентирует два релизных режима работы агента:
1. **`release_regression` (предрелизный регресс на `Stage / Pre-prod`):** аудит состава релиза в Jira (`Fix Version`), сборка регрессионного скоупа в Qase (`Smoke Scope` + `Regression Scope` + кейсы релизных задач/багов), прогон на предрелизном стенде, ретест предрелизных багов из `Fix Version` и выпуск отчёта `release-report.md` с раздельными статусами **`Run Status`** и **`Quality Verdict`** (`GO` / `NO-GO`).
2. **`post_release_smoke` (безопасный пострелизный смоук на `Production`):** строго контролируемая проверка критического пути после выкатки релиза на боевой контур по тегу `prod-safe-smoke` (включая безопасные релизные кейсы из `Fix Version`) — включает неразрушающие `Read-Only` проверки и контролируемые мутирующие проверки строго под выделенным техническим тестовым аккаунтом (`PROD_TEST_ACCOUNT`) с обязательным шагом самоочистки (`Cleanup`), разделением обязательных (`Mandatory`) и дополнительных (`Optional`) проверок и выпуском отчёта `post-release-report.md`.

---

## Inputs

- Ключ проекта Jira (`Jira Project Key`) и версия релиза (`Release Version / Fix Version`, например `v2.14.0`).
- Код проекта Qase (`Qase Project Code`) и теги/сьюты скоупа (`smoke`, `regression` для предрелиза; `prod-safe-smoke` для прода).
- Целевой адрес стенда: `Stage / Pre-prod Base URL` (для `release_regression`) или `Production Base URL` (для `post_release_smoke`).
- Реквизиты выделенного тестового аккаунта на проде (`PROD_TEST_ACCOUNT` из переменных окружения `.env` — обязательны при наличии мутирующих кейсов в `prod-safe-smoke`).
- Пороги качества (`Release Quality Thresholds`: `Smoke Pass Rate = 100%`, `Regression Pass Rate >= 95%`, `Overall Blocked Rate <= 5%`, `Open Blockers/Criticals = 0`, `Mandatory Prod Smoke = 100%`).
- Флаг остановки после падения Smoke (`fail_fast`, по умолчанию `false` — при падении Smoke агент фиксирует `NO-GO`, но продолжает полный прогон `Regression` для сбора всех дефектов за один проход).

---

## Procedure A: Предрелизный регресс (`Run Mode = release_regression`)

1. **Аудит состава релиза в Jira (`Fix Version Audit`):**
   - Выгрузи все задачи (`Story`, `Task`, `Bug`) с `Fix Version = <Release Version>`.
   - Раздели баги релиза на:
     - открытые / в работе (`In Progress`, `Open`, `Reopened`) — потенциальные блокеры релиза;
     - переведённые в статус готовности к проверке (`Ready for QA` / `Resolved` / `Fixed`) — кандидаты на ретест и закрытие в рамках регресса.
2. **Сборка регрессионного скоупа в Qase и защита от пустого скоупа:**
   - Сформируй два независимых среза по уникальным `Qase Case ID`:
     - **`Smoke Scope`:** все уникальные кейсы с тегом `smoke`.
     - **`Regression Scope`:** все уникальные кейсы с тегом `regression` + кейсы всех задач и багов из `Fix Version` по тегам ключей Jira (без дублей внутри среза).
   - Если один кейс имеет оба тега (`smoke` и `regression`), он входит в каждый срез, но учитывается **строго один раз** в знаменателе соответствующей метрики.
   - **Защита от пустого скоупа (`EMPTY_TEST_SCOPE`):** если обязательный срез (`Smoke Scope` или `Regression Scope`) пуст (`0` кейсов), запрещено выносить вердикт `GO` — зафиксируй `EMPTY_TEST_SCOPE`, сформируй отчёт и эскалируй пользователю (`Run Status = REQUIRES_HUMAN_DECISION`).
   - Сохрани план скоупа в `artifacts/<run_id>/test-model.md`.
3. **Создание уникального `Release Test Run` и прогон на `Stage`:**
   - Убедись, что адрес стенда **не** является `production` и автоматические HTTP-редиректы отключены (`Auto-Redirect Disabled`).
   - Создай в Qase новый уникальный `Test Run` (`Release Regression <Release Version> [<run_id>]`) — не переиспользуй старый `Test Run` от прошлого запуска по той же версии.
   - Выполни сначала `Smoke Scope`. Если `Smoke` упал, зафиксируй `Quality Verdict = NO-GO`, но при `fail_fast = false` продолжай прогон `Regression Scope` (включая ретест предрелизных багов из `Fix Version` и смежных областей через `test-execution`), обновляя статусы в Qase и `artifacts/<run_id>/test-execution.md`.
4. **Расчёт метрик готовности и выпуск `release-report.md`:**
   - Для новых падений создай баги в Jira с `Affects Version / Fix Version = <Release Version>`.
   - Для предрелизных багов из `Fix Version`, находившихся в статусе готовности к проверке (`Ready for QA` / `Resolved`), примени правила ретеста из `bug-reporting` (Часть C): закрой (`Closed` / `Done`) при `VERIFIED_CLEAN` со ссылкой на `Release Test Run` или переоткрой (`Reopened`) при повторном падении.
   - **Строгие формулы расчёта (ни `Failed`, ни `Blocked`, ни `Untested`, ни `Skipped` не считаются `Passed`):**
     - `Smoke Pass Rate = (Passed_smoke / Unique_Total_smoke) * 100%` (по уникальным кейсам `Smoke Scope`);
     - `Regression Pass Rate = (Passed_reg / Unique_Total_reg) * 100%` (по уникальным кейсам `Regression Scope`);
     - `Overall Blocked Rate = (Blocked_unique / Unique_Total_run) * 100%` (строго по уникальным `Qase Case ID` всего прогона без двойного учёта пересекающихся кейсов).
   - Вынеси **`Quality Verdict`**:
     - **`GO`:** `Smoke Pass Rate == 100%` (0 `Failed` и 0 `Blocked` в Smoke), `Regression Pass Rate >= 95%`, `Overall Blocked Rate <= 5%`, `0 открытых Blocker/Critical багов`, `0 незавершённых задач в Fix Version`, `Unique_Total > 0`.
     - **`NO-GO`:** нарушено хотя бы одно условие (включая `EMPTY_TEST_SCOPE`, превышение доли `Blocked > 5%` или снижение `Regression Pass Rate < 95%` из-за заблокированных/пропущенных тестов).
   - Зафиксируй отдельно **`Run Status`** (качество исполнения самого прогона: `SUCCESS` | `PARTIAL` | `REQUIRES_HUMAN_DECISION`) и **`Quality Verdict`** (`GO` | `NO-GO`) в `artifacts/<run_id>/release-report.md` и передай на утверждение человеку.

---

## Procedure B: Пострелизный смоук на продакшене (`Run Mode = post_release_smoke`)

1. **Отбор и классификация тестов (`Prod Controlled-Smoke Guard`):**
   - Выбери из Qase все уникальные кейсы с общим тегом **`prod-safe-smoke`**, а также кейсы задач текущего релиза (`Fix Version = <Release Version>`), имеющие пометку/тег `prod-safe-smoke`. Если у новых задач из `Fix Version` есть неразрушающие `Read-Only` кейсы без тега `prod-safe-smoke`, выведи их отдельным списком как кандидатов на шаге подтверждения.
   - Раздели отобранные кейсы по критичности на **`Mandatory`** (критический бизнес-путь, влияющий на итоговый статус `STABLE`) и **`Optional`** (дополнительные наблюдения, не блокирующие `STABLE`).
   - Классифицируй каждый отобранный кейс по безопасности:
     - **`Read-Only`:** заранее классифицированный неразрушающий кейс (`GET` без побочных эффектов / чтение UI);
     - **`Controlled Mutation + Cleanup`:** кейс изменяет состояние (`POST`/`PUT`/`PATCH`/`DELETE`), но содержит явный шаг очистки (`Cleanup`) и выполняется исключительно под выделенным тестовым аккаунтом `PROD_TEST_ACCOUNT`.
   - **Блокировка небезопасных кейсов (`SKIPPED_UNSAFE_FOR_PROD`):** немедленно исключи любой мутирующий или неклассифицированный кейс, если отсутствует шаг `Cleanup`, не передан `PROD_TEST_ACCOUNT` либо есть риск воздействия на реальных пользователей/финансы/рассылки.
   - **Защита от пустого скоупа (`EMPTY_TEST_SCOPE`):** если после фильтрации осталось `0` обязательных (`Mandatory`) исполняемых кейсов, запрещено ставить `STABLE` — зафиксируй `EMPTY_TEST_SCOPE` и эскалируй человеку (`Run Status = REQUIRES_HUMAN_DECISION`, `Quality Verdict = INCOMPLETE_PROD_CHECK`).
   - Сохрани финальный список кейсов в `artifacts/<run_id>/test-model.md`.
2. **Обязательное подтверждение человека перед стартом (`Human in the Loop`):**
   - Покажи пользователю точный список кейсов (`Qase ID`, название, `Mandatory/Optional`, тип безопасности и план `Cleanup`), маскированный идентификатор `PROD_TEST_ACCOUNT` и `Production Base URL`.
   - Остановись и дождись явного ответа пользователя перед отправкой первого запроса на `Production`.
3. **Создание `Post-Release Smoke Test Run` и выполнение на `Production`:**
   - Создай в Qase новый уникальный `Test Run` (`Post-Release Prod Smoke <Release Version> [<run_id>]`).
   - Включи режим запрета автоматических редиректов (`Auto-Redirect Disabled`): перед каждым переходом по `Location` проверяй целевой домен.
   - Сначала выполни все `Read-Only` проверки, затем — подтверждённые мутирующие проверки строго под учётной записью `PROD_TEST_ACCOUNT`.
   - **Строгий протокол `Cleanup` и таймаутов:**
     - После каждого мутирующего теста (как при `Passed`, так и при `Failed`) выполни шаг очистки, предварительно убедившись, что ID сущности создан именно текущим `run_id` и принадлежит `PROD_TEST_ACCOUNT`.
     - **При таймауте мутации или `CLEANUP_FAILED`:** немедленно останови все последующие мутирующие проверки (`SKIPPED_CLEANUP_HALT`). При таймауте выполни `Read-Only` проверку фактического состояния; запускай `Cleanup` только при достоверном подтверждении ID созданной в текущем запуске сущности (при неопределённости не удаляй вслепую, а эскалируй человеку).
   - Обнови статусы в Qase и сохрани маскированные доказательства (включая статус очистки `CLEANUP_OK` / `CLEANUP_FAILED` / `CLEANUP_SKIPPED_UNVERIFIED`) в `artifacts/<run_id>/test-execution.md`.
4. **Регистрация инцидентов и выпуск `post-release-report.md`:**
   - При любом падении (`Failed`) создай в Jira баг-репорт с меткой `Production` / `Hotfix`, `Affects Version = <Release Version>` и адекватным приоритетом:
     - критический бизнес-путь недоступен → `Blocker` / `Critical`;
     - существенный сбой второстепенного функционала → `Major` / `High`;
     - незначительный / косметический дефект (`Optional`-проверка) → `Minor` / `Medium`.
   - Сформируй `artifacts/<run_id>/post-release-report.md` с раздельными статусами **`Run Status`** и **`Quality Verdict`**:
     - **`STABLE`** — 100% обязательных (`Mandatory`) `prod-safe-smoke` тестов прошли успешно (`0 Failed` и `0 Blocked` среди обязательных), все выполненные мутирующие проверки завершены очисткой (`CLEANUP_OK`), а любые замечания по `Optional`-кейсам зафиксированы отдельно в отчёте и Jira без нарушения критического пути;
     - **`HOTFIX_REQUIRED`** — подтверждён дефект продукта в обязательном кейсе вне критического бизнес-пути (при подтверждённом `CLEANUP_OK`);
     - **`ROLLBACK_RECOMMENDED`** — подтверждён дефект продукта на критическом бизнес-пути (авторизация, главная страница, создание/обработка базовых сущностей, ключевые API);
     - **`INCOMPLETE_PROD_CHECK`** — сработал `CLEANUP_FAILED`, неопределённый результат мутации после таймаута, `EMPTY_TEST_SCOPE` или сбой окружения, не позволивший безопасно завершить проверку.
   - Если `Quality Verdict` отличен от `STABLE` или возник сбой очистки/таймаут, немедленно эскалируй отчёт пользователю.

---

## Output Artifacts

### 1. `artifacts/<run_id>/release-report.md` (для `release_regression`)
- Сводка релиза (`Fix Version`, `Stage URL`, `Qase Test Run ID`, **`Run Status`**, **`Quality Verdict`**: `GO` | `NO-GO`).
- Таблица метрик по уникальным `Qase Case ID` (`Smoke Scope`: `Unique Total`, `Passed`, `Failed`, `Blocked`, `Untested`, `Skipped`, `Smoke Pass Rate %`; `Regression Scope`: `Unique Total`, `Passed`, `Failed`, `Blocked`, `Untested`, `Skipped`, `Regression Pass Rate %`; `Overall Unique Blocked Rate %`).
- Аудит задач и ретеста багов `Fix Version`, реестр блокеров и остаточные риски.

### 2. `artifacts/<run_id>/post-release-report.md` (для `post_release_smoke`)
- Сводка пострелизной проверки (`Release Version`, `Production URL`, `Qase Test Run ID`, **`Run Status`**, **`Quality Verdict`**: `STABLE` | `HOTFIX_REQUIRED` | `ROLLBACK_RECOMMENDED` | `INCOMPLETE_PROD_CHECK`).
- Таблица обязательных (`Mandatory`) `prod-safe-smoke` кейсов: `Qase ID` | `Название` | `Тип безопасности` | `Статус теста` | `Статус Cleanup` | `Время ответа`.
- Отдельная таблица дополнительных (`Optional`) наблюдений, список пропущенных кейсов (`SKIPPED_UNSAFE_FOR_PROD` / `SKIPPED_CLEANUP_HALT`) и ключи заведённых инцидентов в Jira.

---

## Quality Gate Criteria

- В `release_regression`: проверен весь состав `Fix Version` (включая ретест предрелизных багов), метрики рассчитаны строго по уникальным `Qase Case ID` с включением `Blocked`/`Untested`/`Skipped` в знаменатель как непройденных, результаты записаны в новый `Qase Test Run`, вердикт `GO` не выставлен при `EMPTY_TEST_SCOPE` или нарушении порогов (`Smoke < 100%`, `Regression < 95%`, `Overall Blocked > 5%`).
- В `post_release_smoke`: получено явное разрешение человека до старта, отключены авто-редиректы, все мутирующие тесты выполнены исключительно под `PROD_TEST_ACCOUNT` с немедленной остановкой при `CLEANUP_FAILED` или таймауте мутации, а вердикт `STABLE` выставлен только при 100% прохождении обязательных проверок и подтверждённом `CLEANUP_OK`.

---
name: release-regression
description: Проведение предрелизного регресса (release_regression) по Fix Version и безопасного пострелизного смоука на продакшене (post_release_smoke) с явной оркестрацией навыков test-execution и bug-reporting.
---

# Skill: Release Regression & Post-Release Production Smoke

## Purpose

Этот навык регламентирует два релизных режима работы агента и определяет точный порядок его совместного применения с навыками **`test-execution`** и **`bug-reporting`** без дублирования их процедур:
1. **`release_regression` (предрелизный регресс на `Stage / Pre-prod`):** аудит состава релиза в Jira (`Fix Version`), сборка скоупа в Qase (`Smoke Scope` + `Regression Scope` + кейсы релизных задач/багов), делегирование прогона и ретеста предрелизных багов навыку **`test-execution`**, делегирование регистрации дефектов и закрытия/переоткрытия релизных багов навыку **`bug-reporting`**, расчёт метрик и выпуск отчёта `release-report.md` с раздельными статусами **`Run Status`** и **`Quality Verdict`** (`GO` / `NO-GO`).
2. **`post_release_smoke` (безопасный пострелизный смоук на `Production`):** отбор и классификация кейсов по тегу `prod-safe-smoke` (включая безопасные кейсы релиза `Fix Version`), получение подтверждения человека, делегирование выполнения и `Cleanup` навыку **`test-execution`**, делегирование регистрации продакшн-инцидентов навыку **`bug-reporting`** и выпуск отчёта `post-release-report.md`.

---

## Orchestration Order (Порядок совместного применения навыков)

### В режиме `release_regression`
1. **`release-regression` (Шаг A.1–A.2):** аудит `Fix Version` в Jira, сборка `Smoke Scope` и `Regression Scope` в Qase, проверка `EMPTY_TEST_SCOPE`, создание уникального `Release Test Run` и запись плана в `artifacts/<run_id>/test-model.md`.
2. **`test-execution` (Шаг A.3):** загрузка `.opencode/skills/test-execution/SKILL.md` и выполнение проверок `Smoke Scope`, `Regression Scope` и ретеста предрелизных багов из `Fix Version` (с `Impact Analysis`) на `Stage` с обновлением `Qase Test Run` и `artifacts/<run_id>/test-execution.md`.
3. **`bug-reporting` (Шаг A.4):** загрузка `.opencode/skills/bug-reporting/SKILL.md` и обработка итогов прогона в Jira (создание новых релизных багов с `Affects Version / Fix Version = <Release Version>` и закрытие/переоткрытие ретестированных предрелизных багов из `Fix Version`) с записью в `artifacts/<run_id>/bugs-report.md`.
4. **`release-regression` (Шаг A.5):** расчёт метрик по уникальным `Qase Case ID`, вынесение `Run Status` и `Quality Verdict` (`GO` / `NO-GO`), выпуск `artifacts/<run_id>/release-report.md` и передача на утверждение человеку.

### В режиме `post_release_smoke`
1. **`release-regression` (Шаг B.1–B.2):** отбор уникальных кейсов `prod-safe-smoke` (включая безопасные кейсы релиза `Fix Version`), разделение на `Mandatory` / `Optional`, фильтрация небезопасных кейсов (`SKIPPED_UNSAFE_FOR_PROD`), проверка `EMPTY_TEST_SCOPE`, получение явного подтверждения человека и создание `Post-Release Smoke Test Run` в Qase.
2. **`test-execution` (Шаг B.3):** загрузка `.opencode/skills/test-execution/SKILL.md` и выполнение проверок на `Production` с отключёнными авто-редиректами, работой строго под `PROD_TEST_ACCOUNT`, немедленным `Cleanup` и остановкой мутаций при `CLEANUP_FAILED` / таймауте (`artifacts/<run_id>/test-execution.md`).
3. **`bug-reporting` (Шаг B.4):** загрузка `.opencode/skills/bug-reporting/SKILL.md` и регистрация инцидентов продакшена в Jira (с метками `Production` / `Hotfix`, `Affects Version = <Release Version>` и приоритетом по степени влияния) в `artifacts/<run_id>/bugs-report.md`.
4. **`release-regression` (Шаг B.5):** оценка результатов обязательных и `Optional` проверок, статуса `Cleanup`, вынесение `Run Status` и `Quality Verdict` (`STABLE` / `HOTFIX_REQUIRED` / `ROLLBACK_RECOMMENDED` / `INCOMPLETE_PROD_CHECK`), выпуск `artifacts/<run_id>/post-release-report.md` и эскалация при `Quality Verdict != STABLE`.

---

## Inputs

- Ключ проекта Jira (`Jira Project Key`) и версия релиза (`Release Version / Fix Version`, например `v2.14.0`).
- Код проекта Qase (`Qase Project Code`) и теги/сьюты скоупа (`smoke`, `regression` для предрелиза; `prod-safe-smoke` для прода).
- Целевой адрес стенда: `Stage / Pre-prod Base URL` (для `release_regression`) или `Production Base URL` (для `post_release_smoke`).
- Реквизиты выделенного тестового аккаунта на проде (`PROD_TEST_ACCOUNT` из переменных окружения `.env` — обязательны при наличии мутирующих кейсов в `prod-safe-smoke`).
- Пороги качества (`Release Quality Thresholds`: `Smoke Pass Rate = 100%`, `Regression Pass Rate >= 95%`, `Overall Blocked Rate <= 5%`, `Open Blockers/Criticals = 0`, `Mandatory Prod Smoke = 100%`).
- Флаг остановки после падения Smoke (`fail_fast`, по умолчанию `false` — при падении Smoke агент фиксирует `NO-GO`, но продолжает полный прогон `Regression`).

---

## Procedure A: Предрелизный регресс (`Run Mode = release_regression`)

1. **Аудит состава релиза в Jira (`Fix Version Audit`):**
   - Выгрузи все задачи (`Story`, `Task`, `Bug`) с `Fix Version = <Release Version>`.
   - Раздели баги релиза на открытые/в работе (`In Progress`, `Open`, `Reopened` — потенциальные блокеры релиза) и переведённые в статус готовности к проверке (`Ready for QA` / `Resolved` / `Fixed` — кандидаты на ретест).
2. **Сборка скоупа в Qase, защита от пустого скоупа и создание `Release Test Run`:**
   - Сформируй два независимых среза по уникальным `Qase Case ID`:
     - **`Smoke Scope`:** все уникальные кейсы с тегом `smoke`.
     - **`Regression Scope`:** все уникальные кейсы с тегом `regression` + кейсы всех задач и багов из `Fix Version` по тегам ключей Jira (без дублей внутри среза).
   - Если один кейс имеет оба тега (`smoke` и `regression`), он входит в каждый срез, но учитывается **строго один раз** в знаменателе соответствующей метрики.
   - **Защита от пустого скоупа (`EMPTY_TEST_SCOPE`):** если обязательный срез (`Smoke Scope` или `Regression Scope`) пуст (`0` кейсов), запрещено выносить `GO` — зафиксируй `EMPTY_TEST_SCOPE`, сформируй отчёт и эскалируй пользователю (`Run Status = REQUIRES_HUMAN_DECISION`).
   - Создай в Qase новый уникальный `Test Run` (`Release Regression <Release Version> [<run_id>]`) и сохрани план скоупа и ID прогона в `artifacts/<run_id>/test-model.md`.
3. **Делегирование прогона и ретеста (`→ skill: test-execution`):**
   - Передай управление в **`test-execution`** для выполнения `Smoke Scope`, `Regression Scope` и ретеста предрелизных багов из `Fix Version` (с `Impact Analysis`) на `Stage` стенде.
   - При падении `Smoke` зафиксируй `Quality Verdict = NO-GO`, но при `fail_fast = false` продолжи прогон `Regression Scope` для сбора всех дефектов за один проход.
4. **Делегирование обработки дефектов и ретеста в Jira (`→ skill: bug-reporting`):**
   - Передай итоги из `test-execution.md` в **`bug-reporting`** (Части A и C) для создания новых багов с `Affects Version / Fix Version = <Release Version>` и закрытия/переоткрытия предрелизных багов из `Fix Version`.
5. **Расчёт метрик готовности и выпуск `release-report.md`:**
   - **Строгие формулы расчёта (ни `Failed`, ни `Blocked`, ни `Untested`, ни `Skipped` не считаются `Passed`):**
     - `Smoke Pass Rate = (Passed_smoke / Unique_Total_smoke) * 100%` (по уникальным кейсам `Smoke Scope`);
     - `Regression Pass Rate = (Passed_reg / Unique_Total_reg) * 100%` (по уникальным кейсам `Regression Scope`);
     - `Overall Blocked Rate = (Blocked_unique / Unique_Total_run) * 100%` (строго по уникальным `Qase Case ID` всего прогона без двойного учёта).
   - Вынеси **`Quality Verdict`**:
     - **`GO`:** `Smoke Pass Rate == 100%` (0 `Failed` и 0 `Blocked` в Smoke), `Regression Pass Rate >= 95%`, `Overall Blocked Rate <= 5%`, `0 открытых Blocker/Critical багов`, `0 незавершённых задач в Fix Version`, `Unique_Total > 0`.
     - **`NO-GO`:** нарушено хотя бы одно условие (включая `EMPTY_TEST_SCOPE`, превышение `Blocked > 5%` или снижение `Regression Pass Rate < 95%` из-за заблокированных/пропущенных тестов).
   - Зафиксируй отдельно **`Run Status`** (`SUCCESS` | `PARTIAL` | `REQUIRES_HUMAN_DECISION`) и **`Quality Verdict`** (`GO` | `NO-GO`) в `artifacts/<run_id>/release-report.md` и передай на утверждение человеку.

---

## Procedure B: Пострелизный смоук на продакшене (`Run Mode = post_release_smoke`)

1. **Отбор и классификация тестов (`Prod Controlled-Smoke Guard`):**
   - Выбери из Qase все уникальные кейсы с общим тегом **`prod-safe-smoke`**, а также кейсы задач текущего релиза (`Fix Version = <Release Version>`), имеющие пометку/тег `prod-safe-smoke`. Если у новых задач из `Fix Version` есть неразрушающие `Read-Only` кейсы без тега `prod-safe-smoke`, выведи их отдельным списком как кандидатов на шаге подтверждения.
   - Раздели отобранные кейсы на **`Mandatory`** (критический бизнес-путь, влияющий на итоговый статус `STABLE`) и **`Optional`** (дополнительные наблюдения, не блокирующие `STABLE`).
   - Классифицируй каждый кейс по безопасности (`Read-Only` или `Controlled Mutation + Cleanup` под `PROD_TEST_ACCOUNT`) и исключи любые неклассифицированные кейсы, кейсы без `Cleanup` или при отсутствии `PROD_TEST_ACCOUNT` (`SKIPPED_UNSAFE_FOR_PROD`).
   - **Защита от пустого скоупа (`EMPTY_TEST_SCOPE`):** если осталось `0` обязательных (`Mandatory`) исполняемых кейсов, запрещено ставить `STABLE` — зафиксируй `EMPTY_TEST_SCOPE` и эскалируй человеку (`Run Status = REQUIRES_HUMAN_DECISION`, `Quality Verdict = INCOMPLETE_PROD_CHECK`).
   - Сохрани финальный список кейсов в `artifacts/<run_id>/test-model.md`.
2. **Обязательное подтверждение человека и создание `Test Run` (`Human in the Loop`):**
   - Покажи пользователю точный список кейсов (`Qase ID`, название, `Mandatory/Optional`, тип безопасности и план `Cleanup`), маскированный идентификатор `PROD_TEST_ACCOUNT` и `Production Base URL`, и **дождись явного ответа пользователя**.
   - После получения подтверждения создай в Qase новый уникальный `Test Run` (`Post-Release Prod Smoke <Release Version> [<run_id>]`) и сохрани его ID в `test-model.md`.
3. **Делегирование выполнения и `Cleanup` (`→ skill: test-execution`):**
   - Передай управление в **`test-execution`** для выполнения проверок на `Production` с соблюдением `Rule 1` (отключённые авто-редиректы, работа строго под `PROD_TEST_ACCOUNT`, немедленный `Cleanup` только для сущностей текущего `run_id` и немедленная остановка мутаций при `CLEANUP_FAILED` или таймауте мутации).
4. **Делегирование регистрации инцидентов (`→ skill: bug-reporting`):**
   - При наличии падений (`Failed`) передай данные в **`bug-reporting`** (Часть A) для создания инцидентов продакшена в Jira с метками `Production` / `Hotfix`, `Affects Version = <Release Version>` и приоритетом по степени влияния дефекта.
5. **Выпуск `post-release-report.md` и эскалация:**
   - Сформируй `artifacts/<run_id>/post-release-report.md` с раздельными статусами **`Run Status`** и **`Quality Verdict`**:
     - **`STABLE`** — 100% обязательных (`Mandatory`) `prod-safe-smoke` тестов прошли успешно (`0 Failed` и `0 Blocked` среди обязательных), все выполненные мутирующие проверки завершены очисткой (`CLEANUP_OK`), а любые замечания по `Optional`-кейсам зафиксированы отдельно в отчёте и Jira без нарушения критического пути;
     - **`HOTFIX_REQUIRED`** — подтверждён дефект продукта в обязательном кейсе вне критического бизнес-пути (при подтверждённом `CLEANUP_OK`);
     - **`ROLLBACK_RECOMMENDED`** — подтверждён дефект продукта на критическом бизнес-пути;
     - **`INCOMPLETE_PROD_CHECK`** — сработал `CLEANUP_FAILED`, неопределённый результат мутации после таймаута, `EMPTY_TEST_SCOPE` или сбой окружения.
   - Если `Quality Verdict != STABLE` или возник сбой очистки/таймаут, немедленно эскалируй отчёт пользователю.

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

- Порядок совместного применения навыков (`release-regression` → `test-execution` → `bug-reporting` → `release-regression`) строго соблюдён без дублирования их процедур.
- В `release_regression`: проверен весь состав `Fix Version`, метрики рассчитаны строго по уникальным `Qase Case ID` с включением `Blocked`/`Untested`/`Skipped` в знаменатель как непройденных, результаты записаны в новый `Qase Test Run`, вердикт `GO` не выставлен при `EMPTY_TEST_SCOPE` или нарушении порогов (`Smoke < 100%`, `Regression < 95%`, `Overall Blocked > 5%`).
- В `post_release_smoke`: получено явное разрешение человека до старта, соблюдены все требования `Rule 1` через `test-execution`, а вердикт `STABLE` выставлен только при 100% прохождении обязательных проверок и подтверждённом `CLEANUP_OK`.

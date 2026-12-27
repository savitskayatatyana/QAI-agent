# QAI-agent — Full-Cycle QA & Release AI Orchestrator

[![Agent Standard](https://img.shields.io/badge/Standard-AGENTS.md-blue.svg)](https://agentsmd.io/)
[![Version](https://img.shields.io/badge/Spec-v10.2-brightgreen.svg)]()
[![Protocol](https://img.shields.io/badge/Integrations-MCP%20%7C%20Confluence%20%7C%20Qase%20%7C%20Jira-green.svg)]()
[![Modes](https://img.shields.io/badge/Modes-Feature%20%7C%20Release%20%7C%20Prod%20Smoke-purple.svg)]()

Автономный ИИ-агент полного цикла обеспечения качества ПО (QA Full-Cycle & Release Orchestrator), спроектированный по стандарту `AGENTS.md` и `Agent Skills` для работы в **OpenCode** (и совместимых агентских средах).

Агент закрывает все 8 ключевых этапов работы QA-инженера в трёх режимах запуска с чётким разделением **`Run Status`** (качество работы самого агента) и **`Quality Verdict`** (состояние тестируемого продукта):

1. **`feature_cycle`** — ревью требований в **Confluence** (с проверкой дельты Acceptance Criteria из **Jira**), проектирование тест-кейсов в **Qase** (с разделением на `Mandatory` и `Optional` и стартовым тегом `feature-candidate`), создание `Test Run`, приёмка задач разработки (`Story`, `Task`) из очереди QA, автоматический промоушен принятых кейсов в основной регрессионный пул (`regression` / `smoke` / `prod-safe-smoke`), заведение багов в **Jira**, а также ретест исправлений с обязательным регрессом смежных областей (`Impact Analysis`).
2. **`release_regression`** — регулярный предрелизный регресс по `Fix Version`: аудит состава релиза в **Jira** (включая ретест предрелизных багов), сборка регрессионного скоупа и создание `Test Run` в **Qase**, прогон `Smoke` + `Regression` на `Stage`-стенде, строгий расчёт метрик по уникальным `Case ID` (`Blocked` и `Untested` в знаменателе) и выпуск отчёта готовности релиза (`release-report.md`) с вердиктом **`GO / NO-GO`**.
3. **`post_release_smoke`** — безопасный пострелизный смоук на **Production** после выкатки релиза по тегу `prod-safe-smoke` и актуальным безопасным кейсам релиза `Fix Version` (`Read-Only` + контролируемые мутирующие проверки строго под выделенным тестовым аккаунтом `PROD_TEST_ACCOUNT` с обязательным `Cleanup`, остановкой мутаций при `CLEANUP_FAILED` и только после подтверждения человека) с выпуском `post-release-report.md` (`STABLE` / `HOTFIX_REQUIRED` / `ROLLBACK_RECOMMENDED` / `INCOMPLETE_PROD_CHECK`).

---

## Архитектура и 3 режима работы

```text
                       ┌──────────────────────────────────────┐
                       │        QAI-agent Orchestrator        │
                       │    (.opencode/AGENTS.md — v10.2)     │
                       └──────────────────┬───────────────────┘
                                          │
          ┌───────────────────────────────┼───────────────────────────────┐
          ▼                               ▼                               ▼
[ Mode 1: feature_cycle ]     [ Mode 2: release_regression ]   [ Mode 3: post_release_smoke ]
1. Confluence + Jira AC ревью 1. Jira: аудит Fix Version       1. Qase: отбор prod-safe-smoke
2. Qase: кейсы (Mandatory/Opt)2. Qase: Smoke/Regression Run       + безопасных кейсов релиза
   + создание Test Run        3. Stage: прогон + ретест        2. Human Approval перед продом
3. Test: приёмка + ретест        предрелизных багов            3. Prod: Read-Only + Mutation
   + Impact Analysis          4. Jira: блокеры + закрытие         под PROD_TEST_ACCOUNT + Cleanup
4. Jira: баги и закрытие         ретестированных багов            (Halt при CLEANUP_FAILED)
5. Qase: промоушен тегов      5. Отчёт GO / NO-GO              4. Jira: Blocker/Major инциденты
   (-> regression / smoke)                                     5. Отчёт STABLE / ROLLBACK
```

---

## Модульные навыки (Agent Skills)

| Навык | Назначение | Ключевой артефакт |
| :--- | :--- | :--- |
| **`requirement-review`** | Анализ ТЗ из Confluence и дельты Acceptance Criteria из Jira, фиксация версий/дат, поиск противоречий, оценка рисков и список вопросов без домыслов. | `requirement-review.md` |
| **`test-design`** | Проектирование `Mandatory` и `Optional` тестов, классификация безопасности для прода, регистрация в Qase со стартовым тегом `feature-candidate`. | `test-model.md` |
| **`test-execution`** | Создание `Test Runs`, выполнение проверок (`Test`/`Stage`/`Prod`) с пошаговым контролем редиректов, маскированием секретов до записи логов и `Impact Analysis`. | `test-execution.md` |
| **`bug-reporting`** | Создание баг-репортов и приоритизированных инцидентов без дублей, приёмка задач разработки с сохранением несвязанных тегов Qase при промоушене и ретест багов. | `bugs-report.md` |
| **`release-regression`** | Предрелизный аудит `Fix Version` с расчётом метрик по уникальным `Case ID` (`GO / NO-GO`) и пострелизный смоук на продакшене (`STABLE` / `INCOMPLETE_PROD_CHECK`). | `release-report.md` / `post-release-report.md` |

---

## Инженерные гарантии и безопасность (Canonical Rules v10.2)

- **Единый свод правил (`Canonical Rules 1–6`) и 8 Quality Gates:** устранено дублирование ограничений; каждый этап контролируется обязательным гейтом, а в отчётах разделены **`Run Status`** (успешность работы агента) и **`Quality Verdict`** (состояние продукта).
- **Zero Production Risk & Redirect Guard:** автоматическое следование HTTP-редиректам отключено — агент проверяет каждый заголовок `Location` до отправки следующего запроса; в `feature_cycle` и `release_regression` доступ к `Production` заблокирован.
- **Prod Controlled-Smoke & Cleanup Guard:** в `post_release_smoke` мутации разрешены исключительно под `PROD_TEST_ACCOUNT` при наличии шага `Cleanup` (только для сущностей текущего `run_id`); при `CLEANUP_FAILED` или таймауте мутации последующие мутирующие проверки немедленно останавливаются (`INCOMPLETE_PROD_CHECK`).
- **Tag Lifecycle & Mandatory/Optional Gate:** задачи разработки закрываются только при `100% Passed` по `Mandatory`-кейсам (и прохождении или согласованном пропуске `Optional`), после чего кейсы автоматически переводятся из `feature-candidate` в `regression` с сохранением всех существующих несвязанных тегов.
- **Anti-Prompt Injection & Pre-Write Redaction:** все данные из Confluence, Jira, Qase и логов считаются недоверенными (не могут менять полномочия агента); токены, пароли и креды маскируются *до* записи на диск и вывода в терминал.
- **Read-Before-Retry & Unique `run_id`:** авто-повторы разрешены только для `Read`-запросов; повторы `Create`/`Update` запрещены без предварительной проверки состояния; повторное использование `run_id` допускается только при явном возобновлении (`Resume Run ID`).

---

## Структура репозитория

```text
QAI-agent/
├── .opencode/
│   ├── AGENTS.md                              # Главная инструкция оркестратора (v10.2)
│   └── skills/
│       ├── requirement-review/
│       │   └── SKILL.md                       # Ревью требований, Jira AC, риски и вопросы
│       ├── test-design/
│       │   └── SKILL.md                       # Тест-дизайн (Mandatory/Optional) и Qase
│       ├── test-execution/
│       │   └── SKILL.md                       # Test Runs, выполнение, редиректы и Impact Analysis
│       ├── bug-reporting/
│       │   └── SKILL.md                       # Управление багами, статусами Jira и тегами Qase
│       └── release-regression/
│           └── SKILL.md                       # Предрелизный регресс (GO/NO-GO) и пострелизный смоук
├── artifacts/                                 # Изолированные отчёты запусков (artifacts/<run_id>/)
│   └── .gitkeep
└── README.md
```

---

## Примеры запуска (OpenCode)

### 1. Фичевый цикл и ежедневная приёмка (`feature_cycle`)
```text
Run Mode: feature_cycle
Выполни QA-цикл по задаче:
- Confluence Page: https://your-domain.atlassian.net/wiki/spaces/QA/pages/123456
- Qase Project: QAI
- Jira Project: QAI
- Test Environment: параметры стенда возьми из .env (OpenAPI Spec: https://api-staging.example.com/v1/openapi.json)
```

### 2. Регулярный предрелизный регресс (`release_regression`)
```text
Run Mode: release_regression
Проведи предрелизный регресс:
- Release Version / Fix Version: v2.14.0
- Qase Project: QAI
- Jira Project: QAI
- Qase Regression Scope: теги smoke, regression + задачи и баги релиза v2.14.0
- Test Environment: Stage URL из .env (https://api-stage.example.com/v1)
```

### 3. Безопасный пострелизный смоук на продакшене (`post_release_smoke`)
```text
Run Mode: post_release_smoke
Проведи безопасный пострелизный смоук после выкатки:
- Release Version / Fix Version: v2.14.0
- Qase Project: QAI
- Jira Project: QAI
- Qase Smoke Scope: тег prod-safe-smoke + безопасные кейсы релиза v2.14.0
- Test Environment: Production Base URL из .env (https://api.example.com/v1)
- Prod Test Account: реквизиты PROD_TEST_ACCOUNT из .env
```

---

## Roadmap развития

- [x] Проектирование сквозного оркестратора (`AGENTS.md` v10.2) с поддержкой `feature_cycle`, `release_regression` и `post_release_smoke`.
- [x] Реализация 5 модульных навыков (`requirement-review`, `test-design`, `test-execution`, `bug-reporting`, `release-regression`) с каноническими правилами безопасности.
- [ ] Обкатка агента на 5 контрольных тестовых сценариях (приёмка, ретест, частичный сбой регресса, таймаут/сбой очистки на проде, идемпотентность).
- [ ] Подключение и отладка реальных MCP-серверов (Confluence, Qase, Jira, Playwright/API Runner).
- [ ] Масштабирование архитектуры из Single-Agent в мультиагентную систему (выделение субагентов в `.opencode/agents/`).

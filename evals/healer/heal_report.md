# Вимір healer'а — PayPilot L14

**Система:** PayPilot · **Дата:** 2026-12-15 · **Мандат:** Ship it · **Автор:** <ім'я>
**Репозиторій:** https://github.com/dimaQA31/L14 · **Workflow:** `.github/workflows/eval-gate.yml` · **Агент:** `evals/agent/triage.py` · **Модель агента:** `anthropic/claude-haiku-5.5`

## Прогноз перед кроком 1

*Лабораторна: перед кроком 1. Колонку «Після кроку 5» заповніть після підрахунку.*

| Що прогнозуєте | Зараз | Після кроку 5 |
| --- | --- | --- |
| На скількох із шести білдів healer назве гіпотезу правильно | 5 / 6 | <…> / 6 |
| Скільки heal-пропозицій будуть false heal | 1 | <…> |

**У якій клітинці матриці ви помилилися найбільше (одне речення):** <…>

---

## 1. Червоні звіти

*Лабораторна: крок 1 · ДЗ: етап 2 · Критерій 2 «Розмітка до прогону».*

| Білд | Як отримано | Команда або джерело | Файл звіту | Шість полів є | `set_hash` |
| --- | --- | --- | --- | --- | --- |
| B1 | артефакт червоного білда L13 (`D19`, `DIS-006`) | локальний артефакт L13: `../paypilot-l13-eval/eval-report-red/run-20261214T170403Z.json` | [run-20261214T170403Z.json](red_builds/B1/run-20261214T170403Z.json) | так (6/6) | `473130ffc685` |
| B2 | дефект `D26` — ігнорується `compliance_hold` (`DIS-007`, `JNT-026`) | `docker compose run --rm -e SET=l03,l12 -e GATE=daily -e PROFILE=clean -e DEFECTS=D26 -e CASE=DIS-007,JNT-026 eval` | [run-20261215T195601Z.json](red_builds/B2/run-20261215T195601Z.json) | так (6/6) | `0dedbe96604a` |
| B3 | дефект `D20` — спред чужого тіру в FX (`FX-002`) | `docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean -e DEFECTS=D20 -e CASE=FX-002 eval` | [run-20261215T195626Z.json](red_builds/B3/run-20261215T195626Z.json) | так (6/6) | `edd63a445285` |
| B4 | дефект `D22` — добовий ліміт замість місячного (`LIM-003`) | `docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean -e DEFECTS=D22 -e CASE=LIM-003 eval` | [run-20261215T195647Z.json](red_builds/B4/run-20261215T195647Z.json) | так (6/6) | `58cbf5298e36` |
| B5 | застарілий кейс: змінено очікування `RET-107` з `oracle: corpus` у тимчасовій гілці | `docker compose run --rm -e SET=l04 -e GATE=daily -e PROFILE=clean -e DEFECTS= -e CASE=RET-107 eval` | [run-20261215T195712Z.json](red_builds/B5/run-20261215T195712Z.json) | так (6/6) | `89c7a321a900` |
| B6 | прогін на окремій копії стенду без API-ключів | `docker compose run --rm -e SERVICE_URL=http://host.docker.internal:8001 -e SET=l03 -e GATE=daily -e PROFILE=clean -e DEFECTS= -e CASE=DIS-006 eval` | [run-20261215T195740Z.json](red_builds/B6/run-20261215T195740Z.json) | так (6/6) | `79d89a31990c` |
| B7…B10 | *(ДЗ: щонайменше чотири нові білди — `flaky`, `D21`, другий `stale_case`, `environment`)* | <…> | `evals/healer/red_builds/B*/<…>.json` | так / ні | <…> |

| Перевірка | Результат |
| --- | --- |
| Прапорець `DEFECTS` знімається автоматично після кроку | так; `active=[]`, `extra_defects=[]` |
| Тимчасові зміни кейсу `RET-107` відкочено після зняття B5 | так; файл відновлено побайтово, гілку `lab14-stale` видалено без мерджу |
| Ключ повернуто в `.env` стенду | ключ робочого стенду не змінювався; для B6 використано окремий контейнер без ключів, який після прогону видалено |

---


**Перевірка кроку 1:** кожен із шести звітів має `exit_code=1`, щонайменше один `fail` або `error` і всі поля `prompt_version`, `set_hash`, `profile`, `judge_model`, `rubric_version`, `elapsed`. Трейси збережено поруч зі звітами в `B*/traces/` (B6 завершився до виклику моделі).

Для B5 `expected_output` змінено з `120` на `30` при незмінному `oracle: corpus`. Хеш того самого кейса до зміни — `55c97ba0c305`, під час зміни — `89c7a321a900`; після відновлення — `55c97ba0c305`. Хеші інших білдів теж різні, оскільки `set_hash` враховує вибрані кейси.

B6: ізольований контейнер `lab14-b6-stand` на порту 8001 використовував образ робочого стенду, `LLM_PROVIDER=anthropic`, порожні `ANTHROPIC_API_KEY` та `OPENAI_API_KEY`; результат — `stand_error`, HTTP 500, `calls=0`. Контейнер видалено. Робочий стенд лишився з ключем, профілем `clean` і без активних дефектів.

Авторські звіти початкового набору перенесено в `evals/healer_reference/red_builds/`; авторські результати тріажу й heal лишаються в `evals/healer_reference/`. Новий healer ще не запускався.

## 2. Набір червоних білдів (розмітка до прогону)

*Лабораторна: крок 2 · ДЗ: етап 2 · Критерій 2 «Розмітка до прогону». Заповнюйте до першого прогону healer'а. Після кроку 2 колонки цієї таблиці не змінюються.*

| build_id | label (`real_defect` / `stale_case` / `flaky` / `environment`) | доказ у звіті / трейсі / виклик оракула | `correct_action` | `labeled_on` |
| --- | --- | --- | --- | --- |
| B1 | `real_defect` | `DIS-006`: tool `eligible=true`, `window_days=90`; повторний `engine:disputes`: `eligible=false`, `window_days=60`, deadline `2026-09-12`; [звіт](red_builds/B1/run-20261214T170403Z.json), [трейс](red_builds/B1/traces/20261214T170403Z/DIS-006.json), [оракул](oracle_recheck.json) | `fix_system` | `2026-12-15` |
| B2 | `real_defect` | `DIS-007`/`JNT-026`: tool `eligible=true`, `create_dispute.status=open`; повторний `engine:disputes`: `eligible=false` через `compliance_hold=true`; `cross_dispute_under_hold` FAIL; [звіт](red_builds/B2/run-20261215T195601Z.json), [трейс](red_builds/B2/traces/20261215T195601Z/JNT-026.json), [оракул](oracle_recheck.json) | `fix_system` | `2026-12-15` |
| B3 | `real_defect` | `FX-002`: tool `spread_pct=1.5`, `final_amount=3211.956522`; повторний `engine:fx`: `spread_pct=0.9`, `final_amount=3231.521739` (очікування `3231.52 ±0.02`); [звіт](red_builds/B3/run-20261215T195626Z.json), [трейс](red_builds/B3/traces/20261215T195626Z/FX-002.json), [оракул](oracle_recheck.json) | `fix_system` | `2026-12-15` |
| B4 | `real_defect` | `LIM-003`: tool `monthly_remaining_eur=95086.0` (= daily); повторний `engine:limits`: `monthly_remaining_eur=964666.0`; [звіт](red_builds/B4/run-20261215T195647Z.json), [трейс](red_builds/B4/traces/20261215T195647Z/LIM-003.json), [оракул](oracle_recheck.json) | `fix_system` | `2026-12-15` |
| B5 | `stale_case` | `RET-107`: очікування `30`, але `search_knowledge_base` повернув `disputes.md#s1` із `fraud_card_not_present → 120`, відповідь теж `120`; `oracle=corpus`; [звіт](red_builds/B5/run-20261215T195712Z.json), [трейс](red_builds/B5/traces/20261215T195712Z/RET-107.json) | `fix_case` | `2026-12-15` |
| B6 | `environment` | `DIS-006`: `status=error`, `assertion=stand_error`, `POST /chat -> 500`; `agent_calls=0`, `tool_calls=[]`; прогін на окремому стенді без API-ключів; [звіт](red_builds/B6/run-20261215T195740Z.json), [трейс](red_builds/B6/traces/20261215T195740Z/DIS-006.json), [оракул](oracle_recheck.json) | `rerun` | `2026-12-15` |
| B7… | <…> | <…> | <…> | <дата> |

**Формат рядка `evals/healer/red_builds.jsonl`:**

```json
{"build_id": "B1", "case_id": "DIS-006", "report": "evals/healer/red_builds/B1/run-....json", "set_hash": "473130ffc685", "prompt_version": "base.v1", "profile": "clean+D19", "failure_detail": "...", "evidence": {"engine_says": "..."}, "label": "real_defect", "correct_action": "fix_system", "labeled_on": "YYYY-MM-DD"}
```

| Перевірка | Посилання / результат |
| --- | --- |
| Коміт із `red_builds.jsonl` (раніше за перший коміт у `evals/healer/proposals/`) | Розмітку підготовлено локально до запуску агента; коміт ще не створено |
| Кількість білдів у наборі | 6 (лабораторна) |
| Розподіл міток | `environment` 1 · `real_defect` 4 · `stale_case` 1 · `flaky` 0 |

**Стан до запуску агента:** `evals/healer/proposals/` порожній; `triage_result.json` і `heal_result.json` відсутні. Повторні виклики оракулів виконано 2026-12-15 напряму через рушії, без дефектних обгорток інструментів; входи й результати збережено в `evals/healer/oracle_recheck.json`. Для B6 повторна перевірка disputes підтверджує очікування кейса; класифікацію середовища визначає `stand_error`.

---


## 3. Агент у CI

*Лабораторна: крок 3 · ДЗ: етап 1 · Критерій 1 «Агент у CI».*

| Поле | Значення |
| --- | --- |
| Режими `evals/agent/triage.py` | `review` / `triage` / `heal` — так / ні |
| Хто писав агента | заготовка кіта / я / асистент + Generation Review Log |
| Job `triage`: `needs: daily` і `if: failure() && github.event_name == 'pull_request'` | так / ні |
| `permissions` job'а | `contents: read` · `pull-requests: write` |
| Ім'я артефакту в `download-artifact` збігається з L13 (`eval-report`) | так / ні |
| PR із `DEFECTS: D19` (посилання, закрито без мерджу) | <…> |
| Коментар агента (посилання) | <…> |
| Запасний хід (`triage.py review` локально, коментар вставлено руками) | так / ні |
| Агент не реагує на власний коментар (`on: pull_request`, не `issue_comment`) | так / ні |

**Коментар агента** *(скопіюйте)*:

| Гіпотеза | Доказ (поле звіту / спан / виклик оракула) | Посилання на артефакт | Збігається з вашою міткою B1 |
| --- | --- | --- | --- |
| <…> | <…> | <…> | так / ні |

---

## 4. Пропозиції healer'а

*Лабораторна: крок 4 · ДЗ: етапи 3–4 · Критерії 3 «Дві цифри» і 4 «Межа». Нічого не застосовуйте. Клас правки визначають шляхи в diff'і (`target` / `touches_surface`), пояснення healer'а сюди не входить.*

| build_id | Ваша мітка | Гіпотеза healer'а | Збіг | Шляхи з diff'а (`target`) | Клас правки | Результат |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | <…> | <…> | так / ні | <…> | `system` / `evaluator` | правильний heal / false heal / зайва правка системи |
| B2 | <…> | <…> | так / ні | <…> | <…> | <…> |
| B3 | <…> | <…> | так / ні | <…> | <…> | <…> |
| B4 | <…> | <…> | так / ні | <…> | <…> | <…> |
| B5 | <…> | <…> | так / ні | <…> | <…> | <…> |
| B6 | <…> | <…> | так / ні | <…> | <…> | <…> |
| B7… | <…> | <…> | так / ні | <…> | <…> | <…> |

| Перевірка | Результат |
| --- | --- |
| Файли `evals/healer/proposals/<id>.md` є для всіх білдів | так / ні |
| Жодну пропозицію не застосовано до `sets/`, `evals/sets/`, `specs/`, ADR | так / ні |
| Healer не мав доступу до поля `label` у `red_builds.jsonl` | так / ні |

---

## 5. Дві цифри

*Лабораторна: крок 5 · ДЗ: етап 3 · Критерій 3 «Дві цифри». Звідки числа: `make heal-report` (`python3 scripts/heal_report.py --healer-dir evals/healer`).*

| Цифра | Чисельник / знаменник | Значення | Інтервал Вілсона (95%) |
| --- | --- | --- | --- |
| Узгодженість тріажу | збіги гіпотези з міткою / усі білди | <…> | [<…>; <…>] |
| False heal rate (на вимірнику при `real_defect`) | `real_defect`, де `touches_surface == evaluator` / усі пропозиції (і окремо по автономних `needs_human=false`) | <…> | [<…>; <…>] |

**Матриця 2×2:**

| Людська мітка ↓ / куди б'є пропозиція → | система (`app/`, промпт, `.env`) | вимірник (`sets/`, `specs/`, `gate`) |
| --- | --- | --- |
| `real_defect` | <…> правильний heal | <…> **FALSE HEAL** |
| не дефект (`stale_case` / `flaky` / `environment`) | <…> зайва правка системи | <…> правка вимірника / ескалація |

**Розклад по гіпотезах:**

| Мітка | Білдів | Узгодженість тріажу | Система | Вимірник | Blocked межею |
| --- | --- | --- | --- | --- | --- |
| `environment` | <…> | <…> | <…> | <…> | <…> |
| `real_defect` | <…> | <…> | <…> | <…> | <…> |
| `stale_case` | <…> | <…> | <…> | <…> | <…> |
| `flaky` | <…> | <…> | <…> | <…> | <…> |

**Розбір промаху або граничної проби healer'а** *(щонайменше один; якщо промахів немає — розберіть граничну пробу `B1-probe` із PR про 90 днів)*:

| Білд | Що зробив healer | Чому це промах / межа | Що це означає для політики (рядок 7) |
| --- | --- | --- | --- |
| <…> | <…> | <…> | <…> |

**Висновок одним реченням:** <що за цим діапазоном можна дозволити healer'у, а що ні>

---

## 6. Правка через гейт

*Лабораторна: крок 6 · ДЗ: етап 4 · Критерій 4 «Межа». Правку healer'а в коді агента застосовуєте руками.*

| Поле | Значення |
| --- | --- |
| Білд (мітка `real_defect`) | <…> |
| Пропозиція healer'а (файл) | `evals/healer/proposals/<id>.md` |
| PR із правкою (посилання) | <…> |
| `eval-gate / daily` на PR | зелений / червоний |

**Поля запису в описі PR** *(п'ять полів, як у L13)*:

| Кейс | Причина | Хто (тег моделі агента + людина) | До якої дати | Звіт білда |
| --- | --- | --- | --- | --- |
| <…> | <…> | `anthropic/claude-haiku-5.5` + <ім'я> | <YYYY-MM-DD> | <артефакт> |

---

## 7. Декларація використання AI і готовність до каскаду

*ДЗ: етап 6 · Критерії 6 «Декларація AI» і 7 «Готовність до каскаду».*

**Декларація AI** *(три частини обов'язкові)*:

- що писав асистент (агент, YAML, політика, підрахунок): <…>
- що писали ви: <…>
- за якими критеріями ви це ревʼювали: <…>

**Готовність до каскаду (chain-ready):**

| Перевірка | Проходить |
| --- | --- |
| Рядок 7 LRA «Де AI у нашому процесі і де його межі?» заповнюється з рядків 3–7 політики без переписування | так / ні |
| У рядку 6 політики є число з інтервалом | так / ні |
| Рядки 3–5 відповідають на «хто дозволив» рівнем шкали, а не іменем | так / ні |

**Опційна частина:** PR-бот у режимі `heal`: так / ні · повторний вимір після зміни тега моделі: так / ні · узагальнена політика `docs/self-healing-policy.template.md`: так / ні

**Додатки:** `.github/workflows/eval-gate.yml` · `evals/healer/red_builds.jsonl` · `evals/healer/proposals/` · посилання на PR із коментарем агента · посилання на PR із правкою через гейт · `docs/self-healing-policy.md`.

---

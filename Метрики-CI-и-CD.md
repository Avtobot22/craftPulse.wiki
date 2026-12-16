[Документация](https://github.com/Avtobot22/craftPulse/wiki/Home) / [ТЗ](https://github.com/Avtobot22/craftPulse/wiki/Техническое-задание) / [Метрики](https://github.com/Avtobot22/craftPulse/wiki/Метрики)

[Надёжность CI](https://github.com/Avtobot22/craftPulse/wiki/Метрики-CI-и-CD#надёжность-ci) · [Скорость, очереди и ресурсы](https://github.com/Avtobot22/craftPulse/wiki/Метрики-CI-и-CD#скорость-очереди-и-ресурсы) · [Данные тестов и покрытия](https://github.com/Avtobot22/craftPulse/wiki/Метрики-CI-и-CD#данные-тестов-и-покрытия) · [Конфигурация и политика CI](https://github.com/Avtobot22/craftPulse/wiki/Метрики-CI-и-CD#конфигурация-и-политика-ci) · [Доставка и расширение DORA](https://github.com/Avtobot22/craftPulse/wiki/Метрики-CI-и-CD#доставка-и-расширение-dora)

## CI/CD

## Надёжность CI

Формулы долей ниже ×100%. Срез по pipeline definition/component/branch class/source/config version; completion cohort определяется `finished_at` в окне, pipeline без terminal outcome в знаменатель завершённых не входит.

| ID | Метрика / формула | Источник / единица | Этап и решение |
|---|---|---|---|
| <a id="i01"></a>I01 | Финальная успешность: terminal success / (terminal success+failed+timeout+unstable по mapping) | К runs/jobs; % и n | M0. Canceled/skipped/manual separate; native status рядом |
| <a id="i02"></a>I02 | First-pass success: logical checks, прошедшие на первой попытке / checks с известным first outcome | К attempts; % и n | M0. Final outcome и полнота first attempts отдельно |
| <a id="i03"></a>I03 | Проверки со сменой fail→pass: comparable logical checks с такой цепочкой / comparable checks с complete attempts | К/С; % и n | M0. Называть observed retry flip, не confirmed flaky test |
| <a id="i04"></a>I04 | Retry overhead: число attempts сверх первой и их суммарное execution time | К attempts; count/job-min | M0. Неполная история даёт lower bound, не точный total |
| <a id="i05"></a>I05 | Success с разрешёнными падениями: successful pipeline runs с ≥1 финально failed allow_failure job / successful complete runs | К GitLab/jobs; % и n | M0. Ранее упавший, затем успешный attempt идёт в I03; не маскировать одним счётчиком |
| <a id="i06"></a>I06 | Распределение исходов: success/failure/timeout/canceled/skipped/manual/unstable/unknown | К; count/% каждого | M0. Нельзя удалить 80% cancellations и назвать оставшиеся 100% success здоровьем всего CI |
| <a id="i07"></a>I07 | Причины failure: infra/code/test/scan/policy/unknown по evidence provider | К+О; counts | M0 native reason, M1 классификация. Unknown не приписывать flaky tests |
| <a id="i08"></a>I08 | Missing required checks: обязательные logical checks без outcome / expected checks | Policy+run graph; count и % | M0 если expected checks задан. Без expected graph нельзя вычислить полный знаменатель |
| <a id="i09"></a>I09 | Missing/invalid reports: expected report scopes без валидного complete report | О manifest+policy; count/% | M0. Пустой валидный отчёт отличается от отсутствующего файла |
| <a id="i10"></a>I10 | Completeness источника: complete imported runs/known eligible runs, pagination/truncation и missing attempts | К import ledger; % и состояния | M0. Если total unknown - показываем count imported и bound вместо выдуманного % |

## Скорость, очереди и ресурсы

| ID | Метрика / формула | Источник / единица | Этап и решение |
|---|---|---|---|
| <a id="i11"></a>I11 | Wall duration run: finished−started; end-to-end latency: finished−created отдельно | К dates; сек p50/p85/p95 | M0. Разные definitions у providers храним явно |
| <a id="i12"></a>I12 | Runner queue: started−queued timestamp logical attempt при наличии | К; сек и n | M0 GitLab native queue; отсутствие queued timestamp не заменяется произвольным created_at |
| <a id="i13"></a>I13 | Execution consumption: sum attempt execution duration | К jobs; job-min | M0. Это расход параллельных jobs, не wall time и не CPU usage |
| <a id="i14"></a>I14 | Critical path: самый длинный зависимый путь workflow с учётом временной модели | К DAG+dates/О spans; сек | M1. Неполный graph → unknown; сумма всех jobs не critical path |
| <a id="i15"></a>I15 | Time to first actionable failure: first required failing result−pipeline created | К graph+outcomes; сек | M1. Observed failure feedback, не время прочтения человеком |
| <a id="i16"></a>I16 | Time to green: first required all-success state−logical run start, включая observed retries | К attempts+graph; сек и censored count | M1. Незавершённые серии не выбрасываются молча; manual pauses отдельно |
| <a id="i17"></a>I17 | Nightly duration/outcomes по suite/config cohort | К scheduled+О; сек/статусы | M0. Не смешивать семичасовой e2e с MR lint в общей средней |
| <a id="i18"></a>I18 | Расчётная стоимость: sum runtime units × ставка class, фиксированные fees отдельно | Billing/rates+I13; валюта | M2. При отсутствии ставки только job-min. Счёт поставщика и оценку различать |

## Данные тестов и покрытия

| ID | Метрика / формула | Источник / единица | Этап и ограничение |
|---|---|---|---|
| <a id="i19"></a>I19 | Outcomes tests: pass/fail/error/skip, distinct case и executions отдельно | О JUnit/native; count | M0. Один case в 8 matrix configs - 8 configurations, не 8 новых тестов |
| <a id="i20"></a>I20 | Test instability: distinct cases с mixed outcomes в comparable commit+env / cases с достаточными сопоставимыми executions | О attempts+identity; % и n | M0 basic candidate, M1 enriched confidence. Summary JUnit без attempts даёт только observed executions |
| <a id="i21"></a>I21 | Test fail rate: fail/error executions / non-skipped executions данного stable case/config | О; % и n | M0. Рядом retry bias и count independent runs |
| <a id="i22"></a>I22 | Test duration tail: p50/p95/max по стабильному case/suite/config | О; сек | M0. Малое n явно; суммарное время тестов не wall time suite |
| <a id="i23"></a>I23 | Stable-suite progress: outcomes на пересечении известных test IDs двух сравнимых suite versions; added/removed отдельно | О+С; count/% | M1. Не выдавать рост pass count после удаления сложных тестов за улучшение |
| <a id="i24"></a>I24 | Quarantined/skipped debt: active excluded cases, age и expected suite share | О+policy/runner metadata; count/дни/% | M1. Из `<skipped>` нельзя надёжно вывести причину quarantine |
| <a id="i25"></a>I25 | Line coverage: covered executable lines / executable lines в report scope | О Cobertura/LCOV/JaCoCo; % и lines | M0. Общая формула не стирает producer semantics |
| <a id="i26"></a>I26 | Branch coverage: covered branches / reported total branches | О; % и branches | M0 если источник даёт ветви. Line coverage не branch coverage |
| <a id="i27"></a>I27 | Patch coverage: покрытые изменённые executable lines / изменённые executable lines с mapping | О+Git diff; % и lines | M0 при данных. Та же сущность, что C28: это один metric ID-alias, не две независимые оценки |
| <a id="i28"></a>I28 | Coverage data reach: файлы/строки с coverage mapping относительно eligible scope | О+inventory; % и n | M0. Неподдержанный язык не получает coverage 0 |
| <a id="i29"></a>I29 | Ресурс перезапусков из-за test failures: observed rerun time с подтверждённой test failure причиной | К+О; job-min | M1. Не всё время упавшей job - доказанная стоимость flaky tests |
| <a id="i30"></a>I30 | Test-to-code map availability: cases с инструментированными touched files / known cases | Native instrumentation; % и n | M2. Нужен для test selection; JUnit/общий line coverage недостаточны |

## Конфигурация и политика CI

| ID | Метрика / формула | Источник / единица | Этап и ограничение |
|---|---|---|---|
| <a id="i31"></a>I31 | Валидность конфигурации: errors/warnings server lint/parser на текущем config revision | Ш/API lint; count/status | M0 GitLab; M1 GitHub. Includes/variables требуют server context |
| <a id="i32"></a>I32 | Потенциально опасные CI patterns: findings по curated rules, например privilege+untrusted code | Ш actionlint/правила; count | M1. Не каждый pull_request_target опасен; проверяется комбинация действий |
| <a id="i33"></a>I33 | Неизменяемость внешних steps/images: pinned immutable references / eligible external references | Ш config parser; % и n | M1. Docker tag и action tag не digest/SHA; local refs отдельно |
| <a id="i34"></a>I34 | Соответствие required policy: runs с полным evidence обязательных checks / runs с применимой policy | Policy+manifest; % и n | M0. Missing evidence не success; waived отдельно |
| <a id="i35"></a>I35 | Overhead CraftPulse: duration/run consumption своих jobs отдельно от исходного pipeline | К+Ш; сек/job-min/p95 | M0. Нельзя продавать ускорение CI, не считая свой добавленный расход |
| <a id="i36"></a>I36 | Artifact linkage: complete builds с digest+source SHA / известные release builds | О artifact manifest; % и n | M1. Название artifact.zip не immutable identity |

## Доставка и расширение DORA

Метрики I37–I43 относятся к **service+production environment**, а не репозиторию вообще. У multi-repo сервиса нужен единый release identity; multi-region rollout одного релиза не считается N независимыми выпусками. Повторный technical deploy и unplanned rework имеют отдельные признаки.

| ID | Метрика / формула | Источник / единица | Этап и ограничение |
|---|---|---|---|
| <a id="i37"></a>I37 | Deployment frequency: count successful production deployment events / длительность окна | CD events; deploy/day и total | M1. Release tags и CI builds не заменяют deploy |
| <a id="i38"></a>I38 | Change lead time: first successful prod deployment containing change−commit time, по unique changes | Git+build+CD; часы p50/p85 | M1. Commit mapping/clock/squash правила видны; undeployed changes показываются отдельно |
| <a id="i39"></a>I39 | Change fail rate: prod deployments, вызвавшие failure с необходимым вмешательством / eligible prod deployments | CD+incident/failure relation; % и n | M2. Failed pre-prod pipeline не production change failure; relation подтверждается человеком/источником |
| <a id="i40"></a>I40 | Failed deployment recovery time: recovery time−failure onset для deployment-caused failures | CD+incident/recovery; часы p50/p85 | M2. Не общий MTTR всех инцидентов; timestamps и связь обязательны |
| <a id="i41"></a>I41 | Deployment rework rate: unplanned prod deployments вследствие production incident / all eligible prod deployments | CD+incident+reason; % и n | M2. Новое актуальное пятое измерение DORA; hotfix label сам по себе кандидат, не доказательство |
| <a id="i42"></a>I42 | Rollback rate: releases с подтверждённым rollback / releases с известным rollout outcome | CD; % и n | M1. Не синоним I39: failure может устраняться без rollback |
| <a id="i43"></a>I43 | Verified delivery evidence: prod releases с digest/source/checks linkage / known releases | С code+security+CI+CD; % и n | M1. Сводка evidence, не новый health score |
| <a id="i44"></a>I44 | Проверки до production: released digests с required scan на этом digest/SHA до deploy / applicable releases | С scans+CD+policy; % и n | M1. Новый scan после релиза не делает прошлый release gate пройденным |
| <a id="i45"></a>I45 | Waivers/bypasses при релизе: решения с исключением и без авторизованного исключения раздельно | Policy+audit+CD; count | M1. Это те же факты, что S40; не суммировать как второй риск |
| <a id="i46"></a>I46 | CD observation completeness: known deployments с outcome, change mapping, incident mapping - три независимых доли | Import ledger; % и n | M1. Отсутствие incident connector не означает CFR=0 |

Текущий DORA guide описывает пять метрик: [DORA delivery performance](https://dora.dev/guides/dora-metrics/). Здесь определения операционализированы для CraftPulse; выбранный cohort/окно и единицы фиксируются в metric version. **Task cycle time из трекера не равен change lead time до production**. DORA-панель подключается по capability и необходимости клиента, не вытесняет первичный запрос на честный CI.

---

[← Метрики безопасности](https://github.com/Avtobot22/craftPulse/wiki/Метрики-безопасности) · [Метрики документации →](https://github.com/Avtobot22/craftPulse/wiki/Метрики-документации) · [Исходный документ](https://github.com/Avtobot22/craftPulse/blob/d56c5ce1157018e1f0a304fe87cf5300ab7f2b63/docs/srs.md#L2637-L2715)

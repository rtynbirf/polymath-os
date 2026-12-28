# SINGULYAR — Emergent Intent Runtime (EIR) v0.3.0

Исполняемый исследовательский прототип: **сохранить намерение человека при смене способа исполнения и не объявлять задачу выполненной без подтверждённого конечного состояния.** Продолжение v0.2 (не переписывание), с аудитом отчёта Polymath OS и RUNBOOK.

> «Эмерджентность» здесь — **проверяемая гипотеза**, а не результат. Что именно доказано и что нет — `docs/LIMITATIONS.md`, как это можно опровергнуть — `docs/EXPERIMENT_PLAN.md`.

**Version boundary:** the executable kernel in `src/singulyar_runtime.py` and its emitted trace identify themselves as **v0.3**. The `v0.6` label used in the root README describes the separate Decree-matching algorithm generation, not the EIR kernel semver. Polymath OS's own release version is tracked separately at the repository root.

## Запуск (Python 3.10+, без зависимостей)
```bash
python scripts/check.py        # тесты, демо, компиляция, отчёты, контрольные суммы
python src/demo.py             # failover, сбой после эффекта, честный UNKNOWN
python experiments/ablation.py # перегенерировать результаты абляции и данные для страницы
```
Откройте `prototype/index.html` — воспроизведение реальных журналов ядра по 14 сценариям сбоев (без сервера).

## Что внутри
| Путь | Содержание |
|---|---|
| `src/singulyar_runtime.py` | ядро: машина состояний, политика, независимая проверка, адаптеры, восстановление |
| `src/sqlite_ledger.py` | долговечный хэш-связанный журнал (WAL, проверка при открытии, JSONL-экспорт, контрольная точка) |
| `src/schema_validate.py`, `schemas/` | схемы Intent / Capability / Evidence + валидатор (fail-closed подмножество) |
| `experiments/ablation.py` | лестница абляции B0→B3→EIR на 14 сценариях, генерация результатов |
| `tests/` | runtime test suite; актуальное число обнаруженных тестов печатается запуском `scripts/check.py` и не фиксируется в документации |
| `docs/AUDIT_POLYMATH.md` | аудит отчёта Polymath OS, RUNBOOK и самоаудит v0.2: замечание → альтернатива → проверка |
| `docs/RUNBOOK_HARDENED.md` | усиленный RUNBOOK с предусловиями, проверкой результата и недостающими процедурами |
| `docs/TECHNICAL_SPEC.md` | ТЗ: сущности, состояния, инварианты, алгоритм восстановления |
| `docs/ROADMAP.md` | дорожная карта по условиям выхода + линия интеграции с Polymath OS |
| `docs/EXPERIMENT_PLAN.md`, `EXPERIMENT_RESULTS.md` | как опровергнуть гипотезу; текущие (узкие) результаты |
| `docs/RESEARCH.md`, `THREAT_MODEL.md`, `DECISIONS.md`, `IMPLEMENTATION_GUIDE.md`, `LIMITATIONS.md` | основания, угрозы, ADR, руководство, ограничения |
| `docs/TEST_REPORT.md`, `VALIDATION.md`, `SHA256SUMS.txt` | генерируются `scripts/check.py` из реального запуска |

## Главное в одной таблице (из `EXPERIMENT_RESULTS.md`)
Лестница добавляет по одному звену: политика → контракт/failover → проверка конечного состояния → write-ahead/readback (ядро). Каждое звено убирает свой класс отказов на сценариях автора; тест `test_each_ablation_link_is_load_bearing` проверяет, что каждое звено действительно несущее. Цена: в двух сценариях ядро честно отвечает UNKNOWN вместо «наверное получилось».

## Чего здесь нет
Сети, WebRTC, шифрования, учётных записей, платежей, ИИ-моделей, мульти-писателя, внешнего аудита, доказательства новизны. Полный список — `docs/LIMITATIONS.md`.

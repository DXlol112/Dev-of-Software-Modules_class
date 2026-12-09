# Разработка программных модулей

## О чём этот репозиторий

Он служит заменой тетради: здесь публикуются записи лекций, домашние работы и другие материалы по предмету **«Разработка программных модулей»**.

## Оглавление

| Номер | Занятие                                                                        | Домашняя работа                                                         |
| :---: | :----------------------------------------------------------------------------- | :---------------------------------------------------------------------- |
|   1   | [Введение](lesson_01/class/introduction.md)                                    | [Задание № 1](lesson_01/hw/hw-01.md)                                    |
|   2   | [Структура Python-проекта](lesson_02/class/python-project-structure.md)        | [Задание № 2](lesson_02/hw/hw-02.md)                                    |
|   3   | —                                                                              | [Практикум «Структура проекта»](lesson_03/hw/hw-03.md)                  |
|   4   | — | [Практикум «Младший разработчик: первая неделя»](lesson_04/hw/hw-04.md) |
|   5   | — | [Отчёт по проверке типов](lesson_05/hw/otchet_python.md) |
|   6   | — | [Отчёт по проверке типов: Pylance и mypy](lesson_06/hw/otchet_06.md) |
|   7   | — | [Отчёт о докстрингах в VS Code](lesson_07/hw/otchet_07.md) |
|   8   | — | [Практикум по ООП «Три декабрьские заявки»](lesson_08/hw/praktikum-oop-dekabrskie-zayavki.md) |

## Структура

```text
├── .github/
│   └── .gitkeep
├── assets/
│   ├── lesson_01/
│   │   ├── grading.png
│   │   ├── internet-addresses.png
│   │   └── sprints.png
│   ├── lesson_02/
│   │   ├── 02-rich.png
│   │   ├── 05-venv-inside.png
│   │   ├── 11-freeze.png
│   │   ├── 14-vscode-interpreter.png
│   │   ├── 16-name-demo.png
│   │   ├── 25-tree.png
│   │   ├── 26-two-runs.png
│   │   ├── 29-activate-toggle.png
│   │   └── 32-pytest-ok.png
│   ├── lesson_03/
│   │   └── .gitkeep
│   ├── lesson_04/
│   │   └── .gitkeep
│   ├── lesson_05/
│   │   ├── py-01-extensions.png
│   │   ├── py-02-settings.png
│   │   ├── py-03-squiggle.png
│   │   ├── py-04-hover.png
│   │   ├── py-05-problems.png
│   │   ├── py-06-mypy-errors.png
│   │   └── py-07-final.png
│   ├── lesson_06/
│   │   ├── 06-01-off.png
│   │   ├── 06-02-settings.png
│   │   ├── 06-03-squiggle.png
│   │   ├── 06-04-hover.png
│   │   ├── 06-05-problems.png
│   │   ├── 06-06-strict.png
│   │   ├── 06-07-mypy-errors.png
│   │   ├── 06-08-mypy-success.png
│   │   ├── 06-09-bez-tipov.png
│   │   └── 06-10-tip.png
│   └── lesson_07/
│       ├── 07-01-extensions.png
│       ├── 07-02-settings.png
│       ├── 07-03-zagotovka.png
│       ├── 07-04-zapolneno.png
│       ├── 07-05-snippet.png
│       ├── 07-06-ruff-app.png
│       ├── 07-07-problems.png
│       ├── 07-08-orders.png
│       ├── 07-09-d417.png
│       └── 07-10-variant.png
├── lesson_01/
│   ├── class/
│   │   └── introduction.md
│   └── hw/
│       └── hw-01.md
├── lesson_02/
│   ├── class/
│   │   ├── student-tools-practice/
│   │   │   ├── app/
│   │   │   │   ├── services/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── calculator.py
│   │   │   │   ├── utils/
│   │   │   │   │   ├── __init__.py
│   │   │   │   │   └── formatter.py
│   │   │   │   ├── __init__.py
│   │   │   │   └── main.py
│   │   │   ├── tests/
│   │   │   │   └── test_calculator.py
│   │   │   ├── .gitignore
│   │   │   ├── README.md
│   │   │   └── requirements.txt
│   │   └── python-project-structure.md
│   └── hw/
│       ├── trip/
│       │   ├── calculator.py
│       │   ├── README.md
│       │   ├── requirements.txt
│       │   └── trip.py
│       └── hw-02.md
├── lesson_03/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       ├── cafe-report/
│       │   ├── app/
│       │   │   ├── services/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── orders.py
│       │   │   │   └── report.py
│       │   │   ├── utils/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── money.py
│       │   │   │   └── text.py
│       │   │   ├── __init__.py
│       │   │   └── main.py
│       │   ├── data/
│       │   │   └── orders.csv
│       │   ├── docs/
│       │   │   └── about.md
│       │   ├── tests/
│       │   │   ├── __init__.py
│       │   │   ├── test_orders.py
│       │   │   └── test_report.py
│       │   ├── .gitignore
│       │   ├── README.md
│       │   └── requirements.txt
│       ├── text-kit/
│       │   ├── app/
│       │   │   ├── services/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── statistics.py
│       │   │   │   └── validation.py
│       │   │   ├── utils/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── dates.py
│       │   │   │   └── text.py
│       │   │   ├── __init__.py
│       │   │   └── main.py
│       │   ├── tests/
│       │   │   ├── __init__.py
│       │   │   ├── test_dates.py
│       │   │   ├── test_statistics.py
│       │   │   ├── test_text.py
│       │   │   └── test_validation.py
│       │   └── README.md
│       └── hw-03.md
├── lesson_04/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── hw-04.md
├── lesson_05/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       └── otchet_python.md
├── lesson_06/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       ├── otchet-kafe-start/
│       │   ├── .vscode/
│       │   │   └── settings.json
│       │   ├── app/
│       │   │   ├── domain/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── order.py
│       │   │   │   └── shift.py
│       │   │   ├── services/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── calculator.py
│       │   │   │   ├── importer.py
│       │   │   │   ├── orders.py
│       │   │   │   └── report_file.py
│       │   │   ├── ui/
│       │   │   │   ├── __init__.py
│       │   │   │   └── console.py
│       │   │   ├── utils/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── clock.py
│       │   │   │   ├── formatter.py
│       │   │   │   └── text.py
│       │   │   └── __init__.py
│       │   ├── data/
│       │   │   └── smena.csv
│       │   ├── tests/
│       │   │   ├── test_calculator.py
│       │   │   ├── test_formatter.py
│       │   │   └── test_orders.py
│       │   ├── .gitignore
│       │   ├── main.py
│       │   ├── pyproject.toml
│       │   ├── README.md
│       │   ├── requirements.txt
│       │   └── rezhimy.py
│       └── otchet_06.md
├── lesson_07/
│   ├── class/
│   │   └── .gitkeep
│   └── hw/
│       ├── otchet-kafe-start/
│       │   ├── .vscode/
│       │   │   ├── python.code-snippets
│       │   │   └── settings.json
│       │   ├── app/
│       │   │   ├── domain/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── order.py
│       │   │   │   └── shift.py
│       │   │   ├── services/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── calculator.py
│       │   │   │   ├── importer.py
│       │   │   │   ├── orders.py
│       │   │   │   └── report_file.py
│       │   │   ├── ui/
│       │   │   │   ├── __init__.py
│       │   │   │   └── console.py
│       │   │   ├── utils/
│       │   │   │   ├── __init__.py
│       │   │   │   ├── clock.py
│       │   │   │   ├── formatter.py
│       │   │   │   └── text.py
│       │   │   └── __init__.py
│       │   ├── data/
│       │   │   └── smena.csv
│       │   ├── tests/
│       │   │   ├── test_calculator.py
│       │   │   ├── test_formatter.py
│       │   │   └── test_orders.py
│       │   ├── .gitignore
│       │   ├── main.py
│       │   ├── pyproject.toml
│       │   ├── README.md
│       │   └── requirements.txt
│       └── otchet_07.md
├── lesson_08/
│   └── hw/
│       └── praktikum-oop-dekabrskie-zayavki.md
├── .gitignore
├── LICENSE
└── README.md
```

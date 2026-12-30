<p align="center">
  <img width="100%" src="assets/banner.svg" alt="StudentBase — Учёт студентов, фильтры и графики" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/Qt%205-41CD52?style=flat-square&logo=qt&logoColor=white" alt="Qt 5" />
  <img src="https://img.shields.io/badge/qmake-243b55?style=flat-square" alt="qmake" />
  <img src="https://img.shields.io/badge/Qt%20Charts-2ea043?style=flat-square" alt="Qt Charts" />
</p>

Настольная ведомость с фильтром по курсам, семью готовыми запросами и графиками. По одному списку можно найти группы с задолженностями, выбрать стипендиатов или сравнить общую сумму стипендий на разных курсах. Данные хранятся в текстовом файле.

## Почему в отчёте меньше строк

Откройте [List.pro](List.pro) из корня проекта в Qt Creator. Для сборки через qmake выберите настольный комплект Qt 5 с модулями Widgets и Charts и компилятором C++17.

Запустите приложение, нажмите «Загрузить» и выберите [student.txt](student.txt). В окне «Запросы» откройте «Группы с задолженностями». Если у трёх студентов одной группы есть долг, в отчёте появится одна строка. [Обработчик запроса](queryresults.cpp#L95-L116) хранит уже выведенные группы в `QSet` и пропускает повторы.

## Работа с ведомостью

В [форме добавления](mainwindow.cpp#L49-L56) при выборе «Задолженность: Да» стипендия обнуляется, а поле суммы блокируется. В самой таблице можно править отдельные ячейки и удалять строки.

Фильтр в заголовке «Курс» только [скрывает строки](mainwindow.cpp#L211-L224). Запросы, графики и [сохранение](mainwindow.cpp#L308-L323) учитывают всю ведомость.

---

<p align="center">
  <a href="https://github.com/SlyqeN">← Все проекты в профиле @SlyqeN</a>
</p>

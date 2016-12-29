## R-0.8 (2016-12-27) :tada: :cake:
[PR-46] (https://github.com/StepicOrg/intellij-plugins/pull/46)
Добавлена совместимость NavBar и Project Tree View c PyCharm<br>
[PR-48] (https://github.com/StepicOrg/intellij-plugins/pull/48)
Выбор решения при загрузке решений с платформы<br>
[PR-48] (https://github.com/StepicOrg/intellij-plugins/pull/48)
После загрузки решения устанавливается статус задачи<br>
[PR-50] (https://github.com/StepicOrg/intellij-plugins/pull/50) Валидатор создания курсов в IDEA<br>
[PR-51] (https://github.com/StepicOrg/intellij-plugins/pull/51):<br>
В PyChram можно создавать Stepik проект<br>
Добавлен Progress Bar при создании курса<br>
Рефакторинг создания курса<br>
[PR-52] (https://github.com/StepicOrg/intellij-plugins/pull/52):<br>
Зафиксирован список курсов<br>
Добавлен валидатор при создании курса в PyCharm<br>
Изменено имя модуля<br>
[PR-53](https://github.com/StepicOrg/intellij-plugins/pull/53) Новые иконки<br>
[PR-54](https://github.com/StepicOrg/intellij-plugins/pull/54):<br>
Удалено поле **index** из подклассов StudyItem<br>
Нарушена совместимость, сброшены миграции<br>
Task переименован в Step<br>
Рефакторинг<br>



## R-0.7 (2016-12-08)
[PR-41](https://github.com/StepicOrg/intellij-plugins/pull/41) Удалены неиспользуемые классы<br>
[PR-43](https://github.com/StepicOrg/intellij-plugins/pull/43):<br>
Отображение правильных ограничений по времени/памяти<br>
Переработано хранение языков задачи<br>
Упрощён кеш курса<br>
[PR-44](https://github.com/StepicOrg/intellij-plugins/pull/44):<br>
**The Gradle plugin group 0.1** (GPG) -<br> группа плагинов на основе [gradle-intellij-plugin](https://github.com/JetBrains/gradle-intellij-plugin) для запуска и отладки Stepik плагина на разных IDE.<br>
GPG: поддержка IntelliJ IDEA и PyCharm.<br>
[PR-45](https://github.com/StepicOrg/intellij-plugins/pull/45)
GPG: поддержка CLion и .tar.gz архивов


## R-0.6 (2016-11-24)
[PR-37](https://github.com/StepicOrg/intellij-plugins/pull/37):<br>
Теперь текст задачи отображается для всех файлов в степе<br>
Если не открыта ни одна задача, то действие Next/Prev task открывает первую/последнюю задачу<br>
Исправлено сворачивание узлов в дереве проекта <br>
Доработано отображение действий<br>
Добавлено отображение подклассов в дереве проекта<br>
Рефакторинг утилитных классов<br>
[PR-38](https://github.com/StepicOrg/intellij-plugins/pull/38) Исправлена NPE при миграции на 4-ю версию StudyTaskManager-a<br>
[PR-39](https://github.com/StepicOrg/intellij-plugins/pull/39) Убрана зависимость от Edu Core<br>
[PR-40](https://github.com/StepicOrg/intellij-plugins/pull/40) Исправлена IAE при создании проекта<br>

## R-0.5 (2016-11-16)
[PR-36](https://github.com/StepicOrg/intellij-plugins/pull/36) Sandbox модуль создаётся по умолчанию<br>
[PR-35](https://github.com/StepicOrg/intellij-plugins/pull/35) Исправлен баг в отображении списка курсов<br>
[PR-34](https://github.com/StepicOrg/intellij-plugins/pull/34) Безопасное переименование и перемещение файлов курса<br>
[PR-30](https://github.com/StepicOrg/intellij-plugins/pull/30) Добавлена поддержка секций в Ядро<br>

## R-0.4.4 (2016-11-1, unplanned)
[IDEA-74](https://github.com/StepicOrg/intellij-plugins/pull/32) hotfix: Приходилось авторизироваться дважды 

## R-0.4.3 (2016-10-27)
[IDEA-57](https://github.com/StepicOrg/intellij-plugins/pull/18) Добавлено отображение имён секций в Navigation bar<br>
[IDEA-21](https://github.com/StepicOrg/intellij-plugins/pull/20) Кнопка Reset Task снова работает<br>
[IDEA-32](https://github.com/StepicOrg/intellij-plugins/pull/22) Иконки статуса степа обновляются сразу же<br>
[IDEA-8_](https://github.com/StepicOrg/intellij-plugins/pull/24) Добавлена ссылка на степ<br>
<br>
[IDEA-66](https://github.com/StepicOrg/intellij-plugins/pull/27) Исправлена работа через прокси<br>
[IDEA-67](https://github.com/StepicOrg/intellij-plugins/pull/28) Исправлена поддержка недопустимых символов в именах уроков<br>
[IDEA-68](https://github.com/StepicOrg/intellij-plugins/pull/29) Исправлена сборка<br>
[IDEA-62](https://github.com/StepicOrg/intellij-plugins/pull/23) Исправлен баг: сохранение id урока <br>




[IDEA-59](https://github.com/StepicOrg/intellij-plugins/pull/25) Введён code style<br>
[fix](https://github.com/StepicOrg/intellij-plugins/pull/26): ограничение на минимальную версию<br>
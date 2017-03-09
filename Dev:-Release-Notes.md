## R-0.12 (2016-03-09)👷 
Release Notes теперь будут в специально предназначенном для этого месте (смотри Code --> releases)
![releases](https://cloud.githubusercontent.com/assets/10301297/23758459/744e1f32-051c-11e7-8df2-c5db28ca8986.png)

## R-0.11 (2016-02-23)
[PR-77](https://github.com/StepicOrg/intellij-plugins/pull/77) Добавлена поддержка задач с выбором вариантов (Choice quiz).<br>
[PR-76](https://github.com/StepicOrg/intellij-plugins/pull/76) Добавлена кнопка logout в настройки плагина и кнопка "Сменить пользователя" при создании проекта.<br>
[PR-75](https://github.com/StepicOrg/intellij-plugins/pull/75) Исправлена проблема с кодировкой при отправке решений, содержащих кириллицу.<br>
[PR-74](https://github.com/StepicOrg/intellij-plugins/pull/74) Создание отсутствующих директорий/файлов в проекте, в том числе песочницы.<br>
Шаги/Уроки/Модули которые были удалены из курса, показываются зачеркнутыми.<br>
Проект полностью восстанавливается, если в файле **.idea/stepik_study_project.xml** можно прочесть хотя бы **id** корневого элемента, номер версии файла и в целом файл валидный для данной версии **StepikProjectManager**, а так же корневая директория проекта, является модулем (iml).<br>
[PR-73](https://github.com/StepicOrg/intellij-plugins/pull/73) Проект строится полностью, со всеми шагами.<br>
Поддержка шагов с видео, с выбором качества и сохранением выбора между сессиями.<br>
Поддержка шагов с текстовой теорией.<br>
Для неподдерживаемых шагов показывается текст и ссылка на веб-версию.<br>
Улучшено сворачивание узлов при переходе вперед/назад.<br>
[PR-72](https://github.com/StepicOrg/intellij-plugins/pull/72) Теперь корнем проекта может быть узел любого класса (курс, модуль, урок, шаг).<br>
Проекты-уроки именуются по-умолчанию: lesson\<id>[_\<index>].<br>
Изменен алгоритм перехода вперед/назад, переход осуществляется по листьям дерева любого типа.<br>
Заменен сериализатор XMLSerializer на XStream.<br>
[PR-71](https://github.com/StepicOrg/intellij-plugins/pull/71) Восстановлен прогресс бар при создании проекта.<br>
[PR-70](https://github.com/StepicOrg/intellij-plugins/pull/70) Добавлен прогресс бар при загрузке решения (кнопка "Download submission list").<br>
[PR-69](https://github.com/StepicOrg/intellij-plugins/pull/69) Добавлены метрики на все Actions. Добавлен идентификатор проекта, идентификатор сессии. Идентификатор пользователя создавшего проект.<br>
[PR-68](https://github.com/StepicOrg/intellij-plugins/pull/68) GPG: При отладке плагина не показывается окно Tips при запуске IDE и отсутствует запрос при закрытии IDE.<br>

## R-0.10 (2016-02-02)
[PR-57](https://github.com/StepicOrg/intellij-plugins/pull/57) Refactoring problems<br>
[PR-58](https://github.com/StepicOrg/intellij-plugins/pull/58) 
"stepik_study_project.xml" создается теперь только для stepik-проектов <br>
[PR-59](https://github.com/StepicOrg/intellij-plugins/pull/59) 
stepik-java-api: Решена проблема с кодировками в Windows<br>
[PR-60](https://github.com/StepicOrg/intellij-plugins/pull/60) Автоматическое именование проекта<br>
[PR-61](https://github.com/StepicOrg/intellij-plugins/pull/61) Отображение причины неудачной авторизации<br>
[PR-62](https://github.com/StepicOrg/intellij-plugins/pull/62) Отображение прогресса проверки задания<br>
[PR-63](https://github.com/StepicOrg/intellij-plugins/pull/63) Фильтрация и сортировка курсов в списке<br>
[PR-64](https://github.com/StepicOrg/intellij-plugins/pull/64) 
Добавлена поддержка всех языков программирования, доступных в курсе<br>
[PR-65](https://github.com/StepicOrg/intellij-plugins/pull/65) Улучшен UI создания проекта<br>
[PR-66](https://github.com/StepicOrg/intellij-plugins/pull/66) 
Исправлено отображение таймера, выключены подсказки<br>
[PR-67](https://github.com/StepicOrg/intellij-plugins/pull/67) 
Refactoring SupportedLanguages, StudySerializationUtils<br>

## R-0.9 (2016-01-19)
[PR-56](https://github.com/StepicOrg/intellij-plugins/pull/56) 
Refactoring SupportedLanguages<br>
[PR-55](https://github.com/StepicOrg/intellij-plugins/pull/55):<br>
Создан подпроект stepik-java-api<br>
При открытии проекта обновляются все данные, но (пока что) не структура!<br>
Корректная обработка отказа от авторизации<br>
Данные пользователя хранятся в PasswordSafe<br>
Id последнего пользователя сохраняется отдельно<br>
Автоматическое обновление токенов<br>
Переработан StepikProjectGenerator<br>
Исправлен баг из-за которого запрашивался пароль при открытии/создании не stepik-проекта<br>
рефакторинг projectWizard<br>
GPG: Добавлены задачи (buildIdeaPlugin, buildPyCharmPlugin ...)упаковывающее плагин в zip архив (необходимо для публикации)<br>
GPG: добавлен запуск IDEA Ultimate в песочнице
Улучшено отображение диалога аутентификации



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
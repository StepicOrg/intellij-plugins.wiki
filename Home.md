# Stepik plugin for code challenges 

**Stepik Union** - плагин для IntelliJ IDEA, разработанный для удобного прохождения курсов по программированию.
В настоящее время плагин активно развивается, мы будем рады вашим [отзывам и предложениям](https://github.com/StepicOrg/intellij-plugins/wiki/%D0%9E%D0%B1%D1%80%D0%B0%D1%82%D0%BD%D0%B0%D1%8F-%D1%81%D0%B2%D1%8F%D0%B7%D1%8C). 

На данный момент плагин поддерживает задания по Java и Pyhon, но не поддерживает адаптивные курсы.

## Установка
1. В настройках IntelliJ IDEA откройте просмотр репозиторииев.<br>
`Default settings | Plugins > Browse repositories...` <br>
2. Найдите `Stepik Union` плагин и нажмите `Install`.<br>
3. Для поддержки заданий на Python также установите Python плагин.<br>
4. Перезапустите IntelliJ IDEA.<br>

## Настройка
0. [Настройте Python SDK](https://github.com/StepicOrg/intellij-plugins/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-python-sdk), если вы устанавливали Python плагин<br>
1. Настройте [пользователя по умолчанию](https://github.com/StepicOrg/intellij-plugins/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B8-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0#%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B0-%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F-%D0%BF%D0%BE-%D1%83%D0%BC%D0%BE%D0%BB%D1%87%D0%B0%D0%BD%D0%B8%D1%8E)

## Использование
Создайте новый проект с типом модуля "Stepik Union".<br>
Для отправки задач на платформу используйте кнопки расположенные в окне инструментов "Task Description" расположенном справа.<br>

Подробнее [тут](https://github.com/StepicOrg/intellij-plugins/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5#%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5).

## Особенности
1. [Управляющие комментарии](https://github.com/StepicOrg/intellij-plugins/wiki/%D0%A3%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D1%8F%D1%8E%D1%89%D0%B8%D0%B5-%D0%BA%D0%BE%D0%BC%D0%BC%D0%B5%D0%BD%D1%82%D0%B0%D1%80%D0%B8%D0%B8)

## For new developers
1. About the Stepik API:
   * General API points https://stepik.org/api/docs/
   * Stepik API [on GitHub](https://github.com/StepicOrg/Stepik-API)
   * Stepik API [doc [Rus]](https://docs.google.com/document/d/1PIToDEI_ESD4rMU2HIIXrzMdAO-9Os5qLm1ZRwaXjao/edit?usp=sharing)
2. [Pull Request rules](https://github.com/StepicOrg/intellij-plugins/wiki/Dev:-Pull-Requests)
3. About JetBrains products:
   * IntelliJ Platform SDK [Documentation](http://www.jetbrains.org/intellij/sdk/docs/index.html)
   * IDEA plugins [code samples](https://github.com/JetBrains/intellij-sdk-docs/tree/master/code_samples)
   * [forum](https://intellij-support.jetbrains.com/hc/en-us/community/topics/200366979): Open API and Plugin Development 
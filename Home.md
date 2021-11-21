_Текущая версия Nimble: 2.0.0._

## Версии шаблонов

Версии шаблонов для ASP.NET Core 2.2 и ASP.NET Core 3.0 не имеет никаких принципиальных отличий. Документация для 2.2 абсолютно совпадает для 3.0. Для версии 5.0 и 6.0 документация пока не создана, она находится в процессе разработки.

[Изменения в шаблонах](https://github.com/Calabonga/Microservice-Template/wiki/%D0%98%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B2-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0%D1%85)

## Описание

Предназначение: Позволяет упростить создание микросервисов или backend-сервера для SPA на базе ASP.NET Core.

![image](https://github.com/Calabonga/Microservice-Template/blob/master/Whatnot/MicriserviceArchitecture.png)

Nimble Framework появился в виду того, что частое создание микросервисов занимает много времени. Особенно, когда эти микросервисы объединены в одну архитектуру и поэтому должны быть связаны между собой. Для облегчения задачи "введение нового сервиса в систему" и были придуманы шаблоны для их создания.

Nimble Framework представляет собой набор из двух шаблонов для Visual Studio (Visual Studio Code, Rider) для создания проектов ASP.NET Core.

Nimble Framework - это набор шаблонов для построения микросервисной архитектуры на платформе ASP.NET Core. На данный момент существуют версии для ASP.NET Core 2.2 и ASP.NET Core 3.0.

Nimble Framework (далее Nimble) позволяет создавать из шаблонов готовые к использованию приложения API для дальнейшего использования либо как самостоятельный backend для Single Page Application (SPA), либо как часть микросервисной архитектуры. Следует иметь в виду, что это созданный из шаблона сервис является хорошей отправной точкой для программирования сервисов. В него заложены базовые функции и возможности. Код всё равно придется писать! :)

## Типы шаблонов

На данный момент есть [два типа шаблонов](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A2%D0%B8%D0%BF%D1%8B-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2). Возможно количество шаблонов в будующей увеличится.

## Установка

[Установка шаблонов](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0) очень проста. Так же есть VSIX-расширение для Visual Studio, чтобы установка не только упростилась, но и появилась возможность автоматически обновлять плагин при появлении новых версий.

## Создание сервисов

При наличии двух шаблонов, как вы понимаете, из них можно создать только два типа сервиса. Микросервис с сервером авторизации (IdentityServer4) и без него. Процесс создания очень похож, поэтом я опишу для сервиса с IdentityServer4, как более продвинутого типа микросервиса. [Пошаговая инструкция](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BC%D0%B8%D0%BA%D1%80%D0%BE%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B0-%D0%B8%D0%B7-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0)

## Проекты в шаблонах

Все шаблоны пока состоят и [четырех проектов](https://github.com/Calabonga/Microservice-Template/wiki/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-%D0%B8-%D0%B8%D1%85-%D0%BF%D1%80%D0%B5%D0%B4%D0%BD%D0%B0%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B5). Полезно ознакомиться с их предназначением до того как создавать микросервисы из шаблонов.

## Папки и файлы

Чтобы проще было ориентироваться в проекте важно знать из чего он состоит и как всё устроено.
[Файлы, папки и их предназначение в проектах](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A4%D0%B0%D0%B9%D0%BB%D1%8B,-%D0%BF%D0%B0%D0%BF%D0%BA%D0%B8-%D0%B8-%D0%B8%D1%85-%D0%BF%D1%80%D0%B5%D0%B4%D0%BD%D0%B0%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B2-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0%D1%85) имеют договоренности по именованию и их место положению.

## Наполнение данными

Перед тем как создавать проект, можно в специальном методе прописать данные, которые должны появиться в системе сразу при первом старте. Такие данные нужно заполнить в [методе Seed](<https://github.com/Calabonga/Microservice-Template/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D0%BE%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-(Seed)>). Примером таких данных может послужить данные о пользователе, который является администратором системы. И который в последствии сможет раздать права доступа другим пользователям.

## Startup файл

[Файл Setup.cs](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A4%D0%B0%D0%B9%D0%BB-Setup.cs) является отправной точкой при запуске приложения. В нем происходит настройка системы и платформы для корректной работы.

## Engine папка

В папке [Engine](https://github.com/Calabonga/Microservice-Template/wiki/Engine), по большому счету, и находится фреймворк Nimble. Всё остальное - антураж!

## Swagger как UI

И в версии для 2.2 и для версии 3.0 в шаблонах используется очень полезный инструмент - [Swagger](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A1%D1%82%D0%B0%D1%80%D1%82%D0%BE%D0%B2%D0%B0%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-Swagger).

![Logo](https://github.com/Calabonga/Microservice-Template/blob/master/Whatnot/2019-12-13_1115.png)

## Automapper

Для маппинга используется фреймворк [AutoMapper](https://github.com/Calabonga/Microservice-Template/wiki/%D0%98%D1%81%D0%BF%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5-Automapper).

## Настройки приложения

У каждого приложение есть настройки. В Nimble есть файл [CurrentAppSettings](https://github.com/Calabonga/Microservice-Template/wiki/%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8-%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-CurrentAppSettings), который может быть сериализован в JSON, и вливаться как зависимость при помощи IOptions\<T\>.

## Контроллеры и методы

Понимание как работают [контроллеры и их методы](https://github.com/Calabonga/Microservice-Template/wiki/%D0%9A%D0%BE%D0%BD%D1%82%D1%80%D0%BE%D0%BB%D0%BB%D0%B5%D1%80%D1%8B-%D0%B8-%D0%B8%D1%85-%D0%BC%D0%B5%D1%82%D0%BE%D0%B4%D1%8B) дает свободу по управлению разработкой. Стань свободным!

## Управление правами и доступов

[Аутентификация и авторизация](https://github.com/Calabonga/Microservice-Template/wiki/%D0%90%D1%83%D1%82%D0%B5%D0%BD%D1%82%D0%B8%D1%84%D0%B8%D0%BA%D0%B0%D1%86%D0%B8%D1%8F-%D0%B8-%D0%B0%D0%B2%D1%82%D0%BE%D1%80%D0%B8%D0%B7%D0%B0%D1%86%D0%B8%D1%8F) построена на базе [IdentityServer4](docs.identityserver.io
). 

## Пример использования 

[Пример создание сущности Product](https://github.com/Calabonga/Microservice-Template/wiki/%D0%9F%D1%80%D0%B8%D0%BC%D0%B5%D1%80-%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D1%81%D1%83%D1%89%D0%BD%D0%BE%D1%81%D1%82%D0%B8-Product) покажет основные моменты разработки и проектированию.

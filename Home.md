# Установка шаблонов Nimble Framework

## Microservice Identity Module

Созданы шаблоны для `dotnet CLI`, а значит их можно установить. Сделать это очень просто через команду `dotnet`. Например, чтобы установить шаблон для `Microservice Identity Module` достаточно выполнить команду:

```bash
dotnet new install Calabonga.Microservice.IdentityModule.Template
```

![Install identity module](https://github.com/Calabonga/Microservice-Template/blob/master/Whatnot/install_identity_module.png)

## Microservice Module

А для установки `Microservice Module` нужно такую команду:

```bash
dotnet new install Calabonga.Microservice.Module.Template
```
![Install module](https://github.com/Calabonga/Microservice-Template/blob/master/Whatnot/install_module.png) 

## Microservice ASP.NET Razor Pages

А для установки `ASP.NET Core RazorPages` нужно такую команду:

```bash
dotnet new install Calabonga.AspNetCoreRazorPages.Template
```

Для удаления пакета `ASP.NET Core RazorPages` нужно такую команду:
```bash
dotnet new uninstall Calabonga.AspNetCoreRazorPages.Template
```

## Проверка установки

Проверить установлены ли шаблоны можно командой 
``` bash
dotnet new list
```

Команда выведет список всех установленных шаблонов:

![template list](https://github.com/Calabonga/Microservice-Template/blob/master/Whatnot/templates_list.png)

Также после установки шаблонов, они станут доступы в Visual Studio и JetBrains Rider.

### Visual Studio

![Visual Studio create new project screen](https://github.com/Calabonga/Microservice-Template/blob/master/Whatnot/nimble_vs.png)

### JetBrains Rider

![JetBrains Rider create new project screen](https://github.com/Calabonga/Microservice-Template/blob/master/Whatnot/nimble_rider.png)

## Примеры подключения других клиентов

[Blazor Web App](Blazor-Web-App-Sample) - простое приложение, авторизация которого делегирована серверу авторизации `Calabonga.Microservice.IdentityModule`.
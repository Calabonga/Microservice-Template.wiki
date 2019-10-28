_Для версии ASP.NET Core 3.0._

## В этом разделе:

В папке `AppStart` находятся файлы настроек для платформы, инструментов и фреймворка. В файле `Startup.cs` происходит регистрация и настройка всех параметров.

> С понятиями "платформы, инструменты и фреймворк" можно ознакомиться в ролике [Основные и базовые понятия](https://youtu.be/WbSwp1Aa7hM)

Обратите внимание на методы `ConfigureServices` и `Configure`:

```
/// <summary>
/// This method gets called by the runtime. Use this method to add services to the container.
/// </summary>
/// <param name="services"></param>
public void ConfigureServices(IServiceCollection services)
{
    ConfigureServicesCommon.ConfigureServices(services, Configuration);
    ConfigureServicesSwagger.ConfigureServices(services, Configuration);
    ConfigureServicesCors.ConfigureServices(services, Configuration);
    ConfigureServicesControllers.ConfigureServices(services);

    DependencyContainer.Common(services);
    DependencyContainer.Validators(services);
    DependencyContainer.ViewModelFactories(services);
    DependencyContainer.EntityManagers(services);
}
/// <summary>
/// This method gets called by the runtime. Use this method to configure the HTTP request pipeline.
/// </summary>
/// <param name="app"></param>
/// <param name="env"></param>
/// <param name="mapper"></param>
public void Configure(IApplicationBuilder app, IWebHostEnvironment env, AutoMapper.IConfigurationProvider mapper)
{
    ConfigureCommon.Configure(app, env, mapper);
    ConfigureEndpoints.Configure(app);
}
```
Ниже описаны файлы и их предназначение.

## Папка ConfigureServices
|Наименование|Описание|
|-|-|
|ConfigureServicesCommon|Основые настройки платформы. Метод `ConfigureServices`. Больше информации доступно на [официальном сайте](https://docs.microsoft.com/en-us/dotnet/core/)|
|ConfigureServicesSwagger|Настройки `Swagger` для интеграции с don.net|
|ConfigureServicesCors|Настройка политики доступа [CORS](https://en.wikipedia.org/wiki/Cross-origin_resource_sharing)|
|ConfigureServicesControllers|Основные настройки платформы. Метод `ConfigureServices`. Это часть настраевает `Controllers` для ASP.NET Core 3.0. Специализированная часть специально вынесена в специально созданный специальный файл. :)|

## Папка Configure

|Наименование|Описание|
|-|-|
|ConfigureCommon.Configure|Основные настройки для платформы. Метод `Configure`|
|ConfigureEndpoints.Configure|Это часть настраевает Endpoints для ASP.NET Core 3.0. Специализированная часть специально вынесена в специально созданный специальный файл. :)|

## Регистрация завимистей (Dependency)
|Наименование|Описание|
|-|-|
|DependencyContainer.Common|Регистрация зависимостей в системе. Здесь находятся общие типы, которые невозможно выделить в какую-либо категорию.|
|DependencyContainer.Validators|Регистрация зависимостей типа `EntityValidator`|
|DependencyContainer.ViewModelFactories|Регистрация зависимостей типа `ViewModelFactory`|
|DependencyContainer.EntityManagers|Регистрация зависимостей типа `EntityManager`|

## Видео теме

[Основные и базовые понятия](https://youtu.be/WbSwp1Aa7hM), где можно ознакомиться с `EntityValadator`, `EntityManager` и `ViewModelFactory`.
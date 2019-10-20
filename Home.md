# Nimble Framework

Информация о [фрейморке](https://github.com/Calabonga/Microservice-Template/wiki/%D0%9E-%D1%84%D1%80%D0%B5%D0%B9%D0%BC%D0%B2%D0%BE%D1%80%D0%BA%D0%B5). Текущая версия Nimble 1.0.0.

1. [Что такое Nimble Framework](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-Nimble-Framework)

1. [Установка шаблонов](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A3%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0)

2. [Микросервис с сервером авторизации (IdentityServer4)](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A2%D0%B8%D0%BF%D1%8B-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2)
    * [Создание сервиса](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BC%D0%B8%D0%BA%D1%80%D0%BE%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B0-%D0%B8%D0%B7-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0)
    * [Проекты и их предназначения](https://github.com/Calabonga/Microservice-Template/wiki/%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D1%8B-%D0%B8-%D0%B8%D1%85-%D0%BF%D1%80%D0%B5%D0%B4%D0%BD%D0%B0%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B5)
    * [Стартовая страница Swagger](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A1%D1%82%D0%B0%D1%80%D1%82%D0%BE%D0%B2%D0%B0%D1%8F-%D1%81%D1%82%D1%80%D0%B0%D0%BD%D0%B8%D1%86%D0%B0-Swagger)
    * [Файлы, папки и их предназначение в проектах](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A4%D0%B0%D0%B9%D0%BB%D1%8B,-%D0%BF%D0%B0%D0%BF%D0%BA%D0%B8-%D0%B8-%D0%B8%D1%85-%D0%BF%D1%80%D0%B5%D0%B4%D0%BD%D0%B0%D0%B7%D0%BD%D0%B0%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B2-%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82%D0%B0%D1%85)
    * [Предопреденные данные (Seed)](https://github.com/Calabonga/Microservice-Template/wiki/%D0%9F%D1%80%D0%B5%D0%B4%D0%BE%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BD%D0%BD%D1%8B%D0%B5-%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5-(Seed))
    * Файл Setup.cs
        * ConfigureServicesCommon
        * ConfigureServicesSwagger
        * ConfigureServicesCors
        * ConfigureServicesControllers
        * DependencyContainer.Common
        * DependencyContainer.Validators
        * DependencyContainer.ViewModelFactories
        * DependencyContainer.EntityManagers
        * ConfigureCommon.Configure
        * ConfigureEndpoints.Configure
    * Папка Engine
        * EntityManager
            * EntityManagerContext
            * Principal
            * ViewModelFactory
            * Validator
            * Pipeline Create
                * OnCreateBeforeMappingAsync()
                * SetAuditInformation()
                * OnCreateBeforeAnyValidationsAsync()
                * ValidateUserAccessRights()
                * OnCreateBeforeSaveChangesAsync()
                * OnCreateAfterSaveChangesSuccessAsync()
                * OnCreateAfterSaveChangesFailedAsync()
            * Pipeline Update
                * SetAuditInformation()
                * OnUpdateBeforeMappingsAsync()
                * OnUpdateBeforeAnyValidationsAsync()
                * ValidateUserAccessRights()
                * OnUpdateBeforeSaveChangesAsync()
                * OnUpdateAfterSaveChangesFailedAsync()
                * OnUpdateAfterSaveChangesSuccessAsync()
        * EnitytValidator
            * ValidateOnInsert()
            * ValidateOnUpdate()
            * ValidateOnInsertOrUpdate()
        * ViewModelFactories
            * GenerateForCreateAsync()
            * GenerateForUpdateAsync()
    * AutoMapper (MapperRegistration unit-tests)
    * CurrentAppSettings + IOptions + appSettings.json
    * Контроллеры
        * OperationResultController создание наследника.
            * OperationResultInfo()
            * OperationResultSuccess()
            * OperationResultWarning()
            * OperationResultError()
            * OperationResultResponse()
            * OperationResultBeforeReturn()
            * GetUserIdentityFromRequest
        * UnitOfWorkController
            * UnitOfWork
        * ReadonlyController
            * CurrentManager
            * Repository
            * GetIncludes()
            * GetById()
            * GetPaged()
            * FilterItems()
            * GetPropertyNameForOrderBy()
            * ValidateQueryParams()
            * ValidateUserAccessRights()
        * WritableController
            * IsAutoHistoryEnabled = false
            * EntityManager
            * GetViewmodelForCreation()
            * PostItem()
            * GetViewmodelForEditing()
            * PutItem()
            * DeleteItem()
            * FindEntity()
    * Аутентификация и авторизация
        * IdentityServerConfig
        * ApplicationClaimsPrincipalFactory
        * Authorize
        * Роли (Roles) в шаблоне
        * Политики (Policy) в шаблоне
        * Переопределение ролей
    * Создание сущности
        * ViewModels для новой сущности
        * Валидация CreateViewModel
        * Валидация UpdateViewModel
        * Manager
        * Factory
        * Validator
    * LogsReadOnlyController
    * LogsWritableController
    * Обработка результата OperationResult

* [Микросервис](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A2%D0%B8%D0%BF%D1%8B-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%BE%D0%B2)
    * [Создание сервиса](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-%D0%BC%D0%B8%D0%BA%D1%80%D0%BE%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%B0-%D0%B8%D0%B7-%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD%D0%B0)
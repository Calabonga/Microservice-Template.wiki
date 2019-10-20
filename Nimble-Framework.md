# Nimble Framework v.1.0.0

1. [Что такое Nimble Framework](https://github.com/Calabonga/Microservice-Template/wiki/%D0%A7%D1%82%D0%BE-%D1%82%D0%B0%D0%BA%D0%BE%D0%B5-Nimble-Framework)


1. Установка шаблона
1.1. Адрес для скачивания
1.2. Папка для размещения

2. Микросервис с сервером авторизации (IdentityServer4)
2.1. Создание сервиса
2.2. Проекты и их предназначения
2.2.1. Core проект
2.2.2. Entities проект
2.2.3. Data проект
2.3. Файлы и папки их предназначение Core, Entities, Data
2.4. Создание миграции
2.5. Настройка ConnectionString
2.6. Настройка стартовой страницы
2.7. Запуск проекта и главная страница Swagger
2.7.1. Настройки Swagger
2.7.2. Конфигурация Swagger
2.7.3. Комментарии из Summary
2.8. Папки и их предназначение Web
2.9. Program.cs
2.9.1. Включение Seed
2.10. Setup.cs
2.10.1. ConfigureServicesCommon
2.10.2. ConfigureServicesSwagger
2.10.3. ConfigureServicesCors
2.10.4. ConfigureServicesControllers
2.10.5. DependencyContainer.Common
2.10.6. DependencyContainer.Validators
2.10.7. DependencyContainer.ViewModelFactories
2.10.8. DependencyContainer.EntityManagers
2.10.9. ConfigureCommon.Configure
2.10.10. ConfigureEndpoints.Configure
2.11. Папка Engine
2.11.1. EntityManager
2.11.1.1. EntityManagerContext
2.11.1.2. Principal
2.11.1.3. ViewModelFactory
2.11.1.4. Validator
2.11.1.5. Pipeline Create
2.11.1.5.1. OnCreateBeforeMappingAsync()
2.11.1.5.2. SetAuditInformation()
2.11.1.5.3. OnCreateBeforeAnyValidationsAsync()
2.11.1.5.4. ValidateUserAccessRights()
2.11.1.5.5. OnCreateBeforeSaveChangesAsync()
2.11.1.5.6. OnCreateAfterSaveChangesSuccessAsync()
2.11.1.5.7. OnCreateAfterSaveChangesFailedAsync()
2.11.1.6. Pipeline Update
2.11.1.6.1. SetAuditInformation()
2.11.1.6.2. OnUpdateBeforeMappingsAsync()
2.11.1.6.3. OnUpdateBeforeAnyValidationsAsync()
2.11.1.6.4. ValidateUserAccessRights()
2.11.1.6.5. OnUpdateBeforeSaveChangesAsync()
2.11.1.6.6. OnUpdateAfterSaveChangesFailedAsync()
2.11.1.6.7. OnUpdateAfterSaveChangesSuccessAsync()
2.11.2. EnitytValidator
2.11.2.1. ValidateOnInsert()
2.11.2.2. ValidateOnUpdate()
2.11.2.3. ValidateOnInsertOrUpdate()
2.11.3. ViewModelFactories
2.11.3.1. GenerateForCreateAsync()
2.11.3.2. GenerateForUpdateAsync()
2.12. AutoMapper (MapperRegistration unit-tests)
2.13. CurrentAppSettings + IOptions + appSettings.json
2.14. Контроллеры
2.14.1. OperationResultController создание наследника.
2.14.1.1. OperationResultInfo()
2.14.1.2. OperationResultSuccess()
2.14.1.3. OperationResultWarning()
2.14.1.4. OperationResultError()
2.14.1.5. OperationResultResponse()
2.14.1.6. OperationResultBeforeReturn()
2.14.1.7. GetUserIdentityFromRequest
2.14.2. UnitOfWorkController
2.14.2.1. UnitOfWork
2.14.3. ReadonlyController
2.14.3.1. CurrentManager
2.14.3.2. Repository
2.14.3.3. GetIncludes()
2.14.3.4. GetById()
2.14.3.5. GetPaged()
2.14.3.6. FilterItems()
2.14.3.7. GetPropertyNameForOrderBy()
2.14.3.8. ValidateQueryParams()
2.14.3.9. ValidateUserAccessRights()
2.14.4. WritableController
2.14.4.1. IsAutoHistoryEnabled = false
2.14.4.2. EntityManager
2.14.4.3. GetViewmodelForCreation()
2.14.4.4. PostItem()
2.14.4.5. GetViewmodelForEditing()
2.14.4.6. PutItem()
2.14.4.7. DeleteItem()
2.14.4.8. FindEntity()
2.15. Аутентификация и авторизация
2.15.1. IdentityServerConfig
2.15.2. ApplicationClaimsPrincipalFactory
2.15.3. Authorize
2.15.4. Роли (Roles) в шаблоне
2.15.5. Политики (Policy) в шаблоне
2.15.6. Переопределение ролей
2.16. Создание сущности
2.16.1. ViewModels для новой сущности
2.16.2. Валидация CreateViewModel
2.16.3. Валидация UpdateViewModel
2.16.4. Manager
2.16.5. Factory
2.16.6. Validator
2.17. LogsReadOnlyController
2.18. LogsWritableController
2.19. Обработка результата OperationResult

3. Микросервис
3.1. Создание сервиса
3.2. Создание миграции
3.3. Настройка ConnectionString
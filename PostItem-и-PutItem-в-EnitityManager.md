_Для версии ASP.NET Core 3.0._

## Create

`EntityManager` последовательность выполнения метода `PostItem`:

1. OnCreateBeforeMappingAsync
1. SetAuditInformation
1. OnCreateBeforeAnyValidationsAsync
1. ValidateUserAccessRights
1. OnCreateBeforeSaveChangesAsync
1. OnCreateAfterSaveChangesSuccessAsync
1. OnCreateAfterSaveChangesFailedAsync

## Update

`EntityManager` последовательность выполнения метода `PutItem`:

1. FindEntity
1. SetAuditInformation
1. OnUpdateBeforeMappingsAsync
1. OnUpdateBeforeAnyValidationsAsync
1. ValidateUserAccessRights
1. OnUpdateBeforeSaveChangesAsync
1. OnUpdateAfterSaveChangesSuccessAsync
1. OnUpdateAfterSaveChangesFailedAsync
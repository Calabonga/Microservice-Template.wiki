_Для версии ASP.NET Core 3.0._

## Описание

Данный метод находится в базовом классе `ReadOnlyController` и, соответственно, доступен в `WritableController`:
```
/// <summary>
/// Validate current user roles and access rights
/// </summary>
/// <param name="queryParams"></param>
protected virtual PermissionValidationResult ValidateQueryParams(TQueryParams queryParams)
{
    if (queryParams.PageSize <= 1)
    {
        return new InvalidQueryParamsValidationResult(string.Format(AppContracts.Exceptions.InvalidOperationException,
              "page size should be mode than 0"));
    }
    return new PermissionValidationResult();
}
```

Они используется в методе `GetPaged()` и может быть использован для проверки данных пришедших от клиентского приложения. Например, на наличие какого-либо параметра или на его соответствие бизнес-правилам, а также для фильтрации данных:

```
/// <inheritdoc />
protected override PermissionValidationResult ValidateQueryParams(CustomPagedListQueryParams queryParams)
{
    if (queryParams.MicroserviceId == Guid.Empty)
    {
        return new InvalidQueryParamsValidationResult($"{queryParams.MicroserviceId} is required");
    }
    return new PermissionValidationResult();
}
```

## Дополнительно

[Фильтрация данных FilterItems()](https://github.com/Calabonga/Microservice-Template/wiki/FilterItems)
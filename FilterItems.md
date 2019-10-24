_Для версии ASP.NET Core 3.0._

## Описание

Данный метод находится в базовом контроллере `ReadOnlyController' и значит доступен в наследнике `WritableController`:

```
/// <summary>
/// Return default predicate for filtering PagedList result
/// </summary>
/// <param name="predicate"></param>
/// <param name="queryParams"></param>
/// <returns></returns>
protected virtual Expression<Func<TEntity, bool>> FilterItems(Expression<Func<TEntity, bool>> predicate, TQueryParams queryParams)
{
    return null;
}
```

Задача данного метода отфильтровать данные, которые возвращаются в методе `GetPaged()`. Пример фильтрации данных в контроллере `UserProfilesController` для сущности `UserProfile`:

```
/// <inheritdoc />
protected override Expression<Func<UserProfile, bool>> FilterItems(Expression<Func<UserProfile, bool>> predicate, DefaultPagedListQueryParams queryParams)
{
    if (string.IsNullOrEmpty(queryParams.Search)) return predicate;

    var term = queryParams.Search.ToLower();
    predicate = predicate.And(p => p.PonyIdentity.ToLower().Contains(term));
    predicate = predicate.Or(x => x.FirstName.ToLower().Contains(term));
    predicate = predicate.Or(x => x.LastName.ToLower().Contains(term));
    predicate = predicate.Or(x => x.MiddleName.ToLower().Contains(term));
    predicate = predicate.Or(x => x.MobilePhone.ToLower().Contains(term));
    predicate = predicate.Or(x => x.InternalPhone.ToLower().Contains(term));
    predicate = predicate.Or(x => x.CityPhone.ToLower().Contains(term));
    predicate = predicate.Or(x => x.Domain.ToLower().Contains(term));
    predicate = predicate.Or(x => x.City.ToLower().Contains(term));
    predicate = predicate.Or(x => x.Position.ToLower().Contains(term));

    return predicate;
}
```

Данная реализация, используя `PredicateBuilder`, проверяет наличие соответствия условия поиска во всех свойствах сущности `UserProfile`.
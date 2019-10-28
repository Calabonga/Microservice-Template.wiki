_Для версии ASP.NET Core 3.0._

## Описание

В проекте `.Data`, которые сгенерируется Visual Studio на основании шаблонов, в проекте есть папка `DataInitialization`. В 
это папке есть файл `DatabaseInitializer`. `DatabaseInitializer` используется в файле `Program` для создания записей в базе данных при старте приложения. Вернее сказать "создания, если не существует". 

Данный механизм называется сидирование (seeding). Вы можете использовать этот, для того чтобы произвести инициализацию первичных данных в вашем проект.

## Важно понимать

Хочется предостеречь коллег, от возможных проблем. Говоря простыми словами, не следует всё подряд "пихать" в метод сидирования (SEED). Другими словами, в метод SEED должны быть добавлены те данные, которые не смогут попасть в базу данных, кроме как через этот метод. Например, "Администратор системы". Потому что пользователя можно зарегистрировать, но кто ему даст права администратор, если в системе еще нет администраторов? Еще пример, данные для словарей и т.д. и т.п.

## Пример

В качестве примера, в сгенерированном проекте, используется создание пользователя (администратора), который наделяется правами и регистрируется в базе данных.

```
public static async void Seed(IServiceProvider serviceProvider)
{
    using var scope = serviceProvider.CreateScope();
    await using var context = scope.ServiceProvider.GetService<ApplicationDbContext>();

    context.Database.Migrate();

    var roles = AppData.Roles.ToArray();

    foreach (var role in roles)
    {
        var roleManager = scope.ServiceProvider.GetRequiredService<RoleManager<ApplicationRole>>();
        if (!context.Roles.Any(r => r.Name == role))
        {
            await roleManager.CreateAsync(new ApplicationRole { Name = role, NormalizedName = role.ToUpper() });
        }
    }

    #region developer
    var developer1 = new ApplicationUser
    {
        Email = "microservice@yopmail.com",
        NormalizedEmail = "MICROSERVICE@YOPMAIL.COM",
        UserName = "microservice@yopmail.com",
        FirstName = "Microservice",
        LastName = "Administrator",
        NormalizedUserName = "MICROSERVICE@YOPMAIL.COM",
        PhoneNumber = "+79000000000",
        EmailConfirmed = true,
        PhoneNumberConfirmed = true,
        SecurityStamp = Guid.NewGuid().ToString("D"),
        ApplicationUserProfile = new ApplicationUserProfile
        {
            CreatedAt = DateTime.Now,
            CreatedBy = "SEED",
            Permissions = new List<MicroservicePermission>
            {
                new MicroservicePermission
                {
                    CreatedAt = DateTime.Now,
                    CreatedBy = "SEED",
                    PolicyName = "Logs:UserRoles:View",
                    Description = "Access policy for Logs controller user view"
                }
            }
        }
    };

    if (!context.Users.Any(u => u.UserName == developer1.UserName))
    {
        var password = new PasswordHasher<ApplicationUser>();
        var hashed = password.HashPassword(developer1, "123qwe!@#");
        developer1.PasswordHash = hashed;
        var userStore = scope.ServiceProvider.GetService<ApplicationUserStore>();
        var result = await userStore.CreateAsync(developer1);
        if (!result.Succeeded)
        {
            throw new InvalidOperationException("Cannot create account");
        }

        var userManager = scope.ServiceProvider.GetService<UserManager<ApplicationUser>>();
        foreach (var role in roles)
        {
            var roleAdded = await userManager.AddToRoleAsync(developer1, role);
            if (roleAdded.Succeeded)
            {
                await context.SaveChangesAsync();
            }
        }
    }
    #endregion

    await context.SaveChangesAsync();
}
```
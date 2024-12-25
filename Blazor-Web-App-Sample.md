## Blazor Web App as OAuth2.0 client
Модуль `Calabonga.Microservice.IdentityModule` может использоваться как сервер авторизации OAuth2.0. В папке `AuthClientSamples` доступен для просмотра и скачивания пример Blazor Web App приложения, авторизация которого делегирована серверу авторизации `Calabonga.Microservice.IdentityModule`.

## Инструкция

0. Создайте проект с `OpenIddict` из шаблона `Calabonga.Microservice.IdentityModule` и запустите его. Важно при этом использовать версию шаблонов `9.0.2`, потому что все настройки для подключения `Blazor Web App` в шаблон добавлены именно с этой версии.
![image](https://github.com/user-attachments/assets/d8da6882-0c46-4ed3-b0a3-c96ce98457fe)

1. Клонируйте репозиторий https://github.com/Calabonga/Microservice-Template.
2. В папке `AuthClientSamples\BlazorWebApp` найдите проект `Calabonga.BlazorApp` и запустите его.
![image](https://github.com/user-attachments/assets/e7d57438-aac8-42ce-987b-3b7ca58e7ce6)

3. Для входа нажмите `Login` в проекте `BlazorWebApp`
4. Введите логин `microservice@youmail.com` и пароль `123qwe!@#`, далее - кнопку **Log in**. 
![image](https://github.com/user-attachments/assets/33841c04-9d0d-4319-a81e-f591b2b88941)

5. В меню появятся пункты, которые доступны только авторизованным пользователям.
![image](https://github.com/user-attachments/assets/38c48c5d-7acc-4eed-a4b2-575dd7d6b08e)

6. Для выхода нажмите `Logout` в проекте `BlazorWebApp`
![image](https://github.com/user-attachments/assets/66f6354d-346b-4164-b858-b74f53521477)

7. Подтвердите выход на сервере авторизации.
![image](https://github.com/user-attachments/assets/2762f842-d443-41fb-941a-86d977c63875)

8. Можно снова входить, если есть такое желание
![image](https://github.com/user-attachments/assets/e7d57438-aac8-42ce-987b-3b7ca58e7ce6)

Вуаля! [Донаты принимаются](https://boosty.to/calabonga/donate)

Voila! [Donates are welcome](https://boosty.to/calabonga/donate)
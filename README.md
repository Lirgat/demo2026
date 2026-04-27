# Роли

| Роль | Возможности |
|------|------------|
| Гость | Просмотр каталога |
| Клиент | Каталог с фильтрами/поиском + свои заказы |
| Менеджер | Все заказы, смена статусов |
| Администратор | Полный CRUD товаров, заказов, пользователей |

## Запуск

```bash
cd project
pip install -r requirements.txt
createdb cake_shop
python manage.py migrate
python manage.py import_data
python manage.py runserver
```


## Тестовые аккаунты

| Роль | Email | Пароль |
|------|-------|--------|
| Администратор | `kondratieva@cake-shop.ru` | `AdCk76#` |
| Менеджер | `kremov@cake-shop.ru` | `Mn7@gP23` |
| Клиент | `saharova.client@mail.ru` | `Cli3nt#9` |

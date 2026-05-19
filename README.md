# Домашнее задание к занятию «Работа с данными (DDL/DML)»
### Задание 1
1.1. Поднимите чистый инстанс MySQL версии 8.0+. Можно использовать локальный сервер или контейнер Docker.

1.2. Создайте учётную запись sys_temp. 

1.3. Выполните запрос на получение списка пользователей в базе данных. (скриншот)

1.4. Дайте все права для пользователя sys_temp. 

1.5. Выполните запрос на получение списка прав для пользователя sys_temp. (скриншот)

1.6. Переподключитесь к базе данных от имени sys_temp.

Для смены типа аутентификации с sha2 используйте запрос: 
```sql
ALTER USER 'sys_test'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
```
1.6. По ссылке https://downloads.mysql.com/docs/sakila-db.zip скачайте дамп базы данных.

1.7. Восстановите дамп в базу данных.

1.8. При работе в IDE сформируйте ER-диаграмму получившейся базы данных. При работе в командной строке используйте команду для получения всех таблиц базы данных. (скриншот)

*Результатом работы должны быть скриншоты обозначенных заданий, а также простыня со всеми запросами.*


команды по установке и восстановлению дампа базы

```bash 
 sudo apt install mysql-server 						#установка
 mysql --version
 sudo mysql_secure_installation 					#Начальная настройка
 systemctl status mysql
 sudo mysql -u root # вход в sql shell
 wget https://downloads.mysql.com/docs/sakila-db.zip
 unzip sakila-db.zip 							#скачали и распаковали базу
 mysql -u sys_temp -p -h 127.0.0.1 < sakila-db/sakila-schema.sql 	#восстанавливаем схему
 mysql -u sys_temp -p -h 127.0.0.1 < sakila-db/sakila-data.sql   	#восстанавливаем данные
 mysql -u sys_temp -p -h 127.0.0.1
```
```sql
CREATE USER 'sys_temp'@'localhost' IDENTIFIED BY 'TempPassword123!';\
SELECT user, host, plugin FROM mysql.user ORDER BY user;
GRANT ALL PRIVILEGES ON *.* TO 'sys_temp'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
SHOW GRANTS FOR 'sys_temp'@'localhost';
ALTER USER 'sys_temp'@'localhost' IDENTIFIED WITH mysql_native_password BY 'TempPassword123!';
FLUSH PRIVILEGES;
USE sakila;
SHOW TABLES;
```

# звпрос всех пользователей в базе
![скриншот веб-страницы](image/1.png)
# звпрос прав пользователя
![скриншот веб-страницы](image/2.png)
# Список таблиц в sakila
![скриншот веб-страницы](image/3.png)

### Задание 2
Составьте таблицу, используя любой текстовый редактор или Excel, в которой должно быть два столбца: в первом должны быть названия таблиц восстановленной базы, во втором названия первичных ключей этих таблиц. Пример: (скриншот/текст)

+----------------+-----------------------------+
| Таблица        | Первичный ключ              |
+----------------+-----------------------------+
| actor          | actor_id                    |
| address        | address_id                  |
| category       | category_id                 |
| city           | city_id                     |
| country        | country_id                  |
| customer       | customer_id                 |
| film           | film_id                     |
| film_actor     | actor_id, film_id           |
| film_category  | film_id, category_id        |
| film_text      | film_id                     |
| inventory      | inventory_id                |
| language       | language_id                 |
| payment        | payment_id                  |
| rental         | rental_id                   |
| staff          | staff_id                    |
| store          | store_id                    |
+----------------+-----------------------------+




# CRUD_in_Flask
CRUD
CREATE (POST) — Создать нового пользователя:
- curl -X POST -H "Content-Type: application/json" -d '{"name": "Pedro", "surname": "Pascal", "age": 48, "town": "Santiago"}' http://localhost/users

UPDATE (PUT)
- curl -X PUT -H "Content-Type: application/json" -d '{"name": "NewName", "town": "London"}' http://localhost/users/1

DELETE (DELETE)
- curl -X DELETE http://localhost/users/1

GET — Получить данные
- curl -i http://localhost/users/1

Логи
- docker logs -f $(docker ps -qf "name=nginx")
- docker exec -it $(docker ps -qf "name=redis") redis-cli monitor


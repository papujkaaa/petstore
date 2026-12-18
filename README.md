# Тесты PetstoreAPI

5 позитивных тестов:
1) поиск по статусу
2) создание питомца с валидной информацией
3) поиск питомца по ID
4) поиск существующего питомца из списка
5) удаление питомца

## Как запустить:

1. `docker run -d --name petstore -p 8080:8080 swaggerapi/petstore3`
2. `python -m venv .venv && pip install pytest requests`
3. `pytest -v`
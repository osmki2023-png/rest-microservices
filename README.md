# REST, практичне використання

- `product-catalog` — Java, Spring Boot, порт 8080. У `Product` є поле `dueDate` (сьогодні + 5 днів).
- `order-service` — Python, FastAPI, порт 8000. У `Order` є поле `deliveryDate` (сьогодні + 5 днів).

## Запуск

```bash
cd product-catalog
mvn spring-boot:run
```

```bash
cd order-service
pip install -r requirements.txt
uvicorn main:app --port 8000
```

## Перевірка

```bash
curl http://localhost:8080/products
curl -X POST -H "Content-Type: application/json" -d '{"name":"Keyboard","price":75}' http://localhost:8080/products
curl -X POST -H "Content-Type: application/json" -d '[{"product_id":1,"quantity":2}]' http://localhost:8000/orders
curl http://localhost:8000/orders
```

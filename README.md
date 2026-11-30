# API REST – Baozi Store

Aluna: Allana Alves (RU: 4907817)

## Como executar
1. Garanta o MySQL rodando localmente (ou ative o perfil H2 em `src/main/resources/application.properties`).
2. Execute `BaoziStoreApplication.java` pela sua IDE ou `mvn spring-boot:run`.
3. Teste os endpoints no Postman (`http://localhost:8080`):
   - `POST /clientes`: `{"nome": "AllanaAlves4907817", "clienteDesde": "2026-11-29"}`
   - `POST /produtos`: `{"nome": "Baozi Tradicional", "preco": 12.50, "estoque": true}`
   - `POST /pedidos`: `{"clienteId": 1, "produtoId": 1, "quantidade": 5}`

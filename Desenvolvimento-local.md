# Desenvolvimento local

Pré-requisitos: Docker. Para desenvolver: Java 25, Node 24 e Python 3.13.

```bash
docker compose up -d --build        # PostgreSQL, Keycloak, API e frontend
# Porta 8080 ocupada? AQUA_API_PORT=8081 docker compose up -d --build
```

- Aplicação: http://localhost:4200, com usuário `robot.pm` e senha `Robot#Teste123`. Há um usuário por papel: `robot.admin`, `robot.bo`, `robot.pm`, `robot.tl`, `robot.ux`, `robot.qa`, `robot.squad` e `robot.viewer`.
- Console do Keycloak local: http://localhost:8180/admin (`admin` / `admin`).

Essas credenciais valem só para o ambiente local de teste.

| Tarefa | Comando |
|---|---|
| Testes do backend | `./mvnw verify` |
| Testes do frontend | `cd frontend && npx ng test --watch=false` |
| Aceitação Robot | `pip install -r test/robot/requirements.txt`, `rfbrowser init chromium` e `bash test/robot/run_tests.sh` |

Mais detalhes em [Operação, seção 7](https://github.com/dufelizardo/aqua_qe-enterprise-agility-platform/blob/main/doc/OPERACAO.md#7-desenvolvimento-local).

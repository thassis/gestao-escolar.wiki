# Documentação do sistema de Gestão Escolar

Para configurar o Backend:
- [Configuração inicial](Instalação-e-configuração-inicial-do-Backend)
- [Executar o web app](Executar-webapp-Backend)

---
## TODO
Para configurar o Frontend:
- [Configuração inicial](Instalação-e-configuração-inicial-do-Frontend)
- [Executar o web app](Executar-webapp-Frontend)

---
# Para rodar a aplicação completa
- Certifique-se que está na pasta raiz
- Primeiro, construa os containers do banco de dados, backend e frontend
```docker
docker compose build

# Para rodar apenas o backend, sem frontend
```docker
docker compose up --build db backend
```
```
- Depois de terminar a construção, execute a aplicação
```docker
docker compose up
```
- A aplicação estará disponível no endereço [`localhost:3000`](http://localhost:3000)
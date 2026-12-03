# 💳 Credit Decision Engine - Proposal Service

Microsserviço responsável pelo cadastro e gerenciamento de propostas de crédito.

Desenvolvido com foco no aprendizado de APIs REST, arquitetura em camadas, persistência de dados e testes automatizados utilizando FastAPI.

## 🚀 Tecnologias

- Python 3.12+
- FastAPI
- PostgreSQL
- SQLAlchemy
- Pydantic
- Pytest

## ✨ Funcionalidades

- Cadastro de propostas de crédito
- Consulta de propostas por ID
- Listagem de propostas cadastradas
- Validação de duplicidade
- Persistência em PostgreSQL
- Testes automatizados com banco isolado

## 🏗️ Arquitetura

```text
proposal-service/

├── api/
├── services/
├── repositories/
├── models/
├── schemas/
├── core/
└── tests/
```

Fluxo da aplicação:

```text
API → Service → Repository → PostgreSQL
```

## ⚙️ Executando Localmente

```bash
git clone <repositorio>

cd proposal-service

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

uvicorn main:app --reload
```

Swagger:

```text
http://localhost:8000/docs
```

## 🧪 Executando os Testes

```bash
pytest -v
```

## 📌 Endpoints

| Método | Endpoint |
|----------|----------|
| POST | `/propostas` |
| GET | `/propostas` |
| GET | `/propostas/{id}` |


## 👩‍💻 Autora

**Karina Gabriela Ferreira de Oliveira**

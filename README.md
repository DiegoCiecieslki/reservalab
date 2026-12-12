# ReservaLab

Sistema web de reserva de laboratórios do campus, feito para a disciplina Desenvolvimento de Sistemas 1 (IFRS Campus Restinga, Tecnologia em Análise e Desenvolvimento de Sistemas).

O projeto tem duas partes:

- **backend/**: API REST em Django REST Framework (SQLite).
- **frontend/**: interface em Next.js (App Router) com Tailwind CSS.

O navegador conversa apenas com o Next.js. Quem conversa com o Django é o servidor do Next.js (Server Components para leitura e Server Actions para gravação), por isso não é necessário configurar CORS.

## Funcionalidades

- Listagem de laboratórios.
- Agenda de cada laboratório, agrupada por dia, com filtro por data.
- Criação, edição e cancelamento de reservas.
- Exibição dos erros de validação da API no formulário.
- Tela de erro amigável quando a API está fora do ar.

## Regras de negócio

- Não pode haver duas reservas do mesmo laboratório em horários que se sobrepõem.
- A hora de fim deve ser posterior à hora de início.
- Não é possível reservar em uma data passada.
- Desafio extra: o horário de funcionamento é das 07:30 às 22:30. Reservas fora desse intervalo são recusadas.

## Requisitos

- Python 3.13 ou superior
- Node.js 20.9 ou superior (testado com Node 22)

## Como rodar

### 1. Backend (Django)

```bash
cd backend
python -m venv .venv
```

Ative o ambiente virtual:

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Linux/macOS
source .venv/bin/activate
```

Instale as dependências, aplique as migrations, carregue os laboratórios iniciais e suba o servidor:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py loaddata laboratorios
python manage.py runserver
```

A API fica em `http://127.0.0.1:8000/api/` e pode ser explorada pelo navegador (API navegável do DRF).

### 2. Frontend (Next.js)

Em outro terminal:

```bash
cd frontend
npm install
npm run dev
```

Abra `http://localhost:3000`. O Django precisa estar rodando.

Por padrão o frontend usa a API em `http://127.0.0.1:8000/api`. Para mudar, defina a variável de ambiente `API_URL`.

## Testes automatizados

Com o ambiente virtual ativo:

```bash
cd backend
python manage.py test reservas
```

## Endpoints da API

| Método | Rota | Descrição |
|---|---|---|
| GET | `/api/laboratorios/` | Lista os laboratórios |
| GET | `/api/laboratorios/{id}/` | Detalha um laboratório |
| GET | `/api/reservas/` | Lista reservas (filtros opcionais `?laboratorio=` e `?data=AAAA-MM-DD`) |
| POST | `/api/reservas/` | Cria uma reserva |
| GET | `/api/reservas/{id}/` | Detalha uma reserva |
| PUT/PATCH | `/api/reservas/{id}/` | Edita uma reserva |
| DELETE | `/api/reservas/{id}/` | Cancela uma reserva |

## Estrutura

```
reservalab/
  backend/    API Django REST Framework
  frontend/   Interface Next.js + Tailwind CSS
```
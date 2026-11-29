# API de Livros com Flask

## Objetivo
API mínima desenvolvida em Python com Flask que disponibiliza, por meio de uma
requisição HTTP GET, os dados de três livros de uma livraria em formato JSON.

## Instalação das dependências
```bash
python -m venv venv
source venv/bin/activate      # Linux/macOS
venv\Scripts\activate         # Windows
pip install -r requirements.txt
```

## Execução
```bash
python app.py
```
O servidor ficará disponível em `http://127.0.0.1:5000`.

## Rota disponível
| Método | Endereço                          | Descrição                    |
|--------|-----------------------------------|------------------------------|
| GET    | `http://127.0.0.1:5000/livros`    | Retorna os três livros em JSON |

## Exemplo de resposta
```json
{
  "livros": [
    {"id": 1, "titulo": "Dom Casmurro", "autor": "Machado de Assis", "ano": 1899},
    {"id": 2, "titulo": "O Cortiço", "autor": "Aluísio Azevedo", "ano": 1890},
    {"id": 3, "titulo": "A Hora da Estrela", "autor": "Clarice Lispector", "ano": 1977}
  ]# api-livros-flask

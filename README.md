# Mural de recados

Uma página em que qualquer pessoa deixa um recado de até 500 letras e todas veem. A página mostra quantas letras ainda faltam.

## Como rodar
`python3 app.py` e abra http://127.0.0.1:8090. Para mudar a porta ou o arquivo do banco: `PORTA=9000 BANCO=outro.db python3 app.py`.

## Rotas
- `GET /` mostra a página.
- `POST /` publica. Exemplo: `curl -i -d 'texto=Bom dia' http://127.0.0.1:8090/`
- `GET /saude` responde `ok` se o banco está acessível.

## Como testar
`python3 -m unittest`

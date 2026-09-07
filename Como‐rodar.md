pra rodar meu projeto voce precisa ter Node 20, Git e Docker instalados

sem docker (so a api):
npm install
npm run inicio
abre http://localhost:3000/saude

com docker (api + banco juntos, e o jeito que eu recomendo):
docker compose up --build
api em http://localhost:3000/saude
banco em localhost:5432 (usuario postgres, senha postgres)

pra parar:
docker compose down
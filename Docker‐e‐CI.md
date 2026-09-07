eu usei container porque cada dev estava com um ambiente diferente e demorava pra configurar. com o docker compose up qualquer um sobe a api e o banco zerado com a tabela clientes ja criada.

pra integracao continua eu configurei o GitHub Actions no arquivo .github/workflows/integracao.yml. a cada push ele instala o Node, roda os testes e faz o docker build. se o teste quebra, o build nem roda.
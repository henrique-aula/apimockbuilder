#### Projeto: APIMOCKBUILDER
Um programa para criar 'mocks' de endpoints de apis por meio de JSON, ajudando desenvolvedores a testar / desenvolver aplicações com dependências ainda não desenvolvidas.

Nome: Henrique Reinaldi
Tecnologias: Golang e afins (gin, gosec), Javascript, docker


### Como usar:

criar um projeto<br>
`POST http://localhost:7000/projeto/PROJ`
###

listar todos os projetos<br>
`GET  http://localhost:7000/lista`
### 

configurar um endpoint<br>
`POST http://localhost:7000/config/PROJ/endpoint`
###

atualizar um endpoint<br>
`PUT http://localhost:7000/config/PROJ/endpoint`

consumir o mock criado<br>
`GET http://localhost:7000/live/PROJ/endpoint`


em `recursos/` podem ser encontrados exeplos de uso  


### Estratégia de versionamento 
- gitflow simples

### Descricao do pipeline CI/CD

- Existem dois workflows de testes: unitários e de segurança
- Existe também outro workflow que quando possivel cria a imagem da aplicação e posta no GHRC..
- Por fim, existe um workflow de deploy que quando manualmente ativado usa um self hosted runner para mandar a imagem criada pro docker, usando a estratégia RECREATE.

### Testes automatizados:

- Cobrem a parte de operações

Commit com falha planejada: https://github.com/HenriqF/apimockbuilder/commit/2e59983e1090a73476fbf1bf4c7e58d28acef856

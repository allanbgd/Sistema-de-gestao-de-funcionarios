Sistema de Gestão de Funcionários
API REST em Java com Spring Boot para cadastrar, listar, buscar, atualizar e excluir funcionários. Primeiro projeto da Wakanda Academy.
O que faz
CRUD completo de funcionários, com validação e tratamento de erro para funcionário não encontrado.
Um funcionário tem: id, nome, designacao, salario, numero (telefone, 9 dígitos) e endereco.
Endpoints
Base: http://localhost:8080/funcionarios
Método
Rota
Descrição
POST
/funcionarios
Adiciona um funcionário
GET
/funcionarios
Lista todos os funcionários
GET
/funcionarios/{id}
Busca um funcionário pelo id
PUT
/funcionarios/{id}
Atualiza um funcionário
DELETE
/funcionarios/{id}
Exclui um funcionário
Exemplo de corpo (POST/PUT):
{
  "nome": "Ana Silva",
  "designacao": "Desenvolvedora",
  "salario": 3500.0,
  "numero": 999999999,
  "endereco": "Rua Exemplo, 123"
}
Tecnologias
Java 17
Spring Boot 3.3.1 — Spring Web, Spring Data MongoDB, Actuator e DevTools
MongoDB — persistência, coleção funcionarios
Lombok
Maven
Arquitetura
src/main/java/com/wakandaacademy/sistemadegestaodefuncionarios/
├── controller/   # FuncionarioController — endpoints REST
├── service/      # FuncionarioService — regras e validação
├── domain/       # Funcionario — documento MongoDB
├── repository/   # FuncionarioRepository
├── exception/    # FuncionarioNotFoundException
└── handler/      # GlobalExceptionHandler
Como rodar
Pré-requisitos: Java 17, Maven e um MongoDB acessível.
Configure a conexão com o MongoDB por variável de ambiente — não coloque usuário e senha no código nem no application.yml:
export SPRING_DATA_MONGODB_URI="mongodb+srv://<usuario>:<senha>@<cluster>/<banco>?retryWrites=true&w=majority"
./mvnw spring-boot:run
A API sobe na porta 8080.
Testes
./mvnw test
Status
Projeto acadêmico concluído, com 3 commits. Próximos passos possíveis: paginação na listagem, retorno de status HTTP adequado em cada operação e testes para o serviço e o controller.

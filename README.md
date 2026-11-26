# Biblioteca Entrelinhas

Trabalho do 2º bimestre de Fundamentos de Programação para Web · UNIPAR · ADS

A aplicação oferece um catálogo de livros brasileiros, consulta de obras por autor e empréstimos com prazo de 14 dias. Os perfis **ADMIN** e **COMUM** têm permissões diferentes no backend e no Angular.

## Executar no Windows ou no Linux

Instale **JDK 21 ou 25**, Maven 3.9+ e Node.js 22.12+ (ou Node.js 24), com npm. Rode os comandos a partir da pasta que contém este README.

**Terminal 1 — API**

```bash
cd backend
mvn spring-boot:run
```

A API roda em <http://localhost:8080>. A documentação interativa fica em <http://localhost:8080/swagger-ui/index.html>.

**Terminal 2 — Angular**

```bash
cd frontend
npm ci
npm start
```

Abra <http://localhost:4200>. Em desenvolvimento, o Angular encaminha `/api` ao backend usando `frontend/proxy.conf.json`. As chamadas chegam à mesma origem no navegador. Em uma implantação, sirva o Angular e encaminhe `/api` na mesma origem, com fallback para `index.html` nas rotas de navegação.

| Perfil | Usuário local | Senha local | Permissões |
| --- | --- | --- | --- |
| ADMIN | `admin` | `Admin@123` | Consultar autores e livros, cadastrar, editar e excluir livros, gerenciar seus empréstimos |
| COMUM | `leitor` | `Leitor@123` | Consultar autores e livros, gerenciar seus empréstimos |

As contas e obras de demonstração são preparadas no backend e gravadas no banco. O Angular lê tudo pela API. A API escuta em loopback por padrão. `DEMO_ENABLED=false` desativa a carga inicial. As variáveis `DEMO_ADMIN_PASSWORD` e `DEMO_READER_PASSWORD` se aplicam à criação das contas em banco novo.

### Banco de dados

Por padrão, a aplicação usa **H2 em arquivo** em `backend/data`, com persistência entre reinicializações. Ao parar e iniciar a API, os registros continuam no banco. A chave JWT é gerada em cada inicialização, então é preciso fazer login novamente depois de reiniciar a API.

Para usar PostgreSQL, crie um banco chamado `entrelinhas` e configure as credenciais na janela do terminal que executará o Maven. Execute estes comandos no PowerShell.

```powershell
$env:DB_URL = 'jdbc:postgresql://localhost:5432/entrelinhas'
$env:DB_USER = 'postgres'
$env:DB_PASSWORD = 'sua-senha-local'
mvn spring-boot:run
```

No Linux, use `export DB_URL=...`, `export DB_USER=...` e `export DB_PASSWORD=...`. O Hibernate cria ou atualiza as tabelas no banco configurado.

## Arquitetura

| Camada | Responsabilidade |
| --- | --- |
| Controller | Recebe requisições HTTP, valida os DTOs de entrada e define respostas e status HTTP |
| Service | Verifica o ano, resolve o autor, aplica regras de empréstimo, autentica e converte entidades em DTOs |
| Repository | Consulta e persiste entidades com Spring Data JPA |
| Model | Entidades JPA `Autor`, `Livro`, `Usuario` e `Emprestimo` |
| DTO | `record` Java para os objetos enviados e recebidos pela API |
| Angular | Páginas, componentes, rotas protegidas, serviços HTTP e interceptador de autenticação |

Um autor pode ter vários livros. Cada livro pertence a um autor e guarda sua chave estrangeira `autor_id`. Um livro pode ter vários empréstimos ao longo do tempo. O serviço impede empréstimos simultâneos para a mesma obra, restringe a devolução à própria conta e preserva o histórico ao bloquear a exclusão de um livro com empréstimos registrados.

## Endpoints

| Método e rota | Ação | Perfis |
| --- | --- | --- |
| `POST /api/auth/login` | Autentica e gera um JWT válido por uma hora | Público |
| `GET /api/livros` | Lista livros e aceita filtros combinados | ADMIN, COMUM |
| `GET /api/livros/{id}` | Consulta um livro | ADMIN, COMUM |
| `POST /api/livros` | Cria um livro | ADMIN |
| `PUT /api/livros/{id}` | Atualiza um livro | ADMIN |
| `DELETE /api/livros/{id}` | Exclui um livro sem histórico de empréstimo | ADMIN |
| `GET /api/autores` | Lista autores, inclusive para o formulário | ADMIN, COMUM |
| `GET /api/autores/{id}/livros` | Consulta obras pelo ID do autor no path | ADMIN, COMUM |
| `GET /api/emprestimos` | Lista empréstimos da conta autenticada | ADMIN, COMUM |
| `POST /api/emprestimos` | Registra empréstimo da obra para a conta | ADMIN, COMUM |
| `PATCH /api/emprestimos/{id}/devolucao` | Registra a devolução da obra | ADMIN, COMUM |

Use `GET /api/livros?titulo=casmurro&ano=1899&genero=romance` para experimentar três filtros combinados. Título e gênero usam busca parcial sem distinguir maiúsculas de minúsculas. O ano usa correspondência exata.

No Swagger, execute `POST /api/auth/login` com `{"login":"admin","senha":"Admin@123"}`, copie o valor de `token` e cole no botão **Authorize**. O Swagger envia `Authorization: Bearer <token>`. O Angular guarda a sessão em `sessionStorage`, envia o token no interceptador e limpa a sessão no logout ou ao receber `401`.

O CRUD responde com **201** na criação, **200** na leitura e edição e **204** na exclusão. A API pode retornar **400** para dados inválidos, **401** para falha de autenticação, **403** para perfil sem permissão, **404** para registros ausentes e **409** para conflitos de empréstimo ou exclusão. As telas exibem mensagens de sucesso e erro.

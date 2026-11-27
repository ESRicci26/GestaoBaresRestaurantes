# GestaoBaresRestaurantes

Aplicação web para gestão de bares e restaurantes: cardápio, comandas, pedidos, relatórios de consumo e controle de usuários com perfis de acesso.

## Tecnologias

| Item | Tecnologia |
|---|---|
| Linguagem | Java 21 |
| Build | Maven |
| Framework | Spring Boot 3.3 (Web, Validation, JDBC) |
| Acesso a dados | `JdbcTemplate` (sem ORM) |
| Banco de dados | PostgreSQL 14+ (`gestaobaresrestaurantes`) |
| Frontend | Thymeleaf + Bootstrap 5 (layout responsivo) |
| Senhas | BCrypt (`spring-security-crypto`) |
| Testes | JUnit 5 e Mockito |

O projeto **não utiliza Lombok**: getters, setters e builders são escritos explicitamente.

## Arquitetura

O código segue os princípios da Arquitetura Limpa / Hexagonal. As dependências apontam sempre para dentro: o domínio não conhece o Spring, a aplicação não conhece o JDBC nem o HTTP.

```
 ┌──────────────────────────── presentation (web) ───────────────────────────┐
 │  controllers · forms · interceptors · advices   ──►  portas de ENTRADA    │
 └───────────────────────────────────────────────────────────────────────────┘
                                      │  (casos de uso)
 ┌──────────────────────────── application ──────────────────────────────────┐
 │  port.in  (casos de uso)   ◄── implementados por ──  service              │
 │  port.out (repositórios, codificador de senha, publicador de eventos)     │
 └───────────────────────────────────────────────────────────────────────────┘
                                      │
 ┌──────────────────────────── domain ───────────────────────────────────────┐
 │  model · factory · strategy · event · exception   (Java puro)             │
 └───────────────────────────────────────────────────────────────────────────┘
                                      ▲  implementam as portas de SAÍDA
 ┌──────────────────────────── infrastructure ───────────────────────────────┐
 │  persistence (JdbcTemplate) · security (BCrypt) · event · config          │
 └───────────────────────────────────────────────────────────────────────────┘
```

### Estrutura de pacotes (`br.com.javaricci`)

```
domain/
  model/          Categoria, Perfil, Produto, Usuario, Comanda, ItemComanda
  factory/        ComandaFactory, ItemComandaFactory
  strategy/       EstrategiaCalculoTotal, CalculoPorSomaDosItens
  event/          ComandaEncerradaEvent
  exception/      RegraNegocioException e derivadas
application/
  port/in/        AutenticacaoUseCase, CardapioUseCase, ProdutoUseCase,
                  UsuarioUseCase, ComandaUseCase, PedidoUseCase
  port/out/       *Repository, CodificadorSenha, PublicadorEventos
  service/        implementações dos casos de uso
infrastructure/
  persistence/    AbstractJdbcRepository, Jdbc*Repository, mapper/*RowMapper
  security/       BCryptCodificadorSenha
  event/          SpringPublicadorEventos, AuditoriaComandaListener
  config/         BeanConfig, WebMvcConfig
presentation/web/
  controller/     controllers Thymeleaf
  form/           objetos de formulário com Bean Validation
  security/       SessaoUsuario, UsuarioLogado, interceptors
  advice/         tratamento global de erros e dados comuns às telas
```

### Padrões de projeto aplicados

| Padrão | Onde |
|---|---|
| Ports & Adapters (Hexagonal) | `application/port` (portas) e `infrastructure` (adaptadores) |
| Repository | `*Repository` (portas) e `Jdbc*Repository` (adaptadores) |
| Template Method | `AbstractJdbcRepository` define o esqueleto de lista, busca e exclusão |
| Factory | `ComandaFactory` e `ItemComandaFactory` |
| Builder | `Produto.Builder` e `Usuario.Builder` |
| Strategy | `EstrategiaCalculoTotal` (cálculo do total da comanda) |
| Observer / Domain Events | `ComandaEncerradaEvent` e `AuditoriaComandaListener` |
| Adapter | `BCryptCodificadorSenha`, `SpringPublicadorEventos` |
| Chain of Responsibility | `AutenticacaoInterceptor` → `AdministradorInterceptor` |
| Command / DTO | records `DadosProduto`, `DadosUsuario` e os `*Form` |
| Mapper | `*RowMapper` e `ProdutoForm.de(...)` / `UsuarioForm.de(...)` |
| Dependency Injection / Singleton | contêiner do Spring |
| Proxy | `@Transactional` aplicado pelo Spring nos serviços |
| Front Controller / MVC | `DispatcherServlet`, controllers e templates Thymeleaf |

### SOLID

- **S**: cada classe tem uma responsabilidade (controller recebe HTTP, serviço aplica regras, repositório acessa o banco).
- **O**: novas políticas de cobrança entram como novas implementações de `EstrategiaCalculoTotal`.
- **L**: todos os adaptadores respeitam o contrato das portas que implementam.
- **I**: casos de uso pequenos e específicos (`ComandaUseCase` e `PedidoUseCase` são separados).
- **D**: serviços dependem de interfaces (`port.in` / `port.out`), nunca de implementações.

## Banco de dados

Scripts na pasta `database/`:

| Arquivo | Conteúdo |
|---|---|
| `01_criar_banco.sql` | Cria o database `gestaobaresrestaurantes` |
| `02_criar_tabelas.sql` | Cria as tabelas, índices e dados iniciais (perfis, categorias e usuários) |
| `03_dados_exemplo.sql` | (Opcional) Produtos de exemplo |

Tabelas: `perfil`, `categoria`, `produto`, `usuario`, `comanda`, `comanda_produto`.

Os perfis de acesso ficam na tabela `perfil` (coluna `administrador` indica se o perfil acessa as telas administrativas), substituindo qualquer enumeração fixa no código.

As colunas `controla_estoque` e `quantidade_estoque` de `produto` estão reservadas para um futuro controle de estoque e ainda não são usadas pelas telas.

### Criando o banco

**Opção 1: psql**

```bash
psql -U postgres -f database/01_criar_banco.sql
psql -U postgres -d gestaobaresrestaurantes -f database/02_criar_tabelas.sql
psql -U postgres -d gestaobaresrestaurantes -f database/03_dados_exemplo.sql   # opcional
```
## Se utilizar o DUMP que está na pasta database "gestaobaresrestaurantes.sql" não precisa executar os script acima, exceto a criação do database.

**Opção 2: Docker**

```bash
docker compose up -d
```

O banco é criado com os scripts `02` e `03` já aplicados.

**Opção 3: cliente gráfico (pgAdmin, DBeaver...)**: execute `01` conectado ao banco `postgres`; depois conecte-se ao banco `gestaobaresrestaurantes` e execute `02` e `03`.

## Executando a aplicação

Pré-requisitos: JDK 21, Maven 3.9+ e PostgreSQL com o banco criado.

```bash
mvn spring-boot:run
```

Acesse `http://localhost:8080`.

A conexão é configurada em `src/main/resources/application.properties` e pode ser alterada por variáveis de ambiente:

| Variável | Padrão |
|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/gestaobaresrestaurantes` |
| `DB_USUARIO` | `postgres` |
| `DB_SENHA` | `postgres` |

### Usuários iniciais

| Perfil | Login | Senha |
|---|---|---|
| Administrador | `admin` | `admin123` |
| Funcionário | `funcionario` | `func123` |

Altere essas senhas no primeiro acesso, em **Gerenciar usuários**.

### Testes e empacotamento

```bash
mvn test
mvn clean package
java -jar target/gestao-bares-restaurantes-1.0.0.jar
```

## Rotas principais

| Rota | Acesso | Descrição |
|---|---|---|
| `GET /` | Público | Cardápio para clientes |
| `GET/POST /login`, `POST /sair` | Público | Entrada e saída |
| `GET /home` | Logado | Página inicial |
| `GET /comandas` | Logado | Comandas abertas |
| `GET/POST /comandas/nova` | Logado | Abrir comanda |
| `GET /comandas/{id}/cardapio` | Logado | Escolher produtos do pedido |
| `GET /comandas/{id}/pedidos` | Logado | Pedidos da comanda |
| `POST /comandas/{id}/pedidos` | Logado | Lançar pedido |
| `POST /comandas/{id}/pedidos/{item}/remover` | Logado | Remover pedido |
| `POST /comandas/{id}/encerrar` | Logado | Fechar conta e exibir relatório |
| `GET /cardapio/interno` | Logado | Cardápio para consulta interna |
| `GET /admin/comandas` e `/admin/comandas/{id}` | Administrador | Comandas fechadas e relatório |
| `/admin/produtos` | Administrador | Lista, inclusão, edição e remoção de produtos |
| `/admin/usuarios` | Administrador | Lista, inclusão, edição e remoção de usuários |

Para entender o uso do sistema, consulte o [manual do usuário](manual.md).

## Possíveis evoluções

- Autenticação e proteção CSRF com Spring Security.
- Controle de estoque usando as colunas já reservadas em `produto`.
- Novas estratégias de cobrança (taxa de serviço, descontos).
- Migrações de banco com Flyway.

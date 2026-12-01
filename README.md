# Sistema de Reservas de Restaurante – API REST

Trabalho Prático – 3º Trimestre (Spring Boot + JPA + H2)

> **Status: ENTREGA FINAL.** 

## Integrantes
- Ariane, Isabele e Laura

## Tema escolhido
API backend para um **restaurante** gerenciar suas **mesas**, seus **clientes** e as **reservas** de mesas.

| Molde do trabalho | Entidade no sistema | Campo único |
|---|---|---|
| Entidade Base 1 | **Mesa** (código, localização, capacidade, taxa por pessoa) | `codigo` |
| Entidade Base 2 | **Cliente** (nome, e-mail, telefone, data de cadastro automática, bloqueadoAte) | `email` |
| Entidade Central | **Reserva** (mesa + cliente, pessoas, início, fim previsto, taxa, status) | – |

Relacionamentos: `Mesa (1) ↔ (N) Reserva` e `Cliente (1) ↔ (N) Reserva` (`@OneToMany` / `@ManyToOne`).
Status da reserva (`@Enumerated(EnumType.STRING)`): `ATIVA`, `FINALIZADA`, `CANCELADA`, `NAO_COMPARECEU`.

## Regras de negócio (camada `service`)
- **RN1 – Disponibilidade:** uma mesa só pode ser reservada se **não** tiver reserva com status `ATIVA`. Além disso, a quantidade de pessoas não pode ultrapassar a capacidade da mesa.
- **RN2 – Limite:** cada cliente pode ter no máximo **2 reservas ativas** ao mesmo tempo.
- **RN3 – Cálculos automáticos:** o backend calcula sozinho (sem receber no JSON) a `dataHoraFimPrevista` = início **+ 2 horas**, o `valorTaxa` = quantidade de pessoas × taxa por pessoa da mesa, a `dataCriacao` da reserva e a `dataCadastro` do cliente.
- **RN4 – Penalidade:** o não comparecimento só pode ser registrado após **15 minutos de tolerância** do horário da reserva; ao registrá-lo, o cliente fica **bloqueado por 30 dias** e não consegue fazer novas reservas nesse período.

Outras validações: mesa com reservas vinculadas não pode ser excluída; cliente com reservas ativas/histórico não pode ser excluído; cancelamento só antes do início; finalização só após o início; só reservas `ATIVA` mudam de status.

## Estrutura de pacotes
```
com.restaurante
├── controller   (MesaController, ClienteController, ReservaController)
├── service      (MesaService, ClienteService, ReservaService)
├── repository   (MesaRepository, ClienteRepository, ReservaRepository)
├── entity       (Mesa, Cliente, Reserva, StatusReserva)
├── dto          (Request/Response DTOs + ErroResponseDTO)
└── exception    (RegraNegocioException, RecursoNaoEncontradoException,
                 GlobalExceptionHandler com @RestControllerAdvice)
```

## Como executar
Requisitos: Java 17+ e Maven.
```bash
mvn spring-boot:run
```
- API: `http://localhost:8080`
- Console H2: `http://localhost:8080/h2-console` (JDBC URL `jdbc:h2:mem:restaurantedb`, usuário `sa`, sem senha)

## Endpoints
### Mesas
| Verbo | Rota | Ação | Status |
|---|---|---|---|
| POST | `/mesas` | Cadastrar mesa | 201 / 400 |
| GET | `/mesas` | Listar todas | 200 |
| GET | `/mesas/{id}` | Buscar por ID | 200 / 404 |
| GET | `/mesas/busca?localizacao={texto}` | Buscar por localização (query method) | 200 / 400 |
| GET | `/mesas/capacidade?minima={n}` | Buscar por capacidade mínima (query method) | 200 / 400 |
| GET | `/mesas/{id}/reservas` | Listar reservas da mesa | 200 / 404 |
| PUT | `/mesas/{id}` | Atualizar | 200 / 400 / 404 |
| DELETE | `/mesas/{id}` | Excluir (bloqueado se houver reservas) | 204 / 400 / 404 |

### Clientes
| Verbo | Rota | Ação | Status |
|---|---|---|---|
| POST | `/clientes` | Cadastrar cliente | 201 / 400 |
| GET | `/clientes` | Listar todos | 200 |
| GET | `/clientes/{id}` | Buscar por ID | 200 / 404 |
| GET | `/clientes/{id}/reservas` | Listar reservas do cliente | 200 / 404 |
| PUT | `/clientes/{id}` | Atualizar | 200 / 400 / 404 |
| DELETE | `/clientes/{id}` | Excluir (bloqueado se houver histórico) | 204 / 400 / 404 |

### Reservas
| Verbo | Rota | Ação | Status |
|---|---|---|---|
| POST | `/reservas` | Registrar reserva | 201 / 400 / 404 |
| GET | `/reservas` | Listar todas | 200 |
| GET | `/reservas/{id}` | Buscar por ID | 200 / 404 |
| PATCH | `/reservas/{id}/finalizacao` | Finalizar (cliente atendido) | 200 / 400 |
| PATCH | `/reservas/{id}/cancelamento` | Cancelar | 200 / 400 |
| PATCH | `/reservas/{id}/nao-comparecimento` | Registrar não comparecimento (RN4) | 200 / 400 |

## Exemplos de JSON
```json
POST /mesas
{ "codigo": "M01", "localizacao": "Varanda", "capacidade": 4, "taxaReservaPorPessoa": 10.00 }

POST /clientes
{ "nome": "Maria Souza", "email": "maria@email.com", "telefone": "11987654321" }

POST /reservas
{ "mesaId": 1, "clienteId": 1, "quantidadePessoas": 3, "dataHoraInicio": "2026-12-10T20:00:00" }
```

## Tratamento de erros
O `GlobalExceptionHandler` (`@RestControllerAdvice`) devolve sempre o mesmo formato (`ErroResponseDTO`):

| Situação | Status |
|---|---|
| Validação do DTO falhou (`@NotBlank`, `@Email`, `@Min`, ...) — lista os campos em `campos` | 400 |
| Regra de negócio violada (`RegraNegocioException`) | 400 |
| JSON mal formado, parâmetro ausente ou com tipo inválido | 400 |
| Recurso não encontrado (`RecursoNaoEncontradoException`) | 404 |

```json
{
  "timestamp": "2026-12-10T19:30:00",
  "status": 400,
  "erro": "Bad Request",
  "mensagem": "Dados invalidos na requisicao",
  "caminho": "/clientes",
  "campos": { "email": "E-mail invalido" }
}
```

## Testes com Postman
Importe o arquivo `sistema-restaurante.postman_collection.json` (na raiz do projeto) no Postman.
As requisições estão em ordem: cadastre mesas e clientes, crie reservas e depois teste as consultas,
as mudanças de status e os casos de erro.


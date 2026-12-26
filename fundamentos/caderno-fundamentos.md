# Caderno de fundamentos — Engenharia de Software

Resumos dos estudos de fundamentos, com as armadilhas em que caí e perguntas de entrevista.

**Como revisar:** leia a pergunta, responda em voz alta e só depois abra a resposta (clique em "Resposta").

**Projeto prático ligado:** [ledger-service](https://github.com/viniciuspascucci1993/ledger-service)

---

## Guia rápido: como escrever um teste (consulta)

> Para abrir **antes** de escrever qualquer teste. Os exemplos são do ledger.

### A receita, em 6 passos

1. **Nome:** `deve + comportamento + condição` → `deveRecusarQuandoLancamentoJaFoiEstornado`. Se quebrar, o nome diz o que parou de funcionar.
2. **AAA em comentários, em português, antes do código:**
   ```java
   // Arrange: um original salvo e já estornado uma vez
   // Act: estornar de novo
   // Assert: lança EstornoNaoPermitidoException
   ```
3. **Arrange:** monta **só** o que o teste precisa. Guarda em variáveis os valores que você vai conferir depois (`UUID caixa = UUID.randomUUID();`).
4. **Act:** **uma** ação, e o resultado **sempre numa variável** (`var estorno = original.estornar();`). Resultado não guardado = nada para conferir.
5. **Assert:** uma frase por conferência (técnica abaixo).
6. **Mutação:** quebra o código de propósito. O teste **tem que** ficar vermelho. Depois desfaz e confirma o verde.

### A técnica da frase (para cada assert)

Escreve a frase **antes** do código: **sujeito + verbo + complemento**.

> "**O estorno** aponta para **o id do original**."

| Parte da frase | Vira | No exemplo |
|---|---|---|
| **sujeito** = o resultado do Act | **atual** (2º argumento) | `estorno.getEstornoDe()` |
| **complemento** = o que eu já sei | **esperado** (1º argumento) | `original.getId()` |

```java
assertEquals(original.getId(), estorno.getEstornoDe());
//           esperado          atual
```

### Checklist de cada assert (3 perguntas)

1. **O atual vem da variável do Act?** Se não menciona o resultado do Act, provavelmente confere a coisa errada.
2. **O esperado é algo que eu sei de antemão** (variável do Arrange ou valor literal, como `5000`)? Comparar com outro valor produzido pelo código pode deixar os dois iguais **e errados**.
3. **Se eu quebrar o código, esta linha fica vermelha?** Se não, ela não protege nada.

### Qual assert usar

| Quero provar que... | Assert |
|---|---|
| é igual a | `assertEquals(esperado, atual)` |
| é diferente de (ex.: id novo) | `assertNotEquals(naoEsperado, atual)` |
| é verdadeiro / falso | `assertTrue(...)` / `assertFalse(...)` |
| é nulo / não é nulo | `assertNull(...)` / `assertNotNull(...)` |
| lança exceção | `assertThrows(X.class, () -> acao())` (Act e Assert juntos; a ação vai **dentro** da lambda) |
| a causa de uma exceção é de um tipo | `assertInstanceOf(X.class, e.getCause())` |
| um mock foi (ou não) chamado | `verify(mock, times(n)).metodo(...)` / `verify(mock, never())...` |

### Fake, mock ou banco real?

| Quero conferir... | Use | Exemplo no ledger |
|---|---|---|
| o **estado** (o que ficou guardado) | **fake** (implementação em memória da porta) | `LancamentoRepositoryEmMemoria` |
| a **interação** (chamou? quantas vezes?) | **mock** (Mockito) | retentativa chamou o service 2 vezes |
| SQL, constraint, FK, índice | **banco real** (Testcontainers) | `existeEstornoDe`, paginação do extrato |
| contrato HTTP (status, JSON) | `@WebMvcTest` + `@MockitoBean` | `ContaControllerTest` |

- Teste com banco: `@SpringBootTest` + `@Import(TestcontainersConfiguration.class)`; injeta a **porta**, não o adapter; dados únicos por teste (`UUID.randomUUID()`); salva o "pai" antes do "filho" (FK).
- Teste de controller: `@WebMvcTest(MeuController.class)`, com a classe certa; o nome do campo do record vira a chave do JSON (`$.itens`, não `$.items`).
- Service que só delega não precisa de teste próprio. Service com lógica (decisões, regras) precisa.

### Erros que eu já cometi (e o padrão deles)

- **Conferir o objeto errado:** `original.getValorEmCentavos()` em vez de `invertida...`; `original.isEstorno()` em vez de `estorno...`.
- **Conferir o campo errado:** `estorno.getId()` em vez de `estorno.getEstornoDe()`.
- **Jogar fora o resultado do Act:** `original.estornar();` sem variável.
- **Ordem invertida no `assertEquals`:** a mensagem de falha engana ("expected X but was Y" ao contrário).
- **`toString()` de objeto numa mensagem ou comparação:** sai `Lancamento@5e9f...`; use o getter.
- **Teste intermitente:** depender de qual thread ou item "vence" (`resultados.get(0)`); conferir quantidades e conjuntos, não posições que podem mudar.
- **Copiar teste de outro lugar sem adaptar:** `verify`/mock num teste sem mock; `@WebMvcTest` com o controller errado.

**O padrão de quase todos: perder de vista quem é o resultado do Act.** A técnica da frase existe para isso.

### Checklist antes de rodar qualquer teste (4 perguntas)

1. **Guardei o retorno do Act numa variável?** (só pode descartar o que serve de preparação, como o primeiro estorno do teste de conflito)
2. **O sujeito do assert vem do Act?** (a contagem vem do `repository`, não do `replay`)
3. **Os argumentos do `when(...)` batem com o que a requisição envia?** (`"chave-1"` no mock e `"chave-teste"` no header = mock devolve `null`)
4. **Corrigi todas as cópias?** (Ctrl+F no nome do método: a chave entrou numa chamada e faltou na outra)

### Mais tropeços (25 e 26/12)

- **Mock devolvendo `null` do nada:** os argumentos do `when(...)` não batem com a chamada real. Primeira suspeita sempre.
- **`any()` em parâmetro primitivo** (`int`): `NullPointerException` no desempacotamento. Use `anyInt()`, `anyLong()`, `anyBoolean()`.
- **`contentType` da requisição × da resposta:** `post(...).contentType(APPLICATION_JSON)` é o que **envio**; `andExpect(content().contentType(APPLICATION_PROBLEM_JSON))` é o que **volta**. Trocar o da requisição dá 415.
- **Nome da variável diferente entre Act e Assert** (`replay` × `segundo`): não compila.
- **Mesma chave nas duas chamadas** quando o teste quer o 422: agora isso é replay. Para testar "já foi estornado", chaves **diferentes**.
- **Arrange incompleto que passa pelo motivo errado:** o `outro` lançamento sem `salvar` (o teste passaria por acaso, por causa da ordem dos `if`).

---

## 1. Contabilidade de dupla entrada

**Estudado em:** 23/10/2026 · **Fonte:** Modern Treasury, *Accounting for Developers* (Parts I e II)

### Resumo

| Conceito | O que é | Exemplo |
|---|---|---|
| **Conta** | "Balde" que acumula valores de um tipo | Saldo do Cliente A, Caixa, Receita de Tarifas |
| **Lançamento** | O **evento de negócio** registrado | "Tarifa mensal", "PIX de A para B" |
| **Partida** | **Cada linha** do lançamento: conta + débito/crédito + valor | Débito em Saldo do Cliente A, R$ 2 |

- Todo lançamento tem **pelo menos 2 partidas**, e **soma dos débitos = soma dos créditos**.
- Débito e crédito são só **lado esquerdo e lado direito**. Não significam "entrou/saiu" nem "bom/ruim".
- O efeito depende do **tipo da conta**:

| Tipo de conta | Débito | Crédito |
|---|---|---|
| **Ativo** (o que a empresa tem) | aumenta | diminui |
| **Passivo** (o que a empresa deve) | diminui | aumenta |
| **Receita** | diminui | aumenta |

- Motivo: **Ativo = Passivo + Patrimônio**. Cada lado da equação reage de forma oposta.
- **O saldo do cliente é um passivo da empresa**: é dinheiro que ela deve a ele.
- **Saldo é derivado** das partidas, nunca um campo editável. As partidas são a fonte da verdade.
- **Lançamento não se apaga nem se edita**: corrige-se com **estorno** (novo lançamento com as partidas invertidas). O histórico é *append-only*.

### Exemplos

**PIX de R$ 100 de A para B (mesma plataforma):**

| Conta | Tipo | Lançamento |
|---|---|---|
| Saldo do Cliente A | Passivo | Débito R$ 100 (a empresa deve menos a A) |
| Saldo do Cliente B | Passivo | Crédito R$ 100 (a empresa deve mais a B) |

O **Caixa não mexe**: só muda a quem a empresa deve. Por isso PIX interno é instantâneo.

**Tarifa de R$ 2:** Débito em Saldo do Cliente (passivo diminui) · Crédito em Receita de Tarifas (receita aumenta).

### Armadilhas em que caí

- Confundi **lançamento** com o evento que o gera (boleto, empréstimo). O boleto **gera** um lançamento.
- Expliquei débito/crédito por "taxas e dívidas". O que define o efeito é o **tipo da conta**.
- "A plataforma recebe o crédito" → o certo é **"credita a conta de receita"**. Débito e crédito são feitos **em contas**.
- Correção como "marcar como pagamento errado" ainda é **editar**. O certo é **estorno**.

### Perguntas

<details><summary>Por que débitos precisam ser iguais a créditos?</summary>

Dinheiro não surge nem some: sai de um lugar e vai para outro. Débito ≠ crédito significa que o sistema "criou" ou "sumiu" dinheiro, e os livros não fecham.
</details>

<details><summary>Por que o saldo é calculado e não um campo atualizado?</summary>

Um campo à parte pode divergir (bug, concorrência, update que falhou no meio) e não há como provar como chegou ao valor. Calculado das partidas, o saldo é auditável e reconstruível para qualquer data.
</details>

<details><summary>Como se corrige um lançamento errado?</summary>

Com um **estorno**: novo lançamento com as partidas invertidas, ligado ao original. Nada é apagado ou editado.
</details>

---

## 2. Representação monetária

**Estudado em:** 24/10/2026 · **Fonte:** Modern Treasury, *Floats Don't Work for Storing Cents* · **Decisão:** [ADR-001](https://github.com/viniciuspascucci1993/ledger-service/blob/main/docs/adr/001-representacao-monetaria.md)

### Resumo

- **Float/double nunca para dinheiro**: são binários e não representam frações decimais (como 0,10) com exatidão. O erro é estrutural e se acumula.
- `long` em centavos e `BigDecimal` são **ambos exatos**. A escolha entre eles é de **trade-off**, não de precisão.

| Opção | Prós | Contras |
|---|---|---|
| **long em centavos** (escolhida) | Soma/subtração exatas; primitivo, leve, mapeia para BIGINT | Risco de confundir reais com centavos; percentuais exigem arredondamento explícito |
| **BigDecimal** | Multiplicação/divisão com decimais nativas; controle de escala e arredondamento | Objeto: mais lento e mais memória; armadilhas (`new BigDecimal(0.1)`, `equals` compara escala) |

- R$ 12,34 → `1234`. A **moeda** vai em campo separado (ISO 4217, ex.: `BRL`).
- Regras: conversão só **na borda da API**; partida com valor **> 0** (a direção vem do débito/crédito); percentuais arredondados com `HALF_UP`.

### Armadilhas em que caí

- Achei que o artigo recomendava float para finanças. Era o **contraexemplo**.
- Escrevi "long tem mais precisão". Os dois são exatos.
- Escrevi R$ 12,34 → `1,234`. O certo é `1234`: inteiro, sem vírgula.
- "BigDecimal porque é moderno" não é argumento. Stripe e Modern Treasury usam inteiro.

### Perguntas

<details><summary>long em centavos ou BigDecimal: qual é mais preciso?</summary>

Nenhum: os dois são exatos. A diferença está em performance, ergonomia com frações e armadilhas de uso.
</details>

<details><summary>HALF_UP vs HALF_EVEN?</summary>

HALF_UP é o arredondamento "da escola" (0,5 sobe). HALF_EVEN, "do banqueiro", manda o 0,5 para o par mais próximo e evita viés quando se arredonda milhões de vezes.
</details>

---

## 3. TDD e qualidade de testes

**Praticado em:** 24/10 e 30/10/2026 · **No projeto:** regra de equilíbrio do ledger (PR #1)

### Resumo

- Ciclo: **vermelho** (teste falha) → **verde** (implementação mínima) → refatorar.
- Teste de domínio é **JUnit puro**: sem Spring, sem banco.
- Cada teste prova **uma regra**, isolada.
- `assertThrows(ExcecaoEsperada.class, () -> codigo)`: o código que deve falhar fica **dentro** da lambda.
- O **nome** do teste descreve o **comportamento**, não os dados (`deveAceitarLancamentoComMultiplasPartidas`, e não `...Debito100Credito60mais40`).
- `enum` em vez de `boolean`/`String`: torna estados inválidos impossíveis de representar, e o erro vai para o compilador.
- Construtor `private` + métodos de fábrica: a única forma de criar o objeto passa pela validação.

### Armadilhas em que caí

- Teste de valor zero montado com **1 partida só**: passaria por causa da regra de "mínimo 2 partidas", não do valor. **Falso positivo**: o teste precisa falhar e passar pelo motivo certo.
- Criei a partida **fora** do `assertThrows`: a exceção explodiria antes do assert.
- Inventei uma regra ("valor acima de 50") que ninguém pediu. Teste documenta o produto; regra inventada vira mentira.
- Assinatura gerada pela IDE ficou com `@Nullable Object` e `int`. **Revisar o que a IDE gera.**
- Construtor `public` no `Lancamento` furava a validação de equilíbrio.

---

## 4. Transações e concorrência

**Estudado em:** 27/10/2026 · **Fonte:** *DDIA*, cap. 7 · Modern Treasury, *Designing Ledgers with Optimistic Locking*

### Resumo

| ACID | Significa | No ledger |
|---|---|---|
| **A**tomicidade | Tudo ou nada | Débito e crédito gravam juntos, ou nenhum grava |
| **C**onsistência | De um estado válido para outro válido | Constraints nunca violadas |
| **I**solamento | Transações simultâneas não se atrapalham | Dois PIX ao mesmo tempo não corrompem o saldo |
| **D**urabilidade | Commit feito não se perde | Lançamento confirmado não some |

- **Atomicidade é o mecanismo; consistência é a consequência.**
- **Lost update:** duas operações leem o mesmo valor, calculam em cima dele, e a segunda a gravar **sobrescreve** a primeira. A atualização da primeira **se perde**.

| Nível de isolamento | Garante | Observação |
|---|---|---|
| **Read Committed** | Não lê dado não confirmado | **Padrão do Postgres. Não impede lost update** |
| **Repeatable Read** | O que leu não muda na transação | No Postgres, detecta conflito e aborta uma |
| **Serializable** | Igual a rodar uma de cada vez | Mais seguro, mais abortos e retries |

| Lock | Ideia | Como | Bom quando |
|---|---|---|---|
| **Pessimista** | "Vai dar conflito, tranco antes" | `SELECT ... FOR UPDATE` | Muita disputa pela mesma linha |
| **Otimista** | "Conflito é raro, detecto no fim" | Coluna `versao` / `@Version` | Pouca disputa |

- **Hot account** (ex.: Receita de Tarifas recebendo milhares de créditos por segundo): os dois locks vão mal (fila ou tempestade de retries). Solução: **não atualizar linha de saldo**; cada operação é um **INSERT** de partida. Saldo derivado elimina a disputa. Lock só é necessário na conta **debitada**, que precisa checar saldo.

### Armadilhas em que caí

- Respondi "consistência" para as partidas na mesma transação. A letra é **Atomicidade**.
- Descrevi o lost update pela **solução** (versionamento) em vez do **problema**.
- Achei que o Postgres impede lost update no padrão. **Não impede.**
- Escolhi lock pessimista para a hot account. O problema é **uma linha** disputada, e a resposta é modelagem (append-only).

### Perguntas

<details><summary>O que é lost update?</summary>

Duas operações leem o mesmo valor ao mesmo tempo, calculam em cima dele, e a segunda a gravar sobrescreve o resultado da primeira. A atualização da primeira se perde.
</details>

<details><summary>O Postgres no nível padrão impede lost update?</summary>

Não. O padrão é Read Committed. É preciso lock pessimista (`SELECT ... FOR UPDATE`), otimista (versão) ou um nível de isolamento mais alto.
</details>

<details><summary>Como lidar com uma hot account?</summary>

Evitar atualizar uma linha de saldo. Cada operação vira um INSERT de partida (append-only), sem disputa por linha. O saldo é derivado. Conta que só recebe crédito não precisa checar saldo, então não precisa de lock.
</details>

---

## 5. Idempotência

**Estudado em:** 31/10/2026 · **Referências:** Stripe Idempotency-Key · PIX `endToEndId`

### Resumo

- **Retry é inevitável**: o cliente não sabe se a requisição foi processada quando a resposta se perde.
  - Não tentar de novo → arrisca **perder** a operação
  - Tentar de novo sem idempotência → arrisca **duplicar**
- **Idempotente** = executar várias vezes tem o **mesmo efeito** que executar uma vez. É sobre o **estado**, não sobre a resposta.

| Método | Idempotente? |
|---|---|
| `GET`, `PUT`, `DELETE` | Sim |
| `POST` | **Não** (criar lançamento é POST) |

- **Idempotency-Key:** o cliente gera um UUID por operação e o reenvia nos retries. O servidor guarda chave + resposta; chave repetida devolve a resposta guardada sem reexecutar.
- Chave e lançamento **na mesma transação** (atomicidade).
- **Check-then-act** (SELECT + INSERT) falha: as duas requisições fazem o SELECT ao mesmo tempo, antes de qualquer uma inserir, e as duas inserem. Solução: **`UNIQUE` + `INSERT ... ON CONFLICT`**. O banco é o juiz; a perdedora devolve a resposta guardada ou `409` (ainda processando).
- **Mesma chave, corpo diferente** = bug do cliente → **rejeitar** (ex.: `422`). Guardar **hash do corpo** junto com a chave.
- Chaves **expiram** (Stripe: 24h).
- **Kafka** é *at-least-once*: o consumidor guarda os IDs de eventos processados e ignora repetidos.

### Armadilhas em que caí

- Disse que não tentar de novo causaria duplicidade. Causa **perda**.
- Não reconheci o check-then-act como parente do lost update.
- Ia **processar o novo valor** com a mesma chave: o cliente pagaria R$ 250.

### Perguntas

<details><summary>Por que SELECT + INSERT não protege contra requisições simultâneas?</summary>

As duas fazem o SELECT ao mesmo tempo, antes de qualquer uma inserir, e as duas veem que a chave não existe e inserem. Com UNIQUE, o banco só deixa uma inserir; a outra recebe erro de violação.
</details>

<details><summary>Mesma Idempotency-Key com valor diferente: o que fazer?</summary>

Rejeitar explicitamente (ex.: 422). Processar o novo valor duplicaria a operação; devolver a resposta antiga calado enganaria o cliente.
</details>

<details><summary>DELETE retorna 204 e depois 404. Quebra a idempotência?</summary>

Não. Idempotência é sobre o estado final: o recurso está apagado do mesmo jeito.
</details>

---

## 6. Observabilidade

**Estudado em:** 03/11/2026 · **Referências:** OpenTelemetry · Micrometer · Google SRE Book (SLOs e alertas)

### Resumo

- **Monitoramento** responde "tem algo errado?". **Observabilidade** responde "por que, e onde?", inclusive para problemas não previstos.

| Pilar | O que é | Responde |
|---|---|---|
| **Log** | Registro de **um evento específico**, com detalhe | O que aconteceu neste caso? |
| **Métrica** | **Número agregado** no tempo | Quanto e com que frequência? |
| **Trace** | O **caminho de uma requisição** entre serviços, com o tempo de cada etapa | Onde o tempo foi gasto, e onde falhou? |

- Métrica avisa (taxa de erro subiu) → trace localiza (qual serviço) → log detalha (o erro exato).

**Logs:** estruturados (JSON), com **trace ID** em cada linha, **sem dado sensível** (CPF, cartão, senha, token: risco de segurança e LGPD), níveis usados com critério.

| Tipo de métrica | Mede | Exemplo |
|---|---|---|
| **Counter** | Só cresce | Lançamentos criados |
| **Gauge** | Sobe e desce | Conexões no pool, mensagens na fila |
| **Histogram** | Distribuição | Latência p50, p95, **p99** |

- **Percentil, não média:** a média esconde a cauda. 99% em 10ms + 1% em 4s dá média baixa, mas 1 em cada 100 clientes espera 4s.
- **RED:** Rate, Errors, Duration, as três métricas de todo serviço.
- **Cardinalidade:** cada combinação de labels é uma série. Label só com **poucos valores** (`status`, `motivo`). ID específico (`conta_id`) vai no log ou no trace.
- **Trace:** trace = requisição inteira; span = cada etapa. O trace ID viaja no header `traceparent` (W3C) e, no Kafka, nos headers da mensagem. **OpenTelemetry** é o padrão aberto; no Spring Boot, o **Micrometer** faz a ponte.

| Sigla | O que é | Exemplo |
|---|---|---|
| **SLI** | A medição | % de requisições em < 300ms |
| **SLO** | Meta **interna** | 99,9% em < 300ms, por mês |
| **SLA** | **Contrato com o cliente**, com penalidade | 99,5%, ou desconto na fatura |

- SLA mais frouxo que o SLO = **margem de segurança**: o SLO é violado primeiro e o time reage antes da multa.
- **Error budget:** 99,9% permite ~43 min de falha por mês. Sobrou orçamento → features; acabou → estabilidade.
- **Alertar no sintoma, não na causa.** Alerta que acorda alguém precisa significar impacto no cliente e ter ação clara.

### Armadilhas em que caí

- Defini log, métrica e trace de forma genérica e não dei o exemplo do trace: *"este pagamento levou 3s; em qual serviço e etapa?"*
- Disse que o histograma mostra **onde** está a latência. Histograma mostra **quanto e para quantos**; **onde** é trabalho do trace.
- Não expliquei por que média de 50ms convive com reclamação: a **média esconde a cauda**, e é preciso olhar p95/p99.
- No `conta_id` como label, não citei **cardinalidade**, e a pergunta de negócio ("lançamentos por conta") vai para o **banco**.
- Achei que o SLA é mais frouxo "porque tem mais indisponibilidade". É **margem de segurança** antes da penalidade.
- Na pergunta dos alertas, pensei em revisar o SLA. O problema era alertar na **causa** (CPU) e não no **sintoma** (pagamentos falhando).

### Perguntas

<details><summary>Que pergunta só o trace responde bem?</summary>

"Esta requisição demorou 3 segundos: em qual serviço e em qual etapa o tempo foi gasto?" O log mostra cada serviço isolado e a métrica mostra o agregado. Só o trace junta as etapas de uma requisição.
</details>

<details><summary>Latência média de 50ms e clientes reclamando de lentidão. Como é possível?</summary>

A média esconde a cauda: uma pequena parte das requisições pode levar segundos sem mexer muito na média. Olha-se o p95/p99 do histograma, e depois os traces das requisições lentas para achar onde está o tempo.
</details>

<details><summary>Por que não colocar conta_id como label de métrica?</summary>

Cardinalidade: cada valor vira uma série. Um milhão de contas são um milhão de séries, o que deixa o Prometheus lento, consome memória e pode derrubá-lo (e encarece ferramentas pagas). "Quantos lançamentos por conta" é pergunta de negócio, respondida pelo banco.
</details>

<details><summary>SLO vs SLA: qual a diferença, e por que o SLA é mais frouxo?</summary>

SLO é a meta interna; SLA é o contrato com o cliente, com penalidade. O SLA é mais frouxo para dar margem: o SLO é violado primeiro e o time reage antes de chegar à multa.
</details>

<details><summary>Alerta de CPU dispara toda madrugada e é ignorado; uma queda de pagamentos de 20 min não alertou. O que está errado?</summary>

Alertas na causa (CPU) em vez do sintoma (impacto no cliente), gerando fadiga de alerta. Redesenho: alertas de sintoma ligados ao SLO (taxa de erro, p99, burn rate do error budget); CPU vai para o dashboard ou ignora a janela do batch; todo alerta que acorda alguém precisa significar impacto no cliente e ter ação clara.
</details>

---

## 7. Incidente: pool de conexões esgotado

**Praticado em:** 05/11/2026 · Exercício de investigação de incidente (observabilidade na prática)

### Resumo

**O cenário:** alerta de SLO de latência no `POST /pagamentos`, sexta às 20h12.

| Etapa | Sinal | Leitura |
|---|---|---|
| 1. Métricas RED | Rate normal · p50 normal (85ms) · p99 6,2s · erros 2,3% | A **maioria está normal**; uma **fatia de ~2%** está lenta e vira erro. Não é carga |
| 2. Traces lentos vs rápidos | `HikariPool.getConnection` = 5,98s; a query leva 28ms | O banco **não** está lento: a requisição está **na fila esperando conexão** |
| 3. Gauge do pool + logs | Conexões ativas 10/10, pendentes até 30; "Connection is not available"; deploy às 19:50 | **Pool esgotado**, começando logo após um deploy |
| 4. Trace do estorno | `@Transactional` com HTTP de 4,7s dentro | A transação **segura a conexão** enquanto espera a API externa |

- **Gatilho:** API do banco parceiro lenta (fora do nosso controle).
- **Causa raiz:** **chamada HTTP externa dentro de transação de banco**, introduzida no deploy.
- O timeout do pool (6000ms) explica o p99 parado em ~6s e os erros.

**Mitigação imediata:** perguntar **"o que mudou?"** → **rollback** do deploy ou **feature flag**. Primeiro estancar, depois investigar.

**Correção definitiva:**
- Transações **curtas**: commit antes da chamada externa, nova transação depois
- Ou **assíncrono**: outbox + worker com retry e **Idempotency-Key** para o parceiro
- **Timeout** no cliente HTTP, **circuit breaker** e **bulkhead** (limitar a concorrência dos estornos)

### Armadilhas em que caí

- Li o p99 alto como "afeta todo mundo". Com **p50 normal**, a maioria está bem; o problema é a **cauda**.
- Pensei em usar métrica para o tempo de **cada** requisição. Isso é trabalho do **trace**.
- Suspeitei de consultas repetidas e cache. A query estava rápida: o problema era o **tempo que a conexão ficava presa**, não a quantidade de consultas.
- Apontei a API externa como causa raiz. Ela é o **gatilho**; a causa raiz é o **nosso design** (HTTP dentro da transação).
- Propus **aumentar o pool** como mitigação e como correção. Só adia o problema e pode esgotar o `max_connections` do Postgres (pods × pool). Mitigação = rollback/feature flag; correção = tirar o HTTP da transação.

### Perguntas

<details><summary>Rate normal, p50 normal, p99 explodiu e erros subiram. O que isso diz?</summary>

A maioria das requisições está normal e não é problema de carga. Uma fatia pequena está muito lenta, e provavelmente estoura timeout virando erro. É algo específico atingindo parte das requisições.
</details>

<details><summary>O trace mostra getConnection lento e a query rápida. O que está acontecendo?</summary>

O banco não está lento: a requisição espera na fila por uma conexão livre. O pool está esgotado porque algo segura as conexões por muito tempo. Confirma-se com o gauge de conexões ativas/pendentes e os logs de timeout do pool.
</details>

<details><summary>Por que aumentar o pool não resolve?</summary>

Só adia: com mais lentidão ou mais carga, o pool maior esgota igual. E pode estourar o max_connections do banco, já que cada pod tem seu pool. A causa (conexão presa) continua.
</details>

<details><summary>Primeira ação num incidente que começou logo após um deploy?</summary>

Rollback do deploy ou desligar a funcionalidade por feature flag. Primeiro restaurar o serviço, depois investigar a causa com calma.
</details>

<details><summary>Como corrigir uma chamada HTTP externa dentro de uma transação?</summary>

Separar em transações curtas (commit antes da chamada, nova transação depois) ou tornar assíncrono com outbox + worker com retry e Idempotency-Key. Somar timeout no cliente HTTP, circuit breaker e bulkhead.
</details>

---

## 8. Persistência e migrations

**Praticado em:** 06/11 e 08/11/2026 · **No projeto:** ledger-service, semana 2 (branch `feat/persistencia-lancamento`)

### Resumo

**Flyway**
- Arquivo em `src/main/resources/db/migration/`, nome `V1__descricao.sql` (V maiúsculo, versão, **dois** underscores).
- **Migration aplicada não se edita.** O Flyway grava um checksum em `flyway_schema_history`; mudar o arquivo impede a aplicação de subir. Correção = migration nova (`V2__...`). Por isso a revisão vem **antes** de rodar.
- Com `ddl-auto: validate`, o Hibernate confere na subida se as entidades batem com as tabelas. O Flyway manda no schema; o Hibernate só verifica.

**O schema também comunica o negócio**
- `CHECK (valor_em_centavos > 0)` e `CHECK (tipo IN ('DEBITO', 'CREDITO'))` repetem regras do domínio: **defesa em profundidade**. O domínio Java não é o único que escreve na tabela (SQL manual, scripts, outro serviço, bug).
- Sem coluna `atualizado_em`: lançamento é **imutável**; correção é estorno.
- Chave estrangeira no banco (`REFERENCES lancamentos (id)`), mesmo sem relacionamento no JPA.
- Índices em `partidas(conta_id)` (cálculo de saldo) e `partidas(lancamento_id)`. A chave primária já tem índice automático.
- **Moeda** (ADR-001): no **lançamento**, para todas as partidas ficarem na mesma moeda e a regra de equilíbrio continuar valendo. Lacuna ainda não implementada.

**Domínio com identidade**

| Método | Para quê | id e data | Valida? |
|---|---|---|---|
| `criar` | Lançamento **novo** | Gera `UUID.randomUUID()` e `Instant.now()` | Sim |
| `reconstruir` | Lançamento que **já existe** no banco | **Preserva** os valores do banco | Não (já foi validado ao entrar; regra nova não pode quebrar dado antigo) |

- `Instant` é o par natural do `TIMESTAMPTZ`.
- Teste: `assertNotNull` para valor aleatório (criar), `assertEquals` para valor controlado (reconstruir).

**Arquitetura hexagonal**
- O port (`application/port/out/LancamentoRepository`) é uma **interface** que a aplicação define.
- O service **chama** o port; o adapter JPA **implementa** o port. O adapter depende da aplicação, nunca o contrário: **inversão de dependência**.
- Ganhos: testar regra sem banco (repositório falso) e trocar a persistência sem tocar no domínio.
- `Optional` no `buscarPorId` deixa explícito na assinatura que pode não existir, e força quem chama a tratar (ex.: `orElseThrow` → 404). `null` não avisa nada.
- Criar só os pacotes que vão ser usados agora. Pasta vazia não ajuda.

**Entidades JPA**
- Separadas do domínio: o domínio fica sem anotação; o adapter traduz um no outro.
- Construtor vazio `protected` (exigido pelo JPA) e sem setters (entidade imutável; com `@Id` no campo, o JPA acessa os campos direto).
- `@Enumerated(EnumType.STRING)`: grava `"DEBITO"`. Sem isso, grava a posição (0/1) e o `CHECK` recusa.
- `open-in-view: false`: com ele ligado, a conexão fica presa durante a requisição inteira (mesma família do incidente de pool).

**Relacionamentos JPA vs referência por ID**

| | `@OneToMany` / `@ManyToOne` | Referência por ID (UUID) |
|---|---|---|
| Ganho | Conveniência: navega `lancamento.getPartidas()` sem query | Controle: você sabe exatamente que queries rodam |
| Custo | Queries escondidas (N+1), `LazyInitializationException`, cascade com efeito colateral, grafos enormes | Escrever as consultas explicitamente |
| Bom para | CRUDs e domínios pequenos | Sistemas grandes; entre agregados (DDD) |

> "Relacionamentos JPA trocam controle por conveniência. Em domínios pequenos compensa; em sistemas grandes prefiro referência por ID e queries explícitas, porque o comportamento no banco fica previsível."

**Lendo erro de conexão**

| Mensagem | Significa |
|---|---|
| `password authentication failed` | Há um Postgres respondendo, mas recusou usuário/senha |
| `Connection refused` | **Não há Postgres** escutando naquela porta (container parado) |

### Armadilhas em que caí

- Coluna `created_at` num schema todo em português. **Um idioma só** no schema.
- `REFERENCES (lancamentos)`: o certo é `REFERENCES lancamentos (id)` (tabela, depois coluna).
- `CHECK ( IN 'CREDITO' | 'DEBITO')`: faltou a coluna, e o separador é vírgula: `CHECK (tipo IN ('DEBITO', 'CREDITO'))`.
- Misturei o `CHECK` do valor com a moeda (`IN ('BRL', 'USD')`). Valor é número: `CHECK (valor_em_centavos > 0)`.
- Criei o índice de `lancamento_id` na tabela `lancamentos`. A coluna mora em `partidas`.
- Respondi que a falta de `atualizado_em` "é vista pelo índice". O motivo é a **imutabilidade** do lançamento.
- Disse que "o JPA chama o repository". É o **service que chama**; o adapter JPA **implementa**.
- Deixei comentários `// ???` no código já resolvido, mais de uma vez.
- Typo `valorEmXentavos` e setters numa entidade imutável.

### Perguntas

<details><summary>Por que uma migration aplicada não pode ser editada?</summary>

O Flyway grava o checksum de cada migration aplicada. Se o arquivo mudar, o checksum não bate e a aplicação para de subir. Correção se faz com uma migration nova.
</details>

<details><summary>Se o domínio já valida valor > 0, por que um CHECK no banco?</summary>

Defesa em profundidade: o domínio não é o único que escreve na tabela (SQL manual, scripts, outro serviço, bugs). O banco garante a regra para qualquer escritor.
</details>

<details><summary>Por que a tabela de lançamentos não tem atualizado_em?</summary>

Lançamento é imutável: nunca é alterado, só estornado com um novo lançamento. Ter atualizado_em sugeriria que editar é permitido.
</details>

<details><summary>Por que criar e reconstruir são métodos separados?</summary>

Criar gera identidade nova (id e data) e valida. Reconstruir preserva o id e a data do banco. Usar criar na leitura mudaria o id a cada leitura e falsificaria o histórico.
</details>

<details><summary>Quem chama e quem implementa o port do repositório?</summary>

O service da aplicação chama a interface; o adapter JPA a implementa. A dependência aponta do adapter para a aplicação (inversão de dependência), o que permite testar sem banco e trocar a persistência.
</details>

<details><summary>Por que @Enumerated(EnumType.STRING)?</summary>

Sem ele o JPA grava a posição do enum (0, 1). Com STRING grava o nome ("DEBITO"), que é legível, não quebra se a ordem do enum mudar e bate com o CHECK da tabela.
</details>

<details><summary>@OneToMany ou referência por ID?</summary>

Relacionamentos trocam controle por conveniência: risco de N+1, lazy loading e cascades. Em domínios pequenos compensam; em sistemas grandes, referência por ID e queries explícitas deixam o comportamento previsível.
</details>

---

## 9. Padrões de resiliência

**Estudado em:** 10/11/2026 · **Referências:** Resilience4j · *Release It!* (Michael Nygard)

### Resumo

- Dependências **vão** falhar. Objetivo: **falhar rápido, isolar o estrago e se recuperar**.
- **Lenta é pior que fora do ar:** a lenta prende **threads e conexões** enquanto você espera, até os pools esgotarem. A fora do ar falha na hora e devolve o recurso. (Foi o incidente do pool.)

| Padrão | O que faz | Regra de ouro |
|---|---|---|
| **Timeout** | Limita quanto se espera (connect e read) | Toda chamada remota tem um; valor baseado no p99 da dependência |
| **Retry** | Tenta de novo falhas transitórias | Só transitórios (503, 504, timeout), só idempotente, tentativas limitadas, backoff + jitter, **uma camada só** |
| **Circuit breaker** | Para de chamar a dependência que está falhando | Fechado → aberto (passou do limite de falhas) → meio-aberto (testa) → fecha ou reabre |
| **Bulkhead** | Recursos separados por dependência | Uma dependência lenta esgota só o próprio compartimento |
| **Fallback** | Resposta alternativa quando falha | Cache, valor padrão ou enfileirar para depois (outbox) |

**Retry**
- **Não repetir** erros 4xx (`400`, `404`, `422`): falham igual. O `500` é ambíguo.
- **Não repetir** operação não idempotente sem Idempotency-Key: retry de pagamento = cobrança duplicada.
- **Backoff exponencial** dá tempo para a dependência se recuperar; **jitter** (valor aleatório) evita que todos os clientes tentem no mesmo instante (*thundering herd*).

**Circuit breaker**

| Estado | Comportamento |
|---|---|
| Fechado | Chamadas passam; conta as falhas |
| Aberto | Passou do limite → falha na hora, sem chamar |
| Meio-aberto | Após um tempo, deixa algumas passarem. Ok → fecha; falhou → abre |

- Protege **você** (falha em ms, sem segurar threads) e a **dependência** (para de ser bombardeada enquanto se recupera).

**Falha em cascata (A → B → C → D, cada um com 3 retries e 10s de timeout, D lento)**
- Retries se multiplicam: 3 × 3 × 3 = **27 chamadas** no D por requisição.
- Timeouts se empilham: C espera até 30s, B até 90s, A até **270s**, todos segurando threads → todos os pools esgotam.
- Redesenho: retry só na camada externa; **timeouts decrescentes** com *deadline propagation*; circuit breaker e bulkhead em C → D; fallback.

**Na prática (Java):** Resilience4j (`@CircuitBreaker`, `@Retry`, `@Bulkhead`, `@TimeLimiter`) com Spring Boot. Hystrix foi descontinuado. Monitorar estado do circuito, quantidade de retries e recusas do bulkhead.

### Armadilhas em que caí

- Respondi que lenta é pior "porque pode estourar timeout". O timeout é a **proteção**; o motivo é que a lenta **prende threads e conexões**.
- Dei o `500` como exemplo de erro para não repetir. Os exemplos claros são os **4xx**; o 500 é ambíguo.
- Inverti o caso da idempotência: não se repete operação **não idempotente** (sem Idempotency-Key).
- Não soube explicar backoff com jitter.
- Na cascata, não quantifiquei: **27 chamadas** no D e até **270s** de espera em A.

### Perguntas

<details><summary>Por que uma dependência lenta é pior do que uma fora do ar?</summary>

A lenta prende threads e conexões enquanto você espera, até os pools esgotarem e o seu serviço parar. A fora do ar falha na hora e devolve o recurso.
</details>

<details><summary>Quando não fazer retry?</summary>

Em erros não transitórios (4xx como 400, 404, 422), que falham igual de novo, e em operações não idempotentes sem Idempotency-Key, em que o retry duplicaria o efeito (ex.: cobrança).
</details>

<details><summary>Por que backoff exponencial com jitter?</summary>

O backoff exponencial dá tempo para a dependência se recuperar, em vez de martelá-la. O jitter soma um valor aleatório para os clientes não tentarem todos no mesmo instante, evitando ondas sincronizadas.
</details>

<details><summary>Quais os três estados do circuit breaker?</summary>

Fechado: chamadas passam e as falhas são contadas. Aberto: passou do limite, falha na hora sem chamar. Meio-aberto: após um tempo, deixa algumas chamadas passarem; se derem certo fecha, se falharem reabre.
</details>

<details><summary>A → B → C → D, cada um com 3 retries e timeout de 10s, D fica lento. O que acontece e como redesenhar?</summary>

Os retries se multiplicam (27 chamadas no D por requisição) e os timeouts se empilham (A pode esperar 270s), com todas as camadas segurando threads: falha em cascata. Redesenho: retry só na camada externa com backoff e jitter, timeouts decrescentes com deadline propagation, circuit breaker e bulkhead em C → D, e fallback.
</details>

---

## 10. Incidente: cascata de timeouts

**Praticado em:** 12/11/2026 · Lab de incidentes #2 (aplicando os padrões de resiliência)

### Resumo

**O cenário:** esquenta da Black Friday, 19h07. Cadeia `App → BFF → payments → antifraude → ScoreBR (bureau externo)`, com o BFF também chamando o catálogo. Erro do BFF em 35%, sem deploy no dia, tráfego 1,5x (esperado).

| Passo | Leitura |
|---|---|
| 1. Impacto | **35%** das requisições falhando desde ~19h, inclusive **quem só navega**. Vendas paradas no pico: prioridade máxima |
| 2. O que mudou | Sem deploy → mudança veio de **fora**: dependência externa + tráfego |
| Onde começa | No **fim da cadeia**: o antifraude tem o maior erro e é o último serviço interno; os p99 crescem subindo a cadeia. Os de cima só **herdam** a lentidão |
| O enigma | `GET /produtos` falha com catálogo saudável porque o BFF tem **um pool de threads só**: checkouts presos por 30s ocupam todas as threads e a navegação nem consegue começar (**sem bulkhead**) |
| 4. Evidência | Trace: antifraude faz 3 tentativas de 10s no ScoreBR. Pool do BFF em 200/200. Status page do ScoreBR: degradado desde 18:52 |

- **Gatilho:** ScoreBR lento (+ tráfego 1,5x). Externo, vai acontecer de novo.
- **Causa raiz:** o nosso design não aguentou: **sem circuit breaker e sem fallback** no antifraude (até 30s de espera), **sem bulkhead** no BFF, **timeouts não decrescentes**.

**Mitigação (sem deploy, por config/feature flag):** fallback na análise de fraude, por exemplo:
- valor baixo → aprovar com **regras internas**, sem o ScoreBR
- valor alto → **"em análise"**, numa fila para quando o ScoreBR voltar
- É uma **decisão de negócio** (mais risco de fraude vs vendas perdidas): levar ao negócio com números.

**Prevenção:**

| Onde | O quê |
|---|---|
| Antifraude → ScoreBR | Circuit breaker + fallback; timeout curto (~1,5s, pelo p99); no máximo 1 retry com backoff e jitter |
| BFF | Bulkhead: limites separados para checkout e catálogo |
| Cadeia inteira | Timeouts decrescentes (BFF 5s > payments 4s > antifraude 3s > ScoreBR 1,5s), deadline propagation |
| Observabilidade | Alerta na latência do ScoreBR e na abertura do circuito |

### Armadilhas em que caí

- Descrevi o impacto sem números: faltaram os **35%**, o **desde quando** e o fato de **até a navegação** estar afetada.
- Apontei o **payments** como origem. Numa cascata, a origem quase sempre está no **fim da cadeia**.
- Achei que o catálogo estava degradando. Os números dele estavam normais: o problema era o **pool de threads compartilhado do BFF**.
- Confundi gatilho e causa raiz de novo (2º lab seguido). **Gatilho = o que disparou (externo); causa raiz = por que o nosso sistema não aguentou.**
- Propus "um fallback até o novo deploy" sem dizer **qual** fallback, e dependendo de deploy. Mitigação boa é **config/feature flag**, e o fallback precisa ser concreto.
- Na prevenção, citei os padrões certos, mas sem dizer **onde** cada um entra.

### Perguntas

<details><summary>Numa cascata de lentidão, como achar onde o problema começa?</summary>

Olhando a cadeia de baixo para cima: o serviço mais ao fundo que está degradado (aqui, o último serviço interno) costuma ser a origem, e os de cima só herdam a lentidão. Os p99 crescem conforme se sobe na cadeia, porque o tempo se acumula.
</details>

<details><summary>Por que um endpoint que só chama um serviço saudável falha durante a cascata?</summary>

Porque o serviço de entrada (o BFF) compartilha um pool de threads entre todos os endpoints. As requisições presas na chamada lenta ocupam todas as threads, e as outras requisições nem conseguem começar. Falta de bulkhead.
</details>

<details><summary>Neste incidente, qual foi o gatilho e qual foi a causa raiz?</summary>

Gatilho: o ScoreBR ficou lento (somado ao tráfego maior). Causa raiz: o nosso design não aguentou, porque faltavam circuit breaker e fallback no antifraude e bulkhead no BFF, e os timeouts não diminuíam ao longo da cadeia.
</details>

<details><summary>Como mitigar sem deploy quando uma dependência externa de antifraude degrada?</summary>

Ligar por config ou feature flag um fallback: aprovar compras de baixo valor com regras internas e colocar as de alto valor em análise numa fila. É uma decisão de negócio (mais risco vs vendas perdidas), que se leva ao negócio com números.
</details>

<details><summary>Onde entra cada padrão de resiliência numa cadeia BFF → payments → antifraude → bureau externo?</summary>

Circuit breaker, fallback, timeout curto e no máximo 1 retry com backoff na chamada antifraude → bureau; bulkhead no BFF separando checkout e catálogo; timeouts decrescentes com deadline propagation na cadeia inteira; alertas na latência do bureau e na abertura do circuito.
</details>

---

## 11. Adapter, Spring Data e testes de integração

**Praticado em:** 13/11 e 14/11/2026 · **No projeto:** ledger-service, fim da semana 2 (PR #2, tag `v0.2.0`)

### Resumo

**Spring Data**
- `interface XJpaRepository extends JpaRepository<Entidade, TipoDoId>` já traz `save`, `findById`, `saveAll`...
- **Query derivation:** o Spring lê o nome do método e monta a query. `findByLancamentoId(UUID)` → `WHERE lancamento_id = ?`. O nome segue o vocabulário (`findBy` + campo, `And`, `Or`, `OrderBy`); nome livre não funciona e a aplicação nem sobe.
- Consulta complexa (JOIN, SUM, nome livre) → `@Query`.

**Adapter (implementa o port)**
- `salvar`: traduz domínio → entidades; o `lancamentoId` da partida vem do **lançamento** (a partida do domínio não sabe a que lançamento pertence).
- **`@Transactional` = atomicidade:** sem ele, cada `save` commita sozinho e um lançamento pode ficar gravado sem partidas. Com ele, tudo ou nada.
- **Lançamento antes das partidas:** a chave estrangeira exige que o pai exista primeiro.
- `buscarPorId` com `@Transactional(readOnly = true)`; `findById` já devolve `Optional`, e o `map` só roda se existir.
- **Visibilidade:** adapter e repositórios sem `public` → o compilador impede que alguém pule o port. Alternativa: testes de arquitetura com **ArchUnit**.

**Testes de integração com Testcontainers**
- Sobe um Postgres real num container; `@ServiceConnection` liga a aplicação nele sem configurar URL.
- **Mesma imagem da produção** (`postgres:17-alpine`), nunca `latest`.
- Vantagem sobre H2: H2 não é o Postgres (precisão, tipos, regras). Também há módulos para Kafka, RabbitMQ, Redis, LocalStack.
- Custo: segundos por teste → **pirâmide**: muitos testes unitários, poucos de integração.
- O teste injeta o **port**, não o adapter: testa pelo contrato.

**O que o teste de integração pegou**
- **Precisão de data:** Java no Windows gera 100 ns; Postgres guarda microssegundos e **arredonda**. Correção no domínio: `Instant.now().truncatedTo(ChronoUnit.MICROS)`.
- Consulta sem `ORDER BY` **não garante ordem**: procurar a partida pelo **id**, nunca por posição.

**SELECT antes de cada INSERT**
- O `save()` decide insert vs update pela regra "id nulo = novo". Com UUID gerado na aplicação, o id nunca é nulo, então ele faz um SELECT antes de cada gravação (3 queries a mais num lançamento com 2 partidas).
- Correção: a entidade implementa **`Persistable`** e diz quando é nova. Pergunta clássica para quem usa UUID gerado na aplicação.
- `spring.jpa.show-sql=true` mostra o SQL; os INSERTs vão juntos no commit, respeitando a ordem da FK.

**Git**
- Branch mergeada se apaga: o histórico fica na `main` e nas PRs (com "Restore branch").
- Marcos com **tags** (`git tag -a v0.2.0 -m "..."`), que podem virar Releases.

### Armadilhas em que caí

- Nomeei o método `searchForAllPartidas`: fora do vocabulário do Spring Data, a aplicação não sobe. O certo é `findByLancamentoId`.
- Usei `UUID.randomUUID()` como `lancamentoId` das partidas (a FK recusaria). O certo é `lancamento.getId()`.
- Esqueci o `saveAll` das partidas: bug **silencioso**, lançamento gravado sem partidas.
- Disse que o `@Transactional` "serve para dar flush". O motivo é a **atomicidade**.
- Disse "ordem de prevalência" para salvar o lançamento antes. O motivo é a **chave estrangeira**.
- Aceitei o `findBy(id)` do autocomplete embrulhado em `Objects.requireNonNull`; o erro apareceu na linha de baixo (`getId()` não encontrado). Causa na linha de cima.
- Achei que "subiu sem erro" provava que o adapter funcionava. Só o teste de integração prova.
- Filtrei a partida pelo `contaId` (funciona por coincidência) e depois comparei `getId()` com `getContaId()`.
- Tentei `assertThrows` no id inexistente: o port devolve `Optional` vazio, não lança exceção.

### Perguntas

<details><summary>Como o Spring Data cria a query de findByLancamentoId?</summary>

Ele interpreta o nome do método: findBy + o campo lancamentoId da entidade vira WHERE lancamento_id = ?. Nomes fora desse vocabulário fazem a aplicação falhar na subida; consultas complexas usam @Query.
</details>

<details><summary>Por que o salvar do adapter precisa de @Transactional?</summary>

Para gravar lançamento e partidas atomicamente. Sem ele, cada save commita sozinho; se o das partidas falhar, o lançamento fica gravado sem partidas e o ledger desequilibra.
</details>

<details><summary>Por que usar Testcontainers em vez de H2?</summary>

O H2 não é o Postgres: tem outra precisão de data, outros tipos e outras regras. Com Testcontainers o teste roda contra o mesmo banco e versão da produção e pega problemas reais (precisão, CHECK, chave estrangeira).
</details>

<details><summary>Por que o teste falhou comparando a data de criação?</summary>

O Java no Windows gera Instant com 100 ns de precisão e o Postgres guarda microssegundos, arredondando. O valor mudava na ida ao banco. Correção: o domínio trunca para microssegundos ao criar.
</details>

<details><summary>Por que aparece um SELECT antes de cada INSERT com UUID gerado na aplicação?</summary>

O save() do Spring Data considera nova a entidade com id nulo. Com o id já preenchido, ele não sabe se ela existe e consulta o banco antes. A entidade pode implementar Persistable para dizer explicitamente quando é nova.
</details>

<details><summary>O que prova que um adapter de persistência funciona?</summary>

Um teste de integração que grava e lê de volta de um banco real, conferindo os campos (inclusive tipo e ids). A aplicação subir só prova que compila e que o Spring montou os beans.
</details>

---

## 12. Design de API REST

**Estudado em:** 17/11/2026 · **No projeto:** ledger-service, semana 3 (API REST + Idempotency-Key)

### Resumo

**Seguro × idempotente**
- **Seguro** = não altera estado (GET). **Idempotente** = repetir N vezes deixa o **estado** igual a 1 vez (GET, PUT, DELETE). POST não é nenhum dos dois, e por isso existe o **Idempotency-Key**.
- Idempotência fala do **estado do servidor**, não da resposta: `DELETE` 204 e depois 404 continua idempotente.
- Retry automático (cliente HTTP, proxy, Resilience4j) só é seguro em operação idempotente.

**Status codes**

| Situação | Código |
|---|---|
| Criou | **201** + `Location` |
| Aceitou para processar depois | 202 |
| Sucesso sem corpo | 204 |
| JSON malformado / tipo errado / validação de campo | **400** |
| JSON válido que quebra regra de negócio | **422** |
| Sem autenticação ou token inválido/expirado | **401** |
| Autenticado sem permissão | **403** (ou 404 para não revelar que o recurso existe) |
| Conflito com o estado atual | 409 |
| `If-Match` com ETag desatualizado | 412 |
| Método não suportado no recurso | 405 |
| Rate limit | 429 + `Retry-After` |

**Idempotency-Key: as 3 respostas possíveis**
- Chave nova → processa normalmente (201).
- **Mesma chave + mesmo corpo → devolve a resposta original gravada** (201, mesmo corpo, mesmo `Location`), sem criar nada novo.
- Mesma chave + corpo diferente → erro (422 ou 409, documentado). Ainda processando a primeira → 409.

**Erros: RFC 9457 (Problem Details)**
- Corpo padrão: `type`, `title`, `status`, `detail`, `instance`. O Spring Boot 3 tem `ProblemDetail`.
- Nome de exceção Java **não** vaza para a API: o contrato é o status + o `type`.

**Paginação**
- **Offset** (`?page=&size=`): permite pular de página, mas piora em tabela grande e duplica ou pula itens quando os dados mudam.
- **Cursor** (`?after=&limit=`): custo constante via índice (`WHERE (criado_em, id) > (?, ?)`) e estável com inserções. Ideal para extrato e dados append-only.

**Versionamento e evolução do contrato**
- **Adicionar** campo não quebra. **Remover, renomear ou mudar o tipo** quebra.
- Transição sem derrubar ninguém = **expand/contract** (o mesmo das migrations): adicionar o campo novo **ao lado** do antigo, marcar o antigo como deprecated (headers `Deprecation` / `Sunset`), medir quem ainda usa e remover só na `/v2`.

**Concorrência otimista via HTTP**
- GET devolve `ETag`; PUT envia `If-Match`; se mudou no meio → **412**. É o lost update da aula 4 na camada HTTP.

**Nomes de recursos**
- **Substantivos e hierarquia**, nunca verbos: `GET /contas/{id}/extrato`, e não `listExtractByAccount` (isso é estilo RPC).

**API do ledger (semana 3)**

| Operação | Endpoint | Sucesso | Headers | Erros |
|---|---|---|---|---|
| Criar lançamento | `POST /v1/lancamentos` | 201 + `Location: /v1/lancamentos/{id}` | `Idempotency-Key` (obrigatório) | 400 (malformado, valor ≤ 0), 422 (desequilibrado), 422/409 (chave com corpo diferente) |
| Buscar lançamento | `GET /v1/lancamentos/{id}` | 200 | `Cache-Control` longo (é imutável) | 404 |
| Saldo | `GET /v1/contas/{contaId}/saldo` | 200 (`saldoEmCentavos`, `moeda`) | — | saldo zero **não é erro** |
| Extrato | `GET /v1/contas/{contaId}/extrato?limit=50&after=...` | 200 (`itens`, `proximoCursor`) | — | 400 (cursor inválido) |
| Estornar | `POST /v1/lancamentos/{id}/estornos` | 201 + `Location` do **novo** lançamento | `Idempotency-Key` | 404, 409 (já estornado) |
| Alterar / excluir | `PUT` / `DELETE /v1/lancamentos/{id}` | — | — | **405**: o ledger é append-only |

### Armadilhas em que caí

- Respondi **201** para `"valor": "abc"` e para lançamento desequilibrado: seria uma API que **aceita e grava dado inválido**. O certo é 400 e 422.
- Achei que a 2ª chamada do DELETE (404) quebrava a idempotência. A idempotência é sobre o **estado**, não sobre o código da resposta.
- Para a mesma Idempotency-Key com o **mesmo** corpo, pensei em 422/409. O certo é **devolver a resposta original**; o erro é só para corpo diferente.
- Sugeri um "tipo genérico" para mudar `valor` de number para objeto. Isso quebra a tipagem dos clientes; o caminho é expand/contract.
- Dei nomes de endpoint com verbo (`listExtractByAccount`) e citei nome de exceção como erro da API.
- Disse que o lançamento pode ser alterado. O ledger é **append-only**: nunca altera nem exclui; corrige com um **estorno**, que é **outro lançamento** com as partidas invertidas (e não uma tabela separada).

### Perguntas

<details><summary>DELETE /contas/123 retorna 204 e, na segunda vez, 404. Isso quebra a idempotência?</summary>

Não. Idempotência é sobre o estado do servidor: depois de 1 ou de N chamadas, a conta não existe. O código da resposta pode mudar; algumas APIs devolvem 204 nas duas, e ambos os jeitos são aceitos.
</details>

<details><summary>Qual a diferença entre 400 e 422?</summary>

400 é erro de sintaxe ou de formato: JSON quebrado, tipo errado, campo obrigatório ausente. 422 é JSON válido que viola uma regra de negócio, como débitos diferentes de créditos.
</details>

<details><summary>O cliente reenviou a mesma Idempotency-Key com o mesmo corpo. O que a API responde?</summary>

A resposta original, gravada na primeira execução: mesmo status (201), mesmo corpo e mesmo Location, sem criar nada novo. Erro só se o corpo for diferente (422 ou 409) ou se a primeira ainda estiver em processamento (409).
</details>

<details><summary>401 ou 403?</summary>

401 quando não se sabe quem é o cliente: sem token, token inválido ou expirado. 403 quando se sabe quem é, mas ele não tem permissão. Em sistemas multi-tenant, às vezes se devolve 404 para não revelar que o recurso existe.
</details>

<details><summary>Extrato com milhões de linhas e inserções contínuas: offset ou cursor?</summary>

Cursor. Primeiro, o custo é constante, porque o banco vai direto pelo índice (WHERE (criado_em, id) > (?, ?)) em vez de ler e descartar N linhas. Segundo, é estável: inserções durante a navegação não duplicam nem pulam itens.
</details>

<details><summary>Como mudar o tipo de um campo da API sem quebrar os clientes?</summary>

Expand/contract: adicionar o campo novo ao lado do antigo (adição não quebra), marcar o antigo como deprecated com os headers Deprecation e Sunset, acompanhar quem ainda usa e remover o antigo só numa nova versão (/v2).
</details>

<details><summary>Como corrigir um lançamento errado num ledger, e como isso aparece na API?</summary>

Nunca alterando nem excluindo, porque o ledger é append-only e precisa de auditoria. Cria-se um estorno: um novo lançamento com as partidas invertidas, ligado ao original. Na API: POST /v1/lancamentos/{id}/estornos devolve 201 com o Location do novo lançamento, e PUT/DELETE no lançamento devolvem 405.
</details>

<details><summary>Para que servem ETag e If-Match?</summary>

Concorrência otimista via HTTP. O GET devolve a versão (ETag) e a atualização envia If-Match com essa versão. Se outro cliente alterou o recurso no meio, a API responde 412 em vez de sobrescrever (lost update).
</details>

---

## 13. Incidente: cobrança duplicada

**Praticado em:** 19/11/2026 · **Liga com:** idempotência (5), resiliência (9), REST (12)

### Resumo

**Cenário:** Black Friday. O deploy v2.14 reduziu o timeout da chamada ao PSP de 10 s para 2 s e adicionou retry com 3 tentativas. O PSP degradou (p99 de 2,8 s). Resultado: clientes cobrados 2 ou 3 vezes.

**Mecânica:** o payment-service desiste por timeout, **mas o PSP termina a cobrança**; o retry manda outra. O código enviava Idempotency-Key, mas com `UUID.randomUUID()` **dentro** do método com `@Retry`: **uma chave nova por tentativa**, e o PSP via três compras diferentes.

| | |
|---|---|
| **Gatilho** | degradação do PSP (p99 de 2,8 s > timeout de 2 s) |
| **Causa raiz** | chave de idempotência gerada por **tentativa**, e não por **operação** |
| **Teste da causa raiz** | "se eu corrigir isso, o problema fica impossível?" Com a chave estável, o PSP lento só deixa o pagamento lento |

**Mitigação (minutos):** rollback do v2.14 ✅ · desligar o retry (mais falhas para o cliente) · aumentar o timeout (risco de pool esgotado e cascata) · pausar o checkout (último recurso)

**Impacto:** contar duplicados **conciliando com o relatório do PSP**. O nosso banco gravou `FALHA_TIMEOUT` em cobranças que o PSP aprovou, então a query só no banco mostra zero duplicados.

**Clientes afetados:** identificar pelo PSP, estornar **proativamente**, avisar o suporte (com roteiro), o financeiro, os clientes e o jurídico (CDC art. 42: devolução em dobro de cobrança indevida, salvo engano justificável).

**Correção:**
```java
@Retry(name = "psp")
public CobrancaResponse cobrar(Pedido pedido) {
    var request = new CobrancaRequest(pedido.getId(), pedido.getValorEmCentavos());
    return pspClient.post("/charges", request,
        Map.of("Idempotency-Key", "cobranca-" + pedido.getId()));
}
```
A chave identifica **a operação de negócio**, não a tentativa. Se o cliente pode tentar pagar de novo depois de uma recusa real (outro cartão, por exemplo), a chave passa a ser o **id da tentativa de pagamento**, criado e gravado **uma vez**, antes da primeira chamada.

**Timeout = "não sei", não "falhou":** gravar **PENDENTE**, consultar o PSP pela chave ou pelo pedido (reconciliação) e só então marcar APROVADA ou FALHA. Nunca mostrar "pagamento falhou" ao cliente sem saber.

**Prevenção**
- **Teste:** teste de integração com o PSP simulado (WireMock) respondendo **depois** do timeout → afirmar que todas as tentativas usam **a mesma chave** e que existe **uma** cobrança.
- **Revisão de deploy:** checklist em PR que mexe em timeout ou retry: "a operação é idempotente?" e "o timeout está acima do p99 da dependência?". Mudança arriscada sai atrás de **feature flag** e com **canary**.
- **Detecção:** **conciliação automática** com o PSP a cada poucos minutos + alerta quando aparecer mais de uma cobrança aprovada para o mesmo pedido (ou quando subir a quantidade de PENDENTES). Pega em minutos, não por ticket.

### Armadilhas em que caí

- Respostas genéricas na fase 1 ("ponta do iceberg", "avisar o cliente") sem dizer **como medir**, **onde** e **qual ação**.
- Tratei a latência do PSP como a hipótese. Ela é o **gatilho**: sozinha deixa lento, não cobra duas vezes.
- Propus Idempotency-Key como **mitigação**. É **prevenção** (código + deploy = horas). Mitigação é o que dá para fazer em minutos: rollback.
- Chamei de "falha em cascata". Cascata é timeout se propagando entre serviços (lab 2); aqui é retry de operação não idempotente.
- Achei que o `max-attempts: 3` era a causa. Retry com chave estável é inofensivo; o problema era a chave mudar a cada tentativa.
- Sugeri circuit breaker como causa raiz. Ele abre depois que as falhas sobem, quando as primeiras tentativas já cobraram em dobro.
- ✅ Acertei a correção: trocar o UUID aleatório pelo id do pedido.

### Perguntas

<details><summary>O código envia Idempotency-Key e mesmo assim o cliente foi cobrado 3 vezes. Como isso é possível?</summary>

A chave era gerada com UUID.randomUUID() dentro do método anotado com @Retry. Cada tentativa chamava o método de novo e gerava outra chave, então o PSP via três operações diferentes. A chave precisa identificar a operação de negócio (o pedido ou a tentativa de pagamento gravada), não a tentativa técnica.
</details>

<details><summary>Num timeout ao chamar o PSP, o que o sistema deve gravar?</summary>

PENDENTE (desconhecido), nunca FALHA. Timeout significa "não sei": o PSP pode ter processado. O sistema consulta o PSP pela chave ou pelo pedido e só então decide entre APROVADA e FALHA.
</details>

<details><summary>Qual é o gatilho e qual é a causa raiz da cobrança duplicada?</summary>

Gatilho: a degradação do PSP, com p99 de 2,8 s acima do timeout de 2 s. Causa raiz: a chave de idempotência gerada por tentativa. Prova: com a chave estável, o mesmo gatilho só deixaria o pagamento mais lento, sem duplicar.
</details>

<details><summary>Por que a query de duplicados no nosso banco não basta para medir o impacto?</summary>

Porque o banco gravou as tentativas com timeout como falha, mas o PSP aprovou. No banco aparece uma cobrança aprovada por pedido. O impacto real só sai da conciliação com o relatório do PSP.
</details>

<details><summary>Qual a primeira mitigação, e por que não a Idempotency-Key?</summary>

Rollback do deploy que mudou timeout e retry: leva minutos e volta para uma versão conhecida. Corrigir a chave é prevenção, porque exige código, teste e deploy, o que leva horas.
</details>

<details><summary>Como detectar cobrança duplicada em minutos em vez de por reclamação de cliente?</summary>

Conciliação automática e frequente com o PSP, com alerta quando houver mais de uma cobrança aprovada para o mesmo pedido ou quando subir a quantidade de cobranças PENDENTES.
</details>

---

## 14. Estratégia de testes

**Estudado em:** 24/11/2026 · **No projeto:** testes do ledger-service (unitário, fatia web, Testcontainers)

### Resumo

**Pirâmide de testes**

| Nível | Velocidade | Prova | No ledger |
|---|---|---|---|
| **Unitário** | ms | a regra está certa | `LancamentoTest`, `PartidaTest`, `CriarLancamentoServiceTest` |
| **Integração** | s | a peça conversa certo com o mundo real | `LancamentoPersistenceAdapterTest` (Postgres real), `LancamentoControllerTest` (fatia web: Spring MVC + Jackson + validação) |
| **E2E** | min | o fluxo inteiro junto | — |

Quanto mais alto, mais confiança, mas mais lento, frágil e caro. A base é larga: a regra "débito = crédito" se prova no unitário, não subindo Postgres e HTTP.

**Dublês de teste**

| Tipo | O que é | Exemplo |
|---|---|---|
| **Stub** | devolve resposta pronta | `when(buscarLancamento.buscarPorId(id)).thenReturn(...)` |
| **Fake** | implementação real simplificada | `LancamentoRepositoryEmMemoria` (HashMap) |
| **Mock** | verifica se a chamada aconteceu | `verify(criarLancamento, never()).criar(any())` |

- **Fake** para verificar **estado** ("foi salvo?", "o que foi salvo?"): sobrevive a refatoração.
- **Mock** quando a chamada **é** o comportamento ("o e-mail foi enviado?", "o caso de uso **não** foi chamado?").
- Mock demais prende o teste à implementação: refatorou, quebrou, mesmo com o comportamento certo.
- **"Não moque o que não é seu"**: porta própria na frente (`LancamentoRepository`) e adapter testado de verdade (Testcontainers / WireMock).

**O que testar:** regras de domínio, limites (zero, negativo, lista vazia, exatamente 1), contratos (status, formato do erro, campos do JSON), integrações (SQL, mapeamento), concorrência.
**O que não testar:** getters/setters, classe que só delega, o próprio framework.

**Cobertura (Sonar):** é um **piso**, não meta (Lei de Goodhart). Cobertura baixa é sinal confiável; cobertura alta não prova nada (teste sem assert também cobre).
- Configuração boa: excluir DTO/entidade/config/gerado (`sonar.coverage.exclusions`), cobrar o **código novo** com branch de referência, olhar cobertura de **branches**, ignorar mudanças pequenas.
- "Código novo" depende da *new code definition* (versão anterior, N dias, branch de referência). Formatador e imports reorganizados contam como linha alterada → manter o diff pequeno.
- **Mutation testing (PIT):** altera o código de propósito; se os testes continuam verdes, o mutante sobreviveu e o teste não verifica nada.
- Legado difícil: **teste de caracterização** antes de mexer (registra o comportamento atual).

**Testes que passam pelo motivo errado**
- **Só o lado negativo** (BFF: 401 passava sem o plugin JWT). Segurança e validação precisam do negativo **e** do positivo.
- **Nunca ver falhar**: o vermelho do TDD prova que o teste detecta o problema.
- **Tautológico**: configura o mock e confere o próprio mock; não exercita código de produção.
- **Ambiente que mente**: H2 em vez de Postgres. Exemplo real: a precisão do `TIMESTAMPTZ` (microssegundos) que obrigou o `truncatedTo(MICROS)` só apareceu com o Postgres de verdade; `ON CONFLICT` e as migrations do Flyway também se comportam diferente.

**Testes da Idempotency-Key (plano para sexta)**

| Teste | Nível |
|---|---|
| Chave nova → processa, grava a resposta | unitário (fake) |
| Mesma chave + mesmo corpo → devolve a resposta original e existe **um** lançamento | unitário (fake) |
| Mesma chave + corpo diferente → erro (422) | unitário (fake) |
| Erro vira 422 ProblemDetail; header ausente → 400 | fatia web (`@WebMvcTest`) |
| **Duas requisições simultâneas** com a mesma chave → **um** lançamento no banco | integração (Testcontainers): quem garante é a constraint `UNIQUE` do Postgres, que um `HashMap` não prova |

### Armadilhas em que caí

- Chamei o `LancamentoControllerTest` de unitário: ele sobe a fatia web do Spring (MVC, Jackson, validação), é teste de **integração da camada web**.
- Esqueci de dizer os dublês: (a) **fake**, (b) **mock/stub** via `@MockitoBean`, (c) **nenhum** (Postgres real).
- **Inverti** o tautológico: é o **A** (configura o mock e confere o próprio mock). O B exercita o controller e o handler de verdade; o mock só alimenta a dependência.
- Disse que o fake "simula uma resposta": ele é uma implementação que **guarda** de verdade; o teste confere o **estado** (está salvo? `total() == 0`?), não a chamada.
- Contra o H2, faltou motivo concreto: o bug da precisão do `Instant` que só o Postgres real mostrou.
- Para a Idempotency-Key, listei um teste vago. Faltou separar os casos (nova, mesmo corpo, corpo diferente, concorrência) e dizer o nível de cada um.

### Perguntas

<details><summary>Qual a diferença entre stub, fake e mock?</summary>

Stub devolve uma resposta pronta. Fake é uma implementação de verdade, só que simplificada (um repositório em HashMap). Mock verifica se uma chamada aconteceu ou não. Fake verifica estado; mock verifica interação.
</details>

<details><summary>Por que preferir um fake do repositório a verify(repository).salvar(any())?</summary>

O fake prova o resultado: o lançamento está guardado, com o conteúdo certo, e nada foi gravado quando deu erro. O verify só prova que o método foi chamado, talvez com o objeto errado, e quebra se a implementação trocar de método mesmo com o comportamento correto.
</details>

<details><summary>O que é um teste tautológico?</summary>

Um teste que configura o mock para devolver X e depois confere se veio X. Ele não exercita nenhum código de produção: testa o Mockito.
</details>

<details><summary>Por que não trocar Testcontainers por H2?</summary>

O H2 não é o Postgres: dialeto SQL, tipos e comportamentos diferem. No ledger, a precisão do TIMESTAMPTZ (microssegundos) só apareceu com o Postgres real; ON CONFLICT e as migrations do Flyway também mudam. Um teste verde no H2 pode quebrar em produção.
</details>

<details><summary>Qual é a cobertura ideal?</summary>

Cobertura é um piso, não meta. Serve para achar o que não foi testado, mas não prova que os testes verificam algo. A qualidade se mede com mutation testing e revisão. Melhor 70% de testes de regra do que 95% de testes de getter.
</details>

<details><summary>Por que o teste de concorrência da Idempotency-Key precisa de banco real?</summary>

Porque quem garante que só um lançamento é criado é a constraint UNIQUE do Postgres, disputada por duas transações ao mesmo tempo. Um fake em HashMap não reproduz isso.
</details>

<details><summary>Por que um teste de segurança precisa de dois lados?</summary>

O negativo (recusa o inválido) pode passar pelo motivo errado, como no BFF, em que o 401 vinha da falta do plugin JWT. O positivo (aceita o válido) prova que a proteção funciona e não está só bloqueando tudo.
</details>

---

## 15. Incidente resolvido passo a passo: "o app inteiro ficou lento"

**Praticado em:** 26/11/2026 · **Formato:** exemplo resolvido (eu acompanhei) · **Liga com:** transações (4), migrations (8), resiliência/bulkhead (9), incidentes de pool (7) e cascata (10)

### Resumo

**Cenário:** conta digital, `conta-service` (Spring Boot + Postgres). Deploy da v3.8 às 09:40 (filtro por categoria no extrato + migration V14). Às 10:02, com o pico diário, erro 5xx em **todos** os endpoints (inclusive PIX), extrato com p99 de 9 s, pool 20/20 com 140 esperando, CPU do banco a 95%.

**Template (o modelo para os próximos labs):**
`Impacto (número + fonte) → O que mudou → Mitigação (ação + custo) → Hipótese → Evidência → Gatilho × causa raiz → Prevenção (teste / deploy / detecção)`

**Fase 1, Impacto:** olhar erros **por endpoint** (RED), desde quando e tendência. A pergunta-chave: **tem dinheiro envolvido?** PIX falhando sobe a severidade.
> 12% de erro em todos os endpoints desde 10:02, incluindo PIX (~380 transferências/min). Piorando. Severidade alta.

**Fase 2, O que mudou:** deploys, configuração, infraestrutura, provedor, tráfego. **O atraso não inocenta o deploy**: um problema que depende de carga fica escondido até o pico.

**Fase 3, Mitigação:** estancar primeiro, investigar depois.
- Rollback para a v3.7 ✅ (custo: filtro fora do ar).
- Aumentar o pool ou subir pods ❌: o banco já está a 95%; mais conexões = pior.
- **Antes do rollback:** a migration é compatível com o código antigo? **Rollback da aplicação não desfaz a migration.**

| Mudança na migration | A versão anterior funciona? |
|---|---|
| `ADD COLUMN` que aceita nulo | ✅ (o JPA ignora a coluna nos SELECTs; nos INSERTs ela fica nula) |
| `ADD COLUMN ... NOT NULL DEFAULT ...` | ✅ |
| `ADD COLUMN ... NOT NULL` sem default | ❌ INSERTs falham |
| `RENAME` / `DROP` de coluna usada | ❌ |

- Como saber: **no incidente**, ler o arquivo da migration (está no repositório); **no processo**, checklist de PR + expand/contract; **com teste**, ensaiar o rollback em homologação (sobe a nova, volta para a antiga, smoke test).
- Consulta segura em produção: `flyway_schema_history` (a migration terminou com sucesso?). **Nunca** consulta pesada com o banco saturado.

**Fase 4, Hipótese:** uma história que explique **todos** os sinais.
> Consulta nova do extrato lenta → cada requisição segura uma conexão → no pico, as 20 ficam presas → o PIX (mesmo pool) espera, estoura o timeout do Hikari → 5xx.

**Fase 5, Evidência:**
1. `pg_stat_statements`: consulta nova, média de 4,8 s, 57 mil chamadas.
2. `EXPLAIN` (sem `ANALYZE`, depois do rollback): `Seq Scan` em 40 mi de linhas. A antiga: `Index Scan` em `(conta_id, criado_em)`.
3. Diff: `WHERE conta_id::text = :contaId`, com o id chegando como `String`.
- Os testes não pegaram porque o banco de teste tinha 200 linhas: Seq Scan em tabela pequena é instantâneo.

**Fase 6, Gatilho × causa raiz:**
- **Gatilho:** o pico das 10h.
- **Causa raiz:** conversão **na coluna** (`conta_id::text`), que impede o uso do índice.
- **Fator contribuinte:** pool compartilhado entre extrato e PIX (aumentou o estrago, não causou).
- Correção: `WHERE conta_id = :contaId` com parâmetro `UUID` (ou `CAST(:contaId AS uuid)`, convertendo o **parâmetro**). Confirmar com `EXPLAIN`.

**Regra de ouro: nunca aplique função ou conversão na coluna indexada.**

| ❌ Não usa o índice | ✅ Usa o índice |
|---|---|
| `conta_id::text = :id` | `conta_id = CAST(:id AS uuid)` |
| `DATE(criado_em) = '2026-11-26'` | `criado_em >= '2026-11-26' AND criado_em < '2026-11-27'` |
| `LOWER(email) = ...` | índice funcional: `CREATE INDEX ON usuarios (LOWER(email))` |

**Fase 7, Prevenção:**
- **Teste:** teste de integração que roda `EXPLAIN` nas consultas críticas e verifica o uso do índice; carga em homologação com volume real.
- **Deploy:** canary (5% do tráfego), feature flag, checklist "rodou o `EXPLAIN`?".
- **Detecção:** alerta de **saturação do pool** (chega antes dos erros); painel do `pg_stat_statements` antes × depois do deploy.
- **Resiliência:** **bulkhead** (pool ou limite de concorrência separado para o extrato).

### Armadilhas em que caí

- Achei que antes do rollback era preciso consultar produção para ver "se dava para adicionar a coluna". A coluna **já existia** (a migration rodou no deploy); a pergunta certa é se o código **antigo** funciona com o banco **novo**, e isso se responde lendo a migration.
- Achei que o problema era o `String`. É **de que lado** foi a conversão: converter a coluna mata o índice; converter o parâmetro, não.
- Na checagem, marquei "bug no endpoint de transferências". A v3.8 tinha um bug, sim, mas **no extrato**. O PIX quebrou por efeito colateral (pool compartilhado). **O lugar do sintoma não é o lugar da causa.**

### Perguntas

<details><summary>Por que o PIX falhou se a v3.8 não mexeu nele?</summary>

Porque o extrato lento ocupou todas as conexões do pool compartilhado. O PIX ficou esperando uma conexão até estourar o timeout do Hikari. O sintoma apareceu num lugar diferente da causa.
</details>

<details><summary>Por que não aumentar o pool ou subir mais pods para mitigar?</summary>

Porque o gargalo era o banco, já a 95% de CPU. Mais conexões colocam mais consultas brigando pela mesma CPU e pioram o problema.
</details>

<details><summary>Rollback da aplicação desfaz a migration?</summary>

Não. O Flyway não desaplica migrations. Por isso toda migration precisa ser compatível com a versão anterior do código (expand/contract), senão o rollback deixa de ser uma opção.
</details>

<details><summary>Por que `conta_id::text = :id` não usa o índice?</summary>

O índice guarda valores uuid. Para comparar com texto, o banco precisa converter a coluna de cada linha, então lê a tabela inteira (Seq Scan). Convertendo o parâmetro, a comparação é direta e o índice funciona.
</details>

<details><summary>Por que os testes não pegaram a consulta lenta?</summary>

Porque o banco de teste tinha 200 linhas, e um Seq Scan em tabela pequena é instantâneo. Problemas de plano de execução só aparecem com volume, ou com um teste que verifica o EXPLAIN.
</details>

<details><summary>O que é um fator contribuinte e por que separá-lo da causa raiz?</summary>

É algo que não causou o incidente, mas aumentou o estrago, como o pool compartilhado. Separar importa porque, se ele não for corrigido (com bulkhead), a próxima consulta lenta em qualquer endpoint derruba o PIX de novo.
</details>

<details><summary>Qual alerta teria pegado esse incidente mais cedo?</summary>

Saturação do pool de conexões (conexões esperando acima de um limite por alguns minutos). Ela sobe antes dos erros aparecerem: teria disparado por volta das 10:03, e não às 10:15.
</details>

---

## 16. Caso de uso, API REST e Idempotency-Key no ledger (semana 3)

**Praticado em:** 20 a 29/11/2026 · **No projeto:** ledger-service, PR #3 (API) e branch `feat/idempotency-key` · **Liga com:** idempotência (5), REST (12), testes (14), transações (4)

> Roteiro reutilizável: é o passo a passo para implementar uma API com caso de uso e idempotência em qualquer projeto (inclusive no IronVault).

### Resumo

#### 1. O caminho de uma requisição (arquitetura hexagonal)

```
HTTP POST /v1/lancamentos  (header Idempotency-Key + JSON)
  │
  ▼  adapters/in/web
LancamentoController ── request.toCommand(chave) ──► CriarLancamentoCommand
  │
  ▼  application
CriarLancamentoComRetentativa  (porteiro: tenta de novo em corrida)
  │
  ▼
CriarLancamentoService  (@Transactional: hash → busca chave → replay / conflito / cria)
  │                         │
  ▼  domain                 ▼  application/port/out
Lancamento.criar(...)    LancamentoRepository · ChaveIdempotenciaRepository
                            │
                            ▼  adapters/out/persistence
                         adapters JPA → Postgres
  │
  ▼  resposta
LancamentoResponse.from(lancamento) → 201 + Location
```

- **Controller só traduz HTTP:** JSON → comando, resultado → status + corpo. Não monta domínio nem chama repositório.
- **Caso de uso orquestra:** monta o domínio, deixa ele validar, salva. Não sabe nada de HTTP (a chave chega dentro do comando).
- **DTOs na borda (`request`/`response`, records):** o domínio nunca sai direto pela API; cada lado evolui sozinho.
- **Conversões:** `request.toCommand(...)` (HTTP → aplicação) e `LancamentoResponse.from(...)` (domínio → HTTP), ambas dentro do adapter web.
- **Visibilidade:** adapters package-private; fora do pacote só se enxerga a porta. Método sem modificador não é visível em subpacote (`response.from` precisa ser `public`).

#### 2. Validação em três camadas (defesa em profundidade)

| Camada | Exemplo | Papel |
|---|---|---|
| Request | `@Positive`, `@NotNull`, `@NotEmpty List<@Valid ...>` + `@Valid @RequestBody` | erro rápido e claro (400) |
| Domínio | `if (valor <= 0)` na `Partida` | garantia: impossível existir dado inválido, venha de onde vier |
| Banco | `CHECK (valor_em_centavos > 0)` | última linha |

O domínio **nunca** confia em quem o chama: a validação do request protege só uma porta (Kafka, jobs e estorno não passam por ela).

#### 3. Erros: um lugar só, sempre em ProblemDetail

`ApiExceptionHandler extends ResponseEntityExceptionHandler` + `@RestControllerAdvice`.

| Situação | Status | Quem trata |
|---|---|---|
| JSON malformado / tipo errado (`"abc"`) | 400 | herdado do `ResponseEntityExceptionHandler` (`HttpMessageNotReadableException`) |
| Bean Validation falhou (`-100`) | 400 | herdado (`MethodArgumentNotValidException`) |
| Header `Idempotency-Key` ausente | 400 | herdado (`MissingRequestHeaderException`, via `@RequestHeader` obrigatório) |
| Lançamento não encontrado | 404 | `LancamentoNaoEncontradoException` (lançada com `orElseThrow` no controller) |
| Lançamento desequilibrado | 422 | `LancamentoDesequilibradoException` (domínio) |
| Idempotency-Key reutilizada com corpo diferente | 422 | `ChaveIdempotenciaConflitoException` (aplicação) |

- Sem tratamento, uma exceção vira **500** ("culpa do servidor", dispara alerta e retry). Erro do cliente tem que ser 4xx.
- A exceção recebe o **dado** e monta a mensagem (`new ...ConflitoException(chave)`); nada de detalhe interno (hash) na mensagem.

#### 4. Idempotency-Key: as decisões (ADR-002)

- Header `Idempotency-Key` **obrigatório** (sem ele, 400).
- Tabela `idempotency_keys` no **mesmo Postgres**, gravada **na mesma transação** do lançamento.
- Linha: `chave` (PK, `VARCHAR(255)`, chave natural vinda do cliente), `hash_requisicao` (`CHAR(64)`, SHA-256 em hex), `lancamento_id` (FK), `criado_em` (+ índice para a limpeza).
- **A chave identifica a operação; o hash confirma que a repetição é exatamente o mesmo pedido.**
- Validade de 24 horas (limpeza por job — ainda a implementar).

#### 5. A lógica do caso de uso

```java
@Transactional
public Lancamento criar(CriarLancamentoCommand comando) {
    String hash = calcularHash(comando);
    Optional<ChaveIdempotencia> existente = chaveIdempotenciaRepository.buscar(comando.getIdempotencyKey());

    if (existente.isPresent()) {                       // já houve pedido com esse protocolo
        ChaveIdempotencia chave = existente.get();
        if (!hash.equals(chave.getHashRequisicao())) {  // pedido diferente → conflito (422)
            throw new ChaveIdempotenciaConflitoException(comando.getIdempotencyKey());
        }
        return lancamentoRepository.buscarPorId(chave.getLancamentoId()).orElseThrow(); // replay
    }

    Lancamento lancamento = Lancamento.criar(partidas);  // o domínio valida (422 → rollback, chave não fica)
    lancamentoRepository.salvar(lancamento);
    chaveIdempotenciaRepository.salvar(novaChave(comando, hash, lancamento));
    return lancamento;
}
```

- **Hash calculado sobre os campos do comando** (`conta|tipo|valor;...`), não sobre o JSON cru: a ordem dos campos no JSON não interfere.
- **`@Transactional` no caso de uso**: sem ele, cada `salvar` teria a própria transação e uma queda no meio deixaria lançamento sem chave. Os testes com fake **não pegam isso** (HashMap não tem transação).
- **422 de desequilíbrio não grava a chave**: o rollback desfaz tudo; o cliente corrige e tenta de novo com a mesma chave.

#### 6. A corrida e o "porteiro"

```
Req A: buscar → não existe → cria L1 → grava chave → commit ✅ → 201 com L1
Req B: buscar → não existe → cria L2 → grava chave → 💥 PK (23505) no commit → rollback (L2 some)
         └─► porteiro pega DataIntegrityViolationException → chama de novo (transação NOVA)
               → acha a chave → replay → 201 com L1 ✅
```

- O banco já protege o dinheiro (PK + rollback); o porteiro faz a resposta sair certa.
- **Por que outra classe (`CriarLancamentoComRetentativa`)?** O `@Transactional` funciona por **proxy**. Chamada de dentro da própria classe (`this.criar`) **não passa pelo proxy** (auto-invocação) e não abre transação nova. A retentativa precisa vir de fora.
- O erro estoura **no commit** (`JpaTransactionManager.doCommit`), quando o Hibernate manda o `INSERT`.

#### 7. Persistência

- `@JdbcTypeCode(SqlTypes.CHAR)` no campo do hash: sem isso, o `ddl-auto: validate` espera `VARCHAR` e recusa a coluna `CHAR(64)`.
- `JpaRepository<ChaveIdempotenciaEntity, String>`: id `String` = **chave natural** (vem de fora), diferente das chaves substitutas (`UUID`/`long` gerados).
- **Armadilha do `save()` com id preenchido:** o Spring Data faz `SELECT` antes e decide: linha não existe → `INSERT`; **linha existe → `UPDATE` (sobrescreve!)**. Na corrida, uma thread que chegou depois do commit da outra **atualizou** a chave para apontar para o seu lançamento, sem violar a PK e sem erro: dois lançamentos.
- **Correção:** `ChaveIdempotenciaEntity implements Persistable<String>` com `isNew()` sempre `true` → o `save()` vai direto no `INSERT`; se a chave existe, a PK estoura e o porteiro faz o replay. Uma chave de idempotência nunca é atualizada.
- Migration: `CREATE INDEX idx_<tabela>_<coluna>` na coluna usada no `WHERE` da limpeza. A PK já tem índice próprio.

#### 8. Os testes, por camada

| Teste | Nível | Dublê | O que prova |
|---|---|---|---|
| `CriarLancamentoServiceTest` (6) | unitário | **fake** dos dois repositórios | nova / replay / conflito / desequilibrado não grava |
| `LancamentoControllerTest` | fatia web (`@WebMvcTest`) | **mock** (`@MockitoBean`) | 201 + Location, 400 (formato, validação, sem header), 404, 422 (desequilíbrio e chave) |
| `LancamentoPersistenceAdapterTest` | integração | nenhum (Postgres real) | mapeamento e migrations |
| `IdempotenciaConcorrenciaTest` | integração | nenhum (Postgres real) | 10 requisições simultâneas → 1 lançamento |

- **Cada teste prova a sua camada:** "corpo diferente → conflito" no service; "conflito → 422" no controller (lá o corpo só precisa ser válido, quem decide é o mock).
- **O teste acompanha o nome:** se o `@DisplayName` fala da chave, o `assert` olha a chave.
- **O que o teste não confere, ele não protege** (o `detail` errado passou até ser conferido).

**Receita AAA para escrever um teste do zero:**
1. **Arrange:** que situação eu monto? (mock lança X / fake com dados)
2. **Act:** que ação disparo? (requisição, chamada)
3. **Assert:** o que precisa acontecer para eu ter certeza? (status, content-type, título, estado)
Escreva as três respostas em comentários; depois cada uma vira uma ou duas linhas.

**Anatomia do teste de concorrência:**
- `ExecutorService` com N threads = N requisições em paralelo.
- `CountDownLatch(1)` = largada: todas param no `await()` e saem juntas no `countDown()`. Sem isso, não há corrida.
- `Future.get(10, SECONDS)` = resultado de cada thread; exceção na thread vira `ExecutionException`.
- `JdbcTemplate` + contas `UUID.randomUUID()` = conta só o que este teste criou.
- Vermelho esperado antes da correção: `ExecutionException` → `DataIntegrityViolationException` (SQLState 23505).
- **Teste de concorrência pode passar por sorte (timing):** rodando sozinho passou; na suíte inteira, falhou. Por isso: `@RepeatedTest(10)` com **chave única a cada repetição** (`"chave-" + UUID.randomUUID()`). Sem a chave única, da 2ª repetição em diante todas cairiam no replay sem disputa.
- Os avisos `SQLState: 23505` no log, com o teste verde, são o comportamento esperado: as threads batem na PK e o porteiro faz o replay.

#### 9. Pendências conhecidas

- Job de limpeza das chaves com mais de 24 horas.
- O porteiro tenta de novo só uma vez e para qualquer `DataIntegrityViolationException` (aceitável aqui; numa evolução, checar a constraint).

### Armadilhas em que caí

- `Comand` / `toComand` com um "m": usar Shift+F6 para renomear em todo lugar.
- `new Lancamento(...)` dentro do `map` do response: o `map` converte **cada partida** em `PartidaResponse`; o `id` e o `criadoEm` vêm direto do lançamento.
- Construtor do comando com os parâmetros na ordem inversa: ler o "Required × Provided" do IntelliJ.
- Achei que podia apagar o `if` da `Partida` depois do `@Positive` no request: não, defesa em profundidade.
- Valor negativo sem tratamento virava **500**, não 400.
- Coluna `chave` como `UUID`: a chave vem do cliente e pode ter qualquer formato → `VARCHAR(255)`.
- `id_lancamento` em vez de `lancamento_id` (padrão do projeto); getter `getHash_requisicao` (camelCase no Java, underscore só no banco).
- Adapter `public`: deve ser package-private, como os outros.
- Teste do "desequilibrado não grava a chave" conferindo a exceção errada e o repositório errado.
- No teste do 422 do controller, usei corpo com `"abc"`: o Spring barrou com 400 **antes** de chegar ao mock (`HttpMessageNotReadableException`).
- Passei uma frase para a exceção que espera a **chave**: o `detail` saiu sem sentido e o teste não pegou porque não conferia o `detail`.
- `IllegalArgumentException` para "SHA-256 indisponível": o certo é `IllegalStateException` (problema do ambiente, não do argumento).
- Esqueci o `@Transactional` no caso de uso: os fakes passavam, mas o ADR (mesma transação) não estava cumprido.
- O teste de concorrência passou sozinho e falhou na suíte: o `save()` com id preenchido fazia `UPDATE` em vez de `INSERT` e sobrescrevia a chave. Correção com `Persistable` (`isNew() = true`) e teste com `@RepeatedTest`.

### Perguntas

<details><summary>Por que o caso de uso não recebe o header HTTP diretamente?</summary>

Porque a camada de aplicação não deve saber de HTTP. O controller tira a chave do header e coloca no comando; assim o mesmo caso de uso funciona para uma entrada via Kafka ou job.
</details>

<details><summary>Para que serve o hash, se a chave já identifica o pedido?</summary>

A chave diz que já houve um pedido com aquele protocolo. O hash diz se a repetição é exatamente o mesmo pedido. Sem o hash, um corpo diferente com a mesma chave receberia o resultado antigo e o cliente acharia que o pedido novo foi feito.
</details>

<details><summary>Por que calcular o hash a partir do comando e não do JSON cru?</summary>

Porque o mesmo pedido pode chegar com os campos do JSON em ordem diferente ou com espaços diferentes. Montando o texto a partir dos campos, numa ordem fixa, o hash fica estável.
</details>

<details><summary>Por que o 422 de lançamento desequilibrado não deixa a chave gravada?</summary>

Porque a chave e o lançamento estão na mesma transação: a exceção causa rollback de tudo. Isso permite ao cliente corrigir o corpo e tentar de novo com a mesma chave; se a chave ficasse, ele estaria bloqueado.
</details>

<details><summary>Duas requisições iguais chegam juntas. O que garante um único lançamento?</summary>

A chave primária da tabela idempotency_keys: só uma transação consegue inserir a chave; a outra viola a constraint no commit e faz rollback, apagando o próprio lançamento. Um porteiro fora da transação tenta de novo e cai no replay.
</details>

<details><summary>Por que a retentativa precisa estar em outra classe?</summary>

O @Transactional funciona por proxy. Uma chamada de dentro da própria classe não passa pelo proxy (auto-invocação), então não abriria uma transação nova. Chamando a partir de outro bean, cada tentativa ganha a sua transação.
</details>

<details><summary>Os testes com fake passaram sem o @Transactional. Por quê, e o que isso ensina?</summary>

O fake em HashMap não tem transação, então não consegue provar atomicidade. Só o teste de integração com Postgres real (como o de concorrência) prova esse comportamento. Cada tipo de teste prova coisas diferentes.
</details>

<details><summary>Por que validar no request se o domínio já valida?</summary>

O request dá um erro rápido e claro (400) para o cliente. O domínio garante a regra para qualquer porta de entrada. O banco é a última linha. Cada camada pega um tipo de falha diferente.
</details>

<details><summary>Por que a chave de idempotência precisou implementar Persistable?</summary>

Porque, com o id já preenchido, o save() do Spring Data faz SELECT antes e, se a linha existir, faz UPDATE. Numa corrida, a segunda requisição sobrescrevia a chave em vez de violar a chave primária, criando dois lançamentos sem erro. Com isNew() sempre true, o save() faz INSERT, a PK estoura e o replay acontece.
</details>

<details><summary>Por que um teste de concorrência deve ser repetido?</summary>

Porque o resultado depende do timing das threads: ele pode passar por sorte numa execução e falhar em outra. Repetir várias vezes, com dados novos a cada repetição, aumenta a chance de reproduzir a disputa.
</details>

<details><summary>Para que serve o CountDownLatch no teste de concorrência?</summary>

Para soltar todas as threads ao mesmo tempo. Sem ele, a primeira terminaria antes de a última começar e nunca haveria disputa pela chave.
</details>

<details><summary>Como explicar a Idempotency-Key numa entrevista em 30 segundos?</summary>

"No ledger, um POST repetido por timeout criaria dois lançamentos. O cliente manda um header Idempotency-Key; eu guardo a chave com um hash do corpo, na mesma transação do lançamento. Mesma chave e mesmo hash: devolvo o resultado original. Hash diferente: 422. A chave primária resolve requisições simultâneas, com uma retentativa fora da transação, e a chave expira em 24 horas."
</details>

---

## Provão #1 — 29/11/2026

**Parte 1 (múltipla escolha):** 64% (9/14), sem revisão, cobrindo os tópicos 1 a 16.
**Erros:** Q1 (débito/crédito), Q9 (400 × 422), Q10 (timeout = PENDENTE), Q11 (fake × mock), Q12 (converter coluna × parâmetro).
**Padrão:** só um erro é de matéria antiga; os outros quatro são das últimas duas semanas. Não é esquecimento: são **distinções finas**, que já tinham dado trabalho na primeira vez e pedem **repetição**.

**Parte 2 (abertas):** as respostas confirmaram os mesmos pontos.

### Pontos a reforçar

**1. Débito e crédito são lados, não "sai" e "entra".**
- Esquecer a intuição do extrato bancário: quando o banco diz "crédito na sua conta", é do ponto de vista **do banco** (a sua conta é uma dívida dele, um passivo).
- Regra: **Ativo e Despesa aumentam com débito**; **Passivo, Patrimônio Líquido e Receita aumentam com crédito**.
- Venda à vista de R$ 200: **Débito Caixa 200** (ativo aumenta) / **Crédito Receita de vendas 200** (receita aumenta).
- Compra de estoque à vista: Débito Estoque / Crédito Caixa.

**2. 400 × 422:** JSON quebrado ou tipo errado → 400. JSON válido que viola regra de negócio → 422.

**3. Timeout ao cobrar = "não sei".**
- Gravar FALHA é perigoso porque o PSP **pode ter cobrado**: o cliente vê "falhou", paga de novo e é cobrado duas vezes; e a contagem de impacto fica errada.
- Fazer: gravar **PENDENTE** → **consultar o PSP** (reconciliação) → só então decidir. Retentar sem consultar é o que causou o lab 3; retry só com chave de idempotência estável.

**4. Fake × mock.**
- Fake = implementação de verdade, simplificada (HashMap), que **guarda**. O teste confere o **estado**: `repository.total() == 0` prova que nada foi gravado, seja qual for o método usado.
- Mock com `verify` confere a **chamada** e quebra se a implementação trocar de método, mesmo com o comportamento certo.
- O fake não "simula o desequilíbrio": quem decide o desequilíbrio é o domínio de verdade.

**5. Índice e conversão.**
- `conta_id::text = :id` é lento **não por causa do tamanho do texto**, e sim porque o banco precisa **converter a coluna de cada linha**, então não usa o índice (Seq Scan).
- Corrigir convertendo **o parâmetro** (`conta_id = CAST(:id AS uuid)`) ou recebendo o id como `UUID`.

**Plano:** flashcards desses 5 pontos no aquecimento das próximas aulas; o item 4 entra na aula de testes na prática (01/12).

---

## 17. Testes na prática, parte 1: escrevendo do zero

**Praticado em:** 01/12/2026 · **No projeto:** ledger-service, branch `test/pratica-testes` · **Liga com:** testes (14), Idempotency-Key (16)

### Resumo

Três testes que faltavam no ledger, cada um de um tipo:

| Teste | Tipo | Dublê | O que prova |
|---|---|---|---|
| `LancamentoResponseTest` | unitário puro | nenhum | a conversão domínio → DTO não perde nem troca campo |
| `CriarLancamentoComRetentativaTest` | unitário | **mock** | o porteiro tenta de novo só com chave duplicada |
| `ChaveIdempotenciaPersistenceAdapterTest` | integração | nenhum (Postgres real) | grava, busca, vazio quando não existe, falha com chave duplicada |

**Receita para qualquer teste**
1. **Nome:** `deve + comportamento + condição` (`deveTentarDeNovoQuandoChaveDuplicada`). Se quebrar, o nome diz o que parou de funcionar. "Sem bug" não diz nada.
2. **AAA em comentários primeiro**, em português. O Assert precisa ser uma **lista concreta** ("id igual, data igual, quantidade igual..."), não o objetivo ("garantir que não perdeu nada").
3. **`assertEquals(esperado, atual)`**: o esperado é o que você sabe que é verdade; o atual é o que o código produziu. Invertido, a mensagem de erro engana.
4. **Mutação manual:** quebre o código de propósito (troque `getId()` por `UUID.randomUUID()`, troque o `return` do catch por `throw ex`). O teste **tem que ficar vermelho**. Se continuar verde, não protege nada.

**Mockito**
- `mock(Classe.class)` funciona com classe, não só interface.
- Respostas em sequência: `when(...).thenThrow(new X(...)).thenReturn(valor)` (1ª chamada lança, 2ª devolve).
- `verify(mock, times(2)).metodo(...)` confere quantas vezes foi chamado.
- Aqui o mock é a escolha certa porque o comportamento testado **é a interação** ("tentou de novo?").

**Exceções:** `assertThrows(X.class, () -> acao())` é **Act e Assert na mesma linha**; a ação vai dentro da lambda.

**Preparação comum:** campos `final` na classe ou `@BeforeEach`; os dois funcionam porque o JUnit cria uma instância nova por teste (mock "zerado" em cada um).

**Integração com banco**
- `@SpringBootTest` + `@Import(TestcontainersConfiguration.class)`: sem elas, o `@Autowired` fica `null`.
- Injetar a **porta**, não o adapter.
- Chave estrangeira: para gravar uma chave, salvar antes um lançamento de verdade e usar o id dele.
- Dados únicos por teste (`"chave-" + UUID.randomUUID()`): o banco é compartilhado.
- O teste de chave duplicada **protege a correção do `Persistable`**: se o `isNew()` sumir, ele pega.

### Armadilhas em que caí

- Apaguei asserts sem perceber ao editar por partes (3 do lançamento, depois 3 da partida). Revisar o teste inteiro antes de rodar.
- `assertEquals` com a ordem invertida, duas vezes.
- Comparei `size()` com a lista inteira: compila (`Object`), mas falha.
- **Sombreamento:** criei `service = mock(...)` dentro do teste, escondendo o campo usado pelo porteiro.
- Usei `toString()` de um objeto onde precisava do texto da chave: devolve `ChaveIdempotencia@5e9f...`. Use o getter.
- A "chave duplicada" com um `UUID.randomUUID()` novo não era duplicada. Reaproveitar o objeto ou usar `chave.getChave()`.
- `@DisplayName` dizendo o contrário do teste ("quando chave for duplicada" no teste de "não é duplicada").

### Perguntas

<details><summary>Por que a ordem do assertEquals importa?</summary>

Porque a mensagem de falha é "expected: X but was: Y". Com a ordem invertida, ela diz que o esperado era o valor errado e manda você procurar o bug no lugar errado.
</details>

<details><summary>Como saber se um teste realmente protege o código?</summary>

Quebrando o código de propósito (mutação). Se o teste ficar vermelho, ele detecta o problema; se continuar verde, não protege nada. É o mutation testing feito à mão.
</details>

<details><summary>Quando o mock é melhor que o fake?</summary>

Quando o comportamento que se quer provar é a própria interação, como "tentou de novo?" ou "não chamou o caso de uso?". Para verificar o resultado (o que foi guardado), o fake é melhor.
</details>

<details><summary>O que é sombreamento (shadowing) num teste?</summary>

Declarar uma variável local com o mesmo nome de um campo. A local esconde o campo, e você acaba configurando um objeto diferente do que o código testado usa.
</details>

---

## 18. Rateio e saldo da conta: o método dos 4 passos e agregação no banco

**Praticado em:** 05/12/2026 · **No projeto:** ledger-service, branches `feat/rateio` e `feat/saldo` · **Liga com:** partidas dobradas (domínio), testes (14, 17), adapter e testes de integração (11)

### Resumo

**Método dos 4 passos para qualquer lógica nova** (combinado depois de travar no rateio)
1. **Resolver na mão, com números.** R$ 10,00 em 3 partes = 1000 centavos ÷ 3 → 333, 333, 333 e sobra 1.
2. **Descrever os passos em português.** "Divide inteiro; pega o resto; dá 1 centavo a mais para as primeiras partes até o resto acabar."
3. **Traduzir cada frase em uma linha de código.** `base = total / partes`, `resto = total % partes`, `base + (i < resto ? 1 : 0)`.
4. **Rodar os testes.**

E separar sempre: **código de teste verifica**, **código de produção faz**.

**Rateio** (veio de uma sugestão no LinkedIn: dividir $10 em 3)
- Centavos são `long`: nunca `double` para dinheiro.
- O resto vai **centavo a centavo para as primeiras partes**: 334, 333, 333. A soma sempre fecha com o total.
- Partes ≤ 0 → `IllegalArgumentException`.
- Regra registrada como "Atualização (dez/2026)" no ADR-001: ADR aceito não se reescreve, ganha seção datada ou um ADR novo que o substitui.

**Saldo da conta** (`GET /v1/contas/{contaId}/saldo`, ADR-003)
- **Saldo não é armazenado:** é derivado das partidas. Uma fonte de verdade só, sem risco de saldo e partidas divergirem.
- Convenção: **saldo = débitos − créditos**; positivo = devedor. Ativo e despesa aumentam com débito; passivo, patrimônio e receita aumentam com crédito.
- Num lançamento, cada partida cai numa conta diferente. O **lançamento** fecha (débitos = créditos), mas **cada conta** não precisa fechar: é isso que dá saldo a ela. Exemplo: caixa D 5000 → saldo 5000; receita C 5000 → saldo −5000.
- Conta sem partidas → **200 com zeros**, e não 404: o serviço ainda não tem plano de contas (evolução futura).
- No domínio, o saldo é **calculado** (`getSaldoEmCentavos()`), não um campo. No response, é campo: o DTO é só uma fotografia para virar JSON.

**Agregação no banco**
```sql
SELECT
  CAST(COALESCE(SUM(CASE WHEN tipo = 'DEBITO'  THEN valor_em_centavos END), 0) AS BIGINT) AS "totalDebitos",
  CAST(COALESCE(SUM(CASE WHEN tipo = 'CREDITO' THEN valor_em_centavos END), 0) AS BIGINT) AS "totalCreditos"
FROM partidas WHERE conta_id = :contaId
```
- `SUM(CASE WHEN ...)`: dois totais numa leitura só.
- `COALESCE(..., 0)`: `SUM` de nenhuma linha é `NULL`, não zero.
- `CAST AS BIGINT`: no Postgres, `SUM` de `BIGINT` devolve `NUMERIC`. O cast vai **no resultado do SELECT**, nunca na coluna do WHERE (senão o índice não é usado; lição do lab 4).
- Aliases entre aspas para casar com a projeção (`interface TotaisPorConta { Long getTotalDebitos(); ... }`) numa native query.
- Somar no banco em vez de trazer todas as partidas para o Java: menos dados trafegando e o índice em `conta_id` trabalhando.

**Camadas do endpoint e o teste de cada uma**

| Camada | Classe | Teste |
|---|---|---|
| Domínio | `SaldoConta` | `SaldoContaTest` (positivo, zero, negativo) |
| Porta de saída + adapter | `SaldoContaRepository` / `SaldoContaPersistenceAdapter` | integração com Postgres (Testcontainers) |
| Caso de uso | `ConsultarSaldoService` | nenhum: só delega |
| HTTP | `ContaController` + `SaldoResponse` | `@WebMvcTest(ContaController.class)` + `@MockitoBean` |

- Record de response: **o nome do campo vira a chave do JSON**. `totalDebitoEmCentavos` (singular) quebra o `jsonPath("$.totalDebitosEmCentavos")`.
- Controller depende da **interface** do caso de uso, não do service.
- Id fora do formato UUID → 400 em ProblemDetail, de graça pelo `ResponseEntityExceptionHandler`. O `detail` ainda é técnico (melhorar na semana 5).

**Postman:** pasta "Saldo da conta" com 4 cenários e `pm.test` em cada um. `{{$guid}}` é variável dinâmica embutida: gera um UUID novo a cada envio, ótimo para "conta sem movimento". Ids fáceis (`1111...`, `2222...`) ajudam no teste manual.

### Armadilhas em que caí

- Rateio: condição `partes > 0` invertida e `partes += base` (somando na variável errada). Foi o que motivou o método dos 4 passos.
- Guardei o saldo como campo `final` no domínio. Saldo se **calcula** a partir dos totais.
- No teste de integração, criei os lançamentos no Act em vez do Arrange, esqueci de salvar e fiz um lançamento com uma partida só (o domínio recusa).
- No adapter, tentei montar o `SaldoConta` dentro da chamada da query. Primeiro pega os totais, depois monta o objeto.
- `SaldoResponse` com nomes no singular e sem o `saldoEmCentavos`.
- `ContaControllerTest` com `@WebMvcTest(LancamentoController.class)` (copiado) e `$.id` no lugar de `$.contaId`.
- Imports sobrando no controller, de copiar do `LancamentoController` (Ctrl+Alt+O resolve).
- Esperei "2" no saldo do caixa, esquecendo que o crédito do mesmo lançamento foi para **outra** conta.

### Perguntas

<details><summary>Por que o saldo não é uma coluna na tabela?</summary>

Porque seria uma segunda fonte de verdade. As partidas já dizem tudo; um saldo guardado pode divergir delas (bug, concorrência, estorno mal feito). Derivar das partidas garante consistência. Se um dia a soma ficar lenta, a evolução é um snapshot periódico, não trocar a fonte de verdade.
</details>

<details><summary>Por que COALESCE e CAST na query de saldo?</summary>

`SUM` de zero linhas devolve `NULL`, e o `COALESCE` troca por 0. No Postgres, `SUM` de `BIGINT` devolve `NUMERIC`, e o `CAST AS BIGINT` faz o resultado caber num `Long` do Java. O cast vai no resultado, não na coluna do WHERE, para não matar o índice.
</details>

<details><summary>Se o lançamento fecha, por que a conta tem saldo?</summary>

Porque o débito e o crédito caem em contas diferentes. Débitos = créditos vale para o lançamento inteiro; cada conta individual acumula só o seu lado.
</details>

<details><summary>Por que conta sem movimento devolve 200 com zeros e não 404?</summary>

Sem plano de contas, o serviço não sabe se uma conta "existe": só sabe se ela tem partidas. Uma conta sem partidas tem saldo zero, o que é uma resposta válida. O 404 fica para quando existir cadastro de contas.
</details>

<details><summary>Como distribuir o resto num rateio de centavos?</summary>

Divisão inteira para a base, `%` para o resto, e 1 centavo a mais para as primeiras partes até o resto acabar. A soma sempre fecha com o total, sem perder nem inventar centavo.
</details>

---

## 19. Testes na prática, parte 2: concorrência

**Praticado em:** 08/12/2026 · **No projeto:** ledger-service, `IdempotenciaConcorrenciaTest` · **Liga com:** Idempotency-Key (16), testes na prática (17)

### Resumo

**Passo 1: na mão.** Duas requisições com a **mesma** `Idempotency-Key`, ao mesmo tempo:

| Momento | Thread A | Thread B |
|---|---|---|
| t1 | SELECT → não encontra | SELECT → não encontra |
| t2 | INSERT lançamento + chave | INSERT lançamento + chave |
| t3 | **commit OK** | **erro de PK → rollback** (o lançamento dela também some) |
| t4 | devolve o lançamento | `CriarLancamentoComRetentativa` tenta de novo → SELECT **encontra** → replay → **mesmo id da A** |

- Grava **quem fizer commit primeiro**; a PK faz o banco **recusar** a outra (`DataIntegrityViolationException`).
- **Não é lost update.** Lost update = duas atualizações na mesma linha, uma sobrescreve a outra **em silêncio**. Aqui o banco **recusa e avisa**.
- Chave e lançamento na **mesma transação**: ou grava os dois, ou nenhum. Sem isso, sobraria lançamento duplicado.
- A retentativa é uma **classe separada** porque precisa de **outra transação** (proxy do `@Transactional`; a primeira já morreu no rollback).

**Passo 2: o teste em português**
- **Arrange:** **uma** chave compartilhada por todas as threads (com chaves diferentes não há conflito, e o teste não prova nada); várias threads prontas; **largada única**.
- **Assert:** nenhuma thread com erro; **todas com o mesmo id**; **só 1 registro no banco**, contando direto na tabela (o id igual não garante que não sobrou lixo).

**Passo 3: cada frase no código**

| Frase | Código |
|---|---|
| uma chave só | `new CriarLancamentoCommand("chave-" + UUID.randomUUID(), ...)` criado **uma vez**, fora do loop |
| várias threads | `Executors.newFixedThreadPool(10)` + `executor.submit(...)` no loop |
| largada única | `CountDownLatch(1)`: cada thread faz `largada.await()` e o teste dispara todas com `largada.countDown()` |
| nenhuma com erro | `future.get(10, SECONDS)`: se a thread lançou exceção, o `get` relança e o teste falha |
| mesmo id | `assertEquals(primeiroId, resultado.get(...).getId())` para cada future |
| só 1 no banco | `jdbcTemplate.queryForObject("SELECT COUNT(*) ...")` + `assertEquals(1, ...)` |

- **Por que contar as partidas do caixa funciona:** o `caixa` é um `UUID.randomUUID()` novo em cada teste, então só esse teste usa essa conta. 1 partida no caixa = 1 lançamento.
- **Por que `@RepeatedTest(10)`:** corrida é **não determinística**. Uma execução verde pode ter sido sorte, porque as threads podem não ter colidido. Repetir aumenta a chance de pegar o problema.
- **Por que timeout no `get`:** se algo travar (deadlock), o teste falha em 10 s em vez de ficar pendurado para sempre.

**Prática: teste novo escrito do zero** (PR #10, branch `test/concorrencia-corpo-diferente`)

Cenário: 10 threads, **mesma chave**, 5 com corpo de 5000 e 5 com corpo de 7000. Não dá para saber quem vence a corrida, mas a conta sempre fecha:

| Grupo | Threads | Resultado |
|---|---|---|
| a vencedora | 1 | cria o lançamento |
| mesmo corpo da vencedora | 4 | replay, mesmo id |
| corpo diferente | 5 | `ChaveIdempotenciaConflitoException` |
| **total** | **10** | **5 sucessos, 5 conflitos, 1 partida no caixa** |

```java
// Arrange: UMA chave, DOIS comandos
var chave = "chave-" + UUID.randomUUID();
var comando5000 = new CriarLancamentoCommand(chave, /* D caixa 5000 / C receita 5000 */);
var comando7000 = new CriarLancamentoCommand(chave, /* D caixa 7000 / C receita 7000 */);

// Act: metade com cada comando
for (int i = 0; i < requisicoes; i++) {
    var comandoDaVez = i < requisicoes / 2 ? comando5000 : comando7000;
    resultados.add(executor.submit(() -> { largada.await(); return criarLancamento.criar(comandoDaVez); }));
}
largada.countDown();

// Assert, parte 1: separar sucessos e conflitos
for (Future<Lancamento> resultado : resultados) {
    try {
        sucessos.add(resultado.get(10, TimeUnit.SECONDS));
    } catch (ExecutionException e) {
        assertInstanceOf(ChaveIdempotenciaConflitoException.class, e.getCause());
        conflitos++;
    }
}
// Assert, parte 2: conferir
assertEquals(5, sucessos.size());
assertEquals(5, conflitos);
UUID primeiroId = sucessos.get(0).getId();          // da lista de SUCESSOS, nunca resultados.get(0)
for (Lancamento sucesso : sucessos) assertEquals(primeiroId, sucesso.getId());
assertEquals(1, partidasDoCaixa);                    // COUNT(*) FROM partidas WHERE conta_id = caixa
```

- **Chave numa variável:** com `"chave-" + UUID.randomUUID()` dentro de cada comando, cada um ganha uma chave diferente, e não há conflito.
- **Ternário:** `condição ? seVerdade : seFalso`. `requisicoes / 2` diz "metade" melhor que um 5 solto.
- **Lambda só aceita variável que não muda:** o `i` muda a cada volta, então o comando é escolhido **antes** do `submit`, numa variável nova (`comandoDaVez`).
- **Pedido × resposta:** o `comandoDaVez` é o que **entrou** (e só existe no loop). No Assert, o que **saiu** está no `Future`.
- **`ExecutionException` é embalagem:** o `get` relança a exceção da thread embrulhada; o motivo real está em `getCause()`.
- **`assertInstanceOf`** (JUnit 5.8+): garante que a causa é o conflito esperado. Sem ele, qualquer erro (até um bug) contaria como conflito. Melhor que `assertTrue(x instanceof Y)`, porque a mensagem diz qual tipo chegou.
- **Mutações mortas:** assert com `2` → vermelho; `if` do hash comentado no service → vermelho (`expected: <5> but was: <10>`, porque todas viram replay). Sequência: verde → mutação (vermelho) → desfaz → verde.

**Teste genérico demais (visto em empresas):** `assertThrows(Exception.class, ...)`, `catch (Exception e) {}`, teste sem assert, testar o próprio mock, `assertNotNull` onde importava o valor, teste feito para bater meta de cobertura. Cobertura mede o que **rodou**, não o que foi **verificado**; a mutação revela o teste que não protege.

### Armadilhas em que caí

- Achei que gravava "a segunda". Grava a que fizer **commit primeiro**.
- Chamei de lost update. Não é: o banco recusa com erro, não sobrescreve em silêncio.
- Pensei em "chave A e chave B" no Arrange. Precisa ser **a mesma chave**, senão não há conflito.
- Pensei em conferir status HTTP, mas o teste chama o caso de uso direto; o equivalente é "nenhuma exceção".
- Copiei `resultados.get(0).get(...)` do teste anterior. A thread 0 usa o comando de 5000: se uma de 7000 vencer, ela cai em conflito e o teste falha sem haver bug. Seria um **teste intermitente (flaky)**. O primeiro id vem da lista de sucessos.
- Achei que seriam 10 lançamentos no banco, contradizendo a minha própria resposta de que só 1 thread cria. E esperei 2 partidas no caixa: o lançamento tem 2 partidas, mas só 1 é do caixa.
- Escrevi o ternário com a ordem trocada (`i : a ? b`).
- Pensei em usar o `comandoDaVez` no Assert. Ele é o pedido e só existe dentro do loop; a resposta está no `Future`.

### Perguntas

<details><summary>Por que o teste de concorrência precisa de uma largada única?</summary>

Sem ela, cada thread começa quando fica pronta, e a primeira pode terminar antes da segunda começar. Aí não há corrida e o teste passa sem provar nada. O `CountDownLatch(1)` segura todas no `await()` até o `countDown()` soltar todas juntas.
</details>

<details><summary>Qual a diferença entre o que aconteceu aqui e um lost update?</summary>

No lost update, duas atualizações na mesma linha se sobrescrevem em silêncio e um dado some sem erro. Aqui a PK faz o banco recusar a segunda gravação com erro explícito; a transação perdedora sofre rollback e a retentativa transforma o erro em replay.
</details>

<details><summary>Por que contar no banco, se todas as threads já devolveram o mesmo id?</summary>

Porque o id igual só prova o que as threads receberam. Um bug poderia gravar um segundo lançamento e mesmo assim devolver o id do primeiro. A contagem direta na tabela é a prova de que não sobrou duplicata.
</details>

<details><summary>Por que repetir o teste 10 vezes?</summary>

Concorrência é não determinística: numa execução as threads podem nem colidir. Repetir aumenta a chance de reproduzir a corrida e pegar o bug.
</details>

<details><summary>Num teste de concorrência em que não se sabe quem vence, como escrever asserts que não fiquem intermitentes?</summary>

Conferindo o que vale para qualquer vencedor: quantidades (5 sucessos, 5 conflitos, 1 registro no banco) e propriedades do grupo (todos os sucessos com o mesmo id). Nunca depender de uma thread fixa, como `resultados.get(0)`, porque o resultado dela muda conforme quem vence.
</details>

<details><summary>Por que usar assertInstanceOf no catch da ExecutionException?</summary>

Porque a ExecutionException só embrulha a exceção real da thread. Sem conferir o `getCause()`, qualquer erro, até um bug, seria contado como o conflito esperado, e o teste ficaria verde com o sistema quebrado.
</details>

---

## 20. Lab 5 guiado: poison message no Kafka ("o cliente pagou, mas o pedido não libera")

**Praticado em:** 09/12/2026 (quarta de folga, adiantando a quinta) · **Formato:** lab guiado, eu preenchendo o template com múltipla escolha · **Liga com:** Lab 4 (15), mensageria e idempotência, migrations/expand-contract (8)

### Resumo

**Cenário:** `pagamentos-service` (produtor) publica `PagamentoConfirmado` no tópico `pagamentos.confirmados` (6 partições, chave = `merchantId`). `notificacoes-service` (consumidor) envia push ao cliente e o **webhook que libera o pedido** na loja. Deploy da v2.4 (parcelado) às 14:05; desde 14:20, **só a partição 3** com lag subindo (8.540), pods saudáveis, CPU 8%, o mesmo erro a cada segundo: `Cannot deserialize value of type long from String "150.00"`.

**Template preenchido**

| Fase | Resposta |
|---|---|
| **Impacto** | Desde 14:20, ~170 pagamentos/min (partição 3, ~1/6 do total) sem push e sem webhook. Lag 8.540 e subindo. Lojistas dessa partição não liberam pedidos já pagos. Piorando. **Dinheiro envolvido** (cliente debitado sem produto → pagamento em dobro, chargeback): severidade alta. Os mesmos lojistas estão 100% afetados. |
| **O que mudou** | Deploy do **produtor** v2.4 às 14:05. Consumidor sem deploy há 12 dias. Atraso até 14:20 = tempo até o primeiro parcelado. **O atraso não inocenta o deploy; o lugar do sintoma não é o lugar da causa.** |
| **Mitigação** | 1) Desligar o parcelado (flag) **ou** rollback para v2.3: para de chegar mensagem quebrada. 2) **Guardar** a mensagem do offset 1204331 e mover o consumidor para o offset seguinte: destrava a fila. São **duas ações independentes**: o rollback não tira do tópico a mensagem que já está lá. Custo: parcelado fora do ar no piloto; 1 notificação atrasada até o reprocessamento manual. |
| **Hipótese** | Valor em texto → consumidor falha ao desserializar → **retentativa sem limite** da mesma mensagem (**poison message**) → ordem garantida na partição = nada atrás anda (**head-of-line blocking**) → só a partição 3 para. Pods saudáveis porque tentar de novo é barato. |
| **Evidência** | Mensagem do offset (grupo separado): `"tipo": "PARCELADO"`, `"valor": "150.00"`. Config: `FixedBackOff(1000L, UNLIMITED_ATTEMPTS)`, sem DLQ (explica o log a cada 1 s). Diff: `long valorEmCentavos` virou `BigDecimal` serializado como texto. |
| **Gatilho × causa raiz** | Gatilho: primeiro parcelado (14:20). Causa raiz: quebra de contrato do evento. Fator contribuinte: retentativa infinita sem DLQ, que transformou uma mensagem ruim numa partição inteira parada. |
| **Prevenção** | Resiliência: tentativas limitadas (3, backoff exponencial) + **DLQ** + alerta na DLQ. Teste: **teste de contrato** no CI. Detecção: **alerta de consumer lag por partição** (teria avisado ~14:25, não 15:10 pelo suporte). Design/deploy: **evolução compatível do contrato** (campo novo, expand/contract de eventos). |

**Regras que levo**
- **Lag subindo** = consumidor parado. Lag alto **descendo** = só atraso, recuperando.
- **Uma partição só** parada com pods saudáveis = mensagem específica, não capacidade.
- Mais pods **não ajudam**: cada partição é lida por **um** consumidor do grupo. Reiniciar volta ao **mesmo offset** e trava de novo.
- **Nunca** `--to-latest` no grupo em produção para "ver se some": pula **todas** as mensagens pendentes e transforma atraso em **perda silenciosa**. Pular só o offset ruim, depois de guardá-lo.
- Evidência segura: ler a mensagem com `kafka-console-consumer` num **grupo separado**.
- Evento é contrato público, como a API: **não muda tipo de campo**. Adiciona campo novo, mantém o antigo até todos os consumidores migrarem.
- DLQ sem alerta é lixeira silenciosa: precisa de alerta e de processo de reprocessamento.

**Propostas descartadas**
- Mais partições: a mensagem ruim trava a partição em que cair, seja de 6 ou de 24.
- Proibir mudanças no evento: o produto precisa evoluir; o certo é evoluir de forma compatível.
- Reiniciar pods a cada hora: volta ao mesmo offset e trava de novo.
- Desligar o log de erro: esconde o sintoma. O certo é parar a retentativa infinita (que gera o log).

### Armadilhas em que caí

- Primeiro impulso na mitigação: só o rollback (A). Ele não tira do tópico a mensagem que já está lá.
- Escrevi que o rollback "destrava" a partição: são ações independentes.
- Disse que o custo da mitigação era perda financeira: as mitigações **evitam** perda; o custo é funcionalidade fora do ar e notificação atrasada.
- Chamei de "gargalo": nada estava lento (CPU 8%). Foi **quebra de contrato**.
- Na hipótese, faltou a peça da **retentativa infinita**: um erro sozinho não trava; o que trava é tentar de novo para sempre.
- Expliquei o perigo do `--to-latest` como "não resolve". O perigo real é pular as 8.540 mensagens pendentes.
- Na evidência, listei ações em vez do que esperava **encontrar**.

### Perguntas

<details><summary>Por que o rollback do produtor não resolve um poison message sozinho?</summary>

Porque ele só impede que cheguem mensagens novas no formato quebrado. A mensagem que já está no tópico continua lá, e o consumidor continua travado nela. É preciso também guardá-la e pular aquele offset.
</details>

<details><summary>O que é head-of-line blocking no Kafka?</summary>

Como a ordem é garantida dentro da partição, o consumidor não processa a mensagem seguinte enquanto não conclui a atual. Uma mensagem que nunca é processada com sucesso trava todas as que estão atrás dela na mesma partição.
</details>

<details><summary>Por que subir mais pods do consumidor não ajuda?</summary>

Porque cada partição é atribuída a um único consumidor do grupo. Um pod a mais não pode ler a partição 3 em paralelo, nem passar na frente da mensagem travada.
</details>

<details><summary>Por que nunca resetar o grupo para o final do tópico durante o incidente?</summary>

Porque pula todas as mensagens pendentes, não só a quebrada. O erro some, mas milhares de pagamentos ficam sem webhook para sempre, sem ninguém saber quais: atraso vira perda silenciosa.
</details>

<details><summary>Como evoluir um evento sem quebrar consumidores?</summary>

Adicionando campos novos (opcionais) em vez de mudar o tipo ou remover os existentes, mantendo o antigo até todos os consumidores migrarem (expand/contract), e validando com teste de contrato ou schema registry no CI.
</details>

<details><summary>Qual alerta teria pegado esse incidente mais cedo?</summary>

Consumer lag por partição subindo por mais de alguns minutos. Teria disparado por volta de 14:25, em vez de o time descobrir às 15:10 pelo suporte.
</details>

---

## 21. Extrato com paginação por cursor (ledger, semana 4)

**Praticado em:** 11/12 (teoria, à noite) e 12/12/2026 (código) · **No projeto:** ledger-service, branch `feat/extrato`, PR #11 · **Liga com:** índices (Lab 4), saldo (18), testes de concorrência (19), migrations (8)

### Resumo

**Por que não `OFFSET`** (resolvido na mão)
- `LIMIT 3 OFFSET 3` pula **posições**. Página 1 = L10, L9, L8. Entra o L11 no topo → todos descem uma posição → página 2 = **L8**, L7, L6. O L8 aparece duas vezes (num extrato, parece cobrança em dobro). Se um item sair, outro **some**.
- Página funda: `OFFSET 15000` lê e descarta 15 mil linhas para devolver 3.

**Offset × cursor: depende do caso**

| Offset (`Pageable`) serve quando | Cursor serve quando |
|---|---|
| tabela pequena/média, dados mudam pouco | dados entram o tempo todo (extrato, feed, logs) |
| precisa pular para a página 7 ou mostrar total | volume grande, "carregar mais"/rolagem infinita |
| tela administrativa, back-office | API pública (Slack, GitHub, Shopify) |

Custos do cursor: não pula página, sem total, exige ordenação estável e índice.

**O cursor = `criado_em` + `id` do último item visto**
- `criado_em` dá a **ordem**; `id` **desempata** horários iguais.
- Só o id não serve: UUID é aleatório, sem ordem de tempo. Só a data também não: dois itens no mesmo instante fazem a página pular ou repetir.
- É o marcador de livro: fica na **última página lida**, não na próxima.

**Condição "depois do cursor"** (ordem decrescente → "depois" = **menor**)
> entra se `criado_em` < cursor **OU** (`criado_em` = cursor **E** `id` < id do cursor)

No Postgres: `(criado_em, id) < (:cursorCriadoEm, :cursorId)`, a comparação de linha, que usa o índice composto direto.

```sql
-- Página 1
SELECT * FROM partidas WHERE conta_id = :contaId
ORDER BY criado_em DESC, id DESC LIMIT :limite;
-- Páginas seguintes
SELECT * FROM partidas WHERE conta_id = :contaId
  AND (criado_em, id) < (:cursorCriadoEm, :cursorId)
ORDER BY criado_em DESC, id DESC LIMIT :limite;
```

**Regra: índice, cursor e `ORDER BY` com as mesmas colunas, na mesma sequência.**

| Lugar | Colunas |
|---|---|
| Índice | `conta_id, criado_em DESC, id DESC` |
| Cursor | `(criado_em, id) < (...)` |
| `ORDER BY` | `criado_em DESC, id DESC` |

Ordem das colunas no índice: primeiro o **filtro** (`conta_id`), depois a **ordem** (`criado_em`), depois o **desempate** (`id`). Lista telefônica: cidade, depois sobrenome.

**Desnormalização segura**
- `criado_em` está em `lancamentos`, `conta_id` em `partidas`, e um índice não junta duas tabelas. Solução: **copiar** `criado_em` para `partidas`.
- Desnormalizar costuma ser cheiro ruim (o original muda, a cópia diverge). Aqui é seguro porque **lançamento é imutável** (estorno = lançamento novo). Cópia gravada na mesma transação nunca diverge.

**Migration V3 com backfill** (a ordem importa)
```sql
ALTER TABLE partidas ADD COLUMN criado_em TIMESTAMPTZ;                                         -- 1. aceita nulo
UPDATE partidas p SET criado_em = l.criado_em FROM lancamentos l WHERE p.lancamento_id = l.id; -- 2. backfill
ALTER TABLE partidas ALTER COLUMN criado_em SET NOT NULL;                                      -- 3a. obrigatória
CREATE INDEX idx_partidas_conta_extrato ON partidas (conta_id, criado_em DESC, id DESC);       -- 3b. índice
```
- `ADD COLUMN ... NOT NULL` sem default em tabela com linhas **falha**.
- `UPDATE ... FROM` atualiza lendo de outra tabela; o `WHERE` liga cada partida ao **seu** lançamento pela FK `lancamento_id`.
- Depois da migration, a **entidade** precisa conhecer a coluna (`PartidaEntity.criadoEm`, preenchido com `lancamento.getCriadoEm()` no adapter). Sem isso: `null value in column "criado_em" violates not-null constraint` em todo INSERT (24 testes vermelhos, todos pela mesma causa).
- Prova no Postman: a partida de 05/12, criada antes da V3, apareceu no extrato na posição certa graças ao backfill.

**Truque do +1 (saber se tem próxima página)**
- "Recebi 3 de 3" é ambíguo. Pede **tamanho + 1**: a extra é a **espiã**, só serve para saber se há continuação.
- Veio mais que o tamanho → descarta a última; o cursor sai da **última que sobrou**. Senão → cursor `null`.
- Erro clássico: cursor na espiã → ela some do extrato.
- `temMais = partidas.size() > tamanho` (`3 > 3` é `false`; `>` é estritamente maior).
- Cursor dentro do `if (temMais)`: com lista vazia, `get(size() - 1)` vira `get(-1)`.

**Token opaco**
- Cursor na URL como `Base64 URL-safe(criadoEm|id)`, sem padding.
- **Não é segurança** (Base64 não é criptografia). É **contrato**: o formato interno não vira API pública, pode mudar sem quebrar clientes, e ninguém monta cursor à mão.
- URL-safe troca `+` e `/` por `-` e `_`: um `+` cru na query string vira **espaço**.
- Fica no **adapter web** (`CursorExtratoCodec`): é detalhe do transporte HTTP, como `toCommand`/`from`. O caso de uso só vê `CursorExtrato`.
- `split("\\|")`: o `split` recebe regex, e na regex `|` é "ou".
- Token inválido pode quebrar em vários pontos (Base64, data, UUID, falta de `|`): `catch` das três exceções → `CursorInvalidoException` → 400.

**Camadas e testes**

| Camada | Classe | Teste |
|---|---|---|
| Domínio | `ItemExtrato`, `CursorExtrato`, `PaginaExtrato` | (sem regra) |
| Saída | `ExtratoContaRepository` / `ExtratoContaPersistenceAdapter` | integração: 3 páginas (7 partidas) + conta vazia |
| Caso de uso | `ConsultarExtratoService` | nenhum: só delega |
| Web | `CursorExtratoCodec` | unitário: ida e volta + 2 inválidos |
| Web | `ContaController` + `ExtratoResponse` | `@WebMvcTest`: 1ª página com token, 400 tamanho, 400 cursor |

- Teste de paginação **sem depender da ordem exata** (empate de horário + UUID aleatório = intermitente): conferir quantidades, cursores e **`Set` de ids igual ao gabarito** (pega repetido, faltando e intruso).
- **Mutação que sobreviveu revelou lacuna:** sem o `+1` só na consulta com cursor, o teste de 2 páginas continuava verde (a página 2 era a última). Com **3 páginas**, a do meio precisa de cursor e o teste pega.
- `@Min/@Max` no `@RequestParam` validam sozinhos no Spring 6.1+ (sem `@Validated`), mas o `detail` sai genérico ("Validation failure"): fica para a semana 5.
- Arrange só com o que o teste precisa: nos testes de 400, sem `when` (o caso de uso nem é chamado); `verify(..., never())` prova isso.

### Armadilhas em que caí

- Achei que o `OFFSET` repetia "por causa do índice". É porque as **posições** mudam.
- Esqueci na manhã seguinte quais eram as duas partes do cursor. Revisão no começo da aula pegou.
- Disse "ordem crescente" no ADR: o extrato é decrescente. Esqueci, no ADR, o problema (repetição/lentidão) no Contexto.
- Achei que só o id bastava no cursor.
- Migration: achei que `ADD COLUMN NOT NULL` funcionaria com linhas existentes; liguei `l.id = p.id` (ids diferentes, nada casa, e o `SET NOT NULL` falharia); depois `p.conta_id`; escrevi `SET p.lancamento_id` no lugar de `SET NOT NULL`; confundi "decrescente" com a ordem das colunas do índice.
- `ORDER BY id DESC` sozinho: ordenaria por UUID, embaralhando o extrato.
- "Mais novo/antigo" invertido na condição do cursor; esperei a partida "mais nova" na última página.
- Truque do +1: pedi 20 em vez de 21; confundi o cursor com a próxima página.
- Ternários com a ordem errada (`temMais + 1 ...`); cursor fora do `if` (conta vazia → `get(-1)`); `proximoCursos`/`items`; adapter `public`; nome de interface com erro de digitação.
- `from` do `ExtratoResponse` devolvendo `new PaginaExtrato(...)` e sem o segundo campo.
- **Controller:** codifiquei o cursor que **chegou** em vez do da **página** → página 1 sem "carregar mais" e loop infinito na página 2. Compila e devolve 200; só o teste do `proximoCursor` pega.
- `$.items` no lugar de `$.itens` no `jsonPath`.
- Copiei `verify`/`porteiro` de outro teste para um teste sem mock.
- Previ que a mutação na `DateTimeParseException` quebraria o 2º teste; quebrou o 3º (o 2º falha antes, no Base64).
- Achei que token opaco servia para esconder dado sensível.
- Achei que o Base64 era do caso de uso ("regra de negócio"): é do transporte HTTP.
- Postman: cenário de erro com dois parâmetros (não isola o motivo); alterei a request do tamanho em vez de criar a do cursor.

### Perguntas

<details><summary>Por que o OFFSET repete ou pula itens quando entram lançamentos novos?</summary>

Porque ele pula um número fixo de posições, e as posições mudam: um item novo no topo empurra todos uma posição para baixo, e o último item da página anterior reaparece na seguinte. Se um item sai, todos sobem e um some.
</details>

<details><summary>Quais campos formam o cursor do extrato e qual o papel de cada um?</summary>

`criado_em` dá a ordem; `id` desempata quando dois itens têm o mesmo horário. UUID sozinho não tem ordem de tempo; a data sozinha pode empatar.
</details>

<details><summary>Por que a ordem das colunas no índice é (conta_id, criado_em, id)?</summary>

Primeiro a coluna do filtro (só as partidas da conta), depois a da ordenação, depois o desempate. Com a data primeiro, as partidas de todas as contas ficariam misturadas e o índice não ajudaria a achar as de uma conta.
</details>

<details><summary>Quando desnormalizar é seguro?</summary>

Quando o dado copiado não muda depois de gravado, como o `criado_em` de um lançamento imutável, gravado na mesma transação. O risco da desnormalização é a divergência quando o original muda.
</details>

<details><summary>Como adicionar uma coluna obrigatória numa tabela que já tem dados?</summary>

Em três passos: adicionar aceitando nulo, preencher as linhas existentes (backfill) e só então tornar NOT NULL. Adicionar já como NOT NULL sem default falha.
</details>

<details><summary>Como a API sabe se existe próxima página sem contar o total?</summary>

Pedindo tamanho + 1 ao banco. Se vier o item extra, há próxima página: ele é descartado e o cursor sai do último item que fica. Se não vier, o cursor é nulo.
</details>

<details><summary>Para que serve o token opaco, se Base64 não esconde nada?</summary>

Para que o formato interno do cursor não vire parte do contrato público: dá para mudar os campos sem quebrar clientes, e o cliente não é convidado a montar cursores à mão. De quebra, o Base64 URL-safe evita problemas com `+` e `:` na URL.
</details>

<details><summary>Como testar paginação sem um teste intermitente?</summary>

Conferindo o que vale para qualquer desempate: quantidade por página, cursor presente ou nulo e o conjunto de ids de todas as páginas igual ao gabarito. Nunca a posição exata de itens que podem empatar no horário.
</details>

---

## 22. SQL, tema 1: JOINs e anti-join

**Praticado em:** 15/12/2026 · **Formato:** mini-série de SQL (1 de 4), com tabelas do ledger · **Liga com:** migration V3 e extrato (21)

### Resumo

**Feito na mão** (fazendo o papel do banco)

`lancamentos`: L1, L2, L3 · `idempotency_keys`: K1 → L1, K2 → L2 · o **L3 não tem chave** (vai acontecer de verdade quando o job de limpeza de 24h apagar as chaves antigas).

Para cada lançamento, procurar na tabela de chaves a linha cujo `lancamento_id` é igual ao `id` dele: L1 → K1, L2 → K2, L3 → nenhuma.

| `JOIN` (inner) | `LEFT JOIN` |
|---|---|
| L1, K1 | L1, K1 |
| L2, K2 | L2, K2 |
| *(L3 some, sem aviso)* | L3, **NULL** |

- **`JOIN`**: só as linhas com par dos dois lados.
- **`LEFT JOIN`**: todas da tabela da esquerda (a do `FROM`); sem par, as colunas da direita vêm `NULL`.
- **Bug clássico:** usar `INNER` quando se queria "todos". O relatório parece certo e está incompleto (ex.: lançamentos antigos sumindo depois que o job apaga as chaves).

**`ON` × `WHERE`**
- `ON` diz **como casar** as tabelas. Padrão: **FK da filha = id do pai** (`k.lancamento_id = l.id`, `p.conta_id = c.id`).
- `WHERE` filtra o **resultado** do JOIN, depois de casado.

**`NULL` em SQL**
- `NULL` = "não sei o valor". `= NULL` nunca é verdadeiro (nem `NULL = NULL`). Usa-se **`IS NULL`** / **`IS NOT NULL`**.

**Anti-join: "quem não tem"**
```sql
SELECT l.id
FROM lancamentos l
LEFT JOIN idempotency_keys k ON k.lancamento_id = l.id
WHERE k.chave IS NULL;          -- só o L3
```

| Pergunta | Esquerda (`FROM`) | Direita (`LEFT JOIN`) | `ON` | `IS NULL` |
|---|---|---|---|---|
| lançamentos sem chave | `lancamentos l` | `idempotency_keys k` | `k.lancamento_id = l.id` | `k.chave` |
| contas sem partida | `contas c` | `partidas p` | `p.conta_id = c.id` | `p.id` |
| clientes sem pedido | `clientes c` | `pedidos p` | `p.cliente_id = c.id` | `p.id` |

- A esquerda é **de quem é a pergunta** ("quais contas...").
- A coluna do `IS NULL` é **da tabela da direita** e nunca é nula quando o par existe (normalmente o `id`).

**Apelidos:** `c.id` = coluna `id` da tabela com apelido `c`. Primeiro o apelido, depois o nome exato da coluna.

### Armadilhas em que caí

- Respondi o **nome da coluna** (`l.id`) em vez do **valor** (K1) ao montar o resultado na mão.
- Chamei o L3 de "órfão": órfão é filho sem pai (a FK impede); aqui é pai sem filho, "sem correspondência".
- Pus o filtro no `ON` (`ON l.id = NULL`): o `ON` é a regra de casamento; o filtro vai no `WHERE`.
- Usei `= NULL` em vez de `IS NULL`.
- Na das contas: `FROM lancamentos` (a pergunta era sobre contas); `p.id = c.id` (id da partida × id da conta, nunca bate: mesmo erro do `l.id = p.id` da V3); coluna inexistente `partida_id`; `SELECT c` sem colunas.
- Na dos clientes: entendi a regra do `ON`, mas escrevi colunas que não existem (`pedido.c_id`, `c.pedido_id`). E pus o `IS NULL` numa coluna da tabela da esquerda.

### Perguntas

<details><summary>Qual a diferença entre JOIN e LEFT JOIN?</summary>

O JOIN (inner) devolve só as linhas que têm par nas duas tabelas. O LEFT JOIN devolve todas as linhas da tabela da esquerda; as que não têm par vêm com NULL nas colunas da direita.
</details>

<details><summary>Por que `WHERE coluna = NULL` não funciona?</summary>

Porque NULL significa "valor desconhecido", e comparar algo desconhecido com qualquer coisa dá desconhecido, nunca verdadeiro. Para testar ausência de valor usa-se IS NULL.
</details>

<details><summary>Como listar "quem não tem" (clientes sem pedido, contas sem partida)?</summary>

Anti-join: LEFT JOIN da tabela da pergunta (esquerda) com a tabela do par (direita), casando FK da filha = id do pai, e WHERE com uma coluna da direita IS NULL.
</details>

<details><summary>Para que serve o ON e para que serve o WHERE num JOIN?</summary>

O ON define como as linhas das duas tabelas se casam (normalmente FK = id). O WHERE filtra o resultado depois do casamento.
</details>

<details><summary>Qual o risco de usar INNER JOIN num relatório de "todos os lançamentos"?</summary>

Os lançamentos sem par na outra tabela somem do resultado sem erro nenhum. O relatório parece correto e está incompleto.
</details>

---

## 23. Lab 6 (sem múltipla escolha): vazamento de memória por cache sem limite

**Praticado em:** 17/12/2026 · **Formato:** primeiro lab sem alternativas, eu escrevendo cada fase · **Liga com:** Labs 4 e 5 (15, 20), resiliência e timeouts (9, 10)

### Resumo

**Cenário:** `cadastro-service` (Spring Boot 3, Java 21, 4 pods no Kubernetes, limite de 1 GiB, `-Xmx768m`). O checkout chama `GET /clientes/{id}` antes de cobrar. Terça 10:00: deploy da v5.2 ("cache local de perfis de cliente"). Quarta 14:30: alerta com 3% de 502 no checkout e p99 de 4 s (normal: 120 ms). Tráfego normal; CPU do banco **caiu** de 45% para 20%; 9 restarts por pod desde ontem; memória em **serrote** (300 MB → ~1 GiB em ~3 h, cai, recomeça); GC dispara antes de cada queda.

**Template preenchido**

| Fase | Resposta |
|---|---|
| **Impacto** | Desde terça à tarde (logo após o deploy), picos de 502 no checkout a cada queda de pod: hoje ~3% (painel de erros do checkout), p99 de 4 s. Recorrente: cada pod cai a cada ~3 h e não se recupera sozinho. Compras falhando = receita perdida. Severidade alta. |
| **O que mudou** | Deploy da v5.2 (cache local) terça 10:00; primeiros restarts por volta de 13:00 (o tempo de a memória encher: o atraso é evidência, não álibi). A CPU do banco caiu porque o cache está funcionando. |
| **Mitigação** | Rollback para a v5.1 (seguro: sem migration, o cache é só em memória). Custo: banco volta a 45% (suportava) e a otimização sai do ar. Descartados: aumentar a memória (o `-Xmx768m` limita o heap; e, mesmo aumentando, só adia a queda com pausas de GC maiores) e restarts programados (paliativo, só se o rollback não fosse possível). |
| **Hipótese** | Cache sem limite e sem expiração → cada cliente novo vira uma entrada → a memória sobe → o GC roda sem parar e não libera nada (o cache mantém referência a todos os perfis) → as pausas seguram as requisições (p99 de 4 s) → a memória estoura, o pod reinicia, 502 → volta com o cache vazio e o ciclo recomeça. Banco com menos chamadas = CPU menor. |
| **Evidência** | Kubernetes: `OOMKilled` / exit code 137 (ou `OutOfMemoryError: Java heap space` no log) → morreu por memória. Heap dump no Eclipse MAT: um `ConcurrentHashMap` do cache com ~80% do heap → a memória é do cache. Diff: `Map` sem tamanho máximo nem expiração → por que só cresce. |
| **Gatilho × causa raiz** | Gatilho: o tráfego normal de um dia comum (milhares de clientes diferentes). Causa raiz: cache local sem limite de tamanho nem expiração. Fatores contribuintes: checkout sem timeout curto nem nova tentativa em outro pod; nenhum alerta de restarts/memória (27 h até a detecção). |
| **Prevenção** | Código: cache com limite e expiração (Caffeine com `maximumSize` + `expireAfterWrite`, configuráveis). Teste: teste de carga **longo** (soak) com **muitos IDs diferentes**. Detecção: alerta de restarts/`OOMKilled` e de heap pós-GC alto e sustentado. Resiliência: timeout curto + nova tentativa em outro pod (GET é idempotente) + circuit breaker no checkout. |

**Regras que levo**
- **A hora do alerta não é a hora do início.** Conta para trás pelos sinais (9 restarts × ~3 h ≈ 27 h).
- **Serrote na memória** = algo cresce sem parar e só é zerado no restart: vazamento.
- **Número que melhorou depois do deploy é pista:** mostra o que o deploy fez (a CPU do banco caiu porque o cache funcionava).
- **O GC só libera o que ninguém referencia.** Um `Map` que guarda tudo para sempre segura tudo: vazamento por cache sem limite.
- **Cada evidência prova um elo:** o Kubernetes diz *o quê* (memória), o heap dump diz *quem* (o cache), o diff diz *por quê* (sem limite).
- Aumentar o limite do pod sem mexer no `-Xmx` não muda o heap.
- Teste de carga curto, com poucos IDs, **não pega** vazamento de cache: o cache até melhora o resultado. Precisa de duração longa e dados variados.
- "Rollback da transação" não é resiliência aqui: a falha acontece **antes** de cobrar, então não há o que desfazer. Resiliência é o checkout sobreviver à falha do serviço que ele chama.

### Armadilhas em que caí

- Pus a hora do alerta (14:30) como se fosse a do deploy, e chamei a tendência de "piorando" (é recorrente).
- Tratei a queda da CPU do banco como problema; era pista.
- Avaliei as mitigações sem o custo e sem o porquê; chamei os restarts programados de inúteis (são um paliativo válido quando o rollback não é possível).
- Na hipótese, listei os sinais sem as setas de causa. Lacunas trocadas: "desce" no lugar de "sobe", "ciclo" no lugar de "entrada".
- Na evidência, esperei que o Kubernetes dissesse "cache": ele só diz `OOMKilled`.
- Gatilho escrito como sintoma ("problema de memória"); causa raiz escrita como correção; fator contribuinte repetindo a causa raiz.
- Prevenção: "aumentar" o cache em vez de limitar; teste de carga sem dizer que precisa ser longo e com IDs variados; alerta vago; "rollback da transação" como resiliência.

### Perguntas

<details><summary>Por que o garbage collector não consegue liberar a memória de um cache sem limite?</summary>

Porque ele só libera objetos sem referência. O cache é um Map que guarda referência a cada perfil para sempre; para o GC, todos estão em uso. Ele trabalha cada vez mais e não libera nada, até a memória estourar.
</details>

<details><summary>O que um gráfico de memória em serrote indica?</summary>

Algo que cresce continuamente e só é zerado quando o processo reinicia: um vazamento de memória. Cada "dente" é um ciclo de encher, estourar e reiniciar.
</details>

<details><summary>Por que aumentar a memória do pod não resolve um vazamento?</summary>

Porque só adia a queda (e, com heap maior, as pausas de GC ficam maiores). Além disso, se o -Xmx não for alterado, o heap da JVM continua com o mesmo tamanho e a memória extra do pod nem é usada.
</details>

<details><summary>Que teste pegaria esse vazamento antes de produção?</summary>

Um teste de carga longo (soak/endurance), de horas, com muitos IDs diferentes, observando a memória após o GC. Um teste curto com poucos IDs passaria, e o cache até melhoraria o resultado.
</details>

<details><summary>O que o checkout deveria fazer quando o cadastro-service falha ou demora?</summary>

Usar timeout curto e tentar de novo em outro pod (o GET é idempotente), com circuit breaker para não insistir num serviço doente. Como um pod cai por vez, a nova tentativa evitaria a maior parte dos 502.
</details>

---

## 24. Estorno de lançamento (ledger, semana 5)

**Praticado em:** 19/12/2026 (manhã, noite e madrugada, com uma queda de energia no meio) · **No projeto:** ledger-service, branch `feat/estorno`, PR #12 · **Liga com:** partidas dobradas (1), saldo (18), extrato e migrations (21), JOINs e FK (22)

### Resumo

**Estorno = lançamento novo com as partidas invertidas.** Mesma conta, mesmo valor, **tipo invertido**. O original nunca é alterado nem apagado.

| | Original (L1) | Estorno (L2) |
|---|---|---|
| caixa | DÉBITO 5000 | **CRÉDITO** 5000 |
| receita | CRÉDITO 5000 | **DÉBITO** 5000 |

- Saldo do caixa: 5000 − 5000 = **0**. O extrato mostra as **2 linhas** (auditoria).
- **Saldo e extrato não mudam uma linha:** o estorno é um lançamento com partidas como qualquer outro.
- Tabela de estornos separada seria pior: o saldo soma só as partidas e **não enxergaria** o estorno.

**A ligação: coluna `estorno_de` no próprio lançamento (V4)**
```sql
ALTER TABLE lancamentos ADD COLUMN estorno_de UUID NULL UNIQUE REFERENCES lancamentos (id);
```
- **FK autorreferente:** um lançamento apontando para outro. A FK fica no **filho** (o estorno) e aponta para o **pai** (o original).
- Lançamento normal: `estorno_de` nulo **para sempre** (inclusive o original depois de estornado: ele é imutável). Quem guarda a ligação é o estorno, que já nasce com `estorno_de = L1`.
- `UNIQUE`: só uma linha pode apontar para o L1 (o Postgres aceita vários `NULL` numa coluna `UNIQUE`). De brinde, cria um índice.
- Ordem na sintaxe: **nome → tipo → nulo → único → referência**.
- **Coluna nova que aceita nulo não quebra o código antigo** (o `INSERT` sem a coluna grava `NULL`): migration compatível, rollback da aplicação seguro (o "expand" do expand/contract). Na V3, a coluna era `NOT NULL`, e por isso quebrou 24 testes.

**As duas regras e onde cada uma mora**

| Regra | Pergunta | Quem verifica | Como |
|---|---|---|---|
| estorno não pode ser estornado | "o alvo **é** um estorno?" | **domínio** (`estornar()`) | `isEstorno()` = o próprio `estornoDe` não é nulo |
| só um estorno por lançamento | "o alvo **já tem** um estorno?" | **caso de uso** + **`UNIQUE`** | `existeEstornoDe(id)`: outra linha aponta para ele |

- Violação → **422**. Duas camadas na regra do duplicado: o caso de uso dá a mensagem clara; o `UNIQUE` segura duas requisições simultâneas.
- **Idempotency-Key × regra de negócio:** a chave protege contra **reenvio** da mesma requisição; a regra protege contra requisições **diferentes** (dois atendentes clicando). Uma não substitui a outra.
- Estorno duplicado sem a regra: saldo do caixa vai para **−5000**.

**SQL e Spring Data para "existe?"**
- `SELECT EXISTS (SELECT 1 FROM lancamentos WHERE estorno_de = :id)`: para na primeira linha, não traz dado.
- Spring Data: verbo + `By` + campo. `find` → entidades; `count` → quantidade; **`exists` → `boolean`** (`existsByEstornoDe`).
- No fake: `lancamentos.values().stream().anyMatch(l -> lancamentoId.equals(l.getEstornoDe()))`. O `equals` chamado no lado que nunca é nulo evita `NullPointerException`.

**Código**
```java
// Partida
public Partida inverter() {
    return tipoPartida == TipoPartida.DEBITO
            ? Partida.credito(contaId, valorEmCentavos)   // id novo pela fábrica
            : Partida.debito(contaId, valorEmCentavos);
}
// Lancamento
public Lancamento estornar() {
    if (isEstorno()) throw new EstornoNaoPermitidoException("Um estorno não pode ser estornado: " + id);
    List<Partida> invertidas = partidas.stream().map(Partida::inverter).toList();
    return new Lancamento(UUID.randomUUID(), Instant.now().truncatedTo(ChronoUnit.MICROS), invertidas, this.id);
}
// EstornarLancamentoService (@Transactional)
Lancamento original = repo.buscarPorId(id).orElseThrow(() -> new LancamentoNaoEncontradoException(id)); // 404
if (repo.existeEstornoDe(original.getId())) throw new EstornoNaoPermitidoException(...);           // 422
Lancamento estorno = original.estornar();                                                           // 422 se for estorno
repo.salvar(estorno);
return estorno;
```
- `reconstruir` precisa receber o `estornoDe` lido do banco: com `null` fixo, um estorno relido pareceria normal e poderia ser estornado.
- Endpoint: `POST /v1/lancamentos/{lancamentoId}/estorno`, sem corpo, com `Idempotency-Key`, 201.
- **`Location`:** `fromCurrentContextPath().path("/v1/lancamentos/{id}").buildAndExpand(estorno.getId())`. O `fromCurrentRequest()` (copiado do `POST` de criar) daria `/v1/lancamentos/L1/estorno/...`: ele parte da URL **atual**, e o estorno não mora embaixo de `/estorno`.
- Resposta inclui `estornoDe` (descoberto no Postman: sem ele, o cliente não sabia o que foi estornado).

**Testes**
- Domínio: `inverter()` (tipo, conta, valor, id novo) e `estornar()` (aponta para o original, é estorno, id novo, partidas invertidas; estorno de estorno lança). Mutações: `* 2` no valor e `if` comentado.
- Persistência: salvar original **antes** do estorno (FK); `existeEstornoDe` com Assert → Act → Assert (o `false` antes prova que foi o estorno que mudou a resposta).
- Caso de uso (com fake): sucesso, 404 e duplicado. Mutação: `existeEstornoDe` → `isEstorno()` derruba o teste do duplicado.
- Controller: 201 (requisição com o id do **original**, resposta com o id do **estorno**), 404, 422 e 400 + `verify(estornar, never())`.
- Postman: saldo da conta `3333...` de +7000 para **0**; scripts que gravam variável só em quem **cria** (e só com `if (code === 201)`).

**Técnica da frase (nasceu hoje, está no Guia rápido no topo):** "**o estorno** aponta para **o id do original**" → sujeito vira o atual, complemento vira o esperado.

### Armadilhas em que caí

- Quis guardar o estorno numa tabela separada (o saldo não enxergaria).
- Na tabela do estorno, repeti o L1 em vez de inverter (saldo 10000); depois, falei em "valores invertidos" (invertem os **tipos**).
- Achei que dois estornos zeravam o saldo (vão para −5000) e que a Idempotency-Key bastava.
- Confundi "é estorno" com "já tem estorno" — no ADR e no service (`isEstorno()` no lugar de `existeEstornoDe`).
- `UNNIQUE` e a ordem da coluna na migration; previ que a V4 quebraria os testes como a V3.
- `reconstruir` com `null` fixo; `return new Lancamento(id, criadoEm, partidas, estornoDe)` (cópia do original); resultado do `estornar()` descartado; mensagem com `+ original` (`toString`).
- Testes: assert no objeto errado (`original` em vez de `invertida`/`estorno`), no campo errado (`getId` × `getEstornoDe`), `.getId()` num `UUID`, `size()` esquecido, sujeitos trocados.
- **Linha copiada sem reler** (o tropeço do dia): `Location` do `POST`, `thenThrow` e `containsString("chave-teste")` do teste da idempotência, `verify(criarLancamento...)`, `CORPO_VALIDO` num endpoint sem corpo, script do Postman que apagou o `estornoId`.

### Perguntas

<details><summary>Como desfazer um lançamento num ledger imutável?</summary>

Criando um estorno: um lançamento novo com as mesmas contas e valores e os tipos invertidos. Ele anula o efeito no saldo, mantém o original para auditoria e não exige mudar nenhuma consulta.
</details>

<details><summary>Qual a diferença entre "é um estorno" e "já tem um estorno"?</summary>

"É estorno" olha o próprio lançamento (o estorno_de dele não é nulo) e fica no domínio. "Já tem estorno" depende de outra linha apontar para ele, então exige consultar o banco (caso de uso) e é garantida pelo UNIQUE.
</details>

<details><summary>Por que a Idempotency-Key não impede o estorno duplicado?</summary>

Porque ela só reconhece a mesma requisição reenviada com a mesma chave. Duas requisições diferentes, com chaves diferentes, passariam. Quem impede é a regra de negócio "um estorno por lançamento", no caso de uso e no UNIQUE.
</details>

<details><summary>Por que a migration V4 não quebrou os testes, e a V3 sim?</summary>

A coluna da V4 aceita nulo: o INSERT do código antigo, sem a coluna, grava NULL e passa. A da V3 era NOT NULL, então o banco recusava o NULL. Coluna nova que aceita nulo é compatível com a versão anterior da aplicação.
</details>

<details><summary>Por que o Location do estorno não pode usar fromCurrentRequest()?</summary>

Porque ele parte da URL atual (/v1/lancamentos/L1/estorno) e acrescenta o caminho; o recurso criado mora em /v1/lancamentos/{idDoEstorno}. É preciso partir da raiz (fromCurrentContextPath) e expandir o id do estorno.
</details>

---

## 25. SQL, tema 2: escrita e DDL, rodando no banco do ledger

**Praticado em:** 22/12/2026 · **Formato:** mini-série de SQL (2 de 4), pela primeira vez executando no `psql` do ledger · **Liga com:** JOINs (22), migrations V3/V4 (21, 24), job de limpeza (semana 5)

### Resumo

**Conectar no banco do ledger**
- O Postgres do ledger sobe pelo `compose.yaml` da raiz: contêiner `ledger-postgres`, usuário e banco `ledger`, porta 5439. Se não aparecer no `docker ps`: `docker compose up -d` na pasta do projeto.
- `docker exec -it ledger-postgres psql -U ledger -d ledger` → prompt `ledger=#`. Sair: `\q`.
- O volume (`ledger-data`) guarda os dados mesmo com o contêiner parado.
- Prompt **`ledger=*#`** (com asterisco) = transação aberta, ainda sem `COMMIT` nem `ROLLBACK`.

**A rede de segurança: `BEGIN` / `ROLLBACK`**
```sql
BEGIN;
DELETE FROM idempotency_keys;            -- DELETE 5
SELECT COUNT(*) FROM idempotency_keys;   -- 0 (dentro da transação)
ROLLBACK;
SELECT COUNT(*) FROM idempotency_keys;   -- 5 de novo
```
- Dentro da transação você vê o efeito; os outros (a aplicação) continuam vendo os dados antigos até o `COMMIT` (isolamento, o "I" do ACID).
- `DELETE` / `UPDATE` **sem `WHERE`** afeta **todas** as linhas.
- O `psql` mostra as linhas afetadas (`DELETE 5`, `UPDATE 14`): é a conferência de que o `WHERE` pegou o que devia.
- Se um comando falha dentro da transação, ela trava (`current transaction is aborted`) até o `ROLLBACK`.
- No Postgres, até `ALTER TABLE` volta com `ROLLBACK` (no MySQL, não). Dá para **ensaiar uma migration** inteira no console antes de criar o arquivo.

**Regra de ouro para alterar dados**
1. `SELECT` com o mesmo `WHERE` → ver o que vai ser afetado;
2. `BEGIN`;
3. o comando → conferir o número de linhas afetadas;
4. `COMMIT` se bater, `ROLLBACK` se não.

**Anti-join com dados reais: encontrou uma lacuna do ledger**
```sql
SELECT l.id, l.criado_em, l.estorno_de
FROM lancamentos l
LEFT JOIN idempotency_keys k ON k.lancamento_id = l.id
WHERE k.chave IS NULL;
```
- 7 lançamentos, 5 chaves → voltaram **2**, os dois com `estorno_de` preenchido: os **estornos**.
- **Lacuna:** o estorno **exige** a `Idempotency-Key`, mas **não a guarda**. Reenvio com a mesma chave (resposta perdida por timeout) recebe **422** "já foi estornado" em vez do replay do 201. Vai para a semana 5.
- O resultado mostra sempre a tabela da **esquerda**; a da direita só confere se há par.

**Condição sobre a tabela da direita vai no `ON`**
```sql
-- contas que nunca tiveram partida de CRÉDITO
SELECT c.id
FROM contas c
LEFT JOIN partidas p ON p.conta_id = c.id AND p.tipo = 'CREDITO'
WHERE p.id IS NULL;
```
- Com o `p.tipo = 'CREDITO'` no `WHERE`, a consulta exige "é crédito" **e** "não existe partida" ao mesmo tempo → sempre vazia. No `WHERE`, a condição da direita transforma o LEFT JOIN num JOIN comum.

**O `DELETE` do job de limpeza (semana 5)**
```sql
SELECT chave, criado_em FROM idempotency_keys
WHERE criado_em < now() - interval '24 hours';     -- conferência: 5

BEGIN;
DELETE FROM idempotency_keys
WHERE criado_em < now() - interval '24 hours';     -- DELETE 5
ROLLBACK;
```
- Datas comparam como números: **mais antiga = menor**. "Antes de 24 h atrás" → `<`.
- `now() - interval '24 hours'` = o momento de 24 horas atrás.

**`UPDATE`: o formato**

| Lugar | O que vai |
|---|---|
| depois do `UPDATE` | a **tabela** |
| depois do `SET` | `coluna = novo valor` |
| `WHERE` | quais linhas (sem ele: todas) |

```sql
UPDATE partidas SET descricao = 'DESC TEST';
```

**Migration segura, vista na prática**
```sql
BEGIN;
ALTER TABLE partidas ADD COLUMN descricao TEXT NOT NULL;
-- ERROR: column "descricao" of relation "partidas" contains null values
ROLLBACK;

BEGIN;
ALTER TABLE partidas ADD COLUMN descricao TEXT NULL;          -- 1. aceita nulo
UPDATE partidas SET descricao = 'DESC TEST';                  -- 2. backfill (UPDATE 14)
ALTER TABLE partidas ALTER COLUMN descricao SET NOT NULL;     -- 3. obrigatória
SELECT COUNT(*) FROM partidas WHERE descricao IS NULL;        -- 0
ROLLBACK;
-- depois: SELECT descricao ... → column "descricao" does not exist
```

### Armadilhas em que caí

- Respondi o aquecimento sem a palavra que decide e deixei o tema do dia anterior puxar a resposta (hoje acertei os dois: On-Ramp e NACL).
- No anti-join das contas sem crédito, pus `p.id` no lugar de `p.tipo = 'CREDITO'`.
- Achei que o anti-join devolvia "as chaves sem par": devolve os **lançamentos** (a esquerda).
- Esqueci a previsão do `COUNT` **dentro** da transação (é 0).
- Achei que o `???` da data precisava de uma sintaxe especial: é só `<`.
- `UPDATE descricao SET = ...`: pus a coluna no lugar da tabela e deixei o `SET` sem coluna.

### Perguntas

<details><summary>Para que serve o BEGIN/ROLLBACK num console de banco?</summary>

Para ver o efeito de um comando que altera dados sem gravá-lo. O ROLLBACK desfaz tudo; só o COMMIT torna a mudança permanente e visível para as outras conexões. No Postgres, isso vale até para ALTER TABLE.
</details>

<details><summary>Qual é a sequência segura para rodar um DELETE ou UPDATE em produção?</summary>

SELECT com o mesmo WHERE para ver o que será afetado; BEGIN; o comando, conferindo o número de linhas afetadas; COMMIT se bater, ROLLBACK se não bater.
</details>

<details><summary>Num LEFT JOIN, por que a condição sobre a tabela da direita vai no ON e não no WHERE?</summary>

Porque o WHERE roda depois do JOIN: nas linhas sem par, as colunas da direita são NULL, e a condição as descarta. Isso transforma o LEFT JOIN num JOIN comum, e um anti-join volta sempre vazio.
</details>

<details><summary>Como escrever "registros com mais de 24 horas" em SQL no Postgres?</summary>

WHERE criado_em < now() - interval '24 hours'. Datas mais antigas são menores, então "antes de 24 horas atrás" usa o menor que.
</details>

<details><summary>Por que ALTER TABLE ... ADD COLUMN ... NOT NULL falha numa tabela com dados?</summary>

Porque a coluna nova nasce NULL em todas as linhas existentes, e o NOT NULL proíbe NULL. O caminho seguro é adicionar aceitando nulo, preencher (backfill) e só então aplicar o NOT NULL.
</details>

---

## 26. Estorno idempotente, erros padronizados e job agendado (ledger, semana 5)

**Praticado em:** 25/12/2026 (Natal, à tarde) · **No projeto:** ledger-service, branch `feat/estorno-idempotente` · **Liga com:** idempotência (5), Idempotency-Key no ledger (16), concorrência (19), estorno (24), SQL de escrita e o `DELETE` do job (25)

### Resumo

**A lacuna que o SQL de terça achou:** o estorno exigia a `Idempotency-Key`, mas não guardava. Reenvio → **422** em vez do replay.

**O desenho**
- **Mesma tabela de chaves** do criar. Tabela separada duplicaria entidade, repositório e job, e deixaria passar a mesma chave em dois endpoints. Mesma chave em operações diferentes = bug do cliente → **conflito**.
- Sem corpo, o "o que foi pedido" está na **URL**: hash de `"ESTORNO:" + lancamentoId`. O prefixo garante que nunca colide com o hash de um corpo do criar.
- **A ordem decide o bug:** a chave é verificada **antes de tudo**. Se viesse depois do `existeEstornoDe`, o replay daria 422 de novo.

```
0. chave existe?  hash igual → replay (devolve o estorno guardado)
                  hash diferente → conflito (422, "já foi usada em outra requisição")
1. buscar original          → 404
2. existeEstornoDe          → 422 (segundo estorno com OUTRA chave)
3. estornar, salvar estorno, salvar chave (com o id do ESTORNO), devolver
```

**Refatoração antes da feature:** o SHA-256 saiu do `CriarLancamentoService` para `HashRequisicao.sha256Hex(conteudo)` (classe `final`, construtor `private`). O service fica só com "o que entra no hash". Testes antigos verdes = refatoração segura → commit separado.

**Retentativa no estorno** (`EstornarLancamentoComRetentativa`, igual à do criar)
- Duas requisições com a mesma chave ao mesmo tempo: as duas não acham a chave, a segunda toma `DataIntegrityViolationException` ao salvá-la, **rollback**, segunda tentativa acha a chave → replay.
- Bônus: com chaves diferentes, quem estoura é o `UNIQUE` do `estorno_de` → na retentativa, `existeEstornoDe` dá true → 422.
- O service **deixa de implementar a interface** (senão: dois beans do mesmo tipo); o invólucro implementa.
- O invólucro **não** tem `@Transactional`: cada chamada ao service abre uma transação nova e limpa. Dentro da mesma, a segunda tentativa nasceria numa transação já marcada como falha.
- O comentário no `catch` explica o **porquê** da linha repetida.

**Erros padronizados** (`ApiExceptionHandler extends ResponseEntityExceptionHandler`)
- A classe-mãe já trata essas exceções; um `@ExceptionHandler` novo para elas dá "Ambiguous @ExceptionHandler" e o Spring não sobe. O certo é **sobrescrever** (`@Override`) e terminar com `handleExceptionInternal(...)`.

| Situação | Método sobrescrito | `detail` |
|---|---|---|
| UUID inválido na URL | `handleTypeMismatch` | "O parâmetro 'id' deve ser um UUID válido" |
| `tamanho=500` | `handleHandlerMethodValidationException` | "tamanho: deve ser menor que ou igual à 100" |
| JSON malformado | `handleHttpMessageNotReadable` | mensagem fixa (não vazar texto interno do Jackson) |

- **Teste com mensagem de validação:** o texto do Hibernate Validator muda com o idioma (no teste saiu "must be less than or equal to 100"). Conferir o **nome do parâmetro** (`"tamanho"`), que não muda.
- `title` = tipo do erro (fixo); `detail` = esta ocorrência (varia).
- **ProblemDetail × `StandardError`:** é a RFC 9457 (formato padrão da web, content type `application/problem+json`), integrado ao Spring; extensível com `setProperty("timestamp", ...)`.

**Job de limpeza das chaves com mais de 24 h** (três peças, hexagonal)
1. **Porta:** `int removerChavesCriadasAntesDe(Instant limite)` (retorno = linhas afetadas). JPA: `@Modifying @Query("DELETE FROM ChaveIdempotenciaEntity c WHERE c.criadoEm < :limite")` (JPQL usa nomes de classe e atributo). Fake: `removeIf` nos `values()` + tamanho antes − depois.
2. **Serviço** `LimparChavesExpiradasService` com **`Clock` injetado**: `Instant.now(clock).minus(Duration.ofHours(24))`. No teste, `Clock.fixed(...)`: chave de 25 h some, de 1 h fica.
3. **Agendador** em `adapters/in/scheduler` (entrada do sistema disparada pelo relógio): `@Scheduled(cron = "0 0 3 * * *", zone = "America/Sao_Paulo")` + `@EnableScheduling` na classe principal (sem ele, o `@Scheduled` é ignorado em silêncio).

- Cron do Spring: 6 campos (segundo, minuto, hora, dia, mês, dia da semana), relógio de 24 h. Sem `zone`, usa o fuso do servidor (UTC no Railway → 3 h vira meia-noite em SP).
- Várias réplicas = o job roda em todas. Este é idempotente (apagar duas vezes dá no mesmo); job que não pode rodar em dobro precisa de trava distribuída (**ShedLock**).

**O bug que só o banco real mostrou:** teste unitário verde (fake), mas o job real deu `TransactionRequiredException: No active transaction for update or delete query`. Faltava `@Transactional` no `limpar()`. Prova manual: cron temporário a cada 30 s → log "5 removidas" → cron de volta.

**`@Transactional` em uma frase:** o proxy do Spring abre a transação antes do método, faz `COMMIT` no fim ou `ROLLBACK` numa `RuntimeException`. Tudo ou nada (estorno + chave). Só intercepta chamadas **de fora** da classe.

### Armadilhas em que caí

- Drill: escolhi bem o tipo de assert, mas escrevi `assertTrue` para contagem (falha sem dizer quantos tinha) e inverti esperado/atual.
- `replay.getLancamento().size` como sujeito da contagem (é do `repository`); `size` sem parênteses; `assertThat(x == 2)`.
- Achei que precisava de tabela de chaves separada para o estorno.
- Não respondi de primeira se a chave vinha antes ou depois do `existeEstornoDe`.
- Act com o retorno descartado (de novo), `segundo` × `replay`, a chave esquecida numa das chamadas, linha nova fora do `assertThrows` em vez de corrigir a de dentro, `outro` sem `salvar`.
- O `return` do replay foi parar fora do `if` e apagou a linha do `original`.
- Mesma chave no teste do 422 (virou replay); mock com `"chave-1"` e requisição com `"chave-teste"` (NPE no controller).
- `containsString("500")` no detail (a mensagem fala do limite, 100); `any()` no `int` do `verify`; `contentType` da **requisição** trocado para `problem+json`.
- Disse 409 para o conflito de chave: o ledger usa 422 (decisão do projeto, consistente com o criar).
- Apaguei sem querer o comentário do `CriarLancamentoComRetentativa` (restaurei com `git restore`).

### Perguntas

<details><summary>Como fazer o hash de idempotência de um endpoint sem corpo?</summary>

Com o que identifica o pedido, que nesse caso está na URL: o id do recurso. No ledger, sha256("ESTORNO:" + lancamentoId). O prefixo da operação evita colisão com hashes de outros endpoints que usam a mesma tabela de chaves.
</details>

<details><summary>Por que a verificação da chave vem antes da regra "já foi estornado"?</summary>

Porque num replay o estorno já existe: se a regra viesse primeiro, devolveria 422 em vez do estorno guardado. A chave decide primeiro se é repetição; a regra de negócio só vale para pedidos novos.
</details>

<details><summary>Por que o invólucro de retentativa é uma classe separada e sem @Transactional?</summary>

Porque cada tentativa precisa de uma transação nova: depois de um DataIntegrityViolation, a transação fica marcada para rollback. Chamando o service (que tem @Transactional) de outra classe, cada chamada passa pelo proxy e abre uma transação limpa. Uma chamada interna na mesma classe não passaria pelo proxy.
</details>

<details><summary>Como testar código que depende da hora atual?</summary>

Injetando um Clock (bean Clock.systemUTC() em produção) e usando Instant.now(clock). No teste, Clock.fixed(instante, ZoneOffset.UTC) para o relógio: o resultado fica determinístico.
</details>

<details><summary>Por que o teste unitário do job passou e o job real falhou?</summary>

O teste usava o fake, que não tem banco nem transação. No banco real, um DELETE via @Modifying exige transação ativa, e o serviço estava sem @Transactional. Só um teste com banco real (ou a execução) revela esse tipo de erro.
</details>

<details><summary>Num ResponseEntityExceptionHandler, como customizar o erro de JSON malformado?</summary>

Sobrescrevendo handleHttpMessageNotReadable (não criando um @ExceptionHandler novo, que daria ambiguidade), montando um ProblemDetail e devolvendo handleExceptionInternal(ex, problem, headers, status, request).
</details>

---

## 27. Swagger, CVEs e pipeline de segurança no GitHub (ledger, fechamento)

**Praticado em:** 26/12/2026 · **No projeto:** ledger-service, branches `docs/swagger-e-readme` e `ci/security` · **Liga com:** design de API (12), estratégia de testes (14), tema 26

### Resumo

**Swagger com springdoc**
- Versão casa com o Boot: **Boot 4 → springdoc 3.x** (3.1 para o Boot 4.1); a 2.x é do Boot 3 e quebra. Telas: `/swagger-ui.html` e `/v3/api-docs` (o JSON que gera tudo).
- `OpenApiConfig`: `@Bean OpenAPI` com `Info` (de `io.swagger.v3.oas.models`, não de `annotations`). Text block com `\` no fim da linha para não guardar a quebra.
- `@Tag` no controller (grupo), `@Operation(summary, description)` no método, `@ApiResponse` por código, `@Parameter` no parâmetro (vai na **assinatura**, empilhado com `@RequestParam`/`@RequestHeader`).
- Um `@ApiResponse` **por código**: dois com 422 → só um aparece. Os dois motivos vão na mesma descrição.
- **Cada teste do controller = um `@ApiResponse`.** Teste sem resposta documentada (ou o contrário) = buraco.
- Documentação fala do que o cliente **vê** (ordem, `proximoCursor` nulo = fim), não de variável interna (`tamanho + 1`, `temMais`): isso fica no ADR.
- `@Min`/`@Max`/`defaultValue` são lidos sozinhos (minimum, maximum, default).
- Problema achado no `/v3/api-docs`: todo 4xx documentado com o schema do **sucesso**. Correção de uma vez com um `OpenApiCustomizer` que troca o conteúdo de toda resposta 4xx por `application/problem+json` + schema do `ProblemDetail`.

**CVEs: o raciocínio**
1. **De onde vem?** `./mvnw dependency:tree "-Dincludes=..."` (aspas no PowerShell, senão ele quebra no ponto). Jackson 2 vinha do springdoc → swagger-core.
2. **O risco é real aqui?** O Tomcat (GHSA-hjgg-fgrg-v37h) era no `RedirectValve`, que o ledger nem usa → risco ~0. Corrigir mesmo assim porque é barato; se fosse caro, documentar "não aplicável".
3. **Lib gerenciada pelo framework → atualizar o framework primeiro** (Boot 4.1.1 → 4.1.3 resolveu os dois Jacksons). Forçar versão lib por lib cria combinações não testadas.
4. O que sobrar: property de versão do Boot (`<tomcat.version>11.0.30</tomcat.version>`) **com comentário dizendo quando remover**. Override esquecido segura o projeto numa versão velha.

**Automação do repositório**
- `dependabot.yml`: Maven + GitHub Actions, semanal, Spring agrupado. Na primeira execução abriu 6 PRs (faxina atrasada), todos com CI verde.
- `ci.yml`: `./mvnw -B verify` em PR e push na main, Java 21 com `cache: maven`. Pegadinha do Windows: `git update-index --chmod=+x mvnw` (senão "Permission denied" no runner Linux).
- **Settings → Advanced Security:** Dependency graph (obrigatório para o Dependency Review), Dependabot alerts e security updates, CodeQL (Default setup: analisa o Java **e os workflows**), Secret Protection/Push protection. AI Scan desligado (consome créditos).
- `security.yml` (PR, push na main, toda segunda e manual):

| Job | Ferramenta | O que olha |
|---|---|---|
| segredos | Gitleaks **v3** (`fetch-depth: 0`) | segredos no histórico inteiro (apagado continua no histórico) |
| dependências | Trivy (fs, HIGH/CRITICAL, `ignore-unfixed`) | CVEs nas libs |
| revisão de dependências | Dependency Review (só PR) | dependência vulnerável **nova** |
| (Settings) | CodeQL | o meu código (SAST) |

- **Supply chain:** em mar/2026 as tags da `trivy-action` foram reescritas para malware. Tag pode ser movida; **SHA não**. Action de terceiros fixada por SHA com comentário da versão (`@ed142fd...  # v0.36.0`). O Dependabot atualiza SHA também.
- Gitleaks v2 parou de funcionar com a remoção do Node 20 dos runners (set/2026). Tutoriais antigos ainda mostram a v2.
- `schedule` semanal: projeto parado não recebe push; só um job agendado percebe CVE nova numa lib velha.
- `permissions` por job: menor privilégio (só o Gitleaks escreve, para comentar no PR).

**Avaliar PR do Dependabot**
1. Tipo (patch, minor, major; major de action costuma ser só a versão do Node).
2. Release notes no próprio PR ("breaking", "removed", "deprecated").
3. Checks verdes.
4. **O que os testes não cobrem** (nenhum teste abre o Swagger → subir e conferir na mão).
5. Merge; se der ruim, Revert.
- Pendentes: actions e Maven (baixo risco); **Boot 4.2.1 + springdoc 3.3.1 juntos** (médio; conferir se o override do Tomcat pode sair). `@dependabot rebase` depois que o `security.yml` entrar na main.

**SAST no trabalho (falso positivo sem acesso à configuração)**
- Sem acesso é proposital: **segregação de funções** (quem escreve não aprova a exceção do próprio código; auditoria).
- Roteiro: entender a regra e o caminho do dado (source → sink) → decidir com honestidade → se for falso, documentar por que não é explorável → canal formal (AppSec) → reescrever só se ficar igualmente seguro → escalar com o caso pronto.
- Pipeline com check demais: paralelizar, falhar rápido, separar bloqueante de informativo, scan pesado agendado, cache e filtro por caminho. Propor melhoria com **números**.

**README final:** motivação em primeira pessoa (a experiência no setor financeiro), problema com exemplo concreto (Pix de R$ 100 vira R$ 200), arquitetura com diagrama **Mermaid** (o GitHub desenha), cada ADR com uma linha do **porquê**, tabela da API, testes por camada e trade-offs (autenticação, tipos de conta, snapshot de saldo).

### Armadilhas em que caí

- Entendi "Problema" do README como a classe `ProblemDetail`.
- Misturei problema com solução, e soluções trocadas: retry de rede "resolvido com estorno"; auditoria "resolvida com Idempotency-Key".
- "Tabela de estorno" (três vezes): o estorno é um lançamento na **mesma** tabela, com `estorno_de`.
- "Razão Social" no Swagger (é razão **contábil**).
- Testes "garantem que seja testado" (circular); casos de uso descritos como "mocks" (são **fakes**).
- Cópias não relidas no Swagger: 404 no criar, 201 no GET.
- Concatenação sem espaço entre strings da `description`; descrição repetindo o summary.
- README prometendo "observabilidade" que o projeto não entrega.

### Perguntas

<details><summary>Uma dependência transitiva tem CVE. Qual o primeiro passo?</summary>

Descobrir quem a traz (dependency:tree) e se ela é gerenciada pelo framework. Se for, atualizar o framework para o patch mais recente, que já traz as versões corrigidas e testadas juntas. Override manual de versão fica como último recurso, com comentário dizendo quando remover.
</details>

<details><summary>Por que fixar uma GitHub Action pelo SHA e não pela tag?</summary>

Porque uma tag pode ser movida para outro commit (foi o que aconteceu com a trivy-action em 2026, com malware). O SHA identifica um commit imutável. O comentário com a versão ajuda humanos e o Dependabot.
</details>

<details><summary>Qual a diferença entre CodeQL, Trivy, Gitleaks e Dependency Review?</summary>

CodeQL é SAST: analisa o meu código. Trivy procura CVEs nas dependências. Dependency Review bloqueia, no PR, a entrada de dependência vulnerável nova. Gitleaks procura segredos no histórico do Git.
</details>

<details><summary>Por que um scan de dependências deve rodar agendado, mesmo sem commit?</summary>

Porque CVEs novas são publicadas sobre versões antigas. Um projeto parado não recebe push, então só um job agendado percebe que uma lib que já estava lá virou vulnerável.
</details>

<details><summary>Como você lida com falso positivo de SAST num banco, sem acesso à configuração da ferramenta?</summary>

Entendo a regra e o caminho do dado, confirmo que é falso, documento por que não é explorável (por exemplo, parâmetro bind ou validação contra lista fechada) e abro a exceção pelo canal formal do time de segurança, que audita e registra. Se der para reescrever o trecho de forma igualmente segura e que a ferramenta entenda, também vale.
</details>

<details><summary>Por que os erros 4xx apareciam com o schema do sucesso no Swagger, e como corrigir?</summary>

O springdoc assume que todo @ApiResponse devolve o tipo de retorno do método. A correção global é um OpenApiCustomizer que percorre as operações e troca o conteúdo das respostas 4xx por application/problem+json com o schema do ProblemDetail.
</details>

---

<!-- Próximo tema: copie a estrutura de uma seção (Resumo / Armadilhas em que caí / Perguntas) -->

# CMDB Health Checker

[English](README.md) | [Português](README.pt-BR.md)

Aplicação scoped do ServiceNow construída em uma Personal Developer Instance (PDI) para auditar a qualidade dos dados da CMDB e registrar problemas que precisam de correção.

A aplicação detecta:

- Configuration Items sem dono
- Configuration Items sem atualização há mais de 30 dias
- Configuration Items com número de série duplicado

Cada problema é gravado em uma tabela de auditoria própria, com severidade definida por uma Business Rule. Um Flow agendado executa a auditoria diariamente e envia e-mail somente quando a auditoria falha ou quando surge um novo problema de severidade alta.

> Este é um projeto de portfólio e estudo, construído com dados fictícios em uma PDI. Ele não é apresentado como experiência de produção em ITOM.

## Por que eu construí este projeto

O ServiceNow já possui recursos nativos de CMDB Health. O objetivo deste projeto não foi substituí-los.

Eu construí uma versão pequena e focada para entender como esse tipo de validação funciona dentro da plataforma: desenho de aplicação scoped, consultas com GlideRecord e GlideAggregate, Business Rules, acesso cross-scope, Actions do Flow Designer, idempotência e tratamento de falhas.

Em um ambiente de produção, os recursos nativos de CMDB Health e CSDM devem ser avaliados primeiro.

## Como funciona

```mermaid
flowchart TD
    A[Flow diário<br/>06:00 no timezone da instância] --> B[Action Run CMDB Audit]
    B --> C[CMDBHealthChecker.runAudit]
    C --> D[Busca CIs sem dono]
    C --> E[Busca CIs desatualizados]
    C --> F[Busca seriais duplicados]
    D --> G[_createIssue]
    E --> G
    F --> G
    G --> H[(Tabela de auditoria)]
    H --> I[Business Rule define a severidade]
    B --> J{Sucesso?}
    J -->|Não| K[E-mail de falha]
    J -->|Sim| L{Novo problema de severidade alta?}
    L -->|Sim| M[E-mail de severidade alta]
    L -->|Não| N[Sem e-mail]
```

## Componentes principais

### Aplicação scoped

O projeto foi construído como uma aplicação scoped:

```text
CMDB Health Checker
Scope: x_2347852_cmdb_h_0
```

Usar uma aplicação scoped mantém os artefatos do projeto organizados e deixa explícito o comportamento cross-scope quando a aplicação lê ou atualiza registros de tabelas globais, como `cmdb_ci_computer`.

### Tabela de auditoria

Os problemas são gravados em uma tabela própria, em vez de estender `task`, porque esses registros representam problemas de qualidade de dados, e não tarefas atribuídas a um time.

Campos principais:

| Campo | Finalidade |
|---|---|
| `number` | Número do registro de auditoria gerado automaticamente |
| `ci` | Referência ao Configuration Item afetado |
| `issue_type` | `sem_dono`, `desatualizado` ou `serial_duplicado` |
| `severity` | `baixa`, `media` ou `alta` |
| `details` | Explicação legível do problema encontrado |
| `resolved` | Indica se o problema continua aberto |

### Script Include `CMDBHealthChecker`

O Script Include contém a lógica da auditoria:

| Método | Responsabilidade |
|---|---|
| `findWithoutOwner()` | Busca CIs de teste com o campo `owned_by` vazio |
| `findStale(days)` | Busca CIs de teste cujo `sys_updated_on` é mais antigo que o limite configurado |
| `findDuplicateSerials()` | Busca CIs cujo número de série aparece em mais de um registro |
| `_createIssue(ciSysId, issueType, details)` | Cria um registro de auditoria sem duplicar um problema aberto já existente |
| `runAudit()` | Executa todos os detectores e retorna um resumo |

### Detecção de serial duplicado

A detecção de duplicidade é feita em duas fases:

1. O `GlideAggregate` agrupa os CIs por `serial_number` e mantém somente os grupos com mais de um registro.
2. O `GlideRecord` carrega os CIs individuais de cada grupo duplicado, porque a tabela de auditoria precisa de um problema para cada CI afetado.

Seriais vazios são ignorados. A ausência de número de série é um problema de completude dos dados, não uma prova de duplicidade.

```javascript
var ga = new GlideAggregate('cmdb_ci_computer');
ga.addQuery('name', 'STARTSWITH', this.testPrefix);
ga.addNotNullQuery('serial_number');
ga.groupBy('serial_number');
ga.addAggregate('COUNT');
ga.addHaving('COUNT', '>', 1);
ga.query();
```

### Criação idempotente de problemas

Executar a auditoria várias vezes não deve criar problemas abertos repetidos para o mesmo CI e o mesmo tipo de problema.

Antes de inserir um novo registro de auditoria, o `_createIssue()` verifica se já existe um registro não resolvido para o mesmo CI e o mesmo `issue_type`. Se existir, o registro atual é retornado e nada novo é criado.

Isso também impede que o Flow diário envie um novo alerta de severidade alta todos os dias por um problema que já foi reportado.

### Business Rule de severidade

O checker registra qual é o problema. Uma Business Rule `before insert/update` decide a severidade dele:

| Tipo de problema | Severidade |
|---|---|
| `serial_duplicado` | `alta` |
| `sem_dono` | `media` |
| `desatualizado` | `baixa` |

Manter a definição de severidade na Business Rule faz com que todos os registros de auditoria recebam a mesma classificação, independentemente de terem sido criados manualmente, por um background script ou pelo Flow.

### Action reutilizável do Flow

O Flow não chama o Script Include diretamente a partir de um Script step isolado. Ele usa uma Action customizada e reutilizável chamada **Run CMDB Audit**.

A Action funciona como um adaptador entre o Flow Designer e o Script Include. Ela retorna outputs tipados, em vez de uma string JSON serializada:

| Output | Tipo |
|---|---|
| `success` | True/False |
| `error_message` | String |
| `total_found` | Integer |
| `total_created` | Integer |
| `sem_dono_created` | Integer |
| `desatualizado_created` | Integer |
| `serial_duplicado_created` | Integer |
| `alta_created` | Integer |

Outputs tipados deixam o contrato visível no Flow Designer e permitem condições como `Alta Created > 0` sem precisar interpretar JSON dentro do Flow.

### Flow diário

O Flow **Daily CMDB Health Audit**:

- Executa diariamente às 06:00 no timezone da instância
- Executa como **System User**, sem depender de uma conta pessoal
- Chama a Action **Run CMDB Audit**
- Envia um e-mail de falha quando `success = false`
- Envia um e-mail de severidade alta quando `alta_created > 0`
- Não envia nada quando a auditoria funciona e nenhum novo problema de severidade alta é criado

O destinatário de demonstração é fictício:

```text
cmdb-health-alerts@example.com
```

## Dados de teste

O projeto inclui um Script Include `CMDBTestDataSeeder`, que cria CIs fictícios de computador chamados `NB-TESTE-001` até `NB-TESTE-008`.

O cenário criado contém:

- 3 CIs válidos
- 2 CIs sem dono
- 2 CIs compartilhando o mesmo número de série
- 1 CI desatualizado

O seeder é idempotente: executá-lo novamente atualiza o cenário de teste pretendido, em vez de criar outro conjunto de CIs com os mesmos nomes.

## Validação realizada

Os detectores e o fluxo de auditoria foram testados na PDI com o conjunto de dados fictícios.

| Cenário | Resultado esperado |
|---|---|
| Buscar CIs sem dono | 2 registros: `NB-TESTE-004` e `NB-TESTE-005` |
| Buscar CIs desatualizados | 1 registro: `NB-TESTE-008` |
| Buscar seriais duplicados | 2 registros: `NB-TESTE-006` e `NB-TESTE-007` |
| Criar o mesmo problema duas vezes | A primeira chamada cria o registro; a segunda retorna o registro existente |
| Executar a auditoria completa novamente | Problemas abertos existentes não são duplicados |
| Flow diário sem novidade | Nenhum e-mail é enviado |
| Flow diário com um novo serial duplicado | Um registro de severidade alta e um e-mail são gerados |
| Repetir o mesmo cenário | Nenhum problema duplicado e nenhum alerta de severidade alta repetido |

A auditoria inicial criou cinco problemas:

| Número | CI | Problema | Severidade |
|---|---|---|---|
| `AUDIT0001001` | `NB-TESTE-006` | Serial duplicado | Alta |
| `AUDIT0001002` | `NB-TESTE-004` | Sem dono | Média |
| `AUDIT0001003` | `NB-TESTE-005` | Sem dono | Média |
| `AUDIT0001004` | `NB-TESTE-008` | Desatualizado | Baixa |
| `AUDIT0001005` | `NB-TESTE-007` | Serial duplicado | Alta |

## Decisões de desenho

### Lógica de negócio no Script Include

O Flow é apenas a camada de agendamento e notificação. Detecção, criação de problemas, idempotência e geração do resumo ficam no `CMDBHealthChecker`, onde podem ser testados independentemente do Flow Designer.

### Outputs tipados em vez de JSON

Um único output JSON seria flexível, mas esconderia o contrato da Action do Flow Designer. Outputs tipados deixam os dados disponíveis explícitos e permitem usar condições nativas do Flow e data pills nos e-mails.

### Erro retornado como dado

A Action captura falhas da auditoria e retorna:

```text
success = false
error_message = <mensagem da falha>
```

Isso permite que o Flow diferencie três situações:

1. A auditoria falhou.
2. A auditoria funcionou e criou um novo problema de severidade alta.
3. A auditoria funcionou e não há nada novo para reportar.

Sem essa distinção, o silêncio poderia significar tanto “está tudo certo” quanto “a auditoria nunca executou corretamente”.

### Alerta somente para novos problemas de severidade alta

O Flow diário não envia um relatório todos os dias. Ele alerta somente quando um novo problema de severidade alta é criado ou quando a auditoria falha. Problemas abertos já existentes continuam na tabela de auditoria sem gerar alertas repetidos.

## Estrutura do repositório

Este repositório é gerenciado pelo Source Control do ServiceNow. A maioria dos artefatos da aplicação é serializada em XML pela plataforma, que é o formato padrão para aplicações scoped clássicas.

A lógica principal em JavaScript fica dentro dos registros XML dos Script Includes, no diretório `update`.

## Limitações

- Construído e testado somente em uma PDI, com dados fictícios.
- Os detectores atualmente focam nos CIs de teste com o prefixo `NB-TESTE`.
- Somente CIs de computador (`cmdb_ci_computer`) são cobertos.
- O limite para considerar um CI desatualizado está fixo em 30 dias na versão atual.
- O envio de e-mail é demonstrado com um destinatário fictício; em uma PDI, as mensagens geradas podem permanecer em `sys_email` em vez de serem entregues externamente.
- A aplicação não resolve automaticamente os problemas quando o CI é corrigido.
- Ela não substitui CMDB Health nativo, governança CSDM, discovery ou processos de certificação de dados.

## Possíveis evoluções

- Resolver automaticamente os problemas depois que os dados do CI forem corrigidos
- Sugerir um dono para CIs sem dono a partir de dados históricos do CI
- Criar tarefas de correção para o time responsável
- Adicionar um score simples de qualidade de dados por CI
- Tornar configuráveis o limite de desatualização e as classes de CI
- Adicionar testes automatizados com ATF
- Adicionar uma role de leitura dedicada e ACLs para a tabela de auditoria
- Converter a aplicação para o formato ServiceNow SDK / Fluent como uma migração separada

## Autor

**Matheus Aguiar de Almeida**

Desenvolvedor ServiceNow | CSA & CAD

- GitHub: [Matheus-Aguiarr](https://github.com/Matheus-Aguiarr)
- LinkedIn: [matheusaguiardealmeida](https://www.linkedin.com/in/matheusaguiardealmeida/)

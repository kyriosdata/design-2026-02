# Arquitetura de Auditoria e Rastreabilidade do Sistema

## 1. Propósito e Escopo Normativo
O subsistema de auditoria da **Plataforma Estadual de Interoperabilidade em Saúde** tem como objetivo registrar, de forma íntegra e resistente à alteração, os eventos relevantes à segurança, privacidade e rastreabilidade operacional, atuando como capacidade transversal descrita nas **Seções 3, 4 e 12 do documento base (`docs/pratica.md`)**.

A modelagem fundamenta-se no recurso **`AuditEvent` do HL7 FHIR R4 (Seção 6.4)** — alinhado ao perfil **IHE-ATNA**, **DICOM (Anexo A5)**, **ISO 27789** e **NIST SP 800-92** — e atende às exigências legais da **LGPD (Lei nº 13.709/2018)** e do **Marco Civil da Internet (Lei nº 12.965/2014)**.

---

## 2. Alinhamento com os Contêineres da Plataforma (`pratica.md`)
Em conformidade com a **Visão de Contêineres C4 (Seção 12 do `docs/pratica.md`)**, a responsabilidade de auditoria é dividida entre dois contêineres especializados e integrados aos demais serviços da plataforma:

| Elemento (`pratica.md`) | Classificação C4 | Responsabilidade no Subsistema de Auditoria |
| :--- | :--- | :--- |
| **`Gateway de Integração`** | Contêiner (Seção 6, Passo 2) | Autentica clientes, aplica políticas de acesso, propaga identificadores de correlação (`X-Correlation-ID`) e emite eventos de autenticação e decisão de acesso. |
| **`Serviço de Documentos RNDS`** *(e demais serviços clínicos)* | Contêiner (Seção 12 / 12.2) | Emite eventos de negócio (criação, consulta, substituição e exclusão de RAC/IPS) contendo apenas metadados e o resumo criptográfico (*hash*) do documento. |
| **`Coletor de Auditoria`** | Contêiner (Seção 12) | Recebe os eventos de forma assíncrona, verifica a minimização de dados (ausência de conteúdo clínico), mantém *buffers* operacionais temporários e encaminha para persistência. |
| **`Repositório de Auditoria`** | Contêiner de dados (Seção 12) | Preserva as evidências auditáveis em armazenamento *append-only* com controle de integridade, acesso restrito e política de retenção própria. |

> **Separação entre Auditoria e Observabilidade:** Conforme delimitado na Seção 12 do `docs/pratica.md`, o **`Coletor de Auditoria`** e o **`Repositório de Auditoria`** são independentes do **`Coletor de Telemetria`** e do **`Repositório de Telemetria`**. Enquanto a telemetria apoia o diagnóstico técnico e operacional (métricas e *traces*), a auditoria garante rastreabilidade legal e conformidade com a LGPD.

---

## 3. Eventos Relevantes que Precisam ser Registrados
Conforme a seção **6.4.2 do FHIR R4**, os eventos auditáveis abrangem sete categorias principais na plataforma:

| Categoria do Evento (FHIR 6.4.2) | Exemplos na Plataforma | Ação FHIR (`action`) |
| :--- | :--- | :--- |
| **1. Ciclo de Vida de Software** | Inicialização e desligamento controlado de serviços e gateways. | `E` (Execute) |
| **2. Autenticação de Usuários** | Login, logout, emissão e expiração de tokens JWT no `Gateway de Integração`. | `E` (Execute) |
| **3. Decisões de Controle de Acesso** | Permissão concedida ou bloqueio de acesso por falta de escopo/perfil. | `E` (Execute) |
| **4. Configuração e Políticas** | Alteração de regras de acesso, parâmetros de retenção ou instalação de módulos. | `U` (Update) / `C` (Create) |
| **5. Leitura e Consulta Clínica** | Busca ou recuperação de documentos clínicos (ex.: RAC, IPS, laudos SISCAN). | `R` (Read) |
| **6. Modificação de Registros** | Criação, retificação/substituição ou exclusão autorizada de recursos clínicos. | `C` / `U` / `D` |
| **7. Sessões Efêmeras** | Criação, finalização e expiração (TTL) de sessões no `Montador Efêmero de IPS` (Seção 14.10). | `C` / `E` / `D` |

### Registro Multiator e Fluxo Assíncrono (Diagrama de Sequência)
Todos os atores relevantes envolvidos em uma transação (como o **`Gateway de Integração`** e o **`Serviço de Documentos RNDS`**) emitem suas próprias entradas de `AuditEvent` correlacionadas pelo mesmo identificador de requisição. O fluxo abaixo demonstra como a coleta ocorre de forma assíncrona via *buffer* operacional do **`Coletor de Auditoria`**, garantindo baixo acoplamento sem bloquear o tempo de resposta das operações clínicas:

![Fluxo Assíncrono de Auditoria Integrado](auditoria-sequencia.png)

---

## 4. Estrutura do Recurso `AuditEvent` e Minimização (LGPD)
Em cumprimento ao princípio da **minimização de dados (LGPD)** e às restrições das Seções 14.7 e 24.4 do `docs/pratica.md`, conteúdo clínico sensível **nunca** é gravado nos registros de auditoria. O registro armazena apenas metadados de rastreio e o resumo criptográfico (*hash* SHA-256) do recurso manipulado.

| Elemento FHIR | Descrição e Regra de Uso na Plataforma | Exemplo Sintético |
| :--- | :--- | :--- |
| **`type` / `subtype`** | Classificação do evento segundo terminologia DICOM/FHIR (`rest`, `login`, `security`). | `rest` / `read` |
| **`action`** | Código da operação executada (`C`, `R`, `U`, `D`, `E`). | `R` |
| **`recorded`** | Instante exato (UTC) em que o evento foi registrado pelo `Coletor de Auditoria`. | `2026-11-26T10:15:00Z` |
| **`outcome` / `outcomeDesc`** | Desfecho da operação (`0` = Sucesso, `4` = Falha menor, `8` = Falha grave). | `0` |
| **`purposeOfEvent`** | Propósito geral da atividade no nível do evento (Seção 6.4.3.6 — ex.: tratamento). | `TREAT` |
| **`agent.who` / `altId`** | Identificador do profissional/sistema solicitante e matrícula/usuário JWT. | `Practitioner/123` |
| **`agent.network.address`** | Endereço IP de origem da requisição. | `192.0.2.10` |
| **`agent.purposeOfUse`** | Motivo específico pelo qual aquele ator participou da operação (Seção 6.4.3.6). | `ETREAT` (Atendimento de urgência) |
| **`source.observer`** | Contêiner da plataforma que detectou e reportou o evento. | `Device/gateway-integracao-01` |
| **`entity.what` / `detail`** | Referência ao recurso afetado e hash SHA-256 para prova de integridade. | `Patient/789` / `sha256:a1b2c3...` |

---

## 5. Arquitetura Estrutural, Imutabilidade e Expurgo Semanal
A plataforma separa fisicamente o armazenamento assistencial das trilhas de auditoria, aplicando políticas de retenção distintas para cada base:

![Arquitetura de Auditoria e Particionamento Semanal](auditoria-do-sistema.png)

### Separação de Repositórios e Prazos Legais
* **`Servidor FHIR R4` (Dados Clínicos — 20 anos):** Aplica-se a **Lei nº 13.787/2018**, que exige a guarda de prontuários clínicos longitudinais por no mínimo 20 anos.
* **`Repositório de Auditoria` (Retenção Curta e Particionamento Semanal):** A lei dos 20 anos **não** se aplica a trilhas técnicas de auditoria. Adota-se o prazo mínimo legal de **6 meses previsto no Marco Civil da Internet (Lei nº 12.965/2014)** — ou prazo administrativo definido pela política institucional — respeitando o princípio de **limitação do armazenamento da LGPD**.

### Ciclo de Vida em Partições Semanais (*Drop Bucket*)
Como o **`Repositório de Auditoria`** opera em modo *append-only* com encadeamento criptográfico (*Merkle tree*, impedindo comandos `DELETE` individuais), o ciclo de vida dos logs é gerido em blocos semanais:

1. **Partições Semanais (`audit_YYYY_Www`):** A cada semana o sistema abre um novo *bucket* isolado (ex.: `audit_2026_W48`).
2. **Selamento Semanal:** Ao encerrar a semana, a partição passa para modo somente leitura (*read-only*).
3. **Expurgo Semanal (*Drop Bucket*):** Um *job* agendado verifica semanalmente as partições vencidas e executa a exclusão física do bloco inteiro no *storage*, cumprindo a LGPD **sem quebrar a integridade criptográfica das semanas posteriores**.
4. **Registro Auditável do Expurgo:** Ao descartar uma partição vencida, o serviço grava um novo `AuditEvent` (`action: E`) na partição ativa comprovando o descarte.

---

## 6. Registros de Decisão Arquitetural (ADR) e Pendências

### ADR-AUD-01: Armazenamento *Append-Only* Resistente à Alteração no `Repositório de Auditoria`
* **Contexto:** Conforme destacado na **Seção 14.10 do `docs/pratica.md`**, o recurso `AuditEvent` oferece rastreabilidade, mas não garante não repúdio isoladamente se armazenado em banco relacional comum sujeito a `UPDATE`/`DELETE` por administradores.
* **Alternativas Consideradas:**
  1. *Banco relacional convencional (PostgreSQL) com restrição lógica de permissões:* Simples de operar, mas vulnerável à alteração direta por usuários privilegiados de infraestrutura.
  2. *Armazenamento imutável append-only com verificação criptográfica (ex.: immudb) e particionamento semanal:* Impede alterações retroativas sem detecção e viabiliza o descarte periódico em conformidade com a LGPD.
* **Decisão:** Adotar o modelo **append-only com encadeamento criptográfico (Alternativa 2)** como referência arquitetural para o `Repositório de Auditoria`.
* **Consequências:** Garante prova de integridade dos registros auditáveis e permite expurgo seguro por bloco semanal (*Drop Bucket*), ao custo de exigir um contêiner de dados especializado além do banco relacional padrão.

### ADR-AUD-02: Coleta Assíncrona Desacoplada via `Coletor de Auditoria`
* **Contexto:** Os fluxos clínicos (`Gateway de Integração`, `Serviço de Documentos RNDS`, `Montador Efêmero de IPS`) não podem sofrer degradação de disponibilidade caso o repositório de auditoria passe por manutenção ou pico de carga.
* **Decisão:** Utilizar envio assíncrono via fila/buffer operacional no **`Coletor de Auditoria`** para operações padrão de leitura e escrita, mantendo confirmação síncrona apenas para alterações críticas de políticas de segurança.
* **Consequências:** Baixo acoplamento temporal entre serviços clínicos e auditoria, exigindo mecanismo de retentativa e entrega garantida (*at-least-once*) no buffer do coletor.

### ADR-AUD-03: Stack de Mensageria, Persistência e Contrato Padronizado de Eventos
* **Contexto:** Para garantir interoperabilidade interna entre os contêineres da plataforma (`Gateway de Integração`, `Serviço de Documentos RNDS`, `Coletor de Auditoria` e `Coletor de Telemetria`), é necessário fixar a tecnologia de transporte assíncrono, o motor de armazenamento imutável e o formato canônico das mensagens.
* **Decisão:**
  * **Persistência:** Adotar **`immudb`** como motor do `Repositório de Auditoria`, explorando sua estrutura nativa *append-only* baseada em *Merkle tree* e suporte a isolamento por bancos/partições semanais.
  * **Transporte Assíncrono:** Adotar **RabbitMQ** (com filas duráveis e confirmação explícita de consumo — *manual ACK*) como *buffer* operacional do `Coletor de Auditoria`.
  * **Contrato e Correlação:** Padronizar o payload de entrada no formato **JSON compatível com o recurso HL7 FHIR R4 `AuditEvent`** (Seção 6.4), exigindo a propagação obrigatória dos cabeçalhos **`X-Correlation-ID`** e **`traceparent`** (W3C Trace Context) em todas as chamadas internas.
* **Consequências:** Elimina ambiguidades de integração entre serviços, permite correlacionar trilhas de auditoria legal com traces técnicos de observabilidade e viabiliza a implementação imediata de provas de conceito sem dependência de escolhas tecnológicas em aberto.

### ADR-AUD-04: Política de Retenção e Ciclo de Vida Semanal (*Drop Bucket*)
* **Contexto:** O Marco Civil da Internet (Lei nº 12.965/2014) exige guarda mínima de 6 meses para registros de acesso a aplicações, enquanto a LGPD impõe a eliminação de dados pessoais após o término da finalidade de tratamento, vedando retenção indefinida sem justificativa.
* **Decisão:** Estabelecer o prazo padrão de retenção de **12 meses (52 semanas)** para as trilhas de auditoria operacional e de acesso no `Repositório de Auditoria`, com janela administrativa estendida de **24 meses (104 semanas)** exclusivamente para eventos críticos de segurança e alteração de políticas (`action: C/U/D` em configurações). O expurgo ocorre automaticamente toda semana por meio de descarte físico de partição vencida (*Drop Bucket*).
* **Consequências:** Atende com folga ao piso legal de 6 meses do Marco Civil, cobre um ciclo anual completo de auditoria institucional sem violar o princípio de limitação do armazenamento da LGPD e mantém o custo de armazenamento previsível e limitado.

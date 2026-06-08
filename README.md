# ☁️ AWS Solutions Architect – Associate (SAA-C03) · Guia de Estudo

![Status](https://img.shields.io/badge/Exame-APROVADO-2ea44f?style=for-the-badge)
![Certificação](https://img.shields.io/badge/AWS-Solutions%20Architect%20Associate-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Código](https://img.shields.io/badge/Exam%20Code-SAA--C03-232F3E?style=for-the-badge)
![Licença](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

> ✅ **Passei na SAA-C03!** Este repositório reúne o resumo de estudo que usei para a aprovação, organizado por categoria de serviço, com os pontos-chave de cada um, comparações entre serviços parecidos e o critério prático de **quando usar um ou outro**.

Se este material te ajudar, deixa uma ⭐ no repositório. Bons estudos e boa prova! 🚀

---

## 📋 Sobre o exame

| | |
|---|---|
| **Certificação** | AWS Certified Solutions Architect – Associate |
| **Código** | SAA-C03 |
| **Questões** | 65 (múltipla escolha e resposta múltipla) |
| **Duração** | 130 minutos |
| **Nota de aprovação** | 720 / 1000 |

### Domínios e pesos

| Domínio | Peso |
|---|---|
| Projetar arquiteturas seguras | 30% |
| Projetar arquiteturas resilientes / alta disponibilidade | 26% |
| Projetar arquiteturas de alto desempenho | 24% |
| Projetar arquiteturas com custo otimizado | 20% |

> 💡 **Versão visual:** há também uma versão deste guia em HTML, com layout completo e navegação — veja [`guia-saa-c03.html`](./guia-saa-c03.html). Basta abrir no navegador.

---

## 🧭 Como usar este guia

Leia a questão, identifique a **natureza do problema** (compute? armazenamento? desacoplamento? custo?) e depois aplique o critério de "quando usar um ou outro". A maioria das pegadinhas explora a confusão entre serviços parecidos cobertos aqui.

**Índice:**

1. [Compute](#1-compute)
2. [Storage](#2-storage)
3. [Banco de dados](#3-banco-de-dados)
4. [Rede, DNS e CDN](#4-rede-dns-e-cdn)
5. [Integração e mensageria](#5-integração-e-mensageria)
6. [Segurança e identidade](#6-segurança-e-identidade)
7. [Monitoramento, gestão e custo](#7-monitoramento-gestão-e-custo)
8. [Palavras-gatilho](#8-palavras-gatilho)

---

## 1. Compute

> **Eixo da decisão:** quanto controle você quer versus quanto gerenciamento quer evitar. Quanto mais à direita (EC2 → containers → Lambda), menos infraestrutura você administra e mais paga por uso real.

### EC2 — servidor virtual
VM completa com controle total de SO, rede e disco. A base de quase tudo.
- Famílias: **T** (burstable), **M** (geral), **C** (CPU), **R/X** (memória), **P/G** (GPU), **I** (I/O).
- Modelos de preço: **On-Demand**, **Reserved / Savings Plans** (1–3 anos), **Spot** (até 90% off, pode ser interrompido), **Dedicated Host** (licença BYOL / compliance).
- Placement groups: **cluster** (baixa latência), **spread** (HW separado), **partition** (big data).
- 🎯 **Na prova:** Spot para cargas tolerantes a falha / stateless e batch. Dedicated Host quando citar "licença por socket" ou "regulatório".

### Lambda — serverless / função
Roda código por evento, sem gerenciar servidor. Paga por invocação + duração.
- Limite de **15 min** por execução; até **10 GB** RAM; storage temporário em `/tmp`.
- Escala automática e quase instantânea; **cold start** mitigado por Provisioned Concurrency.
- Gatilhos: API Gateway, S3, DynamoDB Streams, SQS, EventBridge, etc.
- 🎯 **Na prova:** "event-driven", "sem servidor", "paga só pelo uso", tarefas curtas → Lambda. Acima de 15 min → Fargate/ECS.

### ECS / Fargate — containers
Orquestra contêineres Docker. ECS é o orquestrador AWS; Fargate é o modo sem servidor.
- **EC2 launch type:** você gerencia as instâncias (mais barato em escala constante).
- **Fargate launch type:** sem servidor, paga por vCPU/RAM da task.
- Integra com ALB, IAM roles por task e CloudWatch.
- 🎯 **Na prova:** containers sem gerenciar nós → Fargate. Já usa Docker e quer simplicidade AWS-native → ECS.

### EKS — Kubernetes gerenciado
Kubernetes gerenciado pela AWS, para quem já investiu no ecossistema K8s.
- Compatível com ferramentas/manifests K8s padrão (portabilidade multi-cloud).
- Roda sobre EC2 ou Fargate.
- 🎯 **Na prova:** a palavra "Kubernetes" ou "portável entre clouds" aponta para EKS.

### Elastic Beanstalk — PaaS
Sobe o app (Java, .NET, Node, Python…) e a AWS provisiona EC2, ELB e Auto Scaling por baixo.
- Você ainda enxerga os recursos criados, mas não os gerencia manualmente.
- 🎯 **Na prova:** "deploy rápido de aplicação web sem gerenciar infra, mas mantendo controle" → Beanstalk.

### Auto Scaling Group (ASG) — elasticidade
Adiciona/remove instâncias EC2 conforme demanda, mantendo min/desired/max.
- Políticas: **target tracking** (ex.: CPU 60%), **step**, **scheduled**, **predictive**.
- Distribui por múltiplas AZs → base de alta disponibilidade.
- 🎯 **Na prova:** "escalar automaticamente" + EC2 + HA ≈ ASG + ELB em múltiplas AZs.

### ⚖️ Quando usar um ou outro

| Opção A | vs | Opção B |
|---|:---:|---|
| **Lambda** — eventos curtos (<15 min), tráfego esporádico, custo zero ocioso | vs | **Fargate/ECS** — processos longos, contêineres existentes, controle de runtime |
| **ECS** — orquestração simples, AWS-native | vs | **EKS** — já usa Kubernetes ou precisa de portabilidade |
| **Beanstalk** — deploy de app vendo/ajustando a infra | vs | **Lambda** — abstração total, arquitetura por eventos |

---

## 2. Storage

> **Três naturezas distintas:** **objeto** (S3, internet-scale), **bloco** (EBS, disco de uma instância) e **arquivo** (EFS/FSx, compartilhado em rede). Confundir essas naturezas é o erro mais comum.

### S3 — object storage
Armazenamento de objetos virtualmente ilimitado, 11 noves de durabilidade.
- Classes: **Standard**, **Standard-IA**, **One Zone-IA**, **Intelligent-Tiering**, **Glacier Instant / Flexible / Deep Archive**.
- **Lifecycle policies** movem objetos entre classes automaticamente.
- Segurança: bucket policy, IAM, ACL, **Block Public Access**, criptografia SSE-S3/SSE-KMS.
- Recursos: versioning, replication (CRR/SRR), Object Lock (WORM), Transfer Acceleration.
- 🎯 **Na prova:** Intelligent-Tiering quando o acesso é "desconhecido/variável". One Zone-IA quando "dados recriáveis e custo importa".

### EBS — block storage
Volume de bloco anexado a **uma** EC2 (como um HD). Persiste após desligar a instância.
- Tipos: **gp3/gp2** (SSD geral), **io1/io2** (SSD alta IOPS), **st1** (HDD throughput), **sc1** (HDD frio).
- Preso a **uma AZ**; snapshots vão para o S3 e permitem recriar em outra AZ.
- **Multi-Attach** (io1/io2) permite anexar a poucas instâncias na mesma AZ.
- 🎯 **Na prova:** "banco precisa de IOPS provisionadas e consistentes" → io2. "Disco de boot/uso geral barato" → gp3.

### EFS — file (NFS, Linux)
Sistema de arquivos NFS compartilhado por **muitas** EC2 ao mesmo tempo, multi-AZ.
- Elástico: cresce/encolhe sozinho, paga pelo que usa.
- Apenas **Linux**; classes Standard e IA com lifecycle.
- 🎯 **Na prova:** "vários servidores Linux compartilhando os mesmos arquivos" = EFS (EBS não compartilha entre AZs).

### FSx — file especializado
Sistemas de arquivo gerenciados de terceiros para casos específicos.
- **FSx for Windows:** SMB, Active Directory — apps Windows.
- **FSx for Lustre:** HPC, ML, alto throughput, integra com S3.
- Também NetApp ONTAP e OpenZFS.
- 🎯 **Na prova:** "Windows/SMB" → FSx for Windows. "HPC / computação de alto desempenho" → FSx for Lustre.

### Storage Gateway — híbrido on-premises ↔ AWS
Ponte entre datacenter local e armazenamento na AWS, com cache local.
- **File Gateway** (NFS/SMB → S3), **Volume Gateway** (iSCSI → EBS snapshots), **Tape Gateway** (substitui fitas físicas → Glacier).
- 🎯 **Na prova:** "on-premises quer estender/migrar storage para a nuvem mantendo acesso local" → Storage Gateway.

### Comparativo S3 × EBS × EFS

| Critério | S3 | EBS | EFS |
|---|---|---|---|
| **Tipo** | Objeto | Bloco | Arquivo (NFS) |
| **Acesso** | HTTP/API, global | 1 instância (mesma AZ) | Muitas instâncias, multi-AZ |
| **Escala** | Ilimitada | Definida (até 64 TiB) | Elástica automática |
| **Caso típico** | Sites, backup, data lake | Disco de VM, BD | CMS, home dirs, dados compartilhados |

---

## 3. Banco de dados

> **Primeira pergunta:** o dado é **relacional** (joins, transações) ou não? Depois: precisa de escala extrema e latência fixa (DynamoDB) ou de SQL tradicional (RDS/Aurora)?

### RDS — relacional gerenciado
MySQL, PostgreSQL, MariaDB, Oracle, SQL Server gerenciados (patches, backup, failover).
- **Multi-AZ** = alta disponibilidade (standby síncrono, failover automático). **Não** escala leitura.
- **Read Replicas** = escala de leitura (assíncrono); podem ser cross-region.
- Backups automáticos + snapshots manuais; criptografia com KMS.
- 🎯 **Na prova:** Multi-AZ → disponibilidade/DR. Read Replica → desempenho de leitura. **Não confunda os dois.**

### Aurora — relacional cloud-native
Compatível com MySQL/PostgreSQL, até 5x mais rápido, storage auto-escalável.
- 6 cópias dos dados em 3 AZs; até **15 read replicas**.
- **Aurora Serverless** escala capacidade automaticamente (cargas intermitentes).
- **Global Database:** replicação cross-region <1s para DR.
- 🎯 **Na prova:** "compatível com MySQL/Postgres mas com mais performance e HA" → Aurora. Carga imprevisível → Aurora Serverless.

### DynamoDB — NoSQL key-value
NoSQL serverless, latência de milissegundos em qualquer escala.
- Sem servidor; capacidade **On-Demand** ou **Provisioned** (com auto scaling).
- **DAX** = cache em memória (microssegundos). **Streams** = gatilho de mudanças.
- **Global Tables** = multi-região ativo-ativo.
- 🎯 **Na prova:** "serverless", "milissegundos em escala massiva", "esquema flexível" → DynamoDB. Cache de leitura extrema → DAX.

### ElastiCache — cache in-memory
Redis ou Memcached gerenciados — tira carga do banco e acelera leitura.
- **Redis:** persistência, replicação, HA, pub/sub, estruturas ricas.
- **Memcached:** simples, multi-thread, sem persistência.
- Usos: session store, leaderboard, cache de queries.
- 🎯 **Na prova:** "reduzir latência/carga de leitura do BD" → ElastiCache. HA/persistência → Redis; só cache simples → Memcached.

### Redshift — data warehouse (OLAP)
Análise de petabytes com SQL — colunar, para BI e relatórios.
- Otimizado para **OLAP** (agregações), não para transações.
- **Redshift Spectrum** consulta direto no S3.
- 🎯 **Na prova:** "data warehouse", "análise/BI de grandes volumes", "SQL analítico" → Redshift.

### Especializados
- **Neptune:** grafos (redes sociais, fraude, recomendação).
- **DocumentDB:** compatível com MongoDB.
- **Timestream:** séries temporais (IoT). **QLDB:** ledger imutável.
- 🎯 **Na prova:** "grafo/relacionamentos" → Neptune; "MongoDB" → DocumentDB; "série temporal/IoT" → Timestream.

### ⚖️ Quando usar um ou outro

| Opção A | vs | Opção B |
|---|:---:|---|
| **RDS/Aurora** — relacional, joins, ACID, SQL | vs | **DynamoDB** — escala massiva, latência fixa em ms, serverless |
| **RDS Multi-AZ** — disponibilidade e failover (standby não lê) | vs | **RDS Read Replica** — escalar leitura (réplica assíncrona) |
| **RDS/Aurora (OLTP)** — transações do dia a dia | vs | **Redshift (OLAP)** — consultas analíticas sobre histórico |

---

## 4. Rede, DNS e CDN

> A **VPC** é o seu datacenter virtual. Em volta dela giram balanceadores (distribuir tráfego), Route 53 (DNS), CloudFront (cache de borda) e as opções de conexão com o mundo externo / on-premises.

### VPC e componentes
Rede virtual privada onde os recursos vivem. Sub-redes públicas/privadas em AZs.
- **Security Group:** firewall **stateful** da instância (só regras allow).
- **NACL:** firewall **stateless** da sub-rede (allow + deny, ordenado).
- **IGW** (internet), **NAT Gateway** (saída de sub-rede privada), **VPC Endpoints** (acesso privado a S3/DynamoDB e demais serviços sem internet).
- **VPC Peering** (1:1, não transitivo) e **Transit Gateway** (hub central de muitas VPCs).
- 🎯 **Na prova:** "acessar S3 sem internet" → Gateway Endpoint. "conectar dezenas de VPCs" → Transit Gateway. SG é stateful; NACL é stateless.

### Elastic Load Balancing (ELB)
Distribui requisições entre alvos em várias AZs, com health checks.
- **ALB** (camada 7, HTTP/S): roteamento por path/host, WebSocket, containers.
- **NLB** (camada 4, TCP/UDP): ultra performance, IP estático, baixíssima latência.
- **GWLB:** appliances de segurança de terceiros.
- 🎯 **Na prova:** "roteamento HTTP por URL/host" → ALB. "milhões de req, IP fixo, TCP, latência mínima" → NLB.

### Route 53 — DNS gerenciado
DNS com health checks e políticas de roteamento inteligentes.
- Políticas: **Simple**, **Weighted**, **Latency**, **Failover**, **Geolocation**, **Geoproximity**, **Multivalue**.
- **Alias record** aponta gratuitamente para recursos AWS (ELB, CloudFront, S3).
- 🎯 **Na prova:** "região mais próxima" → Latency. "ativo/passivo com DR" → Failover. "% de tráfego / canary" → Weighted.

### CloudFront — CDN de borda
Rede de cache global que serve conteúdo perto do usuário, reduzindo latência.
- Origens: S3, ALB, EC2 ou qualquer HTTP.
- Integra **WAF**, **Shield**, HTTPS/TLS e **OAC** para proteger origem S3.
- Lambda@Edge / CloudFront Functions para lógica na borda.
- 🎯 **Na prova:** "conteúdo estático/global com baixa latência" ou "proteger contra DDoS na borda" → CloudFront (+ WAF/Shield).

### Global Accelerator — aceleração de rede
Usa a rede backbone da AWS e 2 IPs anycast para acelerar tráfego TCP/UDP global.
- Para **aplicações** (não cache de conteúdo); melhora latência e failover regional.
- Ideal para jogos, VoIP, APIs globais.
- 🎯 **Na prova:** CloudFront = conteúdo cacheável (HTTP). Global Accelerator = tráfego de aplicação (TCP/UDP, IP fixo, não-cacheável).

### Direct Connect / VPN — conexão híbrida
Liga o datacenter on-premises à AWS.
- **Site-to-Site VPN:** rápida de configurar, trafega pela internet (criptografada).
- **Direct Connect:** link físico dedicado — consistente, baixa latência, sem internet (leva semanas para provisionar).
- 🎯 **Na prova:** "conexão consistente/dedicada/alta banda" → Direct Connect. "rápido/barato/temporário" → VPN. DR de DX → VPN como backup.

---

## 5. Integração e mensageria

> **Princípio de arquitetura resiliente:** componentes não falam direto entre si, falam por uma fila ou tópico. Se um cai, a mensagem espera — nada se perde.

### SQS — fila de mensagens
Fila gerenciada: um produtor enfileira, um consumidor processa (pull).
- **Standard:** throughput ilimitado, ordem "best-effort", possível duplicar.
- **FIFO:** ordem garantida e exactly-once (throughput menor).
- **DLQ** isola mensagens que falham repetidamente; visibility timeout evita reprocesso.
- 🎯 **Na prova:** "desacoplar produtor/consumidor", "absorver picos", "processar quando puder" → SQS. Ordem estrita → FIFO.

### SNS — pub/sub e notificações
Publica uma mensagem e entrega a **vários** assinantes (push): SQS, Lambda, e-mail, HTTP, SMS.
- Padrão **fan-out:** SNS → várias filas SQS de uma vez.
- Também FIFO; filtragem por atributos de mensagem.
- 🎯 **Na prova:** "uma mensagem para vários destinos" / "notificar múltiplos sistemas" → SNS. SNS + SQS = fan-out clássico.

### EventBridge — event bus
Barramento de eventos que roteia por regras, integra SaaS e tem schema registry.
- Mais rico que SNS para roteamento e integração de terceiros.
- **Scheduler** substitui cron (tarefas agendadas).
- 🎯 **Na prova:** "rotear eventos com filtros complexos", "integrar SaaS", "agendar tarefas" → EventBridge.

### Step Functions — orquestração
Coordena múltiplas Lambdas/serviços em um fluxo de trabalho visual com estados.
- Controla sequência, paralelismo, retries e tratamento de erro.
- 🎯 **Na prova:** "orquestrar várias funções/etapas com lógica e retry" → Step Functions (não encadeie Lambdas na mão).

### API Gateway — front-door de APIs
Cria, publica e protege APIs REST/HTTP/WebSocket gerenciadas.
- Throttling, autorização (IAM, Cognito, Lambda authorizer), cache, versionamento.
- Casa naturalmente com Lambda em arquitetura serverless.
- 🎯 **Na prova:** "expor API serverless segura e escalável" → API Gateway + Lambda.

### Kinesis — streaming de dados
Ingestão de dados em tempo real e alto volume (logs, cliques, IoT, telemetria).
- **Data Streams:** streaming em tempo real, múltiplos consumidores, replay.
- **Firehose:** entrega quase em tempo real direto a S3/Redshift/OpenSearch.
- 🎯 **Na prova:** "streaming em tempo real / analytics de fluxo / replay" → Kinesis. Carregar stream em destino sem código → Firehose. (SQS é fila, não streaming.)

### ⚖️ Quando usar um ou outro

| Opção A | vs | Opção B |
|---|:---:|---|
| **SQS** — 1 mensagem → 1 consumidor (pull) | vs | **SNS** — 1 mensagem → N assinantes (push) |
| **SQS/SNS** — mensagens discretas, consumidas e apagadas | vs | **Kinesis** — fluxo contínuo, ordenado, com replay |
| **SNS** — pub/sub simples e barato | vs | **EventBridge** — regras ricas, SaaS e agendamento |

---

## 6. Segurança e identidade

> O domínio de **maior peso** na prova (30%). Tudo gira em torno de IAM (quem pode o quê), criptografia (KMS) e proteção de perímetro (WAF, Shield). Princípio recorrente: **menor privilégio** e **roles em vez de chaves fixas**.

### IAM — identidade e acesso
Controla autenticação e autorização: usuários, grupos, roles e políticas JSON.
- **Roles** dão permissões temporárias a serviços (EC2, Lambda) — nunca grave chaves no código.
- Políticas seguem **menor privilégio**; deny explícito sempre vence.
- **IAM Identity Center** (SSO) e **federação** para acesso corporativo.
- 🎯 **Na prova:** "EC2/Lambda precisa acessar S3" → IAM Role (não access keys). "acesso entre contas" → role com trust policy.

### KMS — criptografia de chaves
Cria e gerencia chaves de criptografia, integrado à maioria dos serviços.
- Chaves gerenciadas pela AWS ou pelo cliente (CMK); rotação automática.
- **CloudHSM** quando exige módulo dedicado / FIPS 140-2 Nível 3.
- 🎯 **Na prova:** "criptografar em repouso com controle de chaves" → KMS. "HSM dedicado / compliance rígido" → CloudHSM.

### WAF e Shield — proteção de borda
WAF filtra ataques de camada 7; Shield protege contra DDoS.
- **WAF:** bloqueia SQLi, XSS, rate limiting, geo-block (no CloudFront/ALB/API GW).
- **Shield Standard** grátis; **Shield Advanced** para DDoS L3/L4/L7 e suporte dedicado.
- 🎯 **Na prova:** "bloquear SQL injection/XSS/IPs" → WAF. "proteção avançada contra DDoS" → Shield Advanced.

### Secrets Manager — segredos
Armazena e **rotaciona automaticamente** credenciais, chaves de API e senhas de BD.
- Rotação nativa integrada ao RDS.
- Alternativa mais barata sem rotação: **SSM Parameter Store** (SecureString).
- 🎯 **Na prova:** "rotação automática de senha de BD" → Secrets Manager. "guardar config/segredo simples e barato" → Parameter Store.

### Cognito — identidade de app
Login e cadastro para usuários de aplicações web/mobile.
- **User Pools:** diretório de usuários (login, MFA, social).
- **Identity Pools:** troca o login por credenciais AWS temporárias.
- 🎯 **Na prova:** "autenticar usuários finais de um app" → Cognito (IAM é para acesso à conta AWS, não usuários de app).

### Detecção e auditoria
- **CloudTrail:** audita chamadas de API (quem fez o quê).
- **GuardDuty:** detecção de ameaças por ML. **Inspector:** vulnerabilidades.
- **Config:** conformidade da configuração. **Macie:** dados sensíveis em S3.
- 🎯 **Na prova:** "quem chamou a API/auditoria" → CloudTrail. "detectar atividade maliciosa" → GuardDuty. "achar PII no S3" → Macie.

---

## 7. Monitoramento, gestão e custo

### CloudWatch — métricas, logs, alarmes
Coleta métricas e logs, dispara alarmes e aciona ações (ex.: scaling).
- Alarmes → SNS, Auto Scaling ou ações automáticas.
- **Logs**, **Dashboards** e **Events** (hoje EventBridge) para automação.
- 🎯 **Na prova:** "monitorar performance / alarme de CPU / centralizar logs" → CloudWatch. Diferente de CloudTrail (auditoria de API).

### Organizations — multi-conta
Gerencia várias contas AWS de forma central, com cobrança consolidada.
- **SCPs** (Service Control Policies) impõem limites máximos de permissão por conta/OU.
- **Control Tower** automatiza landing zone com boas práticas.
- 🎯 **Na prova:** "restringir o que contas podem fazer, de forma central" → SCP. "billing consolidado / governar várias contas" → Organizations.

### CloudFormation — infra como código
Provisiona infra de forma declarativa e repetível por templates (YAML/JSON).
- Stacks versionáveis, reproduzíveis e fáceis de remover por completo.
- Base de ambientes idênticos (dev/prod) e DR.
- 🎯 **Na prova:** "provisionar infra de forma repetível/automatizada" → CloudFormation (IaC nativo).

### Gestão de custo (FinOps)
- **Cost Explorer:** analisa e prevê gastos. **Budgets:** alertas de orçamento.
- **Savings Plans / Reserved** economizam em uso constante; **Spot** em cargas flexíveis.
- **S3 Intelligent-Tiering** e lifecycle otimizam armazenamento.
- 🎯 **Na prova:** "alertar quando o gasto passar de X" → Budgets. "reduzir custo de carga estável 24/7" → Savings Plans/Reserved.

### Estratégias de DR (recuperação de desastre)
Trade-off entre custo e tempo de recuperação (RTO/RPO).
- **Backup & Restore** (barato, lento) → **Pilot Light** → **Warm Standby** → **Multi-Site Active-Active** (caro, RTO≈0).
- RTO = quanto tempo até voltar; RPO = quanto dado posso perder.
- 🎯 **Na prova:** "menor custo e tolera downtime" → Backup & Restore. "RTO/RPO próximos de zero" → Active-Active/Multi-Site.

### Migração
- **DMS:** migra bancos (inclusive entre engines com SCT).
- **DataSync:** transfere arquivos on-prem ↔ AWS. **Snowball:** petabytes offline (dispositivo físico).
- 🎯 **Na prova:** "migrar BD com mínimo downtime" → DMS. "PB de dados com internet ruim" → Snowball. "sincronizar arquivos recorrente" → DataSync.

---

## 8. Palavras-gatilho

> O atalho mental: boa parte das questões se resolve reconhecendo o gatilho. Estes pares eliminam alternativas rapidamente.

| Leu isto na questão… | → pense nisto |
|---|---|
| "serverless / paga pelo uso / event-driven" | Lambda + API Gateway + DynamoDB |
| "desacoplar / absorver pico / fila" | SQS |
| "notificar vários sistemas / fan-out" | SNS (+ SQS) |
| "streaming em tempo real / replay" | Kinesis |
| "alta disponibilidade do RDS / failover" | RDS Multi-AZ |
| "escalar leitura do banco" | Read Replicas / ElastiCache |
| "latência de ms em escala massiva / NoSQL" | DynamoDB |
| "data warehouse / BI / analítico" | Redshift |
| "vários Linux compartilhando arquivos" | EFS |
| "Windows / SMB compartilhado" | FSx for Windows |
| "arquivar barato / acesso raro" | S3 Glacier (Deep Archive) |
| "padrão de acesso desconhecido" | S3 Intelligent-Tiering |
| "conteúdo estático global / baixa latência" | CloudFront |
| "acelerar app TCP/UDP / IP fixo global" | Global Accelerator |
| "roteamento HTTP por path/host" | ALB |
| "milhões de conexões / TCP / IP estático" | NLB |
| "link dedicado consistente on-prem" | Direct Connect |
| "acessar S3 sem internet pública" | VPC Gateway Endpoint |
| "EC2/Lambda acessa outro serviço AWS" | IAM Role |
| "rotação automática de senha de BD" | Secrets Manager |
| "bloquear SQLi / XSS / IPs maliciosos" | WAF |
| "quem chamou a API / auditoria" | CloudTrail |
| "detectar ameaça / anomalia" | GuardDuty |
| "restringir contas centralmente" | SCP (Organizations) |
| "PB de dados offline para a nuvem" | Snowball |
| "migrar banco com mínimo downtime" | DMS |
| "cargas tolerantes a falha / batch barato" | EC2 Spot |
| "orquestrar várias etapas com retry" | Step Functions |

---

## 📚 Recursos oficiais

- [Página oficial da certificação (AWS)](https://aws.amazon.com/certification/certified-solutions-architect-associate/)
- [Guia do exame SAA-C03 (PDF)](https://d1.awsstatic.com/training-and-certification/docs-sa-assoc/AWS-Certified-Solutions-Architect-Associate_Exam-Guide.pdf)
- [AWS Skill Builder](https://skillbuilder.aws/)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)

---

## ⚠️ Aviso

Material de estudo **independente**, baseado nos domínios oficiais do exame AWS Certified Solutions Architect – Associate (SAA-C03). **Não é material oficial da AWS.** Detalhes de limites, preços e nomes de serviços mudam com o tempo — sempre confira a [documentação oficial da AWS](https://docs.aws.amazon.com/) antes da prova.

## 📄 Licença

Distribuído sob a licença MIT. Veja [`LICENSE`](./LICENSE) para mais informações.

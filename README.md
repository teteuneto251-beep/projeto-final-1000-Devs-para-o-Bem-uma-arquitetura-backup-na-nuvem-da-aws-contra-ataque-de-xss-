
<!-- BANNER FUTURISTA ANIMADO -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=800&size=26&duration=3000&pause=1000&color=00F0FF&center=true&vCenter=true&multiline=true&repeat=true&width=900&height=110&lines=AWS+HOSPITAL+RESILIENCE+%7C+CYBER+COMMAND;DEFESA+EM+PROFUNDIDADE+%26+RESPOSTA+A+RANSOMWARE" alt="Banner Futurista" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-OPERACIONAL_%2F_BLINDADO-00FF88?style=for-the-badge&logo=statuspage&logoColor=black" />
  <img src="https://img.shields.io/badge/CLOUD-AWS_SERVERLESS_(us--east--1)-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/SECURITY-ZERO_TRUST_%7C_WORM_LOCK-00F0FF?style=for-the-badge&logo=shield&logoColor=black" />
  <img src="https://img.shields.io/badge/COMPLIANCE-LGPD_%7C_NIST_800--61_%7C_ISO_22301-8A2BE2?style=for-the-badge&logo=securityscorecard&logoColor=white" />
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">
</p>

> **`[SYSTEM TELEMETRY // SAÚDE VIDA DIAGNÓSTICOS - AGENDMED PRO]`**
> Arquitetura de missão crítica **100% Serverless** projetada para contenção imediata de vetores de borda (**XSS / SQLi**) e recuperação imutável contra **Ransomware** com **RPO ≤ 2h**, **RTO ≤ 2h15** e **Custo de Resgate = R$ 0,00**.

---

## ⚡ 01. ACESSO RÁPIDO AOS AMBIENTES & SIMULAÇÕES

| Módulo / Artefato | Canal de Acesso | Descrição Operacional |
| :--- | :--- | :--- |
| 🎥 **Simulação Prática (Vídeo)** | [Assistir no YouTube Shorts](https://youtube.com/shorts/I_ovbd_9rY) | Fluxo completo: Ataque XSS → Bloqueio WAF (403) → Ransomware (503) → Recovery WORM |
| 🌐 **Protótipo Interativo (Web)** | [Acessar Hospital Aurora](https://hospital-aurora-daboasaude.netlify.app/) | Simulador de transição de estados (`Normal` → `Sob Ataque` → `Restaurado`) |
| 📊 **Deck Executivo (Slides)** | [Visualizar no Canva](https://canva.link/02r07eltvi0afa3) | Apresentação tática do Bootcamp Cybersecurity (SoulCode + J&J + Albert Einstein) |

---


📸 Evidências Visuais do Sistema
> Nota: Salve as capturas de tela na pasta docs/images/ do repositório para renderização automática.
> 
| Diagrama de Arquitetura AWS | Portal Operacional (Íntegro) | Cenário Ransomware (Erro 503) |
|---|---|---|
|  |  |  |
🛡️ 03. CAMADAS DE DEFESA EM PROFUNDIDADE
🔹 Camada 1 — Entrada, Borda e Filtragem Ativa
 * Amazon Route 53 & CloudFront: Roteamento DNS resiliente e entrega de conteúdo em baixa latência.
 * AWS WAF (CrossSiteScripting_HEADER): Inspeção profunda de cabeçalhos HTTP (como User-Agent) e payloads, neutralizando injeções de XSS e SQL Injection na borda com retorno imediato HTTP 403 Forbidden.
 * AWS Shield: Mitigação automática e contínua contra ataques DDoS nas camadas 3, 4 e 7.
🔹 Camada 2 — Aplicação Serverless & Identidade Independente
 * Amazon API Gateway & AWS Lambda: Execução 100% serverless (zero instâncias EC2), eliminando superfície de ataque de sistema operacional e escalando sob demanda dentro de uma VPC Privada.
 * Amazon Cognito (MFA) & IAM Roles: Autenticação multifator totalmente segregada do Active Directory (AD) local, aplicando o Princípio do Menor Privilégio.
🔹 Camada 3 — Automação Documental com Inteligência Artificial
 * Amazon S3 + Amazon Textract: Ingestão de pedidos médicos e prontuários em PDF com extração óptica automatizada (OCR).
 * Amazon Bedrock + Amazon DynamoDB: Classificação inteligente das informações clínicas e persistência NoSQL em JSON de altíssima disponibilidade (sem decisão clínica autônoma).
🔹 Camada 4 — Observabilidade, Auditoria & Criptografia
 * Amazon GuardDuty: Detecção inteligente de anomalias e ameaças em tempo real.
 * Amazon CloudWatch & AWS CloudTrail: Telemetria operacional e trilha de auditoria forense imutável de todas as chamadas de API.
 * AWS KMS: Gestão centralizada e rotação automática de chaves criptográficas em trânsito e em repouso.
🔹 Camada 5 — Cofre Imutável WORM & Isolamento Cross-Account
 * AWS Backup + Vault Lock + S3 Object Lock: Retenção imutável WORM (Write Once, Read Many) em modo Compliance — impede alteração ou exclusão até mesmo pelo usuário root ou administradores comprometidos.
 * Cross-Account & Cross-Region + S3 Glacier: Replicação lógica isolada em conta secundária offline e outra região geográfica.
🎯 04. MÉTRICAS DE CONTINUIDADE & ONDAS DE RETOMADA (T0 = 08h00)
[08h00 T0] Incident Detected (SEV-1) ──► [08h30] Manual Contingency Active (30 min)
                                              │
[06h00 RPO] Clean Immutable Snapshot ─────────┼──► [09h30] Wave 1: Identity & Network
                                              │
                                              └──► [10h15] Wave 2: Priority Agenda (RTO 2h15)

| Onda / Fase | Escopo Operacional | Meta desde T0 | Marco Simulado | Critério de Aceite |
|---|---|---|---|---|
| Contingência Manual | Triagem clínica (Grupo A: Oncologia/Urgência; Grupo B: Eletivos) + Kit Offline | ≤ 30 min | 08h30 | Triagem ativa, formulários pré-numerados e agenda única |
| Onda 1 — Core & IAM | Cognito MFA, IAM Roles, VPC Privada, DNS/DHCP e monitoramento | ≤ 1h30 | 09h30 | Domínio antigo isolado, credenciais rotacionadas e logs ativos |
| Onda 2 — Agenda Crítica | Reimplantação Serverless do AgendMed Pro e consulta prioritária de laudos | ≤ 2h15 (RTO) | 10h15 | Smoke tests aprovados + Parecer CSIRT e Direção Clínica |
| Onda 3 — Clínico | Integração segura com PACS, RIS e Prontuário Eletrônico | ≤ 12h | 20h00 | Integridade dos equipamentos e canais criptografados validados |
| Onda 4 — Retaguarda | Faturamento, relatórios administrativos e módulos não prioritários | ≤ 24h | 08h00 (D+1) | Reconciliação idempotente concluída sem duplicidades |
| Ponto de Recuperação | Cópias íntegras de DynamoDB e S3 no cofre segregado | ≤ 2h (RPO) | 06h00 | Validação criptográfica SHA-256 e varredura YARA no Clean Room |
🚨 05. MATRIZ DE RISCOS & CONTROLE DE PORTAS DE REDE
Matriz de Priorização (Probabilidade × Impacto)
| ID | Vetor de Risco | P | I | Score | Severidade | Contramedida Arquitetural |
|---|---|---|---|---|---|---|
| R01 | Paralisação do agendamento prioritário | 5 | 5 | 25 | 🔴 CRÍTICO | Contingência manual em 30 min + Triagem clínica Grupo A/B |
| R02 | Propagação lateral e abuso de credenciais | 4 | 5 | 20 | 🔴 CRÍTICO | Isolamento EDR, bloqueio SMB/RDP/WinRM e novo IAM/Cognito |
| R03 | Sequestro ou corrupção de backups | 4 | 5 | 20 | 🔴 CRÍTICO | AWS Backup Vault Lock + S3 Object Lock (WORM) Cross-Account |
| R04 | Reinfecção ou inconsistência na base | 3 | 5 | 15 | 🟠 ALTO | Reconstrução em Clean Room, hashes SHA-256 e reconciliação idempotente |
| R05 | Exposição de dados sensíveis (LGPD) | 3 | 5 | 15 | 🟠 ALTO | Cadeia de custódia forense e protocolo ANPD (Res. CD nº 15/2024) |
Hardening de Protocolos e Portas Monitoradas
| Porta / Protocolo | Serviço | Ação no Plano de Contenção |
|---|---|---|
| TCP 445 | SMB (Server Message Block) | Bloqueio imediato nos firewalls internos para conter movimentação lateral do ransomware |
| TCP/UDP 3389 | RDP (Remote Desktop Protocol) | Bloqueio entre VLANs e suspensão de VPNs sem MFA/FIDO2 |
| TCP 5985 / 5986 | WinRM (Windows Remote Mgmt) | Bloqueio preventivo contra execução remota de scripts PowerShell |
| TCP 80 / 443 | HTTP / HTTPS (TLS 1.3) | Inspeção ativa na borda via AWS WAF + CloudFront contra XSS, SQLi e tráfego C2 |
| TCP/UDP 88, 389, 636 | Kerberos / LDAP / LDAPS | Isolamento do Active Directory local comprometido (sem confiança cruzada com AWS) |
| TCP 1433, 3306, 5432 | SQL Server / MySQL / PostgreSQL | Microssegmentação estrita e migração controlada para Amazon DynamoDB |
🎬 06. ROTEIRO DA DEMONSTRAÇÃO PRÁTICA (TIMELINE DO VÍDEO)
 * [00:00 - 01:22] Operação Normal & Exploração XSS: Navegação no portal da Saúde Vida Diagnósticos e simulação de injeção de script malicioso no cabeçalho User-Agent, gerando botão falso de captura de credenciais.
 * [01:23 - 01:55] Mitigação na Borda (AWS WAF): Ativação da Camada 1 (CloudFront + WAF), interceptando o payload malicioso e retornando HTTP 403 Forbidden.
 * [01:56 - 02:36] Incidente Ransomware & Sala de Crise: Bloqueio dos servidores locais às 08h00 (HTTP 503 + nota de resgate de 15 BTC), acionamento do CSIRT fora de banda, isolamento de rede e contingência clínica.
 * [02:37 - 03:18] Recuperação Imutável (Clean Room): Validação SHA-256 no cofre Cross-Account, restauração do DynamoDB/S3 (ponto 06h00) e retomada 100% funcional sem pagamento de resgate.
⚖️ 07. CONFORMIDADE REGULATÓRIA & FRAMEWORKS
 * LGPD (Lei nº 13.709/2018) & ANPD (Resolução CD nº 15/2024): Protocolo formal de avaliação de risco aos titulares de dados sensíveis de saúde, comunicação regulatória em até 3 dias úteis (quando aplicável) e retenção auditável de registros por no mínimo 5 anos.
 * NIST SP 800-61 Rev. 3 & NIST IR 8374 Rev. 1: Estruturação completa de preparação, detecção, contenção, erradicação e recuperação contra ransomware.
 * NIST SP 800-184, ISO 22301:2019 & ISO/IEC 27035-1:2023: Gestão de continuidade de negócios em saúde, critérios de aceite técnico-clínico e classificação de crise SEV-1.
👨‍💻 08. EQUIPE & CRÉDITOS DO PROJETO
Projeto desenvolvido como entrega final do Bootcamp de Cybersecurity — Turma Aceleração Cybersecurity promovido por SoulCode Academy, Johnson & Johnson e Hospital Israelita Albert Einstein (Tema 03: Resposta a Ransomware e Continuidade Operacional).
| Integrante | Papel na Apresentação & Entrega |
|---|---|
| Larissa Cerqueira | Host, Abertura e Contextualização Institucional |
| Isabelly Oliveira | Arquitetura Técnica e Conceitos de Defesa |
| Rodrigo C. Feijó | Diagnóstico de Ativos e Matriz de Riscos |
| José Matheus | Simulação Prática, Arquitetura AWS & Contingência |
| Arthur Teixeira | Protocolos de Contenção, Forense e Mitigação |
| Oliver Prado | Consolidação do Relatório Técnico e Métricas (RTO/RPO) |
<p align="center">
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">
</p>
<p align="center">
<sub><b>AWS Hospital Resilience // Saúde Vida Diagnósticos — Cenário Educacional Fictício (2026)</b></sub>
</p>
<!-- BANNER FUTURISTA ANIMADO -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=800&size=26&duration=3000&pause=1000&color=00F0FF&center=true&vCenter=true&multiline=true&repeat=true&width=900&height=110&lines=AWS+HOSPITAL+RESILIENCE+%7C+CYBER+COMMAND;DEFESA+EM+PROFUNDIDADE+%26+RESPOSTA+A+RANSOMWARE" alt="Banner Futurista" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/STATUS-OPERACIONAL_%2F_BLINDADO-00FF88?style=for-the-badge&logo=statuspage&logoColor=black" />
  <img src="https://img.shields.io/badge/CLOUD-AWS_SERVERLESS_(us--east--1)-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" />
  <img src="https://img.shields.io/badge/SECURITY-ZERO_TRUST_%7C_WORM_LOCK-00F0FF?style=for-the-badge&logo=shield&logoColor=black" />
  <img src="https://img.shields.io/badge/COMPLIANCE-LGPD_%7C_NIST_800--61_%7C_ISO_22301-8A2BE2?style=for-the-badge&logo=securityscorecard&logoColor=white" />
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%">
</p>

> 
## 🛰️ 02. TOPOLOGIA DA ARQUITETURA (AWS HOSPITAL RESILIENCE)

```text
╔════════════════════════════════════════════════════════════════════════════════════╗
║                       AWS CLOUD (us-east-1) - 100% SERVERLESS                      ║
╠════════════════════════════════════════════════════════════════════════════════════╣
║                                                                                    ║
║  [Pacientes / Rede]                                                                ║
║          │                                                                         ║
║          ▼                                                                         ║
║  ┌──────────────────────────────────────────────────────────────────────────────┐  ║
║  │ 🌐 CAMADA 1: BORDA & DEFESA ATIVA                                            │  ║
║  │    Route 53 ──► CloudFront ──► AWS WAF (Bloqueio XSS/SQLi) ──► AWS Shield    │  ║
║  └──────────────────────────────────────┬───────────────────────────────────────┘  ║
║                                         │                                          ║
║                                         ▼                                          ║
║  ┌──────────────────────────────────────────────────────────────────────────────┐  ║
║  │ ⚙️ CAMADA 2: APLICAÇÃO & ZERO TRUST (VPC Privada)                            │  ║
║  │    Amazon Cognito (MFA) ◄──► API Gateway ──► AWS Lambda ──► IAM Roles        │  ║
║  └──────────────────────────────────────┬───────────────────────────────────────┘  ║
║                                         │                                          ║
║                         ┌───────────────┴───────────────┐                          ║
║                         ▼                               ▼                          ║
║  ┌──────────────────────────────────────┐  ┌────────────────────────────────────┐  ║
║  │ 🧠 CAMADA 3: DADOS & IA CLÍNICA      │  │ 🛡️ CAMADA 4: SOC & TELEMETRIA      │  ║
║  │    Amazon S3 (Prontuários PDF)       │  │    Amazon GuardDuty (Ameaças)      │  ║
║  │       └──► Amazon Textract (OCR)     │  │    Amazon CloudWatch (Alertas)     │  ║
║  │               └──► Amazon Bedrock    │  │    AWS CloudTrail (Auditoria)      │  ║
║  │                       └──► DynamoDB  │  │    AWS KMS (Chaves Criptográficas)  │  ║
║  └──────────────────────┬───────────────┘  └────────────────────────────────────┘  ║
║                         │                                                          ║
║                         ▼                                                          ║
║  ┌──────────────────────────────────────────────────────────────────────────────┐  ║
║  │ 🔒 CAMADA 5: COFRE IMUTÁVEL (WORM) & ISOLAMENTO                              │  ║
║  │    AWS Backup ──► Vault Lock + S3 Object Lock (Compliance) ──► S3 Glacier    │  ║
║  │                   └──► Replicação Cross-Account & Cross-Region               │  ║
║  └──────────────────────────────────────────────────────────────────────────────┘  ║
║                                                                                    ║
╚═════════════════════════════════════════════════════════════════════════════════

# Saúde Vida Diagnósticos
### AWS Hospital Resilience – Sistema AgendMed Pro

```mermaid
flowchart LR
    %% Estilos das Camadas
    classDef cam1 fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,stroke-dasharray: 5 5,color:#0d47a1
    classDef cam2 fill:#e8f5e9,stroke:#388e3c,stroke-width:2px,stroke-dasharray: 5 5,color:#1b5e20
    classDef cam3 fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px,stroke-dasharray: 5 5,color:#4a148c
    classDef cam4 fill:#e0f7fa,stroke:#0097a7,stroke-width:2px,stroke-dasharray: 5 5,color:#006064
    classDef cam5 fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,stroke-dasharray: 5 5,color:#1b5e20
    classDef cam6 fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,stroke-dasharray: 5 5,color:#4a148c
    classDef regiao fill:#ffffff,stroke:#546e7a,stroke-width:2px,color:#263238
    classDef externo fill:#eceff1,stroke:#455a64,stroke-width:1px,color:#263238

    %% Atores Externos
    Usuarios(["👥 Usuários"]):::externo
    Hospital["🏥 Hospital Físico<br/>(Operação Interna)"]:::externo

    %% Contêiner Principal AWS
    subgraph AWS ["🚩 Região AWS (us-east-1) • Custo Otimizado"]
        direction TB

        subgraph FluxoPrincipal [" "]
            direction LR

            %% 1. Entrada
            subgraph Camada1 ["1. Entrada"]
                direction TB
                R53["Route 53"]
                CF["CloudFront"]
                WAF["AWS WAF"]
                Shield["AWS Shield"]
            end

            %% 2. Aplicação
            subgraph Camada2 ["2. Aplicação"]
                direction TB
                Cognito["Amazon Cognito (MFA)"]
                APIGW["API Gateway"]
                Lambda["AWS Lambda"]
                IAM["IAM Roles"]
                VPC["🔒 VPC Privada"]

                Cognito --> APIGW
                APIGW --> Lambda
                IAM --> Lambda
            end

            %% 3. Dados e IA
            subgraph Camada3 ["3. Dados e IA"]
                direction TB
                S3["Amazon S3"]
                Dynamo["DynamoDB"]
                Textract["Textract"]
                Bedrock["Bedrock"]

                S3 <--> Textract
                Textract --> Dynamo
            end

            %% 4. Segurança
            subgraph Camada4 ["4. Segurança"]
                direction TB
                GD["GuardDuty"]
                CW["CloudWatch"]
                CT["CloudTrail"]
                KMS["AWS KMS"]
            end

            %% 5. Backup
            subgraph Camada5 ["5. Backup"]
                direction TB
                Backup["AWS Backup"]
                Vault["Vault Lock"]
                ObjLock["S3 Object Lock"]
                Glacier["S3 Glacier"]
                Cross["🔄 Cross-Account & Cross-Region"]

                Backup --> Vault
                Vault --> ObjLock
                Vault --> Glacier
                ObjLock --> Cross
                Glacier --> Cross
            end
        end

        %% 6. Recuperação de Desastres
        subgraph Camada6 ["6. Recuperação de Desastres"]
            direction LR
            DR1["1. ⚠️ Detecção"] --> DR2["2. 🛑 Contenção"] --> DR3["3. 🛡️ Validação"] --> DR4["4. 🪣 Recuperação"] --> DR5["5. 🏥 Retomada"]
        end
    end

    %% Conexões Principais
    Usuarios --> Camada1
    Hospital -->|"VPN / Direct Connect"| Camada1
    Camada1 -.-> APIGW
    Lambda --> S3
    Lambda --> Textract
    Lambda --> Bedrock
    Camada3 --> Camada4
    Camada4 --> Camada5
    Camada5 --> Camada6

    %% Aplicação dos Estilos
    class AWS regiao
    class Camada1 cam1
    class Camada2 cam2
    class Camada3 cam3
    class Camada4 cam4
    class Camada5 cam5
    class Camada6 cam6


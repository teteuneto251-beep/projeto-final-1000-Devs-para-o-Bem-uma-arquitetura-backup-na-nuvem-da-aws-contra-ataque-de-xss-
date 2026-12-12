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

## 🛰️ 02. TOPOLOGIA DA ARQUITETURA (AWS HOSPITAL RESILIENCE)

```mermaid
flowchart LR
    subgraph EDGE["🌐 CAMADA 1: BORDA & DEFESA"]
        U((Pacientes / Rede)) --> R53[Amazon Route 53]
        R53 --> CF[Amazon CloudFront]
        CF --> WAF[AWS WAF<br/>XSS & SQLi Block]
        WAF --> SH[AWS Shield<br/>Anti-DDoS]
    end

    subgraph APP["⚙️ CAMADA 2: APLICAÇÃO & ZERO TRUST"]
        SH --> APIGW[Amazon API Gateway]
        COG[Amazon Cognito<br/>MFA Obrigatório] <--> APIGW
        APIGW --> LMB[AWS Lambda<br/>VPC Privada + IAM]
    end

    subgraph DATA_AI["🧠 CAMADA 3: DADOS & IA CLÍNICA"]
        LMB --> S3[(Amazon S3<br/>Prontuários PDF)]
        LMB --> DDB[(Amazon DynamoDB<br/>Agendas JSON)]
        S3 --> TXT[Amazon Textract<br/>OCR Médico]
        TXT --> BED[Amazon Bedrock<br/>Classificação IA]
        BED --> DDB
    end

    subgraph SEC["🛡️ CAMADA 4: SOC & TELEMETRIA"]
        GD[Amazon GuardDuty]
        CW[Amazon CloudWatch]
        CT[AWS CloudTrail]
        KMS[AWS KMS<br/>Criptografia]
    end

    subgraph VAULT["🔒 CAMADA 5: COFRE IMUTÁVEL (WORM)"]
        DDB & S3 --> BKP[AWS Backup]
        BKP --> VL[Vault Lock + S3 Object Lock<br/>Modo Compliance]
        VL --> GL[S3 Glacier<br/>Cross-Account / Cross-Region]
    end

    APP -.-> SEC
    DATA_AI -.-> SEC

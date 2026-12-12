🛡️ AWS Hospital Resilience — Resposta a Ransomware e Continuidade Operacional em Saúde
   
Projeto Final — Tema 03: Resposta a Ransomware e Continuidade do Agendamento de Exames
Instituição Simulada: Saúde Vida Diagnósticos (Sistema AgendMed Pro)
Programa: Bootcamp de Cybersecurity — SoulCode, Johnson & Johnson e Hospital Israelita Albert Einstein (Turma Aceleração Cybersecurity — 2026)

📑 Sumário
Visão Geral e Contexto do Cenário
Links Rápidos, Vídeo e Demonstração Prática
Arquitetura AWS Hospital Resilience (5 Camadas)
Análise de Riscos e Ativos Críticos
Plano de Resposta a Incidentes (PRI) e Continuidade (PCN)
Metas de Recuperação (RTO / RPO) e Ondas de Retomada
Exercício de Mesa (Tabletop Exercise — 4 Rodadas)
Evidências Visuais e Roteiro da Simulação
Portas de Rede Críticas e Mitigações
Conformidade Regulatória (LGPD & ANPD) e Normas
Equipe e Distribuição de Papéis
Estrutura Sugerida do Repositório

🏥 Visão Geral e Contexto do Cenário
A Saúde Vida Diagnósticos é uma rede fictícia de centros médicos com cerca de 1.800 atendimentos diários, atuando em exames de imagem, acompanhamento oncológico e análises clínicas urgentes. O sistema central AgendMed Pro gerencia agendamentos, triagem de prioridades, confirmação de preparos e integração com RIS e PACS.
O Incidente Simulado ($T_0 = 08\text{h}00$)
Falha Crítica: Às 08h00 de uma segunda-feira, recepção e central de atendimento reportam paralisação total do sistema com exibição de Erro 503.
Criptografia e Resgate: Arquivos aparecem renomeados com extensão .locked e uma nota exige pagamento de 15,00 BTC (Identificador: SAUDEVIDA-0800).
Impacto Clínico Imediato: 40 pacientes prioritários (exames oncológicos e pré-operatórios) aguardam atendimento imediato, enquanto há suspeita de comprometimento do Active Directory (AD) e do console local de backups.
Premissas da Solução
Modelo 100% Serverless (AWS us-east-1): Elimina instâncias EC2, reduzindo a superfície de ataque de sistema operacional e garantindo escalabilidade automática.
Zero Trust & Defesa em Profundidade: Nenhuma confiança implícita no domínio local comprometido. Identidades reconstruídas via Amazon Cognito (MFA) e IAM com menor privilégio.
Imutabilidade WORM & Isolamento Cross-Account: Backups protegidos por AWS Backup Vault Lock e S3 Object Lock replicados em conta e região isoladas, garantindo R$ 0,00 pago em resgate.

🔗 Links Rápidos, Vídeo e Demonstração Prática
Recurso
Acesso Direto
Descrição
🎥 Vídeo de Demonstração (YouTube)
Assistir Demonstração Prática
Fluxo completo: operação normal, ataque XSS em cabeçalho User-Agent, bloqueio HTTP 403 pelo AWS WAF, tela de Ransomware (HTTP 503) e recuperação via AWS Backup.
🌐 Portal Simulado (Protótipo Web)
Acessar Saúde Vida Diagnósticos
Protótipo interativo demonstrando a transição de estados do portal do paciente.
📊 Apresentação em Slides (Canva)
Visualizar Apresentação
Deck oficial apresentado no Bootcamp de Cybersecurity.


☁️ Arquitetura AWS Hospital Resilience (5 Camadas)
Nota: Adicione a imagem do diagrama da arquitetura em docs/images/arquitetura-aws-hospital-resilience.png para exibição automática abaixo.

A arquitetura conecta o ambiente hospitalar físico de forma criptografada (VPN / AWS Direct Connect) a uma VPC Privada na AWS, dividida em cinco camadas interdependentes e um fluxo contínuo de Recuperação de Desastres:
1. Camada de Entrada, Borda e Proteção Web
Amazon Route 53: Gerenciamento de DNS com alta disponibilidade e roteamento seguro.
Amazon CloudFront: CDN global que reduz latência no acesso a exames e laudos digitais.
AWS WAF: Inspeção de tráfego HTTP/HTTPS na borda. Regras gerenciadas (CrossSiteScripting_HEADER e proteção contra SQL Injection) bloqueiam injeções maliciosas em cabeçalhos (como User-Agent) com retorno imediato HTTP 403 Forbidden.
AWS Shield: Mitigação automática e contínua contra ataques DDoS nas camadas de rede e transporte.
2. Camada de Aplicação, Identidade e Isolamento
Amazon API Gateway: Porta de entrada gerenciada para comunicação entre frontend e microsserviços.
AWS Lambda: Motor serverless que orquestra agendamentos e regras de negócio sem servidores dedicados.
Amazon Cognito (MFA): Autenticação multifator de pacientes e colaboradores totalmente independente do Active Directory comprometido.
IAM Roles & VPC Privada: Aplicação rigorosa do princípio do menor privilégio e isolamento de rede.
3. Camada de Dados e Inteligência Artificial (Automação Clínica)
Amazon S3: Armazenamento durável de prontuários e pedidos médicos digitalizados (PDF).
Amazon Textract: Extração óptica automatizada (OCR) de texto e campos estruturados dos documentos médicos.
Amazon Bedrock: IA generativa para classificação, organização e validação documental (sem decisão clínica autônoma).
Amazon DynamoDB: Banco de dados NoSQL de baixa latência para registros estruturados de exames e agendas em JSON.
4. Camada de Segurança, Auditoria e Monitoramento Contínuo
Amazon GuardDuty: Detecção inteligente de ameaças e comportamentos anômalos em tempo real.
Amazon CloudWatch: Observabilidade centralizada de métricas, logs e alertas operacionais.
AWS CloudTrail: Trilha de auditoria imutável de chamadas de API e alterações administrativas para análise forense.
AWS KMS: Gestão e rotação de chaves criptográficas para dados em trânsito e em repouso.
5. Camada de Backup Imutável e Isolamento Cross-Account
AWS Backup: Orquestração centralizada das políticas de cópia do DynamoDB e S3 (pontos a cada 2 horas).
Backup Vault Lock & S3 Object Lock: Modelo WORM (Write Once, Read Many) em modo Compliance — impede alteração ou exclusão mesmo pelo usuário root ou administradores comprometidos.
Amazon S3 Glacier: Arquivamento de longo prazo para retenção histórica e conformidade legal.
Cross-Account & Cross-Region: Replicação automática para conta AWS isolada (lógica air-gapped) e outra região geográfica.

📊 Análise de Riscos e Ativos Críticos
Matriz de Priorização de Riscos (PI, escala de 1 a 5)
ID
Risco Identificado
Prob. (P)
Imp. (I)
Score (PI)
Severidade
Controle Proposto
R01
Paralisação do agendamento prioritário
5
5
25
🔴 Crítico
Contingência manual em até 30 min; triagem clínica (Grupo A/B) e encaminhamento seguro.
R02
Propagação e abuso de credenciais
4
5
20
🔴 Crítico
Isolamento EDR, bloqueio de SMB/RDP/WinRM, isolamento do AD e reconstrução via Cognito/IAM.
R03
Cópias ou chaves de backup comprometidas
5
4
20
🔴 Crítico
AWS Backup Vault Lock, S3 Object Lock (WORM), conta segregada e chaves KMS protegidas.
R04
Reinfecção ou restauração inconsistente
5
3
15
🟠 Alto
Reconstrução em Clean Room, varredura YARA/SHA-256, correção do vetor e Smoke Tests.
R05
Possível exposição de dados pessoais de saúde
5
3
15
🟠 Alto
Preservação forense, análise de exfiltração e avaliação regulatória (LGPD/ANPD).


🚨 Plano de Resposta a Incidentes (PRI) e Continuidade (PCN)
1. Contenção Imediata e Identidade
Isolamento de Rede: Contenção imediata via EDR e desconexão de VLANs afetadas. Bloqueio emergencial de tráfego leste-oeste nas portas SMB (445), RDP (3389) e WinRM (5985/5986).
Comunicação Out-of-Band: Acionamento da Sala de Crise (SEV-1) via telefonia, rádio e mensageria isolada, sem depender do e-mail ou AD corporativo.
Tratamento do Active Directory: O domínio comprometido permanece isolado. Caso seja recuperado futuramente, exige duplo reset da conta krbtgt (intervalo padrão de 10h) seguindo diretrizes Microsoft. Na retomada prioritária em nuvem, nenhuma confiança é transferida do AD local.
2. Preservação Forense e Cadeia de Custódia
Coleta de dump de memória RAM (antes de desligamentos), imagens de disco, logs de EDR, Sysmon, firewall/proxy e trilhas do CloudTrail, GuardDuty e CloudWatch.
Registro formal contendo: identificador único, ativo de origem, data/hora com fuso, responsável, ferramenta, hash SHA-256 e histórico de custódia.
3. Contingência Manual e Reconciliação Idempotente
Ativação em até 30 minutos (08h30): Uso do Kit de Contingência Offline (formulários pré-numerados e planilha em estação limpa).
Triagem Clínica:
Grupo A (Prioritário): Pacientes oncológicos, pré-operatórios e urgências (atendimento imediato).
Grupo B (Eletivo): Exames de rotina sujeitos a reagendamento seguro.
Reconciliação Pós-Retomada: Dupla conferência dos registros gerados entre 06h00 e 08h00 (janela do RPO) e durante a contingência manual, utilizando importação idempotente (chave composta por atendimento + procedimento) para evitar duplicidades.

⏱️ Metas de Recuperação (RTO / RPO) e Ondas de Retomada
Contagem iniciada a partir do marco zero da falha ($T_0 = 08\text{h}00$):
Etapa / Onda
Meta a partir de T0
Marco Simulado
Escopo e Condição de Aceite
Contingência Manual
Até 30 min
08h30
Triagem clínica acionada, kit disponível e agenda manual única ativa.
Onda 1 — Identidade e Rede
Até 1h30
09h30
Cognito (MFA), IAM, VPC privada, AWS WAF e monitoramento verificados.
Onda 2 — Agenda Prioritária
RTO: Até 2h15
10h15
Restauração do DynamoDB/S3, Smoke Tests aprovados e aceite técnico-clínico.
Onda 3 — Integrações Clínicas
RTO: Até 12h
20h00 (projeção)
Integração com PACS, RIS e prontuário eletrônico validada.
Onda 4 — Retaguarda
RTO: Até 24h
08h00 D+1 (projeção)
Faturamento, relatórios gerenciais e canais não prioritários restabelecidos.
Ponto de Recuperação
RPO: Até 2h
Dados até 06h00
Cópias íntegras e imutáveis verificadas no cofre segregado AWS.


🎲 Exercício de Mesa (Tabletop Exercise — 4 Rodadas)
Simulação tática de 90 minutos conduzida pela equipe para validar tomada de decisão sob pressão:
Rodada 1 — Detecção (08h00 – 08h20): Recepção reporta tela de bloqueio e extensão .locked. Declaração de crise SEV-1, acionamento do SOC/CSIRT fora do AD e isolamento imediato dos hosts afetados.
Rodada 2 — Aumento de Impacto (08h20 – 08h40): Tentativa de propagação lateral e 40 pacientes prioritários na fila. Bloqueio de portas SMB/RDP/WinRM, suspensão de VPNs e ativação da contingência manual às 08h30.
Rodada 3 — Suspeita de Backup Comprometido (08h40 – 09h15): Console local apresenta índices corrompidos. Equipe isola o ambiente local, acessa a conta AWS segregada e valida as cópias imutáveis (WORM) de 06h00 via hashes SHA-256.
Rodada 4 — Retomada Controlada (09h15 – 10h15): Pressão para religar servidores antigos é recusada. Reimplantação serverless em Clean Room AWS, validação do Cognito/IAM (Onda 1 às 09h30) e liberação da agenda prioritária após aceite técnico e clínico (Onda 2 às 10h15).

📸 Evidências Visuais e Roteiro da Simulação
Nota: Salve as capturas de tela da demonstração na pasta docs/images/ para visualização no GitHub.
Estado 1: Operação Normal & Ataque XSS
Estado 2: Bloqueio WAF (HTTP 403)
Estado 3: Incidente Ransomware (HTTP 503)



Portal operando normalmente e tentativa de injeção XSS via cabeçalho User-Agent.
AWS WAF intercepta o payload malicioso na borda e retorna HTTP 403 Forbidden.
Simulação do bloqueio local (SAUDEVIDA-0800) mitigado sem pagamento via AWS Backup.

Roteiro Cronológico do Vídeo (00:00 – 03:18)
00:00 – 01:22 | Operação Normal e Vulnerabilidade XSS: Demonstração do portal AgendMed Pro sem proteção de borda sofrendo injeção de script via cabeçalho User-Agent, criando um botão falso de redirecionamento para phishing.
01:23 – 01:55 | Mitigação na Borda com AWS WAF: Ativação do CloudFront + AWS WAF (CrossSiteScripting_HEADER), bloqueando instantaneamente o ataque com HTTP 403 Forbidden.
01:56 – 02:36 | Simulação de Ransomware e Contenção: Exibição do Erro 503 e nota de resgate de 15 BTC às 08h00; acionamento da contingência manual para oncologia/urgência e isolamento de rede.
02:37 – 03:18 | Recuperação via Cofre Imutável AWS: Validação SHA-256 no cofre Cross-Account (Vault Lock / Object Lock), restauração das filas prioritárias e retomada 100% segura com MFA habilitado.

🔌 Portas de Rede Críticas e Mitigações
Porta / Protocolo
Serviço
Risco no Cenário / Mitigação Aplicada
TCP 445
SMB
Principal vetor de propagação lateral e criptografia remota; bloqueado entre VLANs na contenção.
TCP/UDP 3389
RDP
Vetor inicial após phishing de credenciais; bloqueado internamente e protegido por MFA/FIDO2.
TCP 5985 / 5986
WinRM
Execução remota de scripts PowerShell; bloqueado nos firewalls internos para conter movimento leste-oeste.
TCP/UDP 88, 389, 636
Kerberos / LDAP
Alvos de Kerberoasting e abuso de AD (Tier 0); domínio antigo mantido isolado.
TCP 1433, 3306, 5432
SQL Server / MySQL / PG
Bancos relacionais locais isolados na contenção; dados críticos migrados para DynamoDB gerenciado.
TCP 80 / 443
HTTP / HTTPS (TLS 1.3)
Tráfego web filtrado na borda por CloudFront + AWS WAF + Shield contra XSS, SQLi e DDoS.


⚖️ Conformidade Regulatória (LGPD & ANPD) e Normas
LGPD (Lei nº 13.709/2018) & Resolução CD/ANPD nº 15/2024: Avaliação obrigatória de risco ou dano relevante aos titulares de dados sensíveis de saúde. Prazo regulamentar de 3 dias úteis para comunicação formal à ANPD e aos titulares (quando aplicável), com manutenção obrigatória do registro do incidente por no mínimo 5 anos.
Frameworks e Normas Técnicas Aplicadas:
NIST CSF 2.0 & NIST SP 800-61 Rev. 3: Gestão integrada de resposta a incidentes.
NIST IR 8374 Rev. 1: Perfil comunitário de gerenciamento de risco de ransomware.
NIST SP 800-184: Guia para recuperação de eventos cibernéticos e critérios de aceite.
ISO 22301:2019 & ISO/IEC 27035-1:2023: Continuidade de negócios (PCN) e gestão de incidentes de segurança.
CISA / MS-ISAC Ransomware Guide: Diretriz de não pagamento de resgate e isolamento imediato.

👥 Equipe e Distribuição de Papéis
Projeto desenvolvido pela equipe da Turma Aceleração Cybersecurity (SoulCode, Johnson & Johnson e Hospital Israelita Albert Einstein):
Integrante
Papel na Apresentação & Projeto
Responsabilidade Principal
Larissa Cerqueira
Host e Contexto
Abertura institucional, contextualização clínica da Saúde Vida Diagnósticos e impacto assistencial.
Isabelly Oliveira
Conceitos Técnicos
Fundamentação da arquitetura AWS Serverless, Zero Trust, WAF e imutabilidade WORM.
Rodrigo C. Feijó
Diagnóstico e Riscos
Inventário de ativos, matriz de riscos (PI), vetores de ataque e conformidade LGPD/ANPD.
José Matheus
Simulação e Contingência
Demonstração prática do portal, fluxo de contingência manual (Grupo A/B) e reconciliação.
Arthur Teixeira
Contenção e Mitigação
Protocolos de isolamento EDR, bloqueio de portas, preservação forense e cadeia de custódia.
Oliver Prado
Relatório e Métricas
Consolidação técnica (ABNT), indicadores RTO/RPO, ondas de retomada e exercício de mesa.


📂 Estrutura Sugerida do Repositório
aws-hospital-resilience/
├── README.md                                                  # Documentação principal do projeto
├── docs/
│   ├── Relatorio_Tecnico_Ransomware_ABNT.pdf                  # Relatório técnico completo (18 páginas)
│   ├── Relatorio_Tecnico_Arquitetura_AWS_Hospital.pdf         # Documento técnico da arquitetura AWS (6 páginas)
│   ├── Glossario_Tecnico_Expandido_Tema03.pdf                 # Glossário de siglas, portas e normas (11 páginas)
│   ├── QRCode_Video_Demonstracao.pdf                          # QR Code pronto para impressão/apresentação
│   └── images/                                                # Capturas de tela e diagramas
│       ├── arquitetura-aws-hospital-resilience.png
│       ├── 01-portal-normal.png
│       ├── 02-bloqueio-waf-403.png
│       └── 03-tela-ransomware-503.png
└── presentation/
    └── Bootcamp_Cybersecurity_Apresentacao.pdf                # Slides da apresentação final

⚠️ Aviso Legal e Ético: Todos os nomes institucionais (Saúde Vida Diagnósticos, AgendMed Pro), dados de pacientes, identificadores de ataque e métricas apresentadas neste repositório pertencem a um cenário educacional fictício desenvolvido exclusivamente para fins acadêmicos no Bootcamp de Cybersecurity. Nenhum sistema real foi atacado ou comprometido.

# projeto-final-1000-Devs-para-o-Bem-uma-arquitetura-
backup-na-nuvem-da-aws-contra-ataque-de-xss-


🛡️ AWS Hospital Resilience — Resposta a Ransomware e Continuidade Operacional em Saúde
​Projeto Final — Tema 03: Resposta a Ransomware e Continuidade do Agendamento de Exames
Instituição Simulada: Saúde Vida Diagnósticos (Sistema AgendMed Pro)
Programa: Bootcamp de Cybersecurity — SoulCode, Johnson & Johnson e Hospital Israelita Albert Einstein (Turma Aceleração Cybersecurity — 2026)
​📑 Sumário
​1. Visão Geral e Contexto do Cenário
​2. Links Rápidos, Vídeo e Demonstração Prática
​3. Arquitetura AWS Hospital Resilience (5 Camadas)
​4. Análise de Riscos e Ativos Críticos
​5. Plano de Resposta a Incidentes (PRI) e Continuidade (PCN)
​6. Metas de Recuperação (RTO / RPO) e Ondas de Retomada
​7. Exercício de Mesa (Tabletop Exercise — 4 Rodadas)
​8. Evidências Visuais e Roteiro da Simulação
​9. Portas de Rede Críticas e Mitigações
​10. Conformidade Regulatória (LGPD & ANPD) e Normas
​11. Equipe e Distribuição de Papéis
​12. Estrutura Sugerida do Repositório
​🏥 Visão Geral e Contexto do Cenário
​A Saúde Vida Diagnósticos é uma rede fictícia de centros médicos com cerca de 1.800 atendimentos diários, atuando em exames de imagem, acompanhamento oncológico e análises clínicas urgentes. O sistema central AgendMed Pro gerencia agendamentos, triagem de prioridades, confirmação de preparos e integração com RIS e PACS.
​O Incidente Simulado (T_0 = 08\text{h}00)
​Falha Crítica: Às 08h00 de uma segunda-feira, recepção e central de atendimento reportam paralisação total do sistema com exibição de Erro 503.
​Criptografia e Resgate: Arquivos aparecem renomeados com extensão .locked e uma nota exige pagamento de 15,00 BTC (Identificador: SAUDEVIDA-0800).
​Impacto Clínico Imediato: 40 pacientes prioritários (exames oncológicos e pré-operatórios) aguardam atendimento imediato, enquanto há suspeita de comprometimento do Active Directory (AD) e do console local de backups.
​Premissas da Solução
​Modelo 100% Serverless (AWS us-east-1): Elimina instâncias EC2, reduzindo a superfície de ataque de sistema operacional e garantindo escalabilidade automática.
​Zero Trust & Defesa em Profundidade: Nenhuma confiança implícita no domínio local comprometido. Identidades reconstruídas via Amazon Cognito (MFA) e IAM com menor privilégio.
​Imutabilidade WORM & Isolamento Cross-Account: Backups protegidos por AWS Backup Vault Lock e S3 Object Lock replicados em conta e região isoladas, garantindo R$ 0,00 pago em resgate.
​🔗 Links Rápidos, Vídeo e Demonstração Prática
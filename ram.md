```mermaid
flowchart TD
    A[Início] --> B[FASE 1: Preparação]

    %% PREPARAÇÃO
    B --> B1[Backups offline / WORM<br/>Testados e protegidos]
    B --> B2[Redução da superfície de ataque<br/>RDP, VPN, SMB]
    B --> B3[Gestão de identidades<br/>Privilégio mínimo + MFA]
    B --> B4[Gestão de vulnerabilidades]
    B --> B5[EDR, AV, SIEM, NDR, Logs]
    B --> B6[Segmentação de rede]
    B --> B7[Conscientização dos usuários]

    B --> C{Sinal de Alerta?}

    %% DETECÇÃO
    C -->|Não| B
    C -->|Sim| D[FASE 2: Detecção]

    D --> D1[Alertas EDR/AV<br/>Criptografia em massa]
    D --> D2[Usuários não abrem arquivos<br/>Extensões estranhas]
    D --> D3[Picos de I/O em file servers]
    D --> D4[Logins e tráfego anômalos]

    D --> E[Triagem Inicial]

    E --> E1[Registrar evento]
    E --> E2[Comparar com padrão de ransomware]
    E --> E3[Descartar causa legítima]

    E --> F{Suspeita Confirmada?}

    F -->|Não| Z[Falso Positivo / Encerrar]
    F -->|Sim| G[Detecção Confirmada]

    %% ANÁLISE
    G --> H[FASE 3: Análise]

    H --> H1[Confirmar ransomware ativo]
    H --> H2[Identificar Paciente Zero]
    H --> H3[Determinar vetor<br/>Phishing, RDP, VPN]
    H --> H4[Mapear escopo<br/>Endpoints, servidores, AD]
    H --> H5[Verificar exfiltração<br/>Double extortion]
    H --> H6[Checar integridade dos backups]

    H --> I[Classificar Severidade]

    %% CONTENÇÃO
    I -->|Crítica/Alta| J[FASE 4: Contenção]

    J --> J1[Isolar hosts comprometidos]
    J --> J2[Segregar segmentos de rede]
    J --> J3[Proteger backups WORM/offline]
    J --> J4[Bloquear contas suspeitas]
    J --> J5[Desativar acessos remotos]
    J --> J6[Limitar compartilhamentos]
    J --> J7[Comunicar usuários e times]
    J --> J8[Preservar evidências mínimas]

    J --> K{Dano Contido?}

    K -->|Não| J
    K -->|Sim| L[FASE 5: Erradicação]

    %% ERRADICAÇÃO
    L --> L1[Reimaginar sistemas comprometidos]
    L --> L2[Remover malware e backdoors]
    L --> L3[Eliminar persistência]
    L --> L4[Reset de credenciais]
    L --> L5[Fechar vetores explorados]
    L --> L6[Sanear infraestrutura de backup]
    L --> L7[Varreduras finais e validação]

    L --> M{Ambiente Limpo?}

    M -->|Não| L
    M -->|Sim| N[FASE 6: Recuperação]

    %% RECUPERAÇÃO
    N --> N1[Planejar restauração<br/>RTO/RPO]
    N --> N2[Restaurar serviços base<br/>AD, DNS, Auth]
    N --> N3[Restaurar sistemas críticos]
    N --> N4[Restaurar dados e estações]
    N --> N5[Testes técnicos e funcionais]
    N --> N6[Normalizar acessos e backups]

    N --> O{Operação Estável?}

    O -->|Não| N
    O -->|Sim| P[FASE 7: Pós-Incidente]

    %% LIÇÕES APRENDIDAS
    P --> P1[Reconstruir linha do tempo]
    P --> P2[Avaliar resposta e playbook]
    P --> P3[Melhorar controles técnicos]
    P --> P4[Reforçar treinamentos]
    P --> P5[Atualizar playbook]
    P --> P6[Definir métricas de melhoria]

    P --> Q[Fim do Incidente]
```
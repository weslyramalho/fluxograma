```mermaid
flowchart TD
    A[Início] --> B[FASE 1: Preparação]

    B --> B1[MFA e senhas fortes]
    B --> B2[Restringir compartilhamento externo]
    B --> B3[Hardening do dispositivo]
    B --> B4[Monitoramento e revisão periódica]

    B --> C{Gatilho de Detecção?}

    C -->|Não| B
    C -->|Sim| D[FASE 2: Detecção]

    D --> D1[Relato do usuário]
    D --> D2[Atividade anômala<br/>Downloads / Links externos]
    D --> D3[Alerta de login suspeito]

    D --> E[Triagem Inicial]

    E --> E1[Coletar dados da conta]
    E --> E2[Verificar compartilhamentos no OneDrive]
    E --> E3[Questionar phishing / uso indevido]

    E --> F{Suspeita confirmada?}

    F -->|Não| Z[Encerrar como falso positivo]
    F -->|Sim| G[FASE 3: Análise]

    G --> G1[Revisar links e compartilhamentos]
    G --> G2[Analisar downloads e logs]
    G --> G3[Verificar logins suspeitos]
    G --> G4[Identificar vetor<br/>Erro x Comprometimento]

    G --> H[Classificar Gravidade]

    H -->|Baixa| Z
    H -->|Moderada/Alta| I[FASE 4: Contenção]

    I --> I1[Reset de senha]
    I --> I2[Habilitar/Revisar MFA]
    I --> I3[Revogar sessões ativas]
    I --> I4[Remover links externos]
    I --> I5[Restringir compartilhamento]
    I --> I6[Isolar/verificar dispositivo]

    I --> J[FASE 5: Erradicação]

    J --> J1[Remover malware]
    J --> J2[Atualizar sistema e apps]
    J --> J3[Revisar MFA e apps integrados]
    J --> J4[Normalizar permissões e pastas]
    J --> J5[Ajustar políticas globais]

    J --> K{Ambiente limpo?}

    K -->|Não| G
    K -->|Sim| L[FASE 6: Recuperação]

    L --> L1[Restaurar acesso do usuário]
    L --> L2[Restaurar arquivos se necessário]
    L --> L3[Recriar compartilhamentos seguros]
    L --> L4[Monitorar por 2–4 semanas]

    L --> M{Recorrência?}

    M -->|Sim| G
    M -->|Não| N[FASE 7: Pós-Incidente]

    N --> N1[Revisão da linha do tempo]
    N --> N2[Ajuste de políticas OneDrive/M365]
    N --> N3[Treinamento de usuários]
    N --> N4[Atualizar playbook e métricas]

    N --> O[Fim do Incidente]
```
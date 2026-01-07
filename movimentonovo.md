```mermaid
flowchart TD
    A[Início] --> B[FASE 1: Preparação]

    %% PREPARAÇÃO
    B --> B1[MFA obrigatório<br/>Identidade centralizada]
    B --> B2[Privilégio mínimo<br/>RBAC + Zero Trust]
    B --> B3[EDR + Hardening de endpoints]
    B --> B4[UEBA + Monitoramento de autenticação]
    B --> B5[Segmentação de rede<br/>Leste-Oeste]
    B --> B6[Gestão de vulnerabilidades]
    B --> B7[Backup isolado / imutável]

    B --> C{Sinal Anômalo?}

    %% DETECÇÃO
    C -->|Não| B
    C -->|Sim| D[FASE 2: Detecção]

    D --> D1[Monitorar logins/MFA]
    D --> D2[Alertas EDR<br/>Execução remota]
    D --> D3[Tráfego leste-oeste incomum]
    D --> D4[UEBA<br/>Desvio comportamental]
    D --> D5[Acesso anômalo a dados]

    D --> E[Correlação no SIEM/OSSEC]

    E --> F{Classificação da Suspeita}

    F -->|Baixa| Z[Falso positivo<br/>Monitorar]
    F -->|Média/Alta| G[Início oficial do incidente]

    %% ANÁLISE
    G --> H[FASE 3: Análise]

    H --> H1[Consolidar evidências]
    H --> H2[Reconstruir linha do tempo]
    H --> H3[Mapear contas e hosts]
    H --> H4[Identificar caminhos laterais]
    H --> H5[Classificar estágio<br/>Reconhecimento / Execução / Escalonamento]
    H --> H6[Avaliar impacto técnico]

    H --> I[Definir escopo de contenção]

    %% CONTENÇÃO
    I --> J[FASE 4: Contenção]

    J --> J1[Comunicar e autorizar ações]
    J --> J2[Isolar hosts pivô]
    J --> J3[Bloquear ou resetar contas]
    J --> J4[Restringir tráfego entre segmentos]
    J --> J5[Proteger AD, backup e dados críticos]
    J --> J6[Monitoramento intensivo em tempo real]

    J --> K{Movimento lateral cessou?}

    K -->|Não| J
    K -->|Sim| L[FASE 5: Erradicação]

    %% ERRADICAÇÃO
    L --> L1[Congelar escopo final]
    L --> L2[Remover malware e ferramentas]
    L --> L3[Eliminar persistência]
    L --> L4[Reset de credenciais]
    L --> L5[Corrigir vulnerabilidades]
    L --> L6[Validar limpeza dos hosts]

    L --> M{Ambiente limpo?}

    M -->|Não| L
    M -->|Sim| N[FASE 6: Recuperação]

    %% RECUPERAÇÃO
    N --> N1[Definir prioridades]
    N --> N2[Restaurar sistemas limpos]
    N --> N3[Reaplicar hardening e controles]
    N --> N4[Testes funcionais e de segurança]
    N --> N5[Monitoramento reforçado]

    N --> O{Ambiente estável?}

    O -->|Não| N
    O -->|Sim| P[FASE 7: Pós-Incidente]

    %% LIÇÕES APRENDIDAS
    P --> P1[Revisar linha do tempo real]
    P --> P2[Identificar acertos e falhas]
    P --> P3[Definir ações de melhoria]
    P --> P4[Atualizar playbook e controles]
    P --> P5[Treinamento e acompanhamento]

    P --> Q[Fim do Incidente]
```
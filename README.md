## Matriz de Risco

```mermaid

graph TD

    %% =======================
    %% MATRIZ
    %% =======================
    subgraph Matriz
        A1["V8 | Branco"] -->|Potencial de perdas ou danos| A2["V20 | Amarelo"] --> A3["V50 | Laranja"] --> A4["V100 | Vermelho"]
        B1["E8 | Branco"] --> B2["E20 | Amarelo"] --> B3["E50 | Laranja"] --> B4["E100 | Vermelho"]
        C1["D8 | Branco"] --> C2["D20 | Amarelo"] --> C3["D50 | Laranja"] --> C4["D100 | Vermelho"]
        D1["C8 | Branco"] --> D2["C20 | Amarelo"] --> D3["C50 | Laranja"] --> D4["C100 | Vermelho"]
    end

    %% =======================
    %% ESTILOS
    %% =======================
    classDef branco fill:#ffffff,stroke:#000,stroke-width:1px;
    classDef amarelo fill:#FFD966,stroke:#000,stroke-width:1px;
    classDef laranja fill:#F6B26B,stroke:#000,stroke-width:1px;
    classDef vermelho fill:#CC0000,color:#FFF,stroke:#000,stroke-width:1px;

    class A1,B1,C1,D1 branco;
    class A2,B2,C2,D2 amarelo;
    class A3,B3,C3,D3 laranja;
    class A4,B4,C4,D4 vermelho;

    %% =======================
    %% CRÍTICOS
    %% =======================
    subgraph Criticos["Críticos"]
        A1
        B1
        C1
        D1
    end

    style Criticos fill:#DDDDDD,stroke:#333,stroke-width:2px;

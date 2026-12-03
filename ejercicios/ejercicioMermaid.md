# Diagramas en Mermaid

```{mermaid}
%%| label: fig-telemetria
%%| fig-cap: "Esquema general de telemetría vía WiFi"
flowchart LR
    T("Sensor temperatura") --> M("Microcontrolador")
    H("Sensor humedad") --> M
    P("Sensor presión") --> M
    M --> W("WiFi")
    W --> S("Servidor")

    classDef azul fill:#e3f0fb,stroke:#c5dcf2,color:#1a4f8a
    class T,H,P,M,W,S azul
```

```{mermaid}
%%| label: fig-desarrollo
%%| fig-cap: "Proceso de desarrollo de hardware"
flowchart TD
    A(["Inicio"]) --> B["Definir requisitos"]
    B --> C["Diseño de circuito y PCB"]
    C --> D["Montaje y programación"]
    D --> E{"¿Funciona?"}
    E -->|No| C
    E -->|Sí| F["Documentación"]
    F --> G(["Fin"])

    style A fill:#f5d33f,stroke:#f5d33f,color:#333333
    style B fill:#3d7ab8,stroke:#3d7ab8,color:#ffffff
    style C fill:#3d7ab8,stroke:#3d7ab8,color:#ffffff
    style D fill:#4aa857,stroke:#4aa857,color:#ffffff
    style E fill:#d9363e,stroke:#d9363e,color:#ffffff
    style F fill:#8e44ad,stroke:#8e44ad,color:#ffffff
    style G fill:#8e44ad,stroke:#8e44ad,color:#ffffff
```
# Diseño de la solución

## Diagrama de caja negra

Vista abstracta: qué entra al sistema y qué sale, sin decir cómo está hecho por dentro.

```mermaid
flowchart LR
    H[Humedad del suelo] --> S((Sistema de<br/>riego automático))
    E[Energía:<br/>USB 5 V y pila 9 V] --> S
    A[Agua del depósito] --> S
    S --> W[Agua a la planta]
    S --> I[Información de humedad<br/>por monitor serie]
```

*Figura 1: el sistema recibe la humedad del suelo, energía y agua; entrega agua a la planta e información por el puerto serie.*

## Diagrama tecnológico

Lo que se construyó:

```mermaid
flowchart LR
    SEN[Sensor capacitivo<br/>de humedad] -- "analógico 0–3,3 V<br/>D34 / ADC1" --> ESP[ESP32 DevKit V1<br/>MicroPython]
    ESP -- "digital, activo en LOW" --> REL[Módulo relé 5 V]
    BAT[Pila 9 V] --> REL
    REL --> BOM[Minibomba de agua]
    USB[USB 5 V] --> ESP
    ESP -- "5 V (VIN)" --> REL
    ESP -- "USB serie" --> PC[PC: monitor serie]
```

*Figura 2: diagrama tecnológico del prototipo implementado.*

El equipo también elaboró un diagrama del **diseño objetivo** (más completo que el prototipo):

![Diagrama tecnológico objetivo](https://raw.githubusercontent.com/jaramirezri-boop/Sistema-de-riego-automatico/main/docs/diagramas/diagrama_tecnologico_esp32.jpg)

*Figura 3: diseño objetivo con ESP32. Incluye elementos que **no** se implementaron: adaptador de 5 V (se usó pila 9 V para la bomba), MOSFET (se usó módulo relé), segundo sensor, LED RGB, zumbador e interruptor de modo.*

![Diagrama inicial con Arduino Uno](https://raw.githubusercontent.com/jaramirezri-boop/Sistema-de-riego-automatico/main/docs/diagramas/diagrama_bloques_v0_arduino_uno.jpeg)

*Figura 4: primer diagrama, con Arduino Uno. Se descartó cuando el profesor pidió usar ESP32.*

## Diagrama de flujo general (interacción con el usuario)

```mermaid
flowchart TD
    A[El usuario llena el depósito<br/>e inserta el sensor en la maceta] --> B[Conecta el ESP32 por USB<br/>y la pila 9 V]
    B --> C{¿Tierra seca?<br/>humedad &lt; 50 %}
    C -- Sí --> D[El sistema riega 5 s]
    C -- No --> E[No hace nada]
    D --> F[Espera 10 s y vuelve a medir]
    E --> F
    F --> C
    B --> G[Opcional: el usuario ve la humedad<br/>en el monitor serie del PC]
    H[El usuario revisa el depósito<br/>y la pila periódicamente] -.-> A
```

*Figura 5: el usuario solo llena el depósito, conecta el sistema y revisa el agua y la pila.*

## Impacto ambiental y mitigación

| Impacto | Acción propuesta |
|---|---|
| Pilas de 9 V desechables: se agotan rápido con la bomba y son residuo peligroso. | Usar pila recargable o adaptador de 5 V; depositar las pilas usadas en puntos de recolección. |
| Fabricación de la PCB: químicos de grabado (p. ej. cloruro férrico) y recortes de cobre. | Fabricar en taller que gestione residuos; no verter el químico al desagüe; diseño de una faz y tamaño pequeño. |
| Residuos electrónicos al final de la vida útil. | Componentes en conectores/zócalos para reutilizarlos; entregar a punto RAEE. |
| Uso de agua. | Positivo: riega solo cuando la tierra está seca. Mejora: ajustar el umbral y el tiempo de riego a la planta. |
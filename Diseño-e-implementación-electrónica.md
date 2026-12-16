# Diseño e implementación electrónica

## Componentes

| Ref. | Componente | Función | Conexión |
|---|---|---|---|
| U1 | ESP32 DevKit V1 (30 pines) | Controlador | Va en dos tiras de pines hembra (se puede retirar). |
| J1 | Sensor capacitivo de humedad | Mide la humedad del suelo | AO → D34 (ADC1), alimentado a 3,3 V para no superar lo que tolera el ADC. |
| J2 | Módulo relé 5 V (entrada) | Enciende y apaga la bomba | IN → D2, VCC → VIN (5 V del USB), GND. |
| J5 | Módulo relé 5 V (contactos) | Interruptor de la bomba | COM → + de la pila, NO → + de la bomba. |
| J3 | Pila 9 V | Alimenta solo la bomba | El − va directo al − de la bomba. |
| J4 | Minibomba de agua | Riega | |

La bomba tiene alimentación separada de la electrónica: el relé aísla el circuito de la bomba del ESP32.

## Simulaciones

[FALTA o "No se realizaron simulaciones". La guía dice que son opcionales.]

## Diseños en papel / protoboard

[FALTA: fotos del montaje en protoboard o bocetos en papel, con descripción.]

## Esquemático

![Esquemático](https://raw.githubusercontent.com/jaramirezri-boop/Sistema-de-riego-automatico/main/hardware/esquematico/esquematico_referencia_v1.0.png)

*Figura 1: esquemático del circuito. Descargar en [PDF](https://github.com/jaramirezri-boop/Sistema-de-riego-automatico/blob/main/hardware/esquematico/esquematico_referencia_v1.0.pdf).*

> **Nota:** este esquemático se reconstruyó a partir de las conexiones del archivo de PCB, porque el repositorio no tiene el esquemático original de KiCad (`.kicad_sch`). [FALTA: si lo tienen, subirlo a `hardware/esquematico/` y exportarlo desde KiCad con Archivo → Trazar → PDF.]

## Diseño de la PCB (ruteo)

![Ruteo PCB v1.0](https://raw.githubusercontent.com/jaramirezri-boop/Sistema-de-riego-automatico/main/hardware/pcb/ruteo_pcb_v1.0.jpg)

*Figura 2: ruteo de la PCB v1.0 en KiCad. 64 × 86 mm, componentes de agujero pasante, pistas por las dos caras (rojo: cara superior, azul: cara inferior). Archivo fuente: [`sistema_riego_esp32_v1.0.kicad_pcb`](https://github.com/jaramirezri-boop/Sistema-de-riego-automatico/blob/main/hardware/pcb/sistema_riego_esp32_v1.0.kicad_pcb).*

## Vista 3D

[FALTA: en KiCad, Ver → Visor 3D → Archivo → Exportar imagen PNG. Guardarla como `hardware/pcb/vista_3d_v1.0.png`.]

## PCB fabricada

- [FALTA] Foto de la PCB fabricada (sin componentes).
- [FALTA] Foto de la PCB con componentes soldados.
- [FALTA] Foto de la PCB con sensor, relé, bomba y pila conectados.
- [FALTA] ¿Se fabricó esta versión (v1.0, dos caras) o una versión de una cara? Si es otra, subir ese archivo.

## Decisiones y riesgos conocidos

1. **Pin del relé distinto en PCB y código.** La PCB lleva la señal del relé a **D2 (GPIO2)**; `src/main.py` usa **GPIO22**. Si no se corrige uno de los dos, la bomba no se activa. Además D2 es un pin de arranque del ESP32 y tiene el LED de la placa: en el arranque puede cambiar de estado y activar el relé un instante. Por eso es preferible usar otro pin (GPIO22, GPIO25 o GPIO26).
2. **Relé de 5 V manejado con 3,3 V.** Los módulos de relé comunes se activan con LOW y, con un HIGH de solo 3,3 V, algunos no se apagan del todo. [FALTA: resultado de la prueba.]
3. **Pila de 9 V para la bomba.** Las pilas cuadradas de 9 V tienen poca capacidad para un motor. [FALTA: medir cuántos riegos aguanta.]
4. **Alimentación del relé desde VIN.** VIN entrega 5 V solo cuando el ESP32 está alimentado por USB.
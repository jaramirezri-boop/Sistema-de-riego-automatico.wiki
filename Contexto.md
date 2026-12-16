# Contexto

## Problemática

Regar una planta "a ojo" falla en dos sentidos: por olvido la tierra se seca, y por exceso se encharca y las raíces se pudren. Quien no sabe cuánta agua necesita su planta no tiene una señal objetiva de cuándo regar. Además, en el marco de los Objetivos de Desarrollo Sostenible, regar solo cuando hace falta contribuye al uso eficiente del agua (ODS 6).

[FALTA: si hicieron encuesta o tienen datos locales, ponerlos aquí. Sin evidencia, la problemática es un supuesto.]

## Objetivos

**General:** construir un prototipo que mida la humedad del suelo de una maceta y la riegue automáticamente cuando esté seca.

**Específicos:**
1. Leer la humedad del suelo con un sensor capacitivo y convertirla a porcentaje mediante calibración.
2. Activar una bomba de agua con un relé cuando la humedad baje de un umbral (50 %).
3. Diseñar y fabricar una PCB propia que conecte el ESP32, el sensor, el relé, la bomba y la batería.
4. Documentar el diseño, las pruebas y los resultados.

## Alcance

**Incluye:** una maceta, un sensor, una bomba, riego por pulsos de 5 s, monitoreo por el monitor serie.

**No incluye (en esta versión):** varias macetas, aviso con LED o zumbador, conexión WiFi o aviso al celular, sensor de nivel del depósito. Estas ideas aparecen en el diagrama tecnológico como diseño objetivo, pero no se implementaron.

## Cronograma

Fechas tomadas del historial del repositorio.

| Fecha | Hito |
|---|---|
| Inicio de noviembre 2026 | Planteamiento del problema y requerimientos (primer diseño con Arduino Uno). |
| 11 nov 2026 | Primer diagrama de bloques. |
| 15 nov 2026 | Cambio a ESP32 por indicación del profesor; diagrama actualizado. |
| 2 dic 2026 | Primera versión de la PCB en KiCad. |
| 15 dic 2026 | Código del sistema en MicroPython. |
| [FALTA] | Fabricación de la PCB, soldadura, pruebas, case. |
| [FALTA] | Entrega final. |
# Conclusiones y recomendaciones

## Conclusiones

[FALTA: escribirlas después de las pruebas. Cada conclusión debe responder a un objetivo de la página Contexto y apoyarse en un resultado medido. Por ejemplo: "El sensor distingue tierra seca de tierra húmeda: lecturas de X y Y".]

## Recomendaciones para trabajos futuros

- Unificar el pin del relé entre PCB y código y evitar pines de arranque del ESP32 (GPIO0, 2, 5, 12, 15).
- Reemplazar la pila de 9 V por un adaptador de 5 V o una batería recargable.
- Reemplazar el módulo relé por un MOSFET de nivel lógico con diodo de protección (más barato, silencioso y sin desgaste).
- Detectar fallas: sensor desconectado y depósito vacío (por ejemplo, si después de dos riegos la humedad no sube, detener la bomba y avisar).
- Agregar aviso visual (LED) o sonoro (zumbador) y, más adelante, aviso al celular por WiFi.
- Ampliar a varias macetas usando las demás entradas del ADC1 (GPIO32–39).

## Referentes

- Guía del curso: Taller de Ingeniería Electrónica, UNAL — https://github.com/johnnycubides/taller-ing-electronical-UNAL
- Documentación de MicroPython para ESP32 — https://docs.micropython.org/en/latest/esp32/quickref.html
- Hoja de datos del ESP32 (Espressif) — https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf
- KiCad — https://www.kicad.org/
- [FALTA: tutoriales, videos o código base que hayan consultado.]
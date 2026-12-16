# Diseño e implementación de software

El programa está escrito en **MicroPython** y corre en el ESP32. Archivo: [`src/main.py`](https://github.com/jaramirezri-boop/Sistema-de-riego-automatico/blob/main/src/main.py).

## Funcionamiento

1. Configura el pin del relé como salida y lo deja apagado (la bomba no arranca al encender).
2. Configura el ADC en GPIO34 con atenuación de 11 dB para leer de 0 a ~3,3 V.
3. Cada ciclo toma **7 lecturas** separadas 50 ms y las promedia para reducir el ruido.
4. Convierte la lectura a porcentaje con la calibración: `VALOR_SECO = 3475` (~2,8 V) equivale a 0 % y `VALOR_HUMEDO = 1960` (~1,58 V) a 100 %. El resultado se limita entre 0 y 100 %.
5. Si la humedad es menor que **50 %**, activa el relé (en LOW) durante **5 s**.
6. Espera **10 s** y repite.

## Diagrama de flujo del programa

```mermaid
flowchart TD
    A([Inicio]) --> B[Configurar relé en GPIO22<br/>y dejarlo apagado]
    B --> C[Configurar ADC en GPIO34<br/>atenuación 11 dB]
    C --> D[Tomar 7 lecturas<br/>cada 50 ms y promediar]
    D --> E[Convertir a % con<br/>VALOR_SECO y VALOR_HUMEDO<br/>y limitar a 0–100 %]
    E --> F[Imprimir lectura y %<br/>por el puerto serie]
    F --> G{humedad &lt; 50 %?}
    G -- Sí --> H[Relé ON: bomba encendida]
    H --> I[Esperar 5 s]
    I --> J[Relé OFF: bomba apagada]
    J --> K[Esperar 10 s]
    G -- No --> K
    K --> D
```

*Figura 1: diagrama de flujo de `src/main.py`.*

## Pruebas unitarias

| Archivo | Qué prueba |
|---|---|
| [`prueba_sensor_humedad.py`](https://github.com/jaramirezri-boop/Sistema-de-riego-automatico/blob/main/src/pruebas/prueba_sensor_humedad.py) | Imprime promedio, mínimo, máximo y voltaje del sensor para calibrar seco y húmedo. |
| [`prueba_rele_bomba.py`](https://github.com/jaramirezri-boop/Sistema-de-riego-automatico/blob/main/src/pruebas/prueba_rele_bomba.py) | Enciende y apaga el relé 3 veces para comprobar que conmuta con 3,3 V y que la bomba arranca. |

[FALTA: resultados en la página de Evidencias.]

## Interacción con otras interfaces

El único medio de comunicación es el **puerto serie USB**: el programa imprime la lectura cruda y el porcentaje, que se ven en el monitor serie de Thonny en el PC. No se usa WiFi ni Bluetooth en esta versión.

## Otras herramientas

- **Thonny**: editor y carga de archivos a la placa. [FALTA: confirmar]
- **Firmware MicroPython para ESP32**. [FALTA: versión]
- **KiCad** para la PCB. [FALTA: versión]

## Limitaciones conocidas del código

- No detecta fallas: si el sensor se desconecta o el depósito se queda sin agua, sigue regando cada 15 s.
- Con riego de 5 s cada 15 s mientras la tierra esté seca, puede regar de más antes de que el agua llegue al sensor. Un tiempo de espera mayor después de regar reduciría ese riesgo.
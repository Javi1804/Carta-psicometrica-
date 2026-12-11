# Carta Psicométrica Interactiva — Guía de autoestudio

Guía visual e interactiva para aprender el uso de la carta psicrométrica: teoría, ubicación de puntos, lectura de propiedades, procesos sobre la carta y balances de materia en secadores y condensadores. Organizada en **tres partes**: ① Contexto e importancia, ② Uso de la carta (lectura, ubicación, ejemplos y práctica con simuladores), ③ Aplicaciones y balances (procesos, secadores, condensadores, casos y práctica). Un solo archivo (`index.html`), sin build: las tres cartas impresas del curso van embebidas en base64. Índice con nav fija, resaltado de sección activa (scroll-spy) y soluciones paso a paso. Los diagramas de bloques usan ruteo ortogonal (líneas rectas).

## Contenido

| Sección | Qué incluye |
|---|---|
| **Parte 1** | **Contexto e importancia** |
| **01 · Por qué** | Sensación térmica en Barranquilla (39 °C → 55 °C) y anatomía del aire húmedo |
| **02 · Condensable** | Base conceptual (y_w·P vs P_sat) y ejercicio resuelto del material de clase (aire a 100 °C, 5260 mmHg: rocío, sobrecalentamiento, condensación por enfriamiento y por compresión) |
| **02 · Propiedades** | Las 7 propiedades (bs, bh, pr, hr, W, h, v), las cartas impresas del curso (capítulo 13 en g/kg y UPM en kg/kg, embebidas en el HTML), tabla de lectura de cada familia de líneas |
| **04 · Simulador de estado** | Carta interactiva: toca cualquier punto y se leen las 7 propiedades en tiempo real, con las líneas de construcción dibujadas |
| **01·B · Componente condensable** | Base conceptual (y_w·P vs P_sat) y el ejercicio resuelto del material de clase (aire a 100 °C, 5260 mmHg, 10 % mol de agua: rocío, sobrecalentamiento, condensación por enfriamiento y por compresión) |
| **04 · Leer y ubicar** | Laboratorio «lectura propiedad por propiedad» (cómo se lee bs, W, hr, pr, bh, h y v, uno a uno sobre la carta) + animación de ubicación según el par medido (bs+bh, bs+hr, bs+W, bs+pr), con ejemplos aleatorios ilimitados |
| **05 · Procesos** | Simulador de calentamiento, enfriamiento (con cruce del punto de rocío y conteo de condensado), evaporación y deshumidificación sobre la carta |
| **06 · Aplicaciones** | 5 casos con diagramas de bloques rotulados: secador de laboratorio, secado de soya, condensador de aire acondicionado, sensación térmica y zona de confort |
| **· Balance lab ·** | Calculadora de secador y condensador: ṁ_AS = V̇/v, agua transferida = ṁ_AS·ΔW, en kg/min y t/día |
| **07 · Ejemplos resueltos** | 4 lecturas clásicas de la carta con solución plegable y verificación con presiones |
| **08 · Ejercicios** | 6 ejercicios con solución, incluida la comparación del mismo secador a nivel del mar y a 2250 m, con la carta impresa de 77,1 kPa |
| **09 · Síntesis** | Las cinco ideas clave del tema |

El selector de altitud cambia la presión de cálculo (0 m/1 atm, 750, 1500, 2250 y 3000 m), replicando la serie de cartas del material de referencia.

## Cómo publicarlo (GitHub Pages)

1. Sube `index.html` a un repositorio (raíz o carpeta `/docs`).
2. En **Settings → Pages**, elige la rama y la carpeta como fuente.
3. Abre `https://<usuario>.github.io/<repo>/`.

Todo el CSS y el JS van incrustados en el único archivo HTML; no requiere servidor.

## Verificación

- Motor psicrométrico validado contra las ecuaciones ASHRAE (librería PsychroLib): 10 de 10 magnitudes dentro de tolerancia (hr, W, pr, h, v, bh, balance de secador).
- Pruebas de comportamiento ejecutadas sobre el propio archivo con DOM emulado: lectura del estado, animación, procesos, cambio de altitud y balances — sin errores de consola.

## Créditos y licencias

- Cartas de referencia por altitud (0–3000 m): prof. F. J. Arranz, Universidad Politécnica de Madrid (datos ASABE D271.2), licencia [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- Cálculos del simulador: ecuaciones psicrométricas ASHRAE (presión de saturación por Magnus, líneas de bulbo húmedo por Carrier) evaluadas en JavaScript a la presión seleccionada.
- Material base del curso: «8.2 Humedad y 8.3 Carta Psicométrica» y capítulo 13 de Psicrometría, Universidad del Atlántico.
- Sensación térmica: [El Tiempo](https://www.eltiempo.com/colombia/barranquilla/barranquilla-vive-jornadas-de-calor-extremo-sensacion-termica-llega-a-55-c-y-el-ideam-mantiene-alertas-por-incendios-en-el-atlantico-3587273), [Pulzo](https://www.pulzo.com/nacion/alerta-roja-barranquilla-por-alta-temperatura-sensacion-es-55-PP5307192), [El Espectador](https://www.elespectador.com/ambiente/investigadores-advierten-sobre-los-riesgos-por-el-calor-en-ciudades-como-barranquilla/). Zona de confort: ANSI/ASHRAE 55.

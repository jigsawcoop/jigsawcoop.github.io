# 🧩 Jigsaw – Técnica del Rompecabezas

Herramienta web para aplicar la **técnica de aprendizaje cooperativo Jigsaw** en el aula. Sin instalación, sin servidor, sin dependencias: abre el archivo `index.html` en cualquier navegador.

## ¿Qué es la técnica Jigsaw?

El Jigsaw (rompecabezas) es una estrategia de aprendizaje cooperativo en la que cada alumno es responsable de una parte del contenido y debe enseñársela al resto del grupo. Se desarrolla en tres fases:

1. **Grupos base** — Se forman grupos heterogéneos. Cada miembro recibe un subtema distinto y lo prepara individualmente.
2. **Grupos de expertos** — Los alumnos con el mismo subtema se reúnen para profundizar y preparar cómo explicarlo.
3. **Vuelta al grupo base** — Cada experto regresa a su grupo y enseña su parte. El equipo construye así el conocimiento completo del tema.

## Uso

1. Abre `index.html` en el navegador.
2. Introduce los nombres de los alumnos (uno por línea).
3. Define el número de subtemas (2–6) y sus nombres.
4. Pulsa **Formar grupos** para generar los grupos automáticamente.
5. Avanza por las tres fases con el botón **Siguiente fase**.
6. Usa el temporizador integrado para gestionar los tiempos de cada fase.

## Funcionalidades

- Formación aleatoria de grupos con distribución equilibrada de subtemas.
- Los alumnos sobrantes se asignan como **co-expertos** (★) en grupos existentes.
- Botón de redistribución aleatoria en cualquier momento.
- Temporizador configurable con indicadores visuales de advertencia.
- Vista de impresión optimizada.
- Idiomas disponibles: **Español, Català, Galego, Euskara, English** (detección automática del navegador, guardado en `localStorage`).

## Requisitos

Ninguno. Solo un navegador moderno.

## Licencia

MIT

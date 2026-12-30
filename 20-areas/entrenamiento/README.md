# Entrenamiento

Gemini es el entrenador del día a día. Este repositorio es el respaldo: si se borra un chat o se empieza uno nuevo, se importa el repositorio y Gemini retoma desde aquí.

## Archivos

- `estado-actual.md`: lo vigente hoy (bloque, objetivos, última sesión, próximo ajuste). Se reemplaza en cada respaldo.
- `decisiones.md`: historial de ajustes y motivos.
- `programa/`: programa de boxeo por bloque o mes.
- `reportes/`: un archivo por sesión, `AAAA-MM-DD.md`.
- `progreso.csv`: una fila por sesión, para cargas y volumen.

## Flujo

1. Después de cada sesión, mandas el reporte a Gemini.
2. Gemini responde con el ajuste para la siguiente sesión y al final entrega un bloque **Respaldo**.
3. Mandas ese bloque y el reporte a Claude, que actualiza el repositorio.

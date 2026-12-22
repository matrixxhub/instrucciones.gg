# IA Video Studio: videos animados generados con código

Kit de trabajo para Claude Code y agentes compatibles. El objetivo es producir videos verticales narrativos e ilustrados con escenas programadas, personajes por capas, cámara 2D, textos, narración, música y efectos.

## Concepto
El código controla composición, tiempo, movimiento, cámara, subtítulos y audio. No es obligatorio dibujar cada píxel con código: se pueden usar assets PNG, SVG, ilustraciones o modelos 3D.

## Stack recomendado
- **Remotion + React + TypeScript:** motor principal para historias ilustradas, personajes, texto, subtítulos, transiciones y audio.
- **FFmpeg + ffprobe:** mezcla, conversión y validación audiovisual.
- **Motion Canvas:** alternativa para gráficos y animación vectorial procedural.
- **Manim:** especializado en matemáticas y explicaciones científicas.

## Arranque
1. Lee `00_INSTRUCCIONES_IA/CLAUDE.md`.
2. Lee `00_INSTRUCCIONES_IA/AGENTS.md`.
3. Lee `08_REFERENCIAS_GITHUB/REPOSITORIOS.md`.
4. Inspecciona el video de referencia que el usuario proporcione.
5. Crea análisis, guion y storyboard antes de programar.
6. Renderiza primero un animatic corto y ejecuta QA.
7. Conserva proyecto fuente, assets, licencias y MP4 final.

No instalar repositorios a ciegas ni copiar proyectos completos sin revisar licencia y dependencias.
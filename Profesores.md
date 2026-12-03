# Profesores: evaluar proyectos hechos con IA

Con un agente, producir código ya no demuestra competencia de ingeniería. Lo que se evalúa es el **proceso**, con evidencia.

## La rúbrica
[`auditoria/rubrica.md`](https://github.com/ovelazquezj/spec-driven-development-ai-workshop/blob/main/auditoria/rubrica.md): siete criterios. Calidad de los requisitos (20 %), supuestos y preguntas
abiertas (10 %), arquitectura (20 %), dirección del agente (15 %), verificación con seguridad (15 %), control de cambios y relevo (15 %)
y producto funcionando (5 %).

## El script
[`auditoria/verificar_trazabilidad.py`](https://github.com/ovelazquezj/spec-driven-development-ai-workshop/blob/main/auditoria/verificar_trazabilidad.py) revisa la cadena requisito → diseño → código →
verificación en la bitácora, los CR y que los commits citen IDs. En un Codespace no hay que instalar nada:
```bash
python3 auditoria/verificar_trazabilidad.py <carpeta del proyecto>
```
Lo que marque **CRÍTICO** es lo que falta.

## Qué pedir
- El repositorio (reglas del agente, `docs/`, código, pruebas e historial de Git) y la salida del script.
- Una defensa oral de 5 minutos: una decisión de la pareja, una decisión de diseño, el CR y una función del código que tú elijas.

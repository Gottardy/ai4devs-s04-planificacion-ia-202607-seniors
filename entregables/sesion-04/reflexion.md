# Reflexión sobre el proceso de Planificación con IA

Me sorprendió la capacidad de la IA para estructurar criterios de aceptación detallados en formato Given/When/Then manteniendo la trazabilidad con las restricciones del PRD cuando se le imponen reglas estrictas de no-hallucination. Lo que requirió mayor ajuste fue evitar que asumiera decisiones de diseño técnico implícitas en los casos de borde.

El patrón "AI as poke-holes" demostró ser la etapa de mayor valor del ejercicio: reveló problemas críticos como el desfase de zonas horarias y la distinción entre eventos de día completo u horas fijas que no eran evidentes al leer los criterios iniciales. Esta técnica transforma el uso de la IA de un simple generador de texto a un auditor crítico de producto.

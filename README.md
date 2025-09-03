# Actividad 1: introducción devops, devsecops

**Autor:** Aaron Davila Santos
**Tiempo invertido:** hh:mm
**Fecha:** 2 de septiembre de 2025

---

### Contexto del entorno

Esta actividad se desarrolló en un entorno Ubuntu-Linux. Se utilizaron comandos de Bash en la terminal para las comprobaciones y el navegador Google Chrome 
para la recolección de evidencia 
visual.

### 4.1 DevOps vs. Cascada Tradicional

El desarrollo de software ha evolucionado desde modelos secuenciales y rígidos hacia ciclos iterativos y colaborativos. Las metodologías de Cascada y DevOps 
representan dos visiones 
fundamentalmente opuestas sobre cómo gestionar la complejidad, el riesgo y la velocidad en la entrega de valor.

![Comparacion Cascada vs DevOps](./imagenes/devops-vs-cascada.png)

El modelo en Cascada, descrito formalmente por primera vez por Winston W. Royce en 1970, es un proceso lineal donde cada fase (diseño, desarrollo, pruebas) 
debe completarse antes de que la 
siguiente comience. Irónicamente, el propio Royce identificó este modelo como inherentemente riesgoso, ya que el feedback crucial de las pruebas no llega 
hasta el final del ciclo, momento 
en el cual corregir errores es exponencialmente más costoso y complejo.

En contraste, DevOps representa un cambio cultural y técnico que busca unificar el desarrollo (Dev) y las operaciones (Ops) en un ciclo de vida continuo. Su 
base se fundamenta en los "Tres 
Caminos" descritos en el DevOps Handbook. El Primer Camino se enfoca en acelerar el flujo de trabajo desde la idea hasta el cliente, gestionando el trabajo 
en pequeños lotes para evitar 
cuellos de botella. El Segundo Camino consiste en crear bucles de feedback rápidos en cada etapa del proceso, lo que permite detectar y corregir errores de 
forma inmediata, reduciendo 
drásticamente el riesgo de los despliegues. Finalmente, el Tercer Camino fomenta una cultura de experimentación y aprendizaje continuo.

#### Contexto donde un enfoque secuencial es razonable
A pesar de las ventajas de DevOps, un enfoque cercano a **Cascada** sigue siendo una opción válida en contextos donde las regulaciones son extremadamente 
estrictas y el riesgo de un fallo 
es catastrófico, como en el desarrollo de software para **sistemas de aviónica**.

Para justificar esta elección, se pueden usar los siguientes criterios verificables:

1.  **Certificación Regulatoria Estricta:** El software debe pasar obligatoriamente por certificaciones como la **DO-178C**, que exige una trazabilidad 
completa desde los requisitos hasta 
el código, un proceso que se adapta bien a un modelo secuencial.
2.  **Seguridad como Prioridad Absoluta:** La seguridad y la fiabilidad del sistema prevalecen sobre la velocidad de entrega. Cualquier fallo podría tener 
consecuencias fatales, por lo que 
se requiere una verificación exhaustiva antes de cualquier despliegue.

El **trade-off** es claro: se sacrifica **velocidad y flexibilidad** para ganar un nivel máximo de **conformidad, seguridad y predictibilidad** en el 
producto final.

---

### 4.2 Ciclo Tradicional de Dos Pasos y Silos

El modelo tradicional de "construcción y operación" se caracteriza por la existencia de silos organizacionales, donde los equipos de Desarrollo (Dev), QA y 
Operaciones (Ops) trabajan de forma independiente. Esta fragmentación provoca fricción, ciclos de retroalimentación lentos y una tendencia a culpar a otros 
equipos cuando surgen problemas.

![Silos organizacionales entre equipos](./imagenes/silos-equipos.png)

Este ciclo sin integración continua presenta al menos dos limitaciones críticas:

1.  **Grandes Lotes de Trabajo e Integración Tardía:** El trabajo se acumula en cada fase y se entrega en grandes "explosiones" de cambios. Esto prolonga los 
ciclos de actualización y provoca que la integración final sea compleja y costosa, dificultando la detección temprana de errores.
2.  **Objetivos Contradictorios y Falta de Contexto:** Los equipos tienen incentivos diferentes, como acelerar el desarrollo por un lado y priorizar la 
calidad o estabilidad por otro, generando tensiones. Esta división crea una asimetría de información donde cada equipo carece del contexto del otro, 
dificultando la resolución de problemas.

#### Anti-Patrones y su Impacto en Incidentes

Esta separación se manifiesta en anti-patrones que agravan los problemas en producción:

* **"Lanzar por encima del muro" (Throw over the wall):** Este anti-patrón ocurre cuando el equipo de desarrollo entrega el código a operaciones y se 
desentiende de su ciclo de vida en producción. **Esto agrava los incidentes** al aumentar el **MTTR (Tiempo Medio de Reparación)**, ya que el equipo de 
operaciones carece del contexto para diagnosticar fallos rápidamente y debe devolver el problema al equipo de desarrollo, perdiendo tiempo crítico.
* **Seguridad como Auditoría Tardía:** En este modelo, la seguridad se considera un paso final en el proceso, lo que lleva a la detección tardía de 
vulnerabilidades. **Esto agrava los incidentes de seguridad** porque un hallazgo crítico puede forzar un **retrabajo masivo** y costoso. A menudo, la presión 
por cumplir fechas de entrega obliga a aplicar soluciones temporales, acumulando deuda técnica y aumentando el riesgo en el sistema.

---

### 4.3 Principios y Beneficios de DevOps

Los principios de DevOps se materializan en prácticas como la Integración Continua (CI) y la Entrega Continua (CD), que transforman la manera en que el 
código se convierte en valor para el usuario. La **Integración Continua (CI)** se basa en que los desarrolladores realicen pequeños y frecuentes cambios en 
el código, los cuales son integrados y validados de forma automática para detectar errores de inmediato y evitar su acumulación. Por su parte, la **Entrega 
Continua (CD)** extiende este principio al automatizar el despliegue de cada cambio que pasa las pruebas, garantizando que el software pueda ser lanzado a 
producción en cualquier momento de forma fiable. Ambas prácticas fomentan la colaboración al requerir que los equipos compartan la responsabilidad sobre el 
pipeline automatizado.

Una práctica **Agile** que alimenta directamente las decisiones del pipeline es la **retrospectiva**. En estas reuniones, los equipos analizan qué funcionó 
bien y qué no. Por ejemplo, si el equipo detecta que un tipo recurrente de error está llegando a los entornos de prueba, puede tomar la decisión de añadir un 
nuevo paso de pruebas estáticas (linting) o de seguridad en el pipeline de CI. De esta forma, una decisión colaborativa surgida de una práctica Agile se 
traduce en una mejora tangible y automatizada en el pipeline, bloqueando futuros errores de ese tipo.

Para medir la mejora en la colaboración Dev-Ops, se puede utilizar un **indicador observable** como el **"Tiempo de Ciclo del Pull Request" (PR Cycle Time)**.

* **Definición:** Mide el tiempo total desde que un desarrollador abre un *Pull Request* hasta que el código contenido en él es desplegado exitosamente en 
producción. Este indicador refleja la eficiencia en la revisión de código (colaboración), la velocidad del pipeline de CI/CD (automatización) y la agilidad 
del proceso de despliegue.
* **Cómo se recolectaría:** No se necesitan herramientas pagas. Se puede crear un script simple que utilice las APIs de plataformas de control de versiones 
(como GitHub o GitLab) para obtener la fecha de apertura de un PR y la fecha de su despliegue (que se puede registrar mediante un tag de Git o un log de 
despliegue). Al promediar este tiempo entre diferentes despliegues, una tendencia a la baja es una señal clara de una mejora en la colaboración y la 
eficiencia del equipo.

---
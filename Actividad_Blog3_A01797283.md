# Blog #3 | Lo que no vemos también representa un riesgo

**Autor:** Eduardo Flores Yepez  
**Matrícula:** A01797283  
**Programa:** Maestría en Ciberseguridad, Tecnológico de Monterrey  
**Materia:** Configuración de activos y gestión de vulnerabilidad  
**Módulo:** 3. Gestión de Superficies de Ataque y Cierre Integral del Curso  
**Fecha de entrega indicada:** 29 de noviembre de 2026

---

## 1. Ver la infraestructura desde afuera

Algo que me llevo de este último módulo es que conocer la infraestructura de una organización no necesariamente significa conocer todo lo que está expuesto. Podemos tener un inventario actualizado según nuestros procedimientos internos, un programa de vulnerabilidades y responsables asignados, pero ¿qué sucede con los servicios que nunca entraron en ese inventario?

La gestión de superficies de ataque (ASM, por sus siglas en inglés) me permitió abordar esa pregunta desde otra perspectiva. Como desarrollador web, normalmente estoy del lado de quien construye, integra y publica servicios. Me interesa que una aplicación funcione, que las integraciones respondan y que los cambios no afecten la experiencia del usuario. En este módulo pude relacionar esa forma de trabajar con la necesidad de revisar qué información y servicios quedan disponibles desde el exterior, incluso cuando no era nuestra intención publicarlos.

## 2. Meridiano Industrial: cuando el inventario no coincide con la realidad

La actividad que más destaco es la **Herramienta #4**, en la que trabajé con un panel de gestión de superficies de ataque de **Meridiano Industrial**. El laboratorio simulaba el descubrimiento externo que puede realizar una plataforma como [Censys](https://docs.censys.com/docs/asm-quick-start-guide), y permitía relacionar los resultados con el inventario oficial, las configuraciones observadas y las vulnerabilidades conocidas.

El panel mostraba **19 hosts, 23 servicios abiertos, 17 productos distintos y 10 certificados TLS**. Al comparar los resultados con el inventario encontré que **10 de los 19 hosts observados no estaban inventariados, es decir, un 52.6 %**. Además, **dos activos declarados internos eran visibles desde Internet** y **dos certificados estaban vencidos**.

Más allá de las cifras, lo que me pareció importante fue entender sus implicaciones. Si un activo no tiene un responsable identificado, ¿quién revisa sus actualizaciones?, ¿quién recibe una alerta cuando aparece una vulnerabilidad?, ¿quién decide si todavía es necesario mantenerlo disponible? El problema no termina en la exposición técnica: también existe una falta de responsabilidad operativa.

Durante la correlación de activos tuve que evitar asumir que dos componentes eran iguales únicamente porque pertenecían al mismo fabricante. El inventario registraba un software de ingeniería **Rockwell Studio 5000**, mientras que el descubrimiento externo mostraba un controlador **ControlLogix 5570**. Están relacionados, pero no son el mismo activo. Esta diferencia me recordó que automatizar una comparación sin validar sus criterios puede generar una falsa sensación de cobertura.

También entendí que un puerto abierto no representa automáticamente una vulnerabilidad. Un servicio DNS público puede tener una razón válida para estar disponible; un controlador industrial o una consola administrativa expuesta requieren una justificación muy distinta. El objetivo no es cerrar todo, sino conservar únicamente la exposición necesaria y protegerla de acuerdo con su función.

## 3. Reducir la exposición antes de intentar corregirlo todo

En el módulo anterior trabajé con CVSS, el catálogo KEV de CISA y la National Vulnerability Database (NVD). En este laboratorio retomé esas fuentes, pero incorporé una pregunta adicional: **¿existe realmente una ruta de acceso hacia el componente vulnerable?**

CVSS permite comunicar la severidad técnica, mientras que KEV aporta evidencia de explotación conocida y NVD facilita la consulta de información sobre vulnerabilidades. Ninguna de estas fuentes, por sí sola, confirma que un activo específico de una empresa esté afectado. Para llegar a esa conclusión necesitamos revisar versiones, configuraciones, condiciones de explotación y exposición.

Un ejemplo del laboratorio fue la presencia de controladores industriales accesibles desde Internet. Actualizar inmediatamente el firmware podría generar una interrupción en la producción. Sin embargo, esperar al siguiente mantenimiento sin hacer nada tampoco sería una respuesta adecuada. La estrategia que propuse fue **separar la contención de la corrección definitiva**: restringir primero el acceso externo y preparar después la actualización durante el paro programado de planta.

Esta decisión me parece especialmente relevante porque muestra que reducir el riesgo no siempre equivale a instalar un parche. Retirar un servicio que ya no se utiliza, restringir accesos administrativos o segmentar una red pueden ser medidas más oportunas mientras se prepara una solución definitiva. Eso sí, una mitigación temporal debe tener un responsable y una fecha de revisión; de lo contrario, puede terminar convirtiéndose en una excepción permanente.

Otra parte significativa fue traducir los resultados a un mensaje para el comité directivo. Explicar el impacto sobre la continuidad de la planta y solicitar decisiones concretas de presupuesto y autorización resultó más útil que limitarse a presentar una lista de vulnerabilidades. La seguridad también requiere saber comunicar por qué una intervención merece prioridad.

## 4. Cómo lo relaciono con mi trabajo en comercio electrónico

En mi contexto profesional trabajo con plataformas de comercio electrónico, integraciones con sistemas ERP, APIs y servicios de terceros. Una tienda en línea no se limita a lo que el cliente observa en el navegador: detrás existen procesos de inventario, pagos, pedidos, datos de clientes y diferentes componentes que intercambian información.

Un ejemplo hipotético sería un entorno de pruebas creado para validar una integración antes de una campaña comercial. Una vez terminada la campaña, el equipo podría dejar de utilizarlo, pero eso no significa que su dominio, sus servicios o sus permisos hayan desaparecido. Si nadie se encarga de retirarlo, puede seguir formando parte de la superficie de ataque aunque ya no aporte valor al negocio.

Otro ejemplo es una API de consulta de pedidos. Que el sitio no muestre un enlace hacia ella no significa que sea inaccesible. Su seguridad debe depender de controles efectivos de autenticación y autorización, no de que su dirección sea poco conocida. Desde desarrollo, esto implica considerar la exposición desde el diseño y no solamente después de publicar una funcionalidad.

Me gustaría llevar este aprendizaje a un proceso sencillo que complemente las liberaciones de software:
- Mantener un registro de dominios, subdominios, APIs y ambientes, con responsables y propósito de negocio.
- Comparar periódicamente ese registro con el descubrimiento externo autorizado.
- Revisar dependencias, certificados y configuraciones antes y después de cambios relevantes.
- Retirar ambientes temporales cuando dejen de ser necesarios y revocar sus accesos.
- Vincular cada hallazgo con un ticket, una prioridad y evidencia de que la exposición fue corregida.

En plataformas administradas por proveedores, también sería necesario distinguir qué componentes están bajo nuestro control y cuáles requieren coordinación con el tercero. No tendría sentido ejecutar pruebas fuera del alcance autorizado ni asumir que contratar una plataforma elimina todas nuestras responsabilidades de seguridad.

## 5. Una noticia que ayuda a entender el problema

Un caso que relaciono con este aprendizaje es **Log4Shell**, la vulnerabilidad **CVE-2021-44228** divulgada en diciembre de 2021. [CISA publicó una alerta sobre Apache Log4j](https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-356a) que documenta el problema y las recomendaciones de atención. Aunque no es una noticia reciente, sigue siendo un ejemplo útil de lo difícil que puede ser identificar una dependencia vulnerable cuando forma parte de aplicaciones y productos que no siempre se conocen por completo.

Desde mi perspectiva, la lección no es únicamente actualizar una biblioteca. Es tener la capacidad de responder qué sistemas la utilizan, quién los administra, cuáles están expuestos y cómo se puede comprobar que la corrección llegó a todos los componentes afectados. Un inventario de servidores por sí solo no necesariamente responde esas preguntas; también necesitamos visibilidad sobre software, dependencias y relaciones entre servicios.

## 6. Reflexión final: los tres módulos como un mismo proceso

Al revisar el curso completo, encuentro una relación bastante clara entre los tres módulos. En el primero trabajé con Snipe-IT, la gestión de activos y el control de configuraciones. Aprendí la importancia de tener una referencia confiable sobre lo que existe, quién lo administra y cómo se autorizan los cambios.

En el segundo módulo, mediante HostedScan, Google Gruyere, KEV y NVD, pude relacionar esa información con la identificación y evaluación de vulnerabilidades. En el proyecto de Zero Day Coffee, una cadena ficticia de 11 sucursales, mi aportación se enfocó en el descubrimiento, la validación y la priorización de hallazgos. Ahí entendí que una puntuación técnica no basta para decidir qué corregir primero: también importa el contexto del negocio y la posibilidad de explotación.

Finalmente, el ejercicio de Meridiano Industrial me permitió cuestionar la cobertura de todo ese proceso. Si el inventario no contempla un activo expuesto, el programa de vulnerabilidades podría no evaluarlo y el control de cambios podría no tener registro de sus modificaciones. Por eso considero que la gestión de superficies de ataque no sustituye a los módulos anteriores, sino que los retroalimenta.

Podría resumir mi aprendizaje con tres preguntas: **¿qué tenemos?, ¿qué debilidades presenta? y ¿qué estamos exponiendo realmente?** Las respuestas deben revisarse continuamente porque la infraestructura cambia, las dependencias evolucionan y aparecen nuevas amenazas.

También me llevo una reflexión sobre las métricas. No necesariamente una empresa que descubre más vulnerabilidades está empeorando su seguridad; quizá está mejorando su visibilidad. Por eso mediría la cobertura de activos, el tiempo que tarda en asignarse un responsable a una exposición desconocida y la cantidad de hallazgos cuyo cierre fue comprobado. Contar reportes no es lo mismo que medir reducción de riesgo.

Como ingeniero en computación y estudiante de la maestría, considero que el principal cambio está en cómo quiero incorporar la seguridad a mis decisiones de desarrollo. No quiero que sea una revisión aislada al final de un proyecto, sino una práctica que acompañe el diseño, la implementación, la operación y el retiro de los servicios. La reflexión que me deja el curso es que publicar una funcionalidad también implica asumir responsabilidad por lo que queda expuesto después de su liberación.

---

## Referencias y recursos

- Haber, M. J., & Hibbert, B. (2018). *Asset attack vectors: Building effective vulnerability management strategies to protect organizations*. Apress. https://learning.oreilly.com/library/view/asset-attack-vectors/9781484236277/
- Kaufmann, M. J. (2024). *Moving from vulnerability management to exposure management*. O'Reilly Media. https://learning.oreilly.com/library/view/moving-from-vulnerability/9781098173241/
- Censys. (s. f.). *Attack Surface Management: Quick Start Guide*. https://docs.censys.com/docs/asm-quick-start-guide
- CISA. (s. f.). *Known Exploited Vulnerabilities Catalog*. https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- CISA. (2021). *Mitigating Log4Shell and other Log4j-related vulnerabilities (Alert AA21-356A)*. https://www.cisa.gov/news-events/cybersecurity-advisories/aa21-356a
- NIST. (s. f.). *National Vulnerability Database*. https://nvd.nist.gov/
- FIRST. (s. f.). *Common Vulnerability Scoring System*. https://www.first.org/cvss/
- Tecnológico de Monterrey. (2026). *Panel ASM Meridiano Industrial*. Material de laboratorio del curso.
- Flores Yepez, E. (2026). *Actividad Herramienta #4: Gestión de Superficies de Ataque con KEV, NVD y Censys*. Reporte académico propio.

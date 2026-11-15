# Blog #2 | Gestión de vulnerabilidades y amenazas: de encontrar fallas a tomar decisiones

**Autor:** Eduardo Flores Yepez  
**Matrícula:** A01797283  
**Programa:** Maestría en Ciberseguridad, Tecnológico de Monterrey  
**Materia:** Configuración de activos y gestión de vulnerabilidad  
**Módulo:** 2. Gestión de Vulnerabilidades y Amenazas  
**Fecha de entrega indicada:** 15 de noviembre de 2026, 23:59

> **Nota de edición:** Esta es una propuesta de reflexión personal para revisar antes de publicar. El caso Zero Day Coffee es académico y el programa descrito es una propuesta, no una implementación real. Ajusta cualquier afirmación sobre lecturas o experiencias para que corresponda a lo que efectivamente realizaste.

---

## Entrada de blog lista para adaptar y publicar

### Introducción: identificar una vulnerabilidad no significa que ya se esté gestionando

Durante el segundo módulo de la materia *Configuración de activos y gestión de vulnerabilidad* trabajé un tema que, aunque parece muy técnico, tiene consecuencias directas sobre la operación de cualquier empresa: cómo identificar vulnerabilidades, determinar cuáles representan un riesgo importante y darles seguimiento hasta comprobar que fueron atendidas.

Al comenzar, podía pensar en la gestión de vulnerabilidades principalmente como escanear equipos, obtener un listado de hallazgos y aplicar actualizaciones. Sin embargo, al desarrollar el proyecto del módulo me quedó mucho más claro que el reto no es generar reportes, sino convertir esos resultados en decisiones justificadas. Un escáner puede detectar decenas de problemas, pero no necesariamente indica cuál debe atenderse primero si desconoce la importancia de cada sistema para el negocio.

Esta diferencia entre detectar y gestionar fue una de las ideas más valiosas del módulo. También me permitió conectar lo aprendido con el desarrollo de software y la operación de plataformas de comercio electrónico, donde una corrección de seguridad mal ejecutada puede provocar una interrupción tan seria como la vulnerabilidad que se intenta solucionar.

### 1. Del inventario de activos al programa de vulnerabilidades

En el primer módulo trabajamos la gestión de activos, las líneas base de configuración y el control de cambios. En el segundo, retomamos esa base para responder otra pregunta: ahora que sabemos qué tecnología tiene la organización, ¿cómo identificamos qué tan expuesta está y qué hacemos con esa información?

La actividad principal fue el **Proyecto #2: Programa integral de gestión de vulnerabilidades y su implementación**, desarrollado en equipo sobre **Zero Day Coffee**, una empresa ficticia de cafeterías con 11 sucursales en Ciudad de México. En el escenario, la operación depende de terminales de punto de venta (POS), un ERP, infraestructura de red y una aplicación de lealtad que maneja información de clientes.

El proyecto partió de una evaluación de madurez que ubicó a la empresa en un nivel inicial o reactivo: evaluaciones esporádicas, atención centrada únicamente en la severidad CVSS y ausencia de tiempos de remediación claramente establecidos. Como fortaleza, el escenario ya contemplaba un inventario en Snipe-IT y un proceso de control de cambios heredados del proyecto anterior.

Esto me hizo ver que un inventario no es un documento que se genera una vez y se archiva. Es una referencia que debe mantenerse actualizada para asociar cada vulnerabilidad con el activo afectado, su ubicación, responsable, criticidad y servicio de negocio. Si el equipo no está registrado o su información es incorrecta, incluso un resultado técnico acertado puede terminar sin seguimiento.

### 2. Mi aportación: descubrimiento, validación y priorización

Dentro del trabajo en equipo me correspondió desarrollar la parte de **descubrimiento y priorización de vulnerabilidades**. Mi enfoque fue organizar el proceso alrededor de tres preguntas: **¿qué debilidad existe?, ¿qué activos están afectados? y ¿qué tan urgente es atenderla?**

Para el descubrimiento propuse combinar fuentes y técnicas, en lugar de depender de una sola herramienta. Por ejemplo, revisar diariamente los avisos de fabricantes y el catálogo de vulnerabilidades explotadas de CISA (KEV); evaluar semanalmente los servicios expuestos a Internet; programar escaneos internos mensuales por grupos en las 11 sucursales; revisar las configuraciones críticas contra sus líneas base; y evaluar la aplicación de lealtad antes de liberar versiones relevantes. También contemplamos una verificación posterior a cada corrección.

Un aspecto importante fue definir los límites de las pruebas. Los equipos de los clientes conectados al Wi-Fi de invitados no forman parte del alcance autorizado, aunque sí se revisaría la infraestructura administrada por la empresa y la separación entre redes. Para terminales POS y otros sistemas sensibles, los escaneos deben planearse cuidadosamente y evitar pruebas invasivas que puedan interrumpir la operación. Esto reforzó una idea fundamental: **tener una herramienta capaz de realizar una prueba no significa que sea correcto ejecutarla sin autorización ni evaluar su impacto**.

También incluí una etapa de validación. Los resultados automáticos pueden contener falsos positivos, información incompleta o hallazgos repetidos. Por eso propusimos contrastar las versiones y configuraciones reales con avisos de fabricantes y fuentes como la National Vulnerability Database (NVD). Un resultado pendiente de confirmar no debe tratarse como una vulnerabilidad comprobada, pero tampoco como evidencia de que el activo está seguro.

### 3. La severidad técnica no es lo mismo que el riesgo para el negocio

Probablemente el aprendizaje más importante de esta actividad fue entender las diferencias entre **CVSS, KEV y EPSS**. Aunque los tres ayudan a tomar decisiones, responden preguntas distintas.

**CVSS** permite describir la severidad técnica de una vulnerabilidad. **KEV**, mantenido por CISA, identifica vulnerabilidades con evidencia de explotación conocida. **EPSS** estima la probabilidad de que una vulnerabilidad publicada sea explotada en un horizonte de 30 días, a nivel general y no como predicción específica de un ataque contra nuestra empresa. Ninguna de estas fuentes sustituye el contexto del activo afectado.

Por ejemplo, una vulnerabilidad con puntuación CVSS alta en un sistema de pruebas aislado no necesariamente representa el mismo riesgo que una vulnerabilidad de menor puntuación en un servicio público que participa en los pagos o maneja datos personales. También importa si existe explotación conocida, si el componente realmente está afectado y qué controles de protección funcionan.

Por ello, en Zero Day Coffee planteamos una clasificación documentada de **P1 urgente, P2 alta, P3 media y P4 baja**, que considera la severidad, la explotación, la exposición y el impacto operativo. La intención no era inventar una fórmula que diera una aparente precisión matemática, sino justificar las prioridades de forma comprensible para Seguridad, TI y los responsables del negocio.

Esta parte me resultó especialmente útil porque obliga a explicar el *porqué* de una decisión. No basta con decir que algo es crítico: hay que mostrar qué evidencia lo respalda, qué activo afecta y qué podría ocurrir si se pospone su atención.

### 4. Corregir sin detener el negocio

Otro aprendizaje fue que la remediación no se limita a instalar parches. En el programa se contemplaron alternativas como actualizar, mitigar mediante controles compensatorios, aislar temporalmente, retirar un componente obsoleto o aceptar formalmente un riesgo bajo condiciones justificadas.

El equipo propuso plazos iniciales de atención para Zero Day Coffee: **72 horas para P1, siete días calendario para P2, 30 días para P3 y 90 días para P4**. Estos valores son objetivos definidos para el escenario académico, no reglas universales. Además, en una P1 la contención debe comenzar desde la confirmación, sin esperar a que transcurra el plazo completo.

Me pareció importante relacionar esta fase con el control de cambios. Imaginemos una actualización de seguridad en los POS: si se despliega simultáneamente a las 11 sucursales y resulta incompatible con el software de cobro, la empresa podría quedarse sin operación. La opción razonable es validar primero en un equipo piloto, definir una ventana de mantenimiento, conservar respaldos y preparar un plan de reversión. La seguridad también exige cuidar la disponibilidad.

Otro punto que considero esencial es **no cerrar una vulnerabilidad solamente porque alguien reportó que instaló un parche**. Es necesario comprobar mediante un reescaneo, una revisión de versión o una evidencia técnica equivalente que la corrección funcionó. Asimismo, cerrar una solicitud de cambio no equivale automáticamente a cerrar el hallazgo de seguridad.

### 5. De la gestión de vulnerabilidades a la gestión de exposición

Las lecturas asignadas complementaron esta reflexión. En *Asset Attack Vectors*, Haber y Hibbert (2018), el tema general es construir un programa de gestión de vulnerabilidades que contemple los distintos activos y vectores de ataque de una organización. Para el módulo se asignaron los capítulos 10 y 11, y posteriormente los capítulos 12, 14 y 16. El libro ayuda a ubicar la gestión de vulnerabilidades como un proceso organizacional, no como un ejercicio aislado de escaneo.

También se asignaron los capítulos 2 y 3 de *Moving from Vulnerability Management to Exposure Management*, de Kaufmann (2024). La transición planteada en el título me permitió reflexionar sobre una diferencia importante: conocer vulnerabilidades individuales es necesario, pero entender la **exposición** requiere analizar cómo se relacionan los activos, los servicios accesibles, las configuraciones y las posibles rutas de ataque.

Por ejemplo, dos hallazgos moderados en sistemas conectados pueden requerir una atención distinta si, en conjunto, facilitan el acceso a un servicio crítico. El reto es dejar de ver cada resultado como un registro independiente y comprender la superficie de ataque en su conjunto. Esta interpretación también exige no exagerar lo que puede demostrar una herramienta: detectar una vulnerabilidad no significa que exista una ruta de explotación confirmada.

*Nota para la revisión personal:* las ideas anteriores son conexiones generales con los temas y las descripciones de las obras; antes de publicar, incorpora un ejemplo o concepto específico de los capítulos que efectivamente leíste, sin atribuirles frases que no hayas comprobado.

### 6. Cómo aplicaría estos aprendizajes en mi trabajo

Como desarrollador web, veo una conexión directa con los ambientes de comercio electrónico. Una plataforma puede involucrar aplicaciones, APIs, integraciones de pagos, herramientas de analítica, proveedores externos y servicios que intercambian datos. Esto crea dependencias que deben entenderse antes de evaluar o corregir una debilidad.

Un ejemplo es una API que expone información de clientes. No sería suficiente detectar un problema y actualizar una biblioteca de software: habría que comprobar qué endpoint está afectado, qué datos podrían exponerse, si existe acceso público, qué aplicaciones consumen ese servicio y cómo validar la corrección sin romper una integración legítima. También sería necesario documentar el cambio y revisar que no se haya introducido otra falla.

Otro caso es una dependencia vulnerable en un componente de checkout. La prioridad debería considerar tanto el riesgo de explotación como la criticidad del flujo de compra. Una actualización apresurada podría afectar los pagos; ignorarla podría dejar expuestos datos o servicios. Por eso aplicaría pruebas en un ambiente controlado, validaciones funcionales, monitoreo posterior al despliegue y una estrategia de reversión.

En mi contexto profesional, también considero útil conectar un inventario técnico con herramientas de tickets y fuentes de inteligencia de vulnerabilidades. Una automatización que detecte un aviso relevante puede ahorrar tiempo, pero debe mantener supervisión humana para confirmar si realmente afecta nuestros sistemas. La automatización ayuda a acelerar el proceso; no reemplaza el criterio de quien conoce la arquitectura y el negocio.

### 7. Qué cambiaría en mi forma de trabajar

Después de este módulo, hay tres hábitos que buscaría fortalecer. Primero, mantener identificados los activos y sus dependencias antes de evaluar riesgos. Segundo, registrar por qué se asigna determinada prioridad y quién debe responder. Tercero, comprobar que las acciones correctivas fueron efectivas antes de considerar un problema resuelto.

También me llevo una reflexión sobre las métricas. Contar cuántas vulnerabilidades se encontraron no basta para saber si un programa está funcionando. Es más útil medir la cobertura de evaluación, los hallazgos vencidos, el cumplimiento de los tiempos de remediación y el porcentaje de cierres con evidencia. En el proyecto propusimos indicadores que permitieran revisar estos resultados de forma periódica y mejorar el proceso conforme creciera la organización.

No considero que una empresa deba aspirar a eliminar absolutamente todas las vulnerabilidades, porque siempre habrá restricciones técnicas, presupuestales y operativas. Lo que sí debe hacer es conocer su exposición, priorizar con criterios consistentes y documentar las decisiones sobre los riesgos que no puede corregir inmediatamente.

### Conclusión

El Módulo 2 me ayudó a conectar la parte técnica de la ciberseguridad con la gestión operativa. Antes de tomar una decisión, es necesario conocer el activo, validar el hallazgo, entender la exposición y evaluar el impacto sobre el negocio. Después, la corrección debe realizarse de manera controlada y comprobarse con evidencia.

Mi participación en la sección de descubrimiento y priorización del proyecto de Zero Day Coffee fue especialmente útil porque me obligó a convertir conceptos como CVSS, KEV, EPSS, criticidad y líneas base en reglas y actividades concretas. Al mismo tiempo, las discusiones sobre remediación y control de cambios mostraron que la seguridad no puede gestionarse de forma separada de la disponibilidad de los servicios.

Me quedo con una idea que puedo trasladar tanto a mis estudios como a mi trabajo: **un buen programa de vulnerabilidades no se mide por la cantidad de alertas que produce, sino por su capacidad para transformar evidencia técnica en decisiones, correcciones verificables y reducción real del riesgo**.

---

## Referencias para incluir al final de la publicación

- Haber, M. J., & Hibbert, B. (2018). *Asset attack vectors: Building effective vulnerability management strategies to protect organizations*. Apress. https://learning.oreilly.com/library/view/asset-attack-vectors/9781484236277/
- Kaufmann, M. J. (2024). *Moving from vulnerability management to exposure management*. O'Reilly Media. https://learning.oreilly.com/library/view/moving-from-vulnerability/9781098173241/
- Center for Internet Security. (2024). *CIS Critical Security Controls, v8.1*. https://www.cisecurity.org/controls/v8-1
- Cybersecurity and Infrastructure Security Agency. (s. f.). *Known Exploited Vulnerabilities Catalog*. https://www.cisa.gov/known-exploited-vulnerabilities-catalog
- FIRST. (s. f.). *Common Vulnerability Scoring System (CVSS)*. https://www.first.org/cvss/
- FIRST. (s. f.). *Exploit Prediction Scoring System (EPSS)*. https://www.first.org/epss/
- National Institute of Standards and Technology. (s. f.). *National Vulnerability Database*. https://nvd.nist.gov/
- PCI Security Standards Council. (2024). *PCI DSS v4.0.1*. https://www.pcisecuritystandards.org/document_library/

**Material académico utilizado como contexto:** Proyecto #2 del equipo, *Programa integral de gestión de vulnerabilidades y su implementación* (1 de noviembre de 2026). No publicar el documento completo ni nombres de compañeros sin autorización.

---

## Guía para personalizar y entregar

### Revisión de autenticidad

- [ ] Confirmé que las actividades descritas coinciden con mi participación real.
- [ ] Revisé los capítulos 10, 11, 12, 14 y 16 de Haber y Hibbert y los capítulos 2 y 3 de Kaufmann, o ajusté el texto para no afirmar lecturas que no realicé.
- [ ] Agregué al menos una idea específica de una lectura y expliqué por qué me hizo cambiar de opinión.
- [ ] Agregué un ejemplo real de mi trabajo que pueda compartir sin revelar datos confidenciales.
- [ ] Distinguí claramente el programa **propuesto** para Zero Day Coffee de una implementación efectuada.
- [ ] Revisé redacción, ortografía, enlaces y referencias.

### Correspondencia con la rúbrica (100 puntos)

| Criterio | Puntos | Evidencia en el borrador | Qué verificar |
|---|---:|---|---|
| Claridad y coherencia | 25 | Introducción, siete apartados y conclusión | Que el texto conserve una voz personal y transiciones naturales |
| Profundidad de reflexión | 30 | Comparación CVSS/KEV/EPSS; prioridades; límites operativos; exposición | Añadir aprendizaje concreto de los capítulos leídos y una duda o cambio de criterio |
| Relevancia y conexión con el curso | 20 | Proyecto #2, Snipe-IT, POS, ERP, líneas base, SLA y cambios | Mantener referencias a las actividades efectivamente realizadas |
| Originalidad y creatividad | 15 | Ejemplos de APIs, checkout y comercio electrónico | Incorporar una situación profesional específica y no confidencial |
| Calidad de escritura | 10 | Texto revisado y organizado | Revisión final de estilo y enlaces |

**Advertencia:** cubrir los criterios no garantiza una calificación determinada; la rúbrica la aplica el docente.

### Publicación y entrega en Canvas

1. Publicar **solo la entrada de blog** (desde el título de la reflexión hasta las referencias) en WordPress o en un documento compartido con acceso para los profesores.
2. Abrir la publicación en una ventana privada y comprobar que se puede leer sin iniciar sesión, o que el docente tiene los permisos necesarios.
3. Copiar la **URL de la publicación específica**, no la página principal del blog.
4. Crear un PDF breve con el título, autor, matrícula y enlace directo. Se puede incluir un código QR como complemento, pero no sustituye la URL escrita.
5. Guardarlo con el nombre **Actividad_Blog2_A01797283.PDF** y subirlo a Canvas.
6. Verificar que Canvas confirme la entrega. La fecha indicada en la actividad es **domingo 15 de noviembre de 2026 a las 23:59**.

### Plantilla para el PDF de entrega

**Tecnológico de Monterrey — Maestría en Ciberseguridad**

**Actividad Blog #2: Gestión de Vulnerabilidades y Amenazas**

**Alumno:** Eduardo Flores Yepez  
**Matrícula:** A01797283  
**Materia:** Configuración de activos y gestión de vulnerabilidad  
**Título de la publicación:** Gestión de vulnerabilidades y amenazas: de encontrar fallas a tomar decisiones  
**Enlace directo a la publicación:** `[PEGAR AQUÍ LA URL REAL]`

*Esta página remite a la entrada individual de reflexión correspondiente al Módulo 2.*

---

## Notas técnicas para no confundir conceptos

- **CVSS** es una medida de severidad técnica; por sí sola no cuantifica el riesgo empresarial.
- **EPSS** es una estimación estadística de explotación en los siguientes 30 días; no predice si atacarán a una organización concreta.
- **KEV** identifica explotación conocida, pero debe confirmarse que la vulnerabilidad aplica al activo.
- **P1–P4 y sus SLA** son decisiones propuestas en el proyecto de Zero Day Coffee; no equivalen a requisitos universales de NIST, CIS o PCI DSS.
- **Hallazgo validado, ticket atendido, cambio implementado y vulnerabilidad corregida** son estados distintos.
- **Gestión de exposición** amplía la mirada al contexto, las relaciones entre activos y las rutas de ataque; no se reduce a cambiar el nombre del proceso de escaneo.
- **Las lecturas indicadas por el curso no son evidencia de lectura completa**. Para una reflexión académica sólida, añadir una observación concreta comprobada en cada obra consultada.

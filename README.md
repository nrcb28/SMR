# SMR · Sistemas Microinformáticos y Redes

Documentación técnica y práctica del ciclo de **Técnico en Sistemas Microinformáticos y Redes**, organizada por asignaturas de **primero y segundo de la Comunidad de Madrid**. Incluye fundamentos, procedimientos, comandos comentados, ejercicios resueltos, prácticas, diagnóstico y criterios para evaluar las evidencias.

**Referencia curricular:** plan madrileño adaptado a la nueva FP; Decreto 34/2009 modificado por el Decreto 102/2024, junto con el desarrollo de módulos transversales de 2025. Consulta y revisión de fuentes: **8 de noviembre de 2026**. La [guía del currículo](docs/curriculo-madrid.md) contiene los enlaces al BOCM, la distribución horaria y las particularidades del proyecto y la optatividad. Las guías y rúbricas de este repositorio son material didáctico propio.

**Edición por resultados de aprendizaje · 9 de noviembre de 2026:** [mapa completo de RA y criterios](docs/mapa-ra.md), [guía para estudiar y recoger evidencias por RA](docs/evaluacion-por-ra.md) y [catálogo de todas las optativas aplicables a SMR](optativas/README.md). Cada módulo relaciona los resultados oficiales con materiales, retos, entregables y comprobaciones. La matriz documental facilita preparar y revisar las prácticas; la evaluación académica corresponde al centro.

Consulta el [detalle de la ampliación por RA](docs/novedades-ra-y-optativas.md): 83 RA y 640 criterios de la parte común, además de las guías de los 16 códigos optativos aplicables al contexto del ciclo en Madrid.

**Ampliación de 9 de noviembre de 2026:** nuevas monografías avanzadas en las ocho asignaturas técnicas, casos profesionales en IPE, talleres transversales y un cuaderno integrador con simulacros de primero y segundo. Consulta [qué se ha ampliado](docs/novedades-ampliacion.md) y el [índice completo de capítulos](INDICE.md) para acceder a todo el material.

## Empieza aquí

1. Consulta el [mapa de asignaturas y horas](docs/curriculo-madrid.md).
2. Prepara el [laboratorio común](docs/laboratorio.md) antes de ejecutar prácticas de administración.
3. Sigue la [ruta de aprendizaje](docs/ruta-de-estudio.md) y el índice de tu asignatura.
4. Documenta cada práctica con la [plantilla de memoria](recursos/plantillas/memoria-practica.md) y la [ficha de incidencia](recursos/plantillas/incidencia.md).
5. Integra lo aprendido en el [proyecto intermodular](segundo/proyecto-intermodular/README.md).
6. Practica con el [cuaderno integrador y sus simulacros resueltos](cuaderno-integrador/README.md), y utiliza las monografías avanzadas para profundizar en los temas que necesites.
7. Localiza el RA que estás trabajando en el [mapa curricular](docs/mapa-ra.md), realiza su reto y registra tus evidencias en una copia de la [plantilla por criterios](recursos/ra/plantilla-seguimiento-ce.csv).

Las explicaciones se pueden leer sin instalar software. Los ejercicios de instalación, permisos, redes y servicios se realizan en máquinas virtuales de laboratorio. Cada guía distingue el contexto y la finalidad de los comandos; los resultados mostrados como ejemplos son expectativas didácticas que debes contrastar en tu equipo.

## Primer curso

| Código | Asignatura | Contenidos principales |
| --- | --- | --- |
| 0221 | [Montaje y mantenimiento de equipos](primero/montaje-y-mantenimiento-de-equipos/README.md) | Arquitectura, compatibilidad, montaje, firmware, almacenamiento, averías y periféricos |
| 0222 | [Sistemas operativos monopuesto](primero/sistemas-operativos-monopuesto/README.md) | Instalación de Windows/Linux, procesos, memoria, archivos, usuarios, automatización y recuperación |
| 0223 | [Aplicaciones ofimáticas](primero/aplicaciones-ofimaticas/README.md) | Documentos, hojas de cálculo, bases de datos, presentaciones, formatos y accesibilidad |
| 0225 | [Redes locales](primero/redes-locales/README.md) | Ethernet, cableado, TCP/IP, subnetting, IPv6, VLAN, conmutación y Wi-Fi |
| 1709 | [Itinerario personal para la empleabilidad I](primero/itinerario-personal-para-la-empleabilidad-i/README.md) | Prevención de riesgos, relaciones laborales, sector informático y desarrollo profesional |
| CMO | [Módulo optativo de primero](primero/modulo-optativo/README.md) | Orientación para adaptar la guía a la oferta del centro; propuesta complementaria identificada |

Accede al [índice completo de primero](primero/README.md).

## Segundo curso

| Código | Asignatura | Contenidos principales |
| --- | --- | --- |
| 0224 | [Sistemas operativos en red](segundo/sistemas-operativos-en-red/README.md) | Servidores, directorios, dominios, Samba, AD DS, permisos y administración |
| 0226 | [Seguridad informática](segundo/seguridad-informatica/README.md) | Riesgo, endurecimiento, cifrado, cortafuegos, copias, restauración e incidentes |
| 0227 | [Servicios en red](segundo/servicios-en-red/README.md) | DNS, DHCP, SSH, transferencia segura, HTTP/TLS y arquitectura de correo |
| 0228 | [Aplicaciones web](segundo/aplicaciones-web/README.md) | HTML/CSS, HTTP, accesibilidad, CMS, bases de datos, mantenimiento y aplicaciones colaborativas |
| 0156 | [Inglés profesional](segundo/ingles-profesional/README.md) | Manuales, tickets, conversación de soporte, correos y vocabulario técnico |
| 1710 | [Itinerario personal para la empleabilidad II](segundo/itinerario-personal-para-la-empleabilidad-ii/README.md) | Búsqueda de empleo, colaboración, iniciativa y proyecto empresarial |
| 1664 | [Digitalización aplicada a los sectores productivos](segundo/digitalizacion-aplicada-a-los-sectores-productivos/README.md) | IT/OT, nube, datos, IoT, automatización e IA aplicada |
| 1708 | [Sostenibilidad aplicada al sistema productivo](segundo/sostenibilidad-aplicada-al-sistema-productivo/README.md) | Energía, vida útil, reparación, economía circular, RAEE y medición |
| CMO | [Módulo optativo de segundo](segundo/modulo-optativo/README.md) | Orientación sobre la oferta del centro y propuesta complementaria |
| 1713 | [Proyecto intermodular](segundo/proyecto-intermodular/README.md) | Diseño, implantación, documentación y defensa de una infraestructura de pequeña empresa |

Accede al [índice completo de segundo](segundo/README.md). La carpeta del proyecto se ubica aquí para facilitar su entrega final; **el proyecto tiene carácter transversal** y el centro determina su inicio, que en presencial no puede ser posterior al comienzo de segundo según las instrucciones de 2026/2027. La [formación en empresa](docs/formacion-en-empresa.md) se explica por separado porque forma parte de la nueva organización de la FP.

## Material de apoyo

| Recurso | Uso |
| --- | --- |
| [Laboratorio común](docs/laboratorio.md) | Máquinas, direccionamiento, nombres, aislamiento, instantáneas y verificación inicial |
| [Índice completo](INDICE.md) | Acceso directo a cada capítulo, agrupado por asignatura y recurso |
| [Mapa de RA y CE](docs/mapa-ra.md) | Resultados oficiales, criterios, materiales y retos asociados de módulos comunes y optativos |
| [Evaluación y evidencias por RA](docs/evaluacion-por-ra.md) | Cómo preparar una práctica, demostrar actuaciones y registrar pendientes |
| [Todas las optativas aplicables](optativas/README.md) | Guías de los 16 códigos o variantes del catálogo madrileño aplicables a SMR |
| [Cuaderno integrador](cuaderno-integrador/README.md) | Cálculos trabajados, incidencias encadenadas, simulacros y entrega técnica |
| [Ruta de estudio](docs/ruta-de-estudio.md) | Dependencias entre asignaturas y progresión por hitos |
| [Método de diagnóstico](docs/metodo-de-diagnostico.md) | Hipótesis, pruebas, causas y comprobación de la recuperación |
| [Glosario técnico](docs/glosario.md) | Términos esenciales y distinciones que evitan errores |
| [Recursos y plantillas](recursos/README.md) | Memorias, inventario, incidencias, pruebas de aceptación y scripts |
| [Fuentes y mantenimiento](docs/fuentes-y-mantenimiento.md) | Normativa, documentación primaria, versiones y alcance de la revisión |
| [Revisión de la entrega](docs/validacion.md) | Comprobaciones realizadas, correcciones y alcance de las pruebas |
| [Ampliación de contenidos](docs/novedades-ampliacion.md) | Mapa de las nuevas monografías y formas de estudiarlas |
| [Plan anterior](plan-anterior/README.md) | FOL, Empresa e iniciativa emprendedora y FCT, expresamente marcadas como históricas |

## Consultar y trabajar con el repositorio

GitHub permite leer todas las guías y descargar los archivos desde **Code → Download ZIP**. Para trabajar con Git:

```bash
git clone https://github.com/nrcb28/smr.git
cd smr
python3 scripts/validar_documentacion.py
python3 scripts/generar_indice.py --check
python3 scripts/validar_ra.py
python3 scripts/generar_mapa_ra.py --check
```

El validador comprueba estructura, archivos, enlaces locales y bloques de código; requiere Python 3.9 o posterior y utiliza únicamente su biblioteca estándar. No instala servicios ni cambia la configuración de tu equipo. Las comprobaciones de documentación no sustituyen las pruebas funcionales de las prácticas.

Para proponer una corrección, identifica asignatura, archivo, versión del sistema, comportamiento esperado y evidencia obtenida. Sigue [CONTRIBUTING.md](CONTRIBUTING.md). Nunca publiques contraseñas, claves privadas, datos de clientes ni capturas sin revisar.

## Práctica de dispersión

En un CSV con cabecera `prueba;tamano_mib;duracion_ms;contexto`, crea tres filas con identificadores distintos, 1 MiB, el mismo contexto y tiempos de 10, 12 y 80 ms. Ejecuta `python scripts/analizar_mediciones.py datos.csv`. La mediana es 12 ms y la mediana de las desviaciones absolutas es 2 ms. Sustituye 80 por 800 y explica por qué la media cambia y ambas medianas se mantienen.

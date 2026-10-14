******GRUPO DE TRABAJO BRIGADA Z:******
1. Giuliano, BATISTELA - DNI 42561123 - https://github.com/gbatistela - **No tuvo participación en esta Evidencia, no argumentó el por qué**
2. Alejo Nicolas, CAMOLOTTO - DNI 44606044 - https://github.com/Camolotto
3. Mauricio Emiliano, FERREYRA - DNI 38158836 - https://github.com/EmiTeck
4. Agustin Nicolas, GALLARDO - DNI 41600077 - https://github.com/agstudio98
5. Jorge Francisco, QUEVEDO - DNI 31218408 - https://github.com/JQuevedoJorge
6. Oscar Alberto, QUEVEDO - DNI 34839723 - https://github.com/Oscar-Quevedo

**Registro de Novedades**
En esta sección se documentarán todos los cambios, eventos relevantes e incidencias del equipo a lo largo del desarrollo del proyecto.

**Abril 2026**
Conformación del equipo "Brigada Z".
Definición del proyecto: Dashboard Hotelero, Gestión de Hotel.
Creación de la organización en GitHub.
Asignación inicial de roles y tareas.

**Mayo 2026**
Lunes 11 de Mayo: Roles finales
* Programación: Inicio/Home:  Oscar Quevedo 
* Programacion: Sobre Nosotros: Jorge Quevedo 
* Programacion: Dashboard  (General) - Dimension Admin/User sobre Dashboard: Agustin Gallardo
* Programación: Sección Métricas del Dashboard - Modelado: Doc. Casos de Uso - Wikis, Novedades de Equipo: Emiliano Ferreyra 
* Programación: Sección  Operaciones del Dashboard - Modelado:  Gráficos de Diagrama de Caso de Uso: Giuliano Batistela
* Programación: Sección Huéspedes del Dashboard, ReadMe General y Doc.  Sistema de Branching: Alejo Camolotto

Martes 5 de mayo – 12:00 hs Se definió la división de tareas para la Evidencia N°2, con criterio de adecuación personal. Se acordó que las responsabilidades se rotarán conforme avance el proyecto ABP del módulo Full Stack.
División de tareas
* Oscar Quevedo Programación II – Desarrollo de la vista/página Inicio / Home
* Jorge Quevedo Programación II – Desarrollo de la vista/página Quiénes Somos
* Agustín Gallardo Programación II – Desarrollo del Dashboard correspondiente a los casos de uso
* Giuliano Batistella Modelado y Arquitectura – Elaboración de los Diagramas de Caso de Uso (UML)
* Mauricio Ferreyra Modelado y Arquitectura – Descripción y organización de los casos de uso Documentación de novedades del grupo y entregables (Casos de Uso)
* Alejo Camolotto Módulo Full Stack – Correcciones correspondientes a la Evidencia N°1 Readme del producto software / Sistema de Branching

**Actividades recientes**
Jueves 7 de mayo – 20:00 hs Inicio de las wikis, reorganización y elaboración de borradores de entregables.
Jueves 7 de mayo – 21:00 hs Modificación de la página Home, incorporando un índice: Welcome to the BrigadaHostel: Este espacio reúne la documentación del proyecto BrigadaHostel. Se agregó un índice de la wiki, organizado por orden de prioridad para facilitar la navegación.
Jueves 7 de mayo – 22:30 a 23:30 hs Reunión informativa y estructurada para la planificación final de la división y priorización de tareas. Se trataron temas sobre el proceso del proyecto y la eliminación de obstáculos para asegurar el cumplimiento de la evidencia.

**Junio 2026**
**Avances**
* Maquetado responsive iniciado en rama develop con HTML5, CSS3 y Bootstrap.
* Home/Landing Page en construcción: propuesta de valor y navegación principal.
* Quienes Somos redactado con información del equipo y misión del proyecto.
* Dashboard por rol definido: vistas diferenciadas para Administrador y Cliente.
* Casos de uso documentados en Wiki, con flujos principales y alternativos.
* Historias de usuario redactadas desde la perspectiva del cliente y administrador.

**Organización**
* Gestión de versiones siguiendo criterios de Evidencia 2.
* Validación de maquetas con W3C y Lighthouse en curso.
* README en rama develop preparado para actualización final en main.

**Pendientes**
* Completar formularios en maquetas (sin validación JS).
* Especificar herramientas utilizadas en diseño (ej. IA o prototipado).
* Merge de avances en develop hacia main para entrega oficial.

**Agosto 2026**
Minuta de Scrum: Sincronización de Sprint - Frontend y Base de Datos
Proyecto: BrigadaHostel

Repositorio: Brigada-Z/BrigadaHostel (Rama: develop)

1. Registro de Asistencia y Participacion del Equipo
Se deja constancia formal de que el integrante Giuliano BATISTELLA (DNI 42.561.123, usuario de GitHub: @gbatistela) no tuvo participacion activa en el desarrollo de las tareas correspondientes a esta evidencia y entrega. Asimismo, se informa que el integrante no comunico previamente ni justifico ante el equipo las razones de su ausencia o falta de colaboracion en las actividades asignadas.

2. Estado de Avance por Areas de Trabajo
Area de Frontend (Desarrollo en Angular)
Durante el presente ciclo de trabajo se avanzó en la construccion de la capa de presentacion y consumo de servicios REST para el modulo de gestion de hospedaje:

Modelado de datos en TypeScript: Se definieron las interfaces correspondientes a las entidades de Habitacion y Reserva, estableciendo los tipos de datos necesarios para la comunicacion con el backend, incluyendo identificadores, estados de reserva, capacidades y precios.

Implementacion de servicios HTTP: Se creo la clase de servicio encargada de realizar las peticiones al servidor para obtener el listado general de habitaciones, filtrar la disponibilidad en tiempo real y actualizar los estados de cada plaza.

Desarrollo del componente de visualizacion: Se estructuro el componente Angular para el listado de habitaciones, incorporando la logica de suscripcion a los observables del servicio, control de estados de carga y gestion de errores en la respuesta de la API.

Area de Base de Datos y Modelo Relacional
Se reestructuro la arquitectura de persistencia de datos con el fin de abarcar de manera integral el flujo operativo del hostel:

Rediseño de la arquitectura de datos: Se definieron las entidades principales compuestas por Huespedes, Habitaciones, Usuarios, Reservas y Pagos, estableciendo sus relaciones ordinales y cardinales.

Elaboracion de diagramas conceptuales: Se genero la representacion del Diagrama Entidad-Relacion (DER) documentando las claves primarias y foraneas que vinculan las operaciones de reserva con los pagos emitidos y el usuario administrativo que gestiona cada registro.

Definicion del esquema DDL: Se redactaron las sentencias SQL para la creacion de tablas, aplicando restricciones de integridad referencial, valores unicos y tipos enumerados para estados de reservas y metodos de pago.

3. Impedimentos y Riesgos Detectados
Redistribucion de carga operativa: La falta de participacion del integrante Giuliano Batistella genero un desfasaje en la distribucion original de tareas del sprint, requiriendo que el resto de los miembros asuma la cobertura de sus entregables sin previo aviso.

**Septiembre 2026**
Mauricio Emiliano Ferreyra (@EmiTeck)
Módulo Operaciones: Desarrollo e integración de lógica y componentes del módulo de operaciones.

Modelado de Procesos: Elaboración y ajuste del Diagrama BPMN para el flujo operativo.

Documentación & Gestión: Redacción y estructuración de la documentación en la Wiki de GitHub y preparación del paquete de entregables en Google Drive.

Alejo Nicolás Camolotto (@Camolotto)
Módulo Huéspedes: Desarrollo y maquetado funcional del módulo de gestión de huéspedes.

Control de Versiones & Git: Actualización del archivo README.md y corrección/mantenimiento del esquema de branching del repositorio.

Agustín Nicolás Gallardo (@agstudio98)
Dashboard: Desarrollo de la interfaz principal del cuadro de mando y métricas del sistema hotelero.

Integración de Flujos: Conexión e integración end-to-end de los diferentes flujos de trabajo de la aplicación.

Jorge Francisco Quevedo (@JQuevedoJorge)
Formularios Reactivos: Implementación de formularios reactivos con validaciones de entrada en tiempo real.

Vistas SPA: Desarrollo de la vista Single Page Application (SPA) para la sección "Quiénes Somos".

Oscar Alberto Quevedo (@Oscar-Quevedo)
Angular & HttpClient: Configuración y consumo de servicios HTTP en Angular mediante HttpClient.

Servicios & Backend Simulado: Estructuración e integración de la base de datos simulada con db.json y json-server.

Giuliano Batistella (@gbatistela)
Modelado de Procesos: Identificación y diagramación de procesos mediante modelado BPMN.

**Octubre 2026**
* Oscar Quevedo (Inicio / Home): Se adaptó la vista principal para consumir endpoints reales de Django, eliminando datos estáticos y garantizando un diseño totalmente responsive, así como la validación sin errores en W3C y Lighthouse.
* Jorge Quevedo (Sobre Nosotros): Se conectó de forma exitosa el formulario de contacto con el backend de Django, cumpliendo rigurosamente con los estándares de W3C y Lighthouse.
* Agustín Gallardo (Dashboard y BBDD): Se migró el Dashboard a Django, configurando una base de datos relacional (descartando SQLite) junto con su script de datos iniciales, además de establecer la conexión con el backend y validar los códigos de estado HTTP mediante vistas APIView.
* Emiliano Ferreyra (Métricas, Operaciones y UML): Se integró la sección de Métricas/Operaciones con los endpoints de Django y se elaboró el Modelado y Arquitectura de Software en UML (Modelo de Componentes con dependencias/bases de datos y Modelo de Secuencia con fragmentos alt/opt/loop).
* Alejo Camolotto (Huéspedes y README): Se adaptó la gestión de Huéspedes al backend de Django con sus respectivas validaciones de campo y personalizadas, manteniendo actualizado el archivo README en la rama main.

**Noviembre 2026**
(Completar)





# Documentación de dominios y subdominios 

## Dominios y Sub-dominios

### 1.	Dominio principal: Adquisición, procesamiento y presentación de imágenes médicas y metadatos para diagnóstico asistido por IA.
(AdquisicionTransformacionEntrenamientoImagenes)

**Vision Statement:** Adquisición, procesamiento, transformación y disposición de imágenes médicas y metadatos listos para ser usadas en modelos de aprendizaje y extracción de features. 

### 2. Sub-Dominios:
A continuación, se presentan los subdominios categorizados en Núcleo (Core), Soporte (Supporting) y Genérico (Generic) con su descripción:

| Subdominio | Tipo | Vision Statement |
| ---- | ----- | ----- |
| Procesamiento de Imágenes Médicas (ProcesamientoImagenes) | Núcleo (core) | Ejecuta pipelines para extraer información relevante en función del tipo de examen, parte del cuerpo y patologías específicas. |
| Ingestión de imágenes y metadatos (IngestionImagenesMetadatos) | Núcleo (core) | Permite la importación de imágenes médicas y metadatos desde diversas fuentes (Google Drive, Dropbox, data centers on-premise de centros de salud). Garantiza que los datos sean transferidos de manera eficiente y almacenados en la nube privada de STA. |
| Anonimización y limpieza (AnonimizacionLimpieza) | Núcleo (core)| Aplica técnicas de anonimización sobre imágenes DICOM y metadatos, eliminando información sensible para cumplir con normativas como HIPAA y GDPR. |
| Entrenamiento y extracción de features (EntrenamientoExtraccionFeatures) | Núcleo (core) | Utiliza modelos de IA para extraer características estructuradas de imágenes médicas anonimizadas. |
| Disposición de Imágenes y metadatos (DisposicionImagenesMetadatos) | Núcleo (core) | Permite la consulta y descarga de imágenes y metadatos anonimizados mediante una interfaz de búsqueda avanzada con filtros por modalidad, etiquetas DICOM y proveedores. Los datos procesados pueden ser exportados en JSON o DICOM según la necesidad del usuario. |
| Atención al cliente (AtencionCliente) | Soporte (Supporting) | Facilita la administración de cuentas para desarrolladores, laboratorios y empresas de IA. Proporciona planes de acceso (Standard, Pro, Enterprise). |
| Facturación y gestión de suscripciones (Facturacion) | Genérico (Generic) | Administra los planes de suscripción y pagos según el nivel de acceso solicitado. |
| Seguridad por país (SeguridadPorPais) (To-Be) | Núcleo (core) | Valida y verifica la normatividad del país de donde provienen los datos. Es aquí donde se asegura de la anonimización de los datos según las reglas de cada país, así como sus especificaciones en cuanto a dónde y cómo guardar la información. |


## Entidades e Historias de usuario

### Entidades principales

### Historias de usuarios

- Para complementar la documentación, se presentan algunas entidades clave y sus respectivas historias de usuario.


1. Entidades Principales
- Paciente (anonimizado): Representa un caso médico sin identificadores personales.
- Centro de Salud: Institución que provee datos a STA.
- Desarrollador de IA: Usuario que accede a los datos para entrenar modelos.
- Imagen Médica: Archivo capturado y procesado dentro del sistema.
- Metadata: Metadato asociado a una imagen, brindado por especialistas.
- Cientifico de datos: Científico encargado del manejo y manipulación de datos.
- Ingeniero de software: Ingeniero encargado del desarrollo de la UI.

2. Historias de Usuario

     1. Anonimización de Imágenes: Como científico de datos, quiero que cada imagen médica pase por un proceso de anonimizado para eliminar información personal, asegurando conformidad con regulaciones.
     2. Consulta de Datos por Modalidad: Como desarrollador de IA, quiero filtrar imágenes médicas según modalidad (Rayos X, Tomografía, etc.), para entrenar modelos específicos.
     3. Servicios de STA: Como director de un centro de salud quiero poder subscribirme a los productos y servicios del STA pro para poder realizar consultas SQL, entrenar los datasets y acceder a los demás servicios de la opción estándar.
     4. Gestión y procesamiento de imágenes médicas: Como científico de datos quiero poder procesar datos de imágenes médicas para poder obtener datasets con imagenas categorizadas. 
     5. Disposición de datos para clientes STA: Como ingeniero de software quiero poder disponer las imágenes medicas y los metadatos en la UI para que los clientes puedan acceder a ellas.



## Relación con la estructura organizacional
* **CSO (Chief Scientific Officer)** gestiona Procesamiento de Imágenes Médicas.
* **CDO (Chief Data Officer)** supervisa Ingestión, Limpieza y Business Intelligence.
* **CTO (Chief Technology Officer)** maneja TI, Seguridad y Software Engineering.
* **CRO (Chief Revenue Officer)** está a cargo de Ventas y Expansión Regional.

# Documentación del lenguaje ubicuo: Event storming, Big Picture

## As-Is

Flujo completo:

[Event Storming AS-IS](https://github.com/user-attachments/assets/4d868660-5233-45a7-896c-e541c546b188)


Primera parte:
![Event Storming (1)](https://github.com/user-attachments/assets/e5541b2f-fd03-40a6-90af-80248eb0b658)

Segunda parte:
![Event Storming (2)](https://github.com/user-attachments/assets/7eaab42d-5ca7-4045-a6e5-9e6a002b719a)

Tercera parte:
![Event Storming (3)](https://github.com/user-attachments/assets/3cbf4af1-c22c-4caa-919a-01fcad3371ee)

Cuarta parte:
![Event Storming (4)](https://github.com/user-attachments/assets/ff54c487-722a-4085-bc74-92000d8c842e)




### Tabla de conceptos
| Nombre                                                                  | Tipo              | Descripción | Imagen                               |
| ----------------------------------------------------------------------- | ----------------- | ----------- | ------------------------------------ |
| Equipo STA                                                              | Actor             | Es el equipo asignado por la compañía SaludTech de los Alpes | ![image](https://github.com/user-attachments/assets/23e21c0d-ac15-4cbd-a531-1c2abb14674a) |
| Crear ambiente nube virtual privado                                     | Comando           | Es crear un ambiente para que sean almacenados los datos entrantes | ![image](https://github.com/user-attachments/assets/b33dc12f-1141-4d3b-b5e4-91fa2907771b) |
| Proveedoes ambiente virtual                                             | Sistema externo   | Puede ser Google CLoud, AWS y otros proveedores que puedan proporcionar ambientes en los cuales guardar datos en la nube | ![image](https://github.com/user-attachments/assets/5d548199-4943-43df-b6f6-ed8ec2062024) |
| Ambiente virtual creado                                                 | Evento de dominio | Indica que el ambiente virtual ha sido correctamente configurado y está listo para recibir datos. | ![image](https://github.com/user-attachments/assets/a759cec1-dd70-4114-b36d-c550abca595d) |
| Subir datos a la nube                                                   | Comando           | Acción que transfiere los datos desde una fuente local o temporal hacia el almacenamiento en la nube. | ![image](https://github.com/user-attachments/assets/f3907a36-0fdd-4692-8b00-0cfc1e38f74f) |
| Datos subidos                                                           | Evento de dominio | Confirma que los datos han sido correctamente almacenados en la nube. | ![image](https://github.com/user-attachments/assets/e2260071-c2f4-4210-9619-564c3185bb5f) |
| Google Drive, Dropbox, o data center privado del centro de salud y/o laboratorios | Sistema externo   | Plataformas de almacenamiento utilizadas por los centros de salud para almacenar datos médicos. | ![image](https://github.com/user-attachments/assets/8ffd3bd6-19c7-4155-8704-a19722b9be60) |
| Imagenes médicas                                                        | Modelo de lectura | Representación de estudios clínicos o imágenes de diagnóstico obtenidas de los pacientes. | ![image](https://github.com/user-attachments/assets/8c91352b-5cf3-439d-b316-7f3276038e9c) |
| Anonimizar los datos                                                    | Comando           | Proceso que elimina o sustituye información identificable de los pacientes en los datos almacenados. | ![image](https://github.com/user-attachments/assets/ca46c9cf-8dd6-479b-bd5c-20401c53c087) |
| Ausencia de infromación sensible                                        | Regla de negocio  | Define el criterio para garantizar que los datos almacenados no contengan información que pueda identificar a los pacientes. | ![image](https://github.com/user-attachments/assets/dc4f935c-f46d-4a5c-83f2-2003fcfdb65e) |
| Scripts                                                                 | Sistema externo   | Conjunto de programas o herramientas que automatizan procesos dentro del flujo de datos. | ![image](https://github.com/user-attachments/assets/7d874367-ad46-437b-8098-ca7172826bf0) |
| Datos anonimizados                                                      | Evento de dominio | Indica que los datos han sido procesados y no contienen información identificable. | ![image](https://github.com/user-attachments/assets/0942a9a0-5910-463f-994b-86a3e9ec06ce) |
| Eliminar archivos crudos                                                | Comando           | Acción de eliminar los archivos originales que contienen datos sensibles antés de ser anonimizados. | ![image](https://github.com/user-attachments/assets/2486ffa8-30d0-49a8-9d70-e1869df39551) |
| Archivos crudos eliminados                                              | Evento de dominio | Confirma que los archivos originales han sido eliminados correctamente. | ![image](https://github.com/user-attachments/assets/f59512ba-ccc9-412d-bb94-639c9f3655a5) |
| Científico de datos                                                     | Actor             | Profesional encargado del análisis, validación y transformación de los datos médicos almacenados. | ![image](https://github.com/user-attachments/assets/0c41b73c-6604-450d-8641-0e6c50bd591c) |
| Revisar los datos                                                       | Comando           | Acción de validar que los datos cumplen con los requisitos de calidad y formato antes de su procesamiento. | ![image](https://github.com/user-attachments/assets/e7a32af1-68cb-4716-b0b7-57004bcec565) |
| Datos revisados                                                         | Evento de dominio | Indica que los datos han sido correctamente revisados y están listos para su uso. | ![image](https://github.com/user-attachments/assets/c97f5b0d-304a-4d40-a38d-c34011b8c974) |
| Validar ausencia de infromación sensible                                | Regla de negocio  | Asegura que los datos almacenados no contienen información personal o sensible. | ![image](https://github.com/user-attachments/assets/97e84acb-b86b-4228-aab7-835e417b882b) |
| Mapear los datos                                                        | Comando           | Proceso de transformación y organización de los datos para que sean compatibles con los modelos de análisis. | ![image](https://github.com/user-attachments/assets/fbb1710b-1aa4-4872-87ae-7f24e8b49c80) |
| Imágenes y archivos de diagnostico                                      | Agregación        | Conjunto de datos clínicos agrupados en función de su relación con cada paciente o caso médico. | ![image](https://github.com/user-attachments/assets/ca0cdee4-1483-40aa-b975-1fb8692f823c) |
| Imágenes y archivos de diagnostico puedan ser agrupadas                 | Regla de negocio  | Define las condiciones bajo las cuales los archivos clínicos pueden ser almacenados y organizados. | ![image](https://github.com/user-attachments/assets/dbb86f97-285b-49c5-a029-d1d08fb1d7c0) |
| Datos mapeados                                                          | Evento de dominio | Indica que los datos han sido correctamente transformados y organizados. | ![image](https://github.com/user-attachments/assets/b93637d2-5a05-402e-9e82-6cc35a0bed46) |
| Ejecutar pipelines para las agrupaciones (ad-hoc)                       | Comando           | Procesamiento de datos mediante flujos automatizados para su análisis y agrupación. | ![image](https://github.com/user-attachments/assets/fbf4699e-1416-4693-8718-9e277481308c) |
| Dataframes                                                              | Agregación        | Representación estructurada de los datos para su análisis y visualización. | ![image](https://github.com/user-attachments/assets/f52e1ef6-f615-4192-b6d0-5c856f8d47f1) |
| Pipelines ejecutados                                                    | Evento de dominio | Indica que los procesos de transformación y análisis han finalizado con éxito. | ![image](https://github.com/user-attachments/assets/dcf46d6a-b4f3-43b6-a609-41cc858c78aa) |
| Validar el tipo de modalidad, parte del cuerpo y patológico             | Regla de negocio  | Asegura que los datos contienen la información médica requerida para su correcto análisis. | ![image](https://github.com/user-attachments/assets/c29c9618-9011-4771-a412-1a8262303285) |
| Validar la solicitud del partner                                        | Regla de negocio  | Verifica que la solicitud de procesamiento o almacenamiento de datos cumple con los requisitos establecidos. | ![image](https://github.com/user-attachments/assets/f7717fbc-f4ea-4b0a-b738-f446a60ad732) |
| Guardar archivos estructurados                                          | Comando           | Almacena los datos procesados en un formato estructurado para su posterior análisis. | ![image](https://github.com/user-attachments/assets/2072bf38-9fb2-4c87-9a3d-d1166b7cc81d) |
| Nube del partener                                                       | Sistema externo   | Plataforma de almacenamiento utilizada por los socios o instituciones médicas para guardar los datos estructurados. | ![image](https://github.com/user-attachments/assets/7f93be3d-e189-444b-a8de-f350114f3b17) |
| Archivos estructurados guardados                                        | Evento de dominio | Indica que los datos han sido correctamente almacenados en la nube del partner y están listos para su uso. | ![image](https://github.com/user-attachments/assets/caef896f-9021-4c32-a4dd-29ad3640b039) |
| Crear/asignar token único para un paciente                              | Comando           | Genera un identificador único para cada paciente, asegurando la relación con sus diágnosticos o imagenes, y garantizando que se mantenga la anonimización de los datos            | ![image](https://github.com/user-attachments/assets/24ea4908-600f-45d1-908c-a49791aec40a) |
| Validar conexión entre paciente, diagnóstico e imágenes                 | Regla de negocio  | Asegura que cada imagen y diagnóstico están correctamente vinculados con el paciente correspondiente. | ![image](https://github.com/user-attachments/assets/1b988196-ae51-4702-86dd-0ff964590606) |
| Validar persistencia en la base de datos                                | Regla de negocio  | Verifica que los datos del paciente, diagnóstico e imágenes han sido correctamente almacenados en la base de datos. | ![image](https://github.com/user-attachments/assets/e1f3d2ab-9c9e-4d90-b038-8552ad29be40) |
| Token creado                                                            | Evento de dominio | Confirma que el token único ha sido generado y asignado correctamente al paciente. | ![image](https://github.com/user-attachments/assets/8ac4515e-d1ff-4eda-9ef9-4ad312183f83) |
| Partners                                                                | Actor             | Organizaciones o instituciones que colaboran en el procesamiento y almacenamiento de datos médicos. | ![image](https://github.com/user-attachments/assets/f4f96965-20db-4b33-b0a9-f7ed93608806) |
| Historial Clínico                                                       | Modelo de lectura | Conjunto de datos estructurados que contienen la información médica de un paciente, incluyendo diagnósticos, imágenes y tratamientos previos. | ![image](https://github.com/user-attachments/assets/a9087371-6be2-4e3c-b573-199557f2b3d5) |

## To-Be

Flujo completo: 

[Event Storming TO-BE](https://github.com/user-attachments/assets/000ed7df-6ea7-495a-a20d-840abd058792)


Primera parte:
![Event Storming TO-BE (1)](https://github.com/user-attachments/assets/05a94535-ef89-42f3-8656-4dbeace38a28)

Segunda parte:
![Event Storming TO-BE (2)](https://github.com/user-attachments/assets/24b109e4-3872-4774-9aa1-3fe15db6ba10)

Tercera parte:
![Event Storming TO-BE (3)](https://github.com/user-attachments/assets/4759f0db-72e8-4522-b1cb-7a5e7cbef006)

### Diferencias con el flujo As-Is:
Para el flujo To-Be se buscó hacer cambios orientados a garantizar mayor seguridad, trazabilidad y eficiencia en el procesamiento de los datos médicos, en comparación con el flujo ya establecido.
Estos cambios son: 
1. En la creación del ambiente virtual en la nube se añade la necesidad de que la base de datos se cree en el país de origen de los datos (Una nueva regla de negocio). 
2. La creación del token único se hace antes de eliminar los datos crudos. De esta forma, podemos vincular a un paciente con su historial médico sin saber de quien se trata, antes de guardarlo en nuestra nube. Además se destaca que el token debe ser generado sin intervención humana. 
3. La subida de los datos a la nube se realiza después de anonimizar los datos, así se garantiza que el ambiente de TSA no tenga ningún archivo que no esté limpio o que no se elimine algun archivo crudo.
4. Para la eliminación de archivos crudos se busca que sea completamente sin intervención humana.
5. En las validaciones y revisiones de los archivos anonimizados se introduce un proceso de revisión automatizada mediante scripts, por lo cual validación de la ausencia información sensible es automática y no es necesario un científico de datos.
6. En cuantos a los pipelines, se busca que su ejecución sea automatizada, que no sea ad-hoc sino reactiva. Es decir, que independiente del partner y de cómo transmite la información, los pipelines se ejecutan reactivamente. 

# Documentación de contextos acotados

## Los contextos se relacionan a través de diferentes tipos de integración, los cuales pueden ser:

* Shared Kernel (núcleo compartido): Dos contextos comparten un subconjunto común de datos o lógica de negocio.
* Capa Anticorrupción: Aisla el downstream de conceptos foráneos e irrelevantes para su dominio (contiene sub-dominio de núcleo).
* Open-Host: Un contexto expone una API que otros consumen sin necesidad de acoplamiento fuerte.

## Contextos acotados As-Is

## Contenido de los contextos (implements)

* ContextoIngestión -> Subdominio de ingestión imágenes (IngestionImagenesMetadatos) 

* ContextoProcesamientoImagenes -> Subdominio de procesamiento de imágenes y subdominio anonimización y limpieza (ProcesamientoImagenes, AnonimizacionLimpieza)

* ContextoEntrenamientoExtraccion -> Subdominio entrenamiento de modelos y extracción de features (EntrenamientoExtraccionFeatures)

* ContextoDisposicion -> Subdominio de disposición de imágenes y metadatos (DisposicionImagenesMetadatos)

* ContextoAtencionCliente -> Subdominio atencion al cliente y subdominio facturación (Facturacion, AtencionCliente)

| Contexto Acotado| Descripción (Vision Statement) |
| ---- | ----- |
| ContextoIngestion | Gestiona la adquisicipon e importacipon de imágenes médicas y sus metadatos de las diversas fuentes (Google Drive, Dropbox, data centers de centros de salud) | 
| ContextoProcesamientoImagenes | Realiza la transformacipon y anonimización, eliminando la información sensible (ad-hoc y semi-automatizada) |
| ContextoEntrenamiento | Desarrolla y entrena con modelos IA la extracción de características médicas de imágenes anonimizadas |
| ContextoDisposicion | Presenta la consulta y entrega de imágenes médicas y sus metadatos a través de plataforma (UI) |
| ContextoAtencionCliente | Administra la gestión de suscripciones, acceso de imágenes y pagos según el nivel |

![image](https://github.com/user-attachments/assets/9c81af58-c26d-4c51-9e71-d727f8cba2cf)

### Relaciones AS-IS (Estado Actual)

| Origen | Destino | Tipo Integración | Descripción relación |
| -----------| --------- | -------- | -------- |
| ContextoIngestion | ContextoProcesamientoImagenes | Cliente-Proveedor | El procesamiento de imágenes depende de los datos adquiridos en la etapa de ingestión |
| ContextoProcesamientoImagenes | ContextoEntrenamientoExtraccion | Shared-Kernel | Ambos contextos comparten un subconjunto de datos de imágenes y metadatos |
| ContextoEntrenamientoExtraccion | ContextoDisposicion | Shared-Kernel | Ambos contextos comparten un subconjunto de datos de imágenes y metadatos | 
| ContextoProcesamientoImagenes | ContextoDisposicion | Shared-Kernel | Ambos contextos comparten un subconjunto de datos de imágenes y metadatos |
| ContextoEntrenamientoExtraccion | ContextoAtencionCliente | Capa de anticorrupción | Filtra y adapta datos de modelos de IA antes de integrarlos en la gestión de usuarios y facturación, evitando contaminación de dominios y garantizando seguridad | 
| ContextoDisposicion | ContextoAtencionCliente | Capa de anticorrupción | Traduce los datos de acceso y uso de imágenes en información compatible con el sistema de facturación y gestión al cliente |



## Contextos acotados To-Be

* ContextoIngestión -> Subdominio de ingestión imágenes (IngestionImagenesMetadatos)

* ContextoProcesamientoImagenes -> Subdominio de procesamiento de imágenes (ProcesamientoImagenes)

* ContextoSeguridadPais -> Subdominio de Anonimización y Limpieza, Subdominio de Seguridad por país (AnonimizacionLimpieza, SeguridadPorPais)

* ContextoEntrenamientoExtraccion -> Subdominio entrenamiento de modelos y extracción de features (EntrenamientoExtraccionFeatures)

* ContextoDisposicion -> Subdominio de disposición de imágenes y metadatos (DisposicionImagenesMetadatos)

* ContextoAtencionCliente -> Subdominio atencion al cliente, subdominio facturación (Facturacion, AtencionCliente)

| Contexto Acotado| Descripción (Vision Statement) |
| ---- | ----- |
| ContextoIngestion | Gestiona la adquisicioón e importación de imágenes médicas y sus metadatos de las diversas fuentes (Google Drive, Dropbox, data centers de centros de salud) | 
| ContextoProcesamientoImagenes | Realiza la transformación y anonimización, eliminando la información sensible de manera automatizada, conforme a normativas como HIPAA y GDPR |
| ContextoEntrenamientoExtraccion | Desarrolla y entrena con modelos IA la extracción de características médicas de imágenes anonimizadas |
| ContextoDisposicion | Presenta la consulta y entrega de imágenes médicas y sus metadatos a través de plataforma (UI) |
| ContextoAtencionCliente | Administra la gestión de suscripciones, acceso de imágenes y pagos según el nivel |
| ContextoSeguridadPais | Garantiza el cumplimiento de la normativa y seguridad de los datos según las regulaciones de cada país, asegurando que el almacenamiento y procesamiento se realicen dentro del territorio de cada uno |

![image](https://github.com/user-attachments/assets/49cc1390-b3bd-46ef-bb38-9d3dbb0b4c5a)


### Relaciones TO-BE

| Origen | Destino | Tipo Integración | Descripción relación |
| -----------| --------- | -------- | -------- |
| ContextoIngestion | ContextoSeguridadPais | Open-Host | Se implementa una API estándar para que el procesamiento consuma datos sin acoplamiento fuerte, donde se garantiza la normativa de cada país en la ingesta de los datos |
| ContextoSeguridadPais | ContextoProcesamientoImagenes | Open-Host | Se implementa una API estándar para que el procesamiento consuma datos sin acoplamiento fuerte, donde se garantiza la normativa de cada país en el procesamiento de los datos |
| ContextoProcesamientoImagenes | ContextoEntrenamientoExraccion | Open-Host | Implementa API para garantizar que el entrenamiento pueda acceder a imágenes anonimizadas sin generar dependencias directas |
| ContextoEntrenamientoExtraccion | ContextoDisposicion | Open-Host | Genera un API para que permite el acceso a imágenes anonimizadas y estructuradas sin acoplarse directamente a niveles específicos | 
| ContextoProcesamientoImagenes | ContextoDisposicion | Open-Host | Expone imágenes procesadas y anonimizadas mediante una API, permitiendo su acceso sin acoplamiento directo para la disposición y entrega de los datos |
| ContextoEntrenamientoExtraccion | ContextoAtencionCliente | Open-Host,  Capa de anticorrupción | Dispone la información de los datos por medio de modelos entrenados para su uso en la gestión de clientes, filtrando y adaptando la información a través de una capa de anticorrupción y un API | 
| ContextoDisposicion | ContextoAtencionCliente | Open-Host, Capa de anticorrupción | Permite el acceso y disposicipon de imágenes anonimizadas por medio de un API según el plan de suscripción del usuario, utilizando una capa de anticorrupción |

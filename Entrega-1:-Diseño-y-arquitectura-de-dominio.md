# Documentación de dominios y subdominios 

## Dominios y Sub-dominios

### 1.	Dominio principal: Adquisición y Transformqación de Imágenes
Vision Statement: STA gestiona el ciclo de vida completo de los datos médicos anonimizados, asegurando su integridad, privacidad y disponibilidad para el desarrollo de modelos de inteligencia artificial en el sector salud.
Sub-Dominios:
- SD1 (Núcleo): Descripción.
- SD2 (Núcleo): Descripción.

### 2.	Dominio: Entrenamiento de modelos y extracción de Features
### 3.	Dominio: Tercer dominio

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

2. Historias de Usuario

     1. Anonimización de Imágenes: Como ingeniero de datos, quiero que cada imagen médica pase por un proceso de anonimizado para eliminar información personal, asegurando conformidad con regulaciones.
     2. Consulta de Datos por Modalidad: Como desarrollador de IA, quiero filtrar imágenes médicas según modalidad (Rayos X, Tomografía, etc.), para entrenar modelos específicos.


# Documentación del lenguaje ubicuo: Event storming, Big Picture

## As-Is

![Event Storming](https://github.com/user-attachments/assets/40ddf812-82a5-45e5-a1f2-9fd33f812d8b)

![Event Storming (1)](https://github.com/user-attachments/assets/5568be76-6e7e-4322-802a-9c3bee2f56c7)

![Event Storming (2)](https://github.com/user-attachments/assets/dcc12e52-42ba-4571-b88f-df05546e854a)

![Event Storming (3)](https://github.com/user-attachments/assets/e2da8356-5de7-4a4a-a28f-b920db9001d6)

![Event Storming (4)](https://github.com/user-attachments/assets/246b4793-fca0-4651-8385-4ce230b2367a)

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
| Imagenes médicas                                                        | Modelo de lectura |             | ![image](https://github.com/user-attachments/assets/8c91352b-5cf3-439d-b316-7f3276038e9c) |
| Anonimizar los datos                                                    | Comando           |             | ![image](https://github.com/user-attachments/assets/ca46c9cf-8dd6-479b-bd5c-20401c53c087) |
| Ausencia de infromación sensible                                        | Regla de negocio  |             | ![image](https://github.com/user-attachments/assets/dc4f935c-f46d-4a5c-83f2-2003fcfdb65e) |
| Scripts                                                                 | Sistema externo   |             | ![image](https://github.com/user-attachments/assets/7d874367-ad46-437b-8098-ca7172826bf0) |
| Datos anonimizados                                                      | Evento de dominio |             | ![image](https://github.com/user-attachments/assets/0942a9a0-5910-463f-994b-86a3e9ec06ce) |
| Eliminar archivos crudos                                                | Comando           |             | ![image](https://github.com/user-attachments/assets/2486ffa8-30d0-49a8-9d70-e1869df39551) |
| Archivos crudos eliminados                                              | Evento de dominio |             | ![image](https://github.com/user-attachments/assets/f59512ba-ccc9-412d-bb94-639c9f3655a5) |
| Científico de datos                                                     | Actor             |             | ![image](https://github.com/user-attachments/assets/0c41b73c-6604-450d-8641-0e6c50bd591c) |
| Revisar los datos                                                       | Comando           |             | ![image](https://github.com/user-attachments/assets/e7a32af1-68cb-4716-b0b7-57004bcec565) |
| Datos revisados                                                         | Evento de dominio |             | ![image](https://github.com/user-attachments/assets/c97f5b0d-304a-4d40-a38d-c34011b8c974) |
| Validar ausencia de infromación sensible                                | Regla de negocio  |             | ![image](https://github.com/user-attachments/assets/97e84acb-b86b-4228-aab7-835e417b882b) |
| Mapear los datos                                                        | Comando           |             | ![image](https://github.com/user-attachments/assets/fbb1710b-1aa4-4872-87ae-7f24e8b49c80) |
| Imágenes y archivos de diagnostico                                      | Agregación        |             | ![image](https://github.com/user-attachments/assets/ca0cdee4-1483-40aa-b975-1fb8692f823c) |
| Imágenes y archivos de diagnostico puedan ser agrupadas                 | Regla de negocio  |             | ![image](https://github.com/user-attachments/assets/dbb86f97-285b-49c5-a029-d1d08fb1d7c0) |
| Datos mapeados                                                          | Evento de dominio |             | ![image](https://github.com/user-attachments/assets/b93637d2-5a05-402e-9e82-6cc35a0bed46) |
| Ejecutar pipelines para las agrupaciones (ad-hoc)                       | Comando           |             | ![image](https://github.com/user-attachments/assets/fbf4699e-1416-4693-8718-9e277481308c) |
| Dataframes                                                              | Agregación        |             | ![image](https://github.com/user-attachments/assets/f52e1ef6-f615-4192-b6d0-5c856f8d47f1) |
| Pipelines ejecutados                                                    | Evento de dominio |             | ![image](https://github.com/user-attachments/assets/dcf46d6a-b4f3-43b6-a609-41cc858c78aa) |
| Validar el tipo de modalidad, parte del cuerpo y patológico             | Regla de negocio  |             | ![image](https://github.com/user-attachments/assets/c29c9618-9011-4771-a412-1a8262303285) |
| Validar la solicitud del partner                                        | Regla de negocio  |             | ![image](https://github.com/user-attachments/assets/f7717fbc-f4ea-4b0a-b738-f446a60ad732) |
| Guardar archivos estructurados                                          | Comando           |             | ![image](https://github.com/user-attachments/assets/2072bf38-9fb2-4c87-9a3d-d1166b7cc81d) |
| Nube del partener                                                       | Sistema externo   |             | ![image](https://github.com/user-attachments/assets/7f93be3d-e189-444b-a8de-f350114f3b17) |
| Archivos estructurados guardados                                        | Evento de dominio |             | ![image](https://github.com/user-attachments/assets/caef896f-9021-4c32-a4dd-29ad3640b039) |
| Crear/asignar token único para un paciente                              | Comando           |             | ![image](https://github.com/user-attachments/assets/24ea4908-600f-45d1-908c-a49791aec40a) |
| Validar conexión entre paciente, diagnóstico e imágenes                 | Regla de negocio  |             | ![image](https://github.com/user-attachments/assets/1b988196-ae51-4702-86dd-0ff964590606) |
| Validar persistencia en la base de datos                                | Regla de negocio  |             | ![image](https://github.com/user-attachments/assets/e1f3d2ab-9c9e-4d90-b038-8552ad29be40) |
| Token creado                                                            | Evento de dominio |             | ![image](https://github.com/user-attachments/assets/8ac4515e-d1ff-4eda-9ef9-4ad312183f83) |
| Partners                                                                | Actor             |             | ![image](https://github.com/user-attachments/assets/f4f96965-20db-4b33-b0a9-f7ed93608806) |
| Historial Clínico                                                       | Modelo de lectura |             | ![image](https://github.com/user-attachments/assets/a9087371-6be2-4e3c-b573-199557f2b3d5) |



## To-Be

![Event Storming TO-BE](https://github.com/user-attachments/assets/d6464ecc-187f-4212-8fb5-693cb3c422ec)

Primera parte:
![Event Storming TO-BE (1)](https://github.com/user-attachments/assets/05a94535-ef89-42f3-8656-4dbeace38a28)

Segunda parte:
![Event Storming TO-BE (2)](https://github.com/user-attachments/assets/24b109e4-3872-4774-9aa1-3fe15db6ba10)

Tercera parte:
![Event Storming TO-BE (3)](https://github.com/user-attachments/assets/4759f0db-72e8-4522-b1cb-7a5e7cbef006)

### Diferencias con el flujo As-Is:


# Documentación de contextos acotados

## To-Be

![Event Storming TO-BE](https://github.com/user-attachments/assets/d6464ecc-187f-4212-8fb5-693cb3c422ec)

Primera parte:
![Event Storming TO-BE (1)](https://github.com/user-attachments/assets/05a94535-ef89-42f3-8656-4dbeace38a28)

Segunda parte:
![Event Storming TO-BE (2)](https://github.com/user-attachments/assets/24b109e4-3872-4774-9aa1-3fe15db6ba10)

Tercera parte:
![Event Storming TO-BE (3)](https://github.com/user-attachments/assets/4759f0db-72e8-4522-b1cb-7a5e7cbef006)

### Diferencias con el flujo As-Is:


# Documentación de contextos acotados

## Contextos acotados As-Is

**Vision statement:** 

| Nombre de la relacion | Tipo de integración |
| --------------------- | ------------------- |
| Upstream-Downstream | Coordinación |



## Contextos acotados To-Be

**Vision statement:** 

| Nombre de la relacion | Tipo de integración |
| --------------------- | ------------------- |
| Upstream-Downstream | Coordinación |
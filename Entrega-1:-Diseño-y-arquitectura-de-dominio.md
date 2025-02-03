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
| Nombre                                                                                | Tipo              | Descripción | Imagen                               |
| ------------------------------------------------------------------------------------- | ----------------- | ----------- | ------------------------------------ |
| Equipo STA                                                                            | Actor             |             |  |
| Crear ambiente nube virtual privado                                                   | Comando           |             |  |
| Proveedoes ambiente virtual                                                           | Sistema externo   |             | ![image](https://github.com/user-attachments/assets/5d548199-4943-43df-b6f6-ed8ec2062024) |
| Ambiente virtual creado                                                               | Evento de dominio |             | 
![image](https://github.com/user-attachments/assets/a759cec1-dd70-4114-b36d-c550abca595d) |
| Subir datos a la nube                                                                 | Comando           |             | 
![image](https://github.com/user-attachments/assets/f3907a36-0fdd-4692-8b00-0cfc1e38f74f) |
| Datos subidos                                                                         | Evento de dominio |             | 
![image](https://github.com/user-attachments/assets/e2260071-c2f4-4210-9619-564c3185bb5f) |
| Google Drive, Dropbox, o del data center privado del centro de salud y/o laboratorios | Sistema externo   |             | 
![image](https://github.com/user-attachments/assets/8ffd3bd6-19c7-4155-8704-a19722b9be60) |
| Imagenes médicas                                                                      | Modelo de lectura |             | 
![image](https://github.com/user-attachments/assets/8c91352b-5cf3-439d-b316-7f3276038e9c) |
| Anonimizar los datos                                                                  | Comando           |             | 
![image](https://github.com/user-attachments/assets/ca46c9cf-8dd6-479b-bd5c-20401c53c087) |
| Ausencia de infromación sensible                                                      | Regla de negocio  |             | 
![image](https://github.com/user-attachments/assets/dc4f935c-f46d-4a5c-83f2-2003fcfdb65e) |
| Scripts                                                                               | Sistema externo   |             |  |
| Datos anonimizados                                                                    | Evento de dominio |             |  |
| Eliminar archivos crudos                                                              | Comando           |             |  |
| Archivos crudos eliminados                                                            | Evento de dominio |             |  |
| Científico de datos                                                                   | Actor             |             |  |
| Revisar los datos                                                                     | Comando           |             |  |
| Datos revisados                                                                       | Evento de dominio |             |  |
| Validar ausencia de infromación sensible                                              | Regla de negocio  |             |  |
| Mapear los datos                                                                      | Comando           |             |  |
| Imágenes y archivos de diagnostico                                                    | Agregación        |             |  |
| Imágenes y archivos de diagnostico puedan ser agrupadas                               | Regla de negocio  |             |  |
| Datos mapeados                                                                        | Evento de dominio |             |  |
| Ejecutar pipelines para las agrupaciones (ad-hoc)                                     | Comando           |             |  |
| Dataframes                                                                            | Agregación        |             |  |
| Pipelines ejecutados                                                                  | Evento de dominio |             |  |
| Validar el tipo de modalidad, parte del cuerpo y patológico                           | Regla de negocio  |             |  |
| Validar la solicitud del partner                                                      | Regla de negocio  |             |  |
| Guardar archivos estructurados                                                        | Comando           |             |  |
| Nube del partener                                                                     | Sistema externo   |             |  |
| Archivos estructurados guardados                                                      | Evento de dominio |             |  |
| Crear/asignar token único para un paciente                                            | Comando           |             |  |
| Validar conexión entre paciente, diagnóstico e imágenes                               | Regla de negocio  |             |  |
| Validar persistencia en la base de datos                                              | Regla de negocio  |             |  |
| Token creado                                                                          | Evento de dominio |             |  |
| Partners                                                                              | Actor             |             |  |
| Historial Clínico                                                                     | Modelo de lectura |             |  |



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
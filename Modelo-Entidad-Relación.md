# ENTIDADES Y RELACIONES (explicación)

## Relaciones principales

USUARIOS 1 —— N CITAS
Un usuario (paciente) puede tener muchas citas.

PSICOLOGOS 1 —— N CITAS
Un psicólogo puede atender muchas citas.

SERVICIOS 1 —— N CITAS
Cada cita corresponde a un tipo de servicio.

MODALIDADES 1 —— N CITAS
Cada cita tiene una modalidad (online/presencial).

ESTADOS_CITA 1 —— N CITAS
Cada cita tiene un estado (pendiente, confirmada, etc.).



<img width="1170" height="798" alt="image" src="https://github.com/user-attachments/assets/a986040a-8b93-48cd-8ffc-c065511390db" />


## Entidades
## USUARIOS

PK: id_usuario

nombre

apellidos

email

password

telefono

fecha_nacimiento

fecha_registro

FK: id_rol

## ROLES

PK: id_rol

nombre_rol

### Relación:

Un rol puede tener muchos usuarios

Un usuario tiene un solo rol

ROLES 1 —— N USUARIOS

## PSICOLOGOS

PK: id_psicologo

nombre

especialidad

email

telefono

## SERVICIOS

PK: id_servicio

nombre_servicio

descripcion

duracion_min

## MODALIDADES

PK: id_modalidad

nombre_modalidad

## ESTADOS_CITA

PK: id_estado

nombre_estado

## CITAS

PK: id_cita

fecha

hora

observaciones

fecha_creacion

FK: id_usuario

FK: id_psicologo

FK: id_servicio

FK: id_modalidad

FK: id_estado


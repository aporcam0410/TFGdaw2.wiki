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



<img width="1065" height="586" alt="Relacionbasedatos" src="https://github.com/user-attachments/assets/5c781663-401e-4d34-ac64-f2bc252d022a" />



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


Relación

Un rol puede tener muchos usuarios.

Un usuario tiene un solo rol.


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

precio


## PSICOLOGO_SERVICIO

PK: id_psicologo_servicio

FK: id_psicologo

FK: id_servicio

Relación

Un psicólogo puede ofrecer muchos servicios.

Un servicio puede ser ofrecido por muchos psicólogos.

PSICOLOGOS N —— N SERVICIOS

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

precio_final

FK: id_usuario

FK: id_psicologo

FK: id_servicio

FK: id_modalidad

FK: id_estado


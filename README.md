# TPI - Organización Empresarial 2027

## Organización seleccionada
Dirección de Defensa del Consumidor de Mendoza.

## Proyecto tecnológico
Sistema de trazabilidad y seguimiento de reclamos de consumidores.

## Problemática
El desconocimiento del estado de tramitación de los reclamos puede generar incertidumbre, desconfianza y una percepción de inactividad del organismo, aun cuando se estén realizando actuaciones administrativas o esperando una respuesta de la empresa reclamada.

## Propuesta de solución
Desarrollar un sistema de información que permita a los consumidores consultar el estado de sus expedientes, conocer las actuaciones realizadas, recibir notificaciones y visualizar las etapas pendientes del procedimiento.

## Objetivo general
Mejorar la trazabilidad de los reclamos, la transparencia de la gestión pública y la comunicación entre el organismo y los consumidores.

## Autora
Gilda Domínguez.

## Contexto académico
Repositorio de práctica para la capacitación de docentes tutores de Organización Empresarial - UTN TUPAD 2027.

Propuesta académica basada en un organismo real, con datos ficticios y procesos sujetos a validación.

Estado del proyecto: Entrega 1 aprobada; Entrega 2 en preparación

## Historias de usuario

### HU01 - Consulta del estado del reclamo (Issue #2)

Como consumidor, quiero consultar el estado de mi reclamo en línea, para conocer en qué etapa se encuentra su tramitación.

### HU02 - Notificaciones automáticas (Issue #3)

Como consumidor, quiero recibir notificaciones cuando se produzcan cambios en mi expediente, para mantenerme informado sin realizar consultas reiteradas.

### HU03 - Registro de actuaciones administrativas (Issue #4)

Como agente de Defensa del Consumidor, quiero registrar las actuaciones administrativas y actualizar el estado de los reclamos, para garantizar su trazabilidad y mantener informados a los consumidores.

## Criterios de aceptación de las historias de usuario

### HU01 - Consulta del estado del reclamo (Issue #2)

- El consumidor deberá identificarse para acceder a sus reclamos.
- El sistema deberá mostrar el número de expediente y su estado actual.
- El consumidor podrá visualizar el historial cronológico de las actuaciones administrativas habilitadas para su consulta.
- El sistema deberá indicar si existe alguna acción pendiente por parte del consumidor, de la empresa reclamada o del organismo.
- El consumidor solo podrá acceder a los expedientes para los cuales tenga autorización.

### HU02 - Notificaciones automáticas (Issue #3)

- El consumidor podrá registrar y actualizar su correo electrónico.
- El sistema deberá generar una notificación cuando se produzca un cambio de estado del expediente.
- La notificación deberá incluir el número de expediente, la fecha y una descripción de la novedad que pueda comunicarse al consumidor.
- Las notificaciones deberán enviarse dentro de las 24 horas posteriores al registro del cambio.
- El sistema deberá conservar un historial de las notificaciones, registrando el número de expediente, la fecha y hora de envío, el destinatario, el contenido de la notificación y el resultado del envío (enviado o fallido).
- La notificación deberá indicar si el consumidor necesita realizar alguna acción.

### HU03 - Registro de actuaciones administrativas (Issue #4)

- El agente deberá identificarse mediante su usuario y contraseña.
- El sistema deberá permitir registrar nuevas actuaciones administrativas.
- Cada actuación deberá quedar asociada al expediente, la fecha, la hora y el agente responsable.
- El agente podrá actualizar el estado del reclamo según las etapas del procedimiento: recibido, en evaluación, en trámite, en instancia de conciliación, resuelto y archivado.
- El sistema deberá permitir identificar quién debe realizar la próxima acción: el consumidor, la empresa reclamada o el organismo.
- El sistema deberá conservar el historial de modificaciones del expediente.
- El agente deberá poder identificar qué información está habilitada para la consulta del consumidor.
- Los cambios de estado deberán generar las notificaciones correspondientes.

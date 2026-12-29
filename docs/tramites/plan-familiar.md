---
id: TRAM-PLAN-FAMILIAR
titulo: Plan Familiar
version: 1.1
estado: borrador
workflow: WF-CAD-REV-DIG-FIN
roles:
  - ROLE-CAD
  - ROLE-REVISION
  - ROLE-TRAMITES
  - ROLE-FINIQUITO
documentos: []
sistemas_relacionados:
  - Pricose
  - INS
ultima_revision: 2026-12-29
---

# Plan Familiar

## 1. Resumen

El trámite de **Plan Familiar** permite gestionar una solicitud asociada a un plan para el núcleo familiar.

El trámite ingresa al **ROL-CAD**. CAD revisa los documentos adjuntos, si los hay, registra los datos relevantes y crea el trámite en el sistema. Después de CAD, el trámite pasa primero a **ROL-REVISION**.

ROL-REVISION puede enviar la solicitud a la sede mediante ROL-TRAMITES o devolverla a CAD cuando considere necesaria información adicional o existan datos que corregir. En sede, el trámite continúa según el flujo descrito en este documento.

## 2. ROL-CAD, primer paso

Los documentos quedan a consideración del operador; no hay documentos mínimos requeridos.

- CAD revisa y conserva asociados al trámite los documentos que se hayan recibido.
- CAD puede solicitar documentación adicional si la considera necesaria y mantener la solicitud en espera.
- CAD revisa los datos extraídos con el asistente para crear trámites y valida la consistencia de la información.
- Después de completar la creación y validación inicial, CAD envía el trámite a ROL-REVISION.

## 3. ROL-REVISION

ROL-REVISION realiza la revisión técnica y administrativa del trámite.

El revisor carga o confirma los siguientes campos:

- Datos del fundador.
- Vigencia desde.
- Vigencia hasta.
- Demás datos del trámite descritos en la sección 8.

Las acciones posibles son:

- **Enviar a sede:** deriva el trámite a ROL-TRAMITES.
- **Devolver a CAD:** devuelve el trámite a ROL-CAD cuando considere necesaria información adicional o existan datos inconsistentes.
- **Mantener en revisión:** conserva el trámite en revisión mientras se completa la gestión.

Los trámites devueltos a ROL-CAD quedan en pendientes hasta que CAD realice las correcciones y vuelva a enviarlos a revisión.

## 4. ROL-TRAMITES, sede

Una vez enviado por ROL-REVISION, ROL-TRAMITES recibe el trámite en sede.

- El trámite permanece en **Pendientes** mientras se completa la gestión.
- Puede devolver el trámite a ROL-CAD si considera necesaria información adicional o detecta datos inconsistentes.
- Una vez finalizada la gestión, envía el trámite únicamente a ROL-FINIQUITO.

## 5. ROL-FINIQUITO

ROL-FINIQUITO gestiona las pólizas obtenidas durante la gestión mediante el servicio web.

- Si una póliza no existe en SIP, la agrega.
- Si existe, solicita o realiza la actualización correspondiente.
- Envía la notificación al asegurado y al agente.
- Cierra el trámite y deja trazabilidad del cierre.

## 6. Diagrama del flujo para usuarios

```mermaid
flowchart TD
  INICIO(["Inicio"]) --> CAD["1. ROL-CAD"]

  CAD -->|"Información adicional necesaria: devuelve al agente"| AGENTE["Agente completa información"]
  AGENTE --> CAD
  CAD -->|"Validación inicial completada"| REVISION["2. ROL-REVISION"]

  REVISION -->|"Mantener en revisión"| REVISION_PEND["2.1 Revisión pendiente"]
  REVISION_PEND -->|"Mantener"| REVISION_PEND
  REVISION_PEND -->|"Devolver a CAD"| CAD
  REVISION -->|"Devolver a CAD"| CAD
  REVISION_PEND -->|"Enviar a sede"| TRAMITES["3. ROL-TRAMITES / SEDE"]
  REVISION -->|"Enviar a sede"| TRAMITES

  TRAMITES -->|"Gestión pendiente: Mantener (Hold)"| TRAMITES_PEND["3.1 Sede en pendientes"]
  TRAMITES_PEND -->|"Mantener"| TRAMITES_PEND
  TRAMITES_PEND -->|"Devolver a CAD"| CAD
  TRAMITES_PEND -->|"Gestión realizada: enviar a Finiquito"| FINIQUITO["4. ROL-FINIQUITO"]
  TRAMITES -->|"Devolver a CAD"| CAD
  TRAMITES -->|"Gestión realizada: enviar a Finiquito"| FINIQUITO

  FINIQUITO --> CIERRE(["Trámite cerrado"])
```

## 7. Documentos

No hay documentos mínimos requeridos. El operador determina qué documentos son necesarios para cada gestión. Los documentos recibidos se conservan asociados al trámite.

## 8. Datos del trámite

Se reutilizan los campos existentes compatibles. Los campos nuevos se identifican con el prefijo `PlanFamiliar`.

### 8.1 Datos generales

| Sección | Campo | Label | Tipo de dato | Uso |
|---|---|---|---|---|
| PLAN FAMILIAR | `PlanFamiliar.Modalidad` | Modalidad | List | Plan Familiar, Colectivo o Flotilla |
| PLAN FAMILIAR | `PlanFamiliar.Moneda` | Moneda | List | Colones o dólares |
| PLAN FAMILIAR | `Vigencia.Desde` | Vigencia desde | Date | Fecha inicial de vigencia |
| PLAN FAMILIAR | `Vigencia.Hasta` | Vigencia hasta | Date | Fecha final de vigencia |
| PLAN FAMILIAR | `PlanFamiliar.Bonificacion` | Bonificación | Text | Bonificación correspondiente al trámite |

### 8.2 Datos del fundador

| Sección | Campo | Label | Tipo de dato | Uso |
|---|---|---|---|---|
| FUNDADOR | `PlanFamiliar.Fundador.Nombre` | Nombre del fundador | Text | Nombre del fundador |
| FUNDADOR | `PlanFamiliar.Fundador.TipoIdentificacion` | Tipo de cédula | List | Tipo de identificación del fundador |
| FUNDADOR | `PlanFamiliar.Fundador.Identificacion` | Número de cédula | Text | Número de identificación del fundador |

### 8.3 Emisiones y variaciones

Cada campo de notas permite registrar los datos correspondientes a las emisiones o variaciones de la solicitud.

| Sección | Campo | Label | Tipo de dato | Uso |
|---|---|---|---|---|
| EMISIONES | `PlanFamiliar.Emisiones` | Emisiones | Text (notas) | Nombre, placa y parentesco o afinidad |
| VARIACIONES | `PlanFamiliar.Variaciones` | Variaciones | Text (notas) | Póliza, nombre, placa y parentesco o afinidad |

### 8.4 Comentarios

| Sección | Campo | Label | Tipo de dato | Uso |
|---|---|---|---|---|
| OBSERVACIONES | `Observaciones` | Comentarios | Text (notas) | Comentarios generales del trámite |

## 9. Pasos operativos por rol

### 9.1 ROL-CAD

#### Entrada

- Solicitud inicial.
- Documentos adjuntos, si los hay.
- Datos capturados o extraídos automáticamente.

#### Tareas

1. Revisar los documentos recibidos y solicitar otros si se consideran necesarios.
2. Confirmar que los documentos recibidos quedaron asociados al trámite.
3. Validar la consistencia de los datos.
4. Crear el trámite y completar los datos faltantes.
5. Enviar el trámite a ROL-REVISION.

#### Salidas posibles

| Resultado | Próximo rol |
|---|---|
| Información adicional necesaria | Agente |
| Validación inicial completada | ROL-REVISION |

### 9.2 ROL-REVISION

#### Entrada

- Trámite creado por ROL-CAD.
- Documentos asociados, si los hay.
- Datos del trámite.

#### Tareas

1. Revisar los documentos disponibles y los datos técnicos.
2. Cargar o confirmar los datos del fundador.
3. Cargar Vigencia Desde y Vigencia Hasta.
4. Confirmar los demás datos del trámite descritos en la sección 8.
5. Enviar a ROL-TRAMITES o devolver a ROL-CAD.

#### Salidas posibles

| Resultado | Próximo rol |
|---|---|
| Revisión pendiente | ROL-REVISION |
| Información adicional necesaria o datos por corregir | ROL-CAD |
| Revisión aprobada para sede | ROL-TRAMITES |

### 9.3 ROL-TRAMITES

#### Entrada

- Trámite aprobado por ROL-REVISION.
- Datos del trámite revisados.
- Documentos asociados, si los hay.

#### Tareas

1. Gestionar la solicitud en los sistemas del INS.
2. Mantener el trámite en pendientes hasta completar la gestión.
3. Enviar a ROL-FINIQUITO una vez finalizado.

#### Salidas posibles

| Resultado | Próximo rol |
|---|---|
| Gestión pendiente | ROL-TRAMITES |
| Información adicional necesaria o datos por corregir | ROL-CAD |
| Gestión completada | ROL-FINIQUITO |

### 9.4 ROL-FINIQUITO

#### Entrada

- Solicitud gestionada por sede.
- Resultado de la gestión, incluidas las pólizas correspondientes.

#### Tareas

1. Leer las pólizas correspondientes mediante el servicio web.
2. Cargarlas o actualizarlas en SIP.
3. Enviar la notificación al asegurado y al agente.
4. Cerrar el trámite y dejar trazabilidad.

#### Salidas posibles

| Resultado | Estado final |
|---|---|
| Finiquito completado | Trámite cerrado |

## 10. Historial de cambios

| Versión | Fecha | Autor | Cambio | En Producción |
|---|---|---|---|---|
| 1.1 | 2026-12-29 | Equipo funcional | Actualización de campos y documentos del Plan Familiar | No |
| 1.0 | 2026-12-17 | Equipo funcional | Primera versión del Plan Familiar | No |

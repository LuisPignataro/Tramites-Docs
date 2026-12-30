---
id: WF-CAD-REV-DIG-FIN
titulo: Workflow CAD, Revisión, Digitación y Finiquito
version: 1.0
estado: borrador
roles:
  - ROLE-CAD
  - ROLE-REVISION
  - ROLE-TRAMITES
  - ROLE-DIGITACION
  - ROLE-FINIQUITO
usado_por:
  - TRAM-AUTO-EMISION
---

# Workflow CAD → Revisión → Digitación → Finiquito

## 1. Resumen

Este workflow describe el circuito general para trámites que ingresan como solicitud al rol **CAD**, son validados documentalmente, pasan por revisión funcional, digitación operativa y cierre mediante finiquito.

## 2. Diagrama general

```mermaid
stateDiagram-v2
    [*] --> SolicitudIngresada

    SolicitudIngresada --> ValidacionCAD

    ValidacionCAD --> DevueltoAgente: Documentación incompleta
    ValidacionCAD --> TramiteCreado: Documentación completa

    TramiteCreado --> CAD: Continúa en CAD
    TramiteCreado --> Revision: Requiere revisión
    TramiteCreado --> Tramites: Requiere trámite especial
    TramiteCreado --> Digitacion: Listo para digitar
    TramiteCreado --> Finiquito: Listo para finalizar

    Revision --> DevueltoAgente: Falta requisito
    Revision --> CAD: Devolver a CAD
    Revision --> Tramites: Enviar a sede / trámite especial
    Revision --> Digitacion: Aprobado para digitación

    Digitacion --> RevisionFinal: Póliza digitada

    RevisionFinal --> Digitacion: Corregir digitación
    RevisionFinal --> Revision: Revisar inconsistencia
    RevisionFinal --> Finiquito: Datos correctos

    Finiquito --> Finalizado
    DevueltoAgente --> [*]
    Finalizado --> [*]
```

## 3. Estados

| Estado | Código | Descripción | Rol responsable |
|---|---|---|---|
| Solicitud ingresada | ST-SOLICITUD-INGRESADA | Solicitud recibida pendiente de validación | CAD |
| Validación CAD | ST-VALIDACION-CAD | CAD valida documentos y datos iniciales | CAD |
| Trámite creado | ST-TRAMITE-CREADO | El trámite ya fue creado en el sistema | CAD |
| Revisión | ST-REVISION | Revisor valida requisitos y datos técnicos | Revisión |
| Trámites | ST-TRAMITES | Tratamiento especial o derivación a sede | Trámites |
| Digitación | ST-DIGITACION | Digitador carga póliza en sistemas correspondientes | Digitación |
| Revisión final | ST-REVISION-FINAL | Revisor valida la póliza digitada | Revisión |
| Finiquito | ST-FINIQUITO | Se genera cierre del trámite | Finiquito |
| Finalizado | ST-FINALIZADO | Trámite cerrado | Sistema |
| Devuelto al agente | ST-DEVUELTO-AGENTE | Se devuelve por falta de requisitos o corrección | CAD / Revisión |

## 4. Transiciones

| Desde | Hacia | Código | Condición | Acción |
|---|---|---|---|---|
| Solicitud ingresada | Validación CAD | TR-INICIAR-CAD | Solicitud recibida | Asignar a CAD |
| Validación CAD | Devuelto al agente | TR-DEVOLVER-AGENTE | Documentación incompleta | Registrar motivo |
| Validación CAD | Trámite creado | TR-CREAR-TRAMITE | Documentación válida | Crear trámite |
| Trámite creado | Revisión | TR-ENVIAR-REVISION | Requiere revisión | Asignar revisor |
| Trámite creado | Trámites | TR-ENVIAR-TRAMITES | Requiere tratamiento especial | Asignar área |
| Revisión | Digitación | TR-ENVIAR-DIGITACION | Revisión aprobada | Asignar digitador |
| Digitación | Revisión final | TR-ENVIAR-REVISION-FINAL | Póliza digitada | Asignar revisor |
| Revisión final | Digitación | TR-CORREGIR-DIGITACION | Error de digitación | Registrar observación |
| Revisión final | Finiquito | TR-ENVIAR-FINIQUITO | Datos correctos | Generar cierre |
| Finiquito | Finalizado | TR-FINALIZAR | Finiquito generado | Cerrar trámite |

## 5. Reglas globales del workflow

| Código | Regla | Resultado |
|---|---|---|
| WF-RULE-DOC-INCOMPLETA | Si falta documentación obligatoria, no se puede avanzar | Devolver al agente |
| WF-RULE-DATOS-INCONSISTENTES | Si existen datos inconsistentes, requiere revisión manual | Mantener en revisión |
| WF-RULE-DIGITACION-INCORRECTA | Si la revisión final detecta un error, vuelve a digitación | Devolver a digitación |
| WF-RULE-DATOS-CORRECTOS | Si la póliza emitida coincide con los datos del sistema, puede finalizar | Enviar a finiquito |

## 6. Motivos de devolución

| Código | Motivo | Usado por |
|---|---|---|
| DEV-DOC-FALTANTE | Falta documentación obligatoria | CAD / Revisión |
| DEV-DOC-ILEGIBLE | Documento ilegible | CAD / Revisión |
| DEV-DATO-INCONSISTENTE | Datos inconsistentes entre documentos | CAD / Revisión |
| DEV-COTIZACION-FALTANTE | Falta cotización | Revisión |
| DEV-DIGITACION-ERROR | Error en digitación | Revisión final |
| DEV-REQUIERE-SEDE | Requiere envío a sede | CAD / Revisión |

## 7. Eventos sugeridos para el sistema

| Evento | Cuándo ocurre |
|---|---|
| SolicitudRecibida | Cuando ingresa la solicitud |
| DocumentacionValidada | Cuando CAD confirma la documentación completa |
| TramiteCreado | Cuando se crea el trámite |
| TramiteDerivado | Cuando cambia de rol |
| TramiteDevuelto | Cuando vuelve a un rol anterior o al agente |
| CotizacionCompletada | Cuando revisión carga la cotización |
| PolizaDigitada | Cuando digitación completa la carga |
| PolizaVerificada | Cuando la revisión final aprueba |
| FiniquitoGenerado | Cuando se genera el cierre |
| TramiteFinalizado | Cuando se cierra definitivamente |

## 8. Trámites que usan este workflow

- [Emisión de Automóvil](../tramites/emision-voluntario-automoviles.md)
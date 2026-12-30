---
id: TRAM-RIESGOS-TRABAJO-EMISION
titulo: Emisión de Riesgos de Trabajo
version: 1.1
estado: borrador
workflow: WF-CAD-REV-DIG-FIN
roles:
  - ROLE-CAD
  - ROLE-TRAMITES
  - ROLE-REVISION
  - ROLE-DIGITACION
  - ROLE-FINIQUITO
documentos:
  - DOC-SOLICITUD-RT-P1
  - DOC-SOLICITUD-RT-P2
  - DOC-SOLICITUD-RT-P3
  - DOC-PERFECCIONAMIENTO
  - DOC-DEBER-INFORMACION-P1
  - DOC-DEBER-INFORMACION-P2
sistemas_relacionados:
  - Pricose
  - INS
  - Registro nacional
ultima_revision: 2026-08-11
---

# Emisión de Riesgos de Trabajo

## 1. Resumen

El trámite de **Emisión de Riesgos de Trabajo** permite la emisión por ROL-DIGITACION.

El trámite ingresa como una **solicitud** al ROL-CAD **CAD - Centro de Atención Digital**. CAD valida la documentación recibida, extrae datos relevantes y crea el trámite en el sistema.

## 2. ROL-CAD primer paso
El sistema muestra los documentos faltantes en caso de que no se hayan adjuntado los documentos requeridos. CAD puede solicitar que se complete la documentación y mantener la solicitud en espera.

Si los documentos mínimos requeridos están presentes se hace una revisión de los datos extraídos con el **asistente para crear trámites** y se valida la consistencia de la información.

- Verifica si la póliza existe en el INS. Completa el campo **"Cuenta con número de póliza, sí o no"**

ROL-CAD debe completar los datos faltantes.

- Campos Enviar a la sede = sí ➜ **ENVÍA** a ROL-TRAMITES.
  - Cuenta con número de póliza
  - RT-Especial Formación técnica Dual (dos Corto Plazo y Permanente)
  - RT-Sector Público

- Validación
  - Rt-Construcción y RT-Cosechas: Deben tener RT.FormaDePago = corto plazo
  - RT-Adolescente, RT-Agrícola, RT-Hogar, RT-Ocasional, RT-Sector Público: Deben tener RT.FormaDePago ≠ corto plazo

Si no pasa las validaciones el trámite se ↩ **DEVUELVE** y queda en **Pendientes** mientras CAD realiza su trabajo.

- ➜ **ENVÍA** a ROL-REVISION.

## 3.a ROL-REVISION, segundo paso Revisión 

ROL-REVISION valida la información técnica.

- ➜ **ENVÍA** a ROL-DIGITACION para que se digite la póliza en los sistemas del INS.
- ↩ **DEVUELVE** a ROL-CAD si detecta inconsistencias, con comentarios para que el CAD haga las correcciones necesarias.
  - Los trámites devueltos a ROL-CAD quedan en **Pendientes** mientras CAD realiza su trabajo.

## 3.b Sede ROL-TRAMITES
ROL-TRAMITES actúa como un revisor, puede cargar la cotización si no existe, pero no es obligatoria.

- Se debe ingresar el valor **Referencia** para hacer seguimiento del trámite.
- Los trámites en ROL-TRAMITES quedan en **Pendientes** mientras la SEDE realiza su trabajo.

- ➜ **ENVÍA** a ROL-FINIQUITO una vez emitida la póliza e ingresado el número de póliza.
- ↩ **DEVUELVE** a ROL-CAD si detecta inconsistencias, con comentarios para que el CAD haga las correcciones necesarias.
  - Los trámites devueltos a ROL-CAD quedan en **Pendientes** mientras CAD realiza su trabajo.

## 4. ROL-DIGITACION, cuarto paso Digitación 
Digita la póliza en los sistemas del INS, debe ingresar el **número de póliza**.

- ➜ **ENVÍA** a ROL-REVISION para validación final.
- ↩ **DEVUELVE** a ROL-REVISION si detecta inconsistencias, con comentarios para que el revisor haga las correcciones necesarias.

## 5 ROL-REVISION, Revisión final

ROL-REVISION valida la información digitada y la compara con la información del sistema.

- ➜ **ENVÍA** a ROL-FINIQUITO si la póliza ya fue digitada.
- ↩ **DEVUELVE** a ROL-TRAMITES si detecta inconsistencias, con comentarios para que el área de trámites solicite a SEDE que haga las correcciones necesarias.

## 5.1 ROL-TRAMITES, corrección de errores

- Se debe ingresar el valor **Referencia** para hacer seguimiento del trámite.
- Los trámites en ROL-TRAMITES quedan en **Pendientes** mientras la SEDE realiza su trabajo.

- ➜ **ENVÍA** a ROL-REVISOR una vez emitida la póliza e ingresado el número de póliza.
- ↩ **DEVUELVE** a ROL-REVISOR para consultar y el revisor puede insistir o devolver a ROL-CAD si detecta inconsistencias, con comentarios para que el CAD haga las correcciones necesarias.

## 5.2 ROL-REVISION, corrección de errores

ROL-REVISION valida la información.

- ➜ **ENVÍA** a ROL-FINIQUITO si la póliza ya fue digitada.
En caso de error:
- ↩ **DEVUELVE** a ROL-DIGITACION si es necesario que vuelvan a emitir recibos.

## 6. ROL-FINIQUITO

Lee la póliza vía webservice y la carga en SIP.

- Envía notificación al asegurado y al agente.
- Cierra el trámite.

## 7. Diagrama del flujo para usuarios (Puntos 2 al 6)

```mermaid
flowchart TD
  INICIO(["Inicio"]) --> P2["2. ROL-CAD"]

  P2 -->|"ENVÍA según datos del trámite"| P3_a["3.a ROL-REVISION"]
  P2 -->|"ENVÍA según datos del trámite"| P3_b["3.b ROL-TRAMITES"]
  P2 -->|"DEVUELVE"| AGENTE["Agente"]
  
  P3_a -->|"ENVÍA"| P4["4. ROL-DIGITACION"]
 
  P3_b -->|"ENVÍA"| P6["6. ROL-FINIQUITO"]
 

  P4 -->|"ENVÍA"| P5["5. ROL-REVISION"]
  P4 -->|"DEVUELVE"| P3_a

  P5 --> D5{"5. ¿Todo correcto?"}
  D5 -->|"Sí: ENVÍA"| P6
  D5 -->|"No: DEVUELVE"| P5_1["5.1 ROL-TRAMITES"]
  P5_1 -->|"FINALIZA correcciones"| P5

  P6 --> P7(["7. Trámite cerrado"])
```

## 8. Documentos requeridos

| Orden | Documento | Código | Obligatorio | Responsable de validación | Observaciones |
|---:|---|---|---|---|---|
| 1 | Solicitud de riesgos de trabajo - parte 1 | DOC-SOLICITUD-RT-P1 | Sí | ROL-CAD | Documento base del trámite |
| 2 | Solicitud de riesgos de trabajo - parte 2 | DOC-SOLICITUD-RT-P2 | Sí | ROL-CAD | Documento base del trámite |
| 3 | Solicitud de riesgos de trabajo - parte 3 | DOC-SOLICITUD-RT-P3 | Sí | ROL-CAD | Documento base del trámite |
| 4 | Perfeccionamiento | DOC-PERFECCIONAMIENTO | Condicional | ROL-CAD | Se utiliza para el cierre del trámite |
| 5 | Deber de información - parte 1 | DOC-DEBER-INFORMACION-P1 | Condicional | ROL-CAD | Se utiliza para el cierre del trámite |
| 6 | Deber de información - parte 2 | DOC-DEBER-INFORMACION-P2 | Condicional | ROL-CAD | Se utiliza para el cierre del trámite |
| 7 | Registro nacional | DOC-REGISTRO-NACIONAL | Documento de registro nacional | No | Documento de consulta web |

---
## 9. Datos del trámite

Los campos se documentan usando el **nombre actual del campo**, la **sección del formulario** y el **tipo de dato** informado en el archivo de campos.

## 9.1 Datos generales de la solicitud

| Sección | Campo actual | Label | Tipo de dato | Uso |
|---|---|---|---|---|
| FECHA DE SOLICITUD | `Fecha` | Fecha y Hora | Date | Fecha de ingreso o firma de solicitud |
| TIPO DE TRÁMITE | `TIPOTRAMITE` | Tipo | List | Debe corresponder a Emisión |
| TIPO DE TRÁMITE | `Poliza` | Póliza | Text | Número de póliza si corresponde |

## 9.2 Datos del tomador

| Sección | Campo actual | Label | Tipo de dato | Uso |
|---|---|---|---|---|
| DATOS DEL TOMADOR | `Tomador.Nombre` | Nombre o Razón social | Text | Identificación del tomador |
| DATOS DEL TOMADOR | `Tomador.TIpoIdentificacion` | Tipo de Identificación | List | Debe tomarse de catálogo del sistema |
| DATOS DEL TOMADOR | `Tomador.Identificacion` | Identificación | Text | Número de identificación |
| DATOS DEL TOMADOR | `Tomador.Email` | Correo Electrónico | Email | Medio de contacto |
| DATOS DEL TOMADOR | `Tomador.Domicilio` | Domicilio | Text | Dirección |
| DATOS DEL TOMADOR | `Tomador.Provincia` | Provincia | Text | Ubicación |
| DATOS DEL TOMADOR | `Tomador.Canton` | Cantón | Text | Ubicación |
| DATOS DEL TOMADOR | `Tomador.Distrito` | Distrito | Text | Ubicación |
| DATOS DEL TOMADOR | `Tomador.Telefono` | Teléfono | Phone | Teléfono principal |
| DATOS DEL TOMADOR | `Tomador.Telefono2` | Teléfono2 | Phone | Teléfono secundario |
| DATOS DEL TOMADOR | `Tomador.Notificacion` | Notificar | List | Tomador o asegurado |
| DATOS DEL TOMADOR | `Tomador.MedioNotificacion` | Notificar vía | List | Domicilio, teléfono, correo, apartado postal o fax |

## 9.3 Datos de la propiedad
| Sección | Campo actual | Label | Tipo de dato | Uso |
|---|---|---|---|---|
|DATOS INTERMEDIARIO | `RT.CodigoActividad` | Código de actividad | Text | Código de actividad del riesgo de trabajo |

## 9.5 Prima y observaciones
| Sección | Campo actual | Label | Tipo de dato | Uso |
|---|---|---|---|---|
| OBSERVACIONES | `Observaciones` | Observaciones | Text | Comentarios generales |

## 9.6 Datos de la póliza

| Sección | Campo actual | Label | Tipo de dato | Uso |
|---|---|---|---|---|
| DATOS DE LA PÓLIZA | `RT.FormaAseguramiento` | Forma de Aseguramiento | List | RT-Construcción, RT-Cosechas... |
| DATOS DE LA PÓLIZA | `Vigencia.Desde` | Vigencia Desde | Date | Fecha desde |
| DATOS DE LA PÓLIZA | `Vigencia.Hasta` | Vigencia Hasta | Date | Fecha hasta |
| DATOS DE LA PÓLIZA | `RT.FormaDePago` | Forma de pago | List | Corto Plazo, Anual, Semestral, Trimestral, Mensual |

## 10. Pasos operativos por rol

### 10.1 CAD

#### Entrada

- Solicitud inicial.
- Documentos adjuntos.
- Datos capturados o extraídos automáticamente.

#### Tareas

1. Cargar documentos.
2. Validar documentos requeridos.
3. Buscar en el sistema del INS si la póliza ya existe.
4. Validar consistencia de datos.
5. Crear trámite.
6. Completar datos faltantes.
7. Enviar a ROL-DIGITACION o ROL-TRAMITES

#### Salidas posibles

| Resultado | Próximo rol |
|---|---|
| Documentación incompleta | Agente |
| Documentación completa | ROL-REVISION |
| Depende del trámite | ROL-TRAMITES |

### 10.2 Revisión

#### Entrada

- Trámite creado por CAD.
- Documentos validados.
- Datos extraídos.

#### Tareas

1. Validar información técnica.
2. Informar prima deseada.
3. Completar emisión desde / hasta.
4. Enviar a digitación.

#### Salidas posibles

| Resultado | Próximo rol |
|---|---|
| Falta documentación | Agente / ROL-CAD |
| Requiere correcciones | ROL-TRAMITES |
| Aprobado para digitar | ROL-DIGITACION |

### 10.3 Digitación

#### Entrada

- Datos ordenados del sistema.
- Indicaciones del revisor.

#### Tareas

1. Tomar datos desde el sistema.
2. Cargar datos en sistemas del INS, preferentemente copiar y pegar.
3. Digitar la póliza.
4. Registrar resultado, carga número de póliza.
5. Enviar a revisión final.

#### Salidas posibles

| Resultado | Próximo rol |
|---|---|
| Póliza digitada | ROL-REVISION |
| Error detectado | ROL-REVISION |

### 10.4 Revisión final

#### Entrada

- Póliza digitada.
- Datos del sistema.

#### Tareas

1. Validar que la digitación sea correcta.
2. Enviar a finiquito.
3. Devolver a digitación si hay errores.

#### Salidas posibles

| Resultado | Próximo rol |
|---|---|
| Digitación incorrecta | ROL-TRAMITES |
| Datos correctos | ROL-FINIQUITO |

### 10.5 Finiquito

#### Entrada

- Póliza verificada.
- Datos coincidentes.

#### Tareas

1. Enviar notificación al asegurado y al agente.
2. Cerrar trámite.
3. Dejar trazabilidad del cierre.

## 11. Alertas del sistema

| Código | Mensaje | Condición | Rol visible |
|---|---|---|---|
## 12. Historial de cambios

| Versión | Fecha | Autor | Cambio | En Producción |
|---|---|---|---|---|
| 1.0 | 2026-08-07 | Equipo funcional | Primera versión estandarizada | Sí |
| 1.1 | 2026-08-11 | Equipo funcional | Corrección solicitada por Kenneth | Sí |

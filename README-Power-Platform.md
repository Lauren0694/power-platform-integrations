# Integraciones y automatización con Power Platform

Portafolio técnico de experiencia en automatización de procesos, integración de sistemas y aplicaciones empresariales con Power Apps y Power Automate.

## Alcance y confidencialidad

Este repositorio documenta patrones de integración utilizados en mi experiencia profesional. Los diagramas y ejemplos son ilustrativos y utilizan datos ficticios. No contiene código fuente, flujos exportados, credenciales, endpoints ni datos de la empresa. No es una implementación ejecutable ni una copia de sistemas corporativos.

## Experiencia técnica

- **Power Automate:** creación de flujos para orquestar procesos y exponer flujos mediante solicitudes HTTP.
- **Power Apps:** desarrollo de aplicaciones conectadas a APIs a través de flujos de Power Automate.
- **APIs REST:** consumo de servicios internos y de terceros, incluyendo consultas de tipos de cambio y feriados.
- **SQL:** creación y consumo de procedimientos almacenados para procesar y registrar información.
- **SharePoint:** registro y actualización de información desde flujos de automatización.
- **Procesamiento de correos:** análisis de correos electrónicos, extracción de información y registro de los datos en SQL.

## Patrones de integración

### 1. Aplicación Power Apps integrada con APIs y SharePoint

Una aplicación envía una solicitud a Power Automate. El flujo consulta una API, procesa la respuesta y registra la información en SharePoint. Finalmente, devuelve el resultado a la aplicación.

```mermaid
flowchart LR
    A[Power Apps] --> B[Power Automate]
    B --> C[API REST]
    C --> B
    B --> D[SharePoint]
    B --> E[Respuesta a Power Apps]
```

### 2. Procesamiento de correos y registro en SQL

Un flujo recibe un correo, analiza su contenido, extrae los campos necesarios y utiliza un procedimiento almacenado para registrar la información en SQL.

```mermaid
flowchart LR
    A[Correo recibido] --> B[Power Automate]
    B --> C[Análisis y extracción]
    C --> D[Procedimiento almacenado]
    D --> E[(SQL)]
```

### 3. Consulta de servicios externos

Un flujo consulta un servicio de un proveedor, por ejemplo, para obtener un tipo de cambio o consultar feriados. Los datos recibidos se utilizan en el proceso de negocio correspondiente.

```mermaid
flowchart LR
    A[Solicitud HTTP] --> B[Power Automate]
    B --> C[API de proveedor]
    C --> B
    B --> D[Procesamiento de datos]
```

## Ejemplo ilustrativo de intercambio JSON

Solicitud ficticia:

```json
{
  "codigo": "SOL-001",
  "tipo": "consulta"
}
```

Respuesta ficticia:

```json
{
  "estado": "Completado",
  "codigo": "SOL-001",
  "resultado": {
    "valor": "Ejemplo"
  }
}
```

Los ejemplos muestran el formato general de intercambio de datos; no corresponden a contratos de APIs reales.

## Tecnologías

- Microsoft Power Apps
- Microsoft Power Automate
- SharePoint
- SQL y procedimientos almacenados
- APIs REST y HTTP
- JSON

## Nota

Los diagramas representan diseños simplificados de integración. Las implementaciones profesionales se mantienen privadas por confidencialidad.

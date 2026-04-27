# CPI Public Material

Este repositorio contiene esquemas XML (XSD) y ejemplos utilizados para la integración y validación de mensajes IDoc de clientes (DEBMAS06) en SAP Cloud Platform Integration (CPI) u otras herramientas de middleware.

## Descripción de Archivos

A continuación se detalla el propósito de cada archivo en este directorio:

*   **[`CLIENTE_REQUEST.xsd`](./CLIENTE_REQUEST.xsd)**: Un esquema XML (XSD) simplificado y personalizado para la creación o actualización de un cliente. Define una estructura condensada de un IDoc `DEBMAS06`, que incluye únicamente el registro de control `EDI_DC40` y el segmento maestro de datos básicos `E1KNA1M`. Es ideal para mapeos de entrada o peticiones de prueba más livianas que no requieren la complejidad completa del IDoc estándar.
*   **[`DEBMAS.xsd`](./DEBMAS.xsd)**: El esquema XML (XSD) completo y estándar exportado desde SAP para el tipo base de IDoc `_-ISDFPS_-DEBMAS06` (y sus segmentos relacionados). Contiene la definición exhaustiva de todos los segmentos posibles y metadatos de campos para la distribución de maestros de deudores. Este archivo es típicamente importado en herramientas de integración como CPI para realizar validaciones rigurosas de la estructura del IDoc o como estructura destino en los message mappings.
*   **[`SAMPLE_REQUEST.xml`](./SAMPLE_REQUEST.xml)**: Un archivo XML de ejemplo que contiene un payload válido para el esquema simplificado. Muestra cómo debe estructurarse la petición de creación de un cliente, proporcionando los datos de cabecera (`EDI_DC40`) y el segmento de datos (`E1KNA1M`) correspondientes para ser enviados y probados.

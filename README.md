# CPI Public Material

Este repositorio contiene esquemas XML (XSD), WSDL y ejemplos utilizados para la integración y validación de mensajes en SAP Cloud Platform Integration (CPI) u otras herramientas de middleware.

## Descripción de Archivos

A continuación se detalla el propósito de cada archivo en este directorio, categorizados por la clase correspondiente:

### Clase N11

*   **[`CLIENTE_REQUEST.xsd`](./CLIENTE_REQUEST.xsd)**: Un esquema XML (XSD) simplificado y personalizado para la creación o actualización de un cliente. Define una estructura condensada de un IDoc `DEBMAS06`, que incluye únicamente el registro de control `EDI_DC40` y el segmento maestro de datos básicos `E1KNA1M`. Es ideal para mapeos de entrada o peticiones de prueba más livianas que no requieren la complejidad completa del IDoc estándar.
*   **[`DEBMAS.xsd`](./DEBMAS.xsd)**: El esquema XML (XSD) completo y estándar exportado desde SAP para el tipo base de IDoc `_-ISDFPS_-DEBMAS06` (y sus segmentos relacionados). Contiene la definición exhaustiva de todos los segmentos posibles y metadatos de campos para la distribución de maestros de deudores. Este archivo es típicamente importado en herramientas de integración como CPI para realizar validaciones rigurosas de la estructura del IDoc o como estructura destino en los message mappings.
*   **[`SAMPLE_REQUEST.xml`](./SAMPLE_REQUEST.xml)**: Un archivo XML de ejemplo que contiene un payload válido para el esquema simplificado. Muestra cómo debe estructurarse la petición de creación de un cliente, proporcionando los datos de cabecera (`EDI_DC40`) y el segmento de datos (`E1KNA1M`) correspondientes para ser enviados y probados.

### Clase 12

*   **[`id_cliente_request.xsd`](./id_cliente_request.xsd)**: Un esquema XML (XSD) muy simple que define el elemento `id-cliente`. Utilizado como esquema fuente para enviar la petición de un identificador de cliente en un flujo de integración.
*   **[`z_ws_get_bp_data.wsdl`](./z_ws_get_bp_data.wsdl)**: Definición del servicio web SOAP (WSDL) `Z_WS_GET_BP_DATA`. Este documento describe el contrato del servicio para consultar o interactuar con los datos de Business Partners (clientes) expuesto desde el sistema SAP backend, necesario para configurar los adaptadores SOAP correspondientes en CPI.

### Clase 13

*   **[`source_country.xsd`](./source_country.xsd)**: Un esquema XML (XSD) sencillo que define un elemento raíz con el campo `PaisISOCode`. Se utiliza típicamente como estructura origen en los mapeos (message mappings) para proveer un código de país en formato ISO.
*   **[`CountryInfoService_1.wsdl`](./CountryInfoService_1.wsdl)**: Definición del servicio web SOAP (WSDL) público `CountryInfoService`. Provee el contrato de operaciones para consultar información global de países (como la moneda, capital, idioma, etc.) a partir de un código ISO, útil para configurar integraciones y llamadas a servicios externos mediante el adaptador SOAP en CPI.

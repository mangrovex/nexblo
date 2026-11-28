# Propuesta Nexblo

## Red consorcial de evidencia verificable con Hyperledger Fabric

**Fecha:** 28 de noviembre de 2026  
**Estado:** propuesta para validación con la Cámara Ecuatoriana de Blockchain y Web3

**URL prevista del proyecto** · [mangrovex.github.io/nexblo/](https://mangrovex.github.io/nexblo/)

## 1. Resumen ejecutivo

Se propone **Nexblo**, una infraestructura consorcial basada en Hyperledger Fabric que permite a empresas, auditores, certificadores, proveedores y entidades autorizadas verificar la integridad y trazabilidad de evidencias empresariales sin publicar documentos confidenciales ni datos personales en la cadena.

El primer producto será un **pasaporte verificable de cumplimiento y cadena de custodia** integrado con Odoo. Registrará huellas criptográficas y eventos de documentos, auditorías, certificados, lotes y entregas. Los archivos y datos operativos permanecerán fuera de la cadena, bajo control de cada organización. La red aportará una prueba compartida de quién declaró qué, cuándo y bajo qué autorización.

No se plantea una criptomoneda, token negociable ni sustitución de los registros oficiales. La propuesta es infraestructura empresarial permissionada para resolver problemas concretos de confianza, conciliación y auditoría.

## 2. Problema que resuelve

En Ecuador, una misma evidencia suele circular por correo, PDF, hojas de cálculo y sistemas aislados. Esto genera:

- dificultad para confirmar qué versión de un certificado o documento es auténtica;
- conciliaciones repetidas entre empresas, auditores y clientes;
- poca trazabilidad del origen, transformación y custodia de productos;
- auditorías lentas por evidencia dispersa;
- riesgo de alteración, duplicidad o uso de documentos vencidos;
- barreras para que una pyme demuestre cumplimiento ante compradores y financiadores.

Una base de datos central resuelve parte del problema, pero mantiene a una sola organización como custodio y árbitro. Fabric tiene sentido cuando intervienen varias entidades independientes y ninguna debe controlar unilateralmente el historial compartido.

## 3. Alineación con la Cámara

La iniciativa aterriza los ejes publicados por la Cámara:

| Eje de la Cámara | Aporte de Nexblo |
|---|---|
| Innovación tecnológica aplicada | Caso productivo medible, no especulativo, integrado con procesos empresariales existentes |
| Comunidad y alianzas | Red con nodos de empresas, certificadores, academia y Cámara |
| Promoción de startups | API y entorno sandbox para que terceros desarrollen soluciones sobre la red |
| Educación | Laboratorios de Fabric, identidad, contratos inteligentes y privacidad con casos ecuatorianos |
| Certificaciones y buenas prácticas | Verificación de vigencia, emisor e integridad de certificados y evidencias |
| Incidencia normativa | Sandbox con evidencia técnica para discutir gobernanza, protección de datos e interoperabilidad |
| Resolución de conflictos | Línea de tiempo verificable de eventos y documentos para mediación o peritaje, sin pretender reemplazar la prueba legal |
| Transparencia | Métricas públicas agregadas y verificables, sin revelar información empresarial confidencial |

## 4. Caso de uso inicial

### Pasaporte verificable de cumplimiento y cadena de custodia

Cada activo —documento controlado, certificado, auditoría, hallazgo, lote o entrega— recibe un identificador estable. Cada organización autorizada registra eventos firmados:

1. **Emisión:** se registra emisor, tipo, fecha, vigencia y hash del documento.
2. **Transferencia o transformación:** se relacionan lotes de entrada y salida sin exponer precios ni información sensible.
3. **Verificación:** un auditor o comprador compara el hash del documento recibido con el registrado.
4. **Revocación o vencimiento:** el emisor cambia el estado, conservando el historial.
5. **Cierre:** queda una línea de tiempo auditable de aprobaciones, entregas, hallazgos y correcciones.

### Piloto sectorial recomendado

Iniciar con una cadena corta de **cacao o camarón**, productos relevantes para la exportación ecuatoriana, con cuatro tipos de participante:

- productor o proveedor;
- procesador/exportador;
- certificador o auditor independiente;
- Cámara como operador de gobernanza y observador del piloto.

El piloto debe limitarse a 3–5 organizaciones, 1 producto, 1 proceso y 3 tipos de evidencia. El objetivo no es cubrir toda la exportación, sino demostrar reducción de tiempo de verificación, detección de documentos inconsistentes y trazabilidad entre lotes.

## 5. Arquitectura propuesta

### Red Fabric

- Hyperledger Fabric 2.5 LTS o versión estable validada al iniciar el proyecto.
- Una organización Fabric por participante institucional; MSP y certificados X.509 administrados por cada miembro.
- Dos o tres nodos de ordenamiento con Raft, operados por organizaciones distintas.
- Un canal inicial para el consorcio.
- **Private Data Collections** para información que solo deban conocer las partes de una operación.
- Estado público del canal limitado a identificadores, hashes, estados, timestamps lógicos y referencias no personales.
- Chaincode con ciclo de vida y políticas de endoso aprobadas por el consorcio.

### Integración Odoo

Crear una capa común desacoplada de los módulos de negocio:

- `fabric_connector`: configuración, identidad institucional, cliente Gateway, colas, reintentos y monitoreo;
- `fabric_evidence`: modelo genérico de evidencia, cálculo de hash, registro, verificación y revocación;
- `fabric_iso_compliance`: integración con documentos, auditorías, NCR/CAPA y certificados;
- `fabric_supply_trace`: lotes, relaciones de transformación y transferencias;
- portal público de verificación por QR o identificador, mostrando únicamente datos autorizados.

Odoo seguirá siendo el sistema operativo y de registro interno. Fabric será el libro compartido de pruebas entre organizaciones, no una réplica de toda la base de datos.

### Datos dentro y fuera de la cadena

**En cadena:** ID opaco, hash SHA-256, tipo de evento, organización emisora, estado, versión, relación con otros IDs y referencia temporal.

**Fuera de cadena:** PDF, factura, nombre de persona, cédula/RUC cuando identifique a una persona natural, historia clínica, precio, geolocalización precisa, secretos comerciales y cualquier dato sujeto a rectificación o eliminación.

La regla de diseño será: si el proceso puede verificarse mediante un hash o una afirmación mínima, el dato original no entra en el ledger.

## 6. Encaje con las iniciativas existentes

| Iniciativa actual | Integración propuesta | Prioridad |
|---|---|---|
| `iso_compliance` | Hash y estado de documentos controlados, auditorías y evidencia de NCR/CAPA | Alta |
| `iso_compliance_hse_*` | Cadena de custodia de evidencias de inspección e incidentes, excluyendo información clínica | Alta |
| `stock_import_risk` | Prueba de procedencia y versión de conjuntos de datos; trazabilidad futura de lotes críticos | Media |
| `sale_dealer_portal` | Garantías/RMA verificables por serie y eventos entre fabricante, distribuidor y cliente | Media |
| `account_facturaec_invoice` / `website_einvoice_ec` | Anclaje del hash y estado del comprobante autorizado; nunca reemplazar la autorización del SRI | Media |
| `base_ec_open_data_dashboard` y `base_cenace_monitor` | Sellado de captura, archivo fuente y versión para demostrar integridad y revisiones | Media |
| `account_uafe_resu` | Solo integridad y trazabilidad del archivo de reporte; ningún dato AML en la cadena compartida | Baja / restringida |
| módulos médicos | Excluidos del primer piloto por sensibilidad y obligaciones reforzadas de privacidad | No iniciar |

## 7. Gobernanza del consorcio

Antes de desplegar producción, los miembros deben aprobar:

- criterios de admisión, suspensión y salida;
- responsabilidades de operador, miembro, auditor y observador;
- política de emisión y revocación de identidades;
- quién puede proponer y aprobar cambios de chaincode;
- políticas de endoso por tipo de transacción;
- niveles de servicio, respaldos y recuperación;
- clasificación, retención y eliminación de datos fuera de cadena;
- respuesta a incidentes y compromiso de claves;
- costos y mecanismo de sostenibilidad;
- procedimiento de controversias y valor probatorio esperado;
- derecho de auditoría técnica y publicación de métricas.

La Cámara puede liderar el marco de gobernanza y el catálogo de buenas prácticas, pero no debería ser el único operador técnico ni poseer unilateralmente las claves del consorcio.

## 8. Privacidad y marco jurídico

Ecuador cuenta con la Ley Orgánica de Protección de Datos Personales y su Reglamento. La evaluación jurídica debe ocurrir antes del piloto y contemplar base de legitimación, finalidad, minimización, conservación, derechos del titular, transferencias y seguridad.

El proyecto de ley general sobre blockchain fue archivado por la Asamblea Nacional en octubre de 2025. Por ello no debe presentarse el piloto como amparado por una “ley blockchain” especial ni atribuir al registro distribuido efectos jurídicos automáticos. Se aplican las normas vigentes de datos personales, comercio electrónico, firma electrónica, contratación, prueba y regulación sectorial.

Controles mínimos:

- evaluación de impacto de protección de datos;
- ningún dato personal directo en el ledger;
- IDs opacos no reversibles y separación de tablas de correspondencia;
- cifrado en tránsito y reposo;
- claves en HSM o gestor de secretos en producción;
- revocación de certificados y rotación documentada;
- logs de acceso y alertas;
- pruebas de penetración y revisión independiente del chaincode;
- mecanismo fuera de cadena para rectificación, supresión y retención.

## 9. Fases y entregables

### Fase 0 — Descubrimiento y selección (3 semanas)

- mapa de actores y proceso actual;
- matriz “blockchain vs. base compartida” con criterio de continuar o detener;
- caso de negocio, línea base y KPIs;
- análisis jurídico y evaluación de impacto preliminar;
- carta de intención de al menos tres organizaciones independientes.

### Fase 1 — Sandbox técnico (6 semanas)

- red Fabric de desarrollo con tres organizaciones;
- chaincode de evidencia y ciclo de vida;
- conectores Odoo y cola transaccional;
- registro/verificación de documentos y QR;
- pruebas automáticas, modelo de amenazas y manual de operación.

### Fase 2 — Piloto controlado (8–10 semanas)

- proceso real de cacao o camarón;
- private data collections;
- tablero de operación y auditoría;
- capacitación para operadores y desarrolladores;
- medición antes/después y auditoría independiente.

### Fase 3 — Producto consorcial

- gobierno definitivo y acuerdos de participación;
- alta disponibilidad, HSM, monitoreo y recuperación;
- certificación de buenas prácticas con la Cámara;
- API para startups y nuevos casos de uso;
- expansión solo cuando el piloto alcance sus métricas.

## 10. Indicadores de éxito y criterios de salida

| Indicador | Meta inicial |
|---|---:|
| Tiempo para verificar una evidencia | reducción ≥ 60 % |
| Evidencias verificables sin intercambio manual | ≥ 80 % |
| Eventos procesados sin conciliación correctiva | ≥ 99 % |
| Tiempo de incorporación de una organización sandbox | ≤ 2 días |
| Datos personales directos almacenados en cadena | 0 |
| Incidentes críticos de claves o privacidad | 0 |
| Participantes independientes activos | ≥ 3 |

El piloto debe detenerse o rediseñarse si no existen al menos tres entidades con necesidad real de escritura compartida, si una sola entidad controla todos los datos o si una API firmada y una base convencional ofrecen el mismo resultado con menor costo y riesgo.

## 11. Propuesta para presentar a la Cámara

Solicitar una mesa técnica de 90 minutos con el siguiente objetivo:

> Validar Nexblo como piloto de infraestructura empresarial permissionada para evidencias de cumplimiento y trazabilidad exportadora, conformar un grupo fundador de 3–5 organizaciones y acordar un sandbox de 90 días con métricas públicas y privacidad por diseño.

Llevar a la reunión:

1. demostración Odoo de un documento o lote;
2. verificación del hash y estado desde una segunda organización;
3. borrador de gobernanza de una página;
4. matriz de datos dentro/fuera de cadena;
5. presupuesto por fases, no una cotización cerrada antes del descubrimiento;
6. propuesta de laboratorio académico y capacitación conjunta.

## 12. Fuentes de referencia

- Cámara Ecuatoriana de Blockchain y Web3: <https://www.camarablockchainec.org/>
- Innovación y comunidad de la Cámara: <https://camarablockchainec.org/paginas/innovacion.html>
- Portal de transparencia de la Cámara: <https://www.camarablockchainec.org/paginas/transparencia.html>
- Hyperledger Fabric, modelo permissionado: <https://hyperledger-fabric.readthedocs.io/en/latest/fabric_model.html>
- Hyperledger Fabric, datos privados: <https://hyperledger-fabric.readthedocs.io/en/release-2.5/private-data/private-data.html>
- Ley Orgánica de Protección de Datos Personales, Registro Oficial: <https://www.registroficial.gob.ec/quinto-suplemento-al-registro-oficial-no-459/>
- Reglamento General de la LOPDP: <https://www.registroficial.gob.ec/tercer-suplemento-al-registro-oficial-no-435/>
- Archivo del proyecto de ley sobre blockchain, Asamblea Nacional: <https://www.asambleanacional.gob.ec/es/node/111168>
- Análisis de comercio exterior 2024, MPCEIP: <https://www.produccion.gob.ec/wp-content/uploads/2025/02/Analisis-trimestral-de-comercio-exterior-2024.pdf>


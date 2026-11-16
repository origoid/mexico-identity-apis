# Mexico identity verification APIs

A sourced list of APIs that verify Mexican identity data: **CURP** (RENAPO), **INE voter ID** (Lista Nominal) and **IMSS** (NSS, employment, contribution weeks, plus ISSSTE).

*Lista con fuentes de APIs que verifican datos de identidad en México: CURP (RENAPO), credencial del INE (Lista Nominal) e IMSS (NSS, empleo, semanas cotizadas, más ISSSTE). La tabla del IMSS está en español en [origoid.com/comparativa-apis-imss.html](https://origoid.com/comparativa-apis-imss.html).*

Last reviewed: **November 15, 2026**.

## How to read the tables

- **Yes**: the provider's public pages document it as a dedicated query or feature and present it as available. Every "Yes" links to the page that says so.
- **No**: the pages we read do not document it, it only comes inside another product, the page states it is under maintenance, or it is not public. "No" does not mean the provider cannot do it.
- Nothing here was tested. The list compares what is published, not quality, availability or speed.
- Maintained by [OrigoID](https://origoid.com), which is one of the providers listed. Its row comes first and follows the same rules as everyone else's. The rest are in alphabetical order.

Four columns mean the same in every table:

- **Price published**: the public pages give figures that let you work out what one query costs.
- **Free trial**: the provider states free credits, free queries or a free account that can call the API. A sandbox with fixed sample responses does not count.
- **Server SDK**: an official package to call the API from a backend, in a public registry or repository. SDKs that capture documents or faces on web or mobile do not count. It refers to the provider's API in general.
- **MCP server**: a public MCP server that runs the provider's API. A server that only searches the documentation does not count. It refers to the provider's API in general.

## Contents

- [CURP validation (RENAPO)](#curp-validation-renapo)
- [INE voter ID validation (Lista Nominal)](#ine-voter-id-validation-lista-nominal)
- [IMSS: NSS, employment and contribution weeks](#imss-nss-employment-and-contribution-weeks)
- [Official sources](#official-sources)
- [Glossary](#glossary)
- [Corrections and additions](#corrections-and-additions)

## CURP validation (RENAPO)

Providers that document a dedicated API query to validate a CURP, the 18-character Mexican population registry key.

- **CURP validation**: a query that receives a CURP and returns whether it is valid, with the person's record.
- **Lookup by personal data**: a query that finds the CURP in the registry from name, date of birth, sex and state of birth. A CURP calculated by an algorithm does not count.

| Provider | CURP validation | Lookup by personal data | Price published | Free trial | Server SDK | MCP server |
|---|---|---|---|---|---|---|
| OrigoID | [Yes](https://origoid.com/en/curp-validation.html) | [Yes](https://docs.origoid.com/en/api-reference/renapo/retrieve-curp-via-demographics) | [Yes](https://origoid.com/en/#precios) | [Yes](https://origoid.com/en/#precios) | [Yes](https://github.com/origoid) | [Yes](https://github.com/origoid/mcp-server) |
| AlphaTech | [Yes](https://alphatechsis.com/productos/curp-finder.html) | [Yes](https://alphatechsis.com/productos/curp-finder.html) | No | [Yes](https://alphatechsis.com/) | No | No |
| API Market | [Yes](https://apimarket.mx/marketplace/valida-curp) | No | [Yes](https://apimarket.mx/pricing) | [Yes](https://apimarket.mx/pricing) | [Yes](https://pypi.org/project/apimarket/) | No |
| Círculo de Crédito | [Yes](https://developer.circulodecredito.com.mx/producto/identity-data-api) | [Yes](https://developer.circulodecredito.com.mx/sites/default/files/swagger/1763656935/Iden_Data.yaml) | No | No | [Yes](https://github.com/APIHub-CdC) | No |
| Didit | [Yes](https://docs.didit.me/api-reference/database-validation/mexico/curp) | No | [Yes](https://didit.me/pricing.md) | [Yes](https://didit.me/pricing.md) | [Yes](https://docs.didit.me/integration/server-sdks/overview) | [Yes](https://docs.didit.me/integration/mcp/overview) |
| Incode | [Yes](https://developer.incode.com/api-reference/api-validate-curp-v4/) | [Yes](https://developer.incode.com/api-reference/api-validate-curp-by-data-v4/) | No | No | No | No |
| JAAK | [Yes](https://www.jaak.ai/docs/consultas-oficiales/api/renapo-curp) | No | No | No | No | No |
| Kiban | [Yes](https://docs.kiban.com/reference/validate-by-curp) | [Yes](https://docs.kiban.com/docs/curp-validación-de-curp-por-datos) | No | No | No | [Yes](https://docs.kiban.com/docs/introducción-al-mcp-de-kiban) |
| Nubarium | [Yes](https://documenter.nubarium.com/) | [Yes](https://documenter.nubarium.com/) | No | No | No | No |
| Nufi | [Yes](https://docs.nufi.mx/docs/api-docs-2023/cbe4c56fbf551-endpoint-calcular-validar-curp) | [Yes](https://docs.nufi.mx/docs/api-docs-2023/cbe4c56fbf551-endpoint-calcular-validar-curp) | No | [Yes](https://www.nufi.mx/apis-validación-identidad/apis) | No | [Yes](https://www.npmjs.com/package/@nufimx/mcp) |
| REM Tools | [Yes](https://www.remtools.io/docs/api/verification) | [Yes](https://www.remtools.io/docs/api/verification) | No | No | No | No |
| Tlaloc | [Yes](https://www.tlaloc.sh/es/services/curp.html) | [Yes](https://www.tlaloc.sh/es/services/curp.html) | [Yes](https://www.tlaloc.sh/es/pricing.html) | [Yes](https://www.tlaloc.sh/es/pricing.html) | No | [Yes](https://www.tlaloc.sh/es/services/mcp.html) |
| Tu Identidad | [Yes](https://tuidentidad.com/es_es/validacion-de-curp/) | [Yes](https://tuidentidad.com/es_es/validacion-de-curp/) | No | No | No | No |
| Valida CURP | [Yes](https://api.valida-curp.com.mx/documentacion) | No | [Yes](https://valida-curp.com.mx/precios) | [Yes](https://valida-curp.com.mx/precios) | No | No |
| Verificamex | [Yes](https://identity.docs.verificamex.com/renapo/curp-validation/) | No | [Yes](https://verificamex.com/precios/verificacion-identidad) | [Yes](https://verificamex.com/soluciones/api-curp) | No | No |
| Verifik | [Yes](https://docs.verifik.co/identity/mexico/) | No | No | [Yes](https://verifik.co/en/mexico-ine-verification-api/) | No | No |

16 providers. 10 document a lookup by personal data, 6 publish a price, 9 state a free trial, 4 have a public server SDK and 5 a public MCP server.

- API Market ([source](https://apimarket.mx/marketplace/obtener-curp-por-datos)) and Valida CURP ([source](https://api.valida-curp.com.mx/documentacion)) document a CURP calculated by an algorithm from personal data, not looked up in the registry. That is why they have "No" under lookup.
- AlphaTech [states](https://alphatechsis.com/desarrolladores/index.html) it has SDKs and an MCP server, distributed only inside its customer portal.
- JAAK [publishes prices](https://www.jaak.ai/precios) for its web platform; API access requires a setup fee whose amount is not published. Verifik publishes monthly plans, not the cost of a query.
- Left out: Truora validates the CURP [inside a background check](https://dev.truora.com/guides/check_type_person_guide/), not as a dedicated query. Verifica ID mentions CURP verification without documenting an API. API Pull prices each query in a cryptocurrency.

## INE voter ID validation (Lista Nominal)

Providers that document a dedicated API query to check a voter ID card against the INE registry.

- **INE validation**: a query that checks the card's data against the INE registry.
- **OCR of the card**: reads the data from a photo of the voter ID.
- **Face match**: compares a selfie with the photo on the ID.

| Provider | INE validation | OCR of the card | Face match | Price published | Free trial | Server SDK | MCP server |
|---|---|---|---|---|---|---|---|
| OrigoID | [Yes](https://origoid.com/en/ine-validation.html) | [Yes](https://origoid.com/en/ine-ocr.html) | [Yes](https://origoid.com/en/face-match.html) | [Yes](https://origoid.com/en/#precios) | [Yes](https://origoid.com/en/#precios) | [Yes](https://github.com/origoid) | [Yes](https://github.com/origoid/mcp-server) |
| AlphaTech | [Yes](https://alphatechsis.com/productos/ine-finder.html) | [Yes](https://alphatechsis.com/productos/ine-finder.html) | [Yes](https://alphatechsis.com/productos/biometrics-doc.html) | No | [Yes](https://alphatechsis.com/) | No | No |
| Círculo de Crédito | [Yes](https://developer.circulodecredito.com.mx/producto/identity-data-api) | No | No | No | No | [Yes](https://github.com/APIHub-CdC) | No |
| Didit | [Yes](https://docs.didit.me/api-reference/database-validation/mexico/ine-vigencia) | [Yes](https://docs.didit.me/core-technology/id-verification/overview) | [Yes](https://docs.didit.me/core-technology/face-match/overview) | [Yes](https://didit.me/pricing.md) | [Yes](https://didit.me/pricing.md) | [Yes](https://docs.didit.me/integration/server-sdks/overview) | [Yes](https://docs.didit.me/integration/mcp/overview) |
| Incode | [Yes](https://developer.incode.com/api-reference/api-validate-ine/) | [Yes](https://developer.incode.com/integrate-by-platform/fetch-extracted-ocr/) | [Yes](https://developer.incode.com/features-and-modules/face-match/) | No | No | No | No |
| JAAK | [Yes](https://www.jaak.ai/docs/consultas-oficiales/api/ine) | [Yes](https://www.jaak.ai/ocr-documental) | [Yes](https://www.jaak.ai/docs/productos/one-to-one) | No | No | No | No |
| Kiban | [Yes](https://docs.kiban.com/reference/lista-nominal) | [Yes](https://docs.kiban.com/reference/ine-ocr-data-extraction) | [Yes](https://docs.kiban.com/docs/reconocimiento-facial-1) | No | No | No | [Yes](https://docs.kiban.com/docs/introducción-al-mcp-de-kiban) |
| Nubarium | [Yes](https://documenter.nubarium.com/) | [Yes](https://documenter.nubarium.com/) | [Yes](https://documenter.nubarium.com/) | No | No | No | No |
| Nufi | [Yes](https://docs.nufi.mx/docs/api-docs-2023/t4hu6tf8vppzu-endpoint-validar-ine-v2) | [Yes](https://docs.nufi.mx/docs/api-docs-2023/91albnj5p22rq-ocr-ine-ife-v4) | [Yes](https://docs.nufi.mx/docs/api-docs-2023/fd78c642be5da-biometria-comparacion-ine-ife-vs-imagen-de-rostro) | No | [Yes](https://www.nufi.mx/apis-validación-identidad/apis) | No | [Yes](https://www.npmjs.com/package/@nufimx/mcp) |
| REM Tools | [Yes](https://www.remtools.io/docs/api/verification) | [Yes](https://www.remtools.io/docs/api/vision) | [Yes](https://www.remtools.io/docs/api/people) | No | No | No | No |
| Tu Identidad | [Yes](https://tuidentidad.com/es_es/valida-ine-en-segundos/) | [Yes](https://docs.tuidentidad.com/docs.html) | [Yes](https://tuidentidad.com/es_es/verificacion-biometrica-avanzada/) | No | No | No | No |
| Verificamex | [Yes](https://identity.docs.verificamex.com/ine-validation/nominal-list-validation/) | [Yes](https://identity.docs.verificamex.com/ine-validation/frontal-ocr-ine/) | [Yes](https://identity.docs.verificamex.com/ine-validation/compare-face/) | [Yes](https://verificamex.com/precios/verificacion-identidad) | [Yes](https://verificamex.com/soluciones/api-curp) | No | No |
| Verifik | [Yes](https://docs.verifik.co/identity/mexico-ine/) | [Yes](https://docs.verifik.co/identity/mexico-ine-ocr/) | [Yes](https://docs.verifik.co/biometrics/compare/) | No | [Yes](https://verifik.co/en/mexico-ine-verification-api/) | No | No |

13 providers. 12 document OCR of the card, 12 a face match, 3 publish a price, 6 state a free trial, 3 have a public server SDK and 4 a public MCP server.

- Círculo de Crédito and Didit describe INE validation without using the term "Lista Nominal".
- The notes on AlphaTech, JAAK and Verifik in the CURP section apply here too.

## IMSS: NSS, employment and contribution weeks

Providers that document at least one dedicated IMSS query by API. The same table in Spanish, with what each one requires and how it delivers the result, is at [origoid.com/comparativa-apis-imss.html](https://origoid.com/comparativa-apis-imss.html) ([English](https://origoid.com/en/imss-api-comparison.html)).

- **NSS**, **Current employment**, **Contribution weeks**, **ISSSTE**: a query dedicated to that data. Data that only comes inside another query counts as "No". Entitlement validity ("vigencia de derechos") is a different service and does not count as current employment.
- **Status page**: counts when it is public and lists the IMSS services.

| Provider | NSS | Current employment | Contribution weeks | ISSSTE | Price published | Status page |
|---|---|---|---|---|---|---|
| OrigoID | [Yes](https://docs.origoid.com/es/api-reference/social-security/get-nss-async) | [Yes](https://docs.origoid.com/es/api-reference/social-security/employment-status-async) | [Yes](https://docs.origoid.com/es/api-reference/social-security/contribution-weeks) | [Yes](https://docs.origoid.com/es/api-reference/social-security/issste-record) | [Yes](https://origoid.com/en/#precios) | [Yes](https://status.origoid.com) |
| AlphaTech | [Yes](https://alphatechsis.com/productos/nss-finder.html) | No | [Yes](https://alphatechsis.com/productos/imss-finder.html) | [Yes](https://alphatechsis.com/productos/issste-finder.html) | No | No |
| API Market | [Yes](https://apimarket.mx/marketplace/localiza-nss-con-curp) | No | No | No | [Yes](https://apimarket.mx/pricing) | No |
| Belvo | No | [Yes](https://developers.belvo.com/products/employments_mexico/employments-mexico-introduction) | [Yes](https://developers.belvo.com/products/employments_mexico/employments-mexico-introduction) | [Yes](https://developers.belvo.com/products/employments_mexico/employments-mexico-introduction) | No | [Yes](https://institutions.belvo.com) |
| Círculo de Crédito | No | [Yes](https://developer.circulodecredito.com.mx/producto/eva) | No | [Yes](https://developer.circulodecredito.com.mx/producto/eva) | No | No |
| Consulta Única | [Yes](https://docs.consultaunica.mx/services/imss/nss_fast.html) | No | [Yes](https://docs.consultaunica.mx/services/imss/sc_premium.html) | No | [Yes](https://consultaunica.mx/paquetes) | [Yes](https://status.consultaunica.mx/) |
| Incode | No | No | [Yes](https://developer.incode.com/api-reference/get-imss/) | No | No | No |
| Kiban | [Yes](https://docs.kiban.com/reference/nss) | No | No | [Yes](https://docs.kiban.com/docs/historial-laboral-del-issste) | No | [Yes](https://status.kiban.com/) |
| Nubarium | [Yes](https://documenter.nubarium.com/) | [Yes](https://documenter.nubarium.com/) | [Yes](https://nubarium.com/productos) | [Yes](https://documenter.nubarium.com/) | No | No |
| Palenca | No | [Yes](https://www.palenca.com/mx/cobertura/trabajadores-formales/) | No | No | No | No |
| Tu Identidad | [Yes](https://docs.tuidentidad.com/docs.html) | No | [Yes](https://tuidentidad.com/es_es/validacion-de-historial-laboral/) | No | No | No |

11 providers. 2 document the three IMSS queries (NSS, current employment and contribution weeks), 6 document ISSSTE, 3 publish a price and 4 have a public status page that lists IMSS.

- API Market's contribution-weeks page [states](https://apimarket.mx/marketplace/consultar-historial-laboral) the service is under maintenance.
- Left out: Nufi and Verifica ID mention IMSS without documenting the query. Trully's site could not be opened. API Pull prices each query in a cryptocurrency.

## Official sources

The public pages where a person can check their own data. None of them is an API for companies.

- [CURP lookup](https://www.gob.mx/curp/), by RENAPO.
- [Lista Nominal lookup](https://listanominal.ine.mx/scpln/), by INE.
- [Contribution weeks certificate](https://serviciosdigitales.imss.gob.mx/semanascotizadas-web/usuarios/IngresoAsegurado), by IMSS.

## Glossary

- **CURP**: Clave Única de Registro de Población. An 18-character key that identifies every person registered in Mexico.
- **RENAPO**: Registro Nacional de Población. The registry that issues the CURP.
- **INE**: Instituto Nacional Electoral. It issues the voter ID card, Mexico's de facto national ID.
- **Lista Nominal**: the INE roll of citizens with a valid voter ID.
- **CIC**: Código de Identificación de la Credencial. Nine digits on the back of the voter ID.
- **IMSS**: Instituto Mexicano del Seguro Social. Social security for private-sector workers.
- **ISSSTE**: Instituto de Seguridad y Servicios Sociales de los Trabajadores del Estado. Social security for government workers.
- **NSS**: Número de Seguridad Social. The 11-digit social security number assigned by IMSS.
- **Semanas cotizadas**: contribution weeks. The weeks a worker has been registered with IMSS by an employer.
- **RFC**: Registro Federal de Contribuyentes. The tax ID issued by SAT.

## Corrections and additions

Open an issue or a pull request with a link to the provider's public page that supports the change. A row needs a public product page or public documentation for the service. Changes without a source are not merged.

Names and trademarks belong to their owners and are used only to identify each provider.

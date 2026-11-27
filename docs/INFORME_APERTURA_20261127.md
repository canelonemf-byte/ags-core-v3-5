# Informe de apertura (27-11-2026) — ags-core-v3-5

Autor: Lázaro López Paz, El Prat de Llobregat, Barcelona, España, con asistencia de inteligencia artificial. ORCID: 0000-0001-8601-1963. Sin afiliaciones institucionales.

Este informe describe correcciones locales hechas en la rama `apertura-20261127`. No ha habido push ni cambio de visibilidad. No se ha reescrito el historial.

## 1. Posible clave HYBRIX_API_KEY

En `knowledge/hybrix/paquete/informe_auditoria_hybrix.md` había una asignación `HYBRIX_API_KEY=…`. El valor se ha sustituido por el marcador `REDACTADO` en el árbol actual.

**Lázaro debe comprobar si esa clave era real y, si lo era, rotarla.** Borrar o sustituir el valor en un commit nuevo no la saca del historial de git: sigue existiendo en commits anteriores. Este informe no reproduce el valor.

## 2. Textos restrictivos retirados de `knowledge/`

El 27 de noviembre de 2026 Lázaro decidió mantener las restricciones de los ocho repositorios del grupo C. Este monorepo está bajo MIT; no debe republicar aquí esos textos.

Se ha retirado la copia completa (código y documentos) de estas carpetas, dejando solo un README que apunta al repositorio canónico, cuya LICENSE no se ha tocado:

- `knowledge/glyd-qsense` (CC BY-NC-ND 4.0)
- `knowledge/omni-diagnostico-medico` (CC BY-NC-SA 4.0)
- `knowledge/helioatlas-helio3` (derechos reservados y patente en trámite)
- `knowledge/quantumsynovia-metalub` (derechos reservados y confidencial)
- `knowledge/mei-rit-propulsion` (documentos con patente en trámite)
- `knowledge/metanano-microbiota-quantum` (borrador de patente)
- `knowledge/peptidos-terapeuticos-ia` (protocolos presentados como patente)

No se ha retirado `knowledge/cero-a-amoniaco`: sus documentos declaran CC0, no una restricción de uso. Sí se han enmascarado los correos de los borradores de contacto y de la lista de interesados, para no republicar contactos de terceros.

El catálogo `projects.json` sigue mencionando esos proyectos por su URL de GitHub; no es una copia de sus textos.

## 3. Buzones y correos

Se han sustituido por `<correo-redactado>` los correos con apariencia de dirección real en los ficheros de texto que siguen en `knowledge/` (incluido un buzón personal en la copia de SWCNT y correos en contactos de CERO-A y en datos de fusión). No se listan las direcciones en este informe.

No se ha modificado `knowledge/omniscience/innovacion/INN-01/code/inn01_md.py`: la coincidencia `fr@at.cell` es el operador `@` de NumPy, no un correo.

## 4. Pruebas

`tests/test_v36.py` usaba `helioatlas-helio3` como ejemplo de LICENSE MIT en `knowledge/`. Esa copia ya no está (y la LICENSE real del repo propio no es MIT). El test se ha ajustado para no exigir esa copia local.

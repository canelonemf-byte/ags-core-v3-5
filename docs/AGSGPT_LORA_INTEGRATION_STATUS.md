# AGsGPT + LoRA: estado de integración y criterios de aceptación

Fecha de revisión: 2026-12-03

## Objetivo

Consolidar AGs-Core como orquestador de AGsGPT, adaptadores LoRA, servicios multi-IA y proyectos especializados, manteniendo cada repositorio original como fuente canónica. Esta ficha no declara integraciones de ejecución que no hayan superado pruebas.

## Repositorios canónicos

El registro técnico es `config/ecosystem_repositories.json`. En el momento de esta revisión identifica:

- `canelonemf-byte/ags-core-v3-5`: API y orquestador principal.
- `canelonemf-byte/agsgpt-lora`: modelo local y experimentos/adaptadores LoRA.
- `canelonemf-byte/agsgpt`: servicio y conectividad multi-proveedor.
- `canelonemf-byte/red-neuronal-gpt-pytorch`: implementación GPT experimental.
- `canelonemf-byte/omniscience-lora`: datos y experimentos de entrenamiento científico.

Los cuatro repositorios externos quedan registrados como referencias canónicas. No se copian sus árboles ni se afirma que exista una conexión de ejecución hasta que haya contrato, configuración segura y prueba de extremo a extremo.

## Hallazgo de CI reproducible

En el PR #5, la compilación de 100 archivos Python terminó correctamente. La ejecución de pruebas falló por una aserción obsoleta en `tests/test_api.py`: esperaba la versión `3.6.0` mientras la API ya declaraba `3.6.1`. El test se ha corregido para comparar con `VERSION` y comprobar el estado de LiteLLM con una expresión no ambigua.

Resultado de la corrección: pendiente de una nueva ejecución de GitHub Actions. No se declara CI verde hasta comprobar el nuevo resultado.

## Criterios obligatorios antes de integrar en main

1. GitHub Actions verde en el PR.
2. Versión API, README y manifiestos sincronizados.
3. Recuentos de agentes calculados desde el registro real de ejecución; los recuentos documentales no se presentan como agentes operativos.
4. Prueba de carga, generación y cierre del modelo local AGsGPT.
5. Prueba de carga e inferencia con al menos un adaptador LoRA real, con huella/hash del artefacto.
6. Contratos de proveedores comprobados con mocks; pruebas reales solo con claves configuradas, presupuesto y consentimiento.
7. Registro de proyectos sin IDs duplicados y con repositorio canónico resoluble.
8. Inventario de dependencias, licencias y avisos de atribución completo.
9. Escaneo de secretos limpio; cualquier clave expuesta históricamente debe rotarse, ya que borrar el valor del árbol actual no lo elimina del historial Git.
10. Despliegue de prueba con healthcheck, apagado ordenado y recuperación tras reinicio.

## Seguridad y operación

- No guardar claves, tokens, datos privados ni credenciales en el repositorio.
- No ejecutar reintentos ilimitados para llamadas facturables.
- Aplicar límites de gasto, timeout, circuit breaker, redacción de datos y trazabilidad.
- Mantener interlocks locales de seguridad independientes de la red LoRa.
- Las simulaciones de LoRa no equivalen a validación RF ni certificación regulatoria.
- Los procesos programados solo se consideran activos cuando el host, scheduler y logs demuestran su ejecución.

## Propiedad intelectual

El repositorio principal declara MIT. Esa licencia no concede automáticamente derechos sobre modelos, datasets, pesos, documentación o dependencias de otros repositorios. Antes de redistribuir artefactos hay que revisar cada licencia, NOTICE, origen y condiciones del modelo/dataset. Esta comprobación técnica no es dictamen legal ni garantiza ausencia absoluta de similitudes.

## Estado

- Registro de repositorios canónicos: añadido en esta rama.
- Aserción de versión en test de health: corregida en esta rama.
- CI posterior a la corrección: pendiente.
- Integración de runtime AGsGPT/LoRA: pendiente de pruebas end-to-end.
- Entrenamiento de adaptadores especializados: no acreditado.
- Despliegue persistente: no acreditado desde GitHub.
- Auditoría completa de propiedad intelectual: pendiente.

No fusionar este PR ni etiquetar una versión estable hasta superar todos los criterios aplicables.

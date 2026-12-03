# AGsGPT + LoRA: estado de integración y criterios de aceptación

Fecha de revisión: 2026-12-03

## Objetivo

Consolidar AGs-Core como orquestador de AGsGPT, adaptadores LoRA, servicios multi-IA y proyectos especializados, manteniendo cada repositorio original como fuente canónica. Esta ficha distingue referencias registradas, código presente y conexiones de ejecución verificadas.

## Repositorios canónicos

El registro técnico es `config/ecosystem_repositories.json`:

- `canelonemf-byte/ags-core-v3-5`: API y orquestador principal.
- `canelonemf-byte/agsgpt-lora`: modelo local y experimentos/adaptadores LoRA.
- `canelonemf-byte/agsgpt`: servicio y conectividad multi-proveedor.
- `canelonemf-byte/red-neuronal-gpt-pytorch`: implementación GPT experimental.
- `canelonemf-byte/omniscience-lora`: datos y experimentos de entrenamiento científico.

Los cuatro repositorios externos están registrados como referencias canónicas. No se copian sus árboles ni se declara conexión de ejecución hasta que exista contrato, configuración segura y prueba de extremo a extremo.

## Cambio v3.6.1 integrado

El PR #5 se fusionó en `main` después de que GitHub Actions completara correctamente la compilación y las pruebas.

- Compilación: 100 archivos Python, correcta.
- Tests: correctos en la ejecución del PR.
- Se corrigió `tests/test_api.py::test_health_reports_litellm_state`: compara con `main.VERSION` y valida el estado de LiteLLM sin precedencia ambigua.
- Se declaró `requests` como dependencia necesaria.
- Se sincronizaron versión y manifiestos de proyectos.
- Se añadió `config/ecosystem_repositories.json`.
- Se añadió este documento de aceptación y estado.

PR: https://github.com/canelonemf-byte/ags-core-v3-5/pull/5

La CI verde del PR valida el conjunto automatizado de ese workflow; no demuestra por sí sola el funcionamiento de un despliegue, proveedores reales ni adaptadores LoRA entrenados.

## Criterios de aceptación pendientes

1. Confirmar CI posterior al merge en `main`.
2. Calcular recuentos de agentes desde el runtime y no solo desde manifiestos.
3. Ejecutar carga, generación y cierre del modelo local AGsGPT.
4. Ejecutar carga e inferencia con al menos un adaptador LoRA real, registrando hash del artefacto.
5. Comprobar contratos de proveedores con mocks; pruebas reales solo con claves configuradas, presupuesto y consentimiento.
6. Verificar que todos los IDs de proyectos son únicos y que los repositorios canónicos resuelven.
7. Completar inventario de dependencias, licencias y avisos de atribución.
8. Confirmar escaneo de secretos limpio y rotación de cualquier clave expuesta históricamente.
9. Ejecutar despliegue de prueba con healthcheck, apagado ordenado y recuperación tras reinicio.

## Seguridad y operación

- No guardar claves, tokens, datos privados ni credenciales en el repositorio.
- No ejecutar reintentos ilimitados para llamadas facturables.
- Aplicar límites de gasto, timeout, circuit breaker, redacción de datos y trazabilidad.
- Mantener interlocks locales de seguridad independientes de la red LoRa.
- Las simulaciones de LoRa no equivalen a validación RF ni certificación regulatoria.
- Los procesos programados solo se consideran activos cuando el host, scheduler y logs demuestran su ejecución.

## Propiedad intelectual

El repositorio principal declara MIT. Esa licencia no concede automáticamente derechos sobre modelos, datasets, pesos, documentación o dependencias de otros repositorios. Antes de redistribuir artefactos hay que revisar cada licencia, NOTICE, origen y condiciones del modelo/dataset. Esta comprobación técnica no es dictamen legal ni garantiza ausencia absoluta de similitudes.

## Estado actual

- Registro de repositorios canónicos: integrado en `main`.
- Corrección de test de health y dependencia: integrada en `main`.
- CI del PR #5: PASS.
- CI posterior al merge en `main`: pendiente de confirmación.
- Integración de runtime AGsGPT/LoRA: pendiente de pruebas end-to-end.
- Entrenamiento de adaptadores especializados: no acreditado.
- Despliegue persistente: no acreditado desde GitHub.
- Auditoría completa de propiedad intelectual: pendiente.

No etiquetar una versión estable ni declarar terminada la integración total hasta superar los criterios aplicables.

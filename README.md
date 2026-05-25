# AI Onboarding Optimizer

> Pipeline que detecta fricción en onboardings EdTech y genera PRDs accionables automáticamente

Sistema que analiza sesiones de onboarding, identifica el paso con mayor tasa de abandono, genera hipótesis priorizadas con el framework RICE y propone nuevo copy de UX — entregando un PRD completo en Notion sin intervención manual.

**Demo:** próximamente  

---

## El problema que resuelve

Los equipos de producto saben que el onboarding es el momento más crítico del ciclo de vida del usuario. Pero el ciclo completo — analizar datos, generar hipótesis, priorizarlas con RICE, redactar el PRD — toma entre 2 y 4 horas. Y en la práctica, ese trabajo se posterga.

Este pipeline lo hace en 35 segundos.

---

## Arquitectura

```
Datos de sesiones (Google Sheets)
    ↓
HTTP Request → parseo del CSV
    ↓
Nodo de cálculo: tasa de abandono y tiempo promedio por paso
    ↓
Consolidación de todos los pasos en un solo objeto
    ↓
GPT-4o-mini: análisis RICE + copy UX + métricas de éxito
    ↓
PRD creado automáticamente en Notion
```

---

## Decisiones de diseño clave

**¿Por qué consolidar los datos antes de OpenAI?**
Sin consolidación, n8n procesa cada paso del onboarding por separado y OpenAI genera un PRD por cada fila — cinco documentos fragmentados en lugar de uno coherente. Un PRD que analiza un solo paso en aislamiento no es accionable: necesitás comparar todos los pasos entre sí para identificar dónde está la fricción real.

**¿Por qué HTTP Request en lugar de la integración nativa de Google Sheets?**
La integración nativa requiere OAuth2 con Google Cloud Console — varios pasos de configuración que no agregan valor al sistema. Publicar la hoja como CSV público y leerla con un HTTP Request resuelve el problema sin dependencias adicionales. Trade-off consciente: simplicidad a cambio de privacidad de los datos.

**¿Por qué una sola acción recomendada en el PRD?**
Un brief que termina con cinco acciones igualmente urgentes no es accionable. Forzar al modelo a priorizar una sola acción lo obliga a razonar con criterio — igual que haría un PM. El CEO llega con una cosa clara para hacer.

**¿Por qué taxonomía fija de categorías en el prompt?**
Sin categorías predefinidas, cada análisis clasifica distinto y no podés comparar entre semanas. La taxonomía fija garantiza consistencia longitudinal.

---

## Stack

| Capa | Herramienta |
|---|---|
| Orquestación | n8n |
| Fuente de datos | Google Sheets (CSV público) |
| LLM | OpenAI GPT-4o-mini |
| Output | Notion API |

---

## Formato del dataset de sesiones

```
user_id | paso | nombre_paso | completado | tiempo_segundos | abandono
```

---

## Variables de entorno necesarias

```env
OPENAI_API_KEY=
NOTION_TOKEN=
NOTION_PAGE_ID=
SHEETS_CSV_URL=
```

---

## Resultados del demo

- Dataset: 16 sesiones simuladas, 5 pasos de onboarding EdTech
- Paso con mayor fricción detectado: Verificar email (40% abandono, 277s promedio)
- Output: PRD con análisis RICE, copy de UX mejorado y métricas de éxito
- Tiempo de ejecución: ~35 segundos vs 2-3 horas de análisis manual

---

## Lo que aprendí construyendo esto

El dataset importa tanto como el pipeline. La parte que más tiempo llevó fue diseñar las sesiones simuladas con patrones representativos. Un dataset mal diseñado produce insights irrelevantes, sin importar cuán bueno sea el prompt.


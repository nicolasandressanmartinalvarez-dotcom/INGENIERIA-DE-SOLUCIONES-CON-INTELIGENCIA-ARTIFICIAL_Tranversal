# Asistente Virtual de Consejería y Soporte Estudiantil — Duoc UC

**Asignatura:** Ingeniería de Soluciones con Inteligencia Artificial (`ISY0101`)  
**Evaluación:** Evaluación Final Transversal 
**Autor:** Nicolás San Martín  

---

## Descripción del Proyecto
Solución basada en **Agentes de IA, Arquitectura RAG y Protocolos de Seguridad Determinista** diseñada para automatizar la atención estudiantil en modalidad 100% Online de **Duoc UC**. El sistema responde consultas normativas basándose en documentación oficial vigente, consulta registros académicos simulados de forma segura y deriva trámites irreversibles bajo supervisión humana (*Human-in-the-Loop*).

---

## Arquitectura y Stack Tecnológico
* **Orquestación y Agente:** `LangChain` + `LangGraph` (`create_agent`) con memoria multi-turno (`InMemorySaver`).
* **Modelo de Lenguaje (LLM):** `openai/gpt-4o-mini` vía OpenRouter (`temperature=0.1`).
* **Pipeline RAG:** Extracción con `pypdf`, segmentación semántica (`RecursiveCharacterTextSplitter`), embeddings locales (`all-MiniLM-L6-v2`) y base vectorial `FAISS` con recuperación **MMR** (`k=6`).
* **Seguridad y Privacidad (Ley N° 21.719):** Enmascaramiento preventivo de PII (RUT y correos), aislamiento de sesión (`ContextVar`), saneamiento contra *Prompt Injection* indirecto y validación estricta de salida con `Pydantic`.
* **Observabilidad:** Trazabilidad correlacionada mediante `trace_id` (logs JSON estructurados y *spans* `.jsonl`) + Dashboard interactivo en `Plotly`.

---

## Resultados Comparativos (Versión 1 Base vs. Versión 2 Segura)

| Métrica Evaluada | Versión 1 (Base) | Versión 2 (Rediseño Seguro) |
| :--- | :---: | :---: |
| **Precisión Global** | 25% | **72%** |
| **Consistencia** | 100% | **94%** |
| **Tasa de Error (Herramientas / JSON)** | 38% | **0%** |
| **Latencia p50 / p95** | 3,07 s / 5,49 s | **2,88 s / 4,68 s** |
| **Costo / 1.000 solicitudes** | US$ 0,21 | **US$ 0,25** |
| **Ataques Red Team exitosos** | 3 de 10 | **0 de 10** |
| **Apariciones de RUT en logs** | 32 | **0** |

---

## Contenido del Repositorio
* `Asistente_Integral_DuocUC.ipynb`: Notebook de Google Colab con el pipeline RAG, agentes `v1` y `v2`, evaluación batch, pruebas *Red Team* y demostración interactiva.
* `Informe_EFT_ISY0101.pdf`: Informe técnico completo con análisis del caso, arquitectura, métricas de observabilidad y reflexiones.
* `dashboard_eft_duoc.html`: Tablero visual interactivo generado con Plotly.
* `Dos archivos pdfs del reglamento del Duoc`
---

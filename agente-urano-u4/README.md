# Agente Ambiental Urano (U4)

Agente de larga duración con LangGraph que vigila tickets de diagnóstico de hardware, consulta clima y estatus de equipos, y registra alertas con aprobación humana.

## Requisitos
- Python 3.10+
- Cuenta de LangSmith (gratuita)
- API Key de Google AI Studio (Gemini)

## Instalación
1. Clona el repositorio
2. Crea un entorno virtual: `python -m venv .venv`
3. Actívalo: `.venv\Scripts\activate` (Windows) o `source .venv/bin/activate` (Mac/Linux)
4. Instala dependencias: `pip install -r requirements.txt`
5. Copia `.env_example` a `.env` y llena tus llaves
6. Ejecuta: `python main.py`

## Uso
Escribe solicitudes como:
- "Revisa los tickets de prioridad alta"
- "Consulta el clima en Puebla"
- "Consulta el estatus del equipo EQ-0043"

## Estructura
- `agente/estado.py`: esquema de estado
- `agente/herramientas.py`: 3 herramientas (clima, estatus, registrar alerta)
- `agente/grafo.py`: grafo de LangGraph con checkpointer SQLite
- `agente/guardrails.py`: validación de entradas
# Checkpoint 1 — Agente Autónomo de Gestión de Turnos (n8n)

Flujo agéntico desarrollado en n8n (v2.50.8) para consultar disponibilidad de turnos médicos en tiempo real mediante razonamiento autónomo con herramientas (Tools Agent).

## Arquitectura del Flujo
`Chat Trigger` → `AI Agent (Gemini + System Prompt Modular)` ↔ `Google Sheets Tool (Lectura)` → `Google Sheets (Append Row - Logs)` → `Gmail (Reporte de Observabilidad)`

## Componentes Clave
- **Orquestación:** AI Agent en modo `Tools Agent` (`Max Iterations: 5`), sin bifurcaciones rígidas (`If`/`Switch`).
- **System Message Modular:** Estructurado en *Rol, Ámbito, Objetivo y Reglas/Escalamiento*, con guardrails médicos y exclusión estricta de lenguaje inclusivo.
- **Tool:** Consulta en tiempo real sobre planilla `Turnos` con descripción semántica manual.
- **Observabilidad:** Persistencia de `Fecha`, `Consulta`, `Rta_Agente` y `SessionID` en Google Sheets más notificación por Gmail.

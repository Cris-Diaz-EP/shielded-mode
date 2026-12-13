# Shielded Mode - Prompts de Sistema y Skills de Alta Fidelidad

[English](README.md) | **Español** | [中文](README.zh.md)

Especificación técnica y colección documental para diseñar *System Prompts* y *Skills* auditables para asistentes de IA, aplicando anclaje estricto a fuentes (*Grounding*), cero supuestos externos, preservación literal de marcadores ([...]) y validación obligatoria *Human-in-the-Loop* (**HITL**).

## Especificaciones Principales
- Plantilla de System Prompt / Skill: prompts/technical/shielded-mode.md
- Arquitectura y Flujo: ARCHITECTURE.md - Principios de diseño, flujo *fail-closed*, matriz de decisión y estructura del repositorio.
- Guía de Uso: USAGE_GUIDE.md - Instrucciones paso a paso para sesiones de chat y definiciones de *Skills*.
- Política de Seguridad: SECURITY.md - Modelo de amenazas, controles defensivos y reporte de vulnerabilidades.

## Documentación (en orden)
1. Guía Explicativa: docs/EXPLANATORY_GUIDE.md
2. Problemas y Mejoras: docs/ERRORS_AND_IMPROVEMENTS.md
3. Pruebas y Mediciones: docs/TESTS_AND_MEASUREMENTS.md

## Inicio Rápido
1. Clona el repositorio: git clone https://github.com/Cris-Diaz-EP/shielded-mode.git
2. Copia el bloque de instrucciones desde prompts/technical/shielded-mode.md.
3. Completa [INSERT TEXT OR DATA HERE] exclusivamente con contexto verificado, manteniendo intactos los demás marcadores [...] salvo instrucción explícita.
4. Revisa el resultado, el estado de fuente y el registro de validación bajo aprobación **HITL** (PENDING HUMAN VALIDATION -> APPROVED / REJECTED) antes de ejecutar cualquier acción.

## Alcance, Idiomas y Límites de Gobernanza
- Conjunto trilingúe oficial: README.md (EN), README.es.md (ES) y README.zh.md (ZH); la especificación técnica normativa y docs/ se mantienen en inglés como fuente canónica.
- Provee gobernanza determinista a nivel de prompt y plantillas auditables; no incluye un entorno de ejecución ni binarios de prueba automatizados.
- No reemplaza controles técnicos de acceso ni la revisión **HITL** obligatoria antes de modificar archivos, ejecutar comandos o publicar cambios.

## Autor y Contacto
Cris Díaz (@Cris-Diaz-EP)
- Contacto directo: azimut.protocol@proton.me

Copyright (c) 2026 Cris Díaz. Todos los derechos reservados (All rights reserved). Ver LICENSE.
# Shielded Mode - System Prompts y Skills de Alta Fidelidad

[English](README.md) | **Espanol** | [中文](README.zh.md)

Especificacion tecnica y coleccion documental para disenar System Prompts y Skills auditables para asistentes de IA, aplicando anclaje estricto a las fuentes (grounding), cero supuestos externos, preservacion literal de marcadores ([...]) y validacion obligatoria con supervision humana (HITL).

## Especificaciones Principales
- Plantilla de System Prompt / Skill: prompts/technical/shielded-mode.md
- Arquitectura y Flujo: ARCHITECTURE.md - Principios de diseno, flujo de ejecucion fail-closed y estructura del repositorio.
- Guia de Uso: USAGE_GUIDE.md - Instrucciones paso a paso para sesiones de chat y definiciones de Skills.
- Politica de Seguridad: SECURITY.md - Modelo de amenazas, controles defensivos y reporte responsable de vulnerabilidades.

## Documentacion (en orden)
1. Guia Explicativa: docs/EXPLANATORY_GUIDE.md
2. Errores y Mejoras: docs/ERRORS_AND_IMPROVEMENTS.md
3. Pruebas y Mediciones: docs/TESTS_AND_MEASUREMENTS.md

## Inicio Rapido
1. Clona el repositorio: git clone https://github.com/Cris-Diaz-EP/shielded-mode.git
2. Copia el bloque de instrucciones desde prompts/technical/shielded-mode.md.
3. Completa [INSERT TEXT OR DATA HERE] con contexto verificado manteniendo intactos los demas marcadores [...] salvo indicacion explicita.
4. Revisa la salida, el estado de las fuentes y el registro de validacion bajo aprobacion HITL antes de actuar sobre cualquier resultado.

## Alcance y Limites de Gobernanza
- Provee plantillas deterministas de prompts y reglas de gobernanza; no incluye un entorno de ejecucion ni binarios de pruebas automatizadas.
- No reemplaza controles tecnicos de acceso ni la revision obligatoria HITL antes de modificar archivos, ejecutar comandos o publicar resultados.

## Autor y Contacto
Cris Diaz (@Cris-Diaz-EP)
- Contacto directo: azimut.protocol@proton.me

Copyright (c) 2026 Cris Diaz. Todos los derechos reservados. Ver LICENSE.
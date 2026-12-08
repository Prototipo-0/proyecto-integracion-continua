## [Unreleased]

### Integración continua
- Se documenta la validación automática del pipeline de Jenkins mediante consultas periódicas al repositorio GitHub.
- Se verifica la ejecución de pruebas unitarias, integración Flask-PostgreSQL y publicación de imágenes Docker en GitHub Container Registry (GHCR).

# CHANGELOG

Registro histórico de cambios del proyecto IT Service Desk y de la implementación de su plataforma de integración continua.

Este documento registra las funcionalidades incorporadas, modificaciones y correcciones realizadas durante el desarrollo del proyecto, tomando como referencia el historial de commits de Git.

## [1.0.0] - 2026-12-07

Versión final correspondiente a la integración de Jenkins, GitHub Actions y CircleCI.

### Added
- Implementación de la aplicación IT Service Desk con Flask y PostgreSQL.
- Configuración de contenedores mediante Docker y Docker Compose.
- Configuración de red Docker personalizada.
- Incorporación de plantilla de variables de entorno.
- Implementación de pipeline de integración continua con Jenkins.
- Incorporación de pruebas automatizadas con pytest.
- Configuración de disparador automático de Jenkins mediante pollSCM.
- Implementación de pruebas de integración real entre Flask y PostgreSQL en Jenkins.
- Publicación automática de imágenes Docker en GitHub Container Registry desde Jenkins.
- Implementación de pipeline de integración continua con GitHub Actions.
- Incorporación de pruebas unitarias e integración Flask-PostgreSQL en GitHub Actions.
- Publicación automática de imágenes Docker en GHCR desde GitHub Actions.
- Implementación de pipeline de integración continua con CircleCI.
- Incorporación de pruebas unitarias e integración Flask-PostgreSQL en CircleCI.
- Construcción de imágenes Docker desde CircleCI.
- Publicación automática de imágenes Docker en GHCR desde CircleCI.
- Configuración de credenciales para la autenticación en GitHub Container Registry.

### Changed
- Actualización de las acciones de GitHub Actions para utilizar versiones compatibles con Node.js 24.
- Integración de los cambios de desarrollo en la rama principal mediante Pull Request.
- Configuración de la publicación de imágenes desde CircleCI exclusivamente para la rama main.

### Fixed
- Corrección de la instalación de Docker CLI en el contenedor de Jenkins.
- Corrección del envío de solicitudes JSON durante las pruebas de integración de Jenkins.
- Corrección del inicio de Flask en segundo plano en CircleCI.
- Corrección de la estructura del archivo de configuración YAML de CircleCI.
- Resolución de conflictos de documentación durante la integración de ramas.
- Corrección de permisos de publicación de paquetes en GitHub Container Registry.

## [1.0-entrega-1] - 2026-11-08

Versión inicial del proyecto, correspondiente a la primera entrega.

### Added
- Inicialización del proyecto Flask.
- Integración inicial con PostgreSQL.
- Configuración inicial de Docker.
- Incorporación de Docker Compose.
- Configuración inicial de GitHub Actions para la construcción de imágenes Docker.

### Changed
- Actualización del README con instrucciones de instalación y ejecución.
- Configuración de red Docker personalizada y plantilla de variables de entorno.

---

## Referencias de versionado

- v1.0-entrega-1: versión inicial identificada en Git.
- v1.0.0: versión consolidada de la plataforma de integración continua.

El historial detallado de modificaciones puede consultarse en los commits del repositorio GitHub.

## Validación de integración continua

- Se realiza una prueba de actualización documental
  para validar la ejecución de Jenkins, GitHub Actions
  y CircleCI después de integrar cambios en main.

# Curso de Argo CD - Aplicación web

[🇬🇧 English](README.md) | [🇪🇸 Español](README.es.md)

Ejemplo de una aplicación web sencilla diseñada para demostrar la entrega de aplicaciones utilizando Kubernetes y los principios de GitOps.

## Estructura del proyecto

```text
.
├── .github/
│   └── workflows/       # Flujos de trabajo de GitHub Actions
├── WebApplication1/     # Código fuente de la aplicación web
├── helm/
│   └── webapp/          # Chart de Helm
└── .gitignore
```

## Tecnologías

- **GitHub Actions** – Automatización del pipeline de CI (Integración Continua).
- **Kubernetes** – Orquestación de contenedores.
- **Helm** – Gestión y empaquetado de aplicaciones para Kubernetes.
- **Argo CD** – Entrega continua basada en GitOps.

## Descripción general

El proyecto proporciona una aplicación web de ejemplo y los recursos necesarios para integrarla en un flujo de trabajo de despliegue automatizado.

Los principales objetivos son:

- Automatizar el pipeline de CI de la aplicación.
- Empaquetar la aplicación para Kubernetes utilizando Helm.
- Gestionar el despliegue de la aplicación mediante Argo CD.
- Demostrar las prácticas de despliegue basadas en GitOps.

## Primeros pasos

Clona el repositorio:

```bash
git clone https://github.com/zabapuen/argocd-course-webapp.git
cd argocd-course-webapp
```

Explora el código fuente de la aplicación, los flujos de trabajo de GitHub Actions y el chart de Helm para comprender el funcionamiento del flujo de trabajo de CI/CD (Integración Continua y Entrega Continua).

## Licencia

Este proyecto está destinado a fines educativos y demostrativos.
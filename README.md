<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagenes/icono-oscuro.svg">
  <img src="imagenes/icono.svg" width="110" alt="Icono de Mirakai">
</picture>
<br><br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="imagenes/logo-texto-oscuro.svg">
  <img src="imagenes/logo-texto.svg" width="300" alt="Mirakai">
</picture>

**未来を開く · Abre tu futuro**

Asistente personal todo en uno. PWA pensada primero para móvil.

![Estado](https://img.shields.io/badge/estado-en%20desarrollo-D9442B)
![Código](https://img.shields.io/badge/código-privado-191614)
![Desde](https://img.shields.io/badge/desde-noviembre%202026-A8833A)
<br>
![React](https://img.shields.io/badge/React-TypeScript-3178C6?logo=typescript&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Python-009688?logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)

<!-- 📸 Una o dos capturas de pantalla, sin flujos completos -->
<!-- <img src="imagenes/captura.png" width="300" alt="Pantalla de Mirakai"> -->

</div>

> El código de este proyecto es privado. Este repositorio presenta su arquitectura y la forma de trabajar.

---

## 💡 Por qué existe

Mi día a día estaba repartido entre demasiadas apps: una para las finanzas, otra para el calendario, otra para las notas y ninguna para organizar viajes y eventos. Mirakai nace para **centralizar en una única aplicación la gestión y organización de mi vida diaria**: finanzas, eventos, viajes y notas, conectados entre sí en lugar de aislados.

## ✨ Qué es

Una app que reúne en un solo sitio:

- 💰 Finanzas personales
- 📅 Agenda y eventos
- ✈️ Planes y viajes
- 📝 Notas
- 🤖 Asistente con IA *(próximamente)*

Instalable en el móvil, con temas claro y oscuro y funcionamiento sin conexión.

## 👤 Mi papel

Proyecto individual, de principio a fin: **análisis de requisitos, diseño de la interfaz y de la identidad visual, arquitectura, desarrollo de frontend y backend, base de datos, pruebas y despliegue.**

## 🏗️ Arquitectura

```mermaid
flowchart LR
  web["PWA · React<br/>Vercel"]
  api["API · FastAPI<br/>Vercel"]
  subgraph sb["Supabase · UE"]
    auth["Auth"]
    storage["Storage"]
    db[("PostgreSQL<br/>RLS · pg_cron")]
  end
  web -- "inicio de sesión" --> auth
  web -- "archivos" --> storage
  web -- "HTTPS + JWT" --> api
  api -- "verifica JWT (JWKS)" --> auth
  api -- "SQL como el usuario" --> db
  db -- "tareas programadas" --> api
  api -. "avisos push" .-> web
```

| Capa | Tecnología |
| --- | --- |
| **Web** | React · Vite · TypeScript · Tailwind · shadcn/ui · TanStack Query · PWA |
| **API** | FastAPI · Python · psycopg 3 · SQL sin ORM |
| **Datos** | Supabase: PostgreSQL con Row Level Security, Auth y Storage |
| **Infraestructura** | Vercel · Supabase en la UE · Docker · GitHub Actions |

**Principios**

- **La API concentra la lógica de negocio.** La web solo habla con Supabase para autenticarse y subir archivos.
- **Aislamiento de datos en dos niveles.** Cada petición se ejecuta como el usuario dentro de una transacción, así que las políticas RLS de PostgreSQL se aplican además de los filtros del código.
- **Un solo contrato entre web y API.** Los tipos de TypeScript se generan desde el OpenAPI de la API.
- **Sin conexión primero.** Caché persistente y cola de sincronización.
- **Decisiones documentadas** como ADR (*Architecture Decision Records*).

## 🧩 Retos técnicos resueltos

- **Funcionamiento sin conexión:** los cambios hechos sin red se guardan en una cola, se sincronizan al reconectar y, si alguno falla, se avisa para revisarlo.
- **Dinero sin errores de redondeo:** importes en la unidad mínima de cada moneda y conversión con tipos de cambio diarios.
- **Operaciones atómicas:** lo que toca varias tablas ocurre completo o no ocurre, con una transacción por petición.
- **Tareas programadas fiables:** trabajos periódicos y avisos push que pueden repetirse sin duplicar datos.

## ✅ Calidad

- **250+ archivos de tests**: Vitest y Testing Library en la web, pytest en la API, con pruebas de aislamiento entre usuarios.
- **Cobertura mínima del 80 %** en la API, comprobada en CI.
- **CI en cada push:** linters, tipado estático, tests contra una base de datos real, build y auditoría de dependencias.
- **Esquema versionado** con migraciones SQL.
- **Detalles profesionales:** datos alojados en la UE, contraste de accesibilidad AA, textos preparados para traducción y dependencias vigiladas con Dependabot.

## 🤖 Desarrollo asistido por IA

Trabajo con **Claude Code** configurado específicamente para el proyecto: agentes especializados en frontend, backend, base de datos y revisión de código, *skills* y reglas propias, comandos a medida y *hooks* que formatean el código y protegen las migraciones. La IA acelera el trabajo; las decisiones de diseño y arquitectura, y la revisión de todo lo que entra, son mías.

---

<div align="center">
Hecho por <a href="https://github.com/juanantms">Juan Antonio Martínez</a> · Granada
</div>

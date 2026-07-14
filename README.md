# StrAtisbo

**Gestión de estratigrafía arqueológica y Matriz de Harris**

Aplicación de escritorio (Windows / macOS / Linux) y Android para registrar lo que se excava en un yacimiento arqueológico y dibujar automáticamente su secuencia temporal: la **Matriz de Harris**. Tú apuntas qué has encontrado y qué está encima de qué; StrAtisbo dibuja el diagrama, detecta contradicciones y genera los informes.

Es la sucesora moderna de **Stratify 1.5** (cuyas funciones cubre por completo) y de **ATISBO v2** (cuyos proyectos puede importar). No necesita internet ni servidor: cada proyecto es un único archivo en la carpeta que tú elijas, ya sea local o compartida en red.

> Este repositorio contiene las **versiones publicadas** (instaladores) y el **manual de usuario**. El código fuente se desarrolla en un repositorio privado.

---

## Descargas

Descarga la última versión desde **[Releases](https://github.com/frxxn18/StrAtisbo_Releases/releases/latest)**. Elige el archivo de tu sistema:

| Sistema | Archivo | Instalación |
|---|---|---|
| Windows 10/11 | `StrAtisbo_x.y.z_x64-setup.exe` | Doble clic y seguir el asistente |
| Linux | `StrAtisbo_x.y.z_amd64.AppImage` | Sin instalación: dar permiso de ejecución y abrir |
| macOS (Apple Silicon) | `StrAtisbo_x.y.z_aarch64.dmg` | Abrir y arrastrar a Aplicaciones |
| Android | `.apk` | Abrir el archivo en el móvil o tablet |

El resto de archivos de cada release (`.sig`, `latest.json`, `app.tar.gz`) son piezas internas del sistema de actualizaciones automáticas — puedes ignorarlos.

📖 En cada release encontrarás también el **manual de usuario completo** (`StrAtisbo_Manual.pdf`), pensado tanto para quien nunca ha usado un programa de estratigrafía como para quien viene de Stratify.

## Características principales

- **Registro de unidades estratigráficas** — contextos, grupos interpretativos y áreas de trabajo, con vocabulario controlado y fichas completas.
- **Relaciones estratigráficas** — posterior a, igual a, contemporáneo a, parte de… con creación automática de las relaciones inversas.
- **Diagrama de Harris automático** — la matriz se dibuja sola: unidades iguales fundidas en una caja, contemporáneas en la misma fila, grupos como marcos plegables.
- **Vista Custom** — editor de matriz personalizable: coloca las cajas a tu manera y ajusta colores y estilos de borde.
- **Comprobaciones de consistencia** — detecta ciclos y contradicciones en las relaciones (por ejemplo, A posterior a B y B posterior a A).
- **Cronología** — estimación del año central de cada unidad y trabajo por fases.
- **Informes HTML** y exportación del diagrama a **SVG, PNG y DXF** (CAD).
- **Importación y exportación de datos**, incluida la importación de proyectos de Stratify y de ATISBO v2.
- **Copias de seguridad** integradas.
- **Interfaz en español**, tema claro/oscuro y **actualizaciones automáticas**.
- **Proyecto de ejemplo incluido** ("Villa del Olivar": una excavación romana completa con 37 unidades) para aprender sin miedo.

## Primeros pasos

1. Instala StrAtisbo y ábrelo.
2. Elige tu **carpeta de datos**: donde vivirán tus proyectos (una carpeta local o la carpeta compartida del equipo).
3. Crea tu primer proyecto — o monta el **proyecto de ejemplo Villa del Olivar** para explorar todas las funciones el primer día.

Para un recorrido guiado paso a paso, consulta el manual (`StrAtisbo_Manual.pdf`) incluido en cada release.

## Actualizaciones

StrAtisbo comprueba automáticamente si hay una versión nueva y te ofrece instalarla desde la propia aplicación. No necesitas volver a esta página para actualizar.

## Historial de versiones

Consulta las notas de cada versión en la [página de releases](https://github.com/frxxn18/StrAtisbo_Releases/releases).

## Soporte

¿Has encontrado un problema o tienes una sugerencia? Abre una [incidencia](https://github.com/frxxn18/StrAtisbo_Releases/issues) en este repositorio.

---

<p align="center">Desarrollado con Tauri · React · TypeScript · Rust</p>

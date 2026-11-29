<!-- credits:start -->
> **Credits & license.** Port and maintenance by [JackStar6677-1](https://github.com/JackStar6677-1) and [DrakesCraft Labs](https://github.com/SlimefunNewHorizons). Original authors (from plugin.yml; upstream verification pending): char321. Upstream license: **GNU General Public License v3.0** (see [LICENSE](LICENSE)). Details: [docs/UPSTREAM_ATTRIBUTION.md](docs/UPSTREAM_ATTRIBUTION.md) · Policy: [Rights & Attribution](https://github.com/SlimefunNewHorizons/.github/blob/main/RIGHTS_AND_ATTRIBUTION.md). Independent community project, not affiliated with or endorsed by the original authors or the official Slimefun team.
>
> **Créditos y licencia.** Port y mantenimiento por [JackStar6677-1](https://github.com/JackStar6677-1) y [DrakesCraft Labs](https://github.com/SlimefunNewHorizons). Autores originales (segun plugin.yml; verificacion del upstream pendiente): char321. Licencia: **GNU General Public License v3.0**. Detalle en [docs/UPSTREAM_ATTRIBUTION.md](docs/UPSTREAM_ATTRIBUTION.md).
<!-- credits:end -->

> **Branches / Ramas.** `main`: Paper/Purpur 1.21.11 (Java 21). `port-26x`: Paper/Purpur 26.x (production: Purpur 26.2, Java 25). If another section of this README says otherwise, this note prevails. / Si otra seccion de este README dice otra cosa, prevalece esta nota.

> **ARCHIVADO (2026-10-14).** Este repo es el gemelo escrito para el ABI Drake y ya no se mantiene. El mantenido es [SlimefunAdvancements-Igdrassil](https://github.com/SlimefunNewHorizons/SlimefunAdvancements-Igdrassil). Nada se perdio: el historial completo y el tag `archivado-20261014` siguen aqui.

<p align="center">
  <img src="https://raw.githubusercontent.com/SlimefunNewHorizons/SlimefunAdvancements/main/banner.svg" width="100%" alt="SLIMEFUNADVANCEMENTS Animated Banner" />
</p>

# SlimefunAdvancements

> ### 🏰 ¡Únete a la Comunidad Oficial de DrakesCraft!
> 
> * 🎮 **IP del Servidor**: `mc.drakescraft.cl` *(Java 1.21.11 & Bedrock)*
> * 💬 **Discord Oficial**: [discord.gg/drakescraft](https://discord.gg/rv3vtXZTk7)
> * 🌐 **Web & Guía**: [web.drakescraft.cl](https://web.drakescraft.cl) — 🛒 **Tienda**: [web.drakescraft.cl/store](https://web.drakescraft.cl/store.html)
> 
> *¡Juega con este addon y más de 80 expansiones optimizadas en vivo en nuestra network de supervivencia técnica!*

---

Addon de **Slimefun 4** que inyecta un árbol completo de **progresos y logros (Advancements)** nativos de Minecraft para guiar a los jugadores a través de la tecnología, magia y maquinaria de Slimefun. Portado y adaptado por **DrakesCraft Labs** para Paper/Purpur 1.21.11 en Java 21.

---

## 🎯 Objetivo

Ofrecer una experiencia de aprendizaje inmersiva e intuitiva donde los jugadores reciben notificaciones visuales, recompensas de experiencia y seguimiento de hitos al fabricar y dominar ítems de Slimefun.

---

## ⚡ Características Principales

- **Árbol de Progresos Nativo**:
  - Integrado directamente en la pestaña de Logros de Minecraft (`L`).
  - Hitos organizados por categorías: Básica, Electricidad, Armamento, Alquimia, Recursos y Endgame.
- **Inyección Segura en Hilo Principal**:
  - Lógica de sincronización con Paper 1.21.11 optimizada para evitar tirones de rendimiento (*tick lag*).
- **Traducción y Personalización**:
  - Nombres, descripciones y objetivos completamente traducidos al español.

---

## 🛠️ Entorno y Compatibilidad

- **Servidor**: Paper / Purpur 1.21.11
- **Java**: 21
- **Dependencias**:
  - `Slimefun4-Drake`

---

## 📜 Créditos y Origen

- **Autor original / Mantenimiento previo**: `SlimefunGuguProject`
- **Adaptación y Mantenimiento 1.21.11**: **DrakesCraft Labs**

## Qué añade al juego

Addon de Slimefun con contenido propio: máquinas, objetos y recetas nuevas.


Todo se fabrica y se investiga desde la guía normal (`/sf guide`), como cualquier otro contenido
de Slimefun: no hace falta ningún comando especial para empezar.

## Compatibilidad

| | |
|---|---|
| Servidor | Paper / Purpur **1.21.11** |
| Java | **21** |
| Requiere | [Slimefun4-Drake](https://github.com/SlimefunNewHorizons/Slimefun4-Drake) |
| Lado | Solo servidor — quien juega no instala nada |
| Versión | ${project.version} |

## Instalación

1. Descarga el `.jar` de la última versión.
2. Déjalo en la carpeta `plugins/` del servidor, junto a Slimefun.
3. Reinicia el servidor. Los objetos aparecen solos en la guía.

> Este addon está portado al fork de Slimefun de DrakesCraft. Con el Slimefun original puede no
> cargar, porque cambia el espacio de nombres de las clases.

## Créditos
- char321

Port y mantenimiento por **DrakesCraft Labs**. La autoría original es de quien figura arriba; el detalle está en [docs/UPSTREAM_ATTRIBUTION.md](https://raw.githubusercontent.com/SlimefunNewHorizons/SlimefunAdvancements/main/docs/UPSTREAM_ATTRIBUTION.md).

Licencia **GPL-3.0-only**.

---

## 📄 License & Upstream Attribution

This project is a sovereign fork maintained by [**JackStar6677-1**](https://github.com/JackStar6677-1) under [**DrakesCraft Labs**](https://github.com/SlimefunNewHorizons).

- **Original Project:** Created by the upstream authors and the open-source community.
- **DrakesCraft Optimizations:** Modernized for Paper/Purpur 1.21.11+, Java 21, high concurrency, asynchronous safety, and exploit/duplication prevention.
- **License:** Distributed under the original **GNU General Public License v3.0 (GPLv3)** (or original upstream license). See the [LICENSE](LICENSE) file for complete terms.

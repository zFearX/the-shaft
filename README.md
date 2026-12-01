# THE SHAFT — Survival Horror Cooperativo no Roblox

![THE SHAFT — Key Art](media/banner-the-shaft.png)

> Experiência autoral de **terror e sobrevivência cooperativo** desenvolvida no **Roblox Studio (Luau)** com criaturas e chefes 3D customizados em **Blender 5.3 (PBR SurfaceAppearance)**.

[![Portfólio](https://img.shields.io/badge/Portfólio-zfearx.github.io-6366f1?style=flat-square)](https://zfearx.github.io/)
[![Engine](https://img.shields.io/badge/Engine-Roblox%20Studio-00a2ff?style=flat-square)](https://create.roblox.com/)
[![Linguagem](https://img.shields.io/badge/Linguagem-Luau%20(Lua)-7c3aed?style=flat-square)](https://luau-lang.org/)
[![Pipeline 3D](https://img.shields.io/badge/3D%20Pipeline-Blender%205.3%20PBR-ea580c?style=flat-square)](https://www.blender.org/)

---

## Sobre o Projeto

Em **THE SHAFT**, os jogadores embarcam em elevadores industriais a partir do **Sector 00** (modos **Solo**, **Duo**, **Squad de até 4 jogadores** e **Endless Shaft**) em uma descida progressiva até o **Andar -50**.

A cada andar, a equipe precisa explorar layouts procedurais, coletar **Scrap Metal**, gerenciar bateria e equipamentos de iluminação, evitar armadilhas ambientais e sobreviver a **10 entidades hostis** e eventos críticos de **Siren Lockdown**.

> **Nota sobre o código-fonte:** este repositório reúne a **documentação técnica, arquitetura de sistemas e galeria visual** do projeto para portfólio. O arquivo de place (`.rbxl`) e os scripts completos de servidor permanecem privados para proteger a experiência ativa no Roblox contra clonagem.

---

## Galeria In-Game & Arte Promocional

### Lobby Industrial — Sector 00 (Elevadores & Tanque de Contenção)
![Lobby Sector 00](media/lobby-sector00.jpg)

### Interface Customizada (HUD, Shop, Locker, Bestiário e Badges)
![HUD In-Game](media/hud-ingame.jpg)

### Expedição Cooperativa & Chefes
| Descida no Elevador (Co-op) | Encontro com The Warden |
| :---: | :---: |
| ![Elevador Co-op](media/thumb-elevador.jpg) | ![The Warden](media/thumb-warden.jpg) |

---

## Principais Sistemas Implementados (Luau)

- **Gerenciamento de Expedições (`RunManager`)**: ciclo completo de embarque nos elevadores (Solo, Duo, Squad e Endless), controle de estado dos andares, progressão até o Andar -50, desbloqueio do modo Endless e eventos temporizados de **Siren Lockdown**.
- **Geração Procedural de Andares (`FloorGenerator`, `FloorLayouts`, `FloorTraps`)**: montagem dinâmica de setores temáticos, rotas exploráveis, iluminação industrial e armadilhas com variação entre partidas.
- **Inteligência Artificial de Entidades (`MonsterAI`)**: comportamentos distintos para **10 entidades** do bestiário, incluindo patrulha, detecção, perseguição e encontros com chefes.
- **Economia & Progressão**: coleta de **Scrap Metal**, loja de lanternas e equipamentos (com bônus passivos), *Locker* de troféus, **Bestiário (10/10 entidades)**, **Fitas Forenses** colecionáveis e **10 Badges**.
- **Interface & Experiência do Jogador (Game UI)**: HUD minimalista responsiva, hotbar de inventário de 6 slots, indicadores de bateria/lanterna, alertas de lockdown e controles rápidos.

---

## Arquitetura de Alto Nível

```mermaid
flowchart LR
  Lobby["Sector 00 Lobby<br/>Elevadores Solo/Duo/Squad/Endless"] --> Run["RunManager<br/>Estado da Run & Lockdown"]
  Run --> Gen["FloorGenerator & Layouts<br/>Andares Procedurais + Traps"]
  Run --> AI["MonsterAI<br/>10 Entidades & Chefes"]
  Gen --> Client["Cliente Luau<br/>HUD, Lanterna, Bestiario & Shop"]
  AI --> Client
  Client --> Progress["Progressao<br/>Scrap Metal, Badges & Trofeus"]
```

---

## Pipeline 3D & Otimização (Blender 5.3 → Roblox)

Os chefes e monstros principais foram esculpidos, rigados e otimizados no **Blender 5.3**, respeitando estritamente os limites de malha do Roblox (**≤ 20.000 triângulos por `MeshPart`**), topologia fechada (*watertight*), UVs sem sobreposição e texturas **PBR (`SurfaceAppearance`)** com mapas de cor, normal OpenGL, roughness, metalness e emissive.

| Entidade | Modelo / Rig | Triângulos | Pipeline |
| :--- | :--- | :---: | :--- |
| **Furnace Butcher** *(Boss)* | Esqueleto customizado (33 ossos, 4 `MeshPart`s) | 26.610 | Blender 5.3 + PBR Cycles Bake |
| **Welding Leech** *(Specimen-02)* | Chassi aracnídeo hidráulico rigado | 16.262 | Blender 5.3 + PBR 1024px |
| **The Switchboard** *(Specimen-03)* | Gabinete industrial CRT rigado | 8.688 | Blender 5.3 + PBR 1024px |
| **Slag Hound** *(Specimen-04)* | Quadrúpede com fornalha emissiva | 18.172 | Blender 5.3 + PBR 1024px |
| **The Collector** *(Specimen-05)* | Modelo com jaula dorsal e garra | 16.852 | Blender 5.3 + PBR 1024px |
| **The Warden** *(Specimen-06)* | Chefe blindado com sirene e bate-estaca | 40.248 | Blender 5.3 + PBR 1024px |

### Render Cycles PBR — Furnace Butcher (`SK_FurnaceBoss`)
![Furnace Butcher Render](media/boss-furnace-butcher.png)

---

## Autor

Desenvolvido por **Pedro Victor Bahia** — Desenvolvedor Front-end, estudante de ADS (SENAI) e entusiasta de IA, Cyber Security e Game Dev.

- **Portfólio:** https://zfearx.github.io/
- **GitHub:** https://github.com/zFearX
- **LinkedIn:** https://www.linkedin.com/in/pedro-victor-bahia-pinheiro-3b1025374/

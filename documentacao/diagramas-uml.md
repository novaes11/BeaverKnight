# Diagramas Astah UML 2.5: BeaverKnight

| Campo | Informação |
| :--- | :--- |
| Projeto | BeaverKnight: Sustentabilidade em 8-Bits |
| Padrão de modelagem | OMG UML 2.5 / Astah UML (Roteamento Ortogonal Limpo) |
| Escopo | Casos de Uso (`UC01..UC19`), Pacotes, Classes, Sequência (BCE) e Implantação |
| Referência técnica | `beaver-knight-app/Scene/`, `beaver-knight-app/Scripts/`, `ferramentas/` e `docs/` |

Este documento reúne os cinco diagramas arquiteturais do projeto **BeaverKnight** no padrão **Astah UML 2.5**, modelados com base na implementação final em **Godot Engine 4.7 (GDScript)**.

---

## 1. Diagrama de Caso de Uso (`UC01` a `UC19`)

O diagrama de casos de uso define as interações funcionais do `Sistema_BeaverKnight` padronizadas com `underline`. No combate, dois comportamentos condicionais estendem `UC07_Atacar_com_Espada`: `UC08_Aplicar_Dano_em_Inimigo` e `UC09_Aplicar_Knockback_em_Inimigo`. Na borda secundária, `Temporizador_de_Spawn` (`<<timer>>`) dispara `UC18_Gerar_Inimigos_na_Zona_Ativa`, que inclui `UC19_Controle_de_Inimigos`, enquanto `UC13_Encerrar_Partida` inclui `UC14_Atualizar_Melhor_Tempo` junto ao `Armazenamento_Local` (`<<system>>`).

![Diagrama 01 — Diagrama de Caso de Uso (UC01..UC19)](diagramas/01-diagrama-caso-de-uso.svg)

---

## 2. Diagrama de Pacotes (Arquitetura Modular)

A arquitetura de pacotes reflete a separação física do diretório `beaver-knight-app/` em camadas de apresentação (`UI`), entidades de jogo (`Character::Player` e `Character::Enemy`), regras globais de mundo e estado (`World`), cenas declarativas (`Scene`) e ativos multimídia (`Assets, Sprites, Sounds`), além dos pacotes externos de suporte `ferramentas` (geradores Node.js e testes headless em GDScript) e `docs` (Landing Page e build WebAssembly/PCK no GitHub Pages).

![Diagrama 02 — Diagrama de Pacotes (Arquitetura Modular)](diagramas/02-diagrama-pacotes.svg)

---

## 3. Diagrama de Classes (Corredores Ortogonais Limpos)

O diagrama de classes modela as 20 estruturas em GDScript que compõem o **BeaverKnight** organizadas em quatro colunas funcionais com roteamento ortogonal limpo (`Line Style: Right Angle`, sem linhas cruzando sobre caixas de classes), evidenciando composições na árvore de cena a partir de `Town`, agregação de inimigos vivos por `ZonaSpawn`, associações direcionadas e dependências de instanciação.

![Diagrama 03 — Diagrama de Classes (Corredores Ortogonais Limpos)](diagramas/03-diagrama-classes.svg)

---

## 4. Diagrama de Sequência — Padrão Boundary-Control-Entity (BCE)

O diagrama de sequência adota o padrão **Boundary-Control-Entity (BCE)** com os estereótipos em ícone do Astah (`<<boundary>>`, `<<control>>`, `<<entity>>`), seguindo a regra de interação `Ator → Boundary → Control → Entity`: o `Jogador` interage apenas com `:GameplayBoundary` (`<<boundary>>`), que delega ao `:PlayerController` (`<<control>>`). Este consulta `castor : Player` (`<<entity>>`), aplica recuo e dano em `slime : Inimigo` (`<<entity>>`) e, quando a vida chega a zero, aciona `ctrlPartida : Partida` (`<<control>>`), responsável por comandar a fronteira `hud : HUD` (`<<boundary>>`) e instanciar `:Boss` (`<<entity>>`) ao atingir a meta da etapa.

![Diagrama 04 — Diagrama de Sequência (Padrão BCE)](diagramas/04-diagrama-sequencia-bce.svg)

---

## 5. Diagrama de Implantação (Nuvem GitHub Pages + Dispositivo do Jogador)

O diagrama de implantação retrata a infraestrutura em nuvem onde o **BeaverKnight** está publicado (`<<device>> Nuvem GitHub Pages`, cujo `<<executionEnvironment>> Servidor Web Estático` serve os artefatos `index.html + index.js`, `index.wasm` e `index.pck` via `<<HTTPS>>`) e o ambiente do lado do jogador (`<<device>> Dispositivo do Jogador (PC / Notebook)` executando de forma 100% Client-Side em um `<<executionEnvironment>> Navegador Web Moderno` com suporte a WebAssembly + WebGL 2 e persistindo o melhor tempo em `user://recorde.cfg` via IndexedDB).

![Diagrama 05 — Diagrama de Implantação](diagramas/05-diagrama-implantacao.svg)

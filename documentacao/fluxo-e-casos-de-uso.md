# Fluxo do Jogo e Casos de Uso: BeaverKnight

| Campo | Informação |
| :--- | :--- |
| Projeto | BeaverKnight: Sustentabilidade em 8-Bits |
| Escopo | Casos de uso reais, navegação entre telas e estados de jogo |
| Referência técnica | `beaver-knight-app/Scene/` e `beaver-knight-app/Scripts/` |

## 1. Casos de uso

### 1.1 Atores e fronteira do sistema

O sistema (`Sistema_BeaverKnight`) atende um ator primário (`Jogador`) e interage com dois atores secundários na borda direita: o `Temporizador_de_Spawn` (`<<timer>>`, que dispara periodicamente a geração de inimigos na zona ativa) e o `Armazenamento_Local` (`<<system>>`, responsável pela persistência de `user://recorde.cfg` via sistema de arquivos local ou IndexedDB no navegador). A fronteira do sistema compreende o aplicativo BeaverKnight nas versões Web/HTML5 e desktop em Godot 4.7.

### 1.2 Diagrama de casos de uso (Astah UML 2.5)

![Diagrama de Caso de Uso — Sistema_BeaverKnight (UC01..UC19)](diagramas/01-diagrama-caso-de-uso.svg)

> Para consultar os demais diagramas arquiteturais no padrão Astah UML 2.5 (Pacotes, Classes, Sequência BCE e Implantação), acesse [`diagramas-uml.md`](diagramas-uml.md).

### 1.3 Tabela de casos de uso (`UC01` a `UC19`)

| Código | Caso de uso (Astah UML) | Ator / Gatilho | Descrição | Relações (`<<include>>` / `<<extend>>`) |
| :-: | :--- | :--- | :--- | :--- |
| `UC01` | `UC01_Iniciar_Partida` | `Jogador` | Seleciona Iniciar Jogo no menu principal para abrir o resumo da missão e iniciar uma partida limpa | `<<include>>` `UC02_Exibir_Resumo_da_Missao` |
| `UC02` | `UC02_Exibir_Resumo_da_Missao` | `UC01` | Apresenta objetivo, sequência das três etapas e controles na cena `tela_historia.tscn` antes de carregar `town.tscn` | Incluído por `UC01_Iniciar_Partida` |
| `UC03` | `UC03_Consultar_Como_Jogar` | `Jogador` | Abre o painel `HelpPanel` no menu principal para visualizar etapas, controles e regra de derrota | Associação direta com `Jogador` |
| `UC04` | `UC04_Encerrar_Jogo` | `Jogador` | Fecha o aplicativo a partir do menu principal na versão Desktop (`get_tree().quit()`, oculto na Web) | Associação direta com `Jogador` |
| `UC05` | `UC05_Movimentar_Cavaleiro_Castor` | `Jogador` | Move o protagonista em 8 direções pelas áreas caminháveis do mapa a `100 px/s` | `<<include>>` `UC06_Validar_Caminhabilidade_Terreno` |
| `UC06` | `UC06_Validar_Caminhabilidade_Terreno` | `UC05` | Verifica em `RegrasTerreno` se o passo é permitido considerando rios, petróleo, escada, pontes e estruturas altas | Incluído por `UC05_Movimentar_Cavaleiro_Castor` |
| `UC07` | `UC07_Atacar_com_Espada` | `Jogador` | Executa o golpe de espada em cone frontal (`28 px`) no quadro de impacto da animação `attack_armed` | Estendido por `UC08` e `UC09` |
| `UC08` | `UC08_Aplicar_Dano_em_Inimigo` | Condicional (`UC07`) | Reduz a vida do slime ou do Boss atingido no cone frontal e contabiliza a baixa se a vida zerar | `<<extend>>` `UC07_Atacar_com_Espada` |
| `UC09` | `UC09_Aplicar_Knockback_em_Inimigo` | Condicional (`UC07`) | Aplica recuo físico ao inimigo atingido pelo golpe de espada respeitando os limites de terreno | `<<extend>>` `UC07_Atacar_com_Espada` |
| `UC10` | `UC10_Atravessar_Passagem_Caverna` | `Jogador` | Entra na `Area2D` da caverna da praia ou do túnel da refinaria para alternar entre as regiões com transição em fade | Estendido por `UC11_Exibir_Aviso_de_Bloqueio` |
| `UC11` | `UC11_Exibir_Aviso_de_Bloqueio` | Condicional (`UC10`) | Exibe aviso na HUD informando que a caverna permanece fechada enquanto os 6 slimes da praia não forem derrotados | `<<extend>>` `UC10_Atravessar_Passagem_Caverna` |
| `UC12` | `UC12_Enfrentar_Boss_de_Petroleo` | `Jogador` | Combate o chefe final no pátio da fábrica desviando das pancadas circulares e dos projéteis de cuspe de petróleo | Estendido por `UC13_Encerrar_Partida` |
| `UC13` | `UC13_Encerrar_Partida` | Condicional (`UC12`) | Finaliza a partida por vitória (Boss derrotado) ou derrota (vida do jogador zerada), abrindo a `TelaFim` | `<<extend>>` `UC12`; `<<include>>` `UC14` |
| `UC14` | `UC14_Atualizar_Melhor_Tempo` | `UC13` / `Armazenamento_Local` | Compara e grava o menor tempo de vitória em `user://recorde.cfg` ao concluir a partida com vitória | Incluído por `UC13`; ator `Armazenamento_Local` |
| `UC15` | `UC15_Pausar_Jogo` | `Jogador` | Pressiona `Esc` ou `P` durante a partida para congelar a árvore de cena e exibir a `TelaPausa` | Estendido por `UC16` e `UC17` |
| `UC16` | `UC16_Reiniciar_Partida` | Condicional (`UC15`) | Recarrega a cena principal (`reload_current_scene()`) a partir do menu de pausa para começar nova tentativa | `<<extend>>` `UC15_Pausar_Jogo` |
| `UC17` | `UC17_Retornar_ao_Menu_Principal` | Condicional (`UC15`) | Desfaz a pausa e retorna para `Scene/main_menu.tscn` | `<<extend>>` `UC15_Pausar_Jogo` |
| `UC18` | `UC18_Gerar_Inimigos_na_Zona_Ativa` | `Temporizador_de_Spawn` | Instancia slimes em pontos livres, conectados na grade A* e fora da câmera dentro da `ZonaSpawn` da etapa atual | `<<include>>` `UC19_Controle_de_Inimigos` |
| `UC19` | `UC19_Controle_de_Inimigos` | `UC18` | Executa a máquina de estados dos inimigos (`PATRULHA`, `PERSEGUICAO`, `AVISO`, `RECUPERACAO`, `RETORNO`) e navegação A* | Incluído por `UC18_Gerar_Inimigos_na_Zona_Ativa` |

## 2. Fluxo entre telas e cenas

### 2.1 Diagrama de navegação

```mermaid
flowchart TD
    MM["main_menu.tscn (Menu Principal)"]
    HELP["HelpPanel (Como Jogar)"]
    HIST["tela_historia.tscn (Sua Missão)"]
    TOWN["town.tscn (Cidade, Praia, Refinaria e Boss)"]
    PAUSA["tela_pausa.tscn (Pausa via Esc ou P)"]
    FIM["tela_fim.tscn (Vitória ou Derrota)"]
    EXIT["Encerrar aplicativo (oculto na Web)"]

    MM -->|"Botão Como Jogar"| HELP
    HELP -->|"Botão Voltar"| MM
    MM -->|"Botão Sair (Desktop)"| EXIT
    MM -->|"Botão Iniciar Jogo"| HIST
    HIST -->|"Botão Começar"| TOWN

    TOWN <-->|"Esc ou P (get_tree().paused = true)"| PAUSA
    PAUSA -->|"Reiniciar Partida"| TOWN
    PAUSA -->|"Menu Principal"| MM

    TOWN -->|"Vida = 0 ou Boss derrotado"| FIM
    FIM -->|"Jogar Novamente / Tentar Novamente"| TOWN
    FIM -->|"Menu Principal"| MM
```

### 2.2 Comportamento detalhado das telas

| Tela / Cena | Comportamento na execução |
| :--- | :--- |
| Menu Principal (`Scene/main_menu.tscn`) | Inicia a música de menu via `AudioManager.play_music()`. Na versão Web (`OS.has_feature("web")`), oculta o botão Sair do Jogo porque o navegador não permite fechar a aba por código. |
| Painel Como Jogar (`HelpPanel`) | Oculta os botões principais do menu e exibe as três etapas, controles (setas, clique esquerdo, `Esc`/`P`) e a regra de reinício em caso de derrota. |
| Tela de Missão (`Scene/tela_historia.tscn`) | Apresenta o resumo da missão antes do combate e carrega `town.tscn` ao acionar Começar. |
| Gameplay (`Scene/town.tscn`) | Carrega o mapa completo, a música de combate, o nó `Player`, `MapaNavegacao`, `EnemySpawn`, `HUD` (`layer = 10`) e `TelaPausa` (`layer = 30`). |
| Pausa (`Scene/tela_pausa.tscn`) | Usa `get_tree().paused = true` com `PROCESS_MODE_ALWAYS` na própria tela e no `AudioManager`, mantendo áudio e botões ativos. Fica bloqueada na passagem da caverna (`travado`), na morte (`morto`) e no fim da partida (`Etapa.FIM`). |
| Tela Final (`Scene/tela_fim.tscn`) | Sobrepõe o jogo pausado (`layer = 40`) exibindo resultado (`PARABÉNS, CAVALEIRO!` ou `A POLUIÇÃO VENCEU...`), tempo total, inimigos derrotados, melhor tempo e ações de reiniciar (`reload_current_scene()`) ou voltar ao menu. |

## 3. Ciclo da partida e máquinas de estado

### 3.1 Etapas da partida (`Partida`)

```mermaid
stateDiagram-v2
    [*] --> PRAIA: Início da partida
    PRAIA --> REFINARIA: 6 slimes derrotados (cura total e abre caverna)
    REFINARIA --> BOSS: 16 slimes derrotados (cura total e instancia Boss)
    BOSS --> FIM: Boss derrotado (vitória + recorde)
    PRAIA --> FIM: Vida do jogador = 0 (derrota)
    REFINARIA --> FIM: Vida do jogador = 0 (derrota)
    BOSS --> FIM: Vida do jogador = 0 (derrota)
    FIM --> [*]: Jogar Novamente ou Menu
```

### 3.2 Estados da IA do Death Slime (`inimigo.gd`)

```mermaid
stateDiagram-v2
    [*] --> PATRULHA
    PATRULHA --> PERSEGUICAO: Jogador visível ou atacou o slime
    PERSEGUICAO --> AVISO: Distância <= attack_range (18 px)
    PERSEGUICAO --> RETORNO: Fora de alcance, zona ou rota A*
    AVISO --> RECUPERACAO: Após 0,25 s aplica dano se em alcance
    RECUPERACAO --> PERSEGUICAO: Alvo ainda válido após 0,9 s
    RECUPERACAO --> RETORNO: Alvo perdido
    RETORNO --> PERSEGUICAO: Jogador volta a engajar
    RETORNO --> PATRULHA: Chega à origem e recupera vida total
```

### 3.3 Estados do Boss de Petróleo (`boss_petroleo.gd`)

```mermaid
stateDiagram-v2
    [*] --> SURGINDO: Animação de entrada (1,2 s)
    SURGINDO --> ESPERANDO
    ESPERANDO --> ANDANDO: Jogador a <= 170 px ou atacou o Boss
    ANDANDO --> ESPERANDO: Jogador a > 250 px
    ANDANDO --> PANCADA: Perto (alterna 2 pancadas e 1 cuspe)
    ANDANDO --> CUSPE: Longe ou a cada 3º ataque perto
    PANCADA --> RECUPERANDO: Após 1,0 s de aviso no chão
    CUSPE --> RECUPERANDO: Após 0,55 s dispara 3 ou 5 gotas
    RECUPERANDO --> ANDANDO: Pausa (1,1 s normal / 0,9 s em fúria)
    ANDANDO --> MORRENDO: Vida = 0
    PANCADA --> MORRENDO: Vida = 0
    CUSPE --> MORRENDO: Vida = 0
    RECUPERANDO --> MORRENDO: Vida = 0
    MORRENDO --> [*]: Emite vitória após 1,4 s
```

## 4. Interações do jogador e feedbacks

### 4.1 Mapa de entradas e respostas do motor

| Interação | Entrada | Ação no motor | Feedback visual e sonoro |
| :--- | :--- | :--- | :--- |
| Movimentação | Setas direcionais ou D-Pad | Move `CharacterBody2D` a `100 px/s` testando `RegrasTerreno` separadamente em X e Y para deslizar nas margens | Animação `walk_*` no `AnimationTree` e som de passo (`sfx_grass_2.wav`) sincronizado nos quadros de pisada |
| Ataque corpo a corpo | Botão esquerdo do mouse | Trava movimento por até `0,5 s`; no quadro de impacto (`aplicar_golpe`) testa distância colada (`12 px`) ou cone frontal (`28 px`) | Animação `attack_armed_*` com rastro da espada, som `Som-espada.wav`, flash branco e recuo no slime, tremida leve na câmera |
| Passagem pela caverna | Colisão com `Area2D` da caverna | Checa se `Partida.etapa >= 1`; se liberada, teleporta para a refinaria (ou volta à praia) | Fade preto de entrada e saída (`0,2 s`), aviso na HUD caso a praia ainda não esteja limpa |
| Receber dano | Ataque do slime, pancada ou gota do boss | Reduz `current_health`, aplica recuo e ativa `0,7 s` de invencibilidade | Sprite pisca em transparência, câmera treme, barra de vida reduz e som `Som-Dano.mp3` toca |
| Pausa | `Esc` ou `P` | Alterna `get_tree().paused` e visibilidade da `TelaPausa` | Painel escuro centralizado com botões Continuar, Reiniciar Partida e Menu Principal |

### 4.2 Diagrama de sequência do combate — Padrão Boundary-Control-Entity (BCE)

O diagrama de sequência adota o padrão **Boundary-Control-Entity (BCE)** no formato Astah UML 2.5: o `Jogador` interage apenas com `:GameplayBoundary` (`<<boundary>>`), que delega ao `:PlayerController` (`<<control>>`). Este altera as entidades `castor : Player` e `slime : Inimigo` (`<<entity>>`) e aciona `ctrlPartida : Partida` (`<<control>>`), responsável por comandar a fronteira `hud : HUD` (`<<boundary>>`) e instanciar `:Boss` (`<<entity>>`).

![Diagrama de Sequência — Padrão Boundary-Control-Entity (BCE)](diagramas/04-diagrama-sequencia-bce.svg)

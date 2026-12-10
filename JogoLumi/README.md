# Lumi e os Fragmentos de Estrela

Jogo de plataforma 2D feito na **Unity** com **C#** — projeto da disciplina *Game Development*.

Lumi, um pequeno robô, precisa recuperar os fragmentos de estrela de quatro regiões para reacender o Farol.

## Prints dos níveis
Pré-visualizações dos mapas (renderizadas com os sprites do jogo). **Substitua/complemente por capturas reais de tela do Play antes de publicar.**

| Fase 1 - Bosque Inicial | Fase 2 - Cavernas de Cristal |
|---|---|
| ![](Screenshots/nivel1_preview.png) | ![](Screenshots/nivel2_preview.png) |
| **Fase 3 - Ruínas Flutuantes** | **Fase 4 - Torre do Farol** |
| ![](Screenshots/nivel3_preview.png) | ![](Screenshots/nivel4_preview.png) |

## Controles
| Ação | Teclas |
|---|---|
| Andar | A / D ou setas |
| Correr | Shift |
| Pular (segure = mais alto) | Espaço ou Z |
| Escalar escadas | W / S ou setas (pule para soltar) |
| Pausar | Esc ou P |
| Confirmar menus | Enter |

## Mecânicas
- Andar, correr, pular com *coyote time*, *jump buffer* e altura variável, escalar escadas.
- Pisar nos inimigos para derrotá-los; contato lateral tira 1 vida (3 vidas iniciais, máx. 5).
- Coletáveis: moedas (+10), fragmentos de estrela (+100, precisa de 2 por fase para abrir a bandeira) e corações (+1 vida).
- Espinhos, buracos, plataformas móveis (horizontal e elevador), checkpoints.
- HUD: vidas, moedas, fragmentos, tempo, pontuação e fase. Feedback visual (partículas, textos flutuantes) e sonoro.
- 4 fases com dificuldade crescente + menu, pausa, game over e tela de vitória.

## Como abrir e jogar (Unity 2022.3 LTS ou superior)
1. No Unity Hub: **Add → Add project from disk** e escolha esta pasta (a que contém `Assets/`). Crie um projeto 2D vazio e copie `Assets/` para ele, se preferir.
2. Aguarde a importação. As cenas são **geradas automaticamente** na primeira abertura. Se não aparecerem, use o menu **Lumi → Construir Jogo (cenas e animações)**.
3. Abra `Assets/Scenes/MainMenu.unity` e aperte **Play**.
4. Se aparecer erro de entrada (Input), vá em *Edit → Project Settings → Player → Active Input Handling* e escolha **Both**.
5. Para exportar o executável: **File → Build Settings → Build** (as 5 cenas já ficam registradas), ou menu **Lumi → Gerar Executável Windows (.exe)**.

## Estrutura
```
Assets/
  Scripts/    GameManager, PlayerController, Enemy, Collectible, Hazard, Ladder, Checkpoint,
              GoalFlag, MovingPlatform, CameraFollow, AudioManager, MainMenu, GameInput, Effects
  Editor/     GameBuilder.cs (gera animações/cenas)  +  Levels/level1-4.txt (mapas ASCII)
  Resources/  Art/ (sprites PNG)   Audio/ (música + efeitos WAV)
  Animations/ (criado pelo builder: clipes e Animator Controllers)
  Scenes/     (criado pelo builder)
tools/        scripts Python que geraram sprites, áudio e mapas (make_assets.py, make_levels.py)
```
Editar uma fase: altere `Assets/Editor/Levels/levelN.txt` (legenda no topo de `tools/make_levels.py`) e rode **Lumi → Construir Jogo**.

## Créditos
Todos os sprites, sons e a trilha foram **criados do zero por código** (pasta `tools/`), sem assets de terceiros.

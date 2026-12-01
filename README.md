# 🎮 project-roll

Jogo de plataforma 3D desenvolvido na Unity em que você controla uma esfera por **10 fases inspiradas em biomas e cidades do Brasil** 🇧🇷, superando obstáculos físicos, plataformas dinâmicas e perigos ambientais até alcançar a linha de chegada de cada percurso! 🏁

---

## 🕹️ Como Jogar

### 🎯 Objetivo e Regras
* 🏁 **Alcançar a chegada:** Em cada fase, conduza a bola pelas plataformas até tocar na plataforma final — ela ficará **verde** ao ser ativada, concluindo o estágio e liberando o próximo.
* 🚩 **Checkpoints intermediários:** Plataformas de checkpoint no meio do trajeto mudam de cor ao serem tocadas e passam a ser o seu novo ponto de renascimento (*respawn*).
* 💥 **Quedas e perigos:** Cair para fora das plataformas ou ser alcançado por perigos fatais (como a lava ascendente) faz a bola renascer instantaneamente no último checkpoint ativado (ou no início da fase) e soma **+1** ao contador de quedas.
* 🏆 **Recordes:** O jogo registra o **menor tempo** e o **menor número de quedas** em cada uma das 10 fases.

### ⌨️ Controles

| Ação | Comando | Descrição |
| :--- | :--- | :--- |
| **Mover a bola** | `W` `A` `S` `D` ou `Setas` | Movimenta a esfera na direção relativa à posição atual da câmera. |
| **Pular** | `Espaço` | Faz a bola saltar (não há pulo duplo; possui leve tolerância logo ao sair de beiradas e instantes antes de tocar o chão). |
| **Girar câmera** | `Mouse` | Orbita a câmera ao redor da bola, ajustando-se automaticamente para evitar paredes e obstáculos. |
| **Pausar / Voltar** | `Esc` | Pausa a partida durante uma fase ou fecha a tela de opções. |

### 🚧 Mecânicas e Obstáculos

Ao longo das fases, diferentes superfícies e elementos interagem com a física da bola:

* ↔️ **Plataformas Móveis:** Deslocam-se continuamente na horizontal, vertical (elevadores) ou diagonal, com breves pausas nas extremidades; a bola acompanha o movimento da plataforma enquanto estiver sobre ela.
* 👻 **Plataformas Piscantes:** Alternam entre sólidas e intangíveis em um ritmo fixo. Piscam rapidamente como aviso pouco antes de sumir e exibem um contorno fantasma indicando onde vão reaparecer.
* 🧱 **Plataformas que Desmoronam:** Tremem e ficam avermelhadas assim que a bola pisa nelas, desabando após cerca de 0,6 segundo e reaparecendo alguns segundos depois.
* 🦘 **Trampolins:** Lançam a bola verticalmente para o alto quando tocados por cima.
* ⏩ **Esteiras:** Empurram a bola continuamente na direção indicada pelas setas animadas na superfície.
* 🧊 **Superfícies de Gelo:** Reduzem drasticamente a tração, fazendo a bola demorar mais para acelerar e para frear.
* 💨 **Áreas de Vento:** Aplicam uma força lateral ou vertical que empurra a bola tanto no chão quanto no ar, podendo variar em rajadas periódicas.
* 🔄 **Barras Giratórias:** Estruturas em rotação contínua que servem tanto como pontes móveis para atravessar vãos quanto como barras varredoras que empurram a bola para fora.
* ⚓ **Pêndulos:** Pesos que balançam de um lado para o outro e arremessam a bola caso atinjam o jogador.
* ✈️ **Obstáculos Cruzados:** Elementos rápidos que atravessam o trajeto em linha reta de tempos em tempos (como aviões na Fase 9 e balas perdidas na Fase 10). Emitem um aviso sonoro prévio antes de passar e dão um forte tranco na bola ao encostar, podendo derrubá-la da plataforma.
* 🌩️ **Tempestade com Inundação:** Água sobe continuamente a partir da base do cenário (presente na Fase 9); caso alcance a altura da esfera, força o retorno ao checkpoint e reinicia a subida da água.

### 🗺️ As 10 Fases

As fases são desbloqueadas sequencialmente conforme você completa cada etapa:

| Fase | Nome | Cenário / Tema |
| :---: | :--- | :--- |
| **01** | 🌳 **Amazônia** | Floresta tropical |
| **02** | 🌵 **Caatinga** | Semiárido nordestino |
| **03** | 🌾 **Cerrado** | Savana brasileira |
| **04** | 🐊 **Pantanal** | Planície alagada |
| **05** | 🏝️ **Fernando de Noronha** | Arquipélago e falésias costeiras |
| **06** | 🏜️ **Lençóis Maranhenses** | Dunas de areia e lagoas |
| **07** | 💎 **Gruta do Lago Azul** | Caverna subterrânea |
| **08** | ❄️ **Capital Nacional do Frio** | Urupema (SC) — superfícies geladas e geada |
| **09** | ⛈️ **Terra da Garoa** | São Paulo (SP) — ambiente urbano, tempestade com relâmpagos, tráfego e inundação |
| **10** | 🏖️ **Cidade Maravilhosa** | Rio de Janeiro (RJ) — percurso final com trilha sonora de bossa nova 🎶 |

### ⚙️ Menus e Configurações

* 🏠 **Menu Principal:** Exibe uma demonstração automática das fases ao fundo e oferece acesso a **Continuar** (retoma da maior fase desbloqueada), **Novo jogo** (inicia na Fase 1), **Fases** (seleção de fases liberadas, visualização de recordes e opção para apagar o progresso), **Opções** e **Sair**.
* ⏸️ **Menu de Pausa (`Esc`):** Permite **Continuar**, **Reiniciar fase**, abrir **Opções** ou voltar ao **Menu principal**.
* 🛠️ **Opções:**
  * 🖱️ **Controles:** Ajuste de sensibilidade do mouse (`0.2x` a `4.0x`) e inversão do eixo vertical (`Inverter eixo vertical`).
  * 🔊 **Áudio:** Controles independentes para volume geral, música e efeitos sonoros (incluindo som ambiente e rolamento).
  * 🖥️ **Gráficos:** Alternância de tela cheia, resolução de tela, VSync, sombras e pós-processamento.

## 🛠️ Build

Editor: Unity **6000.6.9f1** com os módulos *Linux Build Support* e *Windows Build Support (Mono)*.

Os perfis ficam em `Assets/Settings/Build Profiles/` (Windows e Linux). Em **File > Build Profiles**, escolha o perfil e clique em **Build**. A lista de cenas é a global (`MainMenu` e `Level_01` a `Level_10`).

## 🎵 Sons

Todos os sons (efeitos, ambiente de cada bioma e música) são gerados por síntese, sem arquivos de terceiros nem licenças. O gerador fica em `Assets/Editor/AudioSynth.*.cs`; para refazer os WAVs, use o menu **Project Roll > Gerar sons** no editor. Os arquivos gerados ficam em `Assets/Resources/Audio` e são versionados, então o build não depende de rodar o gerador. Para trocar um som por outro, basta substituir o WAV mantendo o nome.

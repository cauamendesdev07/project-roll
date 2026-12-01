# 🎮 PROJECT-ROLL

Jogo de plataforma 3D desenvolvido na Unity em que você controla uma esfera por **10 fases inspiradas em biomas e cidades do Brasil** 🇧🇷, superando obstáculos físicos, plataformas dinâmicas e perigos ambientais até alcançar a linha de chegada de cada percurso!

<p align="center"> <img width="940" height="505" alt="image" src="https://github.com/user-attachments/assets/280c583e-3f84-41f8-bc3d-0b17a4dc0feb" /> <img width="941" height="500" alt="image" src="https://github.com/user-attachments/assets/b4cee54b-6663-450c-87bc-d6232f0d9220" /> </p>

---

## Desenvolvimento

Tudo o que você precisa saber para abrir, entender e evoluir o projeto.

### Stack e dependências

| Item | Versão / Detalhe |
| :--- | :--- |
| **Engine** | Unity `6000.6.9f1` |
| **Renderização** | Universal Render Pipeline (URP) `17.6.0` |
| **Entrada** | Input System `1.20.1` (mapa em `InputSystem_Actions.inputactions`) |
| **Interface** | uGUI `2.6.0` |
| **Linguagem** | C# |
| **IDEs compatíveis** | Visual Studio (workload *Game development with Unity*), Rider e VS Code |

As dependências ficam em `Packages/manifest.json`, e as versões resolvidas em `Packages/packages-lock.json`.

### 🚀 Rodando o projeto em modo de desenvolvimento

1. Instale o **Unity Hub** e o editor **6000.6.9f1** com os módulos *Linux Build Support* e *Windows Build Support (Mono)*.
2. Baixe o projeto por Download ZIP
3. No Unity Hub, vá na aba de Projetos
4. Escolha a opção "Adicionar projeto do disco" e selecione o ZIP baixado.

### 🧩 Componentes de gameplay

Cada elemento das fases é um componente independente, configurado por campos serializados no Inspector. Isso permite montar e ajustar fases sem escrever código novo.

| Componente | Função | Parâmetros principais |
| :--- | :--- | :--- |
| `PlayerController` | Movimento e pulo da bola | `jumpForce` |
| `MovingPlatform` | Plataforma que vai e volta | `offset`, `period`, `phase`, `pauseFraction` |
| `Spinner` | Barras giratórias e varredores | `degreesPerSecond` |
| `CrumblingPlatform` | Desmorona após ser pisada | `delay`, `respawnTime` |
| `BlinkingPlatform` | Alterna entre sólida e intangível | `period`, `onFraction`, `phase`, `ghostMaterial` |
| `IceSurface` | Reduz a tração da bola | `accelerationMultiplier` |
| `ConveyorBelt` | Esteira que empurra a bola | `speed` |
| `BouncePad` | Trampolim | `launchSpeed` |
| `WindArea` | Zona de vento com rajadas | `windVelocity`, `gust`, `gustPeriod` |
| `Pendulum` | Pêndulo perigoso | `amplitude`, `period`, `phase`, `swingAxis` |
| `RisingHazard` | Perigo que sobe com o tempo (lava) | `player`, `riseSpeed`, `maxHeight`, `startDelay` |
| `MidCheckpoint` | Checkpoint intermediário | `activeMaterial` |

Os parâmetros `period` e `phase` são usados por vários componentes para sincronizar o ritmo das plataformas, o que é essencial nas fases de tempo.

### ⚖️ Física da bola e calibração

O design das fases parte dos valores de física da bola, que também alimentam o validador de fases:

| Parâmetro | Valor |
| :--- | :--- |
| Velocidade máxima | `8 m/s` |
| Aceleração | `15 m/s²` |
| Gravidade | `9,81 m/s²` |
| Amortecimento linear (*linear damping*) | `0,5` |
| Tempo de voo de um pulo | cerca de `2 s` |

O tempo de voo é a referência para o ritmo das plataformas piscantes e das ondas de plataformas. Por exemplo, na Fase 7 cada plataforma da onda atrasa pouco mais de 1 s em relação à anterior, de modo que a bola chegue na janela em que a próxima está acesa.

### 🏗️ Geração e validação de fases

As fases 6 a 10 foram montadas por código, pelo script de editor `LevelsBuilder` (`Assets/Editor`), usando funções auxiliares curtas para cada tipo de elemento (plataforma estática, móvel, que desmorona, que pisca, gelo, esteira, trampolim, checkpoint, plataforma falsa, vento, pêndulo, lava etc.). O script gera a base de jogabilidade em blocos, sem cenário.

Para cada fase, o `LevelsBuilder`:

- 🧱 copia a cena `Level_05` como ponto de partida, mantém câmera, luz, jogador, início e chegada e recria o restante;
- 🎨 cria ou atualiza os materiais URP/Lit usados pelas plataformas e obstáculos, incluindo uma textura de esteira gerada proceduralmente e um material de física sem atrito para o gelo;
- 📋 adiciona `Level_06` a `Level_10` às configurações de build, depois da `Level_05`;
- 🧮 **valida a jogabilidade** de cada percurso antes de salvar.

**Como funciona a validação:** o percurso é tratado como uma sequência de nós (plataformas). Para cada par de nós consecutivos, o script simula passo a passo a física da bola (gravidade, amortecimento, aceleração e velocidade máxima), com ou sem corrida de impulso, e calcula o alcance horizontal do pulo até a altura da plataforma seguinte. A razão entre a distância do vão e esse alcance mede a dificuldade do salto:

- plataformas móveis são amostradas em várias posições do trajeto;
- o limite aceito é de `0,8` nas fases 6 a 9 e `0,92` na Fase 10, que é propositalmente mais difícil;
- saltos acima do limite aparecem marcados no relatório com `<-- !!!`;
- plataformas móveis cuja aceleração de pico passa de `12,5 m/s²` geram aviso, já que a bola só consegue acompanhar até `15 m/s²`.

O relatório de cada fase é devolvido ao final da geração, indicando quantos nós foram criados e quantos problemas foram encontrados.

### 📁 Estrutura do projeto

```
Assets/
├── Art/                  # arte e modelos
├── Audio/
├── Editor/               # geradores de som e de fases (LevelsBuilder)
├── Materials/            # materiais das plataformas e obstáculos
├── Resources/Audio/      # WAVs gerados por síntese (versionados)
├── Scenes/               # MainMenu e Level_01 a Level_10
└── Settings/
    └── Build Profiles/   # perfis de build (Windows e Linux)
Packages/
├── manifest.json         # dependências do projeto
└── packages-lock.json    # versões resolvidas
```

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

---

## Integrantes
- Cauã Mendes
- Emanuelly Gomes
- Gabriel Frasão
- Stephany França

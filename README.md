# Helldiver Survivor — Pro Player do Humor 🎮

Jogo de sobrevivência no navegador, feito para celular e PC. Você é o Gordinho: desça no planeta, destrua os ninhos, colete amostras, monte sua build e extraia antes que a horda te engula — pela democracia gerenciada e pelo humor.

## Como jogar

Abra o `index.html` no navegador (ou o link do GitHub Pages, quando publicado). No celular, use o joystick virtual e os botões de estratagema; no PC, WASD/setas e as teclas de estratagema mostradas na tela.

- **Objetivo:** destruir os ninhos, coletar amostras e chamar a extração
- **Armas:** Liberator, Breaker, Tesla e Lança-Granadas, com cards de level-up
- **Estratagemas:** Ataque Aéreo, Sentinela, Minas e Orbital
- **Meta progressão:** amostras viram saldo permanente para melhorias entre partidas
- **Planetas:** Veridiana Prime, Rubra Desolata (vermelho, estilo Marte) e Glaciem Eterna (congelado), desbloqueados a cada extração
- **Dificuldades:** Normal, Difícil e Inferno Democrático, com bônus de amostras nos modos mais puxados

## Histórico de versões

- **v0.1** — jogo original
- **v0.2** — Arena Expandida (arena maior, câmera e minimapa)
- **v0.3** — Arsenal & Builds (armas novas, ninhos, suprimentos)
- **v0.4** — correção da tela cortada no celular
- **v0.5** — pacote de melhorias + meta progressão (inimigos novos, Rei dos Insetos, recordes, loja de melhorias)
- **v0.6** — visual guerra espacial sombria com neon amarelo
- **v0.7** — sprites exclusivos gerados com IA
- **v0.8** — custos da meta progressão, imagens das armas no level-up e barra de vida visível
- **v0.9** — som completo: tiros por arma, insetos, explosões, trilha dinâmica e volume
- **v0.10** — botão de sair, cards compactos, correção do layout dos estratagemas e seletor de dificuldade
- **v0.11** — correção das imagens das armas no HTML baixado e animação de extração com nave de resgate
- **v0.12** — Novos Planetas: Rubra Desolata e Glaciem Eterna desbloqueáveis após extrações

## Estrutura

- `index.html` — o jogo inteiro (HTML, CSS e JavaScript)
- `assets/` — sprites do soldado, insetos, Rei, props e armas
- **v0.13 — Biodiversidade & Objetivos:** fauna e boss próprios por planeta, objetivo de destruir os 6 ninhos (boss no 3º), fase de 5 minutos, itens de personagem no level-up, armas diferenciadas e tela inicial nova com logo oficial.
- **v0.14 — Boss Final & Torretas:** fase de 10 minutos, uma vida por run, mapa dobrado, ninhos aleatórios com HP em dobro, mini-boss, boss final gigante com fases e tempo extra, torretas ativáveis, nível de ameaça, evoluções de arma, reroll/banish, sinergias, amostras raras, elite nomeado, objetivo secundário, inseto dourado, menu tradicional, estatísticas de fim de partida e opção de jogar em paisagem.
- **v0.21.3 — Arsenal, Meta de Armas, 3+3 Slots & Poderes por Abates:** versão completa com correções de abertura e de navegação do menu no celular.
- **v0.21.4 — Tela limpa na gameplay:** barra superior recolhe durante a missão, HUD mínimo translúcido e arena em tela cheia.
- **v0.21.5 — Level-up sem barra no caminho:** barra superior só no menu e na pausa; level-up e telas de fim em tela cheia.
- **v0.21.6 — Botões de estratagema de verdade:** D-pad de setas removido; grade 2x2 com artes exclusivas e toque direto.
- **v0.22.0 — Zoom & Balanceamento:** 3 distâncias de câmera, hierarquia de armas (Carabina inicial mais fraca; Joker e Martelo lendários no topo da meta) e economia de meta para ~25–30 runs.
- **v0.22.1 — Sniper & Estratagemas em Progressão:** Liberator vira sniper (arte e tiro próprios); Aéreo desbloqueado com cooldown alto inicial e Minas/Sentinela/Orbital desbloqueáveis na meta, com espetáculo visual em cada estratagema.
- **v0.23.0 — Nova Tela Inicial:** menu padronizado estilo survivors, seleção de planeta em carrossel com artes próprias, briefing cinematográfico pré-missão, botão de Novidades e opção de zerar a campanha.
- **v0.24.0 (TESTE) — Vista 3/4 Cartoon:** herói e inimigos de corpo inteiro em 3/4 estilo Vampire Survivors, com movimentação fluida procedural.
- **v0.24.1 — Herói & Horda Animados:** ciclos de caminhada desenhados de 6 quadros para o soldado e todos os insetos/bosses.
- **v0.25.0 — Colisão Justa & Bosses Ferozes:** herói com modelo único, torretas do mapa maiores, colisões proporcionais aos sprites 3/4, mini-boss e boss final mais agressivos e rápidos.
- **v0.26.0 — Mais Leve, Mais Fluido:** otimização de desempenho (arquivo menor, culling, pool de profundidade, embaralhamento justo).
- **v0.27.0 — Áudio Dinâmico, Luz & QoL:** áudio dinâmico, gráficos Alto/Leve, pausa automática, dicas de sinergia e indicadores de borda.
- **v0.28.0 — Planetas & Arte Épica:** arenas pintadas por planeta, conversão visual completa para o estilo épico, mini-boss e boss final mais rápidos.
- **v0.29.0 — O Grande Update:** Neo-Cidadela 07 (robôs e mini fábricas), nave épica, morte animada, soldado v3, efeitos por nível, sinergias consertadas, campanha encadeada, gamepad, game over novo, HUD limpo e pausa em paisagem corrigida.
- **v0.29.1 — Áudio Sóbrio & Tenso:** trilha cinematográfica tensa e SFX pesados, sem clima de fliperama.
- **v0.29.2 — Correções e Presença:** sprite padronizado, nave corrigida, campanha encadeada corrigida, logo novo, botão Jogar, bosses com presença, estratagemas inteligentes sem fogo amigo e FX de armas por nível reforçados.
- **v0.29.3 — Níveis de Arma Inconfundíveis:** escada de cores por nível, saltos visuais nos marcos e cerimônia de level-up de arma.
- **v0.29.4 — Estabilidade e Desempenho:** loop protegido de erros, HUD com cache, gradientes pré-renderizados.
- **v0.30.0 — O Grande Upgrade:** meta em 3 departamentos, 4 armas novas, marcos de escolha Nv3/Nv6, tags de classe, acessórios e barra de HP acima do personagem.
- **v0.31.0 — Controles & Chefões:** joystick flutuante com follow e opções; mini-boss e boss final com fases, telegrafias, ponto fraco, stagger e identidade por planeta.
- v0.32.0 — O Novo Soldado: mapa expandido, apresentação PC, animação do Martelo, inimigos vivos, soldado com capa, extração com risco, relíquias, Ascensão e Códex & Feitos.
- v0.32.3 — Caixas & Altar: base otimizada v0.32.2, telas cerimoniais das caixas raras, altar/cristais em sprite épico, capa removida.
- v0.32.4 — Fluidez & Rank: extracao compacta, animacoes fluidas, bugs mobile, boss final metade da vida, rank pronto no cliente.
- v0.32.5 — Arsenal & Rank Online: Incinerador novo, armas com arte nova, rank online e contador de acessos.
- v0.32.6 — Requisicao Militar & Controles na Pausa: controles na pausa, itens raros, dano formatado, aleatoriedade, level up novo.
- v0.33.0 — Armaduras & Nanitas: rank unificado, armaduras por cor, itens novos, revisao grafica, level up, chama, crateras, soldado fluido.
- v0.33.1 — Soldado 8 vias: sem fantasma, bosses fluidos, armaduras com detalhes pretos, Nanitas/Soro visiveis.
- v0.34.0 — Fase 0 itens VS: passivos Nv1-5, receita visivel, Carabina de Assalto, codex de receitas.
- v0.35.0 — Fase 1 itens VS: 4+4, Nanitas/Drones arma, sinergias fundidas, tags aposentadas.
- v0.35.1 — Arte e efeitos Nanitas/Drones no padrao epico.
- v0.36.0 — Cards verticais de Requisicao Militar cabendo na tela.
- v0.37.0 — Fases 2+3+4 itens: eixos novos, Ordens de Risco, unioes, codex completo.
- v0.38.0 — Estratagemas Ultimate, tela de fim de campanha, Martelo melhorado com cratera de 4s, Soro Vampirico equilibrado.
- v0.38.1 — Correcao do teto anti-fraude de amostras do rank (escala por planeta/dificuldade/Ascensao/Sorte e bonus de risco).
- v0.38.2 — Correcao da Sentinela: troca de alvo, tiro reto poderoso em area, arte e efeitos dignos.
- v0.39.0 — Arco Tesla fractal, correcoes da auditoria de itens e Soro Vampirico.
- v0.40.0 — Idle organico do soldado, mini-boss e boss final (estudo de idle indie, deformacao continua, micro-acoes).
- v0.40.1 — Idle leve: performance de volta (cache de frames do idle, sem deformar malha todo frame).
- v0.41.0 — Virada hibrida: flip seco sem efeito papel, inclinacao, dip de peso, poeira e arma atrasada (soldado e bosses).
- v0.42.0 — Soldado em 16 direcoes pre-renderizadas: giro de verdade sem efeito papel, idle/andar/atirar direcionais.
- v0.43.0 — Chefões em 16 direções pré-renderizadas: mini-boss e boss final de cada fase girando de verdade, sem efeito papel.

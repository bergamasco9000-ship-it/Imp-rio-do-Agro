# PROJETO — Jogo de Máfia em Pixel Art (nome a definir)

> Anotações de tudo que o dono decidiu nas conversas. Quando ele disser **"começe"**, seguir este documento.
> Jogo **NOVO e SEPARADO** do Império do Agro (repositório e site Netlify próprios — pedir confirmação antes de criar).

---

## 0. Decisões já tomadas
- Jogo livre, **sem história/roteiro**: começa do zero e evolui aos poucos no crime.
- Inspiração de mecânica: **Pixel Gangsters (Steam, gerenciamento de máfia)** + sistema de **procurado/disfarce estilo GTA 6** adaptado ao celular. Não copiar nome, personagens, arte ou mapa de nenhum jogo.
- **Mistura**: mundo aberto (você anda, dirige, atira) + império que funciona sozinho + **relatório/jornal semanal**.
- **Com armas** (óbvio).
- **Arte bonita e detalhada** — nada de "quadradão com poucos pixels".
- **Controle dos capangas** (esquadrão, ordens à distância, assumir o capanga).
- **Máfia de verdade**: proteção/extorsão de lojas, suborno de lojas, taxa semanal/mensal, defender quem paga.
- **IA das pessoas REALISTA** em tudo (ver seção 9).
- Celular deitado, PWA, HTML único + canvas 2D (mesma tecnologia do Império do Agro).
- Marcas reais → paródia. Pessoas reais → nunca. Droga com nome fictício ("Pó"). Textos em pt-BR.

## Pendentes (perguntar ao dono)
1. Nome do jogo (sugestões: El Patrón, Império do Crime, Chefão, Cartel Pixel, Família).
2. Autorização para criar repositório novo no GitHub (privado) + site novo no Netlify.
3. Fazer primeiro a **tela de amostra da arte** para aprovação.
4. Velocidade do tempo (proposta: 1 dia = 4 min).
5. Morte de capanga permanente ou só hospital? (proposta: permanente, com hospital se socorrido a tempo)
6. Cidade brasileira inventada (proposta atual) — confirmar.
7. Modo infinito depois de dominar tudo.

---

## 1. Visual
- Personagens maiores e detalhados (bem mais que o `drawHuman` do Agro): rosto, cabelo, roupa com dobra/sombra, acessórios (corrente, tatuagem). **Toda roupa/boné/óculos aparece no boneco** (essencial pro disfarce).
- Animações: andar, correr, atirar, recarregar, entrar/sair do carro, cair, abaixar na cobertura, render-se.
- Cidade viva: pedestres, ônibus, feira, cachorros, varal, pichação, fios nos postes, lixo, bares com mesas na calçada.
- Ciclo dia/noite com escuridão real, luz de poste, faróis, neon, giroflex refletindo nas paredes.
- Clima: chuva com poças, neblina de manhã.
- Efeitos: clarão do tiro, cápsula, faísca, fumaça, vidro quebrando, sangue discreto.

## 2. Mapa (cidade brasileira inventada, grande, tudo interativo)
10–15 bairros emendados, com ruas, rodovia, rio, selva, litoral. Áreas abrem conforme o nível.
- **Morro Verde** (INÍCIO), **Vila Operária**, **Centro** (delegacia, prefeitura, fórum, mercado), **Jardins** (ricos, boate, cassino, banco, mansões), **Distrito Industrial** (galpões, "Turco" das armas), **Rodovia** (postos/blitz), **Fronteira** (muambeiro, país vizinho), **Porto** (navios → mundo), **Selva** (plantação), **Serra** (laboratório), **Pista clandestina** (avião).
- Cada bairro: dono, Calor (0–100), riqueza, imóveis à venda, lojas.
- Interagível: carros (roubar; cor, placa, velocidade), lojas (roupa, arma, mercado, oficina de pintura/placa, concessionária, celular pré-pago), casas/prédios, bares/boates, pedestres, orelhão, lixeiras/mato/becos, delegacia, hospital, porto/pista/fronteira.

## 3. Início e progressão
- Começa no Morro Verde: R$ 500, 2 capangas, barraco-esconderijo.
- Primeiro dinheiro: comprar muamba barata na fronteira e revender no morro; pequenos serviços no bar.
- Níveis: 1 Aviãozinho → 2 Muambeiro (Fronteira) → 3 Contrabandista (Distrito Industrial) → 4 Chefe de Boca (Selva, produção) → 5 Barão (Serra, Pista) → 6 El Patrón (Porto, mundo).
- Sobe com XP + dinheiro + **Respeito**.

## 4. Tempo
- Tempo real (proposta 1 dia = 4 min). Dia/noite.
- **Relatório + Jornal semanal**: entradas/saídas, cargas chegadas/apreendidas, presos, bairros ganhos/perdidos, notícias.

## 5. Contrabando
1. Comprar (fronteira) ou produzir (Selva → Serra).
2. Guardar em esconderijos (espaço + segurança; batida leva tudo).
3. Transportar: você dirige ou manda capanga. Veículos: mochila 10, moto 30, fusca fundo falso 80, caminhão de banana 300, avião 500 (Pista), container 3000 (Porto).
4. Vender: bocas (pouco, contínuo) ou compradores grandes com pedidos.
5. Exportar (fim de jogo): mapa-múndi, carga leva 1–3 semanas; preços variam por país e por semana. Países: Paraguai/Bolívia → Argentina/Venezuela → México/EUA → Espanha/Holanda/Itália → Rússia/Japão/Austrália.
- Postos/blitz na estrada: passar quieto / subornar / fugir / voltar.

## 6. Dinheiro sujo × limpo
- Crime gera sujo (paga só coisas do crime). Limpo compra imóveis, mansão, carros.
- Lavagem por fachadas (lava-jato, padaria, posto, boate, cassino, construtora, lojas subornadas) — cada uma lava X/semana.
- Muito dinheiro sujo guardado chama polícia.

## 7. Polícia — sistema PROCURADO (estilo GTA 6 adaptado)
- Polícia tem uma **DESCRIÇÃO** sua (camisa, boné, carro, placa parcial, rosto), só do que foi visto.
- Cartaz "Procurado" na tela com ✅/⚠️/❌ por item.
- **Testemunhas** ligam pra polícia; dá pra pagar/assustar antes.
- **Área de busca** (círculo vermelho); policiais com **cone de visão** e **barra de suspeita** (enche mais rápido quanto mais itens batem).
- Sumir: trocar roupa (loja, casa, esconderijo, varal), boné/óculos/peruca/capuz (roda de disfarce, 2s parado), trocar carro ou pintar/trocar placa na oficina, esconder (casa, bar, igreja, lixeira, mato, multidão), andar normal, subornar, esperar fora da área. Descrição dura dias se não trocar o visual.
- Estrelas: 1 guarda a pé → 2 viaturas → 3 bloqueios e tiros → 4 helicóptero → 5 tropa especial.
- Calor por bairro (sobe com crime/apreensão, desce com suborno, quietude, caridade). Mesada pra delegado, vereador, juiz, prefeito.
- Capangas também ficam "queimados" e precisam de disfarce.
- Prisão: perde parte do que tem, advogado reduz tempo.

## 8. Combate e armas
- Faca, taco (silencioso), revólver .38, pistola 9mm, escopeta, submetralhadora, fuzil, granada, molotov.
- Mira automática no mais próximo; deslizar troca alvo. Munição, recarga, cobertura, colete, vida.
- Caiu → hospital (paga) ou cadeia.
- Tiro faz barulho (atrai testemunhas/polícia); faca/silenciador não.
- Vendedor de armas: "Turco" (Distrito Industrial). Melhorias: silenciador, mira, pente.

## 9. IA REALISTA (prioridade do dono)
Princípio: **ninguém é onisciente nem trapaceia** — todo mundo só sabe o que viu, ouviu ou ficou sabendo, e age conforme personalidade, rotina e interesse.

**Percepção (vale para todos)**
- Visão em cone, alcance menor à noite/chuva/escuro, bloqueada por paredes e carros.
- Audição: tiro, grito, batida, alarme — com alcance e abafado por paredes.
- Atenção: quem está distraído (celular, conversa, trabalhando) demora a notar.

**Pedestres**
- Rotina diária conforme profissão: casa → trabalho → almoço → bar/igreja/feira → casa; fim de semana diferente.
- Reação gradual: estranhar → olhar → medo → fugir/esconder/abaixar/correr pra dentro; alguns filmam no celular, outros ligam pra polícia; valentes podem reagir ou ajudar a vítima.
- Pânico se espalha pela multidão; rua esvazia depois de tiroteio e volta aos poucos.
- **Testemunha com memória imperfeita**: lembra parte dos detalhes, pode errar cor/modelo, memória enfraquece com o tempo; descrição dada depende do que realmente viu.
- Opinião por bairro sobre você (medo/respeito/gratidão/ódio) decide se dedura, se esconde você ou se fica calado.
- Reconhecem você se você é famoso no bairro.

**Trânsito**
- Respeitam semáforo e faixa, buzinam, desviam, freiam, batem; motorista ameaçado sai do carro ou acelera; acidentes geram curiosos e polícia.

**Polícia**
- Patrulhas com rotas e turnos; só age sobre o que viu ou recebeu por denúncia.
- Rádio com atraso; vai ao último local visto; busca setor por setor; pede reforço; monta cerco e bloqueio; flanqueia; usa cobertura; recarrega; evita acertar civis.
- Abordagem progressiva em níveis baixos: mandar parar → render → algemar; só atira se ameaçada (a partir de 3 estrelas, mais agressiva).
- **Investigação acumulativa**: provas (denúncias, capangas presos que falam, cargas apreendidas) levam a **operações planejadas** contra esconderijos reais.
- Policiais com personalidade: honesto, corrupto, ganancioso, medroso; delegado novo pode recusar suborno.

**Capangas**
- Personalidade: coragem, disciplina, ganância, ambição, lealdade.
- Combate: usam cobertura, flanqueiam, recarregam, **moral** (fogem se estiver perdendo, se o chefe cai ou amigo morre), socorrem companheiro.
- Memória de como você os trata (salário, elogio, castigo, abandono); lealdade contagia entre amigos; vingança se amigo morre.
- Necessidades: salário em dia, descanso, família. Preso pode falar (dependendo da lealdade e do advogado).
- Gerente ambicioso pode tramar contra você; conselheiro avisa sinais de traição.

**Donos de loja**
- Personalidade (medroso, teimoso, esperto, valente); lembram promessas cumpridas e quebradas; conversam com vizinhos (fama se espalha na rua); comparam quem protege melhor (você ou rival); podem se juntar e denunciar.

**Rivais**
- Seguem a mesma economia e regras do jogador (sem dinheiro do nada).
- Espionam, atacam ponto fraco, retaliam na proporção, negociam conforme força relativa, fazem e quebram alianças.

**Técnico (pra rodar no celular)**
- IA completa perto do jogador; longe, simulação simplificada (rotinas/resultados calculados por bairro). Pessoas "lembradas" persistem no save.

## 10. Capangas — controle
1. **Esquadrão**: até 4 te seguem a pé/carro. Botões: Seguir, Ficar, Atacar (tocar alvo), Proteger (carro/loja/pessoa), Recuar.
2. **Ordens à distância** (celular do jogo): tocar no mapa → levar carga, cobrar loja, proteger bairro, seguir alguém, queimar carro rival. Ícone + rosto no mapa.
3. **Assumir**: trocar e jogar com qualquer capanga.
- Equipar cada um: arma, roupa, carro, colete.
- Atributos: Força, Lábia, Volante, Cabeça, Lealdade. Sobem de nível, pedem aumento, podem ser presos ou morrer.
- Recrutar em bares/boates; nomes e apelidos brasileiros ("Tico Faca", "Neguinho do Pneu").
- Tarefas automáticas: contrabandear, vender, proteger, atacar, subornar, produzir, espionar, recrutar, cobrar, descansar.

## 11. Máfia — proteção e suborno de lojas
- Cada loja tem dono com nome, rosto e personalidade.
- **Oferecer proteção** com taxa **semanal ou mensal** (valor escolhido; alto = reclama/atrasa/dedura).
- **Ameaçar** (paga rápido, mas pode chamar polícia ou rival).
- **Subornar/comprar o dono** → loja vira: esconderijo, lavagem, olheiro ou ponto de venda.
- **Queimar a loja** (medo no bairro, Calor alto).
- **Cumprir o acordo**: evento "Atacaram a Padaria do Seu Manoel!" → ir defender; senão o dono para de pagar e o bairro perde confiança.
- **Cobrança**: alguém tem que ir buscar no dia; cobrador ganancioso pode desviar.
- Comércios: padaria, açougue, mercadinho, farmácia, oficina, posto, bar, boate, cassino, barbearia, loja de roupa, concessionária, feirantes, vans.

## 12. Estrutura da máfia
- Chefão (você) → Conselheiro → Gerentes de bairro → Soldados, Cobradores, Motoristas, Olheiros.
- Gerente cuida do bairro sozinho; ambicioso pode querer seu lugar.
- **Respeito**: sobe cumprindo acordos e vencendo; facilita proteção e lealdade.
- Famílias rivais (ex.: "Os Brutos" violentos, "Família Moretti" suborno/política, "Comando Leste" traiçoeiros): reuniões, trégua, aliança, divisão de rota, traição, compra do rival.

## 13. Família
- Casa: barraco → casa → mansão (decorar). Namoro, casamento, filhos que crescem.
- Pedidos da família; família feliz = bônus de lealdade e menos Calor.
- Filho adulto vira capanga especial (lealdade máxima) ou herdeiro.
- Rivais/polícia podem pressionar a família → colocar segurança.

## 14. Anti-repetição
- Eventos semanais (comprador italiano, delegado novo, enchente fecha rodovia, capanga quer sair...).
- Preços variando por semana/país; metas e conquistas; conteúdo novo a cada nível; rivais evoluindo; IA realista gerando situações diferentes.

## 15. Tela e controles (celular deitado)
- Esquerda: direcional (andar/dirigir). Direita: Usar/Entrar, Correr, Atirar, Recarregar, Cobertura, 👕 Disfarce (roda), 📱 Celular (ordens, mapa, mundo).
- Topo: 💵 sujo | 💰 limpo | 🔥 Calor | ⭐ Respeito/nível | 📅 dia/semana | estrelas de procurado.
- Mini-mapa com círculo da polícia.
- Telas: Mapa, Capangas, Esconderijos/Estoque, Negócios/Lojas, Mundo, Casa/Família, Relatório/Jornal.

## 16. Plano de construção
0. Criar repositório + site Netlify (com permissão) e estrutura igual ao Agro (`codigo/g_*.js`, `build.sh`, PWA, `sw.js`).
1. **Tela de amostra da arte** → aprovação.
2. V1: 3 bairros, andar, dirigir, roubar carro, armas, pedestres com IA realista, polícia com descrição/disfarce/área de busca.
3. V2: proteção de lojas, suborno, cobrança, defesa das lojas.
4. V3: capangas (esquadrão, ordens, assumir) + gerentes.
5. V4: contrabando, esconderijos, dinheiro sujo/limpo, rivais, território, relatório semanal.
6. V5: mapa completo, exportação mundial, família, eventos.

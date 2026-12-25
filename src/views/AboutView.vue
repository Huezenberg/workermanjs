<script setup>
import QnaItem from "../components/lo/QnaItem.vue";
import LinkToNode from "../components/lo/LinkToNode.vue";
</script>

<template>
  
  <!--<NodeMapTest />-->

  <div class="about">
    <h2>Perguntas e respostas</h2>
    <QnaItem>
      <template #q>
        Para que serve este projeto?
      </template>
      Otimize o seu <a href="https://discord.gg/xs6Bf9w5">#worker-empire</a> para trazer mais prata.
    </QnaItem>

    <QnaItem>
      <template #q>
        Como usar?
      </template>
      Primeiro, vá em <strong>Configurações</strong> e escolha o servidor e o imposto. Depois, há dois caminhos:
      <ul>
        <li>Rápido e simples: só olhe a página <strong>Nodes</strong>. Os nodes do topo são bons, os do fim são ruins. Use essa página se você está começando.</li>
        <li>
          Do seu jeito e com detalhes: vá ao <strong>Início</strong>, escolha uma cidade no mapa, contrate um trabalhador, envie para o node com a maior eficiência e repita (OU escolha um node no mapa e use <strong>contratar+enviar</strong>, que faz tudo com um botão). Use o Início para melhorar ou refazer um império que já existe (o painel Império, no canto superior esquerdo, tem números úteis).
        </li>
      </ul>
    </QnaItem>
    
    <QnaItem>
      <template #q>
        Tem vídeo ou guia?
      </template>
      <a href="https://youtu.be/EknUHU1Lvq0">Preparação e uso</a>, de Yura, e <a href="https://youtu.be/sEHK7cX4SIE">vídeo dos melhores trabalhadores</a>, de Summer
    </QnaItem>

    <QnaItem>
      <template #q>
        Como apoiar o projeto?
      </template>
      <a href="https://www.buymeacoffee.com/shrddr">buymeacoffee</a>
    </QnaItem>

    <QnaItem>
      <template #q>
        Como faço um império para culinária/alquimia?
      </template>
      A única diferença é não descontar imposto dos materiais de culinária/alquimia (marque <strong class="notranslate">Guardar</strong> em Configurações). Você ainda vai receber sugestões de nodes que não têm nada a ver com culinária/alquimia. Venda o que vier deles e use a prata para comprar o que precisa. Para evitar um item de vez, vá em Configurações e ponha 0 no <strong class="notranslate">preço personalizado</strong>.
    </QnaItem>

    <QnaItem>
      <template #q>
        Na janela de enviar trabalhador, o que significa a coluna <strong class="notranslate">+eficiência</strong> e por que ela é quase sempre negativa para mim?
      </template>
      Ela mostra quanto muda a eficiência total (M$/dia/CP) do império depois de começar este trabalho com este trabalhador. Ser negativa é bom: quer dizer que você já tem os melhores nodes, e os que sobraram baixam a eficiência atual. Como você quer gastar todo o CP de qualquer jeito, escolha os menos negativos (= os primeiros da lista).
    </QnaItem>

    <QnaItem>
      <template #q>
        O que é <strong class="notranslate">M$/dia/CP</strong>?
      </template>
      M$ é um milhão de prata. M$/dia é o lucro em prata por dia real. [M$/dia] / CP é o lucro em prata por cada CP gasto. Em todos os casos, quanto maior, melhor.
    </QnaItem>

    <QnaItem>
      <template #q>
        O que é <strong class="notranslate">eficiência</strong>? Por que em <strong class="notranslate">Império > Melhores livres</strong> a última coluna se chama <strong class="notranslate">M$/dia/CP</strong>, mas em <strong class="notranslate">Piores em uso</strong> ela se chama <strong class="notranslate">eficiência</strong>? Por que, depois de pegar o trabalho, a eficiência fica bem menor que o M$/dia/CP prometido em Melhores livres?
      </template>
      Melhores livres não considera as ligações nem as casas compartilhadas.<br/>
      Em Melhores livres, o M$/dia/CP de um node livre é só o M$/dia dividido pelo custo em CP.<br/>
      Por exemplo, a Mineração da Pedreira de Keplan rende 2.8M$/dia e custa só 1CP (inteiro) = 2.8 <strong class="notranslate">M$/dia/CP</strong>.<br/>
      Mas, depois de pegar esse trabalho, ele passa a dividir a ligação do node e as casas da cidade com os outros.<br/>
      1CP do node de Mineração + 0.35CP da ligação dividida + 0.45CP de alojamento e armazém = 1.8CP (fracionado); 2.8M$/dia / 1.8CP = 1.5 <strong class="notranslate">de eficiência</strong>.<br/>
      Por outro lado, pegar esse trabalho reduz o custo dividido em CP dos outros trabalhos de Keplan e aumenta a eficiência deles. É difícil mostrar isso de forma curta em Melhores livres.
    </QnaItem>

    <QnaItem>
      <template #q>
        Olhei a página Nodes há X meses e o melhor trabalhador era Y. Agora mostra Z, por quê?
      </template>
      Porque os preços do mercado central mudam com o tempo.
    </QnaItem>

    <QnaItem>
      <template #q>
        Por que não consigo usar os trabalhadores de Ancado?
      </template>
      É a única cidade do jogo que precisa estar ligada a outra cidade para funcionar direito. O Workerman mantém essa regra. Como você não pode fazer ligações livres, há uma opção na configuração da cidade de Ancado que faz isso por você
    </QnaItem>

    <QnaItem>
      <template #q>
        O que faz a opção <strong class="notranslate">caminhos por wasm</strong>?
      </template>
      É um jeito novo e experimental de ligar os nodes, melhor que o antigo na maioria dos casos.<br/>
      <details><summary>Sem essa opção marcada, vale o jeito antigo, que depende da ordem e tem estes limites:</summary>
        <div style="padding-left: 1em;">
          <QnaItem>
            <template #q>
              Por que as ligações dos nodes são tão ruins? Ao fazer o caminho da cidade <strong class="notranslate">A</strong> 
              até o node <strong class="notranslate">B</strong>, ele ignora que já existe o node <strong class="notranslate">C</strong> no meio do caminho.
            </template>
            As ligações são feitas na mesma ordem em que os trabalhos foram dados. O primeiro trabalhador ainda não sabe dos outros e faz a ligação em linha reta. Cada um dos seguintes vê e usa mais ligações feitas pelos anteriores. Você pode mandar o trabalhador em <strong class="notranslate">B</strong> para o fim da fila reiniciando o trabalho dele no Workerman (aperte <strong class="notranslate">parar</strong> e envie de novo). A ligação dele será feita por último, já conhecendo as anteriores, inclusive a que ativou <strong class="notranslate">C</strong>.
          </QnaItem>
          <QnaItem>
            <template #q>
              Mesmo mudando a ordem dos trabalhos, não consigo o caminho ideal que imaginei.
            </template>
            Casos como estes<br/>
            <img src="/data/images/steiner.png"><br/>
            não são resolvidos da melhor forma pelo jeito antigo: você vai ter B←A→C, A→B→C ou A→C→B, todos com 4 CP.<br/>
            Para ter B e C com 3 CP, marque S como <strong class="notranslate">custo zero (investido para a taxa de drop)</strong>.
          </QnaItem>
        </div>
      </details>
    </QnaItem>

    <QnaItem>
      <template #q>
        Como funciona o bônus do gigante? Não é só a produção média do goblin mais 68.4%?
      </template>
      Não, por causa do arredondamento para baixo, que deixa os gigantes piores que o esperado. Os nodes de baixa produção sofrem mais com isso, porque <code>floor(1*1.684)=1</code>.
      <ul>
        <li>a produção de um item num node segue uma distribuição <a href="https://en.wikipedia.org/wiki/Binomial_distribution">binomial</a> com os parâmetros <i>n</i> (número de sorteios) e <i>p</i> (chance de sucesso do sorteio)</li>
          <ul><li>alguns deles vazaram em algum momento, outros foram deduzidos por observação</li></ul>
        <li>para goblins e humanos, o produto <i>np</i> é diretamente a produção média por ciclo 
          <ul>
            <li>tanto faz se são 10 sorteios com 0.8 de chance ou 100 sorteios com 0.08: a longo prazo, a média será de 8 itens por ciclo</li>
          </ul>
        </li>
        <li>para gigantes, é mais complicado:</li>
        <ul>
          <li>
            <details><summary>monte a distribuição da produção sem gigante e as chances dela (é preciso ter pelo menos uma estimativa de <i>n</i> e <i>p</i>)</summary>
              <img src="/data/images/yields_gob.webp">
            </details>
          </li>
          <li>
            <details><summary>monte a distribuição da produção do gigante com as mesmas observações, mas aumente cada valor inteiro em 68.4%, arredondando para baixo</summary>
              <img src="/data/images/yields_gia.webp">
            </details>
          </li>
          <li>faça a média ponderada para voltar à produção média por ciclo do gigante, que fica abaixo de 1.684<i>np</i>, e o quanto fica abaixo depende de <i>n</i> e <i>p</i></li>
        </ul>
      </ul>
    </QnaItem>

    <QnaItem>
      <template #q>
        O que é a posição dos atributos?
      </template>
      Os atributos do trabalhador têm uma parte inicial (de nascença, sempre igual) e uma parte ganha ao subir de nível (aleatória dentro de um intervalo).<br/>
      Se o intervalo de um atributo por nível é 1.0-2.0, tirar 1.4 é posição 40%, e tirar 1.9 é posição 90%.<br/>
      Posição 50% num trabalhador de nível 3 quer dizer 2 sorteios médios (1.5+1.5=3.0), ou um mínimo e um máximo (1.0+2.0=3.0), ou qualquer combinação que some 3.0.<br/>
      Posição 100% num trabalhador de nível 40 quer dizer 39 sorteios máximos seguidos (2.0*39=78.0).<br/>
      As habilidades de "+atributo por nível" não entram no cálculo da posição, então dá para passar de 100% (com mais de 78.0 ganhos ao subir de nível).
    </QnaItem>

    <QnaItem>
      <template #q>
        De onde vêm os dados de drop e de quando são?
      </template>
      1. Drops sem sorte até o Inverno Sem Fim: de uma fonte anônima da internet, do fim de 2021. Conferi no jogo ~50 dos nodes mais lucrativos e eles bateram, então suponho que o resto esteja certo.<br/>
      2. Drops sem sorte no Inverno Sem Fim: observados perto da metade de 2022.<br/>
      3. Drops com sorte em todas as regiões: observados em junho de 2023.<br/>
      4. Drops da Terra do Amanhecer: observados no verão do hemisfério norte de 2023. Os nodes comuns estão bons, e as escavações são aproximadas, raras demais para ter certeza (veja a <a href="https://discord.com/channels/371035077037129729/404532586246045696/1284834924381212704">tabela</a>).<br/>
      5. Drops de Seul: observados sem muito rigor em setembro de 2024. Na dúvida, usei os valores mais parecidos com os drops de (1).<br/>
      6. Drops de Ulukita: observados em junho de 2025.<br/>
      7. Drops de Edania: observados em agosto de 2025.<br/>
      8. Atualização 31+4: observada em junho de 2026.<br/>
      Fui ajustando tudo isso com o tempo, quando as notas de atualização traziam mudanças, como "produção do node X aumentada em Y%".
    </QnaItem>

    <h2>Dicas e truques</h2>
    <ul style="padding-left: 16px;">
      <li>
        <details><summary>Sempre que vir um triângulo apontando para a direita, clique para abrir</summary>
          quando ele apontar para baixo, clique de novo para fechar
        </details>
      </li>
      <li>Passe também o mouse sobre os <abbr class="tooltip" title="a água é molhada">ℹ</abbr> e outras coisas <abbr class="tooltip" title="a água é azul">com sublinhado pontilhado</abbr> para ver informações úteis</li>
      <li>Gaste um tempo definindo o valor dos itens em <RouterLink to="/settings">Configurações</RouterLink>: ponha o preço <strong class="notranslate">personalizado</strong> acima do mercado para o que falta para você, e reduza o valor dos materiais que não quer</li>
      <li>O painel Início > <strong class="notranslate">Império</strong> tem números úteis. Livre-se dos <strong class="notranslate">Piores em uso</strong> e pegue os <strong class="notranslate">Melhores livres</strong></li>
      <li>Use o botão <strong class="notranslate">otimizar</strong> no editor de um trabalhador ativo para ver quais habilidades buscar para o lucro máximo, e depois <strong class="notranslate">desfazer</strong> para voltar</li>
        <ul>
          <li>se você não está no nível máximo, suba o nível antes com o botão 🠕 para ver as habilidades ideais do fim do jogo, e não só as melhores de agora</li>
          <li>aqui você também pode mudar o tipo de trabalhador (profissional↔artesão ou até goblin↔gigante), e os atributos são recalculados como se ele tivesse subido do zero com os mesmos sorteios</li>
        </ul>
      <li>Se você tem nodes investidos para farmar, marque-os com a opção <strong class="notranslate">ligação com custo zero</strong>. Os nodes próximos ficam mais atraentes</li>
        <ul>
          <li>como nos nodes comuns, a ordem importa. Se as ligações de farm (em laranja) não se encadeiam bem, tente mudar a ordem (ex.: ative Olun antes da Cripta). A ordem aparece no painel <strong class="notranslate">Total de CP</strong> </li>
          <li>se um custo zero se ligar à cidade errada, marque custos zero no meio do caminho que você quer (em geral, 1 na metade já basta)</li>
        </ul>
      <li>Use os botões <strong class="notranslate">importar</strong> e <strong class="notranslate">exportar</strong> em <strong class="notranslate">Lista de cidades e trabalhadores</strong> para:
        <ul>
          <li>comparar impérios diferentes</li>
          <li>voltar a um estado conhecido se algo der errado</li>
          <li>mostrar o seu império para outras pessoas</li>
          <li>pegar os atributos reais dos trabalhadores no seu PC (obrigado, @Aman, @Thell, @Sbreeng, @thirtyeight):</li>
          <ul>
            <li>baixe e instale o <a href="https://www.python.org/">Python</a> 3.9+</li>
            <li>baixe o script <a href="https://pastebin.com/XpbwtqPA">cache2json</a> e rode com o Python</li>
            <li>volte ao Início do Workerman > Lista de cidades e trabalhadores > importe o arquivo json que o script acabou de criar</li>
          </ul>
          <li>se vierem trabalhos errados ou antigos, veja o que o script escreve: ele está usando um arquivo de cache errado ou antigo?</li>
          <li>atenção: se os totais no canto superior direito mostrarem ? depois de importar, você provavelmente passou do limite de alojamento/armazém sem compras. Procure as cidades em vermelho na <strong class="notranslate">Lista de cidades e trabalhadores</strong> e ajuste os números em <strong class="notranslate">configurar > comprados</strong> </li>
          <li>obs.: o script não busca os trabalhos <i>atuais</i>, e sim os do botão "reiniciar trabalho" de cada trabalhador no jogo.</li>
          <ul>
            <li>mesmo com o trabalhador parado, se os botões "reiniciar trabalho" <img src="/data\images\restart.png" class="icon"> e "limpar reinício" <img src="/data\images\clear_restart.png" class="icon"> estão ativos no jogo, o trabalho dele está guardado.</li>
            <li>dois trabalhadores do jogo podem ter o mesmo trabalho guardado (só um trabalha de verdade). o workerman não protege contra isso. não deixe trabalhos soltos: use o botão "limpar reinício" do jogo.</li>
            <li>mesmo depois de demitir/vender o trabalhador no jogo, o trabalho dele continua guardado.</li>
            <li>o único jeito de apagar os trabalhos de trabalhadores demitidos parece ser: apagar o arquivo de cache com o jogo aberto e esperar ele ser refeito (na tela de carregamento).</li>
          </ul>
        </ul>
      </li>
      <li>As cargas de trabalho (e, portanto, os lucros) dependem dos <RouterLink to="/resources">Recursos</RouterLink>. O valor padrão serve bem para os nodes disputados (eles são populares por um motivo, e você provavelmente quer esses também). Mas alguns nodes menos procurados podem render até 2x mais se você digitar os valores reais de recurso.
        <ul>
          <li>Cada barra verde do jogo não é de um node só, e sim de um pedaço de terra (o RegionGroup, grupo de regiões), que pode ter vários nodes. Eles dividem a mesma % de recurso.</li>
          <ul>
            <li>
              <details><summary>As bordas dos grupos de regiões aparecem um pouco no mapa do jogo > visão de recursos, mas algumas pessoas dizem que não veem (deve depender dos gráficos).</summary>
                <img src="/data\images\regiongroup.png">
              </details>
            </li>
          </ul>
          <li>Para ser bem rigoroso, use o modo variável (em <RouterLink to="/resources">Recursos</RouterLink> > Avançado) e anote como os recursos do jogo mudam com o tempo. Quanto mais observações, mais precisão.</li>
          <ul>
            <li>Com recursos variáveis, o lucro por dia usa a chance de alcançar cada faixa de carga de trabalho em cada ciclo. Os detalhes estão na janela de editar trabalhador.</li>
            <li>As cargas no formato ~XXX são a mediana (50% de chance). Servem só de referência e não entram no lucro, que usa todos os dados.</li>
            <li>Você pode usar o recurso variável só em alguns grupos de regiões.</li>
          </ul>
        </ul>
      </li>
      <li>
        Experimente o <a href="https://github.com/Thell/bdo-empire">bdo-empire</a>, que demora um pouco, mas cria um império do zero para a quantidade de CP que você pedir (e o resultado pode ser importado no workerman)
        <ul>
          <li>Ele usa Calpheon como armazém de todos os trabalhadores. Depois de importar, talvez você precise mudar os armazéns (para a sua cidade principal, ou para várias cidades)</li>
        </ul>
      </li>
    </ul>


    <h2>Histórico de mudanças</h2>
    <ul style="padding-left: 16px;">
      <li>Um trabalhador agora só pode ter as habilidades que pode ter no jogo</li>
      <li>[atualização 2026-12-10] simplificação das habilidades dos trabalhadores</li>
      <li>Império > Melhores livres: profundidade ajustável</li>
      <li>usa os preços do arsha.io para os itens que o bdolytics não tem</li>
      <li>[atualização 2026-08-13] Edania parte 2, com 14 nodes</li>
        <ul>
          <li>✓ ligações</li>
          <li>✓ distâncias a pé</li>
          <li>✓ casas</li>
          <li>✓ taxas de drop v7 (ciclos observados: 3990)</li>
        </ul>
      <li>[atualização 2026-07-02] habilidade Econômico refeita</li>
      <li>[atualização 2026-06-04] mudanças nos nodes (taxas de drop v8, com 35k ciclos observados)
      <details><summary>31 novos</summary>
        <LinkToNode :nodeKey="2082"/>,
        <LinkToNode :nodeKey="2081"/>,
        <LinkToNode :nodeKey="2077"/>,
        <LinkToNode :nodeKey="2076"/>,
        <LinkToNode :nodeKey="2075"/>,
        <LinkToNode :nodeKey="2070"/>,
        <LinkToNode :nodeKey="2069"/>,
        <LinkToNode :nodeKey="2066"/>,
        <LinkToNode :nodeKey="2065"/>,
        <LinkToNode :nodeKey="207"/>,
        <LinkToNode :nodeKey="208"/>,
        <LinkToNode :nodeKey="2084"/>,
        <LinkToNode :nodeKey="2083"/>,
        <LinkToNode :nodeKey="2061"/>,
        <LinkToNode :nodeKey="2060"/>,
        <LinkToNode :nodeKey="2078"/>,
        <LinkToNode :nodeKey="2068"/>,
        <LinkToNode :nodeKey="206"/>,
        <LinkToNode :nodeKey="209"/>,
        <LinkToNode :nodeKey="2067"/>,
        <LinkToNode :nodeKey="2080"/>,
        <LinkToNode :nodeKey="2063"/>,
        <LinkToNode :nodeKey="2062"/>,
        <LinkToNode :nodeKey="2059"/>,
        <LinkToNode :nodeKey="2058"/>,
        <LinkToNode :nodeKey="2079"/>,
        <LinkToNode :nodeKey="2074"/>,
        <LinkToNode :nodeKey="2073"/>,
        <LinkToNode :nodeKey="2072"/>,
        <LinkToNode :nodeKey="2071"/>,
        <LinkToNode :nodeKey="2064"/>
      </details> <details><summary>4 mudados</summary>
        <LinkToNode :nodeKey="201"/>,
        <LinkToNode :nodeKey="202"/>,
        <LinkToNode :nodeKey="1675"/>,
        <LinkToNode :nodeKey="1676"/>
      </details> 
      </li>
      <li>[atualização 2026-06-04] custo em CP reduzido em alguns nodes e casas</li>
      <li>o campo de preço segue os passos do mercado central e aceita os sufixos k/m/b</li>
      <li>[atualização 2026-03-26] novo node Órbita Congelada</li>
      <li>[atualização 2026-01-08] as carroças de comércio levam 2x o peso, e o preço por LT caiu 10x</li>
      <li>[atualização 2025-08-28] casas de Edania atualizadas</li>
      <li>[atualização 2025-07-21] nova área de Edania, com 15 nodes</li>
        <ul>
          <li>✓ ligações</li>
          <li>✓ distâncias a pé</li>
          <li>✓ casas</li>
          <li>✓ taxas de drop v7 (ciclos observados: ~2400)</li>
        </ul>
      <li>um jeito rápido e constante de fazer as melhores ligações (sem depender da ordem), de @Thell</li>
      <li>cabeçalhos fixos nas tabelas</li>
      <li>mostra o ícone do produto nos trabalhos de oficina</li>
      <li>[atualização 2025-05-29] agora há 5 carroças de comércio em vez de 1</li>
      <li>[atualização 2025-05-22] Custo em CP das casas reduzido</li>
      <li>[atualização 2025-05-22] Custo em CP dos nodes reduzido</li>
      <li>[atualização 2025-05-22] 12 nodes novos em Ulukita + 4 perto de Keplan</li>
        <ul>
          <li>taxas de drop: v6 (ciclos observados: ~22k)</li>
        </ul>
      <li>Página Nodes > opção <strong class="notranslate">esconder ocupados</strong> </li>
      <li>Em Império > Melhores livres, a lista <strong class="notranslate">Guardar em</strong> tem a opção nova <strong class="notranslate">ignorar o custo do armazém</strong>.</li>
      <li>Em Império > Melhores livres e no painel do node escolhido, a lista <strong class="notranslate">guardar em</strong> tem a opção nova <strong class="notranslate">armazém mais barato 🧊</strong>.</li>
      <ul>
        <li>ela vale para a ação <strong class="notranslate">enviar</strong>, mas fica congelada: é o mais barato neste momento, e não uma promessa de continuar o mais barato depois (com mais trabalhos).</li>
      </ul>
      <li><strong class="notranslate">Configurar cidade > armazém</strong> mostra de onde vem o item ao passar o mouse</li>
      <li>Ctrl+F no <strong class="notranslate">Início</strong> busca itens e nomes de nodes, e Esc tira o destaque. A busca do próprio Chrome continua no F3</li>
      <li>[atualização 2024-11-21] casas de Yukjo com mais alojamento</li>
      <li>os selos de trabalhador não ocupam mais espaço no armazém da cidade</li>
      <li>[atualização 2024-09-12] área de Seul, com 19 nodes</li>
      <li>dá para informar itens pessoais em Muzgar > configurar (não ponha demais, ou aparece <strong class="notranslate">?</strong> nos totais)</li>
      <li>Início > painel do node escolhido > nova seção "contratar+enviar", que sugere a melhor raça</li>
      <li>importar/exportar preços personalizados</li>
      <li>ajustes nas oficinas</li>
      <ul>
        <li>as habilidades de embalagem agora aumentam o lucro (revise a coluna <strong class="notranslate">$/ciclo</strong> em <RouterLink to="/settings">Configurações</RouterLink> > 🏭Configurar oficinas; ela deve precisar ser reduzida se você tinha posto 4x)</li>
        <li>a habilidade nº 1008 (refino) afeta a velocidade ao embalar caixas</li>
        <li>distâncias dentro da cidade para as oficinas (e melhores entre cidades)</li>
        <li>o trabalho de oficina em outra cidade precisa de (e cria) uma ligação</li>
        <li>Início > painel da cidade escolhida tem a seção de oficinas, em ordem de tipo</li>
      </ul>
      <li>corrigido o alojamento que mudava sozinho em "enviar trabalhador" > guardar em outra cidade</li>
      <li>conta de ração em Início > Império > Produção por dia (role para baixo)</li>
      <li>mapa: opção para esconder tudo que está inativo</li>
      <li>se algum trabalho de uma cidade der prejuízo, o custo das casas dela é dividido igualmente entre os trabalhos (e não na proporção)</li>
      <li>permitido usar armazém em Okilua, Asparkan, Velandir e Muzgar (Muzgar também pode ser um pouco ampliada)</li>
      <li>todos os nodes de vestígios dão a mesma quantidade do item 5960</li>
      <li>o saco 1024 agora tem 1x do item 5205, e o saco 1026, 1x do item 5960</li>
      <li>o node 1560 usa os drops com sorte de Cortar Lenha apesar do ícone de Coleta; ajustes em duas taxas de vestígios</li>
      <li>[atualização 2023-05-31] novos drops com sorte (versão atual: 13, a final. a coleta de dados parou)</li>
        <ul>
          <li>todos os nodes do tipo 4 (cultivo de plantas): drops com sorte trocados por 0.3x do item 1024</li>
          <li>todos os nodes do tipo 6 (coleta de plantas): drops com sorte trocados por 0.13x do item 1024</li>
          <li>todos os nodes do tipo 7 (mineração): drops com sorte trocados por 3.5x do item 1025</li>
          <li>todos os nodes do tipo 8 (cortar lenha): drops com sorte trocados por 1x do item 5005, 0.5x 5006, 0.15x 5007, 2.1x 5008, 1x 5011</li>
          <li>todos os nodes do tipo 11 (peixe desidratado): drops com sorte trocados por 0.17x do item 1027, 0.77x 6501</li>
          <li>todos os nodes do tipo 15 (escavação): drops com sorte trocados por 4x do item 1026</li>
          <li>nodes 1675, 1677, 1776: drop sem sorte aumentado para 8 (não está nas notas, talvez tenha mudado antes)</li>
          <li>nodes 1565, 1779: sorte em dobro</li>
        </ul>
      <li>idioma TW</li>
      <li>Página Nodes > filtro por cidade</li>
      <li>[atualização 2024-01-31] área de Ulukita ampliada (ainda com 0 nodes)</li>
      <li>idioma JP</li>
      <li>[atualização 2023-11-08] itens sem valor trocados por minérios em <details><summary>10 nodes de escavação. a produção é aproximada</summary>
        <LinkToNode :nodeKey="144"/>,
        <LinkToNode :nodeKey="480"/>, 
        <LinkToNode :nodeKey="488"/>, 
        <LinkToNode :nodeKey="842"/>, 
        <LinkToNode :nodeKey="902"/>, 
        <LinkToNode :nodeKey="912"/>, 
        <LinkToNode :nodeKey="1220"/>, 
        <LinkToNode :nodeKey="1553"/>, 
        <LinkToNode :nodeKey="1687"/>, 
        <LinkToNode :nodeKey="1688"/>
      </details></li>
        
      <li>[atualização 2023-11-08] mais subprodutos de Cortar Lenha, com multiplicadores fixos, em <details><summary>17 nodes de Cortar Lenha</summary>
        <LinkToNode :nodeKey="142"/>,
        <LinkToNode :nodeKey="167"/>, 
        <LinkToNode :nodeKey="183"/>, 
        <LinkToNode :nodeKey="455"/>, 
        <LinkToNode :nodeKey="464"/>, 
        <LinkToNode :nodeKey="834"/>, 
        <LinkToNode :nodeKey="855"/>, 
        <LinkToNode :nodeKey="905"/>, 
        <LinkToNode :nodeKey="908"/>, 
        <LinkToNode :nodeKey="952"/>, 
        <LinkToNode :nodeKey="1212"/>, 
        <LinkToNode :nodeKey="1215"/>, 
        <LinkToNode :nodeKey="1216"/>, 
        <LinkToNode :nodeKey="1219"/>, 
        <LinkToNode :nodeKey="1777"/>,
        <LinkToNode :nodeKey="1820"/>,
        <LinkToNode :nodeKey="1821"/>
      </details></li>
      <li>[atualização 2023-11-01] mais produção de todos os vestígios</li>
        <ul>
          <li>
            <details><summary>Continente principal: x2</summary>
              <LinkToNode :nodeKey="144"/>,
              <LinkToNode :nodeKey="480"/>, 
              <LinkToNode :nodeKey="488"/>, 
              <LinkToNode :nodeKey="842"/>, 
              <LinkToNode :nodeKey="902"/>, 
              <LinkToNode :nodeKey="912"/>, 
              <LinkToNode :nodeKey="1220"/>, 
              <LinkToNode :nodeKey="1553"/>, 
              <LinkToNode :nodeKey="1637"/>, 
              <LinkToNode :nodeKey="1687"/>, 
              <LinkToNode :nodeKey="1688"/>, 
              <LinkToNode :nodeKey="1709"/>, 
              <LinkToNode :nodeKey="1716"/>, 
              <LinkToNode :nodeKey="1720"/>, 
              <LinkToNode :nodeKey="1770"/>, 
              <LinkToNode :nodeKey="1778"/>
            </details>
          </li>
          <li>
            <details><summary>Terra do Amanhecer: x5</summary>
              <LinkToNode :nodeKey="1807"/>, 
              <LinkToNode :nodeKey="1808"/>, 
              <LinkToNode :nodeKey="1809"/>, 
              <LinkToNode :nodeKey="1823"/>, 
              <LinkToNode :nodeKey="1830"/>
            </details>
          </li>
        </ul>
      <li>[atualização 2023-11-01] mais produção de todas as seivas</li>
        <ul>
          <li>
            <details><summary>Seiva de bordo e de pinheiro: x1.5</summary>
              <LinkToNode :nodeKey="443"/>,
              <LinkToNode :nodeKey="910"/>,
              <LinkToNode :nodeKey="1216"/>,
              <LinkToNode :nodeKey="1685"/>
            </details>
          </li>
          <li>
            <details><summary>Seiva de cedro da neve: x5</summary>
              <LinkToNode :nodeKey="1771"/>,
              <LinkToNode :nodeKey="1780"/>
            </details>
          </li>
          <li>
            <details><summary>Outras seivas: x2</summary>
              <LinkToNode :nodeKey="160"/>,
              <LinkToNode :nodeKey="840"/>,
              <LinkToNode :nodeKey="901"/>,
              <LinkToNode :nodeKey="903"/>,
              <LinkToNode :nodeKey="907"/>,
              <LinkToNode :nodeKey="1212"/>,
              <LinkToNode :nodeKey="1215"/>,
              <LinkToNode :nodeKey="1219"/>,
              <LinkToNode :nodeKey="1502"/>,
              <LinkToNode :nodeKey="1504"/>,
              <LinkToNode :nodeKey="1512"/>,
              <LinkToNode :nodeKey="1516"/>,
              <LinkToNode :nodeKey="1526"/>,
              <LinkToNode :nodeKey="1635"/>,
              <LinkToNode :nodeKey="1638"/>,
              <LinkToNode :nodeKey="1683"/>,
              <LinkToNode :nodeKey="1684"/>,
              <LinkToNode :nodeKey="1686"/>,
              <LinkToNode :nodeKey="1712"/>,
              <LinkToNode :nodeKey="1715"/>,
              <LinkToNode :nodeKey="1560"/>
            </details>
          </li>
        </ul>
      <li>dá para escolher à mão onde guardar a produção (em qualquer nível de trabalhador, para facilitar os testes)</li>
      <li>opção separada do Pacote Econômico, que soma 16 espaços comprados em todas as cidades</li>
      <li>[atualização 2023-08-23] nova área de Ulukita, com 0 nodes</li>
      <li>idioma KR</li>
      <li>[atualização 2023-03-10] produção do item 4206 triplicada em 3 nodes</li>
      <li>configurar casas > os itens ficam na mesma ordem do jogo</li>
      <li>Início > ícone, nível e, se quiser, posição dos atributos do trabalhador (sempre mostrada no editor)</li>
      <li>custo das casas em Império > Melhores livres</li>
      <li>trabalhos em nodes desconhecidos (de evento?) são pulados ao importar, e o trabalhador aparece como parado</li>
      <li>Império > Melhores livres escolhe a melhor raça sozinho</li>
      <li>[atualização 2023-06-05] node 1833</li>
      <li>[atualização 2023-05-31] grande mudança</li>
        <ul>
          <li>nível máximo 40, +2 espaços de habilidade</li>
          <li>humanos ganharam +3 de sorte</li>
          <li>gigantes ganharam +68.4% de produção de <s>todos</s> todos os drops sem sorte, arredondados para baixo</li>
        </ul>
      <li>corrigida a conta de espaços do armazém, que passa a pedir também os itens com sorte + 1 espaço livre</li>
      <li>[atualização 2023-06-14] área da Terra do Amanhecer, com 24 nodes</li>
      <li>no modo escuro, os botões agora são escuros de verdade</li>
      <li>[atualização 2023-05-31] itens de saco com preço calculado automaticamente</li>
        <ul>
          <li>item 1024 = chance igual de 1x qualquer fruta</li>
          <li>item 1025 = chance igual de 1x qualquer gema</li>
          <li>item 1026 = chance igual de 1x qualquer vestígio</li>
          <li>item 1027 = chance igual de 1x qualquer coral</li>
        </ul>
      <li>você não compra mais casas: o melhor alojamento e armazém são escolhidos automaticamente</li>
        <ul>
          <li>veja <strong class="notranslate">configurar</strong> na cidade para saber quais casas comprar</li>
          <li>cuidado para não passar do limite da cidade: os lucros mostram <strong class="notranslate">NaN</strong> e <strong class="notranslate">?</strong>, e a cidade inteira fica vermelha na lista</li>
          <li>para facilitar os testes, trabalhadores parados não ocupam alojamento</li>
        </ul>
      <li>[atualização 2023-05-03] custo de 10 cercas reduzido para 80 CP</li>
      <li>os trabalhos de oficina continuam depois de importar os trabalhadores de novo</li>
        <ul>
          <li>cada casa pode ser ajustada em <RouterLink to="/settings">Configurações</RouterLink> &gt; <strong class="notranslate">Configurar oficinas</strong> e fica guardada fora dos dados dos trabalhadores</li>
          <li>os trabalhos de <strong class="notranslate">🏭Oficina</strong> que já existiam viraram trabalhos do tipo <strong class="notranslate">✍️Personalizado</strong>.</li>
        </ul>
      <li>ao clicar numa cidade ou node, o mapa vai até lá</li>
      <li>removidos 13 nodes que não aparecem no jogo</li>
      <li>lista dos melhores nodes livres no painel Império</li>
      <li>[atualização 2023-02-21] custos em CP dos nodes atualizados</li>
      <li>a eficiência do trabalho agora inclui o alojamento: efic = ganho / (custoDaLigação + custoDoAlojamento)</li>
        <ul>
          <li>o custo do alojamento é dividido na proporção do ganho, como nas ligações</li>
        </ul>
      <li>mais tipos de trabalhador + troca direta entre eles</li>
      <li>dá para marcar uma ligação com custo zero no painel do node (quando investido para a taxa de drop)</li>
      <li>eficiência de cada node pelo fluxo de prata</li>
        <ul>
          <li>ex.: se um node de ligação serve ao mesmo tempo a um trabalho de 4M$/dia e a um de 1M$/dia, eles o dividem em 80/20</li>
        </ul>
      <li>trabalhos de cultivo e de oficina na janela Enviar trabalhador</li>
      <li> ajustes na página /plantzones</li>
      <ul>
          <li>o link do nome do node leva ao lugar dele no mapa (e agora pode ser compartilhado)</li>
          <li>o link do item leva à linha de preço dele nas configurações</li>
          <li>mostra os nomes dos itens, para a busca do navegador funcionar</li>
          <li>escolhe a cidade mais próxima pelo CP, e não pela distância</li>
        </ul>
      <li>removida a Mansão do Leão de Juba Azul</li>
      <li> suporte a ~recursos variáveis</li>
      <li>ao escolher um node, o caminho da ligação fica destacado</li>
      <li>um trabalho novo vai para o fim da fila de ligações</li>
      <li>editor de trabalhador: botão que sugere as melhores habilidades para o trabalho atual</li>
      <li>mapa: cores nas ligações ativas/inativas</li>
      <li>as ligações novas aproveitam mais os caminhos que já existem</li>
      <li>[atualização 2022-10-26] custos em CP das casas atualizados</li>
      <li>botão de desfazer no trabalhador, indicador do efeito da sorte no node</li>
      <li>trabalhador padrão ajustável ao contratar</li>
      <li>janela de enviar trabalhador: mostra os atributos</li>
      <li>editor de trabalhador: com trabalho ativo, mostra a mudança no lucro enquanto você edita</li>
      <li>painel do node: mostra/edita a % de recurso</li>
      <li>o alojamento de Ancado agora precisa de ligação com outra cidade (a mais próxima é escolhida automaticamente)</li>
      <li>nodes 911 a 914 e 1604 (obrigado, @Ayashi)</li>
      <li>resumo do total de itens por dia</li>
      <li>importar/exportar trabalhadores+alojamento em arquivo json</li>
      <li>[atualização 2022-09-21] distância de vários nodes atualizada</li>
      <li>gestão de trabalhadores</li>
      <li>itens repetidos juntados no node 1035 (obrigado, @Yazel)</li>
      <li>[atualização 2022-08-31] nodes 463 e 487 com drop com sorte 5422 em vez de 5402</li>
    </ul>





    <h2>A fazer (lista do autor)</h2>
    <ul style="padding-left: 16px;">
      <li> o aviso de casas insuficientes deveria ter o nome da cidade clicável</li>
      <li>"quanto $ a mais um ciclo com sorte rende" está desatualizado: não considera o bônus do gigante</li>
      <li>opção de usar os trabalhadores que já existem em império > melhores livres</li>
      <li>o nome da oficina deveria trazer o nome do node, e não o da cidade</li>
      <li>oficinas em outra cidade precisam de ligação; conferir se ela é dividida direito</li>
      <li>juntar a produção de todo lugar em 1 cidade deixa essa cidade menos eficiente, o que está errado</li>
      <li>botão de copiar oficinas: parar de incluir o CP da ligação</li>
      <li>mostrar a quantidade no painel da cidade - dica da produção</li>
      <li>itens pessoais em branco contam como 1 item pessoal</li>
      <li>itens pessoais aumentam o CP do trabalhador</li>
      <li>caixas - mostrar o uso de materiais por dia</li>
      <li>a taxa do Galho do Monge é suspeita nos nodes em que ele é drop com e sem sorte</li>
      <li>enviar trabalhador > guardar em > cidades de Ulukita = erro</li>
      <li>subir/descer o nível de um trabalhador precisa ser mais rápido</li>
      <li>[atualização 2024-11-21] talvez coisas do palácio</li>
      <li>botão "máximo comprado" para pôr todas as vagas/espaços no máximo que dá para comprar com pérolas</li>
        <ul>
          <li>qual é o "máximo comprável"?</li>
        </ul>
      <li>a posição dos atributos usa uma escala linear; talvez deva usar a "chance de conseguir"
        <ul>
          <li>ex.: um gigante com 98.55 de velocidade de trabalho aparece na posição 56%, mas está entre os 10% melhores na "chance de conseguir"</li>
        </ul>
      </li>
      <li>por algum motivo, mexer o mouse sobre um node refaz as contas o tempo todo</li>
      <li>mudar (de novo) a divisão de recursos quando há trabalhos com prejuízo</li>
        <ul>
          <li>quando os trabalhos A e B, com lucro, e C e D, com prejuízo, dividem o mesmo recurso, A e B deveriam dividir metade dele na proporção do lucro, e C e D, a outra metade em partes iguais
          </li>
        </ul>
      <li>início > ao passar o mouse num node inativo, mostrar a estimativa de lucro (com o melhor trabalhador da melhor cidade?)</li>
      <li>repensar a contratação padrão de "goblin artesão aleatório", porque goblins não são mais os melhores</li>
        <ul>
          <li>seria bom uma janelinha logo depois de clicar em <strong>contratar</strong> perguntando 👺 ou 🐢</li>
          <li>falta a lista de quem dá para contratar em cada cidade, para contratar o 👺 certo de cada uma</li>
          <ul>
            <li>investigar pelos itens de registro de trabalhador (id 64000+)</li>
          </ul>
        </ul>
      <li>painel de totais > separar o CP de armazém dos itens pessoais</li>
        <ul>
          <li>fazer várias buscas de casas e comparar</li>
        </ul>
      <li>tratar alojamento/armazém em degraus (como na planilha de AstroAllano), e não em divisão linear</li>
        <ul>
          <li>a mesma ideia para as ligações</li>
        </ul>
      <li>editor de trabalhador > esconder os tipos que não dá para contratar na cidade atual</li>
      <li>troca inteligente de trabalhador↔trabalho dentro da cidade</li>
        <ul>
          <li>considerar os atributos iniciais, as habilidades atuais e as possíveis trocas</li>
        </ul>
      <li>na primeira vez, escolher o servidor pela localização</li>
      <li>alguns atributos por nível dos trabalhadores da Terra do Amanhecer ainda são desconhecidos; uso os valores das cidades antigas</li>
      <li>[atualização 2023-05-31]</li>
        <ul>
          <li>nodes e oficinas restritos por raça</li>
        </ul>
      <li>ao exportar/importar, mostrar o que exatamente vai junto (talvez até escolher com opções?)</li>
      <li>mostrar a posição real das casas no visualizador de casas</li>
      <li>ao otimizar habilidades, tentar manter a nova no mesmo lugar da antiga do mesmo tipo</li>
        <ul>
          <li>não trocar +2 de velocidade por outra +2 sem ganho</li>
        </ul>
      <li>alojamento/armazém no sistema de oficinas</li>
      <li>ao passar o mouse no ícone do item: mostrar nome e preço</li>
      <li>lista de trabalhadores: mostrar os drops em vez do nome do node</li>
      <li>comparar cidades/trabalhadores com gráficos de barras</li>
      <li>ajustes no mapa
        <ul>
          <li>passar o mouse num node: destacar o caminho possível até a cidade</li>
          <li>tratar os pedaços que faltam no mapa</li>
        </ul>
      </li>
      <li>conta do lucro: incluir o custo da ração</li>
      <li>mapa: mostrar os grupos de regiões, se quiser</li>
      <li>unificar os nomes dos trabalhos: o node 1565 deveria dizer "produção de seda", como na lista do jogo</li>
      <li>incluir de algum jeito a chance de tirar cada habilidade</li>
      <ul>
        <li>ajudar a decidir quais habilidades trocar?</li>
        <li>ex.: para cada habilidade atual, mostrar se deve melhorar ou piorar depois de 5 trocas</li>
      </ul>
      <li>achar itens que não vendem, com as ofertas atuais do mercado divididas pelo volume total</li>
      <ul>
        <li>mas cada item está no jogo há um tempo diferente</li>
      </ul>
      <li>achar e usar os pisos e tetos de preço (±7.5%)</li>
      <li>mostrar há quanto tempo os preços foram buscados</li>
      <li>parece que o OBS, em Captura de Janela, não grava as dicas comuns do HTML, só as feitas em CSS</li>
      <li>tentar calcular antes a melhor raça (com habilidades) para cada par de cidade e node</li>
        <ul>
          <li>isso não funciona: escolher sorte depende do preço dos itens com sorte</li>
          <li>mas dá para calcular antes todas as habilidades que não são de sorte, e só 3 ficam para a hora</li>
          <li>dá para ter um botão "calcular agora"; ligar ao retrato dos preços?</li>
          <li>permitiria mostrar 👺/🐢 certo e rápido no painel do node e em outros lugares</li>
        </ul>
    </ul>

    <h2>Outras páginas</h2>
    <p><RouterLink to="/workshops">Uso das casas</RouterLink></p>
    <p><RouterLink to="/housecraft">Visualizador de casas</RouterLink></p>
    <p><RouterLink to="/droprates">Taxas de drop</RouterLink></p>
    <p><RouterLink to="/fishsize">Tamanho dos peixes</RouterLink></p>
    <p><RouterLink to="/routertests">Testes de caminhos</RouterLink></p>
    <p><RouterLink to="/regionmap">Mapa dos grupos de regiões</RouterLink></p>
    <p><RouterLink to="/lodging">Alojamento de todas as cidades (antigo)</RouterLink></p>
  </div>

</template>

<style scoped>
summary {
  cursor: pointer;
}

strong {
  font-weight: 600;
}

.tooltip {
  cursor: help;
}

.icon {
  height: 1em; /* Match the text height */
  vertical-align: middle; /* Align it properly */
}
</style>

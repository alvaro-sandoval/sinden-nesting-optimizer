# SINDEN Nesting Optimizer — Manual do usuário

> Guia completo para nesting de peças DXF de forma livre em chapas para corte a laser e plasma

O SINDEN Nesting Optimizer é um aplicativo de desktop para nesting de peças DXF de forma livre em chapas metálicas para corte CNC a laser ou plasma. Funciona 100 % offline, sem login nem telemetria, e gera arquivos DXF prontos para a máquina, relatórios PDF para a oficina, listas de peças com miniaturas, imagens PNG/SVG e etiquetas com código QR.

## Sumário

1. [Primeiros passos e organização da tela](#getting-started)
2. [Importar e gerenciar peças DXF](#dxf-parts)
3. [Chapas, unidades e polegadas em frações](#sheets-units)
4. [Painel Opções de nesting (coluna esquerda)](#nesting-options)
5. [Janela Configurações — Abas Geral e Desempenho](#settings-general)
6. [Janela Configurações — Aba Otimização (regras e estoque)](#settings-optimization)
7. [Microjunções e corte compartilhado automático](#microjoints-common-line)
8. [Diagrama interativo, cadeados de chapa e resumo de resultados](#diagram-summary)
9. [Exportação de DXF, relatórios PDF, imagens e etiquetas QR](#export-labels)
10. [Projetos, barra superior, diagnóstico, Sobre, atualizações e apoio](#projects-settings)
11. [Atalhos de teclado e solução de problemas](#shortcuts-troubleshooting)

---

<a id="getting-started"></a>
## 1. Primeiros passos e organização da tela

Conheça o espaço de trabalho em três colunas, os botões da barra superior e o fluxo completo do DXF ao corte CNC.

### Espaço de trabalho em três colunas

A janela principal é organizada em três colunas redimensionáveis. Você pode recolher qualquer painel lateral a qualquer momento para dar o máximo de espaço ao diagrama de chapas.

Arraste os divisores verticais para ajustar a largura de cada coluna ou dê um clique duplo em qualquer divisor para restaurar a largura padrão.

- Coluna esquerda (Entradas): painéis recolhíveis para peças DXF, chapas disponíveis e opções de nesting.
- Coluna central (Diagrama): pré-visualização em escala com contornos reais, furos, peças posicionadas dentro de furos, retalhos aproveitáveis, margens, cotas, faixas informativas, inspetor ao vivo, legenda de cores e barra de ferramentas.
- Coluna direita (Resumo): barra visual de aproveitamento, abas Total e Configurações, além da lista de Peças não posicionadas com links diretos para a tabela de peças.

### Indicador de alterações não salvas e fluxo rápido de trabalho

Ao lado do nome do projeto, no canto superior esquerdo, um pequeno indicador aparece sempre que houver alterações não salvas e desaparece assim que você salva. Um trabalho típico de oficina é concluído em quatro etapas:

- Carregue arquivos DXF ou uma pasta completa de DXF (ou clique em "Carregar caso de exemplo" para explorar o programa com peças de amostra).
- Verifique quantidades, dimensões das chapas, espaçamento, margem da borda e regras de rotação.
- Clique em Calcular. Enquanto o motor busca, as distribuições intermediárias aparecem ao vivo na tela; se uma delas já atender ao seu objetivo, clique em "Usar este" para interromper antes e mantê-la.
- Exporte os arquivos DXF prontos para a máquina CNC, além de relatórios PDF para a oficina, listas de peças com miniaturas, imagens PNG/SVG ou etiquetas QR.

> **Dica:** Cada projeto representa uma única espessura de material. Use a etiqueta opcional da chapa (ex.: HR 3.0 mm) para identificar o material e a espessura na tela e nos relatórios PDF.

---

<a id="dxf-parts"></a>
## 2. Importar e gerenciar peças DXF

Carregue arquivos DXF, pastas ou quantidades de planilhas, entenda os avisos do leitor e utilize os menus de tabela e linha.

### Adicionar arquivos DXF, pastas e piezas.json

Clique em "Adicionar DXF" para selecionar um ou vários arquivos DXF, ou no ícone de pasta ao lado para importar uma pasta inteira de uma só vez. Durante a leitura de muitos arquivos, os botões exibem um indicador de andamento e uma barra de cancelamento para interromper com segurança. O leitor oferece suporte a LINE, ARC, CIRCLE, LWPOLYLINE, POLYLINE, ELLIPSE, SPLINE, INSERT (blocos) e HATCH.

Se a tabela já contiver peças, a janela "Unir ou substituir" pergunta se você deseja adicionar as novas peças (renumerando IDs automaticamente para evitar conflitos) ou substituir a lista atual. Uma substituição sempre pode ser desfeita com Ctrl+Z.

- Caixa Miniaturas: desenha uma silhueta real em miniatura ao lado do nome de cada peça para reconhecimento visual rápido.
- Filtro de busca: filtra as linhas por nome enquanto você digita, mostrando quantas peças correspondem e oferecendo um botão para limpar rapidamente.
- Avisos do leitor (ícone âmbar): peças válidas cujo DXF continha marcas soltas, linhas internas abertas ou várias figuras soltas tratadas como uma única peça rígida. Passe o cursor sobre o ícone para ler a mensagem exata.
- Selos especiais de geometria: arquivos DXF com várias figuras separadas que se movem juntas exibem o selo "Figuras soltas"; arquivos DXF que já chegam com linhas internas de corte compartilhado exibem o selo "Corte compartilhado".
- Peças inválidas (ícone vermelho): desenhos cujo contorno externo não fecha ou se cruza consigo mesmo; permanecem visíveis com o motivo exato e são excluídos do cálculo.
- Cores de status (verde / âmbar / vermelho) e indicador n/total: após o cálculo, cada linha ativa exibe um indicador de status — verde quando todas as cópias solicitadas foram posicionadas, âmbar quando apenas algumas couberam (n/total) e vermelho quando nenhuma coube. Essas cores desaparecem automaticamente assim que você edita qualquer dado, para que resultados antigos nunca se confundam com novas alterações. Peças desativadas ficam esmaecidas e são ignoradas durante o cálculo.

### Menu da tabela (⋮) e controles por linha

Cada peça ocupa uma única linha compacta com controles diretos e menu próprio:

- Menu da tabela (⋮): Importar do Excel / CSV / colar, Ativar todas, Desativar todas, Excluir inativas e Esvaziar tabela (pede confirmação).
- Controles em cada linha: caixa ativar/desativar, quantidade editável, etiqueta opcional (visível quando "Etiquetas de peças" está ativo), prioridade 1–99 (visível quando "Prioridade por peça" está ativo), rotação individual, espelhamento individual, microjunção individual e corte compartilhado individual.
- Menu da linha (⋮): Duplicar peça (cria uma cópia limpa logo abaixo), Mover para cima / Mover para baixo e Remover peça.

### Quantidade automática pelo nome do arquivo

Ao adicionar arquivos DXF, se o nome do arquivo terminar com o seu código de quantidade seguido de um número (por exemplo Flange_C4.dxf, Chapa_C.20.dxf ou Suporte C 2.dxf), o aplicativo carrega exatamente essa quantidade em vez de 1.

Números no meio do nome — como datas, medidas (32x120) ou bitolas — são ignorados. Você pode personalizar o código (1 a 3 letras, padrão C) em Configurações → Geral → Quantidade no nome do arquivo.

### Janela Importar dados (Excel, CSV ou linhas coladas)

Use a janela Importar para atualizar peças DXF já carregadas ou criar linhas de chapas a partir de dados tabulares:

- Destino: Peças (faz a correspondência com peças DXF já carregadas pelo nome do arquivo, ignorando maiúsculas, caminhos de pasta e extensão .dxf) ou Chapas (cria novas linhas de chapas).
- Unidade dos dados (Chapas): Milímetros (mm), Centímetros (cm) ou Polegadas (in, com suporte a frações).
- Origem: Carregar um arquivo Excel (.xlsx) ou CSV — com seletor de planilha se o arquivo Excel tiver várias abas — ou Colar linhas diretamente de uma planilha.
- Cabeçalhos e mapeamento de colunas: os cabeçalhos são reconhecidos automaticamente nos 6 idiomas (EN, ES, PT, FR, DE, IT); você pode reatribuir ou ignorar qualquer coluna manualmente.
- Pré-visualização e validação: exibe erros linha por linha, linhas sem correspondência e peças sem linha antes de aplicar. No modo Peças, células vazias mantêm inalterados os valores existentes.

---

<a id="sheets-units"></a>
## 3. Chapas, unidades e polegadas em frações

Configure o estoque de chapas, alterne entre mm, cm e polegadas, e digite ou importe medidas em frações de polegada.

### Controles e menus da tabela de chapas

Cada linha da tabela de chapas representa um formato disponível em estoque (comprimento × largura), a quantidade de chapas disponíveis e uma etiqueta opcional livre (ex.: HR 3.0 mm) exibida no visualizador e nos relatórios PDF.

- Adicionar chapa: inclui uma linha com as dimensões padrão definidas em Configurações → Otimização → Chapa inicial.
- Controles da linha: caixa ativar/desativar, comprimento e largura editáveis, quantidade e etiqueta opcional.
- Menu da linha (⋮): Duplicar, Trocar comprimento e largura, Inserir abaixo, Mover para cima / Mover para baixo e Excluir.
- Menu da tabela (⋮): Importar do Excel / CSV / colar, Ativar todas, Desativar todas, Excluir inativas e Esvaziar.

### Unidades, ordem das dimensões, casas decimais e memória

Em Configurações → Geral → Unidades e formato, escolha entre Milímetros (mm), Centímetros (cm) e Polegadas (in). Internamente, todas as coordenadas e cálculos do motor permanecem sempre em milímetros exatos para que a troca de unidade nunca introduza erros de arredondamento.

A última unidade escolhida é lembrada automaticamente na próxima vez em que você abrir o aplicativo (instalações novas começam em mm). Você também pode escolher a Ordem das dimensões (Comprimento × Largura ou Largura × Comprimento) e as Casas decimais visíveis (0, 1, 2 ou 3). Os campos editáveis preservam sempre toda a precisão digitada.

### Digitar e importar frações em polegadas

Quando Polegadas (in) está selecionado, os campos de comprimento (chapas, margens, espaçamento, refilo, retalhos) e a importação de chapas aceitam tanto valores decimais quanto frações padrão de polegada:

- Frações mistas com espaço ou hífen: 24 1/2, 24-1/2, 96 3/16.
- Frações simples: 3/8, 5/16, 1/4.
- Símbolo ou sufixo opcional de polegada: 5/16" ou 24 1/2 in.
- Os totais de área no painel Resumo, no Relatório PDF de chapas e na Lista de peças PDF são exibidos em in² junto com sua equivalência em ft² (pés quadrados).

---

<a id="nesting-options"></a>
## 4. Painel Opções de nesting (coluna esquerda)

Guia detalhado de cada folga, caixa de seleção, modo de rotação e controle de tempo do painel Opções de nesting.

### Folgas e preenchimento de furos

Estes controles definem o quão próximas as peças podem ficar entre si e das bordas da chapa. Os últimos valores informados são lembrados automaticamente para novos projetos:

- Espaçamento entre peças: distância mínima entre quaisquer duas peças vizinhas (padrão 3 mm).
- Margem da borda: borda de segurança mantida ao redor de toda a chapa (padrão 5 mm). Se também houver refilo configurado em Configurações → Otimização, a margem da borda é somada ao refilo.
- Preencher furos: quando marcada, o motor posiciona peças menores dentro de grandes recortes internos de peças maiores. Dois subcampos aparecem: Margem do furo (folga até a parede do furo) e Área mínima do furo (furos menores que esse valor são ignorados).

### Caixas de seleção gerais do projeto

Ative ou desative estas caixas para controlar recursos em todo o projeto:

- Permitir espelhamento em todas as peças: permite virar as peças horizontalmente quando a geometria e o acabamento superficial permitirem. Peças individuais ainda podem ser excluídas na tabela de peças.
- Etiquetas de peças: mostra ou oculta a coluna editável Etiqueta nas tabelas de peças e chapas.
- Prioridade por peça: exibe a coluna Prioridade (1 = mais alta, até 99) para que o motor posicione primeiro as peças urgentes quando o estoque for limitado.
- Microjunções: ativa ou desativa as microjunções para todas as peças elegíveis. Se você fizer exceções individuais na tabela, a caixa exibe um estado parcial (tracejado).
- Corte compartilhado: ativa ou desativa globalmente os blocos automáticos de corte compartilhado retangular (com exceções por peça).
- Ajustar em uma chapa: limita o cálculo a uma única chapa, acomodando o máximo de peças possível conforme a prioridade. As peças restantes aparecem em Peças não posicionadas com o motivo "Não cabe em uma única chapa".

### Quatro modos de rotação, Remover rotações individuais e limite de tempo

Escolha como as peças podem girar durante o nesting e por quanto tempo o motor deve buscar:

- Sem rotação (0°): mantém as peças estritamente na orientação original do DXF.
- 0° / 180° (veio): ideal para aço inoxidável escovado, veio de madeira ou texturas direcionais.
- A cada 90° (recomendado): melhor equilíbrio entre velocidade e aproveitamento da chapa para a maioria dos trabalhos.
- Rotação livre: permite que o motor teste ângulos arbitrários — útil para peças inclinadas, triangulares ou curvas. O motor também executa uma busca a cada 90° e mantém automaticamente o melhor resultado.
- Botão "Remover rotações individuais": limpa as rotações individuais para que todas as peças sigam o padrão do projeto.
- Tempo de cálculo (s): duração máxima da busca (60 s é recomendado para trabalhos médios e grandes). Você não precisa esperar até o fim: clique em "Usar o melhor" (ou "Usar este" se os arranjos estiverem ocultos) assim que uma distribuição atender às suas necessidades.

---

<a id="settings-general"></a>
## 5. Janela Configurações — Abas Geral e Desempenho

Cada opção de Configurações → Geral (unidades, idioma, tema, quantidade no nome do arquivo, microjunções, kerf) e Configurações → Desempenho (núcleos de CPU).

### Aba Geral: preferências deste computador

As preferências da aba Geral ficam salvas neste computador e não alteram projetos já abertos, exceto na exibição em tela:

- Unidades e formato: escolha Milímetros (mm), Centímetros (cm) ou Polegadas (in); Ordem das dimensões (Comprimento × Largura ou Largura × Comprimento); e Casas decimais visíveis (0 a 3).
- Idioma: menu suspenso compacto com os 6 idiomas (EN, ES, PT, FR, DE, IT). As alterações entram em vigor imediatamente.
- Aparência: Claro, Escuro ou Seguir o Windows (exibe qual tema está ativo no momento ao seguir o Windows).
- Quantidade no nome do arquivo: informe um código de 1 a 3 letras (padrão C). Os separadores antes do código podem ser sublinhado (_), espaço, hífen ou ponto, sem diferenciar maiúsculas de minúsculas. Exemplos ao vivo abaixo do campo confirmam como os nomes de arquivos serão lidos.
- Microjunções: defina o comprimento do trecho sem corte de 0,05 a 10 mm (padrão 0,5 mm) e a quantidade por peça: 2 (nas extremidades) ou 4 (uma por lado). Alterar esses valores atualiza as marcas imediatamente, sem recalcular.
- Corte compartilhado: defina a largura de corte (kerf) do laser de 0,01 a 5 mm (padrão 0,2 mm). Essa é a distância exata mantida entre retângulos vizinhos em um bloco compartilhado.

### Aba Desempenho e botões Redefinir / Fechar

Abra a aba Desempenho para controlar com que intensidade o motor utiliza o seu processador:

- Processador e núcleos: mostra o total de núcleos lógicos disponíveis no PC e o valor recomendado, com um controle deslizante para escolher quantos núcleos o motor pode usar. Se você selecionar todos os núcleos físicos, um aviso sugere reduzir em um para manter o Windows responsivo durante o cálculo. Para trabalhos pequenos, 1 ou 2 núcleos costumam bastar.
- Mostrar os arranjos durante o cálculo (ativado por padrão): no lugar do diagrama aparece cada arranjo que o motor conclui, marcado como "Tentativa do motor" ou "Novo melhor arranjo", com o melhor resultado até o momento. Não altera o cálculo. O motor pode levar vários segundos entre uma tentativa e outra, e com um só núcleo veem-se apenas as melhorias. Com "Por linha", no alto dessa vista, escolhe-se quantas chapas aparecem na largura (de 1 a 10); as demais ficam abaixo, com barra de rolagem. A escolha é lembrada separadamente para chapas na horizontal e na vertical.
- Mostrar Octavio, o mascote, durante o cálculo (ativado por padrão): um polvo animado aparece no canto inferior direito e reage ao que o motor informa: um arranjo melhor, todas as peças colocadas ou alguma que faltou. É só por diversão e não altera o cálculo. Também se oculta com o × que aparece ao passar o mouse sobre ele.
- Botão Redefinir (canto inferior esquerdo): restaura todas as preferências de Configurações para os padrões de fábrica (mm, Comprimento × Largura, 2 casas decimais, 60 s, chapa inicial 2400 × 1200 mm, etc.).
- Botão Fechar (ou Esc): fecha a janela; todas as alterações são salvas automaticamente à medida que você as faz.

---

<a id="settings-optimization"></a>
## 6. Janela Configurações — Aba Otimização (regras e estoque)

Explicação detalhada de Agrupar chapas iguais (Automático / Sim / Não), Posicionamento das peças, Retalho mínimo, Refilo por lado e Chapa inicial.

### Agrupar chapas com a mesma distribuição (Automático / Sim / Não)

Quando um pedido grande gera várias chapas com exatamente as mesmas posições, rotações e estado de espelhamento das peças (tolerância de 0,01 mm), esta opção controla como essas chapas repetidas são exibidas:

- Automático (padrão) e Sim: agrupam as chapas idênticas em uma única distribuição marcada com um multiplicador como ×3 no seletor do diagrama e no relatório PDF, evitando páginas repetitivas.
- Não: exibe cada chapa física separadamente (Chapa 1, Chapa 2, Chapa 3…), mesmo quando suas distribuições são idênticas — útil quando você deseja inspecionar ou anotar cada chapa física individualmente.
- O que nunca muda: os totais do Resumo, a contagem total de chapas, as etiquetas QR e os arquivos DXF físicos exportados sempre contabilizam todas as chapas reais. Travar uma distribuição agrupada (×3) trava todas as 3 cópias daquele grupo.

### Posicionamento das peças (Lado curto / Lado comprido)

Controla como as peças são agrupadas na chapa com mais sobra de material, sem aumentar o número total de chapas utilizadas. Passar o cursor sobre cada botão exibe uma pré-visualização interativa do esquema:

- Encostar no lado curto (padrão): empurra as peças contra um lado curto para que o material restante forme um grande bloco retangular na extremidade oposta.
- Encostar no lado comprido: empurra as peças contra um lado comprido da chapa para que o material restante forme uma faixa contínua ao longo do lado comprido oposto.

### Dimensão mínima de retalho, Refilo e Chapa inicial

Estes ajustes são salvos dentro de cada arquivo de projeto para que abrir o projeto em outro computador produza exatamente o mesmo resultado:

- Dimensão mínima de retalho: qualquer faixa ou bloco restante menor que esta medida é contabilizado como Desperdício em vez de Retalho aproveitável (0 = sem mínimo, máximo 5000 mm).
- Refilo de bordas por lado (Superior, Inferior, Esquerdo, Direito): faixas recortadas e descartadas ao longo de cada lado da chapa (até 500 mm por lado) para bordas danificadas ou irregulares. A margem da borda é somada a este refilo.
- Chapa inicial (para novos projetos): Comprimento e Largura padrão usados sempre que você inicia um novo projeto ou clica em Adicionar chapa (salvo neste computador; não modifica o projeto aberto).

---

<a id="microjoints-common-line"></a>
## 7. Microjunções e corte compartilhado automático

Como funcionam as microjunções e o corte compartilhado, quais peças são elegíveis e o que conferir antes de cortar na máquina.

### Microjunções

As microjunções deixam pequenas pontes sem corte no contorno para que peças pequenas ou estreitas permaneçam presas ao esqueleto da chapa, evitando que tombem ou caiam entre as grelhas da mesa do laser.

Ative as Microjunções em Opções de nesting e faça exceções individuais na tabela de peças. Como são um pós-processamento nos contornos, ativar, desativar ou alterar o comprimento (0,05–10 mm) ou a quantidade (2 ou 4) atualiza a pré-visualização e o DXF imediatamente, sem recalcular o nesting.

Regras de posicionamento: as junções são equilibradas em relação ao centro da peça sobre segmentos retos, evitando cantos e abas estreitas. Quando uma peça pequena é posicionada dentro de um furo, o perímetro do furo também recebe junções. Microjunções não se aplicam a peças inválidas, desenhos com figuras soltas, peças com linhas internas ou peças agrupadas em blocos de corte compartilhado.

### Corte compartilhado automático

Quando o Corte compartilhado está ativado em Opções de nesting, peças retangulares idênticas são agrupadas em fileiras ou grades compactas antes do nesting (até 25 % da área da chapa por bloco), reduzindo o número de perfurações e o comprimento total de corte.

Elegibilidade: peças retangulares válidas com lados horizontais e verticais, incluindo pequenos raios de canto ou chanfros de até 5 mm (ou 20 % do lado menor). Peças com curvas longas, figuras soltas ou linhas internas permanecem como peças separadas normais.

Outras formas: as peças cujo lado de contato é pelo menos 70 % reto também são unidas lado a lado (onde não se tocam fica um pequeno vão cortado à parte), e as que têm um lado reto na borda externa formam pares com sua cópia girada 180° (o giro de 180° deve estar permitido). Com microjunções, cada bloco é uma única fileira e cada peça leva suas junções na própria borda livre; as medidas nunca mudam. Em Configurações é possível limitar quantas peças um bloco leva.

Geometria: peças vizinhas em um bloco ficam separadas exatamente pela largura de corte (kerf) configurada em Configurações → Geral (0,01–5 mm, padrão 0,2 mm), com uma única linha de corte compartilhada no meio para que cada peça mantenha suas dimensões finais exatas.

> **Dica:** Antes de executar um lote grande de produção com corte compartilhado, corte uma chapa de teste e confira com paquímetro se a largura de corte (kerf) real da sua máquina corresponde ao valor configurado.

---

<a id="diagram-summary"></a>
## 8. Diagrama interativo, cadeados de chapa e resumo de resultados

Use cada ferramenta da barra do diagrama, trave chapas aprovadas com cadeados e interprete todas as métricas do painel Resumo.

### Inspetor ao vivo, destaque na tabela e legenda de cores

Apontar ou clicar nos elementos da chapa posicionada fornece informações imediatas conectadas diretamente à tabela da esquerda:

- Inspecionar uma peça posicionada: a barra do inspetor exibe a etiqueta/nome do arquivo, o identificador e o número da cópia (ex.: [P1 #2]), as dimensões do retângulo envolvente na unidade ativa, a área líquida, o ângulo de rotação (e o estado de espelhamento) e — caso esteja dentro de um furo — em qual peça, cópia e número de furo ela foi posicionada.
- Sincronização automática com a lista de peças: enquanto você aponta para uma peça no diagrama, a linha correspondente na tabela de peças à esquerda é destacada e rolada automaticamente até a área visível para que você possa localizá-la ou editá-la na hora.
- Inspecionar um retalho aproveitável: apontar para qualquer zona verde tracejada de retalho exibe "Retalho" junto com seu comprimento × largura exatos na unidade ativa.
- Legenda de cores abaixo do diagrama: identifica visualmente peças normais, peças posicionadas dentro de furos, linhas de corte compartilhado, retalhos aproveitáveis e a margem da borda da chapa.
- Botões Anterior / Próxima: ficam abaixo do diagrama para alternar rapidamente entre chapas ou distribuições agrupadas (×N). Quando o diagrama está vazio, o botão "Carregar caso de exemplo" permite testar o aplicativo imediatamente.

### Barra do diagrama, andamento ao vivo e faixas informativas

Acima do desenho da chapa, a barra de ferramentas e as faixas de status mantêm os controles principais e os avisos sempre visíveis:

- Seletor de chapa, indicador de zoom (%) e selo da unidade ativa (mm / cm / in): mostram de relance o estado atual da visualização.
- Travar chapa (cadeado): congela a chapa ativa (ou o grupo agrupado). Quando você altera peças restantes ou opções e clica em Recalcular, as chapas travadas permanecem intactas e apenas as chapas livres são recalculadas.
- Travar visualização, Ver todas, Justificar e Girar visualização (passos de 90°): controlam zoom, rolagem e orientação da pré-visualização sem alterar o ângulo real de corte.
- Tamanho do texto, Paleta de cores, Medidas e Etiquetas: ajustam a legibilidade e ativam/desativam cotas externas — incluindo a terceira cota que mostra o comprimento ou a altura usados na última chapa.
- Exportar… e Etiquetas QR…: abrem as janelas de exportação diretamente pela barra (em telas mais estreitas, botões extras passam automaticamente para um menu "Mais" visível). Segure Ctrl + roda do mouse para dar zoom, role ou arraste para mover.
- Faixa de microjunções: barra informativa acima do desenho que indica se as microjunções estão ativas em todas as peças ou apenas em algumas, junto com o comprimento atual do trecho (mm) e a quantidade por peça.
- Barra de cálculo ao vivo: durante o cálculo, mostra o andamento e os núcleos de CPU em uso. Com "Mostrar os arranjos durante o cálculo" ativado, clique em "Usar o melhor" para interromper antes e manter o melhor arranjo, mesmo que outra tentativa esteja na tela; desativado, o botão se chama "Usar este". "Cancelar" aborta e descarta a busca.
- Faixas de cálculo desatualizado e peças não posicionadas: se você editar qualquer dado após o cálculo, uma faixa avisa que o resultado ficou desatualizado e desabilita os cadeados até recalcular; se alguma peça não couber, outra faixa informa a quantidade exata.

### Leitura do painel Resumo (Barra visual, Total, Configurações e Peças não posicionadas)

A coluna direita resume tanto o desempenho numérico do nesting quanto as configurações exatas que o geraram:

- Barra visual de aproveitamento: no topo da aba Total, uma barra horizontal colorida mostra de relance a proporção entre peças posicionadas, retalhos aproveitáveis e desperdício.
- Aba Total: Chapas usadas, Aproveitamento geral (área líquida das peças ÷ área total das chapas usadas), Aproveitamento útil (calculado sobre a porção realmente usada da última chapa), Comprimento ou altura usada da última chapa, Retalhos aproveitáveis, Desperdício, Área equivalente (m² no sistema métrico ou ft² em polegadas), Peças posicionadas (posicionadas / solicitadas), Peças em furos, Tempo de cálculo, Tentativas (e número de processadores) e Rotações da distribuição (se venceu a cada 90° ou Rotação livre).
- Aba Configurações: resumo somente leitura das opções ativas utilizadas no cálculo atual.
- Peças não posicionadas: lista cada peça que não coube com seu motivo exato (Maior que a chapa disponível, Não há mais chapas disponíveis ou Não cabe em uma única chapa). Clicar em qualquer item rola a tabela de peças à esquerda diretamente até aquela linha e aplica um destaque visual de foco.

---

<a id="export-labels"></a>
## 9. Exportação de DXF, relatórios PDF, imagens e etiquetas QR

Cada aba, opção e controle de calibração de impressora nas janelas Exportar e Etiquetas QR.

### Janela Exportar: DXF, Relatório PDF, Lista de peças, PNG e SVG

Abra Exportar pela barra do diagrama ou pelo menu principal (⋮). Suas preferências de exportação são lembradas automaticamente entre sessões:

- Exportar DXF (aplicativo de desktop): grava os contornos de corte na camada 0 e o contorno da chapa em uma camada de referência sem corte. Caixas: "Arquivo DXF único" (coloca todas as chapas lado a lado em um só arquivo em vez de um DXF por chapa) e "Com etiquetas das peças" (adiciona a camada ETIQUETAS sem corte). Arquivos existentes na pasta nunca são sobrescritos — novas exportações recebem numeração automática (_2, _3…).
- Relatório PDF de chapas: folha de rosto com resumo mais uma página por chapa (ou distribuição agrupada ×N). Opções: nome do arquivo com data, tamanho da fonte (pequeno/normal/grande), cabeçalho editável e texto adicional, mostrar resumo, tabelas por chapa, chapas por folha, orientação (automática/paisagem/retrato), alinhamento do desenho, data, medidas, etiquetas, paleta e logotipo opcional da empresa (PNG/JPG, com Remover logotipo).
- Lista de peças PDF: catálogo em tabela com miniaturas vetoriais reais de cada peça (funciona mesmo antes de executar um cálculo). Opções: tamanho da miniatura (pequena/média/grande), ordem das linhas (tabela/nome/quantidade/área), apenas peças ativas e caixas de seleção de colunas.
- Imagem PNG: chapa ativa ou todas as chapas, resolução Normal (1600 px) ou Alta (2400 px), paleta, medidas e etiquetas.
- Vetor SVG: gráfico vetorial proporcional editável para a chapa ativa ou todas as chapas, com paleta, medidas e etiquetas.

### Janela Etiquetas QR e calibração de impressora

Abra Etiquetas QR para imprimir etiquetas adesivas de identificação com códigos QR, nomes das peças, medidas e números das chapas:

- Formato predefinido ou geometria personalizada: escolha uma folha comercial padrão (Avery) ou defina tamanho do papel, colunas, linhas, margens e espaçamentos personalizados.
- Ordem e "Iniciar na etiqueta #": ordene as etiquetas por chapa ou por peça e pule posições já usadas em uma folha parcialmente impressa.
- Conteúdo da etiqueta: texto de cabeçalho opcional, número da ordem de serviço, caixa Incluir código QR e caixa Desenhar borda guia.
- Alinhamento da impressora: controles finos de deslocamento horizontal e vertical em milímetros (de −30 mm a +30 mm), além do botão "Página de teste (100 %)" para conferir o alinhamento exato em papel comum antes de imprimir em folhas adesivas.

---

<a id="projects-settings"></a>
## 10. Projetos, barra superior, diagnóstico, Sobre, atualizações e apoio

Salve e reabra projetos com segurança, verifique atualizações, exporte registros anônimos de diagnóstico e apoie o desenvolvimento.

### Salvar projetos e proteção contra perda de alterações

Clique em Salvar (ou abra o menu suspenso para Salvar como…) para armazenar seu projeto em um arquivo .json compacto contendo todas as peças, chapas e opções do projeto (incluindo refilo, posicionamento e retalho mínimo). Marque "Incluir resultado ao salvar" se desejar gravar também a última distribuição calculada dentro do arquivo.

Qualquer alteração em peças, chapas ou opções pode ser desfeita (Ctrl+Z) ou refeita (Ctrl+Y). Sempre que você inicia um novo projeto, abre outro arquivo ou fecha a janela com alterações não salvas, uma caixa de confirmação protege o seu trabalho.

### Registro de diagnóstico, Sobre, atualizações e apoio voluntário

Acessíveis pelo menu principal (⋮) no canto superior direito:

- Registro de diagnóstico: grava eventos técnicos anônimos para ajudar a diagnosticar falhas, com botões Copiar e Exportar. Caminhos e nomes de arquivos nunca são incluídos.
- Janela Sobre: exibe a versão instalada do aplicativo, licenças de código aberto de terceiros, um link para apoiar o projeto e "Verificar atualizações" (conecta-se à internet apenas quando você clica no botão, mostra o progresso do download e lembra de salvar antes de instalar).
- Apoiar o projeto (PayPal): janela de doação voluntária acessível pelo menu e por Sobre, além de um lembrete amigável a cada 100 aberturas. Nunca abre o navegador automaticamente nem bloqueia o seu trabalho.

---

<a id="shortcuts-troubleshooting"></a>
## 11. Atalhos de teclado e solução de problemas

Trabalhe mais rápido com atalhos de teclado e resolva os problemas mais comuns com DXF, nesting, unidades ou impressão.

### Atalhos de teclado

Disponíveis em todo o aplicativo:

- F1: abrir este Manual do usuário.
- Ctrl + S / Ctrl + Shift + S: salvar projeto / salvar projeto como…
- Ctrl + O: abrir um projeto existente.
- Ctrl + Z / Ctrl + Y: desfazer ou refazer alterações em peças, chapas e opções.
- Esc: fechar a janela, o menu ou o visualizador do manual ativo.
- Ctrl + roda do mouse: aproximar ou afastar o zoom no diagrama de chapas.
- Clique duplo no cabeçalho do manual: maximizar ou restaurar a janela do manual.

### Problemas frequentes e soluções

Confira estas verificações rápidas se algo se comportar de forma inesperada:

- Peça marcada como inválida: abra o DXF no seu programa CAD e verifique se o contorno externo está fechado, sem autocruzamentos nem pequenas aberturas.
- Aviso de peça que não cabe: verifique se a peça cabe dentro da chapa após descontar o refilo (Configurações → Otimização) e a margem da borda (Opções de nesting), ou ative A cada 90° / Rotação livre.
- Cálculo lento com Rotação livre: teste primeiro com A cada 90° ou atribua Rotação livre apenas às peças inclinadas ou curvas, em vez de todas as peças.
- Frações não aceitas: confirme que Polegadas (in) está ativo em Configurações → Geral (ou na janela Importar ao carregar chapas).
- Etiquetas QR desalinhadas: imprima a "Página de teste (100 %)" em Etiquetas QR e ajuste os deslocamentos horizontal e vertical em milímetros até que as bordas guia coincidam com a sua folha adesiva.

# Guia de uso e manutenção do relatório ELOS

## Links oficiais

- Relatório ao vivo: https://vyvemarketing.github.io/elos-relatorio/
- Fechamentos: https://vyvemarketing.github.io/elos-relatorio/ELOS_Relatorio_1S2026.html#fechamentos
- Dados solicitados pelo cliente: https://vyvemarketing.github.io/elos-relatorio/ELOS_Relatorio_1S2026.html#dados-cliente
- Plano 2027: https://vyvemarketing.github.io/elos-relatorio/ELOS_Relatorio_1S2026.html#plano-2027
- Último check de mídia: https://vyvemarketing.github.io/elos-relatorio/ELOS_Relatorio_1S2026.html#check-campanhas
- Repositório: https://github.com/vyvemarketing/elos-relatorio

## Como usar o relatório

1. 📅 No topo, escolha um atalho de período ou preencha as datas **De** e **Até**.
2. ✅ Atalhos aplicam imediatamente. Para datas personalizadas, preencha os dois campos e clique em **Aplicar**. O selo **Exibindo** informa o intervalo em uso.
3. 🔎 Use o menu lateral para navegar. O atalho **★ Dados-chave** abre diretamente os números pedidos pelo cliente.
4. 🎯 **Visão geral** traz os números recentes. **Fechamentos** reúne os meses históricos, e os detalhes ficam em **Site e conteúdo** e **Mídia paga**.
5. 📱 No celular, toque no botão **☰** para abrir ou fechar o menu.

### Cobertura atual dos dados

O calendário cobre **01/01/2026 a 30/11/2026**. O período completo e os presets **Setembro completo**, **Outubro completo** e **Novembro completo** usam consultas consolidadas exatas do GA4 (Google Analytics 4). Os recortes históricos de 01/01–30/09 e 01–15/11 também permanecem disponíveis ao selecionar essas datas. A base diária contém **01/01 a 22/08** e o recorte de **27/09**; os demais dias ainda não foram exportados individualmente.

Em um intervalo personalizado, o painel usa exportações mensais integralmente contidas nas datas selecionadas, depois acrescenta apenas as linhas diárias não cobertas por elas. Assim, outubro e novembro podem ser consultados juntos, sem contar dias duas vezes. Usuários recorrentes só aparecem quando existe consulta para o intervalo exato.

Quando um intervalo contém lacunas, os cards mostram um asterisco e o aviso informa quantos dias estão cobertos. Sem cobertura, mostram **Sem dados**, não zero. Em **Fechamentos**, novembro é o último fechamento e setembro é histórico. Um total mensal não permite preencher qualquer janela diária exata: é necessário exportar esses dias no GA4.

### O que acompanha o filtro

- ⭐ **Dados-chave:** acessos ao site e origens solicitadas pelo cliente.
- 🌐 **Site:** sessões, novos visitantes, visualizações e interações.
- 📊 **Origem:** distribuição das sessões por canal.
- 🎯 **Leads:** leads, downloads, WhatsApp, cliques e buscas.

Os gráficos mensais incluem outubro e novembro completo. Páginas e Blog trazem novembro e mantêm os históricos identificados. Esses quadros não acompanham o filtro de acessos. Google Ads, LinkedIn e Meta têm períodos próprios em cada bloco.

### E-commerce

Abra **E-commerce** no menu lateral para o desempenho observado. Cada indicador traz o recorte da fonte. O filtro geral do GA4 não altera esse bloco e cliques de WhatsApp não contam como pedidos.

Em **Plano 2027 → Meta e verba da loja**, a meta corrigida é de R$ 20 mil/mês a partir de janeiro. O piloto e os cenários usam premissas, não resultados projetados pelo Google Ads. Substitua participação da mídia, ticket, taxa de compra e custo por clique pelos valores validados no piloto. Confira demanda e margem antes de ampliar. A apresentação da loja está no mesmo plano.

Para preencher o faturamento e, a partir de 2027, o percentual atingido, importe o fechamento mensal de pedidos pagos da loja e desconte cancelamentos e estornos. Mantenha o critério de frete explícito e consistente. Valide o GA4 por identificador único de pedido para analisar aquisição, sem usar a receita agregada do site como faturamento da loja. Sem esse fechamento, exiba **Não apurado**, nunca zero.

Abra **Balanço de mídia** para os resultados de 2026. Só publique variação contra 2025 depois de conciliar as mesmas datas e métricas em ambos os anos.

### Conteúdo LinkedIn para 2027

1. Abra **Plano 2027 → Conteúdo LinkedIn**.
2. Escolha **ELOS pelo Brasil**, **Vídeos**, **Temas técnicos**, **Reposts** ou a visão geral.
3. Selecione as datas de criação e confirme em **Aplicar datas**. A cobertura é de 01/01 a 22/11/2026. Não confundir com a data das interações: as métricas por post são acumuladas na consulta de 23/11.
4. Filtre por formato ou ordene por impressões, taxa de engajamento, interações sociais, cliques, views disponíveis ou data. As abas **Vídeos** e **Reposts** já selecionam o formato correspondente. O título abre a publicação original.
5. Use as setas para navegar pelas páginas. **CSV** baixa todas as publicações filtradas, não apenas a página visível. **Limpar filtros** restaura a visão geral.

A seção tem filtros próprios e não altera o GA4. As medianas mostram o desempenho central por post, reduzindo o peso de resultados excepcionais. Os comparativos de editoria e formato são eixos diferentes: não some seus totais.

Foram exportadas 114 linhas orgânicas únicas, 4 patrocinadas e 4 totais; somente as orgânicas entram no ranking. “Reposts” é o subconjunto de 7 publicações mensuráveis com tipo nativo Compartilhar. Outros 14 itens na tela não têm métricas disponíveis. N/D não é zero. Views são somente as orgânicas disponíveis; o total misto do vídeo bimetálico não é usado como orgânico. Os formatos vieram da interface; as editorias são classificações analíticas da Vyve por texto, não etiquetas oficiais do cliente.

O check de mídia em **16–22/11**, comparado com **09–15/11**, está separado. O custo por seguidor caiu de R$ 6,84 para R$ 5,35, mas a comparação não comprova causalidade das pausas. A loja tem 19 cliques e zero conversões registradas no recorte. Nenhuma campanha, orçamento ou lance foi alterado no check de 23/11. A recomendação autoaplicada sinalizada pelo Google ainda exige leitura do detalhamento, que não carregou nesta consulta.

## Definições das métricas

- **Visitas ao site:** sessões atribuídas pelo GA4. Uma pessoa pode gerar mais de uma sessão.
- **Novos visitantes:** novos usuários informados pela consulta do GA4; nos intervalos diários cobertos, soma das linhas disponíveis.
- **Retorno de visitas:** usuários recorrentes, métrica nativa do GA4. No total até 30/11: 4.622; em outubro: 461; em novembro: 478. Onde não houve consulta, exibimos N/D. O antigo cálculo `sessões - novos usuários` foi retirado por não medir retorno real.
- **Eventos de lead (GA4):** contagem do evento `generate_lead`. Se o intervalo coberto não tiver ocorrências, o card mostra **Sem registro**, não zero leads comerciais. O último registro de 2026 na base é de 10/06. Os 544 eventos permanecem no histórico técnico; o total comercial mensal deve ser conciliado com os registros da equipe.
- **Gráfico de contato:** mostra apenas cliques de WhatsApp de julho a novembro; é histórico, não muda com o filtro, e agosto inclui somente os dias 01 a 22.
- **Cliques no WhatsApp:** intenção de contato; não confirma mensagem enviada, conversa iniciada ou lead comercial.
- **Tempo de página/artigo:** engajamento médio por usuário ativo, não duração média de sessão. São métricas diferentes.
- **Propriedade GA4:** reúne site e loja; caminhos iguais podem ser agrupados se não houver a dimensão de hostname (nome do domínio).
- **Orgânico:** Organic Search + Organic Shopping + Organic Video.
- **Direto:** canal Direct.
- **Social:** Paid Social + Organic Social.
- **Referência:** canal Referral.
- **Outros canais:** diferença necessária para fechar o total de sessões; inclui Google Ads/Paid Search, Cross-network, Email, Display, AI Assistant e origens não atribuídas.

## Por que os números antigos divergiam

O quadro antigo de origem mostrava **novos usuários pela primeira origem do usuário**. O quadro Dados-chave mostrava **sessões pela origem da sessão**. As duas leituras existem no GA4, mas não podem ser comparadas diretamente.

O relatório foi padronizado em **sessões pela origem da sessão**. O quadro **De onde vieram as sessões** e o quadro **Dados-chave** agora usam a mesma base, o mesmo intervalo e os mesmos agrupamentos. Não use capturas antigas como referência.

O período completo, setembro, outubro e novembro parcial usam consultas consolidadas oficiais do GA4. Nos demais intervalos, o relatório soma somente as linhas diárias efetivamente exportadas e sinaliza a cobertura. Diferenças entre consultas podem ocorrer por processamento, atribuição ou granularidade; não distribua diferenças manualmente entre os dias nem trate resíduos como um canal identificado.

## Manutenção técnica

### Arquivos principais

- `ELOS_Relatorio_1S2026.html`: relatório, estilos, scripts e base diária incorporada.
- `index.html`: redirecionamento para o relatório.
- `elos-logo-full.png`: marca exibida no cabeçalho.
- `GUIA_USO_RELATORIO.md`: este manual.

### Atualizar os dados do GA4

1. Exporte no GA4 os dados diários do novo intervalo.
2. Preserve os campos usados no objeto `GA4_PRECISE`: usuários ativos, novos usuários, visualizações, eventos, leads, downloads, WhatsApp, cliques, buscas, sessões e origens.
3. Atualize `start`, `end`, `consolidatedEnd`, `coverageRanges`, `totals`, `rangeTotals` e `daily` dentro de `ELOS_Relatorio_1S2026.html`.
4. Atualize os limites `min`, `max` e os atalhos do seletor de datas.
5. Confira se os totais consolidados fecham e se cada lacuna aparece como cobertura parcial.

### Checklist obrigatório antes de publicar

- [ ] 🔢 Dados-chave e Origem exibem os mesmos valores para Direto, Orgânico, Social e Referência.
- [ ] ➕ Direto + Orgânico + Social + Referência + Outros = total de sessões.
- [ ] 📅 Todos os atalhos de período funcionam.
- [ ] ↔️ Um intervalo personalizado **De/Até** funciona e não aceita data final anterior à inicial.
- [ ] 📱 O relatório não apresenta sobreposição ou texto cortado no celular.
- [ ] 🖥️ O relatório funciona no desktop.
- [ ] 🧭 Os links do menu abrem a seção correta.
- [ ] 🧪 O console do navegador não apresenta erros.

### Publicar no GitHub Pages

```bash
git pull origin main
git add ELOS_Relatorio_1S2026.html GUIA_USO_RELATORIO.md README.md
git commit -m "Atualiza relatorio ELOS"
git push origin main
```

O GitHub Pages publica automaticamente a branch `main`. Após o envio, aguarde a conclusão do workflow e valide o link oficial em uma janela anônima.

## Regra para evitar novas divergências

Sempre informe **métrica + dimensão + intervalo + cobertura**. Exemplo correto: “45.721 sessões, agrupadas pelo canal da sessão, na consulta consolidada de 01/01/2026 a 30/09/2026”. Um mesmo período pode apresentar valores diferentes quando a métrica, a dimensão ou a cobertura muda.

## Situação das plataformas no fechamento de 30/09/2026

Os indicadores abaixo foram conferidos em 16/11; a auditoria operacional de 17/11 está separada logo depois:

- GA4 de 01/01–15/11: 52.397 sessões, 40.002 novos usuários, 82.799 visualizações e 2.429 cliques no WhatsApp.
- GA4 de 01–15/11: 2.220 sessões, 1.691 novos usuários, 126 cliques de WhatsApp e nenhum `generate_lead` na lista de eventos.
- Google Ads em 10–15/11: R$ 518,22, 27.820 impressões e 2.925 interações. As 768 ações de YouTube não são leads. Colunas Contato/Lead telefônico da Busca: zero; outras ações precisam ser conciliadas.
- LinkedIn Campaign Manager em 10–15/11: R$ 279,94, 30.769 impressões, 570 cliques, CTR de 1,85% e CPC de R$ 0,49.
- LinkedIn página: 11.139 seguidores até 13/11; em 15/10–13/11, 149 patrocinados e 167 orgânicos. Não calcular custo por seguidor usando o gasto de outro período.
- GTM da loja: `GTM-P3BRCVBJ` tem versão publicada, mas não foi detectado na home. A loja carregou `GTM-TR6XKKBB` e já enviou `click_whatsapp` a `G-LJB86PR98T`. Formulário/cadastro ainda não validados; publicação de contêiner não comprova instalação.
- Meta Ads não foi reativado; o estado atual não foi reconsultado.

### Auditoria operacional de 17/11

- LinkedIn, conjunto de seguidores, **19/10–17/11, último dia parcial**: 140 seguidores atribuídos, aproximadamente R$ 680,61 e R$ 4,86 por seguidor. Os cases Pirapora e montagem somaram 128 seguidores. Esse recorte não substitui o fechamento até 15/11.
- Pausados somente **Ad4_RedesSubterraneas (760670163)** e **Ad5_SubtCeara (1170186303)**: zero seguidores no mesmo intervalo, com gastos de R$ 49,52 e R$ 36,51. Status confirmado após recarregar. Orçamentos e lances preservados; efeito futuro ainda não medido.
- Google Ads: ação legada **Contato**, criada em 2023, com configuração incorreta e diagnóstico de que nunca recebeu dados. Isso não prova ausência de contatos. Nenhuma conversão, lance ou orçamento foi alterado nesta auditoria.
- GTM: encontrada versão 2 já publicada em `GTM-P3BRCVBJ`. Publicada versão 3 com uma única alteração: pausa de `[GA4] Evento - click_whatsapp loja`, para evitar duplicar a medição existente. `generate_lead`, cadastro, listener e tag base preservados; não testados de ponta a ponta. Novo contêiner continua ausente na home testada. Contêiner instalado não aparece nem entre acessos diretos/herdados; tag Google do GA4 aparece em modo somente leitura. Falta permissão no GTM em uso ou no painel Jet, não um terceiro contêiner.
- WhatsApp da loja, com filtro **Nome do host contém `loja.elos.com.br`**: 10 eventos/9 usuários em outubro; 18 eventos/15 usuários em 01–15/11. São subconjuntos dos totais da propriedade, não novos valores a somar. Teste de clique em 17/11 observou um `click_whatsapp` enviado ao GA4, sem mensagem de WhatsApp. Não confirma conversa, lead, ausência de duplicação em todos os fluxos ou atribuição no Ads.
- Promoção: **R$ 2.400**, resgatada em 13/11, ativa, vencimento em **12/01/2027**, para futuros gastos de campanhas de visualizações de vídeo. Créditos gastos/saldo restante ainda indisponíveis; não presumir elegibilidade da atual Geração de demanda.
- Estado em 17/11: dois rascunhos salvos no Google; posteriormente publicados em 18/11, conforme registro abaixo. O estado de rascunho não é mais o status atual dessas duas campanhas.
- A seção **Ações, Comentários e Próxima Revisão** contém esse registro e não acompanha o filtro GA4.

### Publicação de 18/11

- **Busca da loja:** `ELOS | Search | Loja | Muflas | 2026-11`, ID `24486408215`. Ativada; o cabeçalho mais recente exibiu **Pendente**, após o estado inicial de aprendizado. R$ 32,89/dia (~R$ 999,86 em 30,4 dias), Maximizar cliques com teto de R$ 3. Seis palavras exatas/de frase, um anúncio, Pesquisa Google sem Display/parceiros, Brasil por presença, AI Max desligada. Nome confirmado na lista da conta após renomear o nome inicial `Campaign #1`.
- **Metas da Busca:** específicas da campanha, somente contatos, chamadas e mensagens; metas de YouTube excluídas. Isso não repara a ação Contato nem valida formulário/cadastro. A campanha inicia para visitas qualificadas sem exigir acesso ao painel da loja.
- **YouTube:** `ELOS | YouTube | Videos novos | Credito 2400 | 2026-11`, ID `24492525046`. Ativada e qualificada; anúncio em análise. Três vídeos de 16/11, um anúncio/grupo, Brasil por presença, Português, In-stream/In-feed, sem parceiros/Shorts, CPV desejado R$ 0,02. Limite **total** R$ 2.400, 18/11/2026–01/01/2027; não é valor diário e o CPV é uma meta média, não teto por visualização.
- **Crédito:** promoção de R$ 2.400 conferida ativa, para futuros gastos de visualizações de vídeo, vencimento em 12/01/2027. O campo de créditos gastos ainda diz que os dados não estão disponíveis. Não afirmar abatimento integral, saldo reservado ou gasto realizado antes de conferir o faturamento posterior.
- **Preservado:** orçamentos/lances das campanhas anteriores e campanhas Meta sem reativação. Nenhuma nova versão do GTM, importação de conversão ou negativa foi aplicada nesta etapa de publicação.
- **Acompanhar:** aprovação dos anúncios, início de impressões, consumo real e abatimento do crédito. Publicação/ativação não comprova entrega nem resultados. Naquele momento, o GA4 do relatório estava consolidado até 15/11.

### Revisão de 01/12

- **Novembro completo:** selecione **Novembro completo** no filtro para 01–30/11. GA4: 4.298 sessões, 3.175 novos usuários, 478 recorrentes, 248 cliques de WhatsApp. O acumulado de 01/01 a 30/11 é uma consulta distinta. Intervalos personalizados seguem sujeitos à cobertura diária; não trate lacunas como zero.
- **Google Ads:** R$ 3.883,18 de 01 a 30/11. Loja com 75 cliques, sem registros de Contato e Lead telefônico nessas colunas. Outras ações não foram qualificadas. Visualizações e ações do YouTube não são leads.
- **LinkedIn Ads:** 144 seguidores pagos a R$ 7,22 no mês. Base da página e conteúdo orgânico mantêm suas datas próprias.
- **Meta Ads:** ranking de Reels orgânicos e anúncios anteriores separados. Publicada em 01/12 a campanha com destino ao perfil do Instagram; em processamento e sem gasto na conferência. A campanha anterior de visualizações ficou desligada.

### Histórico de setembro

- 🔎 **Google Ads:** setembro fechou com R$ 2.756,63, 193.863 impressões e CPC médio de R$ 0,29. Entre 29–30/09, a Busca de marca teve CTR de 8,05% e CPC de R$ 11,49, sem novo lead comercial no recorte.
- 🎯 **Conversões Google:** formulário, ligação e mensagem são metas comerciais da Busca. Ações de YouTube ficam separadas e nunca são apresentadas como leads.
- 💼 **LinkedIn Ads:** 10.713 seguidores na base pública; setembro gerou 74 seguidores pagos. Em 29–30/09, foram 12 seguidores a R$ 4,09 cada, com CTR de 4,67%.
- ⏸️ **Meta Ads:** campanhas desativadas na verificação de setembro. Os dados desse recorte são históricos.
- 📞 **Tracking:** telefone e WhatsApp oficiais usam (41) 3383-9290. O clique de WhatsApp foi validado com um único disparo no Tag Assistant.

## Plano de otimização sem aumento de preço

- 🎯 **LinkedIn:** preservar os cases que trouxeram 128 dos 140 seguidores no recorte auditado e revisar as duas pausas após sete a 14 dias. Priorizar custo por seguidor, não apenas taxa de cliques.
- 👥 **Audiência:** acompanhar frequência, custo por seguidor e divisão entre seguidores patrocinados e orgânicos antes de ampliar o público.
- 📐 **Google:** manter metas de vídeo separadas das metas comerciais. Formulário, ligação e WhatsApp orientam campanhas de Busca; inscrições e engajamentos do YouTube ficam fora da contagem de leads.
- 🔗 **Rastreamento:** padronizar UTMs com fonte, meio, campanha e anúncio em todos os links.
- 💰 **Verba:** não alterar orçamento diário, lance ou investimento total sem nova autorização.

## Reutilizar para futuros clientes

1. Duplique `ELOS_Relatorio_1S2026.html` e renomeie o arquivo com o cliente e o período.
2. No objeto `REPORT_CONFIG`, altere nome, ano, data de atualização e cor principal.
3. Troque o arquivo de logo e mantenha a mesma proporção do cabeçalho lateral.
4. Substitua os números somente com exportações identificadas por fonte e período.
5. Oculte canais que não fazem parte do contrato, mas preserve Site, Leads, Páginas, Blog/SEO e Comentários quando existirem dados.
6. Atualize `GA4_PRECISE` para habilitar o filtro diário do novo cliente.
7. Valide desktop, celular, todos os atalhos do filtro e o fechamento das origens antes de publicar.
8. Na análise editorial, substitua o JSON `linkedinContentData`, confira IDs únicos, fonte orgânica, formatos e classificações. Atualize limites de criação, textos de cobertura e a data da consulta. Não copie resultados ou recomendações da ELOS para outro cliente.

O modelo não depende do Looker Studio para abrir. Ele é um arquivo estático publicado no GitHub Pages, com dados incorporados e configuração visual centralizada.

## Orientação para a informática

1. Não editar manualmente os números visíveis sem atualizar também `GA4_PRECISE`.
2. Ao incorporar uma nova exportação, conferir os totais consolidados do GA4 e as 5 origens do relatório.
3. Publicar somente depois de testar período completo, um mês, últimos 7 dias e um intervalo personalizado.
4. Não inserir credenciais, tokens ou links de sessão no repositório.
5. O GitHub Pages publica a branch `main`; validar o workflow antes de enviar o link ao cliente.
6. No rodapé e nas seções de mídia, manter visíveis as datas diferentes de GA4, Google Ads, LinkedIn e Meta para evitar que o cliente compare períodos incompatíveis.

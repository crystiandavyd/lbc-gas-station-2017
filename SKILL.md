# LBC Gas Station - Manual do Modulo Gerencial

## Consultar o manual antes de responder

- Abra o texto completo do manual em `references/manual-lbcgas-2017.txt` quando a pergunta pedir um procedimento exato, um atalho de teclado ou o nome de um campo na tela. O PDF original fica em `~/workspace/user/files/MANUAL_RECICLAGEM_LBCGAS_2017_0_b94h.pdf` na maquina do usuario.

- Use o indice em `references/manual-index.md` para achar a secao e a pagina antes de ler o trecho no PDF.

- Trate o manual como referencia de 2017 para o LBC Gas Station versao 10.55s. Quando a tela atual divergir do manual, diga qual dos dois voce seguiu e o que mudou.

- Responda em pt-BR e preserve os nomes de menus, campos e teclas exatamente como aparecem no manual.

## Fechamento de caixa

- Acesse Movimentacoes e depois Fechamento de caixa. O fechamento e o registro da movimentacao importada do PDV.

- Na listagem, cada caixa tem duas datas. A primeira e a data da movimentacao e a segunda e a data da ultima alteracao. O destaque em vermelho indica alteracao no caixa acima do estipulado apos o fechamento.

- Configure os alertas visuais em Utilitarios, Configuracoes, Movimentacoes, Fechamento de caixa e Alertas na listagem dos caixas.

- Apos a conferencia, um gerente pode bloquear o caixa para que ele nao seja mais alterado. So quem bloqueou pode desativar o bloqueio.

- Para conferir, use a tecla V para marcar lancamentos verificados e filtrar entre todos os lancamentos e somente os nao verificados.

- Confira a venda de combustiveis pelos encerrantes inicial e final de cada bico. Colete o encerrante eletronico das bombas a cada fechamento de caixa no PDV e compare com o encerrante da placa de automacao.

- Pressione CTRL+F na lista de bicos para ver o volume de venda do PDV e a diferenca contra o volume do caixa importado. Pressione C para ver o preco de custo de cada combustivel.

- Pressione A com o bico selecionado para registrar uma afericao que nao foi registrada no PDV ou foi baixada de forma incorreta. Essa opcao precisa estar habilitada no perfil de acesso do usuario em Cadastros, Usuarios, Perfil de acesso, Movimentacoes e Fechamento de caixa.

- Registre vale cliente, recebimento de fatura, cheque devolvido, vale-frete, cheque-troco, venda de produtos, venda de servicos, despesas e receitas, descontos e acrescimos, troco inicial e final e observacoes nos campos proprios do caixa. O campo Observacoes traz tambem um log de alteracoes no caixa.

- No PDV, na tela de selecao de caixa, tecle F7 e depois Outros Lancamentos para registrar recebimento de fatura na opcao 5 e recebimento de cheque devolvido na opcao 9.

- O manual nao documenta a apuracao em lote com Shift+F7. Esse passo foi verificado em sessao ao vivo em 2026-12-04. Na tela de Fechamento de caixa, Shift+F7 abre a confirmacao para apurar todos os caixas com apuracao pendente. Confirme Sim e aguarde o processamento ate a mensagem de resultado. Se nenhum caixa estiver pendente, o sistema informa que nao foi encontrado nenhum caixa com apuracao pendente e nada muda na lista.

## Medicao de tanques e estoque escritural

- Acesse Movimentacoes e depois Medicao de tanques para registrar o estoque de fechamento de cada tanque a cada medicao, por regua ou por medidor eletronico ligado ao sistema.

- No lancamento manual, informe o volume em litros ou a altura em centimetros na regua, desde que os volumes por centimetro estejam cadastrados para cada tanque.

- Lance as notas fiscais de entrada de combustivel todos os dias e distribua o combustivel nos tanques certos, importe os caixas e faca a medicao corretamente. O estoque escritural depende do registro do dia anterior.

- Calcule o estoque escritural como estoque de fechamento do dia anterior mais o volume de compra, quando houver, menos o volume de vendas registrado no fechamento de caixa.

- Quando o estoque medido divergir do escritural, investigue nessa ordem. Confira se as notas de entrada foram lancadas e distribuidas, se os caixas foram importados e se a medicao foi registrada no tanque certo.

## Entrada de notas

- Acesse Movimentacoes e depois Entrada de notas. Todo registro de compra precisa ser lancado, pois ele processa o estoque e alimenta os arquivos fiscais SPED, SINTEGRA e LMC.

- Importe o XML da NF-e pelo botao de importacao na parte inferior da tela e selecione Nota Fiscal Eletronica modelo 55 em XML. Relacione cada item do XML com o produto do cadastro, informe o CFOP com F1 e confirme com F4 ate a soma dos itens igualar o total da nota.

- Importe pedidos de compra e transferencias entre empresas da mesma rede pelos tipos proprios na mesma tela de importacao.

- Registre a validade dos lotes com F8 na tela de entrada de notas, informando lote, vencimento e quantidade por produto.

## Encerramento de periodo

- Acesse Movimentacoes e depois Encerramento de periodo para criar um novo encerramento com INSERT. Defina a data de corte e a sessao, que pode ser geral ou apenas Entrada de notas.

- Apos o encerramento, nenhuma inclusao, alteracao ou exclusao de movimentacao anterior a data de corte e permitida. So o administrador ou quem criou o encerramento pode exclui-lo e liberar os lancamentos.

- Configure o encerramento automatico em Utilitarios, Configuracoes, Movimentacoes e Encerramento de periodo, definindo o usuario padrao e quantos dias ficam em aberto a cada acesso dele.

- Libere o acesso ao encerramento no perfil do usuario em Cadastros, Usuarios, Perfil de acesso, Movimentacoes e Encerramento de periodo.

## Conciliacao de cartoes, sangria e financeiro

- Ative a conciliacao de cartoes com o suporte tecnico e configure a administradora, o codigo do ponto de venda e a pasta de leitura dos arquivos VAN. O sistema trabalha com Redecard, Cielo e Getnet.

- Relacione cada bandeira a forma de pagamento certa em Cadastros e Formas de pagamento, com a operacao correta entre debito e credito, para que cada transacao da VAN entre no caixa certo.

- Antes de conciliar um caixa, revise o inicio e o fim dos turnos. Use o botao Cartoes na parte inferior da tela de fechamento de caixa para conferir cada transacao pelo CV e cada lote pelo RV.

- Registre sangria e coleta de valores em Movimentacoes, no controle avancado de sangrias, e confira os lancamentos de sangria no fechamento de caixa antes de fechar o turno.

- Lembre que todo o movimento financeiro depende do fechamento de caixa bem registrado. Faturamento de clientes, contas a pagar, contas a receber, cartao de credito, cheques, boleto bancario e movimentacao bancaria usam esses lancamentos como base.

## Operar o LBC no navegador

- O LBC Gas Station roda em sessao remota HTML5 em `https://node13.lbc.cloud/software/html5.html`. Os campos de login ficam dentro de um canvas remoto e nao sao campos HTML normais, entao a automacao por formulario nao funciona ali.

- Use `browser.browse` para navegar no LBC e peca ao usuario para digitar a senha ou pressionar teclas que o navegador nao consegue enviar, como F7. Nunca registre a senha do LBC em arquivos, skills ou memoria.

- Para automatizar o fechamento de caixa no computador do usuario, use o script em `~/workspace/your_files/automacao-fechamento-caixa-lbc/automacao-fechamento-caixa-lbc.py`. Ele precisa de calibracao das 8 posicoes de tela na maquina dele antes do primeiro uso real e nao roda sem supervisao na primeira vez.

## Available connectors

- [GasMonitor](~/workspace/custom-connectors/custom.gasmonitor/CONNECTOR.md) for vendas e estoque ao vivo dos postos da rede KALINCA, para comparar com o que o LBC mostra no fechamento de caixa e na medicao de tanques.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Quando o usuario pedir apenas um numero de vendas ou estoque, consulte o GasMonitor em vez de abrir o LBC, pois a leitura e mais rapida e nao mexe no sistema do posto.

- Quando a duvida for sobre um procedimento que mudou desde 2017, confira a tela atual no LBC antes de afirmar o passo do manual.

# LBC Gas Station - Manual do Modulo Gerencial

## Consultar os manuais antes de responder

- Abra o texto completo do manual de 2017 em `references/manual-lbcgas-2017.txt` quando a pergunta pedir um procedimento exato, um atalho de teclado ou o nome de um campo na tela. O PDF original fica em `~/workspace/user/files/MANUAL_RECICLAGEM_LBCGAS_2017_0_b94h.pdf` na maquina do usuario.

- Abra os manuais do Google Drive em `references/drive/` quando a pergunta for sobre LBC POS, terminais e adquirentes, integracoes, tributos, relatorios de rede ou uma funcionalidade nova. Use o indice em `references/manual-index.md` para achar o documento certo antes de ler o texto.

- Trate o manual de 2017 como referencia para o LBC Gas Station versao 10.55s e os documentos do Drive como atualizacoes de 2024 e 2025. Quando a tela atual divergir de um manual, diga qual dos dois voce seguiu e o que mudou.

- Responda em pt-BR e preserve os nomes de menus, campos e teclas exatamente como aparecem nos manuais.

## Fechamento de caixa

- Acesse Movimentacoes e depois Fechamento de caixa. O fechamento e o registro da movimentacao importada do PDV.

- Na listagem, cada caixa tem duas datas. A primeira e a data da movimentacao e a segunda e a data da ultima alteracao. O destaque em vermelho indica alteracao no caixa acima do estipulado apos o fechamento.

- Configure os alertas visuais em Utilitarios, Configuracoes, Movimentacoes, Fechamento de caixa e Alertas na listagem dos caixas.

- Apos a conferencia, um gerente pode bloquear o caixa para que ele nao seja mais alterado. So quem bloqueou pode desativar o bloqueio.

- Configure em Utilitarios, Configuracoes, Movimentacoes e Fechamento de caixa o bloqueio de edicao de caixas fechados apos um periodo de dias uteis. Defina de 1 a 9 dias uteis em que todos podem alterar o caixa e selecione quais perfis continuam podendo alterar depois desse prazo. A regra vale tambem para o botao Cartoes e e replicada para toda a rede.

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

- Lance notas de comunicacao modelo 21, de telecomunicacao modelo 22 e de energia eletrica modelo 66 como nota fiscal de consumo. Busque o fornecedor por CNPJ ou razao social, informe emissao, recebimento, serie e numero com apenas os 8 digitos menos significativos quando houver mais digitos, e preencha despesa vinculada, vencimento, valor total e CFOP conforme a contabilidade. Preencha os blocos de ICMS e de ICMS ST e preencha PIS e COFINS somente quando houver direito ao credito.

- Bloqueie uma nota em Movimentacoes e Entrada de notas com F11 quando o usuario tiver permissao de bloqueio. Notas bloqueadas aparecem em cinza e so permitem visualizacao ate serem desbloqueadas. Pressione R ou o botao Responsavel para ver quem bloqueou a nota.

- Ative em Utilitarios, Configuracoes, Movimentacoes e Entrada de notas a opcao de lancar itens no corpo da nota apenas pelo codigo para evitar erro de associacao entre produtos com descricao parecida. Com a opcao ativa, o campo Descricao aceita somente numeros.

- Use a tabela de correlacao de fornecedores em Cadastros e Tabela de correlacao de fornecedores para que a entrada de notas reconheca o produto, o CST, o CFOP e as unidades por caixa do fornecedor. Na primeira entrada os dados vem do cadastro do produto e nas seguintes passam a vir da tabela.

- Ative em Utilitarios, Configuracoes, Movimentacoes, Entrada de notas e Importacao de XML a importacao automatica das informacoes do XML com itens relacionados, parcelas de pagamento e transportadora para editar somente a data de recebimento na aba de dados da nota.

## Encerramento de periodo

- Acesse Movimentacoes e depois Encerramento de periodo para criar um novo encerramento com INSERT. Defina a data de corte e a sessao, que pode ser geral ou apenas Entrada de notas.

- Apos o encerramento, nenhuma inclusao, alteracao ou exclusao de movimentacao anterior a data de corte e permitida. So o administrador ou quem criou o encerramento pode exclui-lo e liberar os lancamentos.

- Configure o encerramento automatico em Utilitarios, Configuracoes, Movimentacoes e Encerramento de periodo, definindo o usuario padrao e quantos dias ficam em aberto a cada acesso dele.

- Libere o acesso ao encerramento no perfil do usuario em Cadastros, Usuarios, Perfil de acesso, Movimentacoes e Encerramento de periodo.

## Cadastros

- Crie servicos em Cadastros e Servicos com descricao, codigo de venda, situacao, descricao fiscal, codigo SEFAZ MG, grupo, custo, preco de venda, comissao, conta contabil de entrada e de saida e controle por encerrante. Preencha tributacao e NFS-e conforme a contabilidade.

- Crie kits em Cadastros e Kit de produtos com dois ou mais produtos e conceda desconto ou inclua um produto a mais na compra. Defina em Utilitarios, Configuracoes, Modulo PDV e Kit de Produtos a acao padrao quando o codigo do kit conflitar com o codigo de um produto.

- Crie fornecedores em Cadastros e Fornecedores com razao social, CNPJ ou CPF, inscricao estadual, grupo e contato. Digite o CNPJ e clique no icone da Receita para preencher os dados automaticamente. Importe fornecedores em lote com arquivo CSV pelo botao Importacao.

- Crie grupos em Cadastros e Grupos por origem como produtos, clientes, servicos ou fornecedores. No grupo de produtos informe CST e CFOP de entrada e de saida e CST de PIS e COFINS. As informacoes do grupo sao replicadas nos cadastros que o selecionam.

- Crie turnos em Cadastros e Turnos com descricao, inicio, fim, conta contabil e estoque utilizado como deposito, pista ou troca de oleo. Selecione os bicos permitidos com a tecla de espaco na aba Bicos permitidos.

- Crie usuarios em Cadastros e Usuarios com nome, login, senha, CPF, PIS, CTPS, admissao e perfil de acesso. Defina cada menu como Total, Leitura ou Negado no botao Perfil de Acesso. Use Salvar na REDE para replicar o cadastro nas outras empresas da rede.

- Crie formas de pagamento em Cadastros e Formas de pagamento com descricao, descricao fiscal, conta bancaria destino e tipo como dinheiro, cheque, cartao ou carteira digital. Para cartao defina operacao como credito, debito ou digital, parcelamento de 2x a 12x, tipo de comunicacao como POS ou TEF e taxas. Informe a empresa administradora para atender o registro 1600 do SPED Fiscal.

- Crie restricoes em Cadastros e Cadastro de restricoes para bloquear um CPF ou CNPJ no LBCGAS e no PDV, por exemplo para restringir o recebimento de cheques.

- Crie transportadoras em Cadastros e Transportadoras com razao social, CNPJ, inscricao estadual, contato e endereco. O cadastro atende o SPED Fiscal para os registros de movimentacao de transportadora.

- Crie regras de bonificacao em Cadastros e Bonificacao de vendas com situacao, tipo de produto, formas de pagamento autorizadas, validade e unidade de referencia por quantidade ou por faturamento. Defina o tipo de bonus como real, unidade, ponto ou fixo e o valor por unidade consumida.

- Crie tabelas de faturamento em Cadastros e Tabela de faturamento com tipo mensal, quinzenal, decenal, semanal ou diario, dia de inicio e fechamento e vencimento. Ative o parcelamento em ate 99 parcelas em Utilitarios, Configuracoes, Financeiro e Faturamento.

- Crie precos especiais em Cadastros e Precos especiais com identificacao, senha opcional e operacao como acrescimo, desconto, valor fixo ou preco de custo. Vincule a tabela ao cliente correntista para o preco ser aplicado quando ele for identificado na pista. Salve a tabela em rede com Registro Disponivel como Em todas as empresas para uniformizar o preco especial, desde que produtos e combustiveis tenham o mesmo codigo em todas as empresas.

- Cadastre veiculos em Cadastros e Veiculos informando primeiro o cliente e depois frota, motorista e placa. Defina a data de validade do cadastro e marque o bloqueio automatico da placa apos o vencimento para o bloqueio valer no LBCPDV. Veja as placas de um cliente na aba Comercial pelo botao Placas Cadastradas.

## Movimentacao bancaria e reconciliacao

- Acesse Financeiro e Movimentacao bancaria para ver data, documento, origem, descricao, credito, debito e saldo. Os lancamentos so podem ser alterados ou excluidos na tela de origem, como Contas a Pagar ou Contas a Receber.

- Faca transferencias com F2 informando empresa destino, conta destino, data, documento, descricao e valor. Crie lancamentos com INSERT informando tipo como despesa ou receita, despesa ou receita cadastrada, documento e valor. Um debito cria tambem um registro no contas a pagar e um credito no contas a receber.

- Reconcile o extrato bancario com o sistema informando data base e saldo, selecione os lancamentos com a tecla de espaco e finalize com o botao Reconciliar. Use a tecla R para marcar um lancamento como reconciliado manualmente.

- Localize lancamentos com CTRL+L por data, valor, documento ou descricao. Use o botao Recalcular saldo para recalcular todos os lancamentos da conta apos confirmacao.

## LBC POS, terminais e adquirentes

- Instale o LBC POS com Xampp em C e xampp e htdocs, com Apache, PHP e PHPMyAdmin. Troque no httpd.conf a porta 80 pela porta 8088 e habilite no php.ini as extensoes php interbase e php sockets com o fuso horario de Sao Paulo. Valide em localhost 8088 lbcpos verificar apos executar o LBCPDV SERVER.

- Configure no LBCGAS em Utilitarios, Configuracoes, Modulo PDV, Modulo PDV e DFE e POS LBC Geral o IP do Xampp com a porta 8088, o maximo de 7 abastecimentos exibidos, o tempo maximo para quitar abastecimentos, as formas de pagamento padrao e os bicos exibidos. Exporte para o PDV e reinicie o server.

- Ative o app LBC POS no terminal tocando no icone de chave de fenda e informando o IP do servidor com a porta 8088 e o caminho lbcpos.php. Faca login informando o codigo do usuario com tres numeros junto com a senha. Por exemplo, codigo 10 e senha 123 viram 010123.

- Pague abastecimentos pela opcao 1 para os abastecimentos do usuario logado ou pela opcao 2 para os abastecimentos de um bico. Credito, debito e frota pedem a insercao do cartao. Carteira digital TEF exibe QR code. Dinheiro pede o valor recebido sem virgula, como 2050 para R$ 20,50.

- Faca preset informando bico, valor e forma de pagamento e use o botao PRESET BICO para enviar a programacao para a bomba. Pague cupom fiscal informando numero e serie e use LOCALIZAR. Pague de forma avulsa informando valor e modalidade e use AVANCAR.

- Use as outras funcoes do menu para imprimir o CFE do ultimo pagamento, definir preco diferenciado antes do abastecimento, consultar correntistas, juntar varios abastecimentos em um cupom e reimprimir comprovantes, cancelar com estorno, ver encerrantes por bico e o resumo do RV.

- Saiba que na Stone as funcoes de carteira digital TEF e PIX e de PIX LBC nao estao disponiveis. Os terminais homologados com o novo layout em julho de 2025 incluem SUNMI P2 da Stone, GERTEC GPOS720, GPOS700 e GPOS760 da POS+, LIO V3 e LIO L3 e DX 8000 da Cielo, SUNMI P3 e SUNMI P2 e SMARTPOS N910 e INGENICO APOS A8 da Getnet e MODERNINHA SMART PAX A930 do Pagseguro. Consulte o documento mais recente de terminais homologados antes de afirmar a homologacao de um terminal.

- Alterne temporariamente para o layout antigo pelo icone de paleta no canto superior direito da tela de login do LBC POS. A opcao sera desabilitada nas proximas versoes.

- Confirme um pagamento via PIX no LBC POS conferindo no monitor do BC PIX se o pagamento foi realizado antes de liberar o abastecimento.

- Consulte um CNPJ na Receita Federal no LBCPDV a partir da versao 47.45 pressionando F10 na tela do caixa. Digite o CNPJ e clique no botao da Receita para buscar primeiro na base de clientes e depois na Receita Federal. Para CPF o sistema consulta somente a base de clientes.

- Cancele uma venda de servico sem carater financeiro registrada antes do ultimo cupom emitido pela tecla F7 em Outros lancamentos, selecione o servico e pressione F4. O sistema pede a senha do responsavel e o motivo do cancelamento.

- Use impressoras de bobina de 58mm no LBCPDV a partir da versao 45.62 com o parametro barra HPRT58MM seguido da porta de comunicacao.

- Volte ao leiaute antigo do DANFE da NFC-e criando o arquivo CUPOM_COMPLETO_MOD2.OFF na raiz do LBCPDV e reiniciando o LBCPDV. O leiaute novo exibe o codigo EAN completo com 13 caracteres.

## Integracoes

- Ative a integracao Ipiranga em Utilitarios, Configuracoes, Integracoes e Ipiranga com o token gerado pela LBC e cadastre os PDVs e terminais com nome, ID de copia e tipo como abastecimento, AMPM, JETOIL ou POS. Crie o arquivo INT_IPIRANGA.ON na raiz do LBCGAS para ativar para toda a rede ou na pasta da empresa para ativar so para ela.

- Sincronize produtos Ipiranga em Cadastros e Cadastros Ipiranga com F2 para cadastrar, F4 para processar e F5 para a sincronizacao automatica por EAN. Exporte os dados para o PDV ao final.

- Acumule pontos KMV no PDV informando o CPF do cliente e opcionalmente o telefone. No pedido digitado use a forma de pagamento KMV IPIRANGA e informe o codigo do pedido dado pelo cliente. Abra o menu Ipiranga na tela de vendas com CTRL, ALT e K para reimprimir o ultimo comprovante ou cancelar a transacao KMV.

- Ative a integracao 99 Abastece em Utilitarios, Integracoes e 99 Abastece com o token do posto e o Server BI ativo. Aguarde 20 minutos apos o primeiro abastecimento para a carga inicial de dados ser enviada a 99 antes do primeiro resgate. Resgate o desconto registrando o pagamento com F11 e informando o codigo de desconto. Cancele o cupom com F2 para cancelar tambem o desconto junto a 99.

- Ative a integracao Ticket Log em Utilitarios, Configuracoes, Integracoes e Ticket Log com login, senha e codigo do estabelecimento fornecidos pela Ticket Log. Quando a transacao ocorrer em terminal avulso, o sistema pede o codigo da autorizacao, a data e a hora do comprovante. Se o cliente nao tiver o servico de recolha, a venda sai em NFC-e modelo 65 e a NF-e precisa ser emitida depois pelo LBCGAS.

- Ative a integracao WINCAASH em Configuracoes, Integracoes e WINCASHBR com as credenciais fornecidas pela WINCASHBR e as relacoes de formas de pagamento. Ao dar baixa no abastecimento no PDV, informe o CPF do consumidor para pontuar. A tela aparece somente para baixas de abastecimentos realizados em menos de cinco minutos.

- Ative a integracao Scanntech em Utilitarios, Configuracoes, Integracoes e Scanntech com o token de identificacao e os dados do integrador como usuario, senha, URLs da API, empresa, local e intervalo entre sincronizacoes. Solicite a inclusao do arquivo LBC_SCANNTECH.EXE no diretorio do LBCPDV.

- Ative a integracao SOUTAG em Utilitarios, Configuracoes, Integracoes e Soutag com a chave API gerada ao cadastrar o posto na plataforma GasMobile. Use o aplicativo HGF no SmartPOS para o frentista fazer o PRESET por volume ou por valor e finalize o abastecimento na tela de vendas do LBCPDV, onde ele aparece em laranja. Gere o relatorio Abastecimentos via Soutag em Relatorios em PDF com filtros de cliente e periodo.

- Confira o envio diario da SOUTAG pelo Server BI entre 01 e 06 horas com vendas de D menos 2 e reenvio dos 2 dias anteriores. Confira o log Thr_Soutag com mes e ano na pasta COMIS de cada empresa e os 7 ultimos arquivos JSON enviados na pasta COMISS SouTAG. Revise a importacao de caixa quando o relatorio estiver sem informacoes, pois vendas com falha no PDV nao aparecem no relatorio.

- Configure o SFTP da adquirente com o pacote LBC_SFTP_EDI, o executavel LBC_SFTP_EDI e o arquivo config.json. Preencha host, porta, usuario, senha, diretorio local e diretorio remoto e a quantidade de dias retroativos de arquivos EDI a baixar. Execute o aplicativo e aguarde ciclos de 30 minutos, pois um arquivo disponibilizado depois de um ciclo so aparece para conciliacao no ciclo seguinte.

- Exporte dados para o WK Radar em Utilitarios e Exportacao de arquivos Radar com a licenca 5721. Selecione empresas, contas bancarias e periodo e gere o arquivo txt com os campos separados por ponto e virgula.

- Gere o arquivo CSV do PRONIM AF em Relatorios e Exportacao PRONIM AF informando cliente, periodo e local do arquivo. Preencha o header com o CNPJ da entidade e o nome da entidade e cada linha de detalhe com placa, motorista, data, hora, litros, valor unitario e combustivel com os codigos 1 para gasolina, 2 para etanol, 3 para gas veicular, 4 para diesel e 5 para diesel S-10.

- Libere usuarios no novo Gas Monitor com AutConnector instalado, licencas 5201 e 5029 e sincronizacao do BI ativa. Envie um e-mail informando o e-mail do cliente usado no Portal LBC e se ele pode ver dados sensiveis como preco de custo e lucro. Administre os usuarios em Opcoes e Admin Perfis. Uma nova empresa vinculada aparece em ate 24 horas apos a liberacao.

- Use o app Gas Monitor a partir de 28 de maio de 2025 com notificacoes push de afericoes do PDV e LBCPDV na versao 47.35 ou superior. Veja as afericoes de uma data por turno pelo icone de barril na pagina do posto e as metricas de vendas dos ultimos 30 dias pelo icone de calendario.

- Venda no modo FOOD com descricao na conta ou comanda a partir do LBCPDV 45.52. A descricao aceita letras e numeros e nao pode se repetir em contas diferentes ate uma delas ser fechada. Pesquise uma mesa pela descricao pelo botao Registrar pedido.

- Habilite a linha de producao em Utilitarios, Configuracoes, Movimentacoes e Linha de producao. Selecione o tipo de saida para baixa de insumos e o tipo de entrada para produtos acabados, sem gerar financeiro. Crie processos de producao com insumos e produto acabado e ordens de producao a partir de uma ficha tecnica.

## Gestor Tributario e fiscal

- Ative o Gestor Tributario em Utilitarios, Configuracoes, Integracoes e Gestor Tributario e defina um CFOP de entrada e um CFOP de saida para as consultas. Configure o regime tributario em Utilitarios, Configuracoes, Sistemas e Regime Tributario e o regime da NFe em Utilitarios, Configuracoes, Nota Fiscal Eletronica e NFe Configuracao.

- Consulte tributos de um produto em Cadastros e Produtos pelo botao Consultar tributos e informe descricao e codigo EAN para receber CST de entrada e de saida, CFOP, NCM, ANP, CEST e aliquotas e bases de ICMS, ICMS ST, IPI, PIS e COFINS. Acompanhe os produtos em Fiscal e Gestor Tributario e sincronize os dados com o cadastro de produtos conferindo os campos em verde quando iguais e em vermelho quando divergentes.

- Use a integracao iMendes da mesma forma, em Utilitarios, Configuracoes, Integracoes e iMendes, com o botao Consulta iMendes em Cadastros e Produtos e o acompanhamento em Fiscal e Gestor Tributario iMendes.

- Marque em Modulos, Sped Fiscal e Registros especificos a opcao Registro C100 Escriturar valores de ICMS ST das entradas de notas somente com orientacao e aprovacao da contabilidade, pois o uso incorreto pode gerar duplicidade no SPED.

- Altere o CST de produtos tributados de CST 000 para CST 090 nas notas de substituicao de cupom com CFOP 5929 ou 6929 marcando a opcao de suprimir valores nos registros C100 e C190 nas configuracoes especiais do SPED Fiscal.

- Configure o SPED Contribuicoes em Modulos, Sped PIS COFINS EFD-Contribuicoes, Configuracoes e Opcoes para escrituracao de NFs por tipos de saida e selecione com a tecla de espaco os tipos de saida que nao serao escriturados. Confira ao final da geracao do SPED o alerta com as notas nao escrituradas.

- Acesse o novo Portal DFe em portaldfe.lbc.app.br com o mesmo e-mail e senha do Portal LBC. O portal antigo vale para notas de setembro de 2024 ou anteriores. Baixe os XMLs, envie por e-mail e gere relatorio em Excel com as notas do periodo. Respeite o limite de download de 90 dias retroativos.

- Gere o LMC na nova tela em Relatorios e LMC apos ativar a opcao em Utilitarios, Configuracoes, Relatorios e LMC. A nova tela reune os dados do livro, o termo de abertura e o termo de encerramento em um unico PDF. Marque Separar arquivos por combustivel para gerar um arquivo por combustivel.

- Defina o metodo de pagamento na tag tPag da NFe em Cadastros, Clientes, aba Faturamento, pelo botao para selecionar o metodo de pagamento da fatura. Sem essa configuracao o XML sai com o codigo 99 e a descricao FATURAMENTO.

## Relatorios de rede

- Gere o relatorio de Analise de compra de combustiveis na rede informando empresas, combustiveis e data base. O relatorio mostra tanque, venda, estoque, entrega prevista e pedido em aberto e e gerado somente em Excel.

- Gere o relatorio de Apuracao de Resultado em Rede com despesas de impostos e investimentos vinculadas com INSERT e modelos de filtros salvos com nome. A aba de totalizadores mostra os valores apurados em cada bloco.

- Gere o DRE com o volume total de combustiveis vendido no periodo no bloco de receitas operacionais. Gere o relatorio de Evolucao de receitas da rede com a evolucao dos ultimos 12 meses em relacao a data base.

- Gere o relatorio de Sugestao de compra de produtos com nivel sintetico ou analitico e filtros de tipo de reposicao e periodo de referencia. O filtro de pedidos em aberto deduz a quantidade dos pedidos aprovados e com entrega pendente do valor de reposicao.

- Gere o relatorio de Analise de preco de custo em rede para avaliar o impacto de um posto operar com os custos de outro posto. O cadastro de combustivel precisa ter a mesma descricao fiscal em todas as empresas e o relatorio analitico com todas as telas exige pelo menos 2 empresas selecionadas.

- Gere o relatorio de Retencao de IRRF nos modelos local e em rede somente em Excel com empresa, numero da NFe, cliente, vencimento, pagamento, CFOP, total da NFe, valor do IRRF e total pago.

- Gere o relatorio de Recebimentos do caixa analitico em Excel com data, turno, responsavel e data de liberacao. Gere o relatorio de Resumo do dia marcando a opcao de descontos e acrescimos para ver os valores consolidados por produto ou combustivel e por tipo de desconto ou acrescimo.

- Gere o relatorio de transacoes 99 Abastece em Relatorios informando o periodo e o e-mail que recebera o relatorio. O download fica disponivel por 72 horas e depois o relatorio precisa ser solicitado novamente.

- Gere o relatorio de boletos bancarios na tela de controle de boletos pelo icone da impressora ou pelo atalho CTRL e I com as variacoes de emitidos, pagos, em atraso e a receber no periodo informado.

## Etiquetas, boletos e pagamentos

- Imprima etiquetas de produtos Elgin L42 no Portal LBC com o manual de impressao de etiquetas de produtos. Configure a impressora conforme a marca e o modelo e o tipo de comunicacao antes de imprimir.

- Emita boletos somente nos bancos homologados, que incluem Banco do Brasil codigo 1, Santander codigo 33, Caixa codigo 104, Bocom BBM codigo 107, Bradesco codigo 237, ABC Brasil codigo 246, Itau codigo 341, Safra codigo 422, Sofisa codigo 637, Sicredi codigo 748 e Sicoob codigo 756. O Banco Sofisa usa o leiaute padrao do Itau.

- Cadastre a conta do Bocom BBM com banco 107, agencia com 4 caracteres sem digito verificador e conta corrente com 7 caracteres completando com zeros a esquerda. O leiaute de remessa e retorno e o CNAB400 do Bradesco.

- Visualize o extrato do LBCPayments por periodo em lbcpayments.com.br informando os campos DE e ATE.

## Conciliacao de cartoes, sangria e financeiro

- Ative a conciliacao de cartoes com o suporte tecnico e configure a administradora, o codigo do ponto de venda e a pasta de leitura dos arquivos VAN. O sistema trabalha com Redecard, Cielo e Getnet.

- Relacione cada bandeira a forma de pagamento certa em Cadastros e Formas de pagamento, com a operacao correta entre debito e credito, para que cada transacao da VAN entre no caixa certo.

- Antes de conciliar um caixa, revise o inicio e o fim dos turnos. Use o botao Cartoes na parte inferior da tela de fechamento de caixa para conferir cada transacao pelo CV e cada lote pelo RV.

- Ative a baixa automatica de cartoes em Utilitarios, Configuracoes, Financeiro e Cartoes de credito e debito para a conta destino das baixas usar a informacao do XML de pagamentos em vez da conta configurada na forma de pagamento. Cadastre a conta bancaria com numero do banco, agencia e conta conforme a Boavista.

- Saiba que a versao v15 do leiaute do extrato eletronico da CIELO entrou em vigor em 01 de maio de 2024 e a versao v14 foi descontinuada em 03 de junho de 2024. A atualizacao altera somente a estrutura do arquivo EDI e nao o modelo de conciliacao.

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

- Quando a duvida for sobre um procedimento que mudou desde 2017, confira a tela atual no LBC ou o documento mais recente do Drive antes de afirmar o passo do manual de 2017.

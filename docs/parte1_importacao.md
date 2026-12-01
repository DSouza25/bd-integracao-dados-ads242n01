# Parte 1: Documentação do processo de importação

## Ferramenta utilizada
| Dbeaver | LibreOffice | VS Code | Claude AI | Editor de texto nativo Linux | MySQL | Github |
| --- | --- | --- | --- | --- | --- | --- |

## Estrutura da planilha

| Aba | Coluna | Tipo | Observação |
| --- | --- | --- | --- |
| venda | venda_id | Inteiro | Identificador da venda |
| venda | data_emissao | Data (dd/mm/aa) | Data de emissão da venda |
| venda | horariomov | Texto (hh:mm:ss) | Horário do movimento; armazenado como texto |
| venda | produto_id | Texto (ex.: P1) | Código do produto |
| venda | qtde_vendida | Inteiro | Quantidade vendida |
| venda | valor_unitario | Decimal (2 casas) | Valor unitário de venda |
| venda | filial_id | Inteiro | Código da filial |
| venda | item | Inteiro | Número do item |
| venda | unidade_medida | Texto (ex.: UN) | Unidade de medida |
| pedido_compra | pedido_id | Inteiro | Identificador do pedido |
| pedido_compra | data_pedido | Data (dd/mm/aa) | Data do pedido |
| pedido_compra | item | Inteiro | Número do item |
| pedido_compra | produto_id | Texto (ex.: P1) | Código do produto |
| pedido_compra | descricao_produto | Texto | Descrição do produto |
| pedido_compra | ordem_compra | Inteiro | Número da ordem de compra |
| pedido_compra | qtde_pedida | Inteiro | Quantidade pedida |
| pedido_compra | filial_id | Inteiro | Código da filial |
| pedido_compra | data_entrega | Data (dd/mm/aa) | Data de entrega |
| pedido_compra | qtde_entregue | Inteiro | Quantidade entregue |
| pedido_compra | preco_compra | Decimal (2 casas) | Preço de compra |
| pedido_compra | fornecedor_id | Inteiro | Código do fornecedor (aqui numérico) |
| entradas_mercadoria | data_entrada | Data (dd/mm/aa) | Data de entrada da mercadoria |
| entradas_mercadoria | nro_nfe | Texto (ex.: NFE1) | Número da nota fiscal |
| entradas_mercadoria | item | Inteiro | Número do item |
| entradas_mercadoria | produto_id | Texto (ex.: P1) | Código do produto |
| entradas_mercadoria | descricao_produto | Texto | Descrição do produto |
| entradas_mercadoria | ordem_compra | Inteiro | Número da ordem de compra |
| entradas_mercadoria | qtde_recebida | Inteiro | Quantidade recebida |
| entradas_mercadoria | filial_id | Inteiro | Código da filial |
| entradas_mercadoria | custo_unitario | Decimal (2 casas) | Custo unitário |
| produtos_filial | filial_id | Inteiro | Código da filial |
| produtos_filial | idproduto | Texto (ex.: P1) | Código do produto (nome diferente de produto_id nas outras abas) |
| produtos_filial | descricao | Texto | Descrição do produto |
| produtos_filial | estoque | Inteiro | Quantidade em estoque |
| produtos_filial | preco_unitario | Decimal (2 casas) | Preço unitário |
| produtos_filial | preco_compra | Decimal (2 casas) | Preço de compra |
| produtos_filial | preco_venda | Decimal (2 casas) | Preço de venda |
| produtos_filial | idfornecedor | Texto (ex.: F8) | Código do fornecedor (aqui texto com prefixo F) |
| fornecedor | idfornecedor | Texto (ex.: F1) | Código do fornecedor |
| fornecedor | razao_social | Texto | Razão social do fornecedor |

## Erros encontrados no DDL e como foram corrigidos

| Tabela | Erro | Correção |
| --- | --- | --- |
| entradas_mercadoria | Atributo 'ordem_compra' não encontrado | adicionar o atributo à tabela |
| produtos_filial | Erro de sintaxe - Faltava um ',' no fim do atributo idfornecedor | Adição da vírgula |
| produtos_filial | Atributo indicado não existe - estava com o nome trocado | Atributo indicado modificado para o nome correto |
| produtos_filial | atributo chamado na chave não existe | atributo adicionado a estrutura da tabela |
|  |  |  |

## Erros encontrados no script de importação e como foram corrigidos

| Erro | Efeito | Correção |
| --- | --- | --- |
| Nome do banco de dados incorreto | retorna que a tabela inexistente | alteração do nome do banco no script |
| Nome incorreto da coluna - idforncedor | Falha na inserção de dados | Alteração da coluna de idforncedor para idfornecedor |
| Erro na inserção de dados devido a duplicidade na pk | Rollback das operações | Ajuste na estrutura da tabela para evitar duplicidade |
| Nome incorreto da coluna - decricao | Falha na inserção de dados + Rollback das operações | Alteração da coluna de decricao para descricao |
| Nome incorreto da coluna - produto_id | Falha na inserção de dados + Rollback das operações| Alteração da tabela de produto_id para idproduto |
| Nome incorreto da coluna - idfonecedor | Falha na inserção de dados + Rollback das operações| Alteração da tabela de idfonecedor para idfornecedor |
| Tipo de dado incompatível idfornecedor | Falha na inserção de dados + Rollback das operações| Alteração do tipo de dado na coluna |
| Função 'excel_para_data' com conversão errada | Dados inseridos sempre como 'Null' | Ajuste na mudança de conversão |
|  |  |  |

## Tratamentos aplicados aos dados

(conversão de tipos, validações, normalizações)

## Conferência final

| Tabela | Linhas na planilha | Linhas no banco |
| --- | --- | --- |
| fornecedor | 21 | 20 |
| produtos_filial | 21 | 20 |
| pedido_compra | 39 | 38 |
| entradas_mercadoria | 21 | 20 |
| venda | 34 | 33 |

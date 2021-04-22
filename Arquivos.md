## Arquivos que serão utilizados para a importação dos dados

> Todos os arquivos devem ser informados

> A primeira linha do arquivo deve conter os nomes das colunas

> Todas as datas devem ser informadas no formato dd/mm/aaaa

> Campos do tipo boolean devem ser informado S ou N

> Para consultar o dicionario de dados, consulte o [arquivo](https://github.com/GrupoBRA/Import-Doc/blob/main/dicionario_dados.xls)

> Campos marcados com * são obrigatórios

### Arquivos:
 - dados_sociais.csv
 - telefones.csv
 - enderecos.csv
 - emails.csv
 - ctps.csv
 - ctps_contratos.csv
 - ctc.csv
 - ctc_contratos.csv
 - dependentes.csv
 - dados_servidores.csv
 - dados_servidores_pensionista.csv
 - lotacoes.csv
 - cargos.csv
 - historico_contribuicao.csv
 - ultima_remuneracao.csv


### Dados Sociais
 - col A - cpf* (apenas numeros, com 11 caracteres)
 - col B - nome*
 - col C - nome_social
 - col D - data_nascimento* (dd/mm/aaaa)
 - col E - sexo* (M, F ou O)
 - col F - nome_pai
 - col G - nome_mae
 - col H - estado_civil
 - col I - raca_cor
 - col J - tipo_pne
 - col K - grau_pne
 - col L - data_pne
 - col M - data_obito
 - col N - naturalidade (informar código da cidade)
 - col O - nacionalidade (informar código do país)
 - col P - escolaridade
 - col Q - observacao
 - col R - rg
 - col S - rg_orgao_emissor (SSP)
 - col T - rg_uf (CE)
 - col U - rg_data_emissao
 - col V - ppn
 - col W - ppn_data_emissao
 - col X - titulo_eleitor
 - col Y - titulo_eleitor_zona (*obrigatório quando informado titulo_eleitor)
 - col Z - titulo_eleitor_secao (*obrigatório quando informado titulo_eleitor)
 - col AA - titulo_eleitor_data_emissao
 - col AB - titulo_eleitor_localidade (informar código da cidade)
 - col AC - cnh
 - col AD - cnh_categoria
 - col AE - cnh_validade
 - col AF - cnh_data_emissao
 - col AG - cnh_data_permissao
 - col AH - cnh_localidade (informar código da cidade)
 - col AI - cnh_observacao
 - col AJ - reservista
 - col AK - reservista_data_emissao
 - col AL - certidao_nascimento
 - col AM - certidao_nascimento_livro
 - col AN - certidao_nascimento_pagina
 - col AO - certidao_casamento
 - col AP - certidao_casamento_livro
 - col AQ - certidao_casamento_pagina
 - col AR - carteira_conselho_numero
 - col AS - carteira_conselho_nome
 - col AT - carteira_conselho_data_emissao
 - col AU - carteira_conselho_data_validade

### telefones
 - col A - cpf*
 - col B - ddi (assume 55 quando não informado)
 - col C - ddd*
 - col D - numero*
 - col E - tipo
 - col F - classificacao
 - col G - observacao

### enderecos
 - col A - cpf*
 - col B - cep*
 - col C - tipo_logradouro
 - col D - logradouro*
 - col E - numero
 - col F - complemento
 - col G - bairro*
 - col H - cidade*
 - col I - uf*
 - col J - classificacao
 - col K - observacao

### emails
 - col A - cpf*
 - col B - email*
 - col C - classificacao

### ctps
 - col A - cpf*
 - col B - numero*
 - col C - serie*
 - col D - data_emissao*
 - col E - uf*
 - col F - ctps_id* (usado para inserir contratos)

### ctps_contratos
 - col A - ctps_id*
 - col B - data_inicio*
 - col C - data_fim
 - col D - cnpj

### ctc
 - col A - cpf*
 - col B - numero*
 - col C - data_emissao*
 - col D - emitente*
 - col E - cnpj*
 - col F - ctc_id* (usado para inserir contratos)

### ctc_contratos
 - col A - ctc_id*
 - col B - sem_contribuicao (S/N)
 - col C - sem_contribuicao_motivo
 - col D - data_inicio*
 - col E - data_fim*
 - col F - dias_descontar*
 - col G - dias_liquidos*
 - col H - iniciativa*
 - col I - regime*
 - col J - empregador
 - col K - cargo
 - col L - cargo_especial (S/N)
 - col M - cnpj

### dependentes
 - col A - cpf_titular*
 - col B - cpf_dependente
 - col C - nome*
 - col D - data_nascimento*
 - col E - sexo*
 - col F - cpf_tutor
 - col G - relacao*
 - col H - data_inicio_dependencia
 - col I - data_fim_dependencia
 - col J - dependente_irrf (S/N)
 - col K - dependente_previdenciario (S/N)
 - col L - observacao

### dados_servidores
 - col A - cpf*
 - col B - categoria*
 - col C - matricula*
 - col D - data_admissao*
 - col E - lotacao_id*
 - col F - cargo_id*
 - col G - data_ingresso*
 - col H - classe
 - col I - nivel
 - col J - referencia
 - col K - portaria_ingresso_numero
 - col L - portaria_ingresso_data *(quando informado portaria_ingresso_numero)
 - col M - portaria_concessao_numero (quando categoria 2)
 - col N - portaria_concessao_data *(quando informado portaria_concessao_numero)
 - col O - beneficio_tipo (quando categoria 2)
 - col P - beneficio_regra *(quando informado beneficio_tipo)
 - col Q - beneficio_data_concessao *(quando informado beneficio_tipo)
 - col R - beneficio_paridade_ativos *(quando informado beneficio_tipo)
 - col S - beneficio_data_extincao
 - col T - beneficio_observacao
 - col U - exposto_agentes_nocivos (S/N)
 - col V - exposto_agentes_nocivos_data
 - col W - efetivo_magisterio (S/N)
 - col X - efetivo_magisterio_superior (S/N)
 - col Y - abono_permanencia_data
 - col Z - desligamento_motivo
 - col AA - desligamento_data
 - col AB - portaria_desligamento_numero
 - col AC - portaria_desligamento_data *(quando informado portaria_desligamento_numero)

### dados_servidores_pensionista
 - col A - cpf*
 - col B - categoria*
 - col C - cpf_instituidor*
 - col D - matricula*
 - col E - data_admissao*
 - col F - data_concessao_pensionista*
 - col G - lotacao_id*
 - col H - cargo_id*
 - col I - data_ingresso*
 - col J - classe
 - col K - nivel
 - col L - referencia
 - col M - portaria_concessao_numero
 - col N - portaria_concessao_data *(quando informado portaria_concessao_numero)
 - col O - beneficio_regra *(quando informado beneficio_tipo)
 - col P - beneficio_data_concessao *(quando informado beneficio_regra)
 - col Q - beneficio_paridade_ativos *(quando informado beneficio_regra)
 - col R - beneficio_data_extincao
 - col S - beneficio_observacao
 - col T - exposto_agentes_nocivos (S/N)
 - col U - exposto_agentes_nocivos_data
 - col V - efetivo_magisterio (S/N)
 - col W - efetivo_magisterio_superior (S/N)
 - col X - abono_permanencia_data

### lotacoes
 - col A - id*
 - col B - nome*

### cargos
 - col A - id*
 - col B - nome*

### historico_contribuicao
 - col A - cpf*
 - col B - matricula*
 - col C - mes* (inteiro 1 a 12)
 - col D - ano* (inteiro 1950 ao ano atual)
 - col E - base* (float 1024,00)
 - col F - aliquota* (float 11,00)
 - col G - valor* (float 1024,00)

### ultima_remuneracao
 - col A - cpf*
 - col B - matricula*
 - col C - nome_evento*
 - col D - tipo* (C - Credito, D - Debito, I - Informativo)
 - col E - incorporavel* (S/N)
 - col F - valor* (float 1024,00)
 - col G - legal

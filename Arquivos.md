## Arquivos que serão utilizados para a importação dos dados
Todos os arquivos devem ser informados
Todas as datas devem ser informadas no formato dd/mm/aaaa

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
 - dados_servidor.csv
 - lotacoes.csv
 - cargos.csv


### Dados Sociais
 - col A - cpf (apenas numeros, com 11 caracteres)
 - col B - nome
 - col C - data_nascimento (dd/mm/aaaa)
 - col D - sexo (M, F ou O)
 - col E - nome_pai
 - col F - nome_mae
 - col G - estado_civil
 - col H - raca_cor
 - col I - tipo_pne
 - col J - grau_pne
 - col K - data_pne
 - col L - data_obito
 - col M - naturalidade (informar código da cidade)
 - col N - nacionalidade (informar código do país)
 - col O - escolaridade
 - col P - observacao
 - col Q - rg
 - col R - rg_orgao_emissor (SSP-CE)
 - col S - rg_data_emissao
 - col T - ppn
 - col U - ppn_data_emissao
 - col V - titulo_eleitor
 - col W - titulo_eleitor_zona
 - col X - titulo_eleitor_secao
 - col Y - titulo_eleitor_data_emissao
 - col Z - titulo_eleitor_localidade (informar código da cidade)
 - col AA - cnh
 - col AB - cnh_categoria
 - col AC - cnh_validade
 - col AD - cnh_data_emissao
 - col AE - cnh_data_permissao
 - col AF - cnh_localidade (informar código da cidade)
 - col AG - cnh_observacao
 - col AH - reservista
 - col AI - reservista_data_emissao
 - col AJ - certidao_nascimento
 - col AK - certidao_nascimento_livro
 - col AL - certidao_nascimento_pagina
 - col AM - certidao_casamento
 - col AN - certidao_casamento_livro
 - col AO - certidao_casamento_pagina
 - col AP - carteira_conselho_numero
 - col AQ - carteira_conselho_nome_conselho
 - col AR - carteira_conselho_data_emissao
 - col AS - carteira_conselho_data_validade

### telefones
 - col A - cpf
 - col B - numero
 - col C - tipo
 - col D - classificacao
 - col E - observacao

### enderecos
 - col A - cpf
 - col B - cep
 - col C - tipo_logradouro
 - col D - logradouro
 - col E - numero
 - col F - complemento
 - col G - bairro
 - col H - cidade
 - col I - uf
 - col J - classificacao
 - col K - observacao

### emails
 - col A - cpf
 - col B - email
 - col C - classificacao

### ctps
 - col A - cpf
 - col B - numero
 - col C - serie
 - col D - data_emissao
 - col E - uf
 - col F - ctps_id (usado para inserir contratos)

### ctps_contratos
 - col A - ctps_id
 - col B - data_inicio
 - col C - data_fim
 - col D - cnpj

### ctc
 - col A - cpf
 - col B - numero
 - col C - data_emissao
 - col D - emitente
 - col E - cnpj
 - col F - ctc_id (usado para inserir contratos)

### ctc_contratos
 - col A - ctc_id
 - col B - sem_contribuicao
 - col C - sem_contribuicao_motivo
 - col D - data_inicio
 - col E - data_fim
 - col F - dias_descontar
 - col G - dias_liquidos
 - col H - iniciativa
 - col I - regime
 - col J - empregador
 - col K - cargo
 - col L - cargo_especial
 - col M - cnpj

### dependentes
 - col A - cpf_titular
 - col B - cpf_dependentes
 - col C - cpf_tutor
 - col D - relacao
 - col E - data_inicio_dependencia
 - col F - data_fim_dependencia
 - col G - dependente_irrf
 - col H - dependente_previdenciario
 - col I - observacao

### dados_servidor
 - col A - cpf
 - col B - categoria
 - col C - cpf_instituidor
 - col D - matricula
 - col E - data_admissao
 - col F - lotacao_id
 - col G - cargo_id
 - col H - data_ingresso
 - col I - classe
 - col J - nivel
 - col K - referencia
 - col L - portaria_ingresso_numero
 - col M - portaria_ingresso_data
 - col N - exposto_agentes_nocivos
 - col O - exposto_agentes_nocivos_data
 - col P - efetivo_magesterio
 - col Q - efetivo_magesterio_superior
 - col R - abono_permanencia_data
 - col S - desligamento_motivo
 - col T - desligamento_data
 - col U - portaria_desligamento_numero
 - col V - portaria_desligamento_data

### lotacoes
 - col A - id
 - col B - nome

### cargos
 - col A - id
 - col B - nome

## Dicionário de Dados

### Tipo PNE
 - 1 -> Física
 - 2 -> Auditiva
 - 3 -> Visual
 - 4 -> Intelectual
 - 5 -> Múltipla
 - 6 -> Reabilitado
 - 7 -> Não informado 

### Grau PNE
 - 1 -> Leve
 - 2 -> Moderada
 - 3 -> Grave

### Escolaridade
 - 1 -> Analfabeto
 - 2 -> Alfabetizado sem cursos regulares
 - 3 -> Fundamental incompleto
 - 4 -> Fundamental completo
 - 5 -> Médio incompleto
 - 6 -> Médio completo
 - 7 -> Superior incompleto
 - 8 -> Superior completo
 - 9 -> Pós-graduação
 - 10 -> Especialização
 - 11 -> Mestrado
 - 12 -> Doutorado
 - 13 -> Não informado

### Rg Órgão emissor
 -  SSP -> Secretaria de Segurança Pública
 -  SDS -> Secretaria de Desenvolvimento Social
 -  CRA -> Conselho Regional de Administração
 -  CRAS -> Conselho Regional de Assistência Social
 -  CRB -> Conselho Regional de Biblioteconomia
 -  CRC -> Conselho Regional de Contabilidade
 -  CRECI -> Conselho Regional de Corretores de Imóveis
 -  CORECON -> Conselho Regional de Economia
 -  COREN -> Conselho Regional de Enfermagem
 -  CREA -> Conselho Regional de Engenharia, Arquitetura e Agronomia
 -  CONRE -> Conselho Regional de Estatística
 -  CRF -> Conselho Regional de Farmácia
 -  CREFITO -> Conselho Regional de Fisioterapia e Terapia Ocupacional
 -  CRM -> Conselho Regional de Medicina
 -  CRMV -> Conselho Regional de Medicina Veterinária
 -  CRN -> Conselho Regional de Nutrição
 -  CRO -> Conselho Regional de Odontologia
 -  CONRERP -> Conselho Regional de Profissionais de Relações Públicas
 -  CRP -> Conselho Regional de Psicologia
 -  CRQ -> Conselho Regional de Química
 -  CORE -> Conselho Regional de Representantes Comerciais
 -  CRBIO -> Conselho Regional de Biologia
 -  CRFA -> Conselho Regional de Fonoaudiologia
 -  CORESS -> Conselho Regional de Serviço Social
 -  CRTR -> Conselho Regional de Técnicos em Radiologia
 -  IBA -> Instituto Brasileiro de Atuários
 -  OAB -> Ordem dos Advogados do Brasil
 -  OMBCRE -> Ordem dos Músicos do Brasil
 -  MINAERO -> Ministério da Aeronáutica
 -  MINEXE -> Ministério do Exército
 -  MINMAR -> Ministério da Marinha
 -  POLFED -> Polícia Federal
 -  POLMIL -> Polícia Militar
 -  DPMAF -> Delegacia de Polícia Marítima, Aérea e de Fronteira
 -  DETRAN -> Departamento de Transito
 -  CBM -> Corpo de Bombeiros

### CNH Categoria
 - A
 - B
 - AB
 - C
 - D
 - E

### Nome Conselho Classe
 - CFA -> Conselho Federal de Administra\u00e7\u00e3o
 - CRA -> Conselho Regional de Administra\u00e7\u00e3o
 - OAB -> Ordem dos Advogados do Brasil Nacional
 - OAB -> Ordem dos Advogados do Brasil Seccional
 - CAU -> Conselho de Arquitetura e Urbanismo do Brasil
 - CFESS -> Conselho Federal de Servi\u00e7o Social
 - CRESS -> Conselho Regional de Servi\u00e7o Social
 - CFB -> Conselho Federal de Biblioteconomia
 - CRB -> Conselho Regional de Biblioteconomia
 - CFBIO -> Conselho Federal de Biologia
 - CRBIO -> Conselho Regional de Biologia
 - CFBM -> Conselho Federal de Biomedicina
 - CRBM -> Conselho Regional de Biomedicina
 - CFC -> Conselho Federal de Contabilidade
 - CRC -> Conselho Regional de Contabilidade
 - COFECI -> Conselho Federal de Corretores de Im\u00f3veis
 - CRECI -> Conselho Regional de Corretores de Im\u00f3veis
 - COFECON -> Conselho Federal de Economia
 - CORECON -> Conselho Regional de Economia
 - CONFEF -> Conselho Federal de Educa\u00e7\u00e3o F\u00edsica
 - CREF -> Conselho Regional de Educa\u00e7\u00e3o F\u00edsica
 - COFEN -> Conselho Federal de Enfermagem
 - COREN -> Conselho Regional de Enfermagem
 - CONFEA -> Conselho Federal de Engenharia e Agronomia
 - CREA -> Conselho Regional de Engenharia e Agronomia
 - CONFE -> Conselho Federal de Estat\u00edstica
 - CONRE -> Conselho Regional de Estat\u00edstica
 - CFF -> Conselho Federal de Farm\u00e1cia
 - CRF -> Conselho Regional de Farm\u00e1cia
 - COFFITO -> Conselho Federal de Fisioterapia e Terapia Ocupacional
 - CREFITO -> Conselho Regional de Fisioterapia e Terapia Ocupacional
 - CFFa -> Conselho Federal de Fonoaudiologia
 - CREFONO -> Conselho Regional de Fonoaudiologia
 - CFM -> Conselho Federal de Medicina
 - CRM -> Conselho Regional de Medicina
 - CFMV -> Conselho Federal de Medicina Veterin\u00e1ria
 - CRMV -> Conselho Regional de Medicina Veterin\u00e1ria
 - COFEM -> Conselho Federal de Museologia
 - COREM -> Conselho Regional de Museologia
 - OMB -> Ordem dos M\u00fasicos do Brasil
 - CFN -> Conselho Federal de Nutri\u00e7\u00e3o
 - CRN -> Conselho Regional de Nutri\u00e7\u00e3o
 - CFO -> Conselho Federal de Odontologia
 - CRO -> Conselho Regional de Odontologia
 - CFP -> Conselho Federal de Psicologia do Brasil
 - CRP -> Conselho Regional de Psicologia do Brasil
 - CFQ -> Conselho Federal de Qu\u00edmica
 - CRQ -> Conselho Regional de Qu\u00edmica
 - CONFERP -> Conselho Federal de Rela\u00e7\u00f5es-p\u00fablicas
 - CONFERE -> Conselho Federal dos Representantes Comerciais
 - CORE -> Conselho Regional dos Representantes Comerciais
 - CONTER -> Conselho Nacional de T\u00e9cnicos em Radiologia
 - CRTR -> Conselho Regional de T\u00e9cnicos em Radiologia
 - CFT -> Conselho Federal dos T\u00e9cnicos Industriais
 - CRT -> Conselho Regional dos T\u00e9cnicos Industriais

### Telefone Tipo
- M -> Móvel
- F -> Fixo

### Telefone Classificação
- R -> Residencial
- C -> Celular
- CO -> Comercial
- RC -> Recado
- RA -> Ramal

### Endereco Classificação
- R -> Residencial
- C -> Comercial
- CR -> Correspondência
- R -> Recado
- T -> Temporário
# Título incorreto: Dicionário de dados: Sistema de Locação de Veículos

> Incorrreto, pois é genérico demais.

# Título mais adequado: Dicicionário de dados do Sistema de Locação de Veículos automotores de passeio da Localiza/SA

> Esse título especifica que o dicionário de dados se aplica ao contexo apenas de locação de veículos para a empresa localiza/SA 

> O título deve contemplar o que, para quem e para qual finalidade. Tudo bem detalhado

## Histórioco de Versões (ou Revisões)

|Data|Autor|Versão|Observações|
|----|-----|------|-----------|
|10/08/26|Lucas Gonçalves| 1.0.0 | Versão inicial do dicionário de dados, especificando as entidades: Cliente Veículo e Locação |


## Entidades

A seguir são documentadas as entidades e seus dados (atributos) que serão necessárias para suportar todas as operações que o sistema de locação necessita.

### 1. Cliente

Descrição: Representa uma pessoa física ou jurídica (empresa) que aluga um ou mais veículos ao longo do tempo. É importante destacar que clientes que nunca alugaram um veículo, devem ser representados também.

Atributos:

|Nome|Tipo|Obrigatoriedade|Exemplos/Comentários|
|----|----|---------------|--------------------|
|Código|Inteiro único| Sim |Este dado diferencia o cliente em relação aos demais em todas as partes do sistema. São aceitos números de 1 a maior inteiro longo possível, acrescidos de um em um|
| Tipo | Lista literal e estática de valores | Sim | A lista é composta de apenas dois valores: Física (pessoa física) e Jurídica (empresa). Não devem ser acrescentados valores futuros e só deve ser atribuído um único valor para o Tipo: física ou jurídica|
|Nome|String livre sem caracteres especiais|Sim|Este é um campo que armazenará pela primeira vez o nome do cliente. Após a emissão da primeira nota fiscal, o nome ou razão social da empresa é corrigido de acordo com a receita federal (se for um cliente nacional). Sempre o nome será armazenado em maiúsculo para não ter variações ou problemas de formatação em relatórios e listas.|

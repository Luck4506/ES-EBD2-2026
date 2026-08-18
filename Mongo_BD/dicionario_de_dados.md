# Dicionário de dados

O modelo contém as entidades **Cliente**, **Condutor** e **Carro**, apresentadas nessa ordem. Os registros dos arquivos `condutores.json` e `carros.json` são fictícios e destinados exclusivamente a atividades acadêmicas.

## Cliente

| Campo | Tipo | Obrigatório | Restrição / formato | Descrição |
|---|---|---:|---|---|
| `_id` | String | Sim | Único; padrão `CLI999` | Identificador interno do cliente. |
| `nome` | String | Sim | Texto não vazio | Nome completo ou razão social do cliente. |
| `cpf_cnpj` | String | Sim | 11 ou 14 dígitos; único | CPF ou CNPJ do cliente. É texto para preservar zeros à esquerda. |
| `data_nascimento` | String (data) ou null | Não | ISO 8601: `AAAA-MM-DD` | Data de nascimento, quando o cliente for pessoa física. |
| `telefone` | String | Não | Formato internacional | Telefone para contato. |
| `email` | String | Não | Endereço de e-mail válido | E-mail para contato. |
| `endereco` | Objeto | Não | Logradouro, número, complemento, bairro, cidade, estado e CEP | Endereço do cliente. |
| `data_cadastro` | String (data) | Sim | ISO 8601: `AAAA-MM-DD` | Data em que o cliente foi cadastrado. |
| `status` | String | Sim | `Ativo` ou `Inativo` | Situação cadastral do cliente. |

## Condutor

Arquivo correspondente: `condutores.json`.

| Campo | Tipo | Obrigatório | Restrição / formato | Descrição |
|---|---|---:|---|---|
| `_id` | String | Sim | Único; padrão `COND999` | Identificador interno do condutor. |
| `nome` | String | Sim | Texto não vazio | Nome completo do condutor. |
| `cpf` | String | Sim | 11 dígitos; único | CPF do condutor. É texto para preservar zeros à esquerda. |
| `numero_cnh` | String | Sim | 11 dígitos; único | Número da Carteira Nacional de Habilitação. |
| `categoria_cnh` | String | Sim | Categoria válida, como `A`, `B` ou `AB` | Categoria da habilitação. |
| `validade_cnh` | String (data) | Sim | ISO 8601: `AAAA-MM-DD` | Data de validade da CNH. |
| `data_nascimento` | String (data) | Sim | ISO 8601: `AAAA-MM-DD` | Data de nascimento do condutor. |
| `telefone` | String | Não | Formato internacional | Telefone para contato. |
| `email` | String | Não | Endereço de e-mail válido | E-mail para contato. |
| `cliente_id` | String ou null | Não | Referência a `Cliente._id` | Identifica o cliente correspondente quando o condutor também for cliente. `null` indica que o condutor não é cliente. |
| `carros_autorizados` | Array de String | Sim | Referências a `Carro._id` | Carros que o condutor está autorizado a dirigir. Pode ser um array vazio. |
| `status` | String | Sim | `Ativo`, `Suspenso` ou `Inativo` | Situação cadastral do condutor. |

## Carro

Arquivo correspondente: `carros.json`.

| Campo | Tipo | Obrigatório | Restrição / formato | Descrição |
|---|---|---:|---|---|
| `_id` | String | Sim | Único; padrão `CAR999` | Identificador interno do carro. |
| `renavam` | String | Sim | 11 dígitos; único | Número do Registro Nacional de Veículos Automotores. É texto para preservar zeros à esquerda. |
| `placa` | String | Sim | 7 caracteres; formato Mercosul; único | Placa do veículo. |
| `marca` | String | Sim | Texto não vazio | Fabricante do carro. |
| `modelo` | String | Sim | Texto não vazio | Modelo e versão comercial. |
| `ano_fabricacao` | Inteiro | Sim | Quatro dígitos | Ano em que o carro foi fabricado. |
| `ano_modelo` | Inteiro | Sim | Igual ou posterior ao ano de fabricação | Ano-modelo do carro. |
| `cor` | String | Sim | Texto não vazio | Cor predominante do carro. |
| `tipos_combustivel` | Array de String | Sim | Um ou mais valores: `Gasolina`, `Etanol`, `Diesel` ou `Eletricidade` | Fontes de energia aceitas pelo carro. Um veículo flex possui Gasolina e Etanol; um híbrido também pode incluir Eletricidade. |
| `propulsao` | String | Sim | Ex.: Combustão interna, Híbrida ou Elétrica | Tecnologia utilizada para movimentar o carro. |
| `cambio` | String | Sim | Texto não vazio | Tipo de transmissão do carro. |
| `categoria` | String | Sim | Ex.: Hatch, Sedan ou SUV | Categoria da carroceria. |
| `quilometragem_km` | Inteiro | Sim | Maior ou igual a zero | Quilometragem acumulada em quilômetros. |
| `status` | String | Sim | `Ativo`, `Em manutenção` ou `Inativo` | Situação atual do carro. |

## Relacionamentos

- `Condutor.cliente_id` referencia `Cliente._id`. O relacionamento é opcional porque um condutor não precisa ser cliente.
- `Condutor.carros_autorizados[]` referencia `Carro._id`, permitindo que um condutor dirija vários carros e que um carro seja dirigido por vários condutores.

## Uso de arrays

- Cada arquivo JSON contém um array principal, facilitando a importação de vários documentos de uma vez.
- `Carro.tipos_combustivel[]` é um array porque um carro pode aceitar mais de uma fonte de energia.
- `Condutor.carros_autorizados[]` é um array porque um condutor pode estar autorizado a dirigir vários carros.
- Os demais campos permanecem como valores simples porque armazenam uma única informação por registro.

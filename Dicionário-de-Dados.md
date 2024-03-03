## Carro
| | |
|--------------------|-------------------------|
| Campo              | Id                      |
| Tipo de Dado       | Inteiro (int)           |
| Pode ser Nulo      | Não                     |
| Chave Primária     | Sim (Exclusivo)         |
| Chave Estrangeira  | Não                     |
| Outros             | Identidade (Início em 1, Incremento em 1) |
| Descrição          | Armazena um identificador único para cada carro no sistema. |

|         | |
|--------------------|-------------------------|
| Campo              | TipoCombustivel         |
| Tipo de Dado       | TipoCombustivel         |
| Pode ser Nulo      | Não                     |
| Chave Primária     | Não                     |
| Chave Estrangeira  | Não                     |
| Outros             |                         |
| Descrição          | Armazena o tipo de combustível do carro. |

| | |
|--------------------|-------------------------|
| Campo              | ConsumoEtanol           |
| Tipo de Dado       | Double                  |
| Pode ser Nulo      | Sim                     |
| Chave Primária     | Não                     |
| Chave Estrangeira  | Não                     |
| Outros             |                         |
| Descrição          | Armazena o consumo de etanol do carro. |

| | |
|--------------------|-------------------------|
| Campo              | ConsumoGasolina         |
| Tipo de Dado       | Double                  |
| Pode ser Nulo      | Sim                     |
| Chave Primária     | Não                     |
| Chave Estrangeira  | Não                     |
| Outros             |                         |
| Descrição          | Armazena o consumo de gasolina do carro. |


## Combustivel

|         |                    |
|--------------------|-------------------------|
| Campo              | Id                      |
| Tipo de Dado       | Inteiro (int)           |
| Pode ser Nulo      | Não                     |
| Chave Primária     | Sim (Exclusivo)         |
| Chave Estrangeira  | Não                     |
| Outros             | Identidade (Início em 1, Incremento em 1) |
| Descrição          | Armazena um identificador único para cada combustível no sistema. |

|         | |
|--------------------|-------------------------|
| Campo              | TipoCombustivel         |
| Tipo de Dado       | TipoCombustivel         |
| Pode ser Nulo      | Não                     |
| Chave Primária     | Não                     |
| Chave Estrangeira  | Não                     |
| Outros             |                         |
| Descrição          | Armazena o tipo de combustível. |

|         | |
|--------------------|-------------------------|
| Campo              | ValorEtanol             |
| Tipo de Dado       | Double                  |
| Pode ser Nulo      | Sim                     |
| Chave Primária     | Não                     |
| Chave Estrangeira  | Não                     |
| Outros             |                         |
| Descrição          | Armazena o valor do litro de etanol. |

|         | |
|--------------------|-------------------------|
| Campo              | ValorGasolina           |
| Tipo de Dado       | Double                  |
| Pode ser Nulo      | Sim                     |
| Chave Primária     | Não                     |
| Chave Estrangeira  | Não                     |
| Outros             |                         |
| Descrição          | Armazena o valor do litro de gasolina. |

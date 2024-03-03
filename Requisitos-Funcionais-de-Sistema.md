|  Requisito RF01       | Calcular Consumo   | 
|------------------------|--------------------|
| Função                 | Calcular o combustível que tem melhor rendimento         | 
| Descrição              | Com base nos dados informados pelo usuário, realiza o cálculo de qual combustível tem o melhor rendimento em termos de consumo.         | 
| Entradas               | Valor do litro do etanol e da gasolina, ambos campos numéricos.       | 
| Origem                 | Menu do sistema         | 
| Saída                  | Exibe na tela qual é o combustível mais vantajoso em termos de consumo.         | 
| Destino                | Retorna ao menu principal após a exibição do resultado.       | 
| Ação                   | No menu, ao selecionar a opção de calcular combustível, o usuário escolhe o tipo de carro: Gasolina (opção 1), Etanol (opção 2) ou Flex (opção 3). Para carros Flex, se os dados do veículo não foram inseridos, o sistema calcula a relação entre os preços do Etanol e da Gasolina, dividindo o valor do Etanol pelo Valor da Gasolina. Se essa relação for de até 0.7 (70%), recomenda-se abastecer com Etanol; caso contrário, com Gasolina. Se os dados foram informados, o sistema utiliza a relação real entre o consumo com Etanol e o consumo com Gasolina para determinar o combustível mais vantajoso.         | 
| Pré-condição           | O usuário deve informar o tipo de carro.       | 
| Pós condição           | O resultado do cálculo é exibido na tela.       | 
| Efeitos colaterais     | Nenhum |

|  Requisito RF02       | Informar Dados do Carro   | 
|------------------------|----------------------------|
| Função                 | Permitir ao usuário informar os dados do carro, como tipo de combustível utilizado e valor do litro do mesmo.         | 
| Descrição              | O sistema solicita ao usuário os dados necessários para calcular o combustível mais vantajoso.         | 
| Entradas               | Tipo de combustível do carro (Etanol, Gasolina ou Flex) e valor do litro do etanol e da gasolina, ambos campos numéricos.       | 
| Origem                 | Menu do sistema         | 
| Saída                  | Retorno ao menu principal após a inserção dos dados.         | 
| Destino                | Os dados inseridos são armazenados para uso futuro no cálculo do combustível mais vantajoso.       | 
| Ação                   | No menu, o usuário seleciona a opção "Informar dados do carro". O sistema então solicita ao usuário o tipo de combustível do carro. Se o carro for flex, o sistema solicitará também os valores do litro do etanol e da gasolina. Se os valores forem informados, eles serão armazenados para uso futuro.       | 
| Pré-condição           | Nenhuma       | 
| Pós condição           | Os dados informados são armazenados no sistema.       | 
| Efeitos colaterais     | Nenhum |

|  Requisito RF03       | Iniciar Sistema   | 
|------------------------|--------------------|
| Função                 | Iniciar o sistema e exibir o menu principal.         | 
| Descrição              | O sistema é inicializado e apresenta ao usuário as opções disponíveis no menu principal.         | 
| Entradas               | Nenhuma       | 
| Origem                 | Terminal do sistema         | 
| Saída                  | Exibe o menu principal na tela.         | 
| Destino                | Menu principal do sistema.       | 
| Ação                   | Ao ser iniciado, o sistema exibe o menu principal com as opções disponíveis: "Calcular combustível", "Editar dados do carro" e "Encerrar sistema".       | 
| Pré-condição           | Nenhuma       | 
| Pós condição           | Menu principal é exibido na tela.       | 
| Efeitos colaterais     | Nenhum |

|  Requisito RF04       | Encerrar Sistema   | 
|------------------------|--------------------|
| Função                 | Permitir ao usuário encerrar o sistema.         | 
| Descrição              | O sistema é encerrado após a confirmação do usuário.         | 
| Entradas               | Opção de confirmação (s/n)       | 
| Origem                 | Menu do sistema         | 
| Saída                  | Mensagem de encerramento.         | 
| Destino                | Encerramento do programa.       | 
| Ação                   | No menu, o usuário seleciona a opção "Encerrar sistema". O sistema solicita confirmação ao usuário antes de encerrar. Se o usuário confirmar, o sistema é encerrado.       | 
| Pré-condição           | Nenhuma       | 
| Pós condição           | O sistema é encerrado após a confirmação do usuário.       | 
| Efeitos colaterais     | Nenhum |

|  Requisito RF05       | Editar Dados do Carro   | 
|------------------------|----------------------------|
| Função                 | Permitir ao usuário editar os dados de consumo do carro.         | 
| Descrição              | O sistema solicita ao usuário os dados de consumo do carro (em Km/L) com etanol e gasolina.         | 
| Entradas               | Consumo do carro com etanol (Km/L) e consumo do carro com gasolina (Km/L), ambos campos numéricos.       | 
| Origem                 | Menu do sistema         | 
| Saída                  | Retorno ao menu principal após a inserção dos dados.         | 
| Destino                | Os dados inseridos são armazenados para uso futuro no cálculo do combustível mais vantajoso.       | 
| Ação                   | No menu, o usuário seleciona a opção "Editar dados do carro". O sistema solicita ao usuário os dados de consumo do carro com etanol e gasolina. Os valores informados são armazenados para uso futuro no cálculo do combustível mais vantajoso.       | 
| Pré-condição           | Nenhuma       | 
| Pós condição           | Os dados informados são armazenados no sistema.       | 
| Efeitos colaterais     | Nenhum |

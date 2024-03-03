### Diagrama de Classes 
![Diagrama de Classes](https://i.ibb.co/qgb6RR4/Thiago-Cavagna-drawio-1.png)

| RF01       | Calcular Consumo   | 
|------------------------|--------------------|
| Função                 | Calcular o combustível que tem melhor rendimento         | 
| Descrição              | Com base nos dados informados pelo usuário, realiza o cálculo de qual combustível tem o melhor rendimento em termos de consumo.         | 
| Entradas               | Valor do litro do etanol e da gasolina, ambos campos numéricos.       | 
| Origem                 | Usuário         | 
| Saída                  | Exibe na tela qual é o combustível mais vantajoso em termos de consumo.         | 
| Destino                | Retorna ao menu principal após a exibição do resultado.       | 
| Ação                   | No menu, ao selecionar a opção de calcular combustível, o usuário escolhe o tipo de carro: Gasolina (opção 1), Etanol (opção 2) ou Flex (opção 3). Para carros Flex, se os dados do veículo não foram inseridos, o sistema calcula a relação entre os preços do Etanol e da Gasolina, dividindo o valor do Etanol pelo Valor da Gasolina. Se essa relação for de até 0.7 (70%), recomenda-se abastecer com Etanol; caso contrário, com Gasolina. Se os dados foram informados, o sistema utiliza a relação real entre o consumo com Etanol e o consumo com Gasolina para determinar o combustível mais vantajoso.         | 
| Pré-condição           | O usuário deve informar o tipo de carro.       | 
| Pós condição           | O resultado deve ser exibido na tela, levando em consideração o cálculo.       | 
| Efeitos colaterais     | Nenhum |

| RF02       | Editar Dados do Carro   | 
|------------------------|----------------------------|
| Função                 | Permitir ao usuário editar os dados de consumo do carro.         | 
| Descrição              | O sistema solicita ao usuário os dados de consumo do carro (em Km/L) com etanol e gasolina.         | 
| Entradas               | Consumo do carro com etanol (Km/L) e consumo do carro com gasolina (Km/L), ambos campos numéricos.       | 
| Origem                 | Usuário         | 
| Saída                  | Retorno ao menu principal após a inserção dos dados.         | 
| Destino                | Os dados inseridos são armazenados para uso futuro no cálculo do combustível mais vantajoso.       | 
| Ação                   | No menu, o usuário seleciona a opção "Editar dados". O sistema solicita ao usuário os dados de consumo do carro com etanol e gasolina. Os valores informados são armazenados para uso futuro no cálculo do combustível mais vantajoso.       | 
| Pré-condição           | Nenhuma       | 
| Pós condição           | Os dados informados são armazenados no sistema.       | 
| Efeitos colaterais     | Nenhum |

|  F03       | Iniciar Sistema   | 
|------------------------|--------------------|
| Função                 | Iniciar o sistema e exibir o menu principal.         | 
| Descrição              | O sistema é inicializado e apresenta ao usuário as opções disponíveis no menu principal.         | 
| Entradas               | Nenhuma.      | 
| Origem                 | Não se aplica.         | 
| Saída                  | Exibe o menu principal na tela.         | 
| Destino                | Menu principal do sistema.       | 
| Ação                   | Ao ser iniciado, o sistema exibe o menu principal com as opções disponíveis: "Calcular combustível", "Editar dados" e "Encerrar sistema".       | 
| Pré-condição           | Nenhuma       | 
| Pós condição           | Menu principal é exibido na tela.       | 
| Efeitos colaterais     | Nenhum |

| RF04       | Encerrar Sistema   | 
|------------------------|--------------------|
| Função                 | Permitir ao usuário encerrar o sistema.         | 
| Descrição              | O sistema é encerrado após a confirmação do usuário.         | 
| Entradas               | Opção de confirmação (4(sim) / 5(Não))       | 
| Origem                 | Usuário.         | 
| Saída                  | Nenhuma.         | 
| Destino                | Não se aplica.       | 
| Ação                   | No menu, o usuário seleciona a opção "Encerrar sistema". O sistema solicita confirmação ao usuário antes de encerrar. Se o usuário confirmar, o sistema é encerrado.       | 
| Pré-condição           | Nenhuma       | 
| Pós condição           | O sistema é encerrado após a confirmação do usuário.       | 
| Efeitos colaterais     | Nenhum |

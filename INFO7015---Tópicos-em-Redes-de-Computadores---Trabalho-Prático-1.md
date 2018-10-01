Este trabalho consiste em fazer a reprodução do artigo intitulado "_Jellyfish: Networking Data Centers Randomly_",como valiação do primeiro trabalho prático da Disciplina de Tópicos em Redes de Computadores, Professora Drª Michele Nogueira.

**Fonte do artigo:** [http://pbg.cs.illinois.edu/papers/jellyfish-nsdi12.pdf](http://pbg.cs.illinois.edu/papers/jellyfish-nsdi12.pdf)

**Autores:** Singla, A., Hong, C. Y., Popa, L., & Godfrey, P. B. (2012, April). Jellyfish: Networking Data Centers, Randomly. In NSDI (Vol. 12, pp. 1-6).
**____________________________________________________________________________**

## **Estado da arte**

O artigo versa na capacidade de expansão dos Data Centers e suas escalabilidade, onde foi apresentado o Jellyfis como uma solução na interconexão de rede de alta capacidade, o qual foi adotado uma topologia de gráfico aleatório, produzindo assim, uma expansão incremental. Este experimento produziu um resoltado surprendente e eficiente, frente aos custos do já conhecido algoritmo Fat-Tree, o qual suporta até 25% mais servidores em plena capacidade, usando o mesmo equipamento na escala de alguns milhares de nós, outro ponto importante é que melhora tamvbém a escalabilidade, o Jellyfish permite grande flexibilidade na construção de redes diferentes graus. Porém Jellyfish traz novos desafios em roteamento, layout físico e conectividade. Desta forma, este artigo trata a problemática para resolver desafios de natureza com data center, multiplos caminhos, conectividade densa, e o principal, desenpenho frente ao conhecido algoritmo Fat-Tree para esta infraestrutura. Com isto, conclui-se que os agrupamentos em gráficos aleatórios, são arquiteturas flexíveis para redes de datacenters, representando assim, uma inovação aplicada na resolução dos problemas de expansão incremental e eterogênea, além de proporcionar alta capacidade, usabilidade de multicaminhos (MPTCP), apresenta resiliência e tolerância a falta.
Desta forma, o trabalho centra-se em reproduzir a Tabela 1 que apresenta a comparação entre os ambientes COM MPTCP e SEM MPTCP, ambos aplicados para ecmp8 e 8_shortest, com 1 e com 8 fluxos para ambos respectivamente. Como forma de referência é apresentada a Figura 1 e o Gráfico a seguir:

[Figura 9](https://drive.google.com/open?id=1hJDa1KjRqSefcfATNsGFg2htqscAY_UV) - Comparativo dos algoritmos aplicados no artigo.

[Tabela 1 ](https://drive.google.com/open?id=1ZGDG44bkMwVFQ_wWj4Gn1O5pJGdEv1iF) - Comparativo dos algoritmos aplicados no artigo.




## ****Metodologia aplicada ao trabalho****
Para que se pudesse desenvolver este trabalho, foram feitas pesquisas para encontrar os ambientes reproduzíveis deste artigo. Desta forma foram encontrados diversos ambientes, são eles: 
* https://reproducingnetworkresearch.wordpress.com/2013/03/14/cs244-13-jellyfish-path-diversity-and-throughput-comparison/
* https://github.com/aghalayini/CS244_jellyfish
* https://web.stanford.edu/class/cs244/

Para estes testes foi construída uma máquina Virtual através da plataforma Virtual Box, com 4096Mb de memória RAM, 2 processadores, com Sistema Operacional Linux Ubuntu 16.04.4 LTS, com os requisitos a seguir:
1. MPTCP versão 4.14.70MPTCP+
2. Mininet versão 2.2.2
3. Python versão 2.7.12.
4. iperf version 2.0.5 (2 June 2018) pthreads

Neste experimento também foi necessário fazer instalação do protocolo MPTCP O Protocolo Multicaminhos TCP (MPTCP), a instalação foi efetuada através do link [Protoclo MPTCP](https://multipath-tcp.org/pmwiki.php/Users/HowToInstallMPTCP), trata-se de um protocolo que foi desenvolvido com o objetivo de providenciar um serviço TCP que permitisse o estabelecimento de uma conexão sobre múltiplas rotas simultâneas. Porém este ambiente tráz algumas incompatibilidade com o ambiente de simulação de redes Mininet, o qual foi necessárias algumas configurações específicas a nível de kernel do linux para o perfeito funcionamento.


**Simulador Mininet**
O simulador de redes Mininet foi instalado através das documentações disponíveis [Mininet Install](http://mininet.org/download/), assim, todo o ambiente foi testado e executado normalmente.

**Requisitos**
*   Matplotlib
*   NetworkX
*   Numpy
*   Iperf


Todos as configurações foram feitas no seguinte diretório [**CS244_jellyfish/**](https://github.com/euclidesfjr/TP-01/tree/master/CS244_jellyfish)
- Este foi o ambiente utilizado para gerar os resultados e assim, deve-se entrar no seguinte diretório:
 CS244_jellyfish
    |
     ----> pox
            |
            ----> ext
Dentro deste diretório, foram construídos os scripts que fazem toda a geração para coleta dos resultados de acordo com o tipo da topologia, FatTree e Jellyfish.
A primeira execução foi gerar o gráfico e para isto, deve-se executar o seguinte comando:
      $sudo python graph.py
A partir deste momento, o programa em Python que gera o gráfico através da biblioteca Networkx que é instanciada na classse class NXTopology. Assim, todo o desenvolvimento para a geração do gráfico, foi possível. O que a figura 1 neste momento apresenta, são valores próximos do gráfico original, bem como a figura 2, apresenta o Grafo geral da rede criada na execução do programa.

[**Gráfico 1** - Gráfico da evolução das topologias.](https://drive.google.com/open?id=1nOH2C0uO3gMJyJtck8UEMXqxu9dJh0f3)

[**Gráfico 2** - Grafo gerado.](https://drive.google.com/open?id=1cwB8uoXOd9ySJUz0bwEuc1EuOAexsVHq)

**____________________________________________________________________________**

- O próxi passo, resultou em diversos experimentos para se tentar conseguir gerar os resultados das topologias. Todos os experimentos foram tentados fazer através de execuções que fossem ao máximo próximo do ambiente proposto, que eram para o Fat-tree = 686 Servidores e para o Jellyfish = 780 Servidores. Entretanto, nenhum ambiente operacional deu condições para tal geração, todos geraram erro. Assim, foram explorados aos máximo o contingente ideal para gerar estes experimentos. Por último como forma de aproximação de resultados, foi tentado configurar 78 servidores para execução do script. Estes scripts, se dão na forma de parâmetros que são apontados em campos específicos, como seguem:

######################################### Parameters #########################################
iperf_time = 20 # seconds
switch_switch_link_bw = 400 # Mbps
switch_host_link_bw = 100 # Mbps
**r_method =** 'ecmp8' # '8_shortest', 'ecmp64' or '8_shortest'
number_of_tcp_flows = 1 # should be 1 or 8
nx_topology = NXTopology(**number_of_servers=**78, switch_graph_degree=3, number_of_links=15)
##############################################################################################

O parâmetro r_method = é o responsável pelo método e o parâmetro number_of_servers é o responsável pelo número de servidores que se deseja gerar os experimentos. Ao configurar o número alto de servidores o sistema não consegue executar e gera erro, à medida que este valor vai diminuindo, o sistema começa a gerar alguns resultados, por isto que foi tentado gerar com diversas quantidades de servidores, mas se sucesso, os números aceitáveis para a configuração de hardware que possuímos é de 10 servidores, o qual gerou resultados próximos da realidade. Em especial os erros e demora na execução dos experimentos, se dão quando é utilizado MPTCP - multi-caminhos que além de demorar, também gera erro.
Estes dados foram configurados e extraídos através de alguns scripts que foram construídos, são eles:
* [desabilita_mptcp.sh](https://github.com/euclidesfjr/TP-01/blob/master/CS244_jellyfish/pox/ext/desabilita_mptcp.sh)
* [habilita_mptcp.sh](https://github.com/euclidesfjr/TP-01/blob/master/CS244_jellyfish/pox/ext/habilita_mptcp.sh)
* [treinamentos.sh](https://github.com/euclidesfjr/TP-01/blob/master/CS244_jellyfish/pox/ext/treinamentos.sh)

O script principal é o **treinamentos.sh**, pois é através dele que todas os tipos e formas a serem executadas foram configurados, ao qual no final das execuções, que devem ser geradas as tabelas, conforme a seguir:

- última tabela experimental para a geração com 78 servidores:

---------------- TABELA DOS RESULTADOS EXTRAÍDOS OS EXPERIMENTOS ------

----------------------------------------------------------------

|CONGESTION      | FAT-TREE (78 SVRS)|   JELLYFISH (78 SVRS)   |

|CONTROL         |        ECMP       | ECMP   |8-SHORTEST PATHS|

|TCP 1 FLOW      |                   | 48.48% |   35.52%       |

|TCP 8 FLOWS     |                   | 53.04% |   53.98%       |

|MPTCP 8 SUBFLOWS|                   | 59.17% |   42.15%       |

----------------------------------------------------------------

Execuções dos experimentos realizadas com Sucesso!

- A tabela oficial para os experimentos que se aproximou dos resultados experados, só foram possíveis através da passagem de parâmetros para 10 servidores, como segue:

---------------- TABELA DOS RESULTADOS EXTRAÍDOS OS EXPERIMENTOS ------

----------------------------------------------------------------

|CONGESTION      | FAT-TREE (10 SVRS)|  JELLYFISH (10 SVRS)    |

|CONTROL         |        ECMP       | ECMP   |8-SHORTEST PATHS|

|TCP 1 FLOW      |                   | 94.27% |   93.52%       |

|TCP 8 FLOWS     |                   | 94.91% |   93.36%       |

|MPTCP 8 SUBFLOWS|                   | 86.44% |   36.64%       |

----------------------------------------------------------------

Execuções dos experimentos realizadas com Sucesso!














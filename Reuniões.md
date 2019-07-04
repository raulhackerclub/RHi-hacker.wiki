## 29/06/2019
Zeca e Pablo estudaram o [https://github.com/raulhackerclub/RHi-hacker/blob/master/diagrams/sequence_diagram_RHi-hacker.drawio](diagrama de sequência da mesa) e iniciaram um diagrama para o Robô.
Ele foi [revisado](https://github.com/raulhackerclub/RHi-hacker/commit/0fec23830bb9a392054c6a811b0125c59c4df7ca) de forma a remover partes desnecessárias.

## 15/06/2019

## 01/06/2019

## 18/05/2019
Confirmamos a nova estrutura de trilhas da mesa e montamos o primeiro slot (incluindo novo posicionamento do LED), concluímos que a tampa precisará ser fechada caindo de cima em vez de escorregando por guias, e vimos que o modo de fixação dos terminais do resistor da peça precisará de redesign. Foi também feita uma introdução do github e seu wiki, além do diagrama inicial de estados para a mesa e robô feito por Pablo.

### Novas trilhas
[As trilhas desenhadas por Zeca](https://raw.githubusercontent.com/raulhackerclub/RHi-hacker/master/imagens/novas-trilhas.jpg) foram montadas por Marcelo, e nós soldamos as devidas conexões dos resistores e LEDs para o primeiro slot. Vimos que a organização de cabos ficou razoável e tudo funcionou como esperado, pelo menos na estrutura :)

### Novo LED
Foi decidido que os LEDs deverão ser instalados diretamente na mesa em vez da tampa. Isto facilita as suas conexões e diminui estresse nos terminais. Foi decidido que os LEDs serão soldados à uma barra de pinos com dois terminais, o qual será preso no fundo da mesa com furos e cola quente. O LED apontará direto para cima e será visível através de um furo na tampa.

### Fechamento da tampa
Como as conexões dos LEDs precisam estar afixadas à base ao invés da tampa, a tampa será adaptada para ser fechada a partir de cima. Ela pode simplesmente entrar verticalmente na sua posição ou ser acionada a partir de uma dobradiça num dos lados. A primeira forma foi a escolhida por ser mais simples e não causar problemas extra.

### Terminais da peça
Temos visto com o tempo que o modo de afixação dos terminais da peça é problemático. Hoje ficou claro que não será possível continuar sem um redesign porque ele falha em se conectar com os terminais da mesa 80% das vezes.

Atualmente, o resistor reside dentro da tampa de plástico, seus terminais são colocados pra fora por buracos e então enrolados e feitos em duas esferas de solda.
O problema é que estas esferas de solda se provam muito difíceis de formar conexões sólidas com a fita condutora da mesa.

Ficamos de pensar em soluções alternativas de como fazer esta conexão funcionar de maneira robusta, e apresentá-las na próxima reunião.

### Github, Wiki e Diagrama de estados
Foi apresentado o modo de uso padrão do github e seu wiki.
Também foram apresentados os [Diagramas de estado da Mesa e do Robô](https://www.draw.io/#Hraulhackerclub%2FRHi-hacker%2Fmaster%2Fdiagrams%2Fstate_diagram_RHi-hacker.drawio) (feitos no Drawio) que servirão para montar a lógica baseada em uma máquina de estados finitos. 


## 04/05/2019
Discutimos primariamente sobre a comunicação wireless e a estrutura física da mesa de controle.

### Comunicação wireless
A comunicação wireless se provou bem fácil e funcionou de primeira! Vimos que o sinal é interrompido facilmente caso se posicione um saco de ossos e sangue no caminho dele.
Criamos um sketch de [sender](https://github.com/raulhackerclub/RHi-hacker/tree/master/reunioes/2019-05-04/nrfc24-sender) e [receiver](https://github.com/raulhackerclub/RHi-hacker/tree/master/reunioes/2019-05-04/nrfc24-receiver) para testar os módulos.

### Mesa de controle
Vimos que a mesa precisa ter, no mínimo, 3 trilhas por linha de 4 slots. A primeira trilha será continua, terá a alimentação comum (5v) e servirá como o primeiro ponto de contato da peça de comando. 

A segunda será segmentada por slot (não-contínua), estará ligada à terceira trilha com o resistor fixo (10K) e ao cabo de leitura analógica, e servirá como o segundo ponto de contato.

A terceira será continua e terá o GND comum.

## 20/04/2019
Discutimos primariamente o modo de identificação da de controle na mesa.

Criamos [um sketch](https://github.com/raulhackerclub/RHi-hacker/tree/master/reunioes/2019-04-20/MP1) para testar a identificação de uma peça.
A mesa foi montada com uma trilha em 5v e outra em GND.
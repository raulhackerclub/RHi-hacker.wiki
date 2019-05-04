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
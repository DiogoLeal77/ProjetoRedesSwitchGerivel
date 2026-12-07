# IGMP Snooping Desligado

O IGMP Snooping permite ao switch entregar o tráfego multicast apenas aos dispositivos que o pediram. Sem ele, o switch inunda todas as portas, mesmo que os dispositivos não o tenham pedido.

## Configuração do Switch

- Enable IGMP Snooping: Desligado
- Unknown Multicast Drop: Desligado

## O Emissor (PC Fixo .138)

O PC Fixo enviou o tráfego multicast para o grupo `239.1.1.1`.

## O Observador (Portátil A .163)

O Portátil A apenas tinha o Wireshark ligado, sem ter pedido o grupo. No entanto, como o snooping está desligado, o switch inunda a rede e o Wireshark do A vê os pacotes.

## O Recetor (Portátil B .164)

O Portátil B correu o comando no CMD e juntou-se ao grupo.

Como o snooping está desligado, o Wireshark do B também continua a ver o tráfego.

## Conclusão

Com o IGMP Snooping desligado, o tráfego multicast é inundado por toda a rede. Tanto o Portátil A como o Portátil B recebem os dados, mesmo que o A não tenha feito o pedido. Isto representa um desperdício de largura de banda.

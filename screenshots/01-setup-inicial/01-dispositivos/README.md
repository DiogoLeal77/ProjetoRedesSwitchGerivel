# Dispositivos

## Zyxel GS1200-5: switch gerível

| Campo | Valor |
|---|---|
| Modelo | Zyxel GS1200-5 |
| Tipo | Switch gerível (smart managed) |
| Portas | 5× Gigabit Ethernet (RJ45) |
| Funções principais | VLANs, port mirroring, QoS, link aggregation, IGMP snooping |
| Papel no projeto | Equipamento utilizado para configurar e testar funcionalidades de gestão de rede |

### Fotos

Vista superior do equipamento.

![Zyxel de cima](02-zyxel-cima.png)

Vista frontal com as 5 portas RJ45 e os LEDs de estado.

![Zyxel de frente](01-zyxel-frente.png)

### Porquê este switch

O Zyxel GS1200-5 foi escolhido por ser um switch gerível, permitindo configurar e testar funcionalidades que não estão disponíveis num switch não-gerível convencional.

| Funcionalidade | O que acrescenta |
|---|---|
| VLANs | Segmentar a rede em domínios isolados sem separar fisicamente os dispositivos |
| Port mirroring | Duplicar tráfego de uma porta para análise com Wireshark |
| QoS | Priorizar ou limitar largura de banda por porta ou tipo de tráfego |
| Link aggregation | Combinar várias ligações físicas para aumentar a capacidade de ligação entre equipamentos compatíveis |
| IGMP snooping | Controlar a distribuição de tráfego multicast na rede |

## Clientes de teste

O projeto utiliza dois portáteis como dispositivos clientes para realizar os diferentes ensaios de rede, permitindo gerar, receber e analisar tráfego.

### Portátil 1

![Portátil 1](03-portatil-1.png)

### Portátil 2

![Portátil 2](04-portatil-2.png)

### Os dois portáteis

Os dois equipamentos utilizados como clientes de teste no projeto.

![Portáteis lado a lado](05-portateis-lado-a-lado.png)

# Montagem física

O switch gerível está inserido a jusante do Switch 2, mantendo a infraestrutura de rede doméstica existente. Os dois portáteis de teste estão ligados diretamente ao Zyxel GS1200-5, permitindo realizar ensaios de comunicação, segmentação e análise de tráfego.

O PC fixo poderá também ser ligado ao switch gerível através da porta 4 ou 5, conforme as necessidades dos testes.

## Intuito da montagem

Esta disposição permite utilizar o switch gerível como equipamento central dos testes:

- Switch 2 → switch gerível: permite disponibilizar a ligação à rede doméstica.
- Portáteis ligados ao switch gerível: permitem realizar testes de comunicação, segmentação VLAN e análise de tráfego.
- PC fixo ligado ao switch gerível: permite adicionar um terceiro equipamento aos testes, quando necessário.

## Portas usadas
| **Porta do switch gerível** | **Ligada a** | **Notas** |
| --------------------------- | ------------ | -------- |
| Porta 1 | Switch 2 | Ligação à rede existente |
| Porta 2 | Portátil 1 | Cliente de teste principal |
| Porta 3 | Portátil 2 | Cliente de teste secundário |
| Porta 4 | Equipamento adicional | Disponível para diferentes testes e configurações |
| Porta 5 | Equipamento adicional | Disponível para diferentes testes e configurações |

## Fotos

Os dois portáteis utilizados como clientes de teste, ligados entre si através de um cabo Ethernet e ao switch gerível.

![Portáteis ligados por Ethernet](01-portateis-ligados.png)

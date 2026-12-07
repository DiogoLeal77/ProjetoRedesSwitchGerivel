# Montagem física

O switch gerível será integrado na infraestrutura de rede doméstica através do Switch 2. Os dois portáteis de teste serão ligados diretamente ao Zyxel, permitindo concentrar neste equipamento as ligações utilizadas nos ensaios.

## Intuito da montagem

A disposição dos equipamentos permite realizar os testes de rede sem necessidade de alterar a estrutura física da rede doméstica existente.

- Switch 2 ligado ao Zyxel: estabelece a ligação entre a infraestrutura doméstica e o equipamento utilizado nos testes.
- Portáteis ligados ao Zyxel: ambos os clientes de teste serão ligados diretamente ao mesmo switch, permitindo que o tráfego entre eles seja encaminhado pelo equipamento.
- Switch 1 e restante rede doméstica: mantêm a sua configuração e ligações físicas originais.

Esta organização permite realizar experiências de segmentação através de VLANs, espelhamento de tráfego (port mirroring) e priorização de tráfego (QoS).

A ligação ao Switch 2 mantém a conectividade com a rede doméstica. Por isso, o isolamento dos dispositivos de teste relativamente aos restantes equipamentos depende também da configuração das VLANs e das respetivas regras de comunicação.

## Portas usadas

| Porta do switch gerível | Ligada a | Notas |
|---|---|---|
| Porta 1 | Switch 2 | Ligação à infraestrutura de rede existente |
| Porta 2 | Portátil 1 | Cliente de teste principal |
| Porta 3 | Portátil 2 | Cliente de teste secundário |
| Portas 4–5 | — | Livres para futuras ligações |

## Fotos

Cablagem física do switch gerível e respetiva ligação ao Switch 2.

![Cablagem física](01-cablagem-fisica.png)

Portátil 1: equipamento selecionado como cliente de teste principal.

![Portátil 1](../01-dispositivos/03-portatil-1.png)

Portátil 2: equipamento selecionado como cliente de teste secundário.

![Portátil 2](../01-dispositivos/04-portatil-2.png)

Vista geral dos dois portáteis selecionados para os testes.

![Vista geral](../01-dispositivos/05-portateis-lado-a-lado.png)

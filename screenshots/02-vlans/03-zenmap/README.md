# Verificação das VLANs com Nmap/Zenmap

Foi utilizada a ferramenta Zenmap, interface gráfica do Nmap, para analisar a visibilidade dos dispositivos entre VLANs e identificar portas e serviços nos equipamentos de teste.

## PC fixo — VLAN 1

Foi realizado um scan ao intervalo `10.0.0.2-10.0.0.3`. O resultado indicou 0 hosts ativos.

![Scan do PC fixo na VLAN 1](01-zenmap-pcfixo-vlan1-0-hosts.png)

## Portátil 1 — VLAN 10

O scan ao endereço `10.0.0.2` identificou as portas `135`, `139` e `445` como abertas.

![Scan inicial do Portátil 1](02-zenmap-portatil1-inicio.png)

![Resultado final do scan do Portátil 1](03-zenmap-portatil1-fim.png)

## Portátil 2 — VLAN 10

O scan ao endereço `10.0.0.3` identificou as 1000 portas analisadas como filtradas.

![Scan inicial do Portátil 2](04-zenmap-portatil2-inicio.png)

![Resultado final do scan do Portátil 2](05-zenmap-portatil2-fim.png)

## Conclusão

Os resultados evidenciam diferenças na visibilidade dos dispositivos consoante a VLAN de origem. A partir do PC fixo, na VLAN 1, não foram identificados hosts ativos no intervalo analisado. A partir dos portáteis, na VLAN 10, foram obtidos resultados de análise dos equipamentos, incluindo portas abertas e filtradas.

O estado `filtered` indica que o Nmap não conseguiu determinar se as portas estão abertas ou fechadas, devido à filtragem do tráfego de rede.

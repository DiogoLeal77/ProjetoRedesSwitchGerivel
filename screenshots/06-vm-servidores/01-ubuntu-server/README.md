# Ubuntu Server

## Criação e configuração da máquina virtual

Para disponibilizar um servidor Linux dedicado aos testes de rede e à configuração de serviços, foi criada uma máquina virtual através do Oracle VM VirtualBox, utilizando a imagem ISO do Ubuntu Server.

### Criação da máquina virtual

Foi criada uma máquina virtual com o nome Ubuntu Server, à qual foi associada a imagem ISO de instalação do sistema operativo.

![Criação da máquina virtual e seleção da ISO](01-criacao-vm-iso.png)

### Recursos de hardware

Foram definidos os recursos de hardware atribuídos à máquina virtual, nomeadamente a quantidade de memória RAM e o espaço de armazenamento em disco.

![Configuração dos recursos de hardware](02-recursos-hardware.png)

### Configuração da rede

O adaptador de rede da máquina virtual foi configurado em modo Bridge (Adaptador em Ponte), permitindo que o Ubuntu Server fique ligado diretamente à rede local e tenha um endereço IP próprio, acessível a partir de outros dispositivos da mesma rede.

![Configuração do adaptador de rede em Bridge](03-rede-bridge.png)

## Instalação do Ubuntu Server

Durante a instalação foi selecionada a opção de instalação do Ubuntu Server.

![Seleção da instalação do Ubuntu Server](04-instalacao-ubuntu-server.png)

Não são apresentados todos os passos da instalação, mas apenas os considerados mais relevantes para a configuração e utilização do servidor.

### Configuração do endereço IP

Durante a instalação, foi atribuído manualmente um endereço IPv4 estático ao servidor, permitindo manter um endereço fixo para futuras ligações e testes.

| Parâmetro | Valor |
|---|---|
| Endereço IPv4 | 192.168.1.169/24 |

![Configuração do endereço IP do Ubuntu Server](05-configuracao-ip.png)

## Acesso remoto por SSH

Após a instalação e configuração do servidor, foi estabelecida uma ligação remota através de SSH, utilizando o PuTTY num dos portáteis da rede local.

Esta ligação permite aceder ao Ubuntu Server remotamente através do endereço IPv4 configurado, sem necessidade de interagir diretamente com a máquina virtual.

![Acesso remoto ao Ubuntu Server através de SSH](06-acesso-ssh-putty.png)

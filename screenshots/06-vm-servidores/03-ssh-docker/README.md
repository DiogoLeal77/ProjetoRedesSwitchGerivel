# Acesso SSH e Docker

Esta pasta documenta a preparação do servidor virtualizado (Ubuntu Server) para receber os serviços de rede. O acesso por SSH e a instalação do Docker são comuns ao phpIPAM, ao NetBox e ao Zabbix, que correm todos na mesma máquina virtual.

## Acesso ao Servidor (SSH via PuTTY)

A instalação foi feita remotamente a partir do PC Fixo, usando o PuTTY para aceder ao terminal do Ubuntu Server através de SSH.

![PuTTY Config](01-putty-config.png)
![PuTTY Login](02-putty-login.png)

## Criação do Docker e Docker Compose

### Porquê o Docker?
Em vez de instalar cada aplicação e a respetiva base de dados diretamente no Ubuntu (o que poderia gerar conflitos de versões e dependências), optou-se pelo Docker. O Docker permite empacotar cada aplicação com todas as suas dependências num "container" isolado. O Docker Compose é a ferramenta que lê um ficheiro de configuração e levanta vários containers ao mesmo tempo, ligando-os automaticamente numa rede virtual privada.

### Comandos de Instalação
Os comandos abaixo foram executados no terminal do Ubuntu (via SSH).

    sudo apt update && sudo apt upgrade -y
    sudo apt install -y docker.io docker-compose-v2 git
    sudo systemctl enable --now docker
    sudo usermod -aG docker $USER

*(Após estes comandos, o utilizador saiu e voltou a entrar na sessão SSH para aplicar as permissões).*

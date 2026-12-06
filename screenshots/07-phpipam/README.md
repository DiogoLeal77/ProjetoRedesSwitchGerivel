# phpIPAM (Gestão de IPs)

O phpIPAM é uma aplicação web de código aberto para gestão de endereçamento IP (IPAM - IP Address Management). Permite documentar sub-redes, endereços IP utilizados e dispositivos da rede, evitando conflitos de IPs e facilitando a gestão da infraestrutura.

A aplicação foi instalada no servidor virtualizado (Ubuntu Server) através do Docker, utilizando o Docker Compose para orquestrar dois containers: um para a aplicação web e outro para a base de dados (MariaDB). O acesso por SSH e a instalação do Docker estão documentados em [06-vm-servidores/03-ssh-docker](../06-vm-servidores/03-ssh-docker/).

## Configuração do Container (docker-compose.yml)

O ficheiro `docker-compose.yml` foi criado na pasta `~/homelab/phpipam`. Este ficheiro define a arquitetura do serviço.

### O código de criação do container

    services:
      phpipam-db:
        image: mariadb:10.11
        environment:
          MYSQL_ROOT_PASSWORD: <password-root-bd>
        volumes:
          - phpipam_db_data:/var/lib/mysql
        restart: unless-stopped

      phpipam-web:
        image: phpipam/phpipam-www:1.6
        ports:
          - "8081:80"
        environment:
          TZ: Europe/Lisbon
          IPAM_DATABASE_HOST: phpipam-db
          IPAM_DATABASE_USER: phpipam
          IPAM_DATABASE_PASS: <password-bd-phpipam>
          IPAM_DATABASE_NAME: phpipam
        depends_on:
          - phpipam-db
        restart: unless-stopped

    volumes:
      phpipam_db_data:

*(As passwords reais foram substituídas por marcadores neste documento.)*

### Utilidade de cada bloco:
*   **`phpipam-db`**: Define o container da base de dados usando a imagem oficial do MariaDB. A diretiva `volumes` garante que os dados não são perdidos se o container for reiniciado.
*   **`phpipam-web`**: Define o container da aplicação web. A diretiva `ports: "8081:80"` mapeia a porta 80 interna do container para a porta 8081 do servidor virtualizado, permitindo o acesso a partir do browser do PC Fixo. A diretiva `depends_on` garante que a base de dados arranca antes da aplicação web.
*   **`volumes`**: Declara o volume para o Docker saber onde guardar os dados de forma persistente.

## Arranque e Gestão dos Serviços

Para arrancar os containers em segundo plano:

    cd ~/homelab/phpipam
    docker compose up -d
    docker compose ps

*(Durante o arranque, o Docker descarregou as imagens e criou a rede virtual entre eles).*

## Evidências da Instalação

O processo de instalação foi feito através do browser no PC Fixo, acedendo a `http://192.168.1.169:8081`.

**1. Ecrã de boas-vindas do instalador:**
![Bem-vindo](01-phpipam-bem-vindo.png)

**2. Escolha do tipo de instalação da base de dados:**
![Tipo de BD](02-phpipam-tipo-bd.png)

**3. Base de dados instalada com sucesso:**
![BD Instalada](03-phpipam-bd-instalada.png)

**4. Configuração pós-instalação (password e URL):**
![Pós-instalação](04-phpipam-postinstall.png)

**5. Dashboard final do phpIPAM:**
![Dashboard](05-phpipam-dashboard.png)

## Conclusão

O phpIPAM está acessível em `http://192.168.1.169:8081` e o dashboard confirma a instalação bem-sucedida.

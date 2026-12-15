# Relatório de Estudo — Instalação dos Laboratórios Web: DVWA e WebGoat no Kali

**Autor:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA
**Data:** 14/12/2026
**Ambiente:** Kali Linux em máquina virtual no VirtualBox, Docker local. Os dois laboratórios rodam em containers acessíveis só de dentro do Kali (`localhost`), sem exposição para a rede de casa nem para a internet. São aplicações intencionalmente vulneráveis: nunca publicar em servidor real.

## Objetivo

Depois de fechar o Ciclo 1 no Metasploitable 2 (Exercícios 0–5), montar a próxima frente de prática: laboratórios de aplicação web. DVWA (Damn Vulnerable Web Application), para praticar falhas clássicas de forma direta, e WebGoat (OWASP), para lições guiadas. Metasploitable 3 ficou planejado para depois, porque a construção dele com Vagrant/Packer é pesada e pede conferência de disco e memória antes.

## DVWA

### Erro 1 — imagem antiga fora do ar

Primeira tentativa, com a imagem que circulava antigamente:

```bash
sudo docker run -d --name dvwa -p 8080:80 vulnerables/web-dvwa
```

Resultado:

```
Unable to find image 'vulnerables/web-dvwa:latest' locally
docker: Error response from daemon: pull access denied for vulnerables/web-dvwa,
repository does not exist or may require 'docker login': denied
```

A imagem `vulnerables/web-dvwa` não está mais disponível no Docker Hub. Não era problema de senha nem do Docker local: o repositório simplesmente não existe mais naquele endereço. **Lição: tutorial antigo aponta para imagem antiga; conferir a fonte oficial do projeto antes de insistir.**

### Caminho oficial: repositório + Docker Compose

O projeto oficial (digininja/DVWA) traz um `compose.yml` que sobe a aplicação junto com o banco MariaDB:

```bash
git clone https://github.com/digininja/DVWA.git
cd DVWA
sudo docker compose up -d
```

### Erro 2 — plugin do Compose não instalado

```
unknown shorthand flag: 'd' in -d
Usage: docker [OPTIONS] COMMAND [ARG...]
```

O Docker estava instalado, mas sem o plugin do Compose. Sem ele, o Docker lê `compose` como opção desconhecida e tropeça no `-d`.

### Erro 3 — nome do pacote

```bash
sudo apt update && sudo apt install -y docker-compose-v2
```
```
Error: Unable to locate package docker-compose-v2
```

No repositório do Kali, o pacote tem o nome clássico:

```bash
sudo apt install -y docker-compose
```

Instalou a versão 2.40.3. Com esse pacote, o comando é com hífen:

```bash
sudo docker-compose up -d
```

Ele baixou as duas imagens (aplicação, cerca de 212 MB, e banco de dados), criou rede e volume próprios e subiu os containers `dvwa-dvwa-1` e `dvwa-db-1`.

### Acesso e primeiros passos

```
http://localhost:4280
```

Repare: a porta oficial do Compose é **4280**, não 8080, e já vem amarrada só no `localhost`, que é o jeito seguro.

- Login: `admin` / senha: `password`
- Na primeira entrada: clicar em **Create / Reset Database**
- Em **DVWA Security**: deixar o nível em **Low** para começar
- Módulos disponíveis no menu: Command Injection, CSRF, File Inclusion, File Upload, Insecure CAPTCHA, SQL Injection, SQL Injection (Blind), Weak Session IDs, XSS (DOM, Reflected, Stored), CSP Bypass, JavaScript Attacks, Authorisation Bypass, Open HTTP Redirect, Cryptography, API, entre outros

### Comandos do dia a dia (DVWA)

```bash
cd ~/DVWA
sudo docker-compose up -d     # ligar
sudo docker-compose down      # desligar
sudo docker-compose ps        # ver se está rodando
```

## WebGoat

Instalação direta, um comando, já amarrando as portas só no `localhost`:

```bash
sudo docker run -d --name webgoat -p 127.0.0.1:8081:8080 -p 127.0.0.1:9090:9090 webgoat/webgoat
```

A imagem baixou sem erro e o container subiu. Como o WebGoat é Java, ele demora uns 30 segundos para acordar por dentro; abrir a página antes disso pode dar erro de conexão, é só esperar e atualizar.

### Acesso e primeiros passos

```
http://localhost:8081/WebGoat
```

- Clicar em **"or register yourself as a new user"** e criar uma conta de aluno local (usuário e senha inventados, ficam só dentro do container)
- As lições são guiadas, em ordem, diferente do DVWA que entrega a falha direto

### Comandos do dia a dia (WebGoat)

```bash
sudo docker stop webgoat     # parar
sudo docker start webgoat    # ligar de novo
sudo docker ps               # ver containers rodando
```

## Resumo dos erros e correções

| Erro | Causa | Correção |
|---|---|---|
| `pull access denied` na imagem `vulnerables/web-dvwa` | Imagem antiga removida do Docker Hub | Usar o repositório oficial com Docker Compose |
| `unknown shorthand flag: 'd'` | Plugin do Compose não instalado | Instalar o Compose |
| `Unable to locate package docker-compose-v2` | Nome do pacote diferente no Kali | `sudo apt install -y docker-compose` e comando com hífen |

## Regras de segurança dos laboratórios web

- DVWA e WebGoat são **intencionalmente vulneráveis**. Rodam só em `localhost`, dentro do Kali. Nunca expor para a rede de casa, nunca publicar em hospedagem, nunca deixar em bridge.
- Ao terminar de praticar, parar os containers. Laboratório desligado não é porta aberta.
- Prática só nesses ambientes ou com autorização por escrito e escopo fechado.

## O que fica pronto para praticar

- **DVWA** em `http://localhost:4280` — falhas web clássicas, nível Low para começar
- **WebGoat** em `http://localhost:8081/WebGoat` — lições guiadas da OWASP
- **Ciclo 2 do Metasploitable 2** (Exercícios 6–12) montado, um exercício por porta nova
- **Metasploitable 3** planejado, pendente de conferência de disco e memória

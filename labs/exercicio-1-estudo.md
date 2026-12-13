# Exercício 1 — Reconhecimento e Enumeração com Nmap (Relatório de Estudo)

**Data:** 12/12/2026 · **Ambiente:** laboratório isolado (VirtualBox, rede interna)
**Atacante:** Kali Linux 10.10.10.101 · **Alvo:** Metasploitable 2, 10.10.10.100

> Prática em laboratório. Em ambiente real, só com autorização por escrito e escopo fechado.

## Objetivo

Descobrir quais serviços o alvo expõe, em quais portas, e qual a versão de cada um, para escolher o caminho de exploração pela evidência, não por chute.

## Comandos usados

```bash
nmap -sC 10.10.10.100
nmap -sV -sC -oN scan-metasploitable.txt 10.10.10.100
```

- `-sC`: scripts padrão do NSE, que conversam com o serviço e trazem informação extra.
- `-sV`: detecção de serviço e versão.
- `-oN`: salva a saída em arquivo de texto.

## Achados principais

- **21/FTP vsftpd 2.3.4**: login anônimo, texto puro, versão com backdoor conhecido.
- **22/SSH**: chave DSA 1024 bits, fraca.
- **23/Telnet, 512/exec, 513/login, 514/shell**: serviços antigos sem criptografia.
- **25/SMTP**: VRFY aceito, SSLv2 com cifras fracas, certificado vencido em 2010.
- **53/DNS BIND 9.4.2**, **80/HTTP** "Metasploitable2 - Linux", **111/rpcbind** com NFS.
- **139/445 SMB Samba 3.0.20**: conta guest, `message_signing: disabled (dangerous, but default)`.
- **1524/ingreslock**: shell root sem senha, clássico do lab.
- **3306/MySQL 5.0.51a** e **5432/PostgreSQL**: bancos expostos.
- **5900/VNC**, **6000/X11**, **6667/IRC**, **8009/ajp13**, **8180/Tomcat 5.5**.

## Leitura dos scripts NSE

- `ftp-syst` logou como anônimo e revelou a versão do vsftpd.
- `smb-os-discovery` identificou a máquina: METASPLOITABLE, Samba 3.0.20, domínio localdomain.
- `ssl-cert` entregou a idade do sistema: certificado vencido em 2010.
- MAC `08:00:27` confirma VM VirtualBox, ou seja, laboratório, não máquina real.

## Conclusão do exercício

Inventário completo do alvo montado e salvo. Dois caminhos de entrada priorizados pela versão: vsftpd 2.3.4 (Exercício 2) e Samba 3.0.20 (Exercício 3).

## Leitura defensiva

Cada porta aberta é superfície de ataque. Serviço antigo, sem criptografia e com login anônimo é achado pronto para relatório de cliente, com recomendação de atualização e fechamento do que não é usado.

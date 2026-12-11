# Lab de reconhecimento — rede doméstica (exemplo)

> **Versão pública de portfólio.** Os endereços IP abaixo são fictícios (trocados para publicação) e nenhum endereço MAC real é exibido. O mapeamento foi feito com Nmap na própria rede, no Kali Linux (VM no VirtualBox, interface em modo bridge). Uso: estudo Blue/Red Team. IPs de DHCP mudam com o tempo; os endereços abaixo são ilustrativos.

## Objetivo

Descobrir quais hosts estão vivos na rede, quais portas estão abertas e quais serviços rodam nelas — só na rede própria — e ler cada achado do ponto de vista defensivo.

## Topologia encontrada

- **Rede do provedor (192.168.10.0/24):** roteador do provedor, TV, aparelho de streaming e celulares da casa.
- **Rede do segundo roteador (192.168.20.0/24):** criada pelo segundo aparelho; ficam nela o PC e o Kali em bridge (eth0 192.168.20.100 no exemplo).
- O Nmap não atravessa o segundo roteador por ARP (descoberta local), mas os pacotes saem do PC, passam pelo segundo roteador e chegam à rede do provedor — por isso o scan `nmap -sn 192.168.10.0/24` funcionou a partir da rede de trás.

## Achados (comandos e leitura)

### 1. Roteador do provedor — 192.168.10.1
Scan `-sS` na rede inteira mostrou 4 portas abertas: **22 (SSH), 80 (HTTP), 1900 (UPnP) e 8080**.
- 80/8080: páginas de administração do roteador.
- 22: acesso SSH do roteador.
- 1900: UPnP.
**Leitura defensiva:** roteador com SSH aberto e senha fraca ou padrão de fábrica é porta de entrada clássica. UPnP aberto permite que aparelhos abram portas automaticamente. Ação sugerida: confirmar se a senha de admin não é a padrão e trocar se for; avaliar desligar o UPnP e o acesso remoto, se houver.

### 2. TV — 192.168.10.50
Identificada pelas portas **8008 e 8009 abertas** (serviço `ssl/castv2`, Google Cast) no scan `-sV`.
**Leitura:** porta aberta denuncia o serviço que está escutando. A TV some dos scans quando entra em standby (desliga o Wi-Fi/para de responder a ping) — comportamento normal de mapa de rede dinâmico.

### 3. Aparelho de streaming — 192.168.10.60
Identificado pela porta **7000 aberta** (AirTunes/AirPlay). O `curl -v http://192.168.10.60:7000/info` devolveu um plist binário que, convertido com `plistlib`, revelou nome, modelo, sistema e suporte a AirPlay de vídeo.
**Leitura defensiva:** o aparelho estava com o controle externo (ECP, porta 8060) em **modo limitado** — comando de consulta bloqueado. Bom sinal: o aparelho não aceita controle de qualquer um na rede local. O AirPlay continua funcionando porque é outro protocolo (reprodução, não controle remoto).

### 4. Celulares da casa — .70, .71, .72, .73 (e um .74 transitório)
Todas as 1000 portas fechadas nos scans `-sV` e `-sS`.
**Leitura:** celular não roda servidor; porta fechada = sem entrada. Comportamento esperado e saudável. Hosts que somem entre scans são típicos de celular em repouso ou fora do Wi-Fi; com DHCP, o mesmo aparelho pode voltar com outro IP.

### 5. Segundo roteador — 192.168.10.2 (visto da rede do provedor)
999 portas filtradas, sem resposta.
**Leitura:** firewall descartando pacotes do lado WAN — normal para um roteador visto de fora da sua rede.

### 6. Câmera Wi-Fi — não encontrada
Nenhum host respondeu nas portas de câmera (554/RTSP, 80, 8000, 8554, 37777, 8899, 8080) nos scans feitos. Hipóteses em aberto: desligada/dormindo, em outra rede ou conectada de outra forma. Bluetooth foi descartado como meio de transmissão de vídeo (serve só para configuração inicial; o vídeo vai por Wi-Fi).

## O que o scan ensina (conceitos)

- **Porta aberta denuncia serviço:** 8008/8009 = Cast, 7000 = AirPlay, 22 = SSH, 1900 = UPnP.
- **SYN-ACK = aberta, RST = fechada, silêncio/filtrada = firewall ou host dormindo.**
- **O mapa muda:** standby de TV e repouso de celular fazem hosts aparecerem e sumirem entre scans.
- **Reconhecimento ≠ exploração:** o Nmap diz o que está aberto; explorar exige vulnerabilidade conhecida e módulo. Na rede de casa, o teste útil é de configuração (senha padrão, UPnP, controle externo).

## Limites e cuidados

- Escaneamento só em rede própria, isolada ou autorizada.
- Não testar senha em massa no roteador: poucas tentativas erradas podem travar o acesso.
- Para publicar em portfólio/GitHub, trocar IPs e MAC reais por versões fictícias e remover identificadores do aparelho — como feito nesta versão.

## Próximos passos sugeridos

1. Conferir a senha de admin do roteador do provedor (não é a padrão?) e avaliar desligar UPnP.
2. Se quiser mapa fixo: reservar IP por aparelho (DHCP reservation) no roteador.
3. Confirmar se a câmera está ligada e em qual Wi-Fi ela está conectada.

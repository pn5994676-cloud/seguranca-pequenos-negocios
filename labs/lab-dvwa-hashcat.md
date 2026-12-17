# Relatório de Estudo — Sessão 3 no DVWA: quebrando os hashes com hashcat

**Autor:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA
**Data da prática:** 16/12/2026 (noite)
**Ambiente:** Kali Linux do autor; hashes extraídos por ele na Sessão 2 do DVWA local (`http://localhost:4280`), módulo SQL Injection
**Regra do lab:** prática em laboratório local e isolado, só com os hashes do próprio DVWA. Quebrar hash de terceiro sem autorização por escrito é invasão, mesmo "só para ver". Fora de laboratório, teste assim só com autorização por escrito e escopo fechado.

## Objetivo

Fechar o ciclo começado nas sessões anteriores:

1. **Sessão 1 — SQL Injection:** a tautologia (`1' OR '1'='1`) mudou a pergunta que o site faz ao banco e devolveu todos os usuários.
2. **Sessão 2 — UNION:** juntando uma segunda consulta à primeira, a página devolveu usuário e hash de senha de todos os cadastros.
3. **Sessão 3 — hashcat (esta):** transformar o hash vazado em senha em texto puro.

Hash não se descriptografa: não existe caminho de volta do hash para a senha. Quebrar é chutar senhas, calcular o hash de cada chute e comparar com o hash vazado. Quando bate, a senha foi descoberta. O ataque de dicionário chuta a partir de uma lista de senhas conhecidas — aqui, a rockyou, lista de senhas vazadas que o Kali já traz.

## Os hashes da Sessão 2

| Usuário | Hash MD5 |
|---|---|
| admin | `5f4dcc3b5aa765d61d8327deb882cf99` |
| gordonb | `e99a18c428cb38d5f260853678922e03` |
| 1337 | `8d3533d75ae2c3966d7e0d4fcc69216b` |
| pablo | `0d107d09f5bbe40cade3de5c71e9e9b7` |
| smithy | `5f4dcc3b5aa765d61d8327deb882cf99` |

São 5 usuários e 4 hashes únicos: admin e smithy têm o mesmo hash, logo a mesma senha. Sem salt, senha igual gera hash igual — o vazamento já denuncia a reutilização antes de quebrar qualquer coisa.

## Bloco 1 — Preparar o arquivo de hashes (com os erros reais)

O hashcat lê os hashes de um arquivo, um por linha. A folha da sessão sugeria criar o arquivo com heredoc:

```
cat > hashes-dvwa.txt << 'EOF2'
<um hash por linha>
EOF2
```

Na prática, a colagem no terminal perdeu as quebras de linha: o primeiro hash grudou na mesma linha do comando, e o `cat` tratou o hash como nome de arquivo para ler, respondendo "No such file or directory".

A tentativa seguinte, com `echo`, também saiu invertida na colagem: o `>` foi parar antes do hash, no formato `echo > <hash> hashes-dvma.txt`. Com isso, o shell criou arquivos com nome de hash contendo o texto "hashes-dvma.txt" (16 bytes cada), e o arquivo esperado ficou vazio/inexistente. De quebra, o nome saiu `dvma` em vez de `dvwa` em algumas tentativas — nome trocado não quebra nada se for usado sempre o mesmo, mas o `cat hashes-dvma.txt` respondia "No such file or directory" porque o arquivo certo se chamava `hashes-dvwa.txt`.

A limpeza foi feita com `rm` nos arquivos criados por engano. Um deles tinha caractere invisível no nome, vindo da colagem, e nem o nome exato nem o curinga `rm 200-*` pegaram. A solução foi apagar pelo trecho visível do nome:

```
find . -maxdepth 1 -name '*8d3533*' -delete
```

O `find` procura na pasta atual, só no primeiro nível, qualquer arquivo com `8d3533` no meio do nome; o `*` dos dois lados faz caractere invisível no começo ou no fim não atrapalhar.

A criação que funcionou foi num comando só, sem depender de colar várias linhas:

```
printf '5f4dcc3b5aa765d61d8327deb882cf99\ne99a18c428cb38d5f260853678922e03\n8d3533d75ae2c3966d7e0d4fcc69216b\n0d107d09f5bbe40cade3de5c71e9e9b7\n' > hashes-dvwa.txt
```

O `\n` dentro das aspas é a quebra de linha: o `printf` escreve os 4 hashes um embaixo do outro. O arquivo final ficou com 132 bytes — exatamente 4 hashes de 32 caracteres mais as 4 quebras de linha, conferido no `ls -la`.

Lições do bloco:

- A ordem do redirecionamento importa: `echo texto > arquivo` escreve o texto no arquivo; `echo > texto arquivo` cria um arquivo chamado "texto" contendo "arquivo".
- `>` cria/sobrescreve; `>>` acrescenta no final sem apagar o que já tem.
- Colar várias linhas no terminal pode perder quebras de linha e trazer caracteres invisíveis; conferir com `cat` e `ls -la` antes de seguir.
- `rm` apaga sem perguntar e sem lixeira: conferir os nomes antes do Enter.

## O caminho de descoberta (pedido do autor)

Nesta sessão o autor pediu explicitamente para não só copiar e colar os comandos da folha, mas entender como descobrir sozinho onde as coisas estão — por exemplo, por que a wordlist mora em `/usr/share` e não em outro diretório. O caminho ensinado e praticado:

**O mapa das pastas (FHS).** O Linux tem uma convenção fixa de onde cada tipo de coisa mora:

- `/usr/share` — dados compartilhados dos programas: wordlists, ícones, documentação, modelos. Lista de palavras é "dado compartilhado", por isso a rockyou fica em `/usr/share/wordlists/`. Não é chute, é convenção.
- `/usr/bin` — os programas em si, os executáveis.
- `/etc` — configurações do sistema.
- `/var/log` — logs (já visto no estudo de Blue Team).
- `/home/kali` — a pasta pessoal do autor, onde o `hashes-dvwa.txt` foi criado.

**Perguntar para a própria máquina, em vez de decorar:**

| Pergunta | Comando |
|---|---|
| Onde está o programa? | `which hashcat` |
| Que arquivos o pacote instalou, e onde? | `dpkg -L wordlists` |
| Procurar arquivo pelo nome | `find /usr -name "*rockyou*" 2>/dev/null` |
| O que este comando faz? | `man hashcat` (sai com `q`) ou `hashcat --help` |
| Completar nome sem digitar tudo | Tab (ex.: `cat hashes-` + Tab) |

O `dpkg -L nome-do-pacote` é o truque central: todo pacote instalado sabe listar os próprios arquivos, então ferramenta nova não exige decorar caminho. O `2>/dev/null` no `find` só esconde os avisos de "permissão negada" para não poluir a tela. Até o número do modo MD5 se descobre perguntando: `hashcat --help | grep -i md5` mostra a lista de modos.

A regra que fica: **onde eu estou, onde a coisa está, como eu confirmo.**

## Blocos 2 e 3 — A wordlist e o hashcat (com o erro de caminho)

Seguindo o caminho de descoberta, o autor entrou em `/usr/share/wordlists`, confirmou a rockyou já descompactada (`rockyou.txt`, cerca de 14 milhões de senhas) e rodou:

```
hashcat -m 0 -a 0 hashes-dvwa.txt /usr/share/wordlists/rockyou.txt
```

Resultado: `Hash 'hashes-dvwa.txt': Token length exception` e `No hashes loaded`.

A causa é o caminho: nome curto (`hashes-dvwa.txt`) só é procurado **na pasta onde você está**. O autor estava em `/usr/share/wordlists`, mas o arquivo estava na pasta pessoal (`/home/kali`). Como o arquivo não foi encontrado ali, o hashcat tentou interpretar o texto `hashes-dvwa.txt` como se fosse um hash — e ele não tem tamanho de hash MD5, daí o "Token length exception".

A correção foi usar o caminho com `~`, atalho para a pasta pessoal, que funciona de qualquer lugar:

```
hashcat -m 0 -a 0 ~/hashes-dvwa.txt /usr/share/wordlists/rockyou.txt
```

Lendo o comando:

- `-m 0` — modo MD5. Cada algoritmo tem seu número na lista do hashcat.
- `-a 0` — ataque de dicionário: testar cada palavra da lista.
- Depois vêm o arquivo de hashes e a wordlist, nessa ordem.

Nome curto só funciona se o arquivo estiver na pasta atual; caminho completo (ou com `~`) funciona de qualquer lugar. É por isso que na folha a wordlist ia com caminho inteiro e o arquivo de hashes com nome curto: a folha assumia o autor na pasta pessoal.

## Resultado — 4 de 4 hashes quebrados

Status **Cracked**, os 4 hashes únicos quebrados em menos de 1 segundo. Leitura da saída do hashcat:

- `Hashes: 4 digests; 4 unique digests, 1 unique salts` — carregou os 4 hashes, todos diferentes, sem salt de verdade.
- `Passwords: 14344392` — a rockyou tinha 14.344.392 senhas para testar.
- `Speed: 72204 H/s` — o processador (i3-9100F, sem placa de vídeo no ataque) testou 72.204 senhas por segundo. Isso é lento para MD5; numa placa de vídeo seriam bilhões por segundo.
- `Progress: 4096/14344385 (0.03%)` — nem 0,03% da lista precisou ser testado. As senhas eram tão fracas que estavam logo no começo da rockyou.

Resultado casado com a tabela da Sessão 2:

| Usuário | Hash MD5 | Senha |
|---|---|---|
| admin | `5f4dcc3b5aa765d61d8327deb882cf99` | `password` |
| gordonb | `e99a18c428cb38d5f260853678922e03` | `abc123` |
| 1337 | `8d3533d75ae2c3966d7e0d4fcc69216b` | `charley` |
| pablo | `0d107d09f5bbe40cade3de5c71e9e9b7` | `letmein` |
| smithy | `5f4dcc3b5aa765d61d8327deb882cf99` | `password` (mesmo hash do admin) |

Com `admin / password`, o ciclo fecha: entrada sem parametrização → UNION → hash vazado → senha quebrada → login como administrador. É a mesma cadeia que um atacante faz num sistema real mal feito.

O comando de conferência do resultado guardado é `hashcat -m 0 ~/hashes-dvwa.txt --show`, que lista `hash:senha` de tudo que já foi quebrado (o hashcat guarda isso no potfile). Nesta sessão, o resultado foi lido direto da saída do ataque; o `--show` ficou como comando de conferência, sem print registrado.

## Bloco 5 — Leitura defensiva (nas palavras do autor)

> "sem o salt ele nao acrescenta um algoritmo aleatorio no hash fazendo com que sempre seja criado o mesmo, e com bcrypt e argon2 eles incluem o salt automaticamente"

A ideia está certa, com um ajuste fino: o salt não é um algoritmo, é um **valor aleatório** que o sistema mistura com a senha antes de calcular o hash.

- **Sem salt** (MD5 do DVWA): senha igual gera hash igual, sempre. Foi por isso que admin e smithy tinham o mesmo hash, e por isso uma tabela pronta de hashes quebra todo mundo de uma vez.
- **Com salt:** cada usuário ganha um valor aleatório próprio. Mesmo que duas pessoas usem `password`, os hashes saem diferentes, porque a mistura é diferente. Tabela pronta não serve; tem que atacar um por um.
- **bcrypt e argon2** geram e guardam o salt automaticamente junto do hash — ninguém precisa inventar nada.
- E eles são **lentos de propósito**: no MD5, o processador testou 72 mil senhas por segundo; com bcrypt bem configurado, cada chute custa caro e o atacante testa pouquíssimas senhas por segundo. Salt impede tabela pronta; lentidão impede força bruta rápida. Os dois juntos fecham a porta.

Completando a defesa: senha forte e única por sistema (para um vazamento não derrubar os outros) e MFA, principalmente para administradores, fazem a senha quebrada sozinha não bastar para entrar. E a causa raiz continua sendo a das sessões anteriores: consulta parametrizada, para a tabela nem vazar.

## Limites honestos desta prática

- Os hashes são de usuários de teste do DVWA local, com senhas fracas de propósito; o tempo de quebra (menos de 1 segundo) reflete esse cenário, não um sistema bem configurado.
- O ataque foi só de dicionário, sem regras de mutação, sem máscara e sem placa de vídeo. Senha fora da rockyou não teria caído neste teste — o que não significa que estaria segura contra outros ataques.
- O `--show` não foi confirmado por print nesta sessão; o resultado registrado veio da saída do próprio ataque.
- Nada aqui foi testado fora do laboratório isolado do autor.

## O que esta sessão provou

1. Hash vazado de senha fraca vira senha em texto puro em segundos, mesmo num processador comum.
2. MD5 sem salt denuncia reutilização (hash igual) e aceita tabela pronta; bcrypt/argon2 com salt e lentidão proposital fecham os dois caminhos.
3. A cadeia completa importa: corrigir só a senha sem corrigir a consulta parametrizada deixa a tabela vazando de novo.
4. Método de descoberta vale mais que comando decorado: mapa de pastas (FHS), `which`, `dpkg -L`, `find`, `man`/`--help`, Tab e a diferença entre nome curto e caminho completo resolvem a máquina desconhecida.

## Próxima frente

SQL Injection (Blind) no DVWA — quando a página não mostra os dados e a resposta vem por sim/não, uma letra de cada vez — ou o Exercício 7 do Ciclo 2 do Metasploitable (Tomcat 8180, login fraco/padrão no manager).

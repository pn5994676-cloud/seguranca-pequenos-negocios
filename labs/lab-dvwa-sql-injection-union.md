# Relatório de Estudo — Sessão 2 no DVWA: SQL Injection com UNION

**Autor:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA
**Data da prática:** 15/12/2026
**Ambiente:** DVWA local em `http://localhost:4280`, dentro do Kali Linux do autor, módulo SQL Injection
**Regra do lab:** prática em laboratório local e isolado. Fora de laboratório, teste assim só com autorização por escrito e escopo fechado.

## Objetivo

Na Sessão 1, a tautologia (`1' OR '1'='1`) mudou a pergunta que o site faz ao banco e devolveu todos os usuários. Nesta sessão, o objetivo foi juntar uma segunda consulta na primeira com `UNION SELECT` e ler colunas que a página nem mostrava: usuário e senha (em hash) da tabela de usuários do lab.

## Bloco 1 — Quantas colunas a consulta tem?

O `UNION` só funciona com o mesmo número de colunas da consulta original. Método: `ORDER BY` subindo até dar erro.

| Entrada | Resultado |
|---|---|
| `1' order by 1-- -` | Funcionou, voltou o admin |
| `1' order by 2-- -` | Funcionou, voltou o admin |
| `1' order by 3-- -` | Erro: `Unknown column '3' in 'ORDER BY'` |

Conclusão: a consulta tem **2 colunas**.

Leitura defensiva do erro: a mensagem vazou caminho de arquivo no servidor (`/var/www/html/vulnerabilities/sqli/source/low.php`), nome da função e o começo da consulta (`SELECT first_na...`). Erro detalhado é pista para o atacante e má prática para a defesa; o correto é mensagem genérica para o usuário e detalhe só no log interno.

O `-- -` no final comenta o resto da consulta que a página colocaria depois da entrada. O espaço depois dos dois tracinhos importa para o MySQL aceitar o comentário.

## Bloco 2 — Quais colunas aparecem na tela?

Entrada: `1' union select 111,222-- -`

Resultado: 111 apareceu em First name e 222 em Surname. As duas colunas são visíveis na tela, então são as posições onde os dados lidos vão aparecer.

## Bloco 3 — Lendo usuário e senha da tabela

Entrada: `1' union select user, password from users-- -`

Resultado: os 5 usuários de teste do lab com a coluna de senha ao lado:

| Usuário | Hash retornado |
|---|---|
| admin | `5f4dcc3b5aa765d61d8327deb882cf99` |
| gordonb | `e99a18c428cb38d5f260853678922e03` |
| 1337 | `8d3533d75ae2c3966d7e0d4fcc69216b` |
| pablo | `0d107d09f5bbe40cade3de5c71e9e9b7` |
| smithy | `5f4dcc3b5aa765d61d8327deb882cf99` |

Observações:

- A senha não veio em texto puro: veio em **hash** (MD5, neste lab). Hash é a impressão digital da senha, não a senha.
- admin e smithy têm o **mesmo hash**, logo a mesma senha. É o MD5 da palavra "password", a senha padrão do lab. Num vazamento real, hash igual denuncia reutilização de senha sem precisar quebrar nada.
- Hash de senha fraca cai em força bruta/dicionário (conexão com o lab Hydra); hash de senha forte e única, com algoritmo adequado e salt, resiste. MD5 sem salt, como aqui, é inadequado para guardar senha.

## Bloco 4 — Virada Purple: Medium e High

- **Medium:** a entrada vira lista fechada de IDs (1 a 5). Não há onde digitar a consulta, então o UNION nem começa. Observação registrada pelo autor na prática; sem print, porque não havia o que executar. É defesa por limitação de entrada: contém, não corrige.
- **High:** entrada pela Session Input, repetindo `1' union select user, password from users-- -`. Resultado: **o UNION funcionou** e devolveu a lista inteira de usuários e hashes.

### Correção registrada

Na Sessão 1 foi afirmado que o nível High usava consulta parametrizada. O print desta sessão provou que não: o High do DVWA apenas acrescenta `LIMIT 1` ao final da consulta, e o `-- -` da entrada comentou esse limite junto com o resto. Na Sessão 1, o payload sem comentário foi contido pelo limite; nesta sessão, com comentário, o limite caiu. A consulta parametrizada de verdade é o nível **Impossible** do DVWA.

Lição: defesa por remendo (lista fechada, limite de linhas) cai quando o atacante muda a entrada. Correção na raiz é prepared statement / consulta parametrizada, em que o dado do usuário nunca vira parte do comando SQL, somada a conta de banco com privilégio mínimo, hash de senha adequado com salt e mensagens de erro genéricas.

## O que esta sessão provou

1. Tautologia lista o que a página já mostra; UNION lê o que ela não mostra, inclusive outra tabela.
2. Contar colunas com `ORDER BY` e provar posições com valores de teste é o método, não chute.
3. Hash vazado ainda é vazamento: denuncia senha fraca e reutilizada.
4. Remendo de entrada não é correção; só parametrização fecha a falha.

## Próxima sessão

SQL Injection (Blind) no DVWA: quando a página não mostra os dados e a resposta vem por sim/não, uma letra de cada vez.

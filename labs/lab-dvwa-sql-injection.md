# Relatório de Estudo — Primeira sessão no DVWA: SQL Injection

**Autor:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA
**Data da prática:** 15/12/2026
**Ambiente:** DVWA instalado por Pedro no próprio Kali Linux, acessível só em `http://localhost:4280`. Aplicação intencionalmente vulnerável, usada apenas como laboratório isolado. Nenhum site de terceiro foi testado.

## Objetivo

Entender, na prática, o que é SQL Injection: como uma entrada digitada pelo usuário pode deixar de ser só um dado e passar a mudar a pergunta que o site faz ao banco de dados. A sessão comparou três níveis de segurança do DVWA — Low, Medium e High — com a mesma ideia de teste, para ver a diferença entre falha aberta, defesa por limitação de entrada e correção na raiz.

Método de registro usado durante a prática: bloco de notas com três colunas — o que digitei, o que voltou, o que isso prova — e prints de cada etapa.

## Bloco 1 — Comportamento normal (Low)

Na tela **Vulnerability: SQL Injection**, campo **User ID**, entrada:

```text
1
```

Resultado: voltou um único usuário.

```text
ID: 1
First name: admin
Surname: admin
```

Isso é o comportamento esperado: pede-se um número, o site consulta o banco e devolve aquele usuário. É a linha de base: sem ela, não dá para dizer que o resultado seguinte é anormal.

## Bloco 2 — A falha no nível Low

Mesma tela, mesma caixa, entrada clássica:

```text
1' OR '1'='1
```

Resultado: voltaram **os 5 usuários de teste do laboratório** — admin, Gordon Brown, Hack Me, Pablo Picasso e Bob Smith.

### Por que funcionou

A página monta a consulta colando o que foi digitado direto dentro do comando SQL. A primeira aspa fecha o texto que a página esperava receber; o restante, `OR '1'='1'`, deixa de ser texto e vira parte do comando: uma condição sempre verdadeira. O banco, obedecendo à nova pergunta, devolve a tabela inteira em vez de um usuário só.

A lição central: **o invasor não pediu os dados; ele mudou a pergunta que o site faz ao banco.** Isso é SQL Injection. A falha não mora no banco, mora no jeito como a aplicação monta a consulta com entrada sem parametrização.

## Bloco 3 — Virada Purple: Medium e High

### Medium — defesa por limitação

Ao subir o nível para Medium, a caixa de texto livre vira uma **lista fechada** com os números de 1 a 5. Com a opção 1 selecionada, voltou só o admin. Não há onde digitar aspa nem texto: a entrada foi limitada antes de chegar à consulta.

Funciona neste caso, mas é remendo, não correção: por trás, a consulta continua sendo montada do mesmo jeito. Se outra tela do mesmo sistema aceitar texto livre, a falha reaparece.

### High — entrada tratada como dado

No nível High, a entrada vai por uma janela separada, **Session Input**. Primeiro com `1`, voltou só o admin. Depois, com a mesma entrada do Bloco 2:

```text
1' OR '1'='1
```

Resultado: voltou **um único usuário**, o admin. A entrada foi tratada como dado, não como comando. É o efeito da consulta parametrizada (prepared statement): o comando SQL é fixo e o que o usuário digita entra num espaço reservado, sem nunca virar parte do comando.

## Comparação dos três níveis

| Nível | O que foi testado | O que voltou | Leitura |
|---|---|---|---|
| Low | `1` | Só o admin | Comportamento normal, linha de base |
| Low | `1' OR '1'='1` | Os 5 usuários | Falha total: entrada vira comando |
| Medium | Lista fechada, opção 1 | Só o admin | Falha contida por limitação de entrada, não corrigida |
| High | Session Input com `1` | Só o admin | Comportamento normal |
| High | Session Input com `1' OR '1'='1` | Só o admin | Correção na raiz: entrada é dado, não comando |

## O que fica para a defesa

- **Prepared statements / consultas parametrizadas** em toda consulta que recebe entrada do usuário. É a correção de verdade.
- **Conta de banco com privilégio mínimo**: se a aplicação só precisa ler uma tabela, a conta dela não deve poder apagar nem alterar outras.
- **Mensagens de erro genéricas**: erro detalhado do banco na tela é pista gratuita para quem ataca.
- **Limitar entrada ajuda, mas não substitui** a parametrização. Lista fechada e validação são camadas extras, não a correção.

Num site de pequeno negócio — loja, clínica, escritório — é a terceira camada que vale recomendar: quem desenvolve ou mantém o site deve usar consultas parametrizadas, e isso pode ser perguntado e cobrado na entrega.

## Limites honestos desta prática

- Foi um laboratório feito para ser vulnerável, com usuários fictícios. Prova o conceito e o método de comparação, não prova nada sobre nenhum site real.
- O teste foi o clássico de condição sempre verdadeira. Não foram praticados nesta sessão: extração com UNION, SQL Injection cego (Blind) nem leitura de outras tabelas. Ficam como próximos passos possíveis no mesmo lab.
- Testar entrada assim fora de laboratório, em site de outra pessoa e sem autorização por escrito, é invasão, mesmo "só para ver".

## Conclusão

A sessão fechou o ciclo completo numa tarde: comportamento normal, falha demonstrada, defesa fraca reconhecida e correção na raiz comparada com o mesmo teste. É a primeira prática de aplicação web do portfólio, depois do Ciclo 1 no Metasploitable 2, e o modelo Purple aqui é legítimo porque a comparação defensiva foi praticada, não só escrita depois.

> **Correção (15/12/2026, Sessão 2):** o nível High do DVWA não usa consulta parametrizada; ele apenas acrescenta `LIMIT 1` à consulta, e uma entrada com comentário (`-- -`) anula esse limite, como provado na Sessão 2 (UNION). A consulta parametrizada de verdade é o nível Impossible. A conclusão defensiva não muda: prepared statement é a correção na raiz; limite de linhas e lista fechada são remendos.

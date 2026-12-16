# Modelo para Empresa (Purple Team) — Falha de SQL Injection em site: o que é, o que expõe e como corrigir

**Documento modelo**, montado a partir de prática em laboratório isolado (DVWA no Kali do próprio autor, 15/12/2026), com nomes e dados fictícios. Não descreve teste em empresa real. Serve para mostrar como um achado desse tipo seria apresentado a um cliente, com a visão do ataque e a da defesa lado a lado.

**Autor do modelo:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA. Segurança para pequenos negócios: e-mail, backup e dados seguros.

## Resumo em linguagem simples

Alguns sites montam a consulta ao banco de dados colando direto o que a pessoa digita numa caixa de busca ou formulário. Quando isso acontece, quem digita pode deixar de ser "só um visitante" e passar a dar ordens ao banco. No laboratório, uma entrada digitada numa caixa que deveria devolver **um** cadastro devolveu **todos os cadastros** de uma vez. Num site real de loja, clínica ou escritório, "todos os cadastros" pode significar nome, telefone, e-mail e histórico de clientes — dado pessoal protegido pela LGPD.

## O que foi demonstrado no laboratório

| Etapa | O que foi feito | Resultado |
|---|---|---|
| Uso normal | Pedir o cadastro número 1 | Voltou só o cadastro 1 |
| Teste da falha | Digitar uma entrada que muda a pergunta feita ao banco | Voltaram todos os 5 cadastros de teste |
| Defesa fraca | Trocar a caixa livre por lista fechada de opções | Falha contida naquela tela, causa continua |
| Correção certa | Mesmo teste, com a entrada tratada só como dado | Voltou só o cadastro pedido |

A diferença entre as duas últimas linhas é o coração deste relatório: **limitar o que a pessoa digita esconde o sintoma; tratar a entrada como dado corrige a causa.**

## Impacto para um pequeno negócio

- **Vazamento de dados de clientes**, com obrigação de comunicar e risco de sanção pela LGPD, além do dano de confiança.
- **Porta para outros ataques**: a mesma falha, em sistemas mal configurados, pode permitir alterar ou apagar registros.
- **Custo de correção baixo quando feito cedo**: é ajuste de programação, não troca de sistema. Caro é corrigir depois do vazamento.

## Plano de ação recomendado

1. **Quem desenvolve ou mantém o site** deve usar consultas parametrizadas (prepared statements) em tudo que recebe entrada do visitante: busca, login, formulário, área do cliente. Pedir isso por escrito na entrega ou manutenção.
2. **Conta do banco com privilégio mínimo**: o site só acessa o que precisa. Se algo vazar, o estrago fica contido.
3. **Erros genéricos na tela**: nada de mensagem técnica do banco aparecendo para o visitante.
4. **Atualizações em dia** do site, dos plugins e do servidor, com backup testado antes.
5. **Teste autorizado**: qualquer verificação desse tipo em site real só com autorização por escrito e escopo fechado, combinando antes o que será testado e quando.

## O que este modelo não é

Não é laudo de invasão, não afirma que nenhum site específico tenha a falha e não substitui análise do sistema real. É a tradução, para linguagem de cliente, de uma falha clássica praticada em laboratório — o mesmo formato que seria usado se ela fosse encontrada num diagnóstico autorizado.

> **Correção (15/12/2026, Sessão 2):** o nível High do DVWA não usa consulta parametrizada; ele apenas acrescenta `LIMIT 1` à consulta, e uma entrada com comentário (`-- -`) anula esse limite, como provado na Sessão 2 (UNION). A consulta parametrizada de verdade é o nível Impossible. A conclusão defensiva não muda: prepared statement é a correção na raiz; limite de linhas e lista fechada são remendos.

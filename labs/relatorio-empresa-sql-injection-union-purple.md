# Modelo de Relatório para Empresa — Vazamento de usuários por SQL Injection (visão Purple)

**Autor:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA
**Data:** 15/12/2026
**Natureza deste documento:** modelo construído a partir de prática em laboratório local e isolado (DVWA em localhost), com dados de teste. Nomes e valores são de exemplo. Nenhum sistema real foi testado. Teste em sistema de cliente só com autorização por escrito e escopo fechado.

## Resumo executivo

Uma página que consulta usuários no banco de dados aceitou comandos digitados no campo de busca e devolveu a lista completa de usuários com as senhas em formato codificado (hash). Na prática, quem encontra uma falha assim num site real leva a base de acessos da empresa: nomes de usuário, senhas fracas identificáveis e risco de invasão de contas, inclusive de administrador.

## O que foi encontrado (visão do ataque)

1. O campo de consulta monta o comando ao banco colando o texto digitado, sem separar dado de comando.
2. Com uma entrada preparada, foi possível descobrir a estrutura da consulta pelo erro retornado, que ainda vazou caminhos internos do servidor.
3. Juntando uma segunda consulta à primeira (técnica UNION), a página devolveu usuário e hash de senha de todos os cadastros, informação que ela nunca deveria mostrar.
4. Dois usuários compartilhavam a mesma senha fraca, identificável pelo hash idêntico.

## O que a defesa viu (visão Purple)

- Limitar o campo a uma lista fechada de opções impediu o ataque naquele ponto, mas não corrigiu a causa: qualquer outro campo que monte consulta do mesmo jeito continua exposto.
- Limitar o resultado a um registro por vez também não segurou: a entrada preparada anulou o limite e a lista inteira voltou.
- A única correção que fecha a falha é a consulta parametrizada (prepared statement), em que o texto do usuário é tratado sempre como dado, nunca como comando.

## Impacto para o negócio

- **Contas invadidas:** senha fraca ou reutilizada cai rápido; com acesso de administrador, o atacante controla o sistema.
- **LGPD:** vazamento de dados pessoais de clientes e funcionários gera obrigação de comunicação e risco de multa e de reputação.
- **Golpe em cadeia:** usuário e senha vazados são testados em e-mail, banco e redes sociais da vítima.

## Plano de ação recomendado

1. **Corrigir a causa:** consultas parametrizadas em todo o sistema, sem montar comando com texto do usuário.
2. **Privilégio mínimo:** a conta que o site usa no banco só lê o que precisa; nada de acesso total.
3. **Senha bem guardada:** hash moderno com salt (bcrypt/argon2), nunca MD5; política de senha forte e única, com MFA para administradores.
4. **Erro sem vazamento:** mensagem genérica para o visitante; detalhe técnico só no log interno.
5. **Revisão e teste:** varredura de vulnerabilidades e reteste após a correção, com autorização e escopo por escrito.

## Como isso entra no diagnóstico gratuito

No diagnóstico, verifico sinais desse risco sem invadir nada: páginas de login e busca expostas, mensagens de erro que vazam detalhe, política de senhas e MFA, e se há rotina de atualização. O relatório curto aponta os 3 maiores riscos e o que corrigir primeiro. Teste de invasão de verdade, só com autorização por escrito e escopo fechado.

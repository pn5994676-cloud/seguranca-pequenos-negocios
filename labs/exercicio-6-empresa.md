# Modelo de Relatório para Empresa — Porta aberta com acesso total sem senha

**Autor:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA
**Data:** 15/12/2026
**Natureza deste documento:** modelo construído a partir de prática em laboratório isolado (Metasploitable 2 em rede interna), com dados de exemplo. Nenhum sistema real foi testado. Teste em sistema de cliente só com autorização por escrito e escopo fechado.

## Resumo executivo

Foi encontrada uma porta de rede aberta que entrega controle total do servidor a quem conectar, sem pedir usuário nem senha. Não foi preciso quebrar senha nem explorar falha: bastou conectar. Num servidor real de empresa, uma porta assim significa que qualquer pessoa na rede — ou na internet, se estiver exposta — pode ler, alterar e apagar arquivos, instalar programas e usar a máquina como ponte para outros ataques.

## O que foi encontrado

- Uma porta (1524) aberta e sem dono conhecido no inventário de serviços.
- Ao conectar, o servidor entrega imediatamente acesso de administrador (root).
- A varredura de reconhecimento identifica a porta pelo nome técnico de "shell aberto" (bindshell), ou seja, ela é visível para qualquer atacante que varra a rede.
- Depois de desconectar, a porta continua aberta esperando a próxima conexão.

## Por que isso acontece

Porta assim costuma ser sinal de uma de duas coisas: porta dos fundos plantada por um invasor para voltar depois, ou programa instalado sem controle pela equipe. Nos dois casos, indica falta de inventário: ninguém sabia que ela estava aberta.

## Impacto para o negócio

- **Controle total:** arquivos, banco de dados e sistemas do servidor expostos a leitura, alteração e exclusão.
- **LGPD:** acesso não autorizado a dados de clientes e funcionários, com obrigação de comunicação em caso de vazamento.
- **Parada e resgate:** máquina sob controle de terceiro pode ser criptografada para extorsão ou usada para atacar outros.

## Plano de ação recomendado

1. **Fechar a porta e investigar a origem:** identificar o programa responsável, remover e verificar se houve acesso anterior nos registros.
2. **Inventário de portas e serviços:** listar tudo que está aberto, com dono e justificativa; fechar o que não tiver dono.
3. **Firewall:** só expor o necessário; serviço interno não fica acessível de fora nem de toda a rede.
4. **Monitoramento:** varredura periódica e alerta quando uma porta nova aparecer.
5. **Senhas e MFA** continuam importantes, mas aqui não resolvem sozinhas: não havia senha para quebrar.

## Como isso entra no diagnóstico gratuito

No diagnóstico, com autorização, verifico quais portas e serviços estão expostos na rede da empresa e se cada um tem dono e necessidade. O relatório curto aponta os 3 maiores riscos e o que fechar primeiro. Teste de acesso de verdade, só com autorização por escrito e escopo fechado.

# Relatório Modelo para Empresa — Senha Fraca e Força Bruta em Tela de Login

**Modelo ilustrativo**, baseado em prática realizada em laboratório autorizado (LabEx, 14/12/2026), com nomes e endereços de exemplo. Serve como referência de como esse tipo de achado é apresentado a um cliente real. Testes em sistemas reais só são feitos com autorização por escrito e escopo fechado.

**Preparado por:** Pedro Nunes — Segurança Digital, Bacabal-MA (presencial e remoto)
**Data do modelo:** 14/12/2026

## Resumo executivo

Em ambiente de laboratório que simula a tela de login de um sistema comum, foi demonstrado que uma conta administrativa protegida por senha fraca pode ser descoberta automaticamente em segundos, testando uma lista pública de senhas mais usadas. O sistema simulado não limitava o número de tentativas nem pedia uma segunda confirmação de identidade.

Traduzindo para a realidade de uma empresa: se o painel do sistema de vendas, do e-mail ou do banco aceita senha comum e tentativas ilimitadas, um golpista não precisa "invadir" nada — ele só precisa deixar um programa tentando senhas até acertar.

## O que foi encontrado (no laboratório)

- Conta administrativa com senha presente em lista pública de senhas mais comuns do mundo.
- Tela de login aceitando centenas de tentativas seguidas, sem bloqueio, sem espera e sem aviso.
- Nenhuma segunda etapa de confirmação (código no celular, por exemplo).

## Impacto para o negócio

- **Acesso indevido a dados de clientes** (nome, telefone, CPF, histórico de compras), com risco de multa e obrigação de aviso pela LGPD.
- **Golpe financeiro:** com acesso ao e-mail ou ao sistema, o criminoso pode se passar pela empresa, alterar dados de pagamento e desviar Pix de clientes e fornecedores.
- **Paralisação:** conta administrativa tomada pode travar a operação até a recuperação do acesso.
- **Reputação:** cliente que descobre vazamento perde a confiança e não volta.

## Plano de ação recomendado

1. **Trocar senhas fracas e repetidas** de todas as contas importantes, usando senhas longas e diferentes para cada serviço, guardadas em um gerenciador de senhas. Nunca anotar senha de cliente em papel ou planilha.
2. **Ativar a verificação em duas etapas (MFA)** no e-mail, no banco, nas redes sociais e no sistema da empresa. Mesmo que a senha vaze, o acesso continua bloqueado.
3. **Limitar tentativas de login** nos sistemas que permitem essa configuração, com bloqueio temporário após algumas falhas.
4. **Revisar quem tem acesso administrativo:** cada pessoa com sua própria conta, e acesso de ex-funcionário removido no desligamento.
5. **Treinar a equipe** para reconhecer golpe de senha (página falsa de login, pedido de código por WhatsApp), porque a senha mais forte cai se for entregue ao golpista.

## Como isso entra no diagnóstico gratuito

No diagnóstico, esses itens são verificados sem testar senha de ninguém: pergunta-se como as senhas são criadas e guardadas, se a verificação em duas etapas está ativa e quem tem acesso a quê. O relatório curto aponta os três maiores riscos e o que corrigir primeiro, com valor da correção sob consulta por cliente.

## Observação

Este documento é um modelo gerado a partir de prática em laboratório isolado e autorizado. Nenhum sistema de empresa real foi testado para produzi-lo.

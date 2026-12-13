# Relatório de Segurança — Falha Crítica no Compartilhamento de Arquivos

**Modelo baseado em prática em laboratório isolado (Metasploitable 2), 12/12/2026. Nomes e endereços de exemplo.**

**Para:** Diretoria / Responsável de TI — [Nome da Empresa]
**De:** Pedro — Segurança Digital, Bacabal-MA
**Assunto:** Segunda falha crítica permite controle total do servidor

## Resumo executivo

Além da falha já relatada no serviço de transferência de arquivos, foi confirmada uma **segunda falha crítica**, agora no **compartilhamento de arquivos da rede (Samba)**. A versão em uso tem uma falha conhecida desde 2007 que permite a qualquer pessoa da rede **assumir o controle total do servidor, sem senha**.

Isso reforça um ponto importante: **corrigir uma falha só não basta.** Enquanto houver serviço antigo exposto, o servidor continua vulnerável por outra porta. **Nível de risco: CRÍTICO.**

## O que foi encontrado

| Item | Detalhe |
|---|---|
| Serviço afetado | Compartilhamento de arquivos (SMB/Samba), portas 139 e 445 |
| Versão | Samba 3.0.20, de 2006 |
| Problema | Falha conhecida (CVE-2007-2447): comando executado sem autenticação |
| Senha necessária | Nenhuma |
| Resultado do teste | Controle total do servidor (administrador/root) |
| Agravante | Assinatura de segurança do compartilhamento desligada |

## Como o teste foi feito

Teste controlado e autorizado, em ambiente isolado, a partir do mapeamento de serviços já entregue. Nenhum dado real foi acessado, copiado ou alterado.

## Impacto para a empresa

Com o controle do servidor, um criminoso pode roubar ou sequestrar arquivos, acessar dados de clientes, instalar programas espiões e usar a estrutura da empresa para aplicar golpes, com risco de responsabilização pela LGPD.

## Plano de ação recomendado

**Imediato:** restringir o compartilhamento apenas a quem precisa, ou desligá-lo até a atualização.
**Curto prazo:** atualizar o servidor e o Samba para versão suportada; ativar a assinatura de segurança; revisar permissões das pastas compartilhadas.
**Contínuo:** inventário de serviços, rotina de atualização, backup testado fora do servidor, treinamento da equipe e reavaliação completa após as correções, cobrindo todas as entradas encontradas.

**Pedro — Segurança Digital** · Bacabal-MA, presencial e remoto

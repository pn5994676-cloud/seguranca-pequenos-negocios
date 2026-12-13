# Relatório de Avaliação de Segurança — Mapeamento de Serviços Expostos

**Modelo baseado em prática em laboratório isolado (Metasploitable 2), 12/12/2026. Nomes e endereços de exemplo.**

**Para:** Diretoria / Responsável de TI — [Nome da Empresa]
**De:** Pedro — Segurança Digital, Bacabal-MA
**Assunto:** Serviços expostos na rede que precisam de correção

## Resumo executivo

Foi realizado um mapeamento dos serviços ativos no servidor da empresa. O resultado mostra **muitos serviços abertos, vários antigos e sem proteção**, incluindo transferência de arquivos sem criptografia, acesso remoto inseguro e bancos de dados expostos na rede.

Cada serviço aberto é uma porta de entrada potencial. Quanto mais portas e quanto mais antigas, maior a chance de invasão. **Nível de risco geral: ALTO.**

## O que foi encontrado

- Transferência de arquivos (FTP) antiga, sem criptografia e com entrada sem senha.
- Acesso remoto sem criptografia (Telnet e serviços equivalentes).
- Compartilhamento de arquivos com assinatura de segurança desligada.
- Bancos de dados acessíveis pela rede.
- Certificado de segurança vencido e criptografia ultrapassada.
- Serviços desnecessários abertos, sem uso conhecido pela equipe.

## Como o teste foi feito

Mapeamento autorizado dos serviços e versões, sem acessar dados da empresa e sem causar interrupção. O objetivo foi inventariar a exposição antes de qualquer teste mais profundo.

## Impacto para a empresa

Serviço antigo e exposto é o caminho mais comum de invasão em pequena empresa: roubo de dados, sequestro de arquivos (ransomware) e uso do servidor para golpes em nome da empresa, com risco adicional de responsabilização pela LGPD.

## Plano de ação recomendado

1. Fechar todos os serviços sem uso confirmado.
2. Atualizar servidor e programas para versões suportadas.
3. Substituir acessos sem criptografia por alternativas seguras.
4. Restringir bancos de dados à rede interna, com senha forte.
5. Renovar certificado e desativar criptografia antiga.
6. Manter inventário de serviços e rotina de atualização.
7. Reavaliação após as correções.

**Pedro — Segurança Digital** · Bacabal-MA, presencial e remoto

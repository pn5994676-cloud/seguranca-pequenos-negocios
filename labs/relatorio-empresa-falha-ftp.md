# Relatório de Segurança — Falha Crítica Encontrada em Servidor FTP

**Modelo de relatório para entrega a cliente, baseado em teste realizado em laboratório isolado (Metasploitable 2) em 12/12/2026. Nomes e endereços são de exemplo.**

---

**Para:** Diretoria / Responsável de TI — [Nome da Empresa]
**De:** Pedro — Segurança Digital, Bacabal-MA (presencial e remoto)
**Data:** 12 de dezembro de 2026
**Assunto:** Vulnerabilidade crítica permite controle total do servidor a partir da rede

## Resumo executivo

Durante a avaliação de segurança autorizada, foi identificada uma **falha crítica** no servidor de arquivos (FTP) da empresa. A versão do programa em uso contém uma **porta dos fundos (backdoor)** conhecida publicamente desde 2011.

Na prática, isso significa que **qualquer pessoa com acesso à rede consegue assumir o controle total do servidor, sem precisar de senha**, em poucos segundos. Com esse controle, é possível ler, alterar e apagar todos os arquivos, acessar bancos de dados e usar o servidor como ponto de partida para atacar outros computadores da empresa.

**Nível de risco: CRÍTICO.** Recomenda-se a correção imediata, conforme o plano de ação no fim deste relatório.

## O que foi encontrado

| Item | Detalhe |
|---|---|
| Serviço afetado | FTP (transferência de arquivos), porta 21 |
| Programa e versão | vsftpd 2.3.4 |
| Problema | Versão adulterada com backdoor (falha conhecida, catalogada publicamente) |
| Senha necessária para o ataque | Nenhuma |
| Resultado do teste | Controle total do servidor (acesso de administrador/root) |

Além da falha principal, a avaliação encontrou outros pontos que aumentam o risco e devem ser corrigidos no mesmo pacote:

- **FTP sem criptografia:** usuário, senha e arquivos trafegam legíveis na rede.
- **Login anônimo aceito** no FTP: qualquer pessoa entra sem identificação.
- **Serviços antigos e desnecessários abertos** (Telnet, compartilhamentos e bancos de dados expostos na rede).
- **Certificado de segurança vencido** e protocolos de criptografia ultrapassados.
- **Assinatura de segurança do compartilhamento de arquivos (SMB) desligada**, o que facilita ataques de interceptação.

## Como o teste foi feito

1. **Mapeamento da rede:** identificação dos serviços ativos no servidor e suas versões.
2. **Verificação da falha:** confirmação de que a versão do FTP corresponde à versão vulnerável conhecida.
3. **Teste controlado de exploração:** em ambiente autorizado e isolado, foi demonstrado o acesso total ao servidor, sem causar dano nem acessar dados reais da empresa.
4. **Registro de evidências:** comandos, respostas do servidor e nível de acesso obtido foram documentados para este relatório.

Nenhum dado da empresa foi copiado, alterado ou apagado durante o teste.

## Impacto para a empresa

Se explorada por um criminoso, esta falha permite:

- Roubo de arquivos, cadastros de clientes e informações financeiras;
- Instalação de programas espiões ou de sequestro de dados (ransomware);
- Uso do servidor para aplicar golpes em nome da empresa;
- Multas e responsabilização pela Lei Geral de Proteção de Dados (LGPD), em caso de vazamento de dados pessoais.

## Plano de ação recomendado

**Imediato (hoje):**
1. Desligar o serviço FTP ou bloquear seu acesso até a atualização.
2. Trocar as senhas que trafegaram por esse serviço.

**Curto prazo (esta semana):**
3. Atualizar o servidor e todos os programas para versões atuais e suportadas.
4. Substituir o FTP comum por transferência segura (SFTP), com senha forte e acesso apenas de quem precisa.
5. Fechar serviços desnecessários e restringir bancos de dados à rede interna.

**Contínuo:**
6. Manter inventário de serviços e rotina de atualização.
7. Backup testado e fora do servidor principal.
8. Treinamento da equipe para reconhecer golpes e phishing.
9. Reavaliação de segurança após as correções, para confirmar o fechamento da falha.

## Conclusão

A falha encontrada é grave, mas a correção é simples e de baixo custo: atualizar o serviço e fechar o que não é usado. O maior risco hoje não é a correção, e sim o tempo em que o servidor permanece exposto.

Estou à disposição para executar o plano de ação e apresentar os resultados da reavaliação.

**Pedro — Segurança Digital**
Bacabal-MA · presencial e remoto

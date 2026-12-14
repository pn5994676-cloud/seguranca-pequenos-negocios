# Relatório para Empresa (modelo Purple Team) — Ataque e Defesa Trabalhando Juntos

**Modelo de relatório**, produzido a partir de prática em laboratório isolado (VirtualBox, rede interna, Kali Linux + Metasploitable 2), sem nenhum sistema real envolvido. Nomes e endereços são de exemplo. Em um trabalho real, testes só acontecem com autorização por escrito e escopo fechado.

**Autor:** Pedro Nunes — cibersegurança para pequenos negócios, Bacabal-MA (presencial e remoto)
**Data do modelo:** 14/12/2026

## O que é Purple Team, em uma frase

Purple Team é quando quem ataca (Red Team) e quem defende (Blue Team) trabalham **juntos, no mesmo teste**: o ataque acontece de forma controlada e, ao mesmo tempo, a gente verifica se a defesa enxergou, onde enxergou e o que precisa melhorar para enxergar da próxima vez.

Para uma pequena empresa, isso vale mais do que um teste de invasão comum. Não basta saber que "dá para entrar" — o que protege o negócio é saber **se alguém perceberia a entrada, em quanto tempo, e o que fazer em seguida**.

## Como o exercício foi feito

1. **Ataque controlado** em um computador de laboratório com programas antigos: entrada por uma falha conhecida, listagem dos usuários, cópia de um arquivo como prova, sem apagar nem alterar nada.
2. **Virada de cadeira**: em seguida, sentamos no lugar do defensor e procuramos os rastros do ataque nos registros (logs) do computador.
3. **Comparação**: o que o ataque fez × o que a defesa viu. É dessa comparação que saem as melhorias.

## O que a defesa viu — e o que ela não viu

### Não viu: o registro de logins
O primeiro lugar onde qualquer empresa procuraria uma invasão é o registro de quem entrou no sistema. Ele estava **limpo**. O invasor não entrou pela porta do login; entrou por uma falha de um programa antigo. Quem olha só esse registro conclui, errado, que "está tudo bem".

### Viu: o registro do programa invadido
O programa atacado guardou cada conexão, com data, hora e endereço de origem — e até uma assinatura que revela qual ferramenta o invasor usou. A prova completa estava lá desde o primeiro minuto.

### Viu: o desenho da varredura
Antes de entrar, o invasor "bateu em várias portas" do computador em poucos segundos. Esse padrão ficou registrado e é reconhecível: muitas conexões rápidas, do mesmo endereço, em serviços diferentes.

### Viu: a sessão aberta
A presença do invasor dentro do computador também ficou registrada como uma sessão ativa. Ou seja, havia sinal em três lugares diferentes — faltava alguém olhando para eles.

## O que isso significa para a sua empresa

A boa notícia: **o seu computador provavelmente já registra os sinais de um ataque**. A má notícia: na maioria das pequenas empresas, ninguém olha esses registros, e os alertas não existem. O problema raramente é falta de tecnologia; é falta de alguém cruzando as informações certas.

É exatamente isso que o trabalho Purple Team resolve: a gente simula o ataque de forma segura, mede o que a defesa enxerga e ajusta até ela enxergar rápido.

## Plano de melhoria da defesa (ordem de prioridade)

1. **Fechar a porta de entrada**: atualizar ou desligar programas antigos ligados na rede. Sem porta, não há invasão para detectar.
2. **Olhar os registros certos**: acompanhar os logs dos serviços importantes (e-mail, sistema da empresa, acesso remoto), não só o registro de logins.
3. **Criar alertas simples e úteis**:
   - muitas conexões rápidas do mesmo endereço (varredura);
   - login fora do horário de funcionamento;
   - conta antiga ou de ex-funcionário voltando a ser usada;
   - programa importante acessado de um endereço desconhecido.
4. **Revisar as contas**: desligar usuários de quem saiu e de programas que não se usam mais.
5. **Senhas fortes e únicas, com verificação em duas etapas** nos acessos importantes.
6. **Backup 3-2-1 com teste de restauração**, para a empresa voltar a funcionar mesmo se algo passar.
7. **Treinar a equipe** para reconhecer golpes e avisar rápido — funcionário atento é um sensor que nenhum programa substitui.
8. **Repetir o exercício** depois dos ajustes: o mesmo ataque controlado, para confirmar que agora a defesa enxerga. É assim que se prova melhoria, não no achismo.

## Como isso entra no meu trabalho com a sua empresa

- **Diagnóstico gratuito**: verifico programas desatualizados, contas esquecidas, senhas fracas ou repetidas (sem nunca anotar as senhas), backup e os registros que ninguém olha. Você recebe um relatório curto com os 3 maiores riscos.
- **Arrumação básica**: fecho as portas encontradas, organizo acessos, senhas, verificação em duas etapas e backup.
- **Treinamento anti-golpe**: sua equipe aprende a reconhecer e a avisar.
- **Revisão Purple**: depois da arrumação, um novo teste controlado confirma se a defesa passou a enxergar o que antes passava despercebido.

---

*Modelo produzido a partir de laboratório isolado de estudos. Nenhum sistema real foi acessado. Testes de segurança em empresa real só com autorização por escrito e escopo definido.*

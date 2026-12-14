# Relatório para Empresa (modelo Purple Team) — O Ciclo Completo: do Ataque à Defesa que Enxerga

**Modelo de relatório consolidado**, produzido a partir de prática em laboratório isolado (VirtualBox, rede interna, Kali Linux + Metasploitable 2), sem nenhum sistema real envolvido. Nomes e endereços são de exemplo. Em um trabalho real, testes só acontecem com autorização por escrito e escopo fechado.

**Autor:** Pedro Nunes — cibersegurança para pequenos negócios, Bacabal-MA (presencial e remoto)
**Data do modelo:** 14/12/2026

## Resumo executivo

Este documento amarra um ciclo completo de teste de segurança feito em laboratório, do começo ao fim:

1. **Mapeamento**: o computador de teste tinha 23 "portas" abertas, com programas antigos e sem proteção.
2. **Duas entradas diferentes**: foi possível entrar por duas falhas distintas, sem precisar de senha, e assumir o controle total do computador.
3. **Depois de entrar**: listar todos os usuários, enxergar tudo o que estava ligado e copiar um arquivo para fora, em silêncio.
4. **A virada Purple**: sentamos na cadeira do defensor e procuramos os rastros. O registro mais comum estava limpo; os outros registros tinham a prova completa.

A conclusão para o dono do negócio é direta: **programa antigo ligado na rede é porta aberta, e registro que ninguém olha é alarme desligado.** Os dois problemas têm correção simples e barata perto do prejuízo de um vazamento.

## O que foi encontrado, em linguagem simples

### 1. O computador anunciava suas fraquezas
Antes de qualquer ataque, uma simples "olhada" na rede já mostrava quais programas estavam ligados e quais versões eram. Programas antigos e conhecidos por terem falhas são como uma fechadura cujo defeito está publicado na internet: o invasor não precisa adivinhar, ele consulta.

### 2. Havia mais de uma porta de entrada
Fechar uma falha só não resolveria: existia uma segunda via, em outro programa. É por isso que segurança não é "instalar um antivírus e pronto" — é revisar o conjunto: o que está ligado, o que está atualizado e o que pode ser desligado.

### 3. Depois de entrar, o estrago é silencioso
Com o controle do computador, foi possível ver as contas de todos os usuários — incluindo contas antigas esquecidas — e copiar um arquivo para fora sem nenhum aviso na tela. Numa empresa real, esse arquivo poderia ser a planilha de clientes, os documentos do contador ou as senhas salvas no navegador. Pela LGPD, vazamento de dados pessoais gera obrigação de comunicar e pode gerar multa.

### 4. A defesa tinha os sinais, mas não estava olhando
O registro de logins, o primeiro lugar onde se procuraria uma invasão, estava limpo, porque o invasor não entrou pela porta do login. Já o registro do programa invadido guardou cada conexão com data, hora e endereço de origem, e o registro geral mostrou o desenho da varredura. **A prova existia desde o primeiro minuto. Faltava alguém cruzando as informações.**

## O que é o trabalho Purple Team

É o teste em que ataque e defesa trabalham juntos, de forma controlada: a gente simula a entrada, mede o que a defesa enxergou e ajusta até ela enxergar rápido. Para uma pequena empresa, isso responde à pergunta que realmente importa: não "dá para entrar?", mas **"se entrarem, a gente percebe a tempo de reagir?"**

## Plano de ação recomendado (ordem de prioridade)

1. **Desligar o que não se usa e atualizar o que fica.** Programa antigo sem atualização não pode ficar ligado na rede. Esta é a correção que fecha as duas portas de uma vez.
2. **Revisar as contas de acesso.** Desligar usuários de ex-funcionários e de programas abandonados; cada pessoa com seu próprio acesso.
3. **Senhas fortes e únicas, com verificação em duas etapas** no e-mail, no banco e nos sistemas da empresa.
4. **Olhar os registros certos, com alertas simples**: muitas conexões rápidas do mesmo endereço, login fora do horário, conta antiga voltando a ser usada.
5. **Backup 3-2-1 com teste de restauração**, para a empresa voltar a funcionar mesmo se algo passar.
6. **Treinar a equipe** para reconhecer golpes e avisar rápido. Funcionário atento é um sensor que nenhum programa substitui.
7. **Repetir o teste depois dos ajustes** (revisão Purple): o mesmo ataque controlado, para confirmar que agora a defesa enxerga. Melhoria se prova, não se promete.

## Como isso entra no meu trabalho com a sua empresa

- **Diagnóstico gratuito**: verifico programas desatualizados ligados na rede, contas esquecidas, senhas fracas ou repetidas (sem nunca anotar as senhas), backup e os registros que ninguém olha. Você recebe um relatório curto, com os 3 maiores riscos e o que corrigir primeiro.
- **Arrumação básica**: fecho as portas encontradas, organizo acessos, senhas, verificação em duas etapas e backup.
- **Treinamento anti-golpe**: sua equipe aprende a reconhecer e a avisar.
- **Revisão Purple**: depois da arrumação, um novo teste controlado confirma se a defesa passou a enxergar o que antes passava despercebido.

## Limite honesto deste modelo

O computador do laboratório foi feito para ser vulnerável; o da sua empresa provavelmente está melhor que ele — e mesmo assim pode ter uma ou duas dessas portas abertas sem você saber. É exatamente isso que o diagnóstico gratuito verifica, com a sua autorização e sem tocar em nada sem permissão.

---

*Modelo produzido a partir de laboratório isolado de estudos. Nenhum sistema real foi acessado. Testes de segurança em empresa real só com autorização por escrito e escopo definido.*

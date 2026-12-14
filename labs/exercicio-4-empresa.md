# Relatório para Empresa (modelo) — Depois da Invasão: o que o Invasor Faz e o que Fica Registrado

**Modelo de relatório**, produzido a partir de prática em laboratório isolado (VirtualBox, rede interna, Kali Linux + Metasploitable 2), sem nenhum sistema real envolvido. Nomes e endereços são de exemplo. Em um trabalho real, testes só acontecem com autorização por escrito e escopo fechado.

**Autor:** Pedro Nunes — cibersegurança para pequenos negócios, Bacabal-MA (presencial e remoto)
**Data do modelo:** 14/12/2026

## Resumo executivo

Nos relatórios anteriores, mostramos como um invasor entra em um computador desatualizado. Este modelo responde às duas perguntas seguintes, que são as que importam para o dono do negócio:

1. **Depois que ele entra, o que ele consegue fazer?**
2. **A empresa perceberia?**

No laboratório, depois de entrar, foi possível listar todos os usuários do computador, enxergar todos os serviços ligados nele e copiar um arquivo do sistema para fora — sem apagar nem alterar nada, do jeito que um invasor discreto faria. E a resposta à segunda pergunta é desconfortável: **o registro mais comum que as empresas olham não mostrou a invasão**. Ela só apareceu nos registros dos serviços, que quase ninguém confere.

## O que foi encontrado (em linguagem simples)

### 1. Depois de entrar, o invasor faz um mapa completo
Ele lista quem tem conta no computador, quais programas estão ligados e onde estão os arquivos. No laboratório apareceram contas antigas que ninguém lembrava que existiam — o tipo de conta esquecida que, numa empresa, costuma ser de um ex-funcionário ou de um programa antigo, e que vira a próxima porta.

### 2. Copiar dados não faz barulho
Um arquivo do sistema foi copiado para fora em segundos, sem aviso na tela, sem lentidão, sem nada que um funcionário perceberia no dia a dia. Vazamento de dados, na prática, é silencioso.

### 3. O registro "óbvio" não viu a invasão
O computador guarda registros (logs) do que acontece nele. O registro de logins — o primeiro lugar onde qualquer pessoa procuraria — não tinha nenhum sinal da entrada do invasor, porque ele não entrou pela porta do login, entrou por uma falha de um programa antigo.

### 4. Mas os outros registros viram tudo
O registro do programa invadido guardou cada conexão, com data, hora e o endereço de onde ela veio — e até uma assinatura que revela qual ferramenta o invasor usou. O registro geral do sistema mostrou o desenho da varredura: muitas conexões rápidas do mesmo endereço, em vários serviços, em poucos segundos. Ou seja: **a prova estava lá, só ninguém estava olhando para o lugar certo.**

## Impacto para o negócio

- **Dados de clientes** (cadastros, documentos, planilhas) podem ser copiados sem nenhum sinal visível. Pela LGPD, vazamento de dados pessoais gera obrigação de comunicar e pode gerar multa e dano à reputação.
- **Contas esquecidas** de ex-funcionários ou programas antigos são um risco permanente e invisível.
- **Sem olhar os registros certos**, a empresa só descobre a invasão meses depois — geralmente quando o dado já vazou ou o golpe já foi aplicado usando as informações roubadas.

## Plano de ação recomendado

1. **Atualizar ou desligar programas antigos.** A entrada foi por um programa desatualizado. O que não tem mais atualização não pode ficar ligado na rede.
2. **Revisar as contas de acesso.** Listar quem tem usuário em cada computador e sistema, desligar contas de quem saiu e de programas que não se usam mais.
3. **Senhas fortes e únicas, com verificação em duas etapas** nos acessos importantes (e-mail, banco, sistemas da empresa).
4. **Backup com cópia fora do computador** (regra 3-2-1) e teste de restauração — se algo acontecer, a empresa volta a funcionar.
5. **Olhar os registros certos.** Configurar alertas simples: muitas conexões rápidas do mesmo endereço, login fora do horário, conta antiga voltando a ser usada. Não precisa de equipe grande; precisa de alguém olhando para o lugar certo.
6. **Treinar a equipe** para reconhecer golpes e avisar rápido quando algo parecer estranho — o fator humano continua sendo a porta mais usada.

## Como isso entra no diagnóstico gratuito

No diagnóstico gratuito, eu verifico exatamente esses pontos: programas desatualizados ligados na rede, contas esquecidas, senhas fracas ou repetidas (sem nunca anotar as senhas), backup que realmente funciona e os registros que ninguém olha. O resultado é um relatório curto, com os 3 maiores riscos e o que corrigir primeiro — como este modelo, mas com os dados reais da sua empresa, coletados com a sua autorização.

---

*Modelo produzido a partir de laboratório isolado de estudos. Nenhum sistema real foi acessado. Testes de segurança em empresa real só com autorização por escrito e escopo definido.*

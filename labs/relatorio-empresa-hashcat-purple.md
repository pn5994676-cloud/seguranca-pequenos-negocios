# Modelo de Relatório para Empresa — Senhas vazadas quebradas em segundos (visão Purple)

**Autor:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA
**Data:** 16/12/2026
**Natureza deste documento:** modelo construído a partir de prática em laboratório local e isolado (DVWA em localhost), com usuários e senhas de teste. Nomes de empresa, pessoas e valores citados são fictícios, apenas de exemplo. Nenhum sistema real foi testado. Teste em sistema de cliente só com autorização por escrito e escopo fechado.

## Resumo executivo

Numa prática de laboratório que simula um site mal feito, a lista de usuários e senhas codificadas (hash) vazou por uma falha na página de consulta e, em seguida, **todas as senhas foram descobertas em menos de 1 segundo** com uma ferramenta gratuita e uma lista pública de senhas vazadas. A senha do administrador era simplesmente "password".

Traduzindo para uma empresa real: se o sistema guarda senha do jeito errado e a base vaza, o atacante não precisa ser especialista nem ter equipamento caro. Ele baixa a lista de senhas mais usadas do mundo, roda um programa gratuito num computador comum e entra nas contas — inclusive na do administrador.

## O que foi encontrado (visão do ataque)

1. A página de consulta aceitou comandos digitados no campo de busca e devolveu a lista completa de usuários com as senhas codificadas (hash), informação que ela nunca deveria mostrar.
2. As senhas estavam guardadas com um método antigo (MD5) e sem uma proteção chamada "salt". Resultado: dois usuários com a mesma senha tinham o código idêntico, denunciando a reutilização sem precisar quebrar nada.
3. Com a lista pública de senhas vazadas (rockyou, mais de 14 milhões de senhas), um programa gratuito testou as opções automaticamente: 72 mil senhas por segundo num processador comum, sem placa de vídeo.
4. **4 de 4 senhas únicas caíram em menos de 1 segundo**, testando menos de 0,03% da lista: "password", "abc123", "charley" e "letmein". A conta de administrador usava "password" — a mesma de outro usuário.

## O que a defesa viu (visão Purple)

- **O problema não é só a senha fraca.** Mesmo uma senha mediana guardada com método antigo e sem salt pode cair, porque o atacante testa milhões de opções por segundo e pode usar tabelas prontas de códigos já calculados.
- **Salt é um valor aleatório** misturado à senha de cada usuário antes de codificar. Com salt, duas pessoas com a mesma senha têm códigos diferentes, e tabela pronta não serve: o atacante teria que atacar conta por conta.
- **Métodos modernos (bcrypt, argon2)** geram esse salt automaticamente e são lentos de propósito: cada tentativa custa caro, então testar milhões de senhas deixa de ser viável. Salt impede a tabela pronta; lentidão impede a força bruta rápida.
- **A causa raiz continua sendo o vazamento.** Senha bem guardada protege se a base vazar, mas o correto é a base nem vazar: a consulta ao banco precisa ser parametrizada, para o texto digitado nunca virar comando.

## Impacto para o negócio

- **Contas invadidas:** com a senha do administrador, o atacante controla o sistema inteiro — cadastros, financeiro, pedidos.
- **Golpe em cadeia:** usuário e senha vazados são testados em e-mail, banco, redes sociais e WhatsApp da vítima e dos funcionários. Senha reutilizada derruba várias contas de uma vez.
- **LGPD:** vazamento de dados pessoais de clientes e funcionários gera obrigação de comunicação aos titulares e à ANPD, risco de multa e dano de reputação que pequeno negócio sente por muito tempo.
- **Parada e prejuízo:** sistema invadido pode ser apagado, sequestrado por resgate ou usado para aplicar golpe nos clientes da empresa.

## Plano de ação recomendado

1. **Guardar senha do jeito certo:** método moderno com salt automático (bcrypt ou argon2), nunca MD5 ou texto puro. Quem desenvolve o sistema confirma isso por escrito.
2. **Senha forte e única:** cada pessoa, uma senha longa e diferente por sistema, guardada num gerenciador de senhas. Nada de "password", data de nascimento ou nome da empresa.
3. **MFA (verificação em duas etapas)** para administradores e, se possível, para toda a equipe: mesmo com a senha descoberta, o atacante não entra sem o segundo fator.
4. **Corrigir a causa do vazamento:** consultas parametrizadas em todo o sistema, sem montar comando ao banco com texto digitado pelo visitante; mensagens de erro genéricas, sem detalhe técnico.
5. **Privilégio mínimo:** a conta que o site usa no banco só acessa o que precisa; conta de administrador do sistema só para quem realmente precisa, com revisão periódica de acessos.
6. **Rotina de atualização e backup testado:** sistema e plugins atualizados, backup com restauração testada, para um incidente não virar fechamento.
7. **Revisão e reteste:** varredura de vulnerabilidades e reteste após as correções, sempre com autorização e escopo por escrito.

## Como isso entra no diagnóstico gratuito

No diagnóstico, verifico sinais desse risco sem invadir nada: páginas de login e busca expostas, política de senhas e MFA da equipe, reutilização de senha entre sistemas, mensagens de erro que vazam detalhe e rotina de atualização. O relatório curto aponta os 3 maiores riscos e o que corrigir primeiro. Teste de invasão de verdade, só com autorização por escrito e escopo fechado.

# Relatório de Estudo — Força Bruta em Formulário de Login com Hydra (LabEx)

**Autor:** Pedro Nunes — estudante de cibersegurança (3º semestre), Bacabal-MA
**Data:** 14/12/2026
**Ambiente:** laboratório autorizado do LabEx, "Quebrando uma Conta de Usuário Específica" (trilha Cybersecurity Labs for Beginners). Site de prática em `http://localhost:8080`, dentro da máquina virtual do próprio laboratório. Nenhum sistema real foi atacado; exploração fora de laboratório só com autorização por escrito e escopo fechado.

## Objetivo

Quebrar a senha da conta `securityadmin` de um site de prática usando o Hydra (THC-Hydra v9.2) com uma wordlist de 500 senhas (`~/project/passwords.txt`), salvando o resultado em `~/project/hydra_results.txt`.

## Conceito

O Hydra automatiza tentativas de login: para cada senha da lista, ele envia o formulário e compara a resposta com a mensagem de erro conhecida. Se a resposta **não** contém o texto de falha (parâmetro `F=`), ele conclui que o login funcionou. É exatamente essa lógica que torna o `F=` o pedaço mais sensível do comando: se o texto de falha nunca aparece na resposta, toda senha parece válida (falso positivo).

## Comando final (o que funcionou)

```bash
hydra -l securityadmin -P passwords.txt -s 8080 localhost http-post-form "/:username=^USER^&password=^PASS^:F=Invalid username or password" -o hydra_results.txt
```

Resultado: `1 of 1 target successfully completed, 1 valid password found` — senha encontrada: `sunshine`.

### Lendo o comando por partes

- `-l securityadmin` — usuário fixo testado (minúsculo = valor direto; `-L` maiúsculo = arquivo de usuários).
- `-P passwords.txt` — arquivo com a lista de senhas (maiúsculo = arquivo; `-p` minúsculo = uma senha só).
- `-s 8080` — porta do site.
- `localhost` — alvo abreviado, só o host, sem `http://` e sem caminho.
- `http-post-form` — módulo para formulário de login via POST.
- `"/:username=^USER^&password=^PASS^:F=Invalid username or password"` — três pedaços separados por `:`: caminho da página (`/`), campos do formulário com os marcadores `^USER^` e `^PASS^`, e o texto de falha.
- `-o hydra_results.txt` — salva o resultado em arquivo.

## Erros cometidos e correções (o aprendizado)

### Erro 1 — `-l usuario.txt -p passwords.txt 8080 ...`
Primeira tentativa: `hydra -l usuario.txt -p passwords.txt 8080 http-post-form "/login:Username=^USER^&Password=^PASS^:F=Invalid username or password"`.
Três trocas de uma vez: o Hydra tentou logar com o usuário literal "usuario.txt", com a senha literal "passwords.txt" (só 1 tentativa) e contra um "site" chamado 8080 na porta 80.
**Correção:** `-l securityadmin` (ou `-L usuario.txt`), `-P passwords.txt`, alvo `localhost` com `-s 8080`.
**Regra:** minúsculo é valor direto, maiúsculo é arquivo.

### Erro 2 — caminho `/login`
Com usuário, lista e alvo corrigidos, 500 senhas testadas e 0 válidas. A página de login estava na raiz (`/`), não em `/login` — confirmado na foto do formulário e na dica do próprio lab ("o caminho do endpoint de login geralmente é /").
**Correção:** caminho `/`.

### Erro 3 — campos `Username`/`Password` com maiúscula (16 falsos positivos)
Com o caminho certo, o Hydra reportou **16 senhas válidas** — as primeiras da lista (123456, password, qwerty...). Falso positivo clássico: o texto de falha nunca aparecia na resposta, então tudo parecia sucesso, e ele parou nas 16 tarefas paralelas.
Investigação com `curl -s http://localhost:8080/ | grep -i "input"` revelou os nomes internos dos campos: `name="username"` e `name="password"`, em minúsculas. "Username"/"Password" na tela eram só os rótulos visíveis.
**Correção:** campos `username`/`password`. E apagar o `hydra_results.txt` velho (`rm hydra_results.txt`) para os falsos positivos não contaminarem a verificação do lab.

### Erro 4 — espaço depois do `F=`
Mesmo com os campos certos, os 16 falsos positivos voltaram: o comando tinha `F= Invalid...` com um espaço depois do igual. O Hydra procurava " Invalid username or password" (com espaço), texto que não existe na página.
**Correção:** `F=Invalid username or password`, sem espaço.

### Verificação antes da tentativa final
Em vez de tentar no escuro, teste manual com `curl`:
```bash
curl -s -d "username=securityadmin&password=errada" http://localhost:8080/ | grep -i "invalid"
```
Resposta: `<p class="...">Invalid username or password</p>` — caminho, campos e mensagem confirmados. A tentativa seguinte achou a senha única.

## Método que fica

1. Ler o alvo antes de atacar: caminho real da página, `name=` dos campos no HTML, mensagem de erro exata (login errado na mão ou `curl`).
2. Montar o comando por partes e conferir cada flag (minúsculo × maiúsculo).
3. Resultado estranho (0 ou senhas demais) é sintoma: depurar com teste manual pequeno antes de repetir o ataque inteiro.
4. Limpar arquivo de resultados entre tentativas.

## Leitura defensiva

- A senha `sunshine` estava numa lista pública de 500 senhas comuns: senha fraca e previsível é o elo mais barato de quebrar. Senha longa e única por serviço, com gerenciador de senhas, resolve a maior parte.
- O site aceitou 500 tentativas em segundos, sem bloqueio nem atraso: limitar tentativas (rate limit), bloquear temporariamente após falhas e exigir MFA são as defesas diretas contra força bruta online.
- Para o pequeno negócio: o painel administrativo do sistema, do e-mail e do banco não pode aceitar senha comum nem tentativas ilimitadas. É um item direto do diagnóstico de segurança.

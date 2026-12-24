---
name: criar-skill
description: Cria ou melhora uma skill (e, quando precisa, um time de agentes) do jeito simples - entende o pedido, confere se já existe, escreve começando pelo que NÃO fazer, testa e registra. Use ao pedir "cria uma skill", "transforma isso numa skill", "melhora essa skill" ou "monta um time de agentes".
---

# Criar Skill

Skill é um passo a passo guardado, que a IA lê quando o assunto aparece. Responda no idioma de quem está usando, em palavras simples.

## O que NÃO fazer (ler antes de começar)

- **Nome fora do padrão:** toda skill se chama `palavras-com-tracinho-skill`: minúsculas, sem acento e terminando em `-skill`, na pasta e no repositório.
- Não crie antes de procurar: skill repetida confunde a IA. Se já existe uma parecida, melhore essa.
- Não escreva nada sem mostrar o plano e receber o OK.
- Não faça uma descrição vaga: é por ela que a IA decide usar a skill.
- Não faça um arquivão: o `SKILL.md` fica curto, e o detalhe vai para `references/`.
- Não invente regra "por garantia": cada linha precisa vir do pedido ou de um erro real.
- Não coloque senha, chave, telefone ou dado de cliente dentro da skill.
- Não regrave uma skill inteira para mudar um trecho: releia e mude só o trecho.
- Não diga que funciona sem testar.
- Não deixe o teste agir de verdade: nada é enviado, publicado, apagado ou gasto.
- Não monte um time de agentes quando uma skill só resolve: cada agente custa tempo e dinheiro.

## 1. Entender

Pergunte só o que não der para descobrir sozinho:

1. O que a skill faz e qual é o resultado pronto?
2. Com que palavras a pessoa vai pedir?
3. O que já deu errado fazendo isso?

Se o trabalho acabou de ser feito na conversa, tire as respostas dela: os passos que funcionaram, os erros e as correções que a pessoa fez.

## 2. Procurar e planejar

Antes de criar, procure nos três lugares, nesta ordem:

1. **Skills:** as do projeto, as do usuário (`.claude/skills` e `~/.claude/skills`) e as de plugins instalados. Leia o nome e a descrição; na dúvida, abra a skill.
2. **Programas e automações prontos:** o catálogo, se houver, e a pasta onde eles moram.
3. **Agentes:** `.claude/agents` e o catálogo de agentes, se houver.

Depois:

1. Diga o que achou e onde procurou. Se algo já serve, use, ajuste ou conserte o que existe, sem fazer um paralelo. Só crie se nada servir.
2. Mostre o plano: nome (minúsculas e hífens), quando usar, passos e arquivos.
3. Espere o OK.

## 3. Escrever

Pergunte se a skill é só deste projeto (`.claude/skills`) ou para todos (`~/.claude/skills`).

```
.claude/skills/<nome>/
  SKILL.md       obrigatório, curto
  references/    detalhes, lidos só quando precisar
  scripts/       o que é repetitivo vira programa
```

O `SKILL.md`, nesta ordem:

1. Cabeçalho com `name` e `description`. A descrição diz o que faz e traz as frases de quem pede. Se ela tiver `: ` (dois pontos e espaço), ponha a descrição inteira entre aspas simples, senão o cabeçalho quebra.
2. `O que NÃO fazer`, com o motivo de cada item em uma linha.
3. Passos numerados, cada um com uma ação.
4. Como conferir que ficou pronto.
5. O que responder no final.

Escreva ordens diretas e explique o porquê quando não for óbvio.

## 4. Testar

1. Invente 3 pedidos: um comum, um mal explicado e um que NÃO deve usar a skill.
2. Rode numa conversa nova (ou com um ajudante que não viu esta).
3. Corrija o que falhou e repita. Diga o que não foi testado.

## 5. Quando precisa de um time

Só quando o trabalho tem partes que rodam sozinhas, ou precisa de um revisor que não escreveu o texto.

- Cada agente tem um papel, o que recebe, o que devolve e o que não pode fazer.
- Um coordenador distribui e confere.
- Use o modelo mais barato que faz bem cada parte.
- Ações que publicam, apagam ou gastam sempre passam pela pessoa.

Guarde cada agente em `.claude/agents/<nome>.md`. Todo arquivo de agente começa com o cabeçalho; sem ele o agente não carrega:

```
---
name: revisor
description: Revisa o texto antes de entregar. Use depois de escrever.
tools: Read, Grep, Glob
model: sonnet
---
Você é o revisor. O que recebe, o que devolve e o que não pode fazer.
```

`name` usa minúsculas e hífens. `tools` e `model` são opcionais. Teste se o agente aparece numa conversa nova.

## 6. Registrar e melhorar

- Entregue o caminho da skill, a frase para chamar e o que foi testado.
- Cada erro novo vira uma linha em `O que NÃO fazer`.

# /ba — Breakthrough Advertising como skill do Claude Code

> **A propaganda não cria desejo. Ela canaliza um desejo de massa que já existe.**
> — Eugene M. Schwartz, *Breakthrough Advertising* (1966)

Essa skill coloca o livro mais denso de copy de resposta direta já escrito dentro do seu Claude Code.
Não é um "prompt de copywriter". É um **diagnóstico**: antes de escrever a primeira linha, o Claude
é obrigado a responder três perguntas — qual o desejo de massa, em que nível de consciência o mercado
está, e em que estágio de sofisticação. A headline é o *resultado* dessas respostas, nunca o ponto de partida.

É a diferença entre pedir "escreve uma headline" e receber slop, versus receber:
*"seu mercado está em Consciência 2 / Sofisticação 4 — headline de promessa direta está morta aqui,
você precisa de mecanismo novo; aqui estão 5 operações que servem."*

---

## Instalação

### Opção 1 — como plugin (recomendado)

Dentro do Claude Code, rode:

```
/plugin marketplace add yuribranco/breakthrough-advertising-skill
/plugin install ba@yuri-copy-skills
```

Pronto. A skill fica disponível em qualquer projeto e atualiza junto com o repositório.

### Opção 2 — instalação manual (script)

```bash
git clone https://github.com/yuribranco/breakthrough-advertising-skill.git
cd breakthrough-advertising-skill
./install.sh
```

O script copia a skill para `~/.claude/skills/ba/` (global, vale pra todos os seus projetos).
Passe `--project` para instalar só no projeto atual (`.claude/skills/ba/`).

### Opção 3 — copiar na mão

```bash
cp -r skills/ba ~/.claude/skills/ba
```

Depois é só reiniciar o Claude Code.

---

## Como usar

Invoque com `/ba` em qualquer uma dessas situações:

| Situação | O que a skill faz |
|---|---|
| "Escreve a headline dessa página" | Roda o diagnóstico antes de escrever — e te diz por que a headline óbvia não serve |
| "Essa VSL tá fraca, o que tá errado?" | Auditoria estrutural: consciência, sofisticação, mecanismo, oferta, fechamento |
| "Meu anúncio parou de converter" | Separa *desejo morto* de *promessa gasta* — quase sempre é a segunda |
| "O mercado tá saturado, todo mundo promete a mesma coisa" | Diagnóstico de Estágio 3–5 e caminho de saída (mecanismo novo ou identificação) |
| "Qual ângulo eu uso nesse lançamento?" | Decide o ângulo antes de qualquer criativo |

Você também pode só descrever o problema — a skill dispara sozinha quando o assunto é copy.

**O output vem estruturado assim:**

```
## Desejo de massa
## Nível de consciência (1–5)
## Estágio de sofisticação (1–5)
## Diagnóstico
## Ângulo recomendado
## Operações de headline pra testar
## Próximo passo
```

Sempre com justificativa. Se o Claude não conseguir defender o nível de consciência que atribuiu,
o diagnóstico está errado — e isso fica visível.

---

## O que tem dentro

| Arquivo | Conteúdo |
|---|---|
| `SKILL.md` | As 3 perguntas, a tabela de decisão Consciência × Sofisticação, os 3 níveis de criatividade, red flags |
| `mass-desire.md` | As 3 dimensões do desejo (urgência, permanência, alcance) · Forças Permanentes vs Forças de Mudança |
| `awareness-states.md` | Os 5 níveis de consciência, com a tarefa de headline de cada um |
| `sophistication-stages.md` | Os 5 estágios de sofisticação, com o exemplo clássico da indústria do cigarro |
| `headline-operations.md` | As 38 operações de headline, com os exemplos originais do Schwartz |
| `techniques-quick-ref.md` | As 7 técnicas de body copy (intensificação, identificação, gradualização, redefinição, mecanização, concentração, camuflagem) |
| `review-checklist.md` | Checklist de auditoria em 6 fases pra revisar copy que já existe |

Os arquivos de referência são carregados **sob demanda** — o Claude só lê `headline-operations.md`
quando precisa afiar a verbalização, o que mantém o contexto leve.

---

## Três regras que essa skill impõe

1. **Nunca copiar a estrutura de um anúncio vencedor "porque funcionou antes".** Schwartz chama isso
   de criatividade nível 1 (substituição de palavras) e mostra por que produz *Echo Ads*.
2. **Consciência e sofisticação são eixos separados.** Um mercado pode conhecer seu produto (Consciência 2)
   e ainda assim estar imune a toda promessa (Sofisticação 5). Diagnostique os dois.
3. **Se a copy está chata, o problema quase nunca é a linguagem.** É o ângulo. Ajustar adjetivo em
   diagnóstico errado não move ponteiro.

---

## Atribuição

Baseada em **Eugene M. Schwartz, *Breakthrough Advertising*** (1966, reeditado pela Boardroom em 2004).
As citações são trechos curtos, com capítulo indicado, usados para ensino e comentário — os direitos
sobre a obra são de quem os detém.

**Essa skill é um índice de trabalho do livro, não um substituto dele.** Compre o livro. Ele é caro
e vale cada centavo — e você vai tirar mais da skill depois de ter lido.

Código e texto original deste repositório: [MIT](LICENSE). Ver [NOTICE.md](NOTICE.md).

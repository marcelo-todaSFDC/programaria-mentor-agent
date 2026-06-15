# 🤖 Agente de Acompanhamento de Mentorias — PrograMaria

Este repositório contém um agente de IA que acompanha mentoras e mentores do programa PrograMaria ao longo de todo o ciclo — da preparação do MI1 até o relatório final.

---

## 💡 Qual problema ele resolve?

A plataforma do programa nos dá o perfil *declarado* da mentorada — o que ela escreveu na inscrição.

Mas o perfil *real* — o que ela já construiu, onde está o bloqueio de verdade, o que ela subestima em si mesma — fica espalhado em LinkedIn, GitHub e outras fontes públicas.

Além disso, manter o fio condutor entre sessões — o que foi combinado, o que avançou, como evoluir a pauta — exige tempo e organização que nem sempre temos.

O agente resolve os dois problemas.

---

## 🛠️ O que o agente faz

**Antes de cada sessão:**
1. **Acessa a plataforma automaticamente** — confirma data, horário e status da carta dos obstáculos
2. **Pesquisa LinkedIn, GitHub e internet** para entender o perfil real da mentorada além do que está cadastrado
3. **Diagnostica o nível de síndrome da impostora** com base no que encontrou
4. **Monta um roteiro personalizado** — com perguntas, tom de conversa e ações conectadas ao PDI

**Depois de cada sessão:**
5. **Cobra o preenchimento do feedback** obrigatório na plataforma
6. **Arma a pauta da próxima sessão** com base no que foi combinado, no que avançou e na metodologia do programa

**Ao final do ciclo:**
7. **Gera um relatório final** com a evolução da mentorada — do MI1 ao MI5 — incluindo PDI, bloqueios superados, avanços concretos e aprendizados da mentoria

---

## 📁 O que tem neste repositório

```
skills/
  programaria-platform/     ← como o agente acessa a plataforma
  programaria-mentor-prep/  ← metodologia de pesquisa e roteiro do MI1

contexto/
  mentorada-modelo.md       ← modelo de ficha individual por mentorada
```

---

## 🚀 Como usar

Você precisa de:
- **Mac** com Google Chrome
- **Claude Code** instalado — para dúvidas sobre instalação, acesse o canal **#claude-code-support** no Slack do programa
- Estar autenticada na plataforma `mentorias.programaria.org` no Chrome

### Passo a passo

**1.** Copie as pastas `skills/` para dentro da pasta de skills do Claude:
```
~/.claude/skills/
```

**2.** Para cada mentorada, crie um arquivo baseado em `contexto/mentorada-modelo.md` com o nome dela — exemplo: `katia.md`, `mariana.md`
> ⚠️ Um arquivo por mentorada, separados. Nunca misture as duas no mesmo arquivo.

**3.** No Claude Code, digite:
```
/programaria-mentor-prep
```
e diga o nome da mentorada que você quer preparar

**4.** O agente vai acessar a plataforma, pesquisar o perfil dela e devolver um roteiro personalizado para a sessão

---

## 🔒 Privacidade

Nenhum dado pessoal das mentoradas está neste repositório.
Os arquivos individuais de cada mentorada ficam **apenas na sua máquina** — nunca sobem para o Git.

---

## 💬 Dúvidas ou sugestões?

Me chama no Slack do programa 🙂

Feito com 💜 por um mentor do programa PrograMaria

# Skill: programaria-platform

## Quando usar
Quando precisar acessar, navegar ou extrair dados da plataforma `mentorias.programaria.org` — válido para qualquer mentor do programa.

## Pré-requisitos
- Google Chrome aberto e autenticado em `mentorias.programaria.org`
- AppleScript habilitado (Preferências do Sistema > Automação > Google Chrome)

---

## URLs disponíveis

| Seção | URL |
|---|---|
| Mentoradas | `https://mentorias.programaria.org/mentees` |
| Encontros | `https://mentorias.programaria.org/appointments` |
| Disponibilidade | `https://mentorias.programaria.org/availability` |
| Biblioteca | `https://mentorias.programaria.org/library` |
| Configurações | `https://mentorias.programaria.org/settings` |
| Sessão específica | `https://mentorias.programaria.org/sessions/{session-id}` |

---

## Padrão geral de extração

```applescript
osascript << 'EOF'
tell application "Google Chrome"
  activate
  set newTab to make new tab at end of tabs of front window with properties {URL:"URL_DESEJADA"}
  set active tab index of front window to (count tabs of front window)
  delay 5
  set result to execute newTab javascript "document.body.innerText"
  return result
end tell
EOF
```

---

## Abrir lista de mentoradas

```applescript
osascript << 'EOF'
tell application "Google Chrome"
  activate
  set newTab to make new tab at end of tabs of front window with properties {URL:"https://mentorias.programaria.org/mentees"}
  set active tab index of front window to (count tabs of front window)
  delay 5
  set pageContent to execute newTab javascript "document.body.innerText"
  return pageContent
end tell
EOF
```

Retorna: nome, email, progresso (X/5 sessões), última e próxima sessão.

---

## Abrir perfil individual de uma mentorada

Os botões "Ver perfil" são `<button>` sem href — precisam ser clicados via JavaScript.

**Primeira mentorada (índice 0):**
```applescript
execute theTab javascript "Array.from(document.querySelectorAll('button')).find(b => b.innerText.includes('Ver perfil')).click()"
delay 3
set result to execute theTab javascript "document.body.innerText"
```

**Segunda mentorada (índice 1):**
```applescript
-- Fechar modal anterior primeiro
execute theTab javascript "Array.from(document.querySelectorAll('button')).find(b => b.innerText.trim() === 'close').click()"
delay 1
-- Abrir segunda
execute theTab javascript "Array.from(document.querySelectorAll('button')).filter(b => b.innerText.includes('Ver perfil'))[1].click()"
delay 3
set result to execute theTab javascript "document.body.innerText"
```

O modal exibe: nome, pronomes, telefone, LinkedIn, Sobre, Motivação, Objetivos, Progresso.

---

## Abrir sessão específica

```applescript
osascript << 'EOF'
tell application "Google Chrome"
  activate
  set theTab to active tab of front window
  set URL of theTab to "https://mentorias.programaria.org/sessions/{session-id}"
  delay 5
  set result to execute theTab javascript "document.body.innerText"
  return result
end tell
EOF
```

O session-id aparece na URL ao clicar em "Ver página da sessão" na agenda, ou via:
```applescript
execute theTab javascript "JSON.stringify(Array.from(document.querySelectorAll('a')).map(el => ({text: el.innerText.trim(), href: el.href})).filter(el => el.href.includes('sessions')))"
```

---

## Troubleshooting

**Erro "Can't make targetTab into type specifier"**
→ Não itere sobre tabs. Use `make new tab` e referencie pelo índice (`count tabs of front window`).

**Botões sem href não respondem a `querySelectorAll('a')`**
→ Use `querySelectorAll('button')` filtrado por `innerText`.

**Página não carrega os dados a tempo**
→ Aumentar `delay` de 4 para 6 segundos.

**Modal não fecha**
→ Buscar botão com `innerText.trim() === 'close'` (ícone Material do Google).

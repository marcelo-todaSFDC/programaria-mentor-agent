# Skill: programaria-platform

## Quando usar
Quando precisar acessar, navegar ou extrair dados da plataforma `mentorias.programaria.org` — válido para qualquer mentor do programa.

## Pré-requisitos
- Google Chrome aberto e autenticado em `mentorias.programaria.org` com a sua conta
- Mac com AppleScript habilitado (Preferências do Sistema > Privacidade e Segurança > Automação > Google Chrome)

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

## Abrir lista de mentoradas

Cole no terminal:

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

Os botões "Ver perfil" são interativos — precisam ser clicados via comando.

**Primeira mentorada:**
```applescript
osascript << 'EOF'
tell application "Google Chrome"
  activate
  set theTab to active tab of front window
  execute theTab javascript "Array.from(document.querySelectorAll('button')).find(b => b.innerText.includes('Ver perfil')).click()"
  delay 3
  set result to execute theTab javascript "document.body.innerText"
  return result
end tell
EOF
```

**Segunda mentorada:**
```applescript
osascript << 'EOF'
tell application "Google Chrome"
  activate
  set theTab to active tab of front window
  execute theTab javascript "Array.from(document.querySelectorAll('button')).find(b => b.innerText.trim() === 'close').click()"
  delay 1
  execute theTab javascript "Array.from(document.querySelectorAll('button')).filter(b => b.innerText.includes('Ver perfil'))[1].click()"
  delay 3
  set result to execute theTab javascript "document.body.innerText"
  return result
end tell
EOF
```

---

## Abrir página de uma sessão específica

Substitua `{session-id}` pelo ID que aparece na URL ao clicar em "Ver página da sessão" na agenda.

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

---

## Problemas comuns

**A página não carrega os dados**
→ Aumente o `delay 5` para `delay 8` e tente novamente.

**Erro no terminal sobre "tab"**
→ Certifique-se de que o Chrome está aberto e autenticado antes de rodar o comando.

**Modal não fecha**
→ O botão de fechar usa ícone "close" — o comando já trata isso automaticamente.

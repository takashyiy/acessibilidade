# 🌐 Acessibilidade na Web

Este repositório tem como objetivo reunir boas práticas, conceitos e exemplos práticos para tornar a **Web mais acessível** para todas as pessoas, incluindo aquelas com deficiências visuais, auditivas, motoras e cognitivas.

## 📖 O que é Acessibilidade Web?

Acessibilidade na Web significa **desenvolver sites, aplicativos e conteúdos digitais** que possam ser utilizados pelo maior número de pessoas possível, independentemente de suas limitações físicas ou tecnológicas.

Ela não beneficia apenas pessoas com deficiência, mas também:

- Usuários em dispositivos móveis
- Pessoas com conexão lenta
- Usuários em ambientes com restrições (ruído, iluminação etc.)
- Pessoas em situações temporárias (ex: braço quebrado, internet instável)

---

## 🎯 Principais Práticas de Acessibilidade

- **Semântica correta**: usar elementos HTML adequados (`<header>`, `<main>`, `<article>`, `<button>`, etc.)
- **Textos alternativos (`alt`)**: descrever imagens e ícones relevantes
- **Contraste adequado**: garantir legibilidade entre texto e fundo
- **Navegação por teclado**: permitir interação sem o uso do mouse
- **Uso de ARIA**: atributos que ajudam leitores de tela a interpretar elementos dinâmicos
- **Legendas e transcrições**: em vídeos e áudios
- **Formulários acessíveis**: com `label` associado a cada campo
- **Feedback claro**: mensagens de erro e estados visuais/sonoros compreensíveis

---

## 🛠 Ferramentas e Recursos

- [Lighthouse](https://developers.google.com/web/tools/lighthouse) – auditoria de performance e acessibilidade
- [axe DevTools](https://www.deque.com/axe/devtools/) – extensão para testes automáticos de acessibilidade
- [WAVE](https://wave.webaim.org/) – análise de acessibilidade online
- [Contrast Checker](https://webaim.org/resources/contrastchecker/) – verificação de contraste de cores
- [WAI-ARIA](https://www.w3.org/WAI/standards-guidelines/aria/) – diretrizes para acessibilidade em elementos dinâmicos

---

## 📂 Estrutura do Projeto (Exemplo)

```bash
/
├── index.html         # Página inicial com semântica acessível
├── styles.css         # Estilos com foco em contraste e responsividade
├── scripts.js         # Scripts acessíveis e navegáveis por teclado
└── README.md          # Documentação do projeto

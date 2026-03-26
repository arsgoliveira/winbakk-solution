# Winbakk

> Transforme clientes inativos em receita recorrente com automação inteligente.

![Status](https://img.shields.io/badge/Status-Ativo-4DEBC1?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS-00F2FF?style=flat-square)
![Deploy](https://img.shields.io/badge/Deploy-Vercel-black?style=flat-square&logo=vercel)

---

## O que é o projeto

**Winbakk** é uma landing page desenvolvida para apresentar a plataforma SaaS de recuperação de clientes inativos. A página comunica a proposta de valor do produto com foco em conversão, clareza e design premium.

O produto em si é uma plataforma de automação de Customer Success para PMEs: conecta-se ao CRM ou base de dados da empresa, identifica clientes inativos e dispara campanhas personalizadas via **WhatsApp** e **e-mail** usando inteligência artificial — tudo em menos de **20 minutos de setup**, sem equipe técnica.

### Resultados entregues pela plataforma

| Métrica | Valor |
|---|---|
| Aumento de retenção | +3% a +10% |
| Tempo de setup | < 20 minutos |
| ROI médio | 3.2x |
| Receita recuperada (último trimestre) | R$ 500k+ |

---

## Tecnologias utilizadas

- **HTML5** — estrutura semântica da página
- **CSS3** — estilos com design glassmorphism, dark theme e animações
- **JavaScript (vanilla)** — interações: menu mobile, FAQ accordion, scroll reveal e animação dos gráficos
- **Google Fonts (Inter)** — tipografia
- **Vercel** — hospedagem e deploy contínuo

Sem frameworks ou dependências externas. Zero configuração de build.

---

## Como rodar localmente

### Pré-requisitos

Apenas um navegador moderno. Nenhuma instalação necessária.

### Passos

```bash
# 1. Clone o repositório
git clone https://github.com/arsgoliveira/winbakk-solution.git
cd winbakk-solution

# 2. Abra a página
# Windows
start index.html

# macOS
open index.html

# Linux
xdg-open index.html
```

**Ou use um servidor local** para evitar restrições de CORS em alguns navegadores:

```bash
# com Python
python -m http.server 8000

# com Node.js
npx serve .
```

Depois acesse `http://localhost:8000` no navegador.

---

## Estrutura do projeto

```
winbakk-solution/
├── index.html                           # Landing page principal
├── script.js                            # Interações de interface
├── styles.css                           # Estilos principais
├── styles-tech.css                      # Estilos complementares
├── design-guidelines.json               # Sistema de design (cores, tipografia)
├── winbakk-solution-context-profile.md  # Contexto estratégico do produto
└── assets/
    └── images/                          # Fotos do time
```

---

## Demo ao vivo

Acesse a versão publicada em produção:

**[winbakk.com](https://winbakk.com)**

---

## Contato

Desenvolvido pela equipe Winbakk.

- Bruno Oliveira (CEO) — [LinkedIn](https://linkedin.com/in/bruno-souto-oliveira/) · bsoutooliveira@gmail.com
- Mateus Nardo (CTO) — [LinkedIn](https://linkedin.com/in/mateus-nardo/)

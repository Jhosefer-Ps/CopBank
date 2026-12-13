# Banco Site — Site Institucional

Site de apresentação do banco (landing page, produtos, contato).

## Estrutura

```
banco-site/
├── package.json        # Projeto Node (Express + MySQL2) que servirá o site
├── .env.example        # Modelo das variáveis de conexão (copiar para .env)
└── frontend/
    ├── index.html          # Página inicial (landing page)
    └── src/
        ├── css/            # Folhas de estilo (style.css)
        ├── js/             # Scripts (script.js)
        └── pages/          # Páginas internas (conta.html, e novas páginas aqui)
```

## Sugestão de páginas

| Página | Conteúdo |
|---|---|
| frontend/index.html | Hero, destaques de produtos, CTA "Abra sua conta" |
| frontend/src/pages/conta.html | Formulário de cadastro (redireciona para o sistema) |
| frontend/src/pages/produtos.html | Conta corrente, cartões, investimentos, empréstimos |
| frontend/src/pages/sobre.html | Institucional, missão, valores |
| frontend/src/pages/contato.html | Formulário, canais de atendimento |

## Observação

O login/internet banking fica no projeto `banco-sistema`. O site apenas
direciona o usuário para lá (`/app` ou outro domínio).

# Site-Menu

Herda a Constituição (`C:\Workspace\CLAUDE.md`) e o steering (`frontend.md`).

- **Produto**: página de links das redes sociais, publicada no GitHub Pages (repositório público).
- **Stack**: só HTML e CSS, **sem JavaScript** executável nem rastreadores (LGPD). Se ganhar JS, vem com testes e cobertura.
- **Estrutura**: `index.html` · `css/` (tokens em `css/tokens.css`) · `tests/` · `structured-data.json`, `sitemap.xml`, `robots.txt`.
- **Não pode regredir**: CSP por `meta`, CDN com versão fixa e SRI, contraste AA, responsividade e SEO.

## Comandos

```bash
npm ci --silent --no-audit --no-fund && npm test    # html-validate, Stylelint e Vitest (o mesmo do CI)
../sonarqube/scripts/scan.sh .                      # Quality Gate local
```

## Fluxo

`master` é publicada. Desenvolver em `DEV-NNN` e entrar por PR com o CI verde.

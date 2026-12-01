# Comentários do Overleaf — versão web

Página única (`index.html`) que extrai os comentários do painel de revisão do
Overleaf a partir da página salva no Chrome, com arquivo e linha de cada
comentário, e exporta em CSV e Markdown.

Tudo roda no navegador: os arquivos não são enviados para servidor algum. A
única dependência externa é o JSZip, carregado do cdnjs.

A saída (CSV e Markdown) é idêntica à da ferramenta em Python com `--tex-dir`
(conferido nos projetos JSERD, IST2026 e SBSC2027).

## Como usar

1. No Overleaf, abra o painel **Review → Overview**, expanda os grupos de
   arquivos e clique em **"Show more"** nos comentários longos.
2. No Chrome: **Arquivo → Salvar página como… → "Página da Web, completa"**.
3. Abra a página e envie o `.html` salvo (ou um `.zip` com ele) no passo 1.
4. Opcional: envie o `.zip` de **Menu → Download → Source** no passo 2 para
   ter as linhas.
5. Baixe o CSV ou o Markdown.

## Publicar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo `overleaf-comments`) e coloque
   `index.html` na raiz.
2. No repositório: **Settings → Pages → Build and deployment → Source:
   "Deploy from a branch"**, branch `main`, pasta `/ (root)`.
3. Em um ou dois minutos a página fica em
   `https://<seu-usuario>.github.io/overleaf-comments/`.

Pela linha de comando (com o `gh` instalado e autenticado):

```bash
cd web
git init -b main && git add index.html README.md && git commit -m "Página web do extrator"
gh repo create overleaf-comments --public --source . --push
gh api -X POST repos/{owner}/overleaf-comments/pages -f "source[branch]=main" -f "source[path]=/"
```

No plano gratuito do GitHub, o Pages exige repositório público. Isso é seguro
aqui: o repositório só contém a página, nunca os seus artigos ou comentários.

## Testar localmente

```bash
python3 -m http.server 8777 --directory web
```

Depois abra <http://localhost:8777>.

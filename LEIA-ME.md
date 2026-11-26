# Zilli Acabamentos — site estático

Site em HTML + CSS + JavaScript puro, sem build. Pronto para a Vercel.

## Publicar na Vercel (pelo navegador)
1. Crie um repositório no GitHub e envie o conteúdo desta pasta (index.html, styles.css, vercel.json e a pasta assets).
2. Na Vercel: Add New → Project → importe o repositório.
3. Framework Preset: **Other**. Deixe Build Command e Output Directory vazios.
4. Clique em Deploy.

## Publicar pela linha de comando
    npm i -g vercel
    cd zilli-site
    vercel --prod

## Onde editar
- Textos e seções: index.html
- Cores, responsivo e ajustes gerais: styles.css
- Número do WhatsApp do formulário: variável `numero` no final do index.html (e os links wa.me)
- Imagens: pasta assets/ (mantenha os mesmos nomes de arquivo ou atualize no HTML)

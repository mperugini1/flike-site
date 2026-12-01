# FLIKE

Site público do Trabalho de Conclusão de Curso **FLIKE**, um protótipo de controle de acesso a
espaços públicos acessível a pessoas neurodivergentes, desenvolvido na Escola Politécnica da
Universidade de São Paulo.

A permissão de entrada é solicitada e aprovada por uma aplicação web e vira uma chave digital
temporária de 48 bytes, exibida como QR Code. Na porta, uma ESP32-CAM lê o símbolo, confere a chave
localmente com AES-CMAC e aciona a fechadura elétrica, sem consultar o servidor no momento da
leitura.

## Como publicar no GitHub Pages

1. Crie um repositório público, por exemplo `flike`.
2. Envie o conteúdo desta pasta para a raiz do repositório, no branch `main`.
3. No repositório, vá em **Settings → Pages**.
4. Em **Source**, escolha **Deploy from a branch**; em **Branch**, escolha `main` e a pasta `/ (root)`.
5. Salve. Em cerca de um minuto o site fica no ar em
   `https://SEU-USUARIO.github.io/flike/`.

Pelo terminal:

```bash
git init
git add .
git commit -m "Site do TCC FLIKE"
git branch -M main
git remote add origin https://github.com/SEU-USUARIO/flike.git
git push -u origin main
```

## Estrutura

```
index.html          página única do site
assets/             imagens e o diagrama do circuito em SVG
docs/               monografia, banner e press release em PDF
.nojekyll           desliga o processamento Jekyll do GitHub Pages
```

## Equipe

Hélcio Prado de Lima, Henrique Eduardo dos Santos de Souza e Mateus Kosicov Perugini.
Orientador: Prof. Dr. Reginaldo Arakaki, Departamento de Engenharia de Computação e Sistemas
Digitais, 2026.

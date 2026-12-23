# CifraVídeos

Site oficial do CifraVídeos, com download do aplicativo Android e instruções de instalação.

## Arquivos

- `index.html` e `styles.css`: site estático, sem dependências de build.
- `assets/cifravideos.apk`: instalador Android disponibilizado para download.
- `assets/`: ícone e imagens usados na página.

## Publicação

O site está configurado para GitHub Pages na branch `main`, pasta raiz. Para usar `cifravideos.com`, configure o DNS do domínio:

- Crie registros A para `185.199.108.153`, `185.199.109.153`, `185.199.110.153` e `185.199.111.153`.
- Se quiser usar `www.cifravideos.com`, crie um registro CNAME apontando para `pedropereirabatista17-ctrl.github.io`.

O arquivo `CNAME` define `cifravideos.com` como domínio personalizado. O HTTPS pode levar alguns minutos para ser provisionado depois da configuração do DNS.

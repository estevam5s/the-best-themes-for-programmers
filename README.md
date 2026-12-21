<p align="center">
  <img src="Final_VSC_Themes-1.webp" alt="Logo The Best Themes for Programmers" width="128">
</p>

<h1 align="center">The Best Themes for Programmers</h1>

<p align="center">Mais de cem temas escuros e claros em uma instalação só.</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-themes-for-programmers"><img alt="Visual Studio Marketplace" src="https://img.shields.io/badge/Marketplace-1.1.1-0078D4"></a>
  <a href="https://github.com/estevam5s/the-best-themes-for-programmers/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/estevam5s/the-best-themes-for-programmers/actions/workflows/ci.yml/badge.svg"></a>
  <img alt="VS Code" src="https://img.shields.io/badge/VS%20Code-1.20.0%2B-2C2C32">
  <img alt="Licença MIT" src="https://img.shields.io/badge/licen%C3%A7a-MIT-2C2C32">
</p>

<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=EstevamSouza.the-best-themes-for-programmers">Marketplace</a> ·
  <a href="https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.the-best-themes-for-programmers">Encaixe</a> ·
  <a href="CHANGELOG.md">Mudanças</a> ·
  <a href="https://github.com/estevam5s/the-best-themes-for-programmers/issues">Problemas</a>
</p>

Uma coleção grande para trocar de ares sem instalar um tema por vez. Todos aparecem na lista de temas do VS Code depois da instalação.

## Índice

- [Instalação](#instalação)
- [Como usar](#como-usar)
- [Temas](#temas)
- [Desenvolvimento](#desenvolvimento)
- [Publicação e CI](#publicação-e-ci)
- [Problemas e sugestões](#problemas-e-sugestões)
- [Licença](#licença)

## Instalação

No VS Code, abra o painel de extensões (`Ctrl+Shift+X`), procure por **The Best Themes for programmers** e clique em **Instalar**. Pelo terminal:

```bash
code --install-extension EstevamSouza.the-best-themes-for-programmers
```

Também dá para baixar o `.vsix` nas [releases](https://github.com/estevam5s/the-best-themes-for-programmers/releases) ou na [página da extensão na Encaixe](https://lojaextensoes.sysresearch.com.br/itens/EstevamSouza.the-best-themes-for-programmers) e usar **Instalar do VSIX** no menu do painel de extensões.

## Como usar

1. Abra a paleta de comandos com `Ctrl+K` seguido de `Ctrl+T` (no Mac, `Cmd+K` e `Cmd+T`).
2. Percorra a lista com as setas: o editor mostra cada tema na hora.
3. Aperte `Enter` no que preferir.

## Temas

![Prévia dos temas](docs/temas.png)

São **127 temas**: 127 escuros e 0 claros. A prévia acima mostra uma parte; a lista inteira, com imagem de cada um, está em [docs/TEMAS.md](docs/TEMAS.md).

## Desenvolvimento

```bash
git clone https://github.com/estevam5s/the-best-themes-for-programmers.git
cd the-best-themes-for-programmers
node scripts/verificar.mjs   # confere arquivos, JSON, comandos e chaves esquecidas
npm run empacotar             # gera o .vsix
```

Para testar no editor, abra a pasta no VS Code e aperte `F5`, ou instale o `.vsix` gerado com `code --install-extension the-best-themes-for-programmers-1.1.1.vsix`.

## Publicação e CI

Cada envio para a `main` passa pelo [GitHub Actions](.github/workflows/ci.yml): confere a extensão e gera o pacote.

Uma tag de versão publica:

```bash
npm version patch            # sobe a versão e cria a tag
git push --follow-tags
```

Se a versão do `package.json` ainda não saiu, crie só a tag: `git tag v1.1.1 && git push origin v1.1.1`.

O fluxo envia o `.vsix` e o código para a [Encaixe](https://lojaextensoes.sysresearch.com.br), que publica no Visual Studio Marketplace, e cria a release aqui com o pacote anexado. O repositório não guarda senha: a loja confere a identidade que o próprio GitHub assina em cada execução e só aceita a extensão deste repositório. Antes de criar a tag, escreva a versão nova no [CHANGELOG.md](CHANGELOG.md).

## Problemas e sugestões

Abra uma [issue](https://github.com/estevam5s/the-best-themes-for-programmers/issues) com a versão do VS Code, o que você fez e o que esperava ver. O que mudou em cada versão está no [CHANGELOG.md](CHANGELOG.md).

## Licença

[MIT](LICENSE). A coleção é distribuída sob MIT por Best Themes. O aviso original está no arquivo de licença.

# Gruvbox Mono — Compatibility Fix

Uma repacotagem de compatibilidade e correção de problemas do tema **Gruvbox Mono** existente. Esta versão não reivindica a autoria dos ícones originais: ela corrige a estrutura do pacote para evitar falhas ao instalar e carregar o tema em ambientes GTK/XFCE.

## O que é este projeto

O Gruvbox Mono é uma variante monocromática do **Gruvbox Plus**, originalmente desenvolvido por Sylwia Ptasinska. Esta branch contém uma versão corrigida do pacote que estava apresentando problemas de compatibilidade.

## Correções aplicadas

- **25.447 aliases simbólicos de arquivos** foram convertidos em arquivos regulares.
- **69 aliases de diretórios** foram removidos do índice do tema.
- Os destinos originais dos ícones foram preservados.
- O pacote final não contém links simbólicos, evitando que alguns métodos de extração transformem destinos de links em arquivos de texto que o GTK tenta interpretar como SVG.
- A arte SVG original e os nomes dos ícones foram preservados; nenhum desenho foi intencionalmente alterado.

Essas correções buscam evitar erros de carregamento de ícones, incluindo falhas do GDK Pixbuf/GTK ao tentar abrir arquivos SVG inválidos gerados por uma extração incorreta de links.

## Instalação

O pacote de distribuição desta branch é **`gruvbox-mono-icon-theme-fixed.zip`**. Depois que o arquivo ZIP estiver adicionado à raiz desta branch, instale com:

```bash
mkdir -p ~/.local/share/icons
unzip gruvbox-mono-icon-theme-fixed.zip -d ~/.local/share/icons/
gtk-update-icon-cache -f -t ~/.local/share/icons/gruvbox-mono-icon-theme-main
```

Em seguida, selecione **Gruvbox Mono** nas configurações de aparência/ícones do XFCE.

> **Estado da publicação:** a documentação desta branch está preparada, mas o arquivo ZIP ainda precisa ser enviado para a raiz da branch para que o tema fique disponível diretamente pelo GitHub.

## Origem, créditos e licença

Este trabalho é uma correção/repacotagem de um tema existente, não um conjunto de ícones criado do zero.

- **Gruvbox Mono / Gruvbox Plus:** Sylwia Ptasinska — [Gruvbox Plus Icon Pack](https://github.com/SylEleuth/gruvbox-plus-icon-pack).
- **Paleta Gruvbox:** Pavel Pertsev — [morhetz/gruvbox](https://github.com/morhetz/gruvbox).
- Os créditos dos conjuntos derivados e as licenças correspondentes permanecem nos arquivos de licença e nos metadados do pacote original.

A distribuição segue a **GNU GPL v3**, conforme a licença da base. Preserve `LICENSE`, `Licenses`, `NOTICE.md` e os avisos de autoria ao redistribuir o tema.

## Escopo

Esta branch trata de compatibilidade e empacotamento. Não é uma reformulação artística do Gruvbox Mono e não representa o projeto original.

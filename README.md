# macOS Black Gruvbox

Tema de ícones escuro para XFCE e outros ambientes Linux, com bases pretas/grafite, símbolos em prata e branco e pequenos acentos dessaturados inspirados na paleta Gruvbox.

## Sobre o tema

**macOS Black Gruvbox** é uma modificação visual baseada em um tema de ícones já existente: **Gruvbox Mono**, que por sua vez deriva do Gruvbox Plus. A proposta é aproximar a aparência geral de conjuntos de ícones escuros associados ao macOS, sem apresentar o projeto como um tema oficial da Apple.

Não é um conjunto criado integralmente do zero. A estrutura, os nomes e a cobertura dos ícones da base foram preservados para manter a compatibilidade com aplicações Linux.

## Direção visual

- Fundos pretos e grafite com cantos arredondados.
- Símbolos e logotipos em prata, cinza metálico e branco.
- Pastas e tipos de arquivo escurecidos com contornos e detalhes claros.
- Ícones de ações e painel com traços claros para boa leitura em interfaces escuras.
- Acentos discretos em tons dessaturados derivados da paleta Gruvbox.

## Uso de inteligência artificial

Partes do processo de adaptação deste tema foram realizadas com auxílio de inteligência artificial, incluindo etapas de transformação visual, ajustes em SVGs e apoio na preparação/validação do pacote.

A assistência de IA não representa autoria dos desenhos originais. Os créditos, licenças e direitos dos trabalhos que compõem a base continuam pertencendo aos respectivos autores e projetos de origem.

## Instalação

O pacote de distribuição desta branch é **`macOS-Black-Gruvbox.zip`**. Depois que o arquivo ZIP estiver adicionado à raiz desta branch, instale com:

```bash
mkdir -p ~/.local/share/icons
unzip macOS-Black-Gruvbox.zip -d ~/.local/share/icons/
gtk-update-icon-cache -f -t ~/.local/share/icons/macOS-Black-Gruvbox
```

Depois, selecione **macOS Black Gruvbox** nas configurações de aparência/ícones do XFCE.

> **Estado da publicação:** a documentação desta branch está preparada, mas o arquivo ZIP ainda precisa ser enviado para a raiz da branch para que o tema fique disponível diretamente pelo GitHub.

## Base, créditos e licença

- **Gruvbox Mono:** base visual e estrutural desta variante.
- **Gruvbox Plus:** projeto original de Sylwia Ptasinska — [SylEleuth/gruvbox-plus-icon-pack](https://github.com/SylEleuth/gruvbox-plus-icon-pack).
- **Paleta Gruvbox:** Pavel Pertsev — [morhetz/gruvbox](https://github.com/morhetz/gruvbox).
- Os créditos de Suru, Papirus, Numix, La Capitaine, Twemoji e demais componentes de terceiros estão preservados nos metadados e arquivos de licença da base.

A variante é distribuída sob **GNU GPL v3**, de acordo com as condições aplicáveis ao material derivado. Mantenha `LICENSE`, `Licenses`, `NOTICE.md` e os avisos originais ao redistribuir.

## Marcas e identidade visual

“macOS” descreve somente a inspiração estética. Este projeto não é oficial, não é endossado e não possui vínculo com a Apple. Os logotipos de aplicativos permanecem marcas de seus respectivos titulares.

## Escopo

Esta branch contém uma variante visual derivada do Gruvbox Mono. Ela não substitui os créditos da base nem reivindica a autoria dos ícones originais.

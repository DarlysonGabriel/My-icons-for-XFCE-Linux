# macOS Black Gruvbox

Uma variante escura inspirada na linguagem visual dos ícones do macOS: bases pretas/grafite, símbolos em prata e branco e pequenos acentos dessaturados derivados da paleta Gruvbox.

Este pacote foi criado a partir do **Gruvbox Mono**, preservando a organização, os nomes e a cobertura de ícones do tema original. A referência é estética; os ícones proprietários da Apple não foram copiados.

## Prévia

![Prévia dos ícones principais](preview.png)

Uma amostra aleatória de aplicativos também está disponível em `preview-random.png`.

## Direção visual

- Ícones de aplicativos com base quadrada arredondada em preto e grafite.
- Símbolos e logotipos convertidos para prata, cinza frio e branco.
- Pastas e tipos de arquivo escurecidos com detalhes metálicos.
- Ícones de ações e painel mantidos transparentes, com traços claros para legibilidade.
- Acentos discretos em tons de aço azulado, oliva, bronze e malva inspirados na paleta Gruvbox.

## Instalação

Extraia a pasta `macOS-Black-Gruvbox` em `~/.local/share/icons/` e atualize o cache:

```sh
mkdir -p ~/.local/share/icons
unzip macOS-Black-Gruvbox.zip -d ~/.local/share/icons/
gtk-update-icon-cache -f -t ~/.local/share/icons/macOS-Black-Gruvbox
```

Depois selecione **macOS Black Gruvbox** nas configurações de aparência do XFCE ou nas configurações de ícones do seu ambiente gráfico.

## Base e licenças

Este tema é uma modificação de **Gruvbox Mono**, derivado de **Gruvbox Plus** e de outros conjuntos de ícones livres. O conteúdo original e os créditos foram mantidos nos arquivos `LICENSE`, `Licenses`, `NOTICE.md` e no cabeçalho de `index.theme`.

As modificações deste pacote são distribuídas sob GNU GPL v3, conforme as condições aplicáveis à base. Marcas e logotipos de aplicativos continuam pertencendo aos respectivos titulares.

## Observações

- Os nomes e caminhos dos ícones da base foram preservados para manter a compatibilidade com aplicações e ambientes de desktop.
- A cobertura de aplicativos depende dos nomes de ícones disponibilizados pelos próprios aplicativos.
- Esta variante é inspirada em ícones escuros do macOS, mas não é um produto oficial da Apple nem possui vínculo com a empresa.

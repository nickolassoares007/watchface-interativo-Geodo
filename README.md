# Geodo

Watchface interativa e original para o **Amazfit Bip 6**. Seis pedras alienígenas, cada uma com um monstro preso dentro. Toque numa pedra: ela racha e o monstro sai mostrando uma medida sua.

![Tela com as seis pedras, o Ignaar com as calorias e o Umbrith com o sono](capa.png)

*Os números da imagem são de exemplo.*

## Os monstros

| Pedra | Monstro | O que mostra |
|---|---|---|
| Vermelha | Vorrak | Batimentos por minuto |
| Dourada | Tresk | Passos do dia |
| Rosa | Ignaar | Calorias gastas |
| Roxa | Umbrith | Horas de sono |
| Azul | Zhyl | Bateria do relógio |
| Gelo | Quorr | Distância percorrida |

## Como usar

- **Tocar numa pedra** abre o monstro.
- **Tocar no monstro** fecha. Sem toque, ele fecha sozinho em 15 segundos.
- Com a **tela apagada**, ficam só a hora e o contorno das pedras, para poupar bateria.
- `--` no lugar de um número significa que o relógio ainda não tem aquela medida.

## Como instalar

Não precisa de computador, só do app Zepp conectado ao relógio.

1. Salve a imagem `geodo-qrcode-3.png` na galeria do celular.
2. No app Zepp, abra **Perfil > Configurações > Sobre** e toque 7 vezes no ícone da Zepp.
3. Volte ao **Perfil**, abra o **Bip 6** e desça até **Modo desenvolvedor**.
4. Abra o leitor de QR code, toque no botão da galeria e escolha a imagem.
5. Confirme a instalação.

![QR code de instalação](geodo-qrcode-3.png)

## O que é cada arquivo

| Arquivo | Para que serve |
|---|---|
| `geodo-celular-3.zip` | Versão atual (1.0.2), pronta para instalar. É ela que o QR code baixa. Não mude o nome nem apague. |
| `geodo-qrcode-3.png` | QR code que instala a versão atual |
| `geodo-watchface.zip` | Código-fonte: o programa, as imagens e um guia para modificar |
| `capa.png` | Imagem do topo desta página |
| `geodo-celular.zip` e `geodo-celular-2.zip` | Versões antigas, com defeito. Podem ser apagadas. |

## Versões

- **1.0.2**: os textos passaram a ser imagens, porque a fonte não aparecia no relógio.
- **1.0.1**: corrigido o toque nas pedras.
- **1.0.0**: primeira versão.

## Detalhes técnicos

- Feita em JavaScript para o Zepp OS, com tela de 390 x 450 pixels.
- Testada em um Amazfit Bip 6. Em outros modelos, não foi testada.
- Fonte dos textos: Chakra Petch, de licença livre (OFL).

Criada por Nick, com ajuda do Claude.

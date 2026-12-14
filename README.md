# Alliage Macaw POC

Prova de conceito de um app de **anotação e desenho vetorial para iPad**, construído em Swift/UIKit com o framework [Macaw](https://github.com/exyte/Macaw). Permite desenhar e anotar formas sobre um canvas em branco ou sobre uma imagem de fundo carregada da galeria.

## Funcionalidades

- **Ferramentas de desenho:** desenho livre, linha, retângulo, círculo, seta, asterisco, arco, transferidor (protractor), multilinha e texto.
- **Imagem de fundo:** carregue uma foto da galeria (via `PHPicker`) para anotar por cima dela.
- **Texto editável:** caixas de texto com quebra de linha automática e redimensionamento.
- **Seleção e manipulação:** selecione, mova, redimensione e exclua formas; alças de transformação nos vértices e laterais.
- **Cores:** seletor de cor aplicável a novas formas ou a uma anotação existente.
- **Orientação:** retrato em tela cheia no iPad.

## Arquitetura

- **Padrão MVVM** com observáveis leves (`Observable`), sem Combine.
  - `DrawingViewModel` concentra o estado do desenho (ferramenta ativa, grafo de cenas Macaw, ciclo de vida do traço, seleção e edição de texto).
  - A `ViewController` apenas conecta componentes UIKit ao view model e encaminha toques/teclado.
- **Macaw** para o grafo de cena vetorial e eventos de toque nas formas.

## Dependências (CocoaPods)

- [Macaw](https://github.com/exyte/Macaw) — renderização e animação vetorial
- [SnapKit](https://github.com/SnapKit/SnapKit) — Auto Layout em código
- [IQKeyboardManagerSwift](https://github.com/hackiftekhar/IQKeyboardManager) — gestão de teclado
- [SWXMLHash](https://github.com/drmohundro/SWXMLHash) — parsing de XML

## Requisitos

- Xcode / iOS SDK recentes (projeto adaptado para iOS 26)
- Deployment target: iOS 12.2+
- iPad (layout otimizado para retrato)

## Como executar

```bash
pod install
open alliage-macaw-poc.xcworkspace

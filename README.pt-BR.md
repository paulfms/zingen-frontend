# Zingen

[English](./README.md) · **Português** · [Demonstração](https://paulfms.github.io/projeto-zingen-frontend/)

## Sobre

Landing page de um aplicativo de karaokê que apresenta recursos, planos de assinatura e opções de download. A navegação liga os destaques do produto à comparação de preços.

## Capturas em diferentes dispositivos

![Zingen · Desktop](./docs/screenshots/desktop.jpg)

| Tablet | Celular |
| --- | --- |
| ![Zingen · Tablet](./docs/screenshots/tablet.jpg) | ![Zingen · Celular](./docs/screenshots/mobile.jpg) |

## Tecnologias e estrutura

| Local | Responsabilidade |
| --- | --- |
| [`index.html`](./index.html) | Reúne funcionalidades, detalhes dos planos e chamadas para download em um único documento. |
| [`styles`](./styles) | Os estilos por seção controlam tipografia, posição das ilustrações e cartões de preços. |

[Notas e agradecimentos originais do projeto](https://github.com/paulfms/projeto-zingen-frontend/blob/53ef38be244356f6affbdb9d18a8e28d84dbfb31/README.md)

## Como testar localmente

Na raiz do repositório, sirva os arquivos com Python 3 e abra <http://localhost:8000>.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Use a navegação para chegar aos preços e compare os benefícios de cada plano.

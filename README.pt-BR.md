# Holy Dataset

[English](README.md) · **Português (Brasil)**

Traduções da Bíblia em arquivos JSON simples, prontos para aplicativos, sites e pesquisas. Cada tradução
tem o seu próprio repositório. Esta página reúne todos eles.

> **3** Os que forem sábios, pois, resplandecerão como o fulgor do firmamento; e os que a muitos ensinam a justiça, como as estrelas sempre e eternamente.
>
> **4** E tu, Daniel, encerra estas palavras e sela este livro, até ao fim do tempo; muitos correrão de uma parte para outra, e o conhecimento se multiplicará.
>
> — **Daniel 12:3-4** (ACF)

Os direitos de uso variam por tradução. Os textos ACF e BKJ 1611 pertencem às respectivas editoras;
consulte a seção de direitos autorais de cada tradução antes de redistribuir ou publicar o texto.

## Traduções

| Tradução | Repositório | Origem | Última atualização | Conferida com a origem |
|---|---|---|---|---|
| King James Version (KJV) | [en_KJV](https://github.com/WilliamSampaio/en_KJV) | [eBible.org](https://ebible.org/find/details.php?id=eng-kjv2006) | ![Último commit](https://img.shields.io/github/last-commit/WilliamSampaio/en_KJV?label=) | 08/12/2026 (texto inteiro) |
| Almeida Corrigida Fiel (ACF) | [pt-BR_ACF](https://github.com/WilliamSampaio/pt-BR_ACF) | [biblias.com.br](https://biblias.com.br/acf-online) | ![Último commit](https://img.shields.io/github/last-commit/WilliamSampaio/pt-BR_ACF?label=) | 08/12/2026 (alguns trechos) |
| King James Fiel 1611 (BKJ 1611) | [pt-BR_BKJ1611](https://github.com/WilliamSampaio/pt-BR_BKJ1611) | [bkjfiel.com.br](https://bkjfiel.com.br/) | ![Último commit](https://img.shields.io/github/last-commit/WilliamSampaio/pt-BR_BKJ1611?label=) | 08/12/2026 (texto inteiro) |

- **Última atualização** é a data da mudança mais recente no repositório.
- **Conferida com a origem** é quando comparamos o texto com o site de origem pela última vez.

As traduções disponíveis estão em inglês e português do Brasil. É possível sugerir outro idioma por meio de uma issue.

## Comece aqui

1. Escolha uma tradução na tabela acima.
2. Siga o link de download no README da tradução escolhida ou abra um capítulo diretamente:
   [KJV João 3](https://raw.githubusercontent.com/WilliamSampaio/en_KJV/master/data/43_3.json) ·
   [ACF João 3](https://raw.githubusercontent.com/WilliamSampaio/pt-BR_ACF/master/data/43_3.json) ·
   [BKJ 1611 João 3](https://raw.githubusercontent.com/WilliamSampaio/pt-BR_BKJ1611/master/data/43_3.json).
3. Em cada capítulo, `book` indica o livro, `chapter` o capítulo e `verses` lista os versículos em ordem;
   o versículo 16 fica em `verses[15]`. Veja o README da tradução para formatação e exemplos de uso.

Por exemplo, `data/43_3.json` no repositório da KJV começa assim:

```json
{
  "book": "John",
  "chapter": 3,
  "verses": ["There was a man of the Pharisees, named Nicodemus, a ruler of the Jews:", "..."]
}
```

O `"..."` acima representa os versículos restantes; o arquivo contém o texto completo deles.

Todas as traduções usam a mesma organização de arquivos. As tags de formatação e, em poucos lugares, a
numeração dos versículos podem mudar; cada repositório explica os detalhes.

## Como contribuir

São bem-vindas contribuições para as traduções, o código e a documentação:

- **Relate um erro.** Abra uma issue no repositório da tradução
  ([ACF](https://github.com/WilliamSampaio/pt-BR_ACF/issues) ·
  [BKJ 1611](https://github.com/WilliamSampaio/pt-BR_BKJ1611/issues) ·
  [KJV](https://github.com/WilliamSampaio/en_KJV/issues)) com a referência, o texto atual, o
  texto correto e a edição que você consultou.
- **Confira em uma Bíblia impressa.** Alguns versículos precisam ser comparados com uma edição impressa.
  Veja a lista abaixo.
- **Sugira uma tradução**, em qualquer idioma,
  [abrindo uma issue aqui](https://github.com/WilliamSampaio/holy-dataset/issues). Textos em domínio público
  ou com licença aberta são os mais fáceis de incluir.
- **Melhore o código**, os testes ou a documentação.

Para contribuir, escolha o repositório pertinente, abra uma issue com a mudança e a edição consultada
e depois envie um pull request nele. Siga as instruções de validação desse repositório antes de enviar.

### Trechos para conferir

Os seguintes trechos da BKJ 1611 precisam ser comparados com uma edição impressa:

- **Possíveis erros de digitação:** 1 Crônicas 12:20 ("Jozadabe"), Neemias 11:25 ("quanto as aldeias") e
  Romanos 9:11 ("algo bom ou mal").
- **Quais letras estão em itálico:** "na" em Jeremias 27:18, "e aos" em Lamentações 5:6 e "pelo fogo" em
  Ezequiel 20:26.

## Direitos autorais

Este é um projeto independente. A KJV está em domínio público na maioria dos países. As
outras traduções pertencem às suas editoras. Cada repositório explica as condições de uso.

A documentação original deste repositório está licenciada sob
[CC BY 4.0](LICENSE). Esta licença não cobre os textos das traduções bíblicas, inclusive as citações
acima, nem outros materiais de terceiros.

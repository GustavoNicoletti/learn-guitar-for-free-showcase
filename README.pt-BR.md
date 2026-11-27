<p align="center"><img src="assets/lgf.svg" width="76" height="76" alt="Logotipo do LGF"></p>

# LGF — Learn Guitar for Free

*Explore o braço. Entenda teoria musical. Crie a sua própria música.*

[![Node.js usado no build](https://img.shields.io/badge/Node.js-22.12%2B%20%7C%2024%2B-393939)](#tecnologias-e-arquitetura)
[![Idiomas disponíveis](https://img.shields.io/badge/Idiomas-EN%20%7C%20PT--BR-393939)](docs/INTERNATIONALIZATION.md)
[![Testes com Vitest](https://img.shields.io/badge/Testes-Vitest-393939)](#testes-e-qualidade)

[English](README.md)

[Funcionalidades](#funcionalidades) · [Capturas](#capturas) · [Arquitetura](#tecnologias-e-arquitetura) · [Experimente](#experimente-o-lgf) · [Testes](#testes-e-qualidade) · [Roadmap](#roadmap) · [Feedback](#feedback) · [Licença](#licença)

**[Acesse o LGF gratuitamente](https://learn-guitar-for-free.pages.dev/)** · aplicação publicada no Cloudflare Pages.

## Sobre o projeto

O LGF é um ambiente gratuito e interativo para estudar teoria musical e aplicar o que se aprende na guitarra. A ideia surgiu da experiência de Gustavo Nicoletti como guitarrista e de sua formação em Ciência da Computação. O projeto aproxima conceitos que costumam aparecer separados no estudo. É possível entender um intervalo, encontrá-lo no instrumento, ouvir seu efeito e usá-lo em um riff, melodia ou progressão.

### Funcionalidades

| Área | O que você pode fazer |
| --- | --- |
| Braço interativo | Localizar intervalos e notas por corda e casa. Ajustar a extensão do braço e escolher afinação predefinida ou personalizada, incluindo instrumentos de sete e oito cordas e orientação canhota. |
| Escalas, modos e lições | Buscar escalas por nome, família ou aplicação. Estudar os modos gregos em contextos paralelos e relativos. Praticar lições com exercícios transponíveis, ideias de composição e exemplos sonoros. |
| Comparação e climas | Comparar escalas por classes de altura e grafia, explorar diferenças no mapa cromático e no braço e ouvi-las com frases comparáveis. Usar climas subjetivos para chegar a escalas que merecem ser experimentadas. |
| Acordes e harmonia | Verificar a presença das notas de um acorde nas escalas. Gerar campos harmônicos, selecionar tríades ou acordes de sétima por algarismo romano e visualizar o papel de cada nota. O centro de teoria apresenta funções tonais, harmonia modal, as três formas da menor e exercícios com resposta revelável. |
| Escuta e criação | Ouvir notas, intervalos, escalas, arpejos, acordes em bloco, campos harmônicos e progressões educativas. Usar tempo, volume e parada para praticar escuta e desenvolver frases, riffs e melodias. |
| Preferências | Alternar entre inglês e português brasileiro, escolher notação internacional, latina ou combinada e retomar a configuração e as afinações salvas no navegador. |

### O LGF em números

| Catálogo | Quantidade |
| --- | ---: |
| Escalas registradas e lições individuais de escala | 18 de cada |
| Afinações predefinidas · modos gregos | 16 · 7 |
| Tipos de acorde no catálogo · coleções com campo harmônico | 14 · 11 |
| Exercícios de escala · exercícios de harmonia · progressões para estudo | 19 · 10 · 9 |
| Rotas validadas em produção, incluindo lições parametrizadas · idiomas | 33 · 2 |
| Testes automatizados aprovados | 183 |

As 33 rotas incluem sete lições acessíveis também pela navegação de modos. A contagem de exercícios usa os identificadores do catálogo. A contagem de lições de escala usa os 18 verbetes distintos.

## Capturas

![Explorador do braço no desktop, com Ré selecionado em Drop D](docs/screenshots/fretboard.webp)

*Braço em Drop D com Ré Eólio. O painel mostra o grau, a oitava, a corda e a casa da nota selecionada.*

<details>
<summary>Ver mais telas do aplicativo</summary>

| Captura | O que observar |
| --- | --- |
| [Explorador de escalas](docs/screenshots/scale-explorer.webp) | Busca, filtros e fórmulas do catálogo. |
| [Centro de modos gregos](docs/screenshots/greek-modes.webp) | Relações modais e contexto para estabelecer a tônica. |
| [Comparação de escalas](docs/screenshots/scale-comparison.webp) · [sobreposição](docs/screenshots/scale-overlay.webp) | Notas comuns e exclusivas, mapa e forma dos marcadores no braço. |
| [Explorador de climas](docs/screenshots/mood-explorer.webp) | Sugestões filtradas pelo clima sombrio. |
| [Notas do acorde na escala](docs/screenshots/chord-context.webp) | Análise de A7 em torno de Ré. |
| [Lição da menor harmônica](docs/screenshots/scale-lesson.webp) · [exercícios](docs/screenshots/guitar-exercises.webp) | Explicação, fórmulas e tarefas de guitarra. |
| [Campo harmônico](docs/screenshots/harmonic-explorer.webp) · [notas do acorde no braço](docs/screenshots/chord-tone-board.webp) | Si♭ em Ré Eólio. Ré é tônica da escala e terça maior do acorde. |
| [Teoria de acordes](docs/screenshots/chord-theory.webp) | Formação de acordes, funções tonais e práticas de escuta. |
| [Versão móvel](docs/screenshots/mobile.webp) | Campo harmônico de Ré Dórico em português. |

</details>

Veja os estados e as dimensões de cada imagem no [índice da galeria](docs/screenshots/README.md).

## Tecnologias e arquitetura

| Camada | Implementação |
| --- | --- |
| Frontend e rotas | React e React Router com navegação por fragmentos. |
| Linguagem e build | TypeScript estrito, Vite e Rolldown. |
| Estado | Zustand com validação ao atualizar ou recuperar as preferências do armazenamento local. |
| Teoria musical | Motor próprio de escalas, acordes, afinações e posições no braço, com Tonal para transpor grafias. |
| Áudio | Web Audio API, osciladores sintetizados e agendamento pelo relógio de áudio. |
| Interface | Tailwind CSS, componentes com Radix, ícones Lucide, SVG interativo e fontes empacotadas via Fontsource. |
| Testes | Vitest, Testing Library, jsdom e ESLint. |
| Internacionalização | Catálogos tipados e formatação de notas independente do idioma. |
| Hospedagem | Build estático com caminhos relativos. O Cloudflare Pages compila a partir do repositório privado no GitHub. |

~~~mermaid
flowchart LR
  UI["Rotas e controles"] --> Music["Motor de teoria musical"]
  UI <--> State["Preferências Zustand"]
  State <--> Storage["Armazenamento local"]
  Music --> SVG["Braço SVG compartilhado"]
  Music --> Steps["Passos musicais e lições transponíveis"]
  Steps --> Audio["Transporte Web Audio"]
  Audio --> UI
  Locale["Catálogos EN e PT-BR"] --> UI
  Locale --> SVG
~~~

O motor separa letra e acidente, classe de altura e oitava. Intervalos preservam o grau e a distância em semitons. Escalas e acordes reutilizam essas estruturas, e posições no braço são calculadas pela afinação de cada corda e pelo número da casa. As lições entregam alturas ao transporte, que agenda notas simultâneas e limpa a reprodução ao interromper ou sair. Veja a [visão geral da arquitetura](docs/ARCHITECTURE.md).

## Experimente o LGF

O site abre direto no navegador. No [braço interativo](https://learn-guitar-for-free.pages.dev/), selecione uma nota para ver seu grau e intervalo. Em [Comparar escalas](https://learn-guitar-for-free.pages.dev/#/compare), confronte duas escalas nota por nota. No [Explorador Harmônico](https://learn-guitar-for-free.pages.dev/#/harmony), escolha um acorde para ouvir e visualizar suas notas.

## Testes e qualidade

A suíte atual passou em **183 testes de 12 arquivos**. Os testes exercitam grafia enarmônica, intervalos, transposição, afinações, seleção no braço, comparação, harmonização, áudio, idiomas e recuperação de preferências. A integração contínua do Cloudflare Pages executa a checagem de tipos, o lint e os testes antes de gerar e publicar o build a partir da branch principal. A validação em produção cobriu **33 rotas** nos dois idiomas, em desktop e celular. [Qualidade e segurança](docs/QUALITY.md)

### Acessibilidade e uso

O braço pode ser operado com Tab, setas, Enter e Espaço. Os controles usam rótulos e foco visível, a leitura da seleção é anunciada e as sobreposições usam forma ou texto junto da cor. Em telas estreitas o braço rola dentro do painel. A reprodução mostra o que está soando e pode ser interrompida. Inglês, português, notação e orientação podem ser ajustados separadamente.

## Roadmap

| Estado | Escopo |
| --- | --- |
| Implementado | Braço, afinações, escalas, modos, lições, climas, comparação, notas do acorde, campo harmônico, teoria de acordes e áudio educativo. |
| Publicado | A demonstração estática roda no plano gratuito do Cloudflare Pages. O código-fonte permanece privado. |
| Próxima fase | Chord Explorer, tríades, inversões e CAGED, com foco em digitações tocáveis. |
| Planejado | Mais lições e treinos de escuta, arpejos, harmonização de melodias, progressões editáveis, composição, Artist Study, Tone Lab e melhorias contínuas de acessibilidade, responsividade e idiomas. |

O braço harmônico mostra posições disponíveis. A análise de cobertura considera um acorde por vez, e as progressões atuais são exemplos educativos transponíveis. Consulte o [roadmap completo](docs/ROADMAP.md).

## Feedback

Use as [issues do Showcase](https://github.com/GustavoNicoletti/learn-guitar-for-free-showcase/issues) para relatar um problema de navegação, sugerir uma correção de teoria musical ou comentar a experiência de uso. Quando possível, indique a rota, o idioma, o instrumento e a tônica relevantes.

## Autor

Desenvolvido por **Gustavo Nicoletti**, estudante de Ciência da Computação e guitarrista. [GitHub](https://github.com/GustavoNicoletti) · [LinkedIn](https://www.linkedin.com/in/gustavo-nicoletti/)

## Licença

A aplicação é gratuita. O código-fonte do LGF permanece privado e poderá ser disponibilizado futuramente. O projeto não adota licença open source. [Avisos de terceiros](https://learn-guitar-for-free.pages.dev/third-party/bundled-dependencies.md)

**O conhecimento musical deve ser gratuito.**

**Português** · [English](README.en.md)

# Avaliação de políticas periódicas de estoque (s, S) sob demanda incerta: simulação e otimização por busca em grade

Site bilíngue de apoio à monografia de Renan Habib Yassin Barbosa (Engenharia de Computação, Centro Universitário Ibmec, 2026). Reúne uma síntese do estudo, um painel interativo, um simulador animado e um resumo executivo.

O site complementa a monografia; o documento integral não está incluído neste repositório.

**Acesse online:** https://rbarbosarj.github.io/avaliacao-politicas-periodicas-estoque-s-s-pages/

| Painel interativo | Simulador animado |
|---|---|
| [![Captura do painel interativo](site/assets/preview-painel.png)](https://rbarbosarj.github.io/avaliacao-politicas-periodicas-estoque-s-s-pages/painel.html) | [![Captura do simulador animado](site/assets/preview-cockpit.png)](https://rbarbosarj.github.io/avaliacao-politicas-periodicas-estoque-s-s-pages/cockpit.html) |

## Resultado principal

No experimento principal (k = 10; 30 cenários de teste), a política calibrada (10, 30) apresentou custo médio de 43.606,53, ante 45.515,23 para a política de referência (15, 40). A economia pareada foi de 1.908,70 u.m. (4,19%; IC de 95%: 1.829,64 a 1.987,76), acompanhada por uma redução no atendimento médio, de 99,70% para 98,14%.

| Política | Custo médio (u.m.) | Economia pareada (IC 95%) | Atendimento médio | Vendas perdidas médias (un.) |
|---|---:|---:|---:|---:|
| Referência (15, 40) | 45.515,23 | n/a | 99,70% | 10,93 |
| Calibrada, grade original (10, 30) | 43.606,53 | 1.908,70 (4,19%) [1.829,64; 1.987,76] | 98,14% | 68,23 |
| Calibrada com atendimento ≥ 98% (15, 30) | 44.261,67 | 1.253,57 (2,75%) [1.206,87; 1.300,27] | 99,57% | 15,83 |
| Calibrada, grade fina (10, 23) | 43.145,33 | 2.369,90 (5,21%) [2.280,22; 2.459,58] | 97,32% | 98,57 |

Experimento principal: k = 10; 30 cenários de teste independentes da calibração. A economia corresponde à diferença pareada entre o custo da referência e o custo da política, com intervalo de confiança t de 95%.

## O que há neste repositório

| Caminho | Conteúdo |
|---|---|
| `site/index.html` | Página bilíngue com pergunta, objetivo, método, resultados, conclusão e escopo |
| `site/painel.html` | Painel interativo: referência × calibrada, Fronteira de Pareto, decomposição de custos e simulador de 365 períodos com as demandas oficiais |
| `site/cockpit.html` | Simulador animado período a período (t = 1 a 365) |
| `site/resumo-executivo.pdf` | Resumo executivo de 2 páginas |
| `site/assets/` | Figuras do estudo e capturas dos aplicativos |

As interfaces dos aplicativos estão disponíveis em português.

## Como usar

- **Online:** abra o endereço acima.
- **Offline:** em *Code > Download ZIP*, baixe e extraia o pacote; em seguida, abra `site/index.html` no navegador. Os aplicativos não fazem requisições externas.

## Escopo

O estudo é uma investigação experimental computacional com demanda sintética. Os parâmetros econômicos são hipóteses do modelo, não dados de uma empresa. A busca em grade identifica a melhor alternativa dentro da grade examinada; não demonstra ótimo global nem superioridade universal.

## Como citar

Use o botão *Cite this repository* do GitHub ou o arquivo [`CITATION.cff`](CITATION.cff).

## Licença

Os aplicativos (`site/painel.html` e `site/cockpit.html`) são distribuídos sob a licença MIT. Textos, tabelas, figuras e o PDF: todos os direitos reservados. Detalhes em [`LICENSE`](LICENSE) e [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

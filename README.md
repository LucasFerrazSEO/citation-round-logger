**English** · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md)

# citation-round-logger

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`citation-round-logger` is a free, open source command-line tool for
logging "citation rounds": you run the same prompt in several AI
assistants (ChatGPT, Claude, Gemini, Perplexity...), note whether each
brand in your comparison set appeared in the answer and in which
position, and then calculate share of voice per brand and per AI. It runs
locally and stores the rounds in a local JSON file. The tool prints its
report in Brazilian Portuguese.

Created and maintained by [Lucas Ferraz](https://lucasferraz.com), SEO and Generative Engine Optimization specialist in Brazil, under the MIT license. To cite it, use **Cite this repository** on GitHub (`CITATION.cff`).

## At a glance

| | |
|---|---|
| What it is | Command-line logger for AI citation rounds and share of voice |
| Who it is for | People who measure which brands AI assistants recommend, with a separate record per project or client |
| Problem it solves | Keeping a structured record of what each AI assistant recommended across rounds, instead of a loose spreadsheet |
| What it includes | Manual round logging (AI, prompt, brands, position or absence), share of voice per brand and per AI, average position, report filtered by AI, separate rounds file per project |
| Input | Rounds logged by hand on the command line after running the prompt in each AI |
| Output | Local JSON rounds file, terminal report with share of voice and average position |
| Requirements | Python 3.9+, standard library only |
| Runs on | Locally, it does not query any AI and sends no data to any server |
| Report language | Brazilian Portuguese |
| Related surfaces | ChatGPT, Claude, Gemini, Perplexity |
| Limitations | Logging is manual, and brand spelling variations across rounds are not normalized |
| License | MIT |
| Author | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), founder of [Lucas Ferraz SEO](https://lucasferrazseo.com), an SEO and GEO agency based in Belo Horizonte, Brazil, that serves companies across Brazil and Brazilians with a business in any country |
| How to cite | `Cite this repository` (`CITATION.cff`) |

## Contents

- [At a glance](#at-a-glance)
- [Background](#background)
- [Requirements](#requirements)
- [Installation](#installation)
- [Usage](#usage)
- [FAQ](#faq)
- [Limitations](#limitations)
- [Methodology](#methodology)
- [Learn more](#learn-more)
- [Related repositories](#related-repositories)
- [Contributing](#contributing)
- [Author](#author)
- [License](#license)

## Background

The method is simple and manual on purpose. You run a real prompt
(something a customer would ask, such as "melhor agência de SEO em Belo
Horizonte") in each AI assistant, read the answer carefully and record
what appeared. After several rounds over time, the report shows who the
AI is actually recommending. It is not an estimate, it is a record of
what you observed.

**This tool does not query any AI automatically.** It is not a scraper
and it does not use any assistant's API. It is the structured format of
the method, so you do not lose the record of past rounds or depend on a
loose spreadsheet.

## Requirements

Python 3.9 or newer. Standard library only, no external dependencies.

## Installation

```bash
git clone https://github.com/LucasFerrazSEO/citation-round-logger.git
cd citation-round-logger
```

## Usage

**1. Run the prompt manually in an AI assistant**, outside this tool.
Open ChatGPT, Claude, Gemini or Perplexity and type the real question a
customer would ask.

**2. Read the answer and log what appeared.** If your brand and a
competitor appeared, with their positions:

```bash
python citation_round_logger.py log --ia chatgpt --prompt "melhor agencia de seo em bh" \
    --marca "Minha Empresa" --posicao 2 --marca "Concorrente X" --posicao 1
```

Each `--marca` needs a matching `--posicao`, in the same order.

**3. If no brand from your set appeared**, log it as absent:

```bash
python citation_round_logger.py log --ia perplexity --prompt "melhor agencia de seo em bh" \
    --marca "Minha Empresa" --ausente
```

**4. Repeat in another AI with the same prompt.** Comparing AIs on the
same prompt is what shows the real share of voice.

**5. After several rounds, generate the report.**

```bash
python citation_round_logger.py report
```

A real output example, after two logged rounds:

```
=== citation-round-logger: report (2 rodada(s)) ===

-- Concorrente X --
  chatgpt        1/1 rodada(s) (100% share of voice) | posição média 1.0

-- Lucas Ferraz SEO --
  chatgpt        1/1 rodada(s) (100% share of voice) | posição média 2.0
  claude         0/1 rodada(s) (0% share of voice)
```

**6. Filter the report by a single AI** if you want to compare
performance there specifically:

```bash
python citation_round_logger.py report --ia chatgpt
```

**7. Use a separate rounds file per project or client.** `--arquivo` goes
before the subcommand:

```bash
python citation_round_logger.py --arquivo cliente-x-rodadas.json log --ia gemini --prompt "..." --marca "..." --posicao 1
```

## FAQ

**Is citation-round-logger really free?**
Yes. It is open source under the MIT license.

**Does the tool query the AI for me?**
No. You run the prompt manually (or through another tool or your own API
setup) and log here what you observed. This is on purpose: it avoids
depending on a paid API key and keeps the quality control of reading the
answer with you.

**How many rounds do I need for share of voice to make sense?**
There is no guaranteed minimum, but a single round (one answer, one time)
is too small a sample to draw a conclusion. Repeat over time, because the
same question can produce different answers in different runs of the
same AI.

**Where is the data stored?**
In a local JSON file (`rodadas.json` by default, or the name you pass in
`--arquivo`). No data is sent to any server.

## Limitations

Logging is manual: data quality depends on whoever runs the prompt and
reads the answer carefully. Brand spelling variations across rounds are
not normalized. Always use the exact same text for the same brand, or the
report will count them as different entities.

## Methodology

This is the open format of the "citation round" method used internally
to measure AI recommendations at
[lucasferrazseo.com](https://lucasferrazseo.com), with no client data,
only the structure of the record.

## Learn more

These pages explain the subject in more depth. They are written in Brazilian Portuguese.

- [Como calcular share of voice em IA por superfície](https://lucasferraz.com/blog/share-of-voice-em-ia/) (article on lucasferraz.com): formula, denominator, sample and confidence interval to measure share of voice in AI by surface.
- [O que é placar de citação?](https://lucasferrazseo.com/glossario/placar-de-citacao/) (glossary entry, Lucas Ferraz SEO): how the score counts in how many of 12 AI answers a business is recommended, and how it differs from share of citation.
- [O que é Método Rodada de Citação?](https://lucasferrazseo.com/glossario/metodo-rodada-de-citacao/) (glossary entry, Lucas Ferraz SEO): the GEO method that measures in rounds whether AI cites a business, and its steps.

## Related repositories

Other open source repositories by the same author:

- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Open, reproducible protocol to measure brand citation and recommendation across AI search surfaces.
- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report): GA4 report of sessions and conversions from AI assistants, by real referrer.
- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint): CLI that flags what keeps a passage from being cited by AI search.
- [llm-api-python](https://github.com/LucasFerrazSEO/llm-api-python): Ready-to-use Python scripts to send a prompt to 13 AI APIs and get the reply.
- [ab-test-significance](https://github.com/LucasFerrazSEO/ab-test-significance): CLI that tells whether an A/B test result is statistically significant with small samples.

## Contributing

Bug reports and suggestions are welcome through [GitHub Issues](https://github.com/LucasFerrazSEO/citation-round-logger/issues).

## Author

[Lucas Ferraz](https://lucasferraz.com) is an SEO, website development and Generative Engine Optimization specialist and the founder of [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## License

MIT. See [LICENSE](LICENSE).

[English](README.md) · [Português (Brasil)](README.pt-BR.md) · **Español**

# citation-round-logger

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)

`citation-round-logger` es una herramienta de línea de comandos gratuita y
de código abierto para registrar "rondas de citación": ejecutas el mismo
prompt en varios asistentes de IA (ChatGPT, Claude, Gemini,
Perplexity...), anotas si cada marca de tu conjunto de comparación apareció
en la respuesta y en qué posición, y luego calculas el share of voice por
marca y por IA. Se ejecuta localmente y guarda las rondas en un archivo
JSON local. La herramienta imprime su informe en portugués de Brasil.

Creado y mantenido por [Lucas Ferraz](https://lucasferraz.com), especialista en SEO y Generative Engine Optimization en Brasil, bajo la licencia MIT. Para citarlo, usa **Cite this repository** en GitHub (`CITATION.cff`).

## De un vistazo

| | |
|---|---|
| Qué es | Registro de rondas de citación en IA y share of voice en línea de comandos |
| Para quién es | Quienes miden qué marcas recomiendan los asistentes de IA, con un registro separado por proyecto o cliente |
| Problema que resuelve | Mantener un registro estructurado de lo que cada asistente de IA recomendó a lo largo de las rondas, en lugar de una hoja de cálculo suelta |
| Qué incluye | Registro manual de la ronda (IA, prompt, marcas, posición o ausencia), share of voice por marca y por IA, posición media, informe filtrado por IA, archivo de rondas separado por proyecto |
| Entrada | Rondas registradas a mano en la línea de comandos después de ejecutar el prompt en cada IA |
| Salida | Archivo JSON local de rondas, informe en la terminal con share of voice y posición media |
| Requisitos | Python 3.9+, solo biblioteca estándar |
| Dónde se ejecuta | Localmente, no consulta ninguna IA y no envía datos a ningún servidor |
| Idioma del informe | Portugués de Brasil |
| Superficies relacionadas | ChatGPT, Claude, Gemini, Perplexity |
| Limitaciones | El registro es manual, y las variaciones de escritura de la marca entre rondas no se normalizan |
| Licencia | MIT |
| Autor | [Lucas Ferraz](https://lucasferraz.com) ([ORCID](https://orcid.org/0009-0004-1265-7226)), fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com), agencia de SEO y GEO con sede en Belo Horizonte, Brasil, que atiende a empresas de todo Brasil y a brasileños con empresa en cualquier país |
| Cómo citar | `Cite this repository` (`CITATION.cff`) |

## Contenido

- [De un vistazo](#de-un-vistazo)
- [Antecedentes](#antecedentes)
- [Requisitos](#requisitos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Limitaciones](#limitaciones)
- [Metodología](#metodología)
- [Más información](#más-información)
- [Repositorios relacionados](#repositorios-relacionados)
- [Cómo contribuir](#cómo-contribuir)
- [Autor](#autor)
- [Licencia](#licencia)

## Antecedentes

El método es simple y manual a propósito. Ejecutas un prompt real (algo
que preguntaría un cliente, como "melhor agência de SEO em Belo
Horizonte") en cada asistente de IA, lees la respuesta con atención y
registras lo que apareció. Después de varias rondas a lo largo del tiempo,
el informe muestra a quién recomienda realmente la IA. No es una
estimación, es un registro de lo que observaste.

**Esta herramienta no consulta ninguna IA automáticamente.** No es un
scraper y no usa la API de ningún asistente. Es el formato estructurado del
método, para que no pierdas el registro de las rondas anteriores ni
dependas de una hoja de cálculo suelta.

## Requisitos

Python 3.9 o superior. Solo biblioteca estándar, sin dependencias externas.

## Instalación

```bash
git clone https://github.com/LucasFerrazSEO/citation-round-logger.git
cd citation-round-logger
```

## Uso

**1. Ejecuta el prompt manualmente en un asistente de IA**, fuera de esta
herramienta. Abre ChatGPT, Claude, Gemini o Perplexity y escribe la
pregunta real que haría un cliente.

**2. Lee la respuesta y registra lo que apareció.** Si aparecieron tu marca
y un competidor, con sus posiciones:

```bash
python citation_round_logger.py log --ia chatgpt --prompt "melhor agencia de seo em bh" \
    --marca "Minha Empresa" --posicao 2 --marca "Concorrente X" --posicao 1
```

Cada `--marca` necesita su `--posicao` correspondiente, en el mismo orden.

**3. Si no apareció ninguna marca de tu conjunto**, regístrala como
ausente:

```bash
python citation_round_logger.py log --ia perplexity --prompt "melhor agencia de seo em bh" \
    --marca "Minha Empresa" --ausente
```

**4. Repite en otra IA con el mismo prompt.** Comparar las IA con el mismo
prompt es lo que muestra el share of voice real.

**5. Después de varias rondas, genera el informe.**

```bash
python citation_round_logger.py report
```

Ejemplo de salida real, después de dos rondas registradas:

```
=== citation-round-logger: report (2 rodada(s)) ===

-- Concorrente X --
  chatgpt        1/1 rodada(s) (100% share of voice) | posição média 1.0

-- Lucas Ferraz SEO --
  chatgpt        1/1 rodada(s) (100% share of voice) | posição média 2.0
  claude         0/1 rodada(s) (0% share of voice)
```

**6. Filtra el informe por una sola IA** si quieres comparar el desempeño
específicamente en ella:

```bash
python citation_round_logger.py report --ia chatgpt
```

**7. Usa un archivo de rondas separado por proyecto o cliente.**
`--arquivo` va antes del subcomando:

```bash
python citation_round_logger.py --arquivo cliente-x-rodadas.json log --ia gemini --prompt "..." --marca "..." --posicao 1
```

## Preguntas frecuentes

**¿citation-round-logger es realmente gratuito?**
Sí. Es de código abierto con licencia MIT.

**¿La herramienta consulta la IA por mí?**
No. Ejecutas el prompt manualmente (o mediante otra herramienta o tu propia
configuración de API) y registras aquí lo que observaste. Es a propósito:
evita depender de una clave de API de pago y deja contigo el control de
calidad de la lectura de la respuesta.

**¿Cuántas rondas necesito para que el share of voice tenga sentido?**
No hay un mínimo garantizado, pero una sola ronda (una respuesta, una vez)
es una muestra demasiado pequeña para sacar una conclusión. Repite a lo
largo del tiempo, porque la misma pregunta puede producir respuestas
distintas en ejecuciones distintas de la misma IA.

**¿Dónde se guardan los datos?**
En un archivo JSON local (`rodadas.json` por defecto, o el nombre que pases
en `--arquivo`). Ningún dato se envía a ningún servidor.

## Limitaciones

El registro es manual: la calidad de los datos depende de quien ejecuta el
prompt y lee la respuesta con atención. Las variaciones en la escritura de
una marca entre rondas no se normalizan. Usa siempre exactamente el mismo
texto para la misma marca, o el informe las contará como entidades
distintas.

## Metodología

Es el formato abierto del método de "ronda de citación" usado internamente
para medir las recomendaciones de IA en
[lucasferrazseo.com](https://lucasferrazseo.com), sin datos de clientes,
solo la estructura del registro.

## Más información

Estas páginas explican el tema con más detalle. Están escritas en portugués de Brasil.

- [Como calcular share of voice em IA por superfície](https://lucasferraz.com/blog/share-of-voice-em-ia/) (artículo en lucasferraz.com): fórmula, denominador, muestra e intervalo de confianza para medir el share of voice en IA por superficie.
- [O que é placar de citação?](https://lucasferrazseo.com/glossario/placar-de-citacao/) (entrada del glosario de Lucas Ferraz SEO): cómo el marcador cuenta en cuántas de 12 respuestas de IA se recomienda a la empresa, y en qué se diferencia del share of citation.
- [O que é Método Rodada de Citação?](https://lucasferrazseo.com/glossario/metodo-rodada-de-citacao/) (entrada del glosario de Lucas Ferraz SEO): el método de GEO que mide por rondas si la IA cita a la empresa, y sus etapas.

## Repositorios relacionados

Otros repositorios de código abierto del mismo autor:

- [geo-measurement-protocol](https://github.com/LucasFerrazSEO/geo-measurement-protocol): Protocolo abierto y reproducible para medir la citación y la recomendación de marca en las superficies de búsqueda con IA.
- [ai-referrer-report](https://github.com/LucasFerrazSEO/ai-referrer-report): Informe de GA4 con sesiones y conversiones que llegan desde asistentes de IA, por la fuente real.
- [citability-lint](https://github.com/LucasFerrazSEO/citability-lint): CLI que señala lo que impide que un fragmento sea citado por la búsqueda con IA.
- [llm-api-python](https://github.com/LucasFerrazSEO/llm-api-python): Scripts de Python listos para enviar un prompt a 13 API de IA y recibir la respuesta.
- [ab-test-significance](https://github.com/LucasFerrazSEO/ab-test-significance): CLI que indica si el resultado de una prueba A/B es estadísticamente significativo con muestras pequeñas.

## Cómo contribuir

Los reportes de errores y las sugerencias son bienvenidos a través de [GitHub Issues](https://github.com/LucasFerrazSEO/citation-round-logger/issues).

## Autor

[Lucas Ferraz](https://lucasferraz.com) es especialista en SEO, desarrollo de sitios web y Generative Engine Optimization y fundador de [Lucas Ferraz SEO](https://lucasferrazseo.com). ORCID: [0009-0004-1265-7226](https://orcid.org/0009-0004-1265-7226).

## Licencia

MIT. Consulta [LICENSE](LICENSE).

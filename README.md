# 🏆🎙️ Campeão 2026 — Podcast gerado por IAs

> Projeto do desafio **"Podcast gerado por IAs"** da [DIO](https://www.dio.me), baseado no repositório do expert [felipeAguiarCode/prompts-for-podcast-generate-by-ia](https://github.com/felipeAguiarCode/prompts-for-podcast-generate-by-ia).

**Campeão 2026** é um podcast sobre a Copa do Mundo de 2026 — a maior de todos os tempos — criado 100% com auxílio de Inteligência Artificial: do nome ao roteiro, da capa à voz do apresentador.

---

## 💻 Tecnologias e IAs utilizadas

| Etapa | Ferramenta | Uso |
|---|---|---|
| Nome e identidade do podcast | LLM (ChatGPT / Claude) | Brainstorm de nomes com prompt de persona |
| Roteiro do episódio | LLM (ChatGPT / Claude) | Geração do roteiro com marcações de trilha |
| Voz do apresentador | Síntese de voz TTS pt-BR (Microsoft Daniel) | Conversão do roteiro em áudio |
| Capa do podcast | IA generativa (arte vetorial SVG) | Identidade visual do episódio |

> 💡 Os mesmos prompts funcionam em ferramentas como **ElevenLabs** (voz) e **MidJourney** (capa) — documentei tudo em [prompts/podcast.md](prompts/podcast.md) para que qualquer pessoa possa reproduzir o processo.

## 📂 Estrutura do repositório

```
├── prompts/
│   └── podcast.md              # Todos os prompts utilizados, etapa por etapa
├── output/
│   └── roteiro-episodio-01.md  # Roteiro gerado pela IA
├── assets/
│   ├── capa-campeao-2026.svg   # Capa do podcast
│   └── audio/
│       └── campeao-2026-ep01.wav  # 🎧 Episódio 01 — áudio final
└── README.md
```

## 🚀 Como foi feito (passo a passo)

1. **Definição do nicho**: futebol ⚽ + Copa do Mundo de 2026;
2. **Nome do podcast**: gerado por IA com prompt de brainstorm → **Campeão 2026**;
3. **Roteiro**: gerado por IA com prompt estruturado (abertura, bloco de conteúdo e encerramento, com marcações de vinheta);
4. **Áudio**: roteiro narrado por voz sintética em português do Brasil;
5. **Versionamento**: tudo publicado neste repositório no GitHub.

## 🎧 Episódio 01 — "A maior Copa de todos os tempos"

Por que a Copa de 2026 vai ser diferente de tudo que você já viu: 3 países-sede, 48 seleções, 104 jogos — e a missão do Brasil rumo ao hexa.

▶️ Áudio: [assets/audio/campeao-2026-ep01.wav](assets/audio/campeao-2026-ep01.wav)
📄 Roteiro: [output/roteiro-episodio-01.md](output/roteiro-episodio-01.md)

## ✅ Checklist do desafio

- [x] Repositório criado no GitHub
- [x] Prompts utilizados documentados
- [x] Áudio do podcast salvo no repositório
- [x] Roteiro do episódio versionado

---

Feito com 💛💚 por [neurivansilva](https://github.com/neurivansilva) — rumo ao hexa! 🇧🇷

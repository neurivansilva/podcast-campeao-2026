# 🧠 Prompts utilizados na criação do podcast

Todos os prompts abaixo seguem a estrutura aprendida no curso: **persona + intenção clara + contexto + restrições**.

---

## 🎙️ Etapa 1 — Nome do podcast

**Ferramenta:** ChatGPT / Claude

> Você é um especialista em naming e branding de podcasts. Quero que você gere 5 sugestões de nomes criativos para um podcast sobre a Copa do Mundo de 2026, voltado para torcedores brasileiros. O nome deve ser curto e impactante, remeter à conquista do título mundial e funcionar bem como marca (fácil de falar e de lembrar). Evite termos em inglês e nomes que já existam em podcasts famosos de futebol. Apresente os nomes em uma lista com uma breve justificativa para cada um.

✅ **Resultado escolhido:** `Campeão 2026`

---

## 📜 Etapa 2 — Roteiro do episódio

**Ferramenta:** ChatGPT / Claude

> Você é um roteirista de podcasts esportivos. Escreva um roteiro para o primeiro episódio do podcast "Campeão 2026", sobre a Copa do Mundo de 2026. O apresentador se chama Dani e é uma inteligência artificial boleira e bem-humorada. O episódio deve explicar por que a Copa de 2026 será a maior da história (três países-sede: Estados Unidos, México e Canadá; 48 seleções; 104 jogos) e terminar falando da busca do Brasil pelo hexacampeonato. Use linguagem descontraída de torcedor brasileiro, frases curtas próprias para narração em voz alta e no máximo 200 palavras de fala. Inclua marcações [VINHETA DE ABERTURA] e [VINHETA DE ENCERRAMENTO] nos pontos de inserção de trilha sonora. Não use termos técnicos nem palavras em inglês.

✅ **Resultado:** [output/roteiro-episodio-01.md](../output/roteiro-episodio-01.md)

---

## 🔊 Etapa 3 — Voz do apresentador (TTS)

**Ferramenta:** ElevenLabs (ou qualquer TTS pt-BR — neste projeto usei a voz Microsoft Daniel, nativa do Windows)

> Narre o texto do roteiro com voz masculina jovem em português do Brasil, tom animado de locutor esportivo, ritmo levemente acelerado nas frases de empolgação e pausa breve após cada pergunta retórica. Ignore as marcações entre colchetes — elas indicam apenas os pontos de vinheta.

✅ **Resultado:** [assets/audio/campeao-2026-ep01.wav](../assets/audio/campeao-2026-ep01.wav)

---

## 🎨 Etapa 4 — Capa do podcast

**Ferramenta:** MidJourney / IA generativa (neste projeto, arte vetorial SVG gerada por IA)

> Crie uma capa quadrada para o podcast "Campeão 2026". Elementos: uma taça dourada de campeão mundial em destaque no centro, fundo em verde e amarelo remetendo ao Brasil, o nome "CAMPEÃO 2026" em tipografia forte e esportiva, e um microfone integrado à composição para comunicar que é um podcast. Estilo: flat design, alto contraste, legível em tamanho pequeno de miniatura.

✅ **Resultado:** [assets/capa-campeao-2026.svg](../assets/capa-campeao-2026.svg)

---

## 💡 O que aprendi

- **Persona** no início do prompt melhora muito a qualidade da resposta;
- **Restrições** (limite de palavras, o que evitar) deixam o resultado pronto para uso, sem retrabalho;
- Marcações como `[VINHETA]` no próprio roteiro facilitam a edição do áudio depois;
- Um bom processo de prompts é **reprodutível**: qualquer pessoa consegue gerar um novo episódio seguindo estas etapas.

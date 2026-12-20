# Changelog — Dublagem PT-BR: The Walking Dead (Telltale Definitive Series)

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/) · versionamento `MAJOR.MINOR.PATCH` (v0.x = demos/episódios em desenvolvimento).

## [v0.1.0] — 19/12/2026 — DEMO: Episódio 101 "Um Novo Dia"

### Adicionado
- Primeira demo pública: dublagem completa em PT-BR do Episódio 1 da 1ª temporada (2.703 falas).
- Elenco de 27 vozes para 26 personagens + rádio/secretária/figurantes, com direções de voz específicas.
- Pipeline de dublagem por IA: geração (Fish Audio S3 Pro), pós-processamento (encaixe de duração, volume, normalização), QA automático por ASR (faster-whisper), encode FSB5 e montagem do archive `.ttarch2`.
- Legendas oficiais em PT-BR preservadas (apenas o áudio de voz foi substituído).

### Conhecido / limitações
- 252 arquivos permanecem em inglês por não terem fala PT correspondente no jogo (160) ou serem efeitos/grunhidos não-diálogo (92).
- Vozes 100% sintéticas (IA) — podem existir pequenas diferenças de entonação ou pronúncia de nomes próprios.
- Em ~15 falas curtas o texto falado foi adaptado levemente pra caber no tempo/soar natural; a legenda oficial não muda.
- Compatível apenas com a versão PC/Steam do Definitive Series.

### Correções
- (nenhuma — primeiro lançamento)

---

## Próximos passos (roadmap)

- **v0.1.x** — correções pontuais do Ep 101 conforme feedback da comunidade (falas/vozes específicas).
- **v0.2.0** — Episódio 102 "Grito de Socorro" (demo).
- **v1.0.0** — 1ª temporada completa (6 episódios), se o projeto continuar.

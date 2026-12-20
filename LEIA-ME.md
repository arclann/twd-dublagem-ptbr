# The Walking Dead: The Telltale Definitive Series — Dublagem PT-BR (projeto de fã)

## DEMO — Episódio 101: "Um Novo Dia" (A New Day) · v0.1.0

O que é: dublagem **não oficial** em português brasileiro, feita com **vozes sintéticas de IA**, para o Episódio 1 da 1ª temporada de *The Walking Dead: The Telltale Definitive Series* (PC/Steam). O jogo nunca teve dublagem em PT-BR (só legendas) — este projeto de fã nasceu pra mudar isso.

> Projeto de fã, sem fins comerciais, sem nenhuma afiliação com a Telltale, a Skybound ou os dubladores originais.

---

## Requisitos

- *The Walking Dead: The Telltale Definitive Series* no PC (Windows/Steam). Não funciona em console.
- Espaço em disco: ~90 MB para o arquivo do mod (+ backup do original, que já está no seu jogo).

## Como instalar (passo a passo)

1. **Feche o jogo.**
2. Ache a pasta do jogo: no Steam, clique com o botão direito em *The Walking Dead: The Telltale Definitive Series* → **Gerenciar** → **Procurar arquivos locais**. Depois abra a pasta **`Archives`**.
3. **Faça backup do arquivo original**: copie `WDC_pc_WalkingDead101_voice.ttarch2` para uma pasta sua (ou renomeie para `WDC_pc_WalkingDead101_voice.ORIGINAL.ttarch2`).
4. Copie o `WDC_pc_WalkingDead101_voice.ttarch2` que veio neste zip para dentro de **`Archives`**, **substituindo** o original.
5. Abra o jogo e inicie o **Episódio 1 da 1ª temporada ("Um Novo Dia")**. Pronto! 🎉

## Como desinstalar (voltar ao original)

- Apague o arquivo modificado em `Archives` e renomeie o backup de volta para `WDC_pc_WalkingDead101_voice.ttarch2`
- **ou**, no Steam: botão direito no jogo → **Propriedades** → **Arquivos instalados** → **Verificar integridade dos arquivos do jogo**.

## O que está dublado nesta demo

- **2.703 falas dubladas** — todas as falas do episódio que têm texto em português (100% do que o jogo fala no episódio).
- **252 arquivos continuam com o áudio original em inglês**: 160 linhas que não têm fala em PT oficial (anotações de roteiro/textos que não são falados, como no jogo) + ~92 arquivos de efeitos e grunhidos não-diálogo (`nv_*`).
- **Legendas:** não foram alteradas — o jogo continua mostrando as legendas oficiais em PT-BR. Em ~15 falas bem curtas o texto falado foi levemente adaptado pra soar natural e caber no tempo (ex.: "Meu nome é Chet." no lugar de "Sou o Chet."); a legenda continua a oficial.
- Duração/volume de cada fala foram ajustados pra caber no espaço da fala original e no volume do jogo.

## Elenco principal (vozes de IA — Fish Audio)

| Personagem | Voz base (modelo da comunidade) |
|---|---|
| Lee | Kratos (Ramon Bomfim) |
| Clementine | Lola Bunny PT-BR (Raissa Bueno) |
| Kenny | Arthur Morgan + direção (caipira, fanho, agudo) |
| Duck | SIMBA + direção (menino caipira, fanho) |
| Katjaa | senhora 50+ + direção (mãe, madura, materna) |
| Glenn | Homem-Aranha Espetacular 2 + direção (sotaque asiático) |
| Carley | Katherine Pierce + direção (jornalista, rouca) |
| Doug | Peter Parker + direção (nerd, tímido) |
| Lilly | Feiticeira Escarlate |
| Larry | Rambo + direção (rabugento, grave) |
| Shawn | Seishiro Nagi + direção (caipira marcante) |
| Hershel | Walter White + direção (fazendeiro idoso, sábio) |
| Cop | Seu Madruga + direção (policial falador) |
| Mitchell | Negan + direção (policial durão) |
| Chet | Olaf + direção (jovem trabalhador rural) |
| Motel Girl | Ellie Williams PT-BR |
| Diana (mãe da Clem) | Simple - mulher de 30 anos |
| Andy / Mark / Bandit / Ben / David | Dante (DMC) / Toretto / Denji / Subaru / Capitão Nascimento (+ direções) |
| Rádio, secretária eletrônica, Woman | William Bonner, Voz de Rádio Operador, Voz de Operador de Rádio, Voz Robótica Oficial, Hinata |

## Versão

- **v0.1.0** (19/12/2026) — primeiro lançamento (demo): Ep 101 completo.
- Veja `CHANGELOG.md` para o histórico.

## Avisos importantes

- Este é um **projeto de fã, não oficial e sem fins comerciais**. Não venda e não redistribua como se fosse oficial.
- As vozes são **geradas por IA** (Fish Audio S3 Pro) a partir de modelos de voz da comunidade, algumas delas inspiradas em dubladores brasileiros. Os dubladores originais não participaram deste projeto e não o endossam.
- *The Walking Dead* e tudo relacionado pertencem à Telltale e à Skybound. Se você é detentor de direitos e quiser que algo seja removido, entre em contato pelo canal do projeto.
- Encontrou algum bug, fala estranha ou voz que não combinou? Manda pra gente no canal/fórum do projeto — correções saem nas próximas versões.

## Créditos

- Projeto, direção de vozes e montagem: **Victor**
- Síntese de voz: Fish Audio (S3 Pro) · QA por reconhecimento de fala: faster-whisper · Pipeline de montagem: FSBank + vgmstream + ttarchext (ferramentas próprias do projeto)

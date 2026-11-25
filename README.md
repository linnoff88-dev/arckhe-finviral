# finviral

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![finviral ê¢â¬â Radar Financeiro](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O finviral êÂ© um sistema que faz, sozinho, vêÂ­deos curtos (9:16) sobre o que os maiores influenciadores de finanêÂ§as do Brasil disseram nos vêÂ­deos deles. Ele assiste aos vêÂ­deos do YouTube por transcriêÂ§êÂ£o, separa os nêÂºmeros, os fatos e as polêÂªmicas, e monta um vêÂ­deo com nêÂºmeros grandes animados, a fonte de cada dado na tela e o Nei comentando (avatar). Serve para quem quer acompanhar o mercado em um minuto, sem recomendaêÂ§êÂ£o de investimento. Roda num computador com GPU, com a assinatura do Claude Code e do HeyGen.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/

## Como funciona

1. **Coleta:** lista os vêÂ­deos dos canais de `canais.json` (sêÂ³ metadados, yt-dlp), baixa o êÂ¡udio e transcreve localmente (ARCKHêvox, Whisper large-v3).
2. **Roteiro:** o `claude -p` (assinatura, sem API) lêÂª as transcriêÂ§êÂµes e grava trêÂªs arquivos:
   - `base.md`: cada nêÂºmero, quem disse, o vêÂ­deo e o trecho literal;
   - `roteiro.json`: falas e visuais;
   - `legenda.txt`: o texto para aprovaêÂ§êÂ£o.
3. **ConferêÂªncia (`auto/checar.py`):** confere se cada trecho do `base.md` estêÂ¡ de fato na transcriêÂ§êÂ£o. TambêÂ©m confere se os nêÂºmeros da fala estêÂ£o por extenso, se as imagens existem, se o CTA estêÂ¡ presente e se aparece "nêÂ£o êÂ© recomendaêÂ§êÂ£o". Se reprovar, o roteiro volta uma vez para correêÂ§êÂ£o. Se reprovar de novo, o vêÂ­deo nêÂ£o êÂ© feito.
4. **Avatar:** o HeyGen gera o avatar do Nei pelo estêÂºdio (assinatura, sem API de geraêÂ§êÂ£o).
   - O `motor/retempo.py` alinha a arte êÂ  fala do avatar.
   - Se o HeyGen falhar, sai a versêÂ£o com a foto e a voz do Nei (Chatterbox).
5. **VêÂ­deo:**
   - O `motor/palco.html` êÂ© renderizado quadro a quadro pelo Playwright, com contadores, grêÂ¡fico, carimbo de polêÂªmica, legenda palavra a palavra e fonte em toda cena.
   - O avatar fica no canto, com trilha.
6. **PublicaêÂ§êÂ£o:** o vêÂ­deo êÂ© publicado no YouTube Radar Viral (lives24) pelo `yt-pubx` (`auto/publicar.sh`) e vai sempre ao bot v3 no Telegram, com o link. Se o avatar falhar, a versêÂ£o com foto sêÂ³ vai ao bot.
7. **SêÂ¡bado e domingo ê¢â¬â o longo 16:9:** depois do curto, sai "A semana explicada" (5 a 7 min, um capêÂ­tulo por influenciador), com as cenas animadas do explicavideo v2 e peêÂ§as de finanêÂ§as (`motor/longo.html`, `auto/roteiro-longo.md`, `auto/checar.py --longo`, `auto/longo.sh`). O curto avisa no fim que a explicaêÂ§êÂ£o completa estêÂ¡ no ARCKHê TIA.

## Agenda (systemd, usuêÂ¡rio)

| Quando | Rodada | O que sai |
|---|---|---|
| Segunda a sexta, 02:00 | `diario` | 40ê¢â¬â60 s com o que eles publicaram ontem e anteontem |
| SêÂ¡bado, 02:00 | `semanal` | 90 s a 2 min: balanêÂ§o da semana + longo 16:9 "A semana explicada" (5ê¢â¬â7 min) |
| Domingo, 02:00 | `domingo` | ~90 s: o que eles esperam para a semana que vem + longo 16:9 explicado |

O bot v3 sempre recebe uma de trêÂªs coisas: o vêÂ­deo (com o link do lives24), "sem pauta" (dia fraco nêÂ£o vira vêÂ­deo) ou "falhou em X".

```bash
cp systemd/finviral-* ~/.config/systemd/user/ && systemctl --user daemon-reload
systemctl --user enable --now finviral-diario.timer finviral-semanal.timer finviral-domingo.timer
systemctl --user list-timers 'finviral-*'
```

## Avulso (fora da agenda)

```bash
auto/rodar.sh diario 2026-10-09          # rodada de um dia especêÂ­fico
SEM_AVATAR=1 SEM_BOT=1 auto/rodar.sh semanal   # teste: sem HeyGen e sem enviar
echo "2026-10-17 diario" >> auto/pular.txt     # pular uma rodada
```

Para uma ediêÂ§êÂ£o feita êÂ  mêÂ£o (como `edicoes/2026-10-09-semana`):

```bash
E=edicoes/<data>-<slug>
python3 motor/narrar.py $E 1.12 && python3 motor/gerar_cena.py $E && motor/montar.sh $E $E/video.mp4   # voz do Nei + foto
motor/avatar_heygen.sh $E FINVIRAL-<titulo> && python3 motor/gerar_cena.py $E --avatar && motor/compor_avatar.sh $E $E/video.mp4   # avatar
```

## Influenciadores

A lista fica em `canais.json`, com `"ativo": false` para pausar. Hoje êÂ© o Top 10 do ranking Anbima FInfluence (10êÂª ediêÂ§êÂ£o): Bruno Perini, Economista Sincero, Ricardo Amorim, O Primo Rico, Hermann Greb, CafêÂ© com Ferri, Pablo Spyer, Primo Pobre, Nathalia Arcuri (Me Poupe!) e Tiago Reis.

Se aparecer em destaque outro nome consolidado e confiêÂ¡vel, o sistema sugere a inclusêÂ£o na mensagem do bot. Nome emergente nunca entra, e a inclusêÂ£o sêÂ³ acontece com o ok do Nei.

## Regras de cada vêÂ­deo

- Quadro 0 cheio: data dd/mm/aaaa e o nêÂºmero mais forte.
- SêÂ³ entra nêÂºmero que estêÂ¡ na transcriêÂ§êÂ£o, com a fonte (canal, data, têÂ­tulo) na tela. NêÂ£o êÂ© recomendaêÂ§êÂ£o de investimento.
- EleiêÂ§êÂ£o e polêÂ­tica: o vêÂ­deo relata o que cada um disse, sempre atribuêÂ­do, sem tomar lado.
- Fala no tom do Nei, tratando por "vocêÂª", com nêÂºmeros e anos por extenso.
- Fim: gancho de comentêÂ¡rio e CTA de gestêÂ£o de agentes de IA no ARCKHê AI.
- HeyGen sêÂ³ pelo estêÂºdio da assinatura. A oferta de troca de plano êÂ© sempre recusada.

## Requisitos

- yt-dlp
- ARCKHêvox (`~/projetos/ARCKHêvox`)
- cardshorts (voz Chatterbox `nei`)
- Node com Playwright (`motor/node_modules` ê¢â â link para o do eventosextremospub)
- ffmpeg
- `claude` (Claude Code logado na assinatura)
- Xvfb `:99` e o perfil do HeyGen do explicavideos
- bot v3 (`refazvideo/ferramentas/enviar_bot_v3.mjs`)

LicenêÂ§a MIT. O conteêÂºdo citado pertence aos canais de origem, sempre creditados na tela.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>
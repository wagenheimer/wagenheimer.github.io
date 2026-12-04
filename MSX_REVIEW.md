# Revisão dos projetos MSX — King's Valley I, King's Valley II e MsxAudio/MSXScope

Revisão feita em 04/12/2026 sobre o `main` local de cada repositório e o estado público no GitHub, no
NuGet, em msx.wagenheimer.com e no blog wagenheimer.com. Cada item diz **repositório → arquivo → mudança**.

Resumo rápido: os três estão em ótima forma. O CI está verde nos três, nenhum tem issue ou PR aberta, os
READMEs têm a voz certa (o "Why I built it" de cada um está ótimo) e os sites e o blog se ligam bem. Os
problemas reais são poucos e concretos. O pior: a primeira coisa que o README do MsxAudio manda fazer é
`dotnet add package`, e esses pacotes não existem no NuGet.

---

## Situação em 04/12/2026, depois das correções (tudo commitado e enviado, CI verde nos cinco repos)

| Item | Situação |
| --- | --- |
| 1. NuGet do MsxAudio | **Feito.** `Wagenheimer.MsxAudio` e `Wagenheimer.MsxAudio.MonoGame` 1.3.1 no nuget.org, publicados por **trusted publishing** (OIDC, sem chave guardada). O `release.yml` compila e depois empacota com `--no-build` (o SDK 11 dava NU5026) e aceita `nuget_tag` num disparo manual para republicar uma tag. Os READMEs mostram `dotnet add package`. |
| 2. KV2 1.1.3 | **Feito.** Tag `v1.1.3` enviada e release publicada pelo workflow. |
| 3. Release do KV1 | **Feito.** `v0.2.0` (pré-release, 4 pacotes) com o MsxGraphics compartilhado e o relatório de extração. Uma release estável espera a campanha jogável de ponta a ponta. |
| 4. Nomes MsxAudio/MSXScope | **Feito** nos READMEs ("MsxAudio / MSXScope", com o papel de cada nome). |
| 5. Código duplicado | **Feito.** Novo repo [MsxGraphics](https://github.com/wagenheimer/MsxGraphics) (histórico preservado, v1.0.0, 31 testes, README EN/PT). KV1 e KV2 usam `lib/MsxGraphics` como submódulo; a cópia do `Tms9918.cs` e o leitor de disco do KV1 saíram. |
| 6. Caminho `K:\` no KV2 | **Feito.** Agora é `-p:MsxDependenciesRoot=...` (padrão: a pasta acima do repo). Quem compila com `UseExternalMsxDependencies=true` fora dessa estrutura passa o caminho. |
| 7. Posts PT → sites EN | **Feito.** Os 4 posts em PT apontam para `/pt/`. |
| 8. Sites não se ligam | **Feito.** Rodapés EN/PT dos três sites linkam os outros dois. |
| 9. READMEs só em inglês | **Feito.** `README.pt-BR.md` nos três (e no MsxGraphics), com link no topo do README em inglês. |
| 10. CONTRIBUTING e issue forms | **Feito** nos três (e no MsxGraphics, sem o form de ROM). |
| 11. Discussions | **Feito** no KV1 e no MsxAudio. |
| 12. Social preview | **Feito.** Imagem própria (1280×640) nos 5 repos MSX e em mais 17 repos (Unity, MonoGame, MAUI, resx-lint, seo-forge), conferida pelo GraphQL (`usesCustomOpenGraphImage`). As mesmas imagens viraram a capa de cada projeto na página Open Source do wagenheimer.com. Arquivos em `K:/tmp/social-preview/`. |
| 13. Topics | **Feito.** |
| 14. Repo do hub | **Feito.** Wiki desligada, topics `msx`, `retro-gaming`, `kings-valley`. |
| 15. Docs internos | **Feito em parte.** Planos foram para `docs/dev/`. `EXTRACTION_HANDOFF.md`, `AGENTS.md` e `opencode.json` ficaram onde estão porque são referenciados ou usados por ferramentas. |
| 16. Perfil do KV1 | **Feito.** `gameId`, `variant`, `profileId` e `profileVersion` entraram. |
| 17. Testes | **O item estava errado.** O `KingsValley.Core.Tests` já testa o Engine (26 arquivos usam `KingsValley.Engine.Extraction`: relatório, pasta de ROMs, cartuchos aceitos, segurança da extração…). O MsxGraphics tem 31 testes próprios e o KV1 tem 146. Não há lacuna a cobrir. |
| 18. Post "I learned to read" | **Feito** em EN e PT: seção nova com os três sites dos projetos e o hub. |
| 19. TODO/FIXME | Nada a fazer. |

---

## Primeira rodada de correções (depois commitada)

| Repo | Arquivo | O que mudou |
| --- | --- | --- |
| kings-valley-2 | `README.md` (Build from source) | `cd KingsValley2` → `cd kings-valley-2`. O `git clone` cria a pasta `kings-valley-2`; quem copiava os comandos parava no 2º passo. |
| MsxAudio | `README.md` (Versioning) | "`Wagenheimer.MsxAudio` is at 1.1.0" → **1.3.0** (é o que está nos dois `.csproj` e na tag `v1.3.0`). |
| MsxAudio | `README.md` (Tests) | "94 tests" → "167 tests; 2 need a local cartridge and are skipped without one" (rodei `dotnet test MsxAudio.slnx`: 165 aprovados, 2 ignorados). |
| MsxAudio | `README.md` (MSXMusic, the shared folder) | Saiu "the bundled King's Valley II profile identifies **MSX1 only**". Hoje `profiles/` tem MSX1, MSX1 slot-2, MSX2 SCC, MSX2 slot-2 e MSX2 Edit Contest. |
| MsxAudio | `CHANGELOG.md` | Entrou a seção **[1.3.0] - 2026-11-26**, que faltava. O texto veio das notas da release `v1.3.0` no GitHub. |

As cópias de `lib/MsxAudio/README.md` dentro de KV1 e KV2 são o submódulo fixado na v1.3.0 e vão se
atualizar sozinhas quando o submódulo for atualizado. Não mexi nelas.

---

## ALTA prioridade

### 1. MsxAudio: os pacotes NuGet não existem
- **Onde:** `README.md` (linhas 18–31: dois badges de NuGet, um badge de downloads e os dois `dotnet add package`),
  as seções "Using the library" e "Can I use the library in my own game?", e o site `site/index.html` + `site/pt/index.html`
  (link para `nuget.org/packages/Wagenheimer.MsxAudio`).
- **Fato:** `nuget.org/packages/Wagenheimer.MsxAudio` e `.MonoGame` devolvem **404**, a busca do NuGet dá
  `totalHits: 0`, e nenhum workflow faz `dotnet pack`/`push`. Os badges aparecem como "not found" logo no primeiro
  bloco do README.
- **Mudança (escolha sua):**
  - (a) **Publicar no NuGet**: um job em `release.yml` que, nas tags `v*`, rode `dotnet pack` nos dois
    projetos de `src/` e `dotnet nuget push` com o secret `NUGET_API_KEY`. Os `.csproj` já têm `<Version>1.3.0</Version>`.
    Prefira trusted publishing (OIDC) a uma chave fixa.
  - (b) Até publicar: trocar o bloco por "add as a Git submodule / ProjectReference" (que é como KV1 e KV2 usam),
    tirar os três badges de NuGet e o link do site.

### 2. King's Valley II: a 1.1.3 está pronta, mas não foi lançada
- **Onde:** GitHub Releases de `kings-valley-2`; `RELEASE_NOTES.md`; `src/KingsValley.Desktop/KingsValley.Desktop.csproj`.
- **Fato:** o `.csproj` diz `<Version>1.1.3</Version>` e o `RELEASE_NOTES.md` já abre com "King's Valley II v1.1.3"
  (commit `490c0b6 feat: release 1.1.3…`), mas a última tag/release é a **v1.1.2 (27/11)**. Desde então entraram 19 commits,
  entre eles a troca de URLs após o rename do repositório (`41a51a8`). Quem baixa a release recebe um build anterior ao
  editor de gráficos e ao isolamento de save-states que o README e o site descrevem.
- **Mudança:** criar a tag `v1.1.3` no `main` atual (o `release.yml` gera os 4 pacotes e a release). **Precisa do seu OK.**

### 3. King's Valley I: sem release estável, e o badge depende de prerelease
- **Onde:** Releases de `kings-valley-1`.
- **Fato:** a única release é a `v0.1.0` (prerelease, 03/12). O `gh repo view` dá `latestRelease: null`, então o link
  `/releases/latest` (que o site do KV1 **não** usa, ainda bem) daria 404. O badge usa `include_prereleases`, então funciona.
  Desde a v0.1.0 entraram 12 commits, todos de docs/site.
- **Mudança:** nada urgente. Quando sair a próxima versão jogável, publique uma `v0.2.0` (ainda prerelease) e mantenha
  `/releases` (sem `/latest`) nos links até existir uma release estável.

---

## MÉDIA prioridade

### 4. MsxAudio vs MSXAudio vs MSXScope: escolha um nome por coisa
- **Onde:** KV2 `README.md` (link "MSXAudio / MSXScope", linha ~190, e "MSXAudio" nos créditos); títulos das releases
  do MsxAudio ("MSXAudio / MSXScope v1.3.0" no corpo, "MSXScope v1.3.0" no título); repositório `MsxAudio`;
  pacote `Wagenheimer.MsxAudio`; site em `/MsxAudio/`.
- **Mudança sugerida:** **MSXScope** para o player (o que o público vê) e **MsxAudio** (exatamente assim) para a
  biblioteca/repo. Trocar "MSXAudio" → "MsxAudio" no README do KV2 e nas próximas notas de release. Renomear o repo não vale a
  pena: o caminho `/MsxAudio/` já está indexado e é case-sensitive (`/msxaudio/` dá 404).

### 5. Código duplicado: `Wagenheimer.MsxGraphics` mora dentro do KV2, e o KV1 copiou um arquivo
- **Onde:** KV2 `src/Wagenheimer.MsxGraphics/` (codecs TMS9918/V9938, relatórios HTML de extração);
  KV1 `src/KingsValley1.Extraction/Video/Tms9918.cs` ("unchanged selective copy", segundo `docs/REUSE_AUDIT.md`).
- **Fato:** o áudio já é compartilhado direito (os dois jogos usam o submódulo `lib/MsxAudio` fixado na **mesma** `v1.3.0`,
  e o KV1 usa o MiniMsx do MsxAudio para captura). Os gráficos não: qualquer correção no decoder TMS9918 vai ter que ser feita
  duas vezes. O próprio `REUSE_AUDIT.md` do KV1 lista o MsxGraphics como candidato.
- **Mudança:** levar `Wagenheimer.MsxGraphics` para um repositório próprio (ou para dentro do MsxAudio, ao lado de
  `Wagenheimer.MsxAudio`), consumi-lo como submódulo nos dois jogos e apagar a cópia no KV1. Isso também abriria caminho
  para o KV1 usar os relatórios HTML de extração do KV2.

### 6. KV2: caminho fixo `K:\Games\Open Source\...` no `.csproj`
- **Onde:** `src/KingsValley.Engine/KingsValley.Engine.csproj`, linhas 25–28 (o segundo `<When>`).
- **Fato:** não quebra o build de ninguém (o primeiro `<When>` usa os submódulos), mas expõe o layout da sua máquina e só
  funciona para você.
- **Mudança:** trocar por uma propriedade, por exemplo `$(MsxDependenciesRoot)` com default `..\..\..\`, e deixar o
  `-p:UseExternalMsxDependencies=true` documentado no README como a única chave.

### 7. Posts do blog em PT apontam para as páginas EN dos sites
- **Onde:** wagenheimer.com: `pt/blog/kings-valley-ii-remake-dream-level-editor`,
  `pt/blog/rebuilding-kings-valley-1985-from-the-cartridge`, `pt/blog/msxscope-extract-music-from-msx-roms` e
  `pt/blog/i-learned-to-read-on-an-msx`.
- **Fato:** os quatro posts PT linkam `msx.wagenheimer.com/<projeto>/` (EN). Os sites têm `/pt/` em todas as páginas.
- **Mudança:** nos posts PT, trocar para `https://msx.wagenheimer.com/kings-valley-2/pt/`, `/kings-valley-1/pt/`,
  `/MsxAudio/pt/` e `https://msx.wagenheimer.com/pt/`. **Mexe no blog publicado: precisa do seu OK.**

### 8. Os sites dos projetos não se ligam entre si
- **Onde:** `site/index.html` e `site/pt/index.html` de cada repo.
- **Fato:** KV2 → só linka o hub (nem KV1 nem MSXScope); KV1 → KV2, mas não MSXScope; MSXScope → KV2, mas não KV1.
  Os READMEs têm "Related projects" completos; os sites não.
- **Mudança:** um bloco "Também na oficina" (e "Também na oficina" no PT) no rodapé dos três sites, com os outros dois
  cartuchos. Não mexi porque é parte do design novo.

### 9. Os READMEs só existem em inglês
- **Onde:** raiz dos três repos.
- **Fato:** sites e blog estão em EN + PT-BR; os READMEs (a "página pública" do GitHub) só em EN.
- **Mudança:** um `README.pt-BR.md` em cada repo, com a primeira tela (o que é, por que fiz, download, build, aviso de ROM)
  e link para o README completo, e uma linha "🇧🇷 [Leia em português](README.pt-BR.md)" no topo do README EN.

### 10. Sem CONTRIBUTING, sem templates de issue
- **Onde:** `.github/` dos três repos (hoje só `workflows/`).
- **Mudança:**
  - `CONTRIBUTING.md`: como buildar, como rodar os testes, e a regra de ouro: **nunca anexar ROM nem dados extraídos**
    (o KV1 já diz algo parecido no FAQ: "a mudança de comportamento precisa vir com evidência contra a rotina do cartucho").
  - `.github/ISSUE_TEMPLATE/`: "bug" (pedindo o SHA-1 da ROM, **nunca** a ROM, e o `Report/index.html`),
    "ROM não reconhecida" (só hash e tamanho) e um `config.yml` que mande memórias e conversa para as
    **Discussions do KV2**.

### 11. Discussions só no KV2
- **Fato:** os três sites mandam as memórias para `kings-valley-2/discussions` (de propósito, eu acho), mas o KV1 e o MsxAudio estão
  com Discussions desligadas. Assim, quem chega pelo GitHub desses dois não tem onde conversar.
- **Mudança:** ou ligar Discussions nos dois, ou (mais simples) um link "Discussions → kings-valley-2" no README de cada um e no
  `ISSUE_TEMPLATE/config.yml`. **Mudar configuração do repo precisa do seu OK.**

---

## BAIXA prioridade

12. **Imagem de social preview**: nenhum dos três repos tem (`usesCustomOpenGraphImage: false`), e os links compartilhados mostram
    o cartão genérico do GitHub. Os sites já têm arte de cartucho; exportar 1280×640 de cada uma e subir em *Settings → Social preview*.
    (Configuração do repo.)
13. **Topics no GitHub**: KV1 não tem `kings-valley-1` (o KV2 tem `kings-valley-2` e `kings-valley-ii`); o MsxAudio não tem `msxscope`
    nem `msx1` (tem `msx2`). Sugiro acrescentar `kings-valley-1`/`kings-valley-i` no KV1 e `msxscope`, `msx1` e `music-extractor`
    no MsxAudio. (Configuração do repo.)
14. **Repo do hub** (`wagenheimer.github.io`): Wiki ligada (sem uso no fluxo do site), sem topics. Desligar a Wiki e pôr `msx`, `retro-gaming`.
15. **Docs internos na raiz/`docs/`** que assustam quem chega:
    - KV2: `AGENTS.md`, `opencode.json`, `skills-lock.json` na raiz; `docs/EXTRACTION_HANDOFF.md`, `docs/ROM_PORT_HANDOFF.md`,
      `docs/OPEN_SOURCE_REPO_PREPARATION.md`. O `ROM_PORT_HANDOFF.md` ainda linka `../tools/kv2-extract/work/README.md`, que está no
      `.gitignore` (**link quebrado no GitHub**).
    - KV1: `docs/IMPLEMENTATION_PLAN.md`, `EXIT_PROGRESSION_PLAN.md`, `EXPANDED_MAP_PLAN.md`.
    - Mudança: mover para `docs/dev/` (ou `docs/internal/`) e remover o link quebrado.
16. **Perfil do KV1 no MsxAudio** (`profiles/kingsvalley1.json`): é o único sem `gameId`/`variant`/`profileId`. Por isso, as extrações do
    KV1 pelo MSXScope não caem na pasta canônica `MSXMusic/kings-valley-1/...` como as do KV2. Basta acrescentar
    `"gameId": "kings-valley-1", "variant": "msx1", "profileId": "kings-valley-1"`.
17. **Testes**: KV2 tem ~238 `[Fact]/[Theory]`, mas só em `KingsValley.Core.Tests`; o `Engine` (extração, render) e o
    `Wagenheimer.MsxGraphics` não têm testes que rodem sem ROM. O KV1 tem ~105, só em `Extraction.Tests`. Vale pelo menos um teste
    por codec com bytes sintéticos (sem nada da Konami), como o MsxAudio já faz com os chips.
18. **Post "I learned to read on an MSX"** linka o hub, mas não os três projetos direto. Uma linha no fim com os três
    links (EN e PT) ajuda quem chega pela história.
19. **TODO/FIXME**: nenhum de verdade nos três (as 6 ocorrências no KV1 são o desenho ASCII do cursor em
    `RoomViewerGame.cs:820`). Nada a fazer.

---

## O que está bom (para não mexer)

- **CI**: verde nos três, em todos os workflows (CI, Pages, MSXScope builds). As duas falhas no histórico do KV2 (Release em 20/11,
  Pages em 02/12) já foram resolvidas pelos runs seguintes.
- **Primeira tela dos READMEs**: o que é, o porquê, screenshot/GIF, download, build e o aviso de que **não há ROM**
  estão nos três, e os três explicam que a extração é local.
- **Links**: todos os links relativos dos READMEs e de `docs/` existem (exceto o item 15); site, hub, `/pt/` e os quatro posts
  do blog (EN e PT) dão 200; as imagens que o blog puxa de `msx.wagenheimer.com/<projeto>/assets/` existem.
- **Metadados do GitHub**: descrição e homepage corretas nos três, e licença MIT reconhecida.
- **Submódulos**: KV1 e KV2 usam o mesmo commit do MsxAudio (`v1.3.0`).
- **Nada de ROM ou dados extraídos versionados** nos três.

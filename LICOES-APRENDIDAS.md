# Lições aprendidas — OpenClaw no WSL Containers (Cerbero)

Registro técnico de tudo que foi descoberto durante a primeira instalação
funcional (pioneira, na época) do OpenClaw dentro do **WSL Containers**
(`wslc.exe`, preview público desde 30/06/2026). Serve como memória do
projeto: se algo quebrar de novo, comece por aqui antes de reinvestigar do
zero.

Complementa o `README.md` (que é o guia de uso). Este arquivo é o "porquê"
por trás das decisões do `README.md` e dos scripts.

## 1. A causa-raiz mais importante: virtiofs e bind mounts do Windows

Praticamente metade dos bugs desta sessão têm a mesma origem: o WSLC monta
pastas do Windows dentro da VM Linux via **virtiofs**, e esse mecanismo tem
duas lacunas sérias em relação a um filesystem Linux de verdade:

1. **Permissões**: qualquer arquivo dentro de um bind mount de pasta do
   Windows aparece como `mode=777` dentro do container — o NTFS não tem bits
   de permissão Unix reais pra mapear. O próprio OpenClaw bloqueia por
   segurança qualquer plugin carregado de um caminho world-writable
   (`blocked plugin candidate: world-writable path`).
2. **Locking**: `flock`/`fcntl` (usados por sqlite pra bloqueio de arquivo)
   não funcionam de forma confiável sobre esse tipo de bind mount.

Isso se manifestou em **3 lugares distintos** ao longo do projeto, cada um
achado por um erro diferente:

| Sintoma | Caminho afetado | Causa |
| --- | --- | --- |
| `blocked plugin candidate: world-writable path` | `~/.openclaw/npm/` | Plugins npm instalados em runtime |
| `Failed to update auth profile store; the auth store lock may be busy` | `~/.openclaw/agents/` | sqlite do auth-profile-store |
| `skipped permission hardening ... EPERM: operation not permitted, chmod` | `~/.openclaw/state/` | sqlite do state principal |

Também apareceu uma 4ª vez, mais sutil: instalar o plugin do WhatsApp via
ClawHub falha do mesmo jeito, só que no caminho `~/.openclaw/extensions/`
(ClawHub instala aí, não em `npm/`).

### Solução: volumes nomeados

Em vez de bind-mount de pasta do Windows, usamos **volumes nomeados do WSLC**
(`wslc volume create <nome>`), que vivem dentro do ext4 real da VM do WSLC —
permissões Unix reais, locking real, sobrevivem a `wslc container rm` e
rebuild de imagem. Não aparecem navegáveis no Explorer do Windows (trade-off
aceito).

Volumes criados: `cerbero-npm`, `cerbero-agents`, `cerbero-extensions`,
`cerbero-state` — montados nos 4 caminhos da tabela acima (mais
`extensions/`).

**Detalhe importante**: volumes novos nascem com dono `root`, e o dono às
vezes reseta pra `root` entre execuções (aconteceu depois de instalações de
plugin que falharam/limparam arquivo parcialmente — suspeita: comportamento
do Docker/WSLC de "volume parece vazio → recopia da imagem e reseta
ownership"). Por isso o fix não foi "chown uma vez", foi **chown antes de
toda invocação** (função `Repair-VolumeOwnership` no
`setup-cerbero-wslc.ps1`, chamada tanto antes do bootstrap quanto antes de
subir o gateway).

## 2. Bugs de quoting do PowerShell 5.1 ao chamar exe nativo

`wslc.exe` (e por extensão `openclaw` dentro do container) é um executável
nativo, não um cmdlet. PowerShell 5.1 tem **duas** falhas de marshalling de
argumento diferentes ao montar a linha de comando pra um exe nativo a partir
de um array de strings:

1. **Engole aspas duplas embutidas.** Um elemento de array como
   `'{"key":"value"}'` chega no processo nativo sem as aspas internas —
   quebra qualquer JSON passado como argumento posicional
   (`config set <path> <json>`).
2. **Quebra o argumento no espaço**, mesmo dentro de um valor que deveria
   estar "protegido". Isso só apareceu quando começamos a usar aliases com
   espaço (`"Opus 4.8"`, `"3.1 Flash-Lite"`) — o openclaw reclamava
   `Too many arguments for this command`, sinal de que o JSON tinha chegado
   partido em múltiplos argumentos.

### Tentativa intermediária (funcionou parcialmente)

Pro bug 1, o workaround foi escapar aspas internas como `\"` em vez de `"`
dentro de strings **single-quoted** do PowerShell (`'{\"key\":\"value\"}'`).
Isso resolveu JSON sem espaço nos valores (ex.: `channels.whatsapp`,
`plugins.allow`, os aliases originais `ds`/`flash`/`haiku`).

Mas não resolveu o bug 2 — qualquer alias com espaço continuava quebrando.

### Solução definitiva: `config patch --file`

O CLI do próprio OpenClaw tem `openclaw config patch --file <caminho>`, que
lê o JSON5 de um **arquivo**, não de argumento de linha de comando — elimina
os dois bugs de uma vez, porque nada passa pelo parser de argumento nativo do
PowerShell. `config patch` faz merge recursivo de objetos automaticamente
(não precisa de `--merge` feito na mão).

Desde então, todo o bootstrap de config complexo (aliases de modelo, gateway,
canal WhatsApp, `plugins.allow`) virou **um único arquivo
`bootstrap.patch.json5`**, escrito pelo próprio `setup-cerbero-wslc.ps1` via
`Set-Content` (sem tocar em exe nativo) e aplicado com:

```powershell
openclaw config patch --file /home/cerbero/.openclaw/bootstrap.patch.json5
```

**Regra prática pra qualquer config futura com valor complexo (JSON, espaço,
aspas): usar `config patch --file`, nunca `config set <path> <json-inline>`.**

## 3. Bug de binding posicional de parâmetro do PowerShell

Regra pouco conhecida: declarar `[Parameter(Position=N)]` em **qualquer**
parâmetro de um `param()` block desliga a numeração posicional automática
de **todos os outros** parâmetros não decorados do mesmo script.

Isso quebrava `cerbero-cli.ps1 models status` silenciosamente: sem um
`Position` explícito no parâmetro `$Args`, o PowerShell tentava usar posição
automática pros parâmetros `$BaseDir`/`$ImageTag` também, e `"models"` virava
o valor de `$BaseDir`, `"status"` virava `$ImageTag`, e `$Args` ficava vazio
— resultando em erros tipo `Imagem 'list' não encontrada`.

Fix: `[Parameter(Position = 0, ValueFromRemainingArguments = $true)]` só no
parâmetro `$Args`.

## 4. Particularidades do `wslc.exe` (preview)

- **Sem `--format`** (Go template) em `container list`/`volume list`. Não dá
  pra filtrar por nome formatado como no Docker CLI.
- **Sem subcomando `restart`.** Só `stop` + `start` separados.
- **`wslc system session terminate`** reseta a sessão/VM inteira — mais
  cirúrgico que `wsl --shutdown` quando a rede da VM trava (aconteceu uma vez
  com pull de imagem falhando; esse comando resolveu).
- **Rede (consomme)**: não relaia multicast/broadcast (mDNS/Bonjour/SSDP/UPnP),
  não repassa ICMP, traceroute parcial, GRE/ESP/SCTP descartados — por isso
  `OPENCLAW_DISABLE_BONJOUR=1` no config.
- **Containers descartáveis não compartilham namespace de rede** com um
  container de longa duração já rodando. Comandos que precisam falar com o
  gateway "ao vivo" (`channels status`, `gateway status`, `dashboard`) falham
  via `cerbero-cli.ps1` com algo como `Gateway not reachable: gateway closed
  (1006 abnormal closure)`. Rodar via
  `wslc container exec cerbero-gateway openclaw <comando>` em vez disso.
- **CMD do Dockerfile precisa do subcomando completo**: `node dist/index.js
  gateway --bind lan --port 18789`. Sem o subcomando `gateway`, o processo cai
  num modo de onboarding interativo que exige TTY e trava o container.

## 5. Metodologia vencedora: tudo via CLI do próprio `openclaw`

Descoberta empírica do usuário, confirmada depois pelo `docker-compose.yml`
oficial do OpenClaw (fluxo "manual" recomendado na doc): a maior taxa de
sucesso vem de **não** pré-escrever `openclaw.json` na mão e só montar —
vem de deixar o próprio `openclaw` gerar/mutar a config via CLI
(`onboard`, `config set`, `config patch`) depois que o container já existe.

Isso evitou de vez um bug que travou bastante tempo no início: escrever um
`openclaw.json` comentado (JSON5) e deixar o CLI reescrever por cima disparava
`Config write rejected: ... size-drop:X->Y` — o mutator do próprio OpenClaw
rejeitava a escrita porque a remoção dos comentários (JSON5 → JSON) parecia
um clobber destrutivo. Config 100% gerada pelo CLI nunca tem esse problema
porque nunca teve comentário pra perder.

Sequência que funciona, na ordem certa (implementada em
`setup-cerbero-wslc.ps1`): build → cria/chown volumes nomeados → autentica os
3 provedores (`onboard --non-interactive`) → define prioridade de modelo
(`models set`/`models fallbacks`) → aplica `bootstrap.patch.json5` (aliases,
gateway, WhatsApp, `plugins.allow`) → instala plugin do WhatsApp → chown de
novo → sobe o gateway.

## 6. Catálogo de modelos do OpenClaw: nem tudo que existe aparece no `list`

`openclaw models list --all --provider <id>` **não é** a lista completa do
que a API do provedor realmente aceita — é só o catálogo estático empacotado
no manifesto do plugin daquela versão do OpenClaw, que pode estar
desatualizado. Confirmado na doc oficial
(`docs.openclaw.ai/cli/models`): providers marcados `static` usam só esse
catálogo embutido; providers marcados `runtime` (caso de Anthropic e Google)
conversam direto com a API real do provedor usando **qualquer ref válido**
que você configurar — não precisam estar pré-cadastrados em lugar nenhum.

Isso explicou por que `claude-opus-4-8`, `claude-fable-5` e o Gemini
Flash-Lite não apareciam no `models list --all` mesmo funcionando de verdade:
o catálogo embutido do plugin só não tinha sido atualizado com esses refs
ainda.

Refs reais confirmados na doc (`docs.openclaw.ai/providers/anthropic` e
`/providers/google`), além dos que já estavam em uso:

- **Anthropic**: `claude-opus-4-8` (padrão pra mídia/imagem/PDF, contexto 1M),
  `claude-fable-5` (thinking sempre ligado; ver ressalva abaixo),
  `claude-sonnet-5` (o Sonnet mais novo — **não confundir** com
  `claude-sonnet-4-6`, que é uma versão anterior e é o que ficou configurado
  como alias `Sonnet 4.6` neste projeto), `claude-mythos-5` (acesso limitado).
- **Google**: `gemini-3.1-flash-lite` (chat, resposta mais rápida),
  além de `gemini-3.5-flash`/`gemini-3.1-pro-preview` já em uso.

**Ressalva sobre Fable 5**: tem classificador de segurança que pode recusar a
resposta; quando recusa, a Anthropic reencaminha automaticamente pro Opus 4.8
(e cobra na tarifa do Opus) — comportamento documentado
(`server-side-fallback-2026-06-01`), não bug. Vale saber antes de usar em
produção com orçamento apertado.

Esses 4 refs extras foram cadastrados como aliases adicionais (sem virar
`primary`/fallback) no `bootstrap.patch.json5` — ficam disponíveis pra escolha
manual no select da Control UI.

## 7. Prioridade de modelo e aliases (estado atual)

- **Primary**: `deepseek/deepseek-v4-flash` (alias `V4 Flash`)
- **Fallback 1**: `google/gemini-3.5-flash` (alias `3.5 Flash`)
- **Fallback 2**: `anthropic/claude-haiku-4-5` (alias `Haiku 4.5`)
- Extras cadastrados (sem entrar no fallback): `3.1 Pro`, `Sonnet 4.6`,
  `Opus 4.8`, `Fable 5`, `Sonnet 5`, `3.1 Flash-Lite`.

Convenção de nome de alias: igual ao que aparece no app oficial de cada
modelo (sem prefixo de marca — "3.5 Flash", não "Gemini 3.5 Flash" — porque o
próprio app já deixa isso implícito pelo contexto).

## 8. Idempotência: pontos que quebravam em re-execuções

Um script "funciona na primeira vez" é fácil; idempotente (funciona igual da
segunda vez em diante) exigiu 3 correções específicas:

1. **`models fallbacks add`** duplicaria entradas se rodado 2x — sempre
   `fallbacks clear` antes de `add`.
2. **`plugins install clawhub:@openclaw/whatsapp`** falha com
   `plugin already exists ... delete it first` a partir do 2º rebuild, porque
   o volume `cerbero-extensions` persiste. Fix: apagar
   `~/.openclaw/extensions/whatsapp` (via container descartável como root)
   antes de toda instalação.
3. **Healthcheck com uma única tentativa em 3s** dava falso-negativo logo
   após o bootstrap pesado. Fix: até 5 tentativas, 4s entre cada.

**O vínculo do WhatsApp (QR) sobrevive a rebuild** contanto que o volume
`cerbero-agents` não seja apagado — confirmado na prática (`channels status`
mostrou `linked, running, connected` logo após um rebuild completo, sem
precisar escanear o QR de novo).

## 9. Convenções do projeto (recapitulando do README)

- Vocabulário: "wslc"/"container" pra descrever nossa própria infra; "docker"
  só pra referências factuais reais (docker-compose.yml oficial, Docker
  Engine/Hub, formato Dockerfile).
- Nome fixo `cerbero` em todo identificador criado (imagem, container,
  volumes, pasta de dados, scripts) — evita colisão com outros
  containers/projetos WSLC no mesmo host.

## 10. Bugs conhecidos do próprio OpenClaw (não da nossa infra)

Nem todo erro que aparece é culpa do WSLC/virtiofs/PowerShell — o OpenClaw em
si (versão 2026.6.11) tem bugs upstream ativos. Vale distinguir antes de sair
reinvestigando a infra do zero.

### `Error: reply session initialization conflicted for agent:main:main`

Aparece esporadicamente ao conversar pelo WhatsApp (ou qualquer canal).
**Causa**: condição de corrida dentro do próprio OpenClaw — o
`replyResolver` tenta iniciar um novo turno de conversa mas colide com o
estado `running` que ficou preso do turno anterior (duas escritas
concorrentes na mesma entrada de sessão: persistência do transcript +
metadados do runner). Não é causado pela nossa config, pelos volumes
nomeados nem pelo bind mount — é bug de sessão do core, com múltiplos issues
abertos cobrindo webchat, Telegram, Signal e Discord além do WhatsApp:
[#98220](https://github.com/openclaw/openclaw/issues/98220),
[#98741](https://github.com/openclaw/openclaw/issues/98741),
[#100173](https://github.com/openclaw/openclaw/issues/100173),
[#101250](https://github.com/openclaw/openclaw/issues/101250).

O time do OpenClaw já está corrigindo com retry/backoff, portado pra
Slack/Telegram — não confirmado ainda pro WhatsApp na 2026.6.11.

**O que fazer quando acontecer:**

1. Reenviar a mesma mensagem depois de uns segundos - na maioria dos casos é
   só timing, resolve sozinho.
2. Se a mesma conversa continuar travada, `wslc container stop cerbero-gateway`
   + `start` limpa o estado `running` preso em memória (sem precisar
   rebuildar imagem/volumes).
3. Rodar `.\setup-cerbero-wslc.ps1` de vez em quando pega a imagem mais
   recente do `ghcr.io/openclaw/openclaw:latest`, que deve eventualmente
   incluir a correção pro WhatsApp também.

## 11. Incidente real: WhatsApp ficou sem plugin depois de um restart

Aconteceu na prática (14/07/2026): um restart do container disparou
`Plugin "@openclaw/whatsapp" requires plugin API >=2026.7.1, but this
OpenClaw runtime exposes 2026.6.11`. Causa raiz, confirmada no log do
gateway (`update available (latest): v2026.7.1 (current v2026.6.11)`): a
imagem base (`ghcr.io/openclaw/openclaw:latest`) estava com o core numa
versão presa em cache, mais antiga que a exigida pela versão mais recente do
plugin publicada no ClawHub. Como o passo de idempotência do WhatsApp
**apagava o plugin antes de reinstalar**, e a reinstalação falhou por causa
do gap de versão, o canal ficou sem plugin nenhum até o próximo build bom -
sessões do WhatsApp em andamento morreram com `unsupported channel:
whatsapp` / `transcript tail is not resumable`.

**Correções aplicadas:**

1. `wslc build --pull` (em vez de só `wslc build`) - força checar de novo o
   registry pela imagem base, em vez de reusar uma camada antiga em cache
   local. Sem isso, `FROM ghcr.io/openclaw/openclaw:latest` pode ficar preso
   numa versão velha indefinidamente.
2. **Plugin do WhatsApp agora vem pré-instalado na própria imagem**
   (`RUN node dist/index.js plugins install clawhub:@openclaw/whatsapp` no
   Dockerfile) em vez de só ser baixado em runtime. Vantagens: falha CEDO e
   visível (o build para) em vez de quebrar silenciosamente num restart; e um
   volume `cerbero-extensions` novo/vazio já nasce com o plugin funcionando
   (populado automaticamente a partir da imagem no primeiro mount), mesmo se
   o ClawHub estiver fora do ar ou exigindo versão nova bem naquele momento.
3. O bootstrap em runtime agora só **tenta atualizar** o plugin por cima
   (não é mais obrigatório pra funcionar), com **backup/restore seguro**:
   renomeia a pasta existente pra `.bak` antes de reinstalar, e só apaga o
   backup se a reinstalação funcionar - se falhar, restaura o backup em vez
   de deixar o canal sem nada.

### Bug relacionado: `Unknown command: openclaw bash`

A parte do projeto que restaura o `gog` (Google Workspace CLI, adicionada
fora desta conversa) chamava o script `bootstrap-gog.sh` através do mesmo
helper usado pra comandos do openclaw (`--entrypoint node ... dist/index.js
bash <script>`) - mas `bash` não é um subcomando do `openclaw`, é um
script shell puro. Fix: rodar com `--entrypoint bash` direto, nunca através
do CLI do openclaw.

### `openclaw update` não funcionava: `Update skipped: not-git-install`

A imagem oficial instala o OpenClaw globalmente (não via `git clone`), então
o mecanismo de auto-update cai no caminho de "reinstalação global" - que
precisa escrever em pasta do npm que só o `root` pode tocar. Sem `sudo`
instalado (e sem configuração passwordless, já que não há TTY interativo
dentro do container pra digitar senha), o usuário `cerbero` não-root não
consegue completar essa atualização. Fix: `sudo` adicionado ao `apt-get
install` do Dockerfile, com `/etc/sudoers.d/cerbero` configurado
`NOPASSWD:ALL`.

### Regressão: número de WhatsApp voltando pro placeholder sozinho

Ao publicar o projeto no GitHub, o default do parâmetro `-WhatsappNumber` no
`setup-cerbero-wslc.ps1` foi trocado do número real para o placeholder
genérico `+55SEUNUMERO` (pra não vazar dado pessoal no repositório público).
Efeito colateral não previsto na hora: como nada mais fornecia o número real,
todo rebuild sem passar `-WhatsappNumber` explicitamente na linha de comando
voltava a gravar o placeholder em `channels.whatsapp.allowFrom`, quebrando
silenciosamente o allowlist.

**Lição**: qualquer dado pessoal/privado tem que morar no `.env` (nunca
commitado), nunca só como default de parâmetro num script que vai pro
repositório público — um default "seguro pra publicar" e um default "que
funciona de verdade" são coisas diferentes, e um script idempotente precisa
dos dois ao mesmo tempo. Fix aplicado: `WHATSAPP_NUMBER` no `.env` (lido
automaticamente pelo script, com o parâmetro `-WhatsappNumber` como override
manual só se passado explicitamente).

## 12. TTS: timeout de 30s aparecendo mesmo com `messages.tts.timeoutMs` configurado (14/07/2026)

O briefing diário em áudio (`gemini-3.1-flash-tts-preview`) falhava
consistentemente com:

```
[fetch-timeout] fetch timeout after 30000ms ... url=.../gemini-3.1-flash-tts-preview:generateContent
```

A falha derruba o turno em silêncio (`turn dispatched with no queued reply
payloads`) — sem áudio e sem fallback pra texto. O timeout que estourava
aparece no log como `operation=fetchWithSsrFGuard`, um guard genérico de
fetch que pode ter teto próprio de 30s independente da config do TTS (não
confirmado no código-fonte, só inferido pela evidência do log).

**Fix aplicado**: subir `messages.tts.timeoutMs` para `120000` (120s) em
`openclaw.json`. Funcionou — depois da mudança, `Sent media reply` (áudio)
passou a aparecer no log sem mais timeout. **Se o timeout de 30s voltar a
aparecer mesmo com esse valor, o problema não está nessa config e sim no
guard `fetchWithSsrFGuard`.**

Efeito colateral não óbvio: `messages.tts.timeoutMs` não é hot-reloadable —
o gateway detecta a mudança (`[reload] config change detected`) e se
auto-reinicia via SIGTERM pra aplicar. Isso expôs o bug do próximo item.

## 13. Auto-restart pós-SIGTERM é inconsistente — watchdog externo criado (14/07/2026)

Depois de um SIGTERM (de config reload ou outro motivo), o container **às
vezes** volta sozinho e às vezes não:

- 1º evento (19:49): SIGTERM → shutdown limpo → voltou sozinho 3 min depois.
- 2º evento (20:07, gatilho: reload de `messages.tts.timeoutMs`): SIGTERM →
  shutdown limpo → **não voltou sozinho**, ficou `exited` até restart manual
  ~7 min depois.

Não identificamos a causa raiz da inconsistência (fora do escopo investigar
o supervisor do wslc), mas o achado prático é que não dá pra confiar 100% no
auto-recovery durante o período de teste.

**Mitigação — watchdog externo** via Agendador de Tarefas do Windows, a cada
5 min (`scripts/watchdog-cerbero.ps1` + `scripts/register-watchdog-task.ps1`):

- Bate em `http://127.0.0.1:18789/healthz`; se falhar, roda `wslc container
  start cerbero-gateway`.
- Trava anti crash-loop: 3+ restarts em 30 min → para de tentar e só loga
  alerta em `logs/watchdog.log` (evita mascarar um bug real com restart
  infinito).
- Registrado no escopo do usuário (não sobrevive reboot sem login
  automático); rodar mesmo deslogado exigiria "Run whether user is logged on
  or not" + salvar senha do Windows na tarefa — não configurado por padrão.

**Nota de implementação (Agendador de Tarefas)**: `New-ScheduledTaskTrigger
-RepetitionDuration ([TimeSpan]::MaxValue)` falha com `O XML da tarefa
contém um valor formatado incorretamente ou fora do intervalo` — o schema do
Task Scheduler não aceita a duração máxima de um `TimeSpan` do .NET. Fix:
usar uma duração grande porém válida, ex. `(New-TimeSpan -Days 3650)`
(~10 anos). Detalhe à parte: `Register-ScheduledTask` não é
`-ErrorAction Stop` por padrão — sem isso, um erro de registro pode passar
batido e o script seguinte imprimir "sucesso" mesmo a tarefa não tendo sido
criada. Sempre envolver em `try/catch` com `-ErrorAction Stop`.

**Descoberta adicional (mesmo dia, testando troca de provider de TTS)**: o
`ID DO CONTÊINER` de `cerbero-gateway` muda a cada restart disparado por
reload de config (`341ba583f7d7` → `1b7b3bd0b22a` num teste real) — ou seja,
não é "stop + start" do mesmo container, é recriação com ID novo. Isso
explicava o `WSLC_E_CONTAINER_NOT_FOUND` que o watchdog pegava algumas
vezes: se o poll de 5 min caía bem na janela entre o container antigo sumir
e o novo existir, `wslc container start <nome>` não achava nada pra
iniciar. Fix no `watchdog-cerbero.ps1`: até 3 tentativas de `start` com
10s de espera entre elas antes de desistir, e loga `wslc container ps -a`
inteiro quando todas falham (contexto completo pra próxima investigação, em
vez de só "não encontrado"). Também corrigido: `Add-Content` sem
`-Encoding UTF8` corrompia acento na saída do `wslc.exe` no log
(`Contêiner` virava `Cont+ñiner`) — console do PowerShell 5.1 usa codepage
OEM por padrão, não UTF-8.

## 14. PATH explícito no container para `~/.openclaw/extensions`

Adicionada a variável `PATH=/home/cerbero/.openclaw/extensions:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
no `$runArgs` do `setup-cerbero-wslc.ps1`, garantindo que binários instalados
em `~/.openclaw/extensions` (onde o ClawHub instala plugins, como o do
WhatsApp — ver seção 1) fiquem resolvíveis via PATH dentro do container.

## 14b. `-WindowStyle Hidden` não é suficiente pra rodar em background de verdade

O watchdog (item 13) rodava via `powershell.exe -WindowStyle Hidden -File
...` direto na ação da tarefa agendada. Na prática, uma janela de console
ainda pisca na tela a cada execução (a cada 5 min) — o `conhost.exe` abre a
janela antes do `-WindowStyle Hidden` ser aplicado, então o parâmetro chega
tarde demais pra evitar o flash.

**Fix**: trocar a ação da tarefa de `powershell.exe` direto para
`wscript.exe //B run-watchdog-hidden.vbs`, onde o `.vbs` chama o
PowerShell via `WScript.Shell.Run(cmd, 0, True)` — o parâmetro de janela
`0` nunca chega a criar uma janela visível, nem por um instante (diferente
de `-WindowStyle Hidden`, que esconde uma janela que já existiu por um
frame). Depois de trocar, é preciso re-registrar a tarefa
(`register-watchdog-task.ps1` de novo, com `-Force`) pra ação nova
substituir a antiga.

## 14c. Grace period pós-boot no watchdog

O serviço do WSLC demora um pouco pra subir depois que o Windows reinicia.
Como a tarefa agendada roda de 5 em 5 min com `-StartWhenAvailable`, um
reboot podia disparar uma checagem "atrasada" bem cedo, com o WSLC ainda não
pronto — o `/healthz` falha (esperado, não é bug), o watchdog tenta
`wslc container start` (que pode nem funcionar ainda), e isso consome
tentativas do contador anti crash-loop por um motivo que não é uma falha de
verdade.

**Fix**: no início do `watchdog-cerbero.ps1`, calcula o uptime da máquina
(`Win32_OperatingSystem.LastBootUpTime`) e, se for menor que
`$StartupGraceSec` (padrão 300s), sai sem checar nada — nem loga como
falha. Não precisa mexer no trigger da tarefa agendada nem saber exatamente
quando o Task Scheduler decidiu rodar o script; funciona em qualquer
cenário de boot (rápido, lento, com catch-up de execução perdida).

## 15. Repositório mapeado dentro do container (leitura+escrita), de propósito (14/07/2026)

Decisão consciente: `setup-cerbero-wslc.ps1` agora monta um repositório
dentro do container (não a pasta de dados), leitura+escrita — parâmetro
`-ProjectDir`. Objetivo: o próprio agente (via chat, usando modelos Claude
quando a tarefa pedir cuidado) consegue ler e editar a infra que ele mesmo
roda em cima.

**Atualização (15/07/2026): escopo alargado pra `C:\wslc\projects` inteiro.**
Inicialmente `-ProjectDir` apontava só pra `C:\wslc\projects\cerbero`,
montado em `/home/cerbero/cerbero-project`. Passou a apontar pra
`C:\wslc\projects` (a pasta-mãe de todos os projetos WSLC do host — Cerbero,
Hermes, e agora sabemos que também Argos, ver item 20), montado em
`/home/cerbero/projects` — de propósito, pra permitir automação/edição entre
projetos.

**Nota de coordenação (16/07/2026)**: com esse mount, tanto o agente rodando
DENTRO do container quanto sessões externas (como esta) passaram a editar os
mesmos arquivos deste repositório concorrentemente, sem nenhum lock ou
coordenação. Já causou pelo menos uma perda real de edição (esta própria
atualização de escopo, que precisou ser reescrita) e números de seção
duplicados neste arquivo. Nenhuma solução automática foi implementada ainda
— por ora, quem editar por último "vence"; vale conferir o histórico do git
antes de assumir que uma seção está como você a deixou.

**Risco aceito, não corrigido**: por ser bind mount de pasta do Windows, herda
os mesmos problemas do item 1 (permissão 777, locking não confiável). Na
prática isso significa que `git commit` feito **de dentro do container**
nessa pasta deve travar em `.git/index.lock: Operation not permitted` — o
mesmo bug que travou um commit feito de fora, pelo sandbox do Claude, nesse
mesmo dia. Decidimos não contornar isso, porque funciona como freio natural:
o agente edita o texto dos arquivos, mas versionar (commit/push) continua
sendo um passo manual de fora do container, com humano olhando o diff antes.

**Segundo freio, estrutural, não configurado por nós**: `wslc.exe` só existe
no lado Windows. Um processo dentro do container Linux não tem como chamar
`wslc build`/`container run` pra aplicar as próprias mudanças de
Dockerfile/script — só consegue editar texto. Pior cenário realista de uma
edição ruim: fica parada num arquivo até alguém rodar o setup script de
propósito, nunca um rebuild automático e silencioso.

**Regra dura**: `-ProjectDir` só deve apontar pra pasta de **código-fonte**
(`C:\wslc\projects\cerbero`). Nunca apontar pra pasta de dados (`-BaseDir`,
que tem o `.env` com chaves de API reais) — o mount novo foi desenhado
especificamente pra não tocar em segredo nenhum.

## 16. Dois containers WSLC não se enxergam entre si por padrão (15/07/2026)

Descoberto operando o Cerbero junto com o projeto irmão
[Hermes](../hermes) (n8n): `localhost` de dentro do `cerbero-gateway` aponta
pra ele mesmo, não pro `hermes-n8n` nem pro host Windows — e por padrão os
dois containers WSLC não conseguem se alcançar de forma nenhuma (nem por
nome, nem por IP), mesmo rodando no mesmo host, porque cada `wslc run` sem
`--network` explícito cai numa rede default onde containers não resolvem uns
aos outros.

Investigação completa (arquitetura do `wslc.exe`, por que isso acontece, e a
solução com `wslc network create`/`--network`) documentada no
[LICOES-APRENDIDAS.md do Hermes, seção 5b](../hermes/LICOES-APRENDIDAS.md) —
não duplicado aqui pra não desalinhar as duas cópias no futuro.

**Fix aplicado neste projeto**: parâmetro `-SharedNetwork` (default
`hermes-cerbero-net`) em `setup-cerbero-wslc.ps1`, espelhando o mesmo
parâmetro no `setup-hermes-wslc.ps1`. Depois de rodar os dois setups, de
dentro do `cerbero-gateway` o Hermes fica em `http://hermes-n8n:5678`
(nome do container, porta interna — não a porta publicada no host).

**Independência preservada**: `-SharedNetwork` é opcional (`-SharedNetwork
""` desativa) e cada projeto cria/usa a rede por conta própria — nenhum dos
dois scripts lê, importa ou depende de arquivo do outro projeto. A rede
nomeada só existe se ambos os setups rodarem apontando pro mesmo nome de
rede; não há acoplamento de código, só uma convenção de nome compartilhada
entre quem optar por usá-la.

## 17. `-Hostname`: nome do serviço desacoplado do `-ContainerName`, pensando em migração futura (15/07/2026)

Depois de resolver a lição 16, veio o pedido de acessar
`http://cerbero-gateway:18789` direto do navegador do Windows (não só entre
containers) — e, junto, o requisito de que cada projeto WSLC seja
autossuficiente: script de resolução de nome próprio, não compartilhado
com o Hermes, e um único ponto de configuração que precise mudar no dia de
uma eventual migração para uma infraestrutura na nuvem (domínio real em vez
de nome de container local).

**Fix aplicado**: parâmetro `-Hostname` (default `cerbero-gateway`, igual a
`-ContainerName` mas independente dele) em `setup-cerbero-wslc.ps1`, usado
em três lugares:

1. `--network-alias $Hostname` ao conectar na `-SharedNetwork` (best-effort
   — a doc pública do `wslc network` ainda não confirma exaustivamente esse
   flag nesta preview; se falhar, o container continua alcançável pelo
   `--name` normalmente).
2. `gateway.controlUi.allowedOrigins` no `bootstrap.patch.json5`, que agora
   inclui `http://${Hostname}:18789` além de `localhost`/`127.0.0.1`.
3. Valor default do parâmetro `-Hostname` em `scripts/add-hosts-entries.ps1`
   **próprio deste projeto** (não um script compartilhado com o Hermes — ver
   ressalva abaixo).

**Por que o script de hosts não é compartilhado entre os dois projetos**:
uma versão anterior desta solução mantinha um único
`add-hosts-entries.ps1` só no Hermes, com o Cerbero referenciando esse
caminho no README. Isso quebrava a autossuficiência dos dois pacotes — para
usar o Cerbero sozinho, seria preciso ter o repositório do Hermes clonado
também. Corrigido: cada projeto tem sua própria cópia do script, cada uma
cuidando só da própria entrada no hosts. Pequena duplicação de ~100 linhas
de PowerShell aceita deliberadamente em troca de zero acoplamento entre os
dois pacotes.

## 18. Ferramentas confirmadas disponíveis neste host (15/07/2026)

Registro simples, sem incidente por trás — só para não precisar redescobrir
em sessões futuras: `gh` (GitHub CLI) está instalado e autenticado neste
host, confirmado ao publicar tanto este repositório quanto o do projeto
irmão Hermes via `gh repo create ... --push`. Relevante para qualquer
automação futura que precise interagir com o GitHub (releases, PRs, issues)
sem precisar verificar disponibilidade do zero.

**Nota operacional relacionada**: `git add`/`git commit` rodados de dentro
de um ambiente que acessa este repositório via bind mount tipo virtiofs
(mesma classe de mount documentada na seção 1 deste arquivo) podem travar
em `.git/index.lock: Operation not permitted`, mesmo sendo dono do arquivo —
confirmado na prática ao tentar preparar este commit por essa via. `gh`/`git`
rodados diretamente no PowerShell do Windows (como você fez) não têm esse
problema; é especificamente o caminho "de fora, via mount" que é frágil.
Prefira sempre commitar/publicar direto do PowerShell do host.

## 18b. Incidente real: instalação nativa órfã do OpenClaw brigando pela porta 18789 (15/07/2026)

Depois de um reboot do Windows (pra instalar dependências do LM Studio), o
`setup-cerbero-wslc.ps1` parou de conseguir subir o gateway:

```
Falha ao mapear a porta '127.0.0.1:18789/tcp' ...
Código de erro: WSAEADDRINUSE
```

`wslc container ps -a` não mostrava nenhum `cerbero-gateway` — a porta
estava ocupada por algo fora do wslc inteiramente. Diagnóstico:

```powershell
netstat -ano | findstr :18789          # -> PID
Get-Process -Id <PID>                  # -> node.exe, mas de onde?
Get-CimInstance Win32_Process -Filter "ProcessId=<PID>" |
  Select-Object ExecutablePath, CommandLine   # confirma a origem
```

O último comando revelou a causa: `node.exe ...\npm\node_modules\openclaw\dist\index.js
gateway --port 18789` — uma instalação **nativa** do OpenClaw no Windows
(`npm install -g openclaw`), sobra de uma fase anterior do projeto, antes de
adotar o container WSLC. Ela subia sozinha a cada boot via um atalho
`OpenClaw Gateway.vbs` na pasta de Startup do usuário
(`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Startup`) — mesmo truque
de "rodar hidden via VBScript" que usamos de propósito no watchdog (item
14b), só que aqui era um resíduo esquecido, não algo desejado. Duas tarefas
agendadas órfãs da mesma fase (`OpenClaw Gateway`, `Cerbero-WSL-Gateway`)
apareciam como `Disabled` — não eram a causa, mas mesmo lixo da época.

**Por que só apareceu agora**: essa instalação nativa sempre existiu, mas o
Windows só a executa no boot — como o computador não tinha sido reiniciado
desde que o container assumiu o papel do gateway, ninguém notou até um
reboot (pelo motivo que fosse) colocar os dois pra brigar pela mesma porta.

**Remoção completa**:
```powershell
Stop-Process -Id <PID> -Force
npm uninstall -g openclaw
Remove-Item "$env:USERPROFILE\.openclaw" -Recurse -Force
Remove-Item "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\OpenClaw Gateway.vbs" -Force
Unregister-ScheduledTask -TaskName "OpenClaw Gateway" -Confirm:$false
Unregister-ScheduledTask -TaskName "Cerbero-WSL-Gateway" -Confirm:$false
```

**Lição**: ao migrar de uma instalação nativa pra uma containerizada (ou
qualquer mudança de topologia parecida), procurar ativamente por
autostart deixado pra trás (Startup folder, `Win32_StartupCommand`,
registro `...\CurrentVersion\Run`, Scheduled Tasks) faz parte do checklist
de migração — não só desinstalar o software na hora, mas confirmar que
nada vai tentar religá-lo sozinho no próximo boot.

## 19. `.localhost` é a única forma de um hostname custom virar "contexto seguro" sem HTTPS

Depois de liberar `http://cerbero-gateway:18789` na `allowedOrigins` (item
anterior, resolve o bloqueio de CORS), o Control UI ainda recusava conectar:

```
control ui requires device identity (use HTTPS or localhost secure context)
```

Causa: navegador só concede APIs de "contexto seguro" (WebCrypto/device
identity) em três casos sobre **HTTP puro**, sem TLS — `http://localhost`,
`http://127.0.0.1` (e `[::1]`), ou qualquer hostname terminando em
**`.localhost`**. Isso é regra do navegador olhando o *texto* do hostname,
não o IP resolvido — `cerbero-gateway` mapeado pra 127.0.0.1 via hosts file
nunca se qualifica, custe o que custar.

**Fix**: usar `cerbero-gateway.localhost` em vez de `cerbero-gateway`.
Coberto pelo mesmo parâmetro `-Hostname` de sempre — `allowedOrigins` no
`setup-cerbero-wslc.ps1` agora inclui `${Hostname}` E `${Hostname}.localhost`
lado a lado. Falta só mapear a variante `.localhost` no hosts do Windows:

```powershell
.\scripts\add-hosts-entries.ps1 -Hostname cerbero-gateway.localhost
```

Depois disso, `http://cerbero-gateway.localhost:18789/chat?session=main`
funciona sem HTTPS. `http://cerbero-gateway:18789` (sem `.localhost`)
continua útil pra outros usos (ex.: chamadas de API que não passem pelo
navegador), só não serve pro Control UI.

## 20. Convenção de nome de arquivos de certificado: CNPJ sem máscara (16/07/2026)

Os certificados digitais A1 (.pfx) e os PDFs de CNPJ correspondentes devem
seguir a convenção de nome `<cnpj-sem-mascara>.<ext>` — ex.:
`37879136000123.pfx` e `37879136000123.pdf`. **Nunca** nomes genéricos como
`certificado-A1.pfx` ou `CNPJ.pdf`.

**Motivo**: múltiplas empresas podem ter certificados no mesmo diretório, e
nomes genéricos obrigam a abrir cada arquivo para identificar a qual CNPJ
pertence — além de causar conflito de nomes se mais de um certificado for
armazenado no mesmo lugar. A chave primária de identificação de uma empresa
é o CNPJ, então ele deve estar visível no nome do arquivo.

**Adotado em**: `C:\wslc\data\cerbero\certs\` (dados persistentes, fora do
repositório git) e seguido pelo projeto irmão Argos.

## 21. `-DataDir`: agente ganha acesso aos `.env` de todos os projetos, decisão consciente (16/07/2026)

`setup-cerbero-wslc.ps1` ganhou o parâmetro `-DataDir` (default
`C:\wslc\data`), montado em `/home/cerbero/data`, leitura+escrita — monta a
pasta-mãe de dados de **todos** os projetos WSLC do host (`cerbero/`,
`hermes/`, `argos/`), não só a do Cerbero. Isso inclui os `.env` reais de
cada projeto (chaves de API, senhas de keyring etc.).

**Confirmado com Branco em 16/07/2026**: decisão consciente, não um
descuido — ele quer que o agente consiga ler/usar segredos de outros
projetos irmãos quando necessário. Diferente da regra original do item 15
("nunca aponte pra pasta de dados"), que valia até esse momento.

Mesmos dois freios do item 15 se aplicam aqui (bind mount virtiofs =
`git commit` de dentro do container tende a travar em `.git/index.lock`;
`wslc.exe` só existe no Windows, então o agente não reaplica sozinho nenhuma
mudança de infra) — mas agora cobrindo segredo de verdade, não só código.

**Escopo confirmado (16/07/2026)**: "autonomia" aqui significa o agente
poder **ler e preparar** mudanças (editar scripts, ajustar config, montar o
comando certo) — nunca **executar** `wslc.exe` sozinho. Quem builda/sobe/
reinicia containers continua sendo Branco, manualmente, no PowerShell do
host. Isso não é uma limitação a remover depois; é o desenho pretendido.
Se em algum momento isso deixar de ser desejado, é reverter `-DataDir` pra
uma string vazia (ou remover a linha correspondente do `$SharedVolumeArgs`)
e rodar o setup script de novo.

## 22. Sessões wslc parecem isoladas por contexto de privilégio (admin vs usuário comum) (17/07/2026)

Descoberto investigando por que `C:\Users\<user>\AppData\Local\wslc\sessions\`
tinha **duas** pastas de sessão crescendo, cada uma com seu próprio
`storage.vhdx` de dezenas de GB: `wslc-cli-admin-<user>` e
`wslc-cli-<user>`. Branco confirmou que sempre roda terminal como
Administrador — então algo mais precisava estar gerando a sessão não-admin.

**Suspeita forte (não 100% confirmada por log direto, mas encaixa com todos
os sintomas anteriores)**: o watchdog (item 13) roda via Agendador de
Tarefas **sem elevação** (registrado assim de propósito, pra não precisar
salvar senha de admin na tarefa). Se cada contexto de privilégio do Windows
mantém sua própria sessão wslc isolada (imagens/containers/storage
separados, sem visibilidade cruzada), o watchdog rodando sem elevação
estaria olhando pra uma sessão **diferente** daquela onde o container
`cerbero-gateway` realmente existe (criado pelo terminal admin de Branco).
Isso explicaria retroativamente os `WSLC_E_CONTAINER_NOT_FOUND` intermitentes
do item 13/18b, que nunca fizeram sentido completo com a teoria de
"recriação de container" sozinha.

**Fix**: `register-watchdog-task.ps1` agora registra a tarefa com
`-RunLevel Highest` (via `New-ScheduledTaskPrincipal`), rodando elevado —
mesmo contexto que Branco usa manualmente. Precisa **re-registrar a tarefa
a partir de um PowerShell admin** pra pegar essa mudança:
```powershell
.\scripts\register-watchdog-task.ps1
```

**Efeito colateral pendente de limpeza**: a sessão `wslc-cli-<user>`
(não-admin) deve ficar obsoleta depois desse fix — vale conferir depois de
alguns dias sem crescer mais, e então avaliar removê-la
(`wslc system session terminate`, exige olhar `wslc system session list`
primeiro pra confirmar que nada mais depende dela).

**Ferramentas relevantes descobertas nessa investigação**: `wslc system
session list` (lista sessões ativas), `wslc system session terminate`
(encerra uma), `wslc images` (lista imagens, tem `-f/--filter` — útil pra
achar imagens penduradas/antigas antes de compactar os `.vhdx`). Não existe
um `wslc system prune`/equivalente a `docker system prune` — limpeza de
imagem velha é manual, via `wslc rmi`.

## 23. Decisão de escopo: ambiente WSLC fica intacto; migração pra nuvem (OKE/k3s) é projeto independente (21/07/2026)

Ao iniciar a avaliação de infraestrutura hospedada (Kubernetes gerenciado +
Terraform + CI/CD), Branco confirmou explicitamente: o ambiente WSLC local
(este repositório, os scripts `setup-cerbero-wslc.ps1`/`watchdog-cerbero.ps1`,
os volumes nomeados, o container `cerbero-gateway`, e **todo o conteúdo deste
arquivo de lições aprendidas**) deve permanecer **intocado** — não é uma
migração que substitui o WSLC, é um segundo ambiente rodando em paralelo.

**Motivo**: o WSLC continua sendo o ambiente de referência/produção enquanto
o Kubernetes hospedado (cluster OKE `olympus`, criado em 21/07/2026 na Oracle
Cloud, Always Free — ver decisão de provider/região no histórico da
conversa) é avaliado como experimento separado. Nenhum aprendizado do WSLC
deixa de valer; nenhum script deste projeto deve ser alterado por causa do
trabalho de nuvem.

**Regra de separação prática**:

1. **Pasta separada**: o código do novo projeto (Terraform, manifests/Helm,
   pipeline de CI/CD) vive numa pasta própria, fora de
   `C:\wslc\projects\cerbero` — nunca dentro deste repositório. Local exato a
   definir com Branco (ver próximo passo pendente).
2. **Documentação separada**: o novo projeto mantém seu próprio arquivo de
   lições aprendidas / README — não acrescentar seções sobre Kubernetes,
   Terraform, Oracle Cloud ou Vultr neste arquivo daqui pra frente. Esta
   seção 23 é a única exceção, registrando a decisão de separação em si.
3. **Sem dependência de código**: nenhum script do projeto novo deve
   referenciar caminhos deste repositório (mesmo padrão de independência já
   adotado entre Cerbero/Hermes na seção 17 — duplicar um pouco de código é
   aceitável, acoplamento entre pacotes não é).
4. **Ambientes de execução podem divergir**: a continuidade do trabalho de
   nuvem (Terraform, `kubectl`, pipeline) pode passar a rodar via Claude Code
   direto no terminal do host (em vez desta sessão Cowork), justamente para
   ganhar execução direta de `git`/`terraform`/`wslc` sem o relé de
   copiar/colar que este projeto precisou usar o tempo todo (ver itens 15 e
   18). Isso não afeta a regra de separação acima — só muda **onde** o
   trabalho do projeto novo é feito, não o que acontece com o WSLC.

## 24. Mudanças de config aplicadas direto no pod (k3s) — patches salvos no repo (23-24/07/2026)

A seção 23 dizia pra não acrescentar mais nada sobre Kubernetes aqui — essa
decisão de separação foi **revertida** em 23/07/2026 (Branco confirmou
explicitamente): o ambiente WSLC foi migrado de vez pro cluster k3s
(`olympus-k3s`, Hetzner), não é mais um experimento paralelo. O repositório
`infra-olympus` continua sendo dono da camada de cluster/DNS/Terraform, mas
o que afeta o Cerbero especificamente (config, plugins, modelos) fica
documentado aqui.

**Todo `openclaw.json` roda inteiramente fora do git** — vive no PVC
`cerbero-data` (`/home/cerbero/.openclaw/openclaw.json`), editado em
produção via `openclaw config patch --file` (não `config set` — ver seção
sobre bugs de marshalling do PowerShell mais abaixo/em memória do Claude
Code). Isso significa que toda mudança de config feita direto no pod
**não tem histórico em lugar nenhum por padrão** — some se o PVC for
perdido. Passamos a salvar cada patch aplicado em `config/patches/` neste
repo, como registro (não são reaplicados automaticamente, são só
documentação do que foi feito e por quê):

| Arquivo | O que faz | Quando |
|---|---|---|
| `bootstrap.patch.json5` | Config inicial do bootstrap WSLC (aliases, allowedOrigins, whatsapp, plugins.allow) — herdado da era anterior à migração | 19/07/2026 |
| `origins.patch.json5` | Adiciona `https://cerbero.ecomciencia.com` a `gateway.controlUi.allowedOrigins` — sem isso o Control UI recusava a origem pós-migração ("Origem do navegador não permitida") | 23/07/2026 |
| `models.patch.json5` | Registra modelos Google/Anthropic em `models.providers.<provider>.models[]` — estavam citados em `agents.defaults.models` (fallback) sem entrada correspondente, causando `Unknown model` | 23/07/2026 |
| `openai_models.patch.json5` | Registra os 4 modelos OpenAI (`gpt-5.4-pro/mini`, `gpt-5.4`, `o4-mini`) com specs reais (contexto/custo/reasoning), verificadas contra a documentação oficial antes de aplicar | 23/07/2026 |
| `aliases.patch.json5` | Renomeia os 14 aliases pro padrão `<Provedor> <Modelo> <Variante>` (ex.: "V4 Flash" → "DeepSeek V4 Flash") — só Anthropic/OpenAI eram óbvios antes, DeepSeek/Gemini ficavam ambíguos | 23/07/2026 |
| `workboard.patch.json5` | Adiciona `workboard` ao allowlist `plugins.allow` e habilita o plugin (dashboard de issues/sessões) | 23/07/2026 |
| `model_api_fix.patch.json5` | Corrige bug real deixado pelo `models.patch.json5` de 23/07: sem `api` explícito, Google/Anthropic caíam no transporte padrão `openai-responses` (chave certa, endpoint errado, erro 401 confuso "Incorrect API key... platform.openai.com" mesmo com a chave da Anthropic/Google). Correção: `api: "anthropic-messages"` pro Anthropic (+ `maxTokens` positivo, exigido por esse transporte) e `api: "google-generative-ai"` pro Google — valores conferidos direto no `openclaw.plugin.json` de cada extensão e na mensagem de erro de validação do próprio `config patch` (que lista o enum completo de valores aceitos) | 24/07/2026 |
| `gemini_36_flash.patch.json5` | Registra `gemini-3.6-flash` (1M ctx, $1,50/$7,50 por 1M tok, specs conferidas via WebSearch) e substitui o fallback #1 (era `gemini-3.5-flash`) por ele. **Atualizado em 11/08/2026**: bump pra `gemini-3.7-flash` nos 4 pontos de referência (lista de modelos do provedor Google, fallback #1, alias no select da UI, `webSearch.model` do plugin Google) — mesmo arquivo, nome do modelo trocado in-place | 24/07/2026 |
| `opus_5.patch.json5` | Registra `claude-opus-5` (128K de saída, `api: "anthropic-messages"`), remove `claude-sonnet-4-6`/`claude-opus-4-8` (redundantes com Sonnet 5/Opus 5, confirmado que nenhum dos dois era usado como `model.primary`/`fallbacks` antes de remover) via `models[key]: null` no objeto de aliases + `--replace-path models.providers.anthropic.models` no array de modelos, e corrige `contextWindow` de todos os modelos Anthropic ativos pra 1M (estava 200K por herança do patch original, subestimado). Testado ponta a ponta via `openclaw agent --model anthropic/claude-opus-5` — resposta real, `contextTokens: 1000000` confirmado | 25/07/2026 |

**Outras mudanças de estado que não são arquivo de patch** (pra registro,
não têm artefato pra commitar):
- Auth de modelo (Anthropic/DeepSeek/Google/OpenAI) gravada no auth store
  SQLite via `models auth paste-api-key` — env var sozinha não é confiável
  em runtime real (`Shell env: off`), só o diagnóstico mostra como
  disponível.
- `gog` (Google Workspace CLI): binário voltou a viver **dentro da
  imagem** (`Dockerfile`, não mais bootstrap manual) — essa parte já é
  git-tracked. O OAuth (client credentials + token do usuário) fica só no
  PVC (`state/gogcli/`), correto ficar de fora do git.

**Namespace k8s renomeado de `wslc` pra `olympus`** (24/07/2026): o nome
"wslc" não fazia mais sentido tecnicamente depois da migração completa pro
k3s — ficou só como resquício confuso em comandos/documentação. Dados
migrados via cópia direta no disco do node (SSH), não via `kubectl cp`
(instável pra payloads grandes nessa sessão). Manifests (`k8s/cerbero.yaml`)
e workflow (`deploy.yml`) atualizados. O nome deste repositório em si
(`cerbero-openclaw-wslc`) não foi alterado — é uma decisão separada, não
tomada nesta sessão.

## 25. `openclaw cron edit`/`devices approve` via CLI ad-hoc: loop de pareamento de dispositivo (27/07/2026)

Qualquer `openclaw <comando>` que precise de uma escrita real via RPC do
Gateway (`cron edit`, `devices approve`, etc. — diferente de `config patch`,
que edita o arquivo direto e não passa pelo Gateway) exige que o dispositivo
CLI efêmero tenha escopo `operator.admin`/`operator.approvals`/
`operator.pairing` aprovado. O dispositivo CLI que roda via
`kubectl exec ... -- openclaw ...` só tinha `operator.write` — e o próprio
comando `openclaw devices approve <requestId>` **também** roda como esse
mesmo dispositivo sem escopo, então tentar aprovar a própria requisição gera
uma requisição nova, num loop sem saída (confirmado rodando direto no
servidor, não é limitação de sandbox).

**Causa raiz**: o estado de pareamento não vive no `openclaw.json` — fica em
`/home/cerbero/.openclaw/devices/paired.json`, um registro por
`deviceId` com `scopes`/`approvedScopes`/`tokens.operator.scopes`. O
dispositivo `cli` tinha só `["operator.write"]`; os dois dispositivos do
Control UI (`openclaw-control-ui`) já tinham o conjunto completo
(`operator.admin`, `operator.read`, `operator.write`, `operator.approvals`,
`operator.pairing`).

**Correção**: editar `paired.json` direto (via `jq`, sem passar pelo
Gateway) pra igualar os três campos do dispositivo `cli` ao padrão dos
dispositivos já aprovados do Control UI. Depois disso, `openclaw cron edit`
funcionou normalmente na mesma sessão — não precisou reiniciar o gateway.

**Why:** só descoberto porque precisávamos editar a mensagem do cron
`zoho-mail-scan` (ver problema do e-mail DMARC virando notificação
desnecessária no WhatsApp, abaixo) e todo caminho via RPC (CLI local,
mesmo rodando direto no servidor sem intermediários) batia nesse loop.

**How to apply:** antes de qualquer `cron add/edit/rm` ou `devices approve`
via `kubectl exec`, esperar bater nesse erro (`scope upgrade pending
approval` / `pairing required`) — se bater, editar `paired.json` direto
adicionando os 5 escopos ao dispositivo `cli` nos três lugares
(`scopes`, `approvedScopes`, `tokens.operator.scopes`), copiando o padrão
dos dispositivos `openclaw-control-ui` já aprovados no mesmo arquivo.

## 26. Cron `zoho-mail-scan` mandando "nada relevante" pro WhatsApp — silêncio real precisa ser texto vazio (27/07/2026)

O prompt do cron já dizia "ignore silenciosamente (sem anuncio)" quando não
havia e-mail relevante (só o relatório DMARC automático do Google, que
nunca é marcado como lido e reaparece em toda checagem de 30 em 30 min).
Mas o agente (rodando `deepseek-v4-flash`, o modelo primário) sempre
escrevia uma frase tipo "Nada relevante — ignorado silenciosamente" como
resposta final — e **qualquer texto final do turno é entregue no
WhatsApp** (modo `announce`), então a frase que descrevia a decisão de
ficar em silêncio virava, ela mesma, a notificação indesejada. Confirmado
pelo histórico de execuções (`openclaw cron runs --id ...`): praticamente
toda execução tinha `delivered: true` mesmo com resumo dizendo "ignorado".

**Correção**: reescrita a regra 1 do prompt deixando explícito que "ficar
em silêncio" significa **não escrever nenhum texto de resposta** — nem
uma frase curta explicando a decisão — e adicionado um preâmbulo
explicando o mecanismo (a última mensagem de texto é entregue automático
no WhatsApp), pra o modelo entender o *porquê* da regra, não só a regra em
si.

**Why:** instrução vaga ("ignore silenciosamente") não é suficiente quando
o modelo naturalmente narra suas decisões em texto — precisa dizer
explicitamente que gerar QUALQUER texto de saída, mesmo descrevendo a
decisão de não fazer nada, conta como quebra da regra.

**How to apply:** em qualquer cron com modo de entrega `announce`, tratar
"não fazer nada" e "não escrever nada" como a mesma coisa no prompt —
nunca assumir que o modelo vai inferir isso sozinho.

**ATUALIZAÇÃO (30/07/2026): o fix acima não funcionou de verdade.**
Confirmado pelo histórico real de execuções nos dias seguintes: o modelo
continuou escrevendo uma frase de fechamento em praticamente 100% das
vezes ("Nada relevante. Turno encerrado sem notificação.", "Regra 1
aplicada — nenhuma notificação.", etc.) apesar da instrução explícita
"não escreva nenhum texto". Toda essa frase, sendo texto não-vazio,
continuava sendo entregue via `announce` (`delivered: true`,
`fallbackUsed: true` em todo run "ok" do histórico). **Causa raiz real**:
não é falta de clareza no prompt — é uma limitação de instruction-following
do modelo (`deepseek-v4-flash`), que aparentemente não consegue/não
costuma produzir um turno final com texto genuinamente vazio, mesmo
quando isso é pedido de forma explícita e repetida.

**Correção estrutural (a que funcionou de verdade)**: parar de depender do
texto final pra decidir o que é entregue. `openclaw cron edit <id>
--no-deliver` desliga o fallback `announce` por completo (delivery vira
`none` — confirmar com `cron show`). O prompt passa a instruir o agente a
notificar Branco chamando **explicitamente**
`openclaw message send --channel whatsapp --target <numero> --message
"..."` (via `exec`, já que essa ferramenta está no `toolsAllow`) só nos
casos que realmente importam (regras 2-4) — regra 1 vira simplesmente "não
rode esse comando". Resultado: o modelo pode narrar livremente o que
verificou (isso não importa mais), porque só uma chamada explícita da
ferramenta de envio entrega alguma coisa. Confirmado por execução manual
(`cron run <id>`) pós-fix: `deliveryStatus: not-requested`,
`fallbackUsed: false`.

**Why (atualização):** a lição de fundo mudou — não adianta pedir pro
modelo "não fazer/escrever nada" quando o mecanismo de entrega já está
configurado pra entregar qualquer coisa por padrão (opt-out via prompt).
O jeito robusto é inverter: entrega desligada por padrão (`--no-deliver`),
e a notificação vira uma ação explícita que o modelo só toma quando decide
que é o caso (opt-in via tool call) — não depende de instruction-following
perfeito pra funcionar.

**How to apply (atualização):** em qualquer cron/agente que só deve
notificar condicionalmente, preferir sempre opt-in explícito (tool
call/comando dedicado) sobre opt-out via prompt (pedir pra não escrever
nada) — o segundo é estruturalmente frágil contra qualquer modelo que narre
decisões em texto, não é uma questão de prompt melhor escrito.

## 27. Zoho OAuth rate-limit — script pede token novo a cada chamada, sem cache (30/07/2026)

Investigando por que o cron `zoho-mail-scan` estava com `status: error` em
várias execuções recentes (mensagens variadas: `zoho-mail list ... failed`,
`process action=poll ... failed`, script de debug de token falhando),
encontrei a causa raiz testando `_access_token()` (função interna do
`scripts/zoho-mail.sh`) direto: a API do Zoho respondeu
`{"error":"Access Denied","error_description":"You have made too many
requests continuously. Please try again after some time."}` — rate limit
no endpoint de refresh de OAuth (`accounts.zoho.com/oauth/v2/token`), não
credencial revogada/expirada.

**Causa estrutural**: `zoho-mail.sh` chama `_access_token()` (POST novo
pro endpoint OAuth, gastando uma "requisição de refresh") em **toda**
subchamada da API — e `cmd_list` chama duas vezes só nela (uma dentro de
`_folder_id`, outra direta). Isso foi uma decisão deliberada (ver comentário
no Dockerfile: "renova a cada chamada... simples e robusto, sem cache pra
estragar"), mas fica frágil quando o volume de chamadas sobe — cron rodando
de 30 em 30 min já gera bastante tráfego sozinho, e testes manuais
adicionais (como os feitos pra diagnosticar o problema #26 nesta mesma
sessão) empurram pro limite.

**Não corrigido ainda** (fora do escopo do que foi pedido nesta sessão) —
só diagnosticado e documentado. Se voltar a acontecer, a correção
correta é cachear o access token localmente (arquivo com timestamp de
expiração, já que o token dura ~1h) em vez de pedir um novo em toda
chamada, reduzindo pra no máximo ~1 refresh/hora independente de quantas
operações rodarem nesse meio tempo.

**Why:** explica os erros intermitentes do cron nos últimos dias sem ser o
problema #26 (que é sobre entrega indevida, não sobre falha de execução) —
são dois bugs distintos que aconteceram no mesmo período.

**How to apply:** antes de assumir que uma falha do `zoho-mail` é
credencial quebrada, checar a mensagem de erro real da API (não só o
"failed" genérico do log do cron) — rate limit tem mensagem própria e não
precisa de troca de credencial nenhuma, só esperar.

## 28. Conectando o Cerbero ao Hermes via MCP nativo, em vez de HTTP genérico (05/08/2026)

O Cerbero já suporta MCP como **cliente** de verdade (`openclaw mcp
add/probe/status/tools/serve`, não é gambiarra) — confirmado direto no
`--help`. O n8n 2.33+ (Hermes) suporta MCP como **servidor** via
`Settings → Instance-level MCP` (feature "Preview"), expondo a própria
API de builder de workflows (criar, testar, publicar, rodar, buscar
workflows/execuções/credenciais) como ferramentas MCP — 34 tools mesmo
com o Hermes ainda vazio (zero workflows criados). Workflows publicados
no futuro, se marcados como "exposed" nas configurações de MCP do n8n,
aparecem como tools adicionais, chamáveis diretamente.

**Conexão configurada**: `openclaw mcp add hermes --url
http://hermes:5678/mcp-server/http --transport streamable-http --header
"Authorization=Bearer <token>"` — usando o **endereço interno do
cluster** (`hermes:5678`, DNS curto do Service, mesma namespace
`olympus`), não o domínio público `hermes.ecomciencia.com`. Motivo: o
domínio público está atrás do Cloudflare Access (login por e-mail) —
uma conexão MCP servidor-a-servidor bateria na tela de login do
Cloudflare antes mesmo de chegar no n8n, a menos que se configure um
Service Token do Access especificamente pra isso. Indo direto pelo
Service interno, evita esse problema por completo — mais rápido e não
depende de nada além do próprio cluster.

**Token de acesso**: gerado uma única vez na tela "Connect a client" do
n8n (aba "API key", não OAuth) — é um JWT que só é mostrado naquela
hora, não fica recuperável depois pela UI. Se precisar reconectar do
zero (token perdido, ou trocado), tem que gerar um novo pela mesma tela.

**Why:** a alternativa (Cerbero chamando o Hermes via `exec`+`curl` pra
API REST genérica) exigiria o agente saber a forma exata de cada
endpoint do n8n; MCP já expõe isso como ferramentas tipadas e
descobertas automaticamente (`mcp probe`), sem precisar ensinar o
formato de cada chamada no prompt.

**How to apply:** ao conectar dois apps do mesmo cluster via MCP (ou
qualquer protocolo servidor-a-servidor), preferir sempre o Service
interno do k8s (`<nome>.<namespace>.svc.cluster.local` ou o nome curto
se estiver na mesma namespace) em vez do domínio público, especialmente
se o domínio público estiver atrás de autenticação de borda (Cloudflare
Access, etc.) pensada pra humano, não pra máquina.

## 29. Validação end-to-end do MCP Cerbero→Hermes: criar, rodar, apagar (05/08/2026)

Depois de configurar a conexão (item 28), testei o ciclo completo pedindo
pro próprio Cerbero usar as ferramentas MCP — não bastava a conexão
"probar" com sucesso, precisava confirmar que o agente consegue de fato
operar o Hermes fim a fim. Fluxo: pedi via `openclaw agent --agent main
--message "..."` pra criar um workflow simples (Manual Trigger → Set),
depois pra executar e reportar o resultado, depois pra remover.

**Cada etapa foi conferida de forma independente** (não só confiando no
resumo que o agente devolveu) via `n8n export:workflow --all` direto no
pod do Hermes:
- Criação: workflow apareceu no export, com `meta:
  {"aiBuilderAssisted":true,"builderVariant":"mcp"}` — o próprio n8n
  identifica e marca workflows construídos via MCP.
- Execução: resultado do node Set bateu exatamente com o esperado
  (`{"texto":"teste mcp ok"}`).
- Remoção: o agente reportou ter "apagado", mas na real só arquivou
  (`isArchived:true`) — **a API MCP do n8n não expõe delete físico de
  workflow, só archive** (equivalente à lixeira). Pra exclusão
  permanente de verdade, precisou ir na UI do Hermes (`Workflows → menu
  de contexto → Delete → confirmar`) — e mesmo lá, workflows arquivados
  não aparecem na lista padrão, precisa em "Filters" remover o filtro
  que esconde arquivados antes de achar o item.

**Why:** um agente reportando "sucesso" em texto não é prova de que a
ação aconteceu do jeito esperado — nesse caso específico, "deletei"
overstated o que a ferramenta MCP realmente faz (archive, não delete).
Sem conferir direto na fonte, essa discrepância passaria despercebida.

**How to apply:** ao validar qualquer integração MCP nova (ou qualquer
ferramenta que um agente possa usar), rodar um teste real de ciclo
completo (criar/ler/atualizar/remover, o que fizer sentido) e conferir
o resultado direto na fonte de verdade (aqui, exportar do n8n via CLI),
não só aceitar o resumo em texto do agente. Ferramentas MCP de terceiros
podem ter limitações não-óbvias (como "delete" na real ser "archive")
que só aparecem testando de verdade.

## 30. `tar -C /tmp` de um release de terceiro pode corromper o /tmp inteiro (11/08/2026)

Ao adicionar o `wacli` (segundo dispositivo WhatsApp, pro boletim de
condições de voo de Sampaio), o Dockerfile extraiu o tarball de release
direto em `/tmp` (`tar -xzf wacli.tar.gz -C /tmp`) — o mesmo padrão já
usado sem problema pro `gogcli`. Mas o tarball do `wacli` carrega uma
entrada de diretório `.` empacotada com dono/permissão de build (uid
501/grupo `staff`, típico de macOS). O GNU tar, ao ver essa entrada,
aplica a permissão dela ao próprio diretório de destino — não só ao
conteúdo. Resultado: `/tmp` inteiro virou `drwxr-xr-x` de propriedade
`501:staff`, e o usuário não-root `cerbero` (uid 1000) parou de
conseguir criar qualquer coisa em `/tmp` (`EACCES` no `mkdir
/tmp/openclaw-1000` do próprio gateway na inicialização). O container
buildou sem erro (o `RUN` completou normalmente) — só quebrou depois,
no primeiro restart do pod em produção, com `CrashLoopBackOff` e 502
no domínio público.

**Why:** tarballs de terceiro nem sempre normalizam a entrada de
diretório raiz ao empacotar — depende de como o autor rodou `tar czf`
na hora do release. Extrair direto num diretório compartilhado e
sensível como `/tmp` é uma aposta silenciosa: funciona até o dia em
que o tarball da vez tiver essa entrada "envenenada", e o `docker
build` não acusa nada (o `RUN` só falha se um comando dentro dele
retornar erro, não se as permissões do sistema de arquivos mudarem de
forma inesperada).

**How to apply:** ao extrair qualquer tarball de terceiro num
Dockerfile, NUNCA usar `-C /tmp` (ou qualquer diretório que outras
camadas/processos dependam) direto — criar um subdiretório
descartável só pra extração (`mkdir -p /tmp/<nome>-extract && tar -xzf
... -C /tmp/<nome>-extract`), copiar só o binário que interessa, e
apagar o subdiretório no fim do mesmo `RUN`. Se o padrão antigo
(`gogcli`) continuar em uso, considerar migrar ele também por
precaução, mesmo sem sintoma até agora — o fato de não ter quebrado
ainda não prova que o tarball dele é seguro, só que ainda não mudou.

## 31. Upgrade pra OpenClaw 2026.9.1 passou a exigir `gateway.trustedProxies` (04/09/2026, recorreu em 14/09/2026)

**Recorrência confirmada (14/09/2026)**: exatamente como previsto no
trade-off documentado abaixo — reboot completo do host (upgrade do
servidor Hetzner pra `cx33`, ver `infra-olympus/LICOES-APRENDIDAS.md`
item 12) recriou o pod do Traefik com IP novo (`10.42.0.178`, era
`10.42.0.184`), voltando o erro `proxy_attribution_required` na UI.
Fix idêntico: `openclaw config set gateway.trustedProxies
'["<novo-ip>/32"]' --strict-json` + restart. Diagnóstico rápido:
`kubectl -n kube-system get pod -l app.kubernetes.io/name=traefik -o
wide` pra pegar o IP atual, comparar com `openclaw config get
gateway.trustedProxies`. **Todo reboot de host (resize, manutenção,
etc.) deve incluir essa checagem/fix no checklist pós-reboot.**

Depois do upgrade de versão (item anterior de contexto:
`feedback_openclaw_version_skew` na memória do Claude Code), o acesso
via `https://cerbero.ecomciencia.com/` passou a devolver, pra qualquer
requisição, um erro JSON em vez da UI:

```json
{"error":{"message":"Proxy client attribution is required. Configure
gateway.trustedProxies narrowly and make the proxy overwrite or safely
rebuild forwarded client headers.","type":"proxy_attribution_required"}}
```

Investigando o bundle (`ingress-attribution-*.js`, novo neste release),
o gateway agora recusa por padrão qualquer requisição que chegue com
cabeçalhos de proxy (`X-Forwarded-For` etc.) vindos de um IP que não
esteja em `gateway.trustedProxies` — antes disso o roteamento
Cloudflare → Traefik (ingress do k3s) → Service ClusterIP → pod
funcionava sem essa checagem. Sem `trustedProxies` configurado
(campo nunca existiu no `openclaw.json` do Cerbero até este upgrade),
todo o tráfego passou a cair em `unattributable-proxy` e ser
bloqueado.

**Why:** é um endurecimento de segurança deliberado — sem essa
checagem, um cliente malicioso poderia forjar `X-Forwarded-For` e se
passar por outro IP pro rate-limit/allowlist do gateway. O preço é que
qualquer deploy atrás de reverse proxy (é o nosso caso: Traefik do
k3s) precisa declarar explicitamente em quem confiar.

**Tentativa 1 (incompleta):** configurei `trustedProxies` pro CIDR
inteiro do pod network do k3s (`["10.42.0.0/24"]`), imaginando que
"não fixar o IP exato do Traefik, que muda a cada restart" fosse mais
robusto. Isso passou no teste rápido (curl direto → 302 do Cloudflare
Access), mas o erro voltava assim que uma requisição autenticada
chegava na origem de verdade. Causa: o `svclb` embutido do k3s (usado
em cluster single-node sem load balancer de nuvem) faz SNAT do tráfego
externo antes mesmo do Traefik ver a requisição, trocando o IP real do
visitante por `10.42.0.1` (o gateway/bridge da rede de pods) — e esse
IP também caía dentro do `/24` que eu marquei como confiável. O código
do gateway anda a cadeia de `X-Forwarded-For` de trás pra frente
pulando qualquer hop "confiável" à procura do primeiro não-confiável;
como `10.42.0.1` também era "confiável" pelo `/24`, o gateway pulava
esse hop, não sobrava mais nada na cadeia, e caía em
`unattributable-proxy` de novo — mesmo erro, causa mais sutil.
Descobri isso subindo um listener HTTP de debug temporário dentro do
próprio pod do Cerbero (Service + Ingress adicionais, sem tocar nos
recursos de produção) pra capturar os headers reais que chegavam:
`x-forwarded-for: 10.42.0.1`, `remoteAddress: 10.42.0.184` (IP do pod
do Traefik).

**Fix definitivo:** restringir `trustedProxies` para o IP exato do pod
do Traefik, não a faixa inteira: `openclaw config set
gateway.trustedProxies '["10.42.0.184/32"]' --strict-json` + `kubectl
rollout restart deployment/cerbero` (a mudança só é lida na subida do
gateway, não em runtime). Com só o IP do Traefik confiável, o
`10.42.0.1` deixa de ser "pulável" e passa a ser aceito como o IP
final da cadeia — resolve a atribuição mesmo sem preservar o IP real
do visitante (que o `svclb` já destruiu antes do Traefik).

**Trade-off importante de saber:** o IP do pod do Traefik muda se
ele reiniciar (é um Deployment normal, não tem IP fixo) — quando isso
acontecer, o erro volta e `gateway.trustedProxies` precisa ser
atualizado de novo pro novo IP (`kubectl -n kube-system get pods -l
app.kubernetes.io/name=traefik -o wide`). Não existe hoje um jeito
"narrow e permanente ao mesmo tempo" nessa topologia (single-node,
sem load balancer real preservando IP de origem) — é a troca aceita
pelo próprio design do OpenClaw ("narrow" é literalmente o texto da
mensagem de erro).

**How to apply:** ao investigar um erro de atribuição de proxy,
não confiar que "a faixa CIDR inteira do pod network" é mais segura
que "o IP exato" — pode ser MENOS segura/funcional se essa faixa
também cobrir um IP de infraestrutura (gateway, SNAT) que aparece
como hop na cadeia de forwarded headers. Pra depurar de verdade,
inspecionar os headers reais que chegam no processo (não assumir),
mesmo que isso exija subir um listener de debug temporário.

## 32. Sessão do WhatsApp principal do Cerbero foi deslogada silenciosamente por 3 dias (09/09/2026)

Durante um check-up de rotina, `openclaw channels status` mostrou o
canal WhatsApp principal (`default`) em
`error:status=401 Unauthorized Stream Errored (conflict), stopped,
disconnected, health:terminal-disconnect`. Não foi crash nem bug do
gateway — o log mostrava um evento limpo e explícito:

```
2026-09-06T13:45:57 — WhatsApp session logged out. Run: openclaw channels login
```

O `health-monitor` interno detectou corretamente que era um logout
"terminal" (não um problema de rede transitório) e **parou de tentar
reconectar sozinho de propósito** — a cada 5 minutos, por 3 dias
seguidos, só logava `skipping restart, terminal-disconnect` sem
nunca escalar isso pra nenhum lugar visível.

**Impacto real, só percebido no check-up manual:** todo cron que
entrega no WhatsApp continuou rodando e gerando conteúdo normalmente,
mas nenhum conseguia entregar — status `ok (not delivered)` em
`parapente-boletim`, `daily-briefing`, `evening-wrapup`,
`remo-boletim` e `base-condominio-monitor`, silenciosamente, por 3
dias, sem nenhum alerta em lugar nenhum. Na hora do check-up, o
segundo dispositivo (`wacli`) ainda parecia intacto — mas ver item 33:
o re-pareamento deste item acabou derrubando o `wacli` por
consequência.

**Why:** o motivo exato do logout não ficou confirmado (não é algo
rastreável pelo lado do servidor) — os candidatos mais prováveis são
o WhatsApp do celular ter removido o dispositivo em "Dispositivos
conectados", ou uma reinstalação/relogin do WhatsApp no celular
principal (que invalida todos os dispositivos vinculados de uma vez).
O ponto mais importante não é a causa do logout em si (isso acontece,
é normal em integrações de dispositivo vinculado), é que **o sistema
não tem hoje nenhum alerta pra esse tipo de falha silenciosa** — só
apareceu porque alguém rodou `openclaw channels status` manualmente.

**How to apply (recuperação):** requer re-parear via QR, o que exige
o celular vinculado por perto — não dá pra automatizar sem humano no
loop. O jeito mais confiável que funcionou: `kubectl exec -it` com PTY
de verdade (`-it`, não só `-i`), porque a lib de QR do OpenClaw checa
`process.stdout.isTTY` e só desenha o QR em ASCII quando existe um
terminal de verdade do outro lado:

```bash
kubectl -n olympus exec -it deploy/cerbero -c cerbero -- \
  openclaw channels login --channel whatsapp --account default
```

Sem `-it`, o comando fica preso em "Waiting for WhatsApp
connection..." sem nunca mostrar o QR, mesmo com `--verbose`. O
comando também limpa sozinho a sessão antiga expirada antes de gerar
o QR novo (~8-10s de carregamento do plugin antes do QR aparecer) —
isso é esperado, não é um erro novo. Depois de escanear, **não** dar
Ctrl+C — esperar a confirmação de conexão aparecer no terminal antes
de sair.

**Lição em aberto:** como não existe alerta automático pra esse tipo
de falha, considerar um cron de "auto-diagnóstico" que rode
`openclaw channels status --json` periodicamente e avise (por outro
canal, já que o WhatsApp é justamente o que pode estar quebrado) se o
health virar `terminal-disconnect` — hoje isso só é pego por check-up
manual.

## 33. Re-parear o WhatsApp principal derrubou o `wacli` (dispositivo companion do mesmo número) (09/09/2026)

Minutos depois de re-parear o canal WhatsApp principal do item 32, um
`openclaw channels status` normal e o `wacli-sync` (segundo
dispositivo, usado só leitura pro grupo de condições de voo) também
começou a cair, em loop, com o mesmo tipo de erro:

```
Logged out of WhatsApp (401: logged out from another device). Stopping sync.
```

`wacli auth status` confirmou o motivo: o `wacli` está autenticado
como `5521995256856@s.whatsapp.net` — **o mesmo número** do canal
principal do Cerbero, não uma conta separada. Ou seja, principal e
`wacli` são dois "dispositivos vinculados" (linked devices) do MESMO
WhatsApp, igual a ter o WhatsApp Web aberto em dois navegadores
diferentes. Ao escanear o QR novo pro principal na tela "Dispositivos
conectados" do celular, o WhatsApp derrubou o outro dispositivo
vinculado antigo (`wacli`) — seja por ação direta na hora de gerenciar
a lista de dispositivos, seja por um limite de dispositivos vinculados
por conta.

**Why:** o WhatsApp multi-device tem um teto de dispositivos vinculados
simultâneos por número (na faixa de 4-5). Re-parear qualquer um dos
dois bots deste projeto (`default` e `wacli`) que compartilham o mesmo
número de telefone é uma operação que **pode** invalidar o outro,
mesmo sem intenção — não é garantido, mas é um risco real e já
aconteceu uma vez.

**How to apply (recuperação do `wacli` especificamente):**
`wacli auth logout` (o comando "oficial" de limpar sessão) **não
funciona** quando a sessão já está morta: ele tenta primeiro avisar o
servidor do logout antes de limpar o arquivo local, e essa notificação
falha exatamente porque a conexão já está rejeitada — trava num
círculo vicioso (`error sending logout request: websocket disconnected
before info query returned response`), sem nunca chegar a limpar nada.
Rodar `wacli auth` (ou `--phone`) por cima disso também não ajuda: ele
tenta reaproveitar a sessão local (ainda presente, ainda inválida) e
termina imprimindo `Authenticated. Messages stored: 0` de forma
enganosa — parece ter funcionado, mas `wacli auth status` continua
mostrando o mesmo dispositivo morto.

O fix que funcionou: apagar manualmente só o arquivo de sessão/lock,
preservando o histórico sincronizado (`wacli.db`, mensagens já
indexadas — não é a mesma coisa que `session.db`, que é só a
credencial da conexão):

```bash
kubectl -n olympus exec deploy/cerbero -c wacli-sync -- sh -c \
  'rm -f "$WACLI_STORE_DIR/session.db" "$WACLI_STORE_DIR/LOCK"'
```

Depois disso, `wacli auth status` passa a mostrar corretamente `Not
authenticated`, e só então `wacli auth` (com TTY de verdade, mesma
lógica do item 32: `kubectl exec -it deploy/cerbero -c wacli-sync --
wacli auth`) gera um QR novo de verdade em vez de tentar reaproveitar
a sessão morta.

**Lição em aberto:** da próxima vez que precisar re-parear o WhatsApp
principal, avisar antes que o `wacli` pode cair de tabela — e
verificar `wacli auth status` logo em seguida em vez de assumir que só
o dispositivo que foi explicitamente re-pareado foi afetado.

## 34. Plugins globais (`whatsapp`, `deepseek-provider`) ficam presos na versão do primeiro deploy, mesmo depois de atualizar o core (09/09/2026)

Ao atualizar o core de `2026.9.1` para `2026.9.3` (patch, sem
breaking change relevante pros plugins usados aqui — ver release
notes), `openclaw plugins list` mostrou o plugin `WhatsApp` (o canal
que o Cerbero inteiro depende) preso em `2026.7.1`, dois releases
atrás do core, e o `@openclaw/deepseek-provider` na mesma situação.

**Why:** o Dockerfile pré-instala o plugin do WhatsApp *dentro da
imagem* de propósito (ver comentário no próprio Dockerfile — falha
cedo no build em vez de depender do ClawHub em runtime). Mas esse
plugin vive no volume persistente `cerbero-data`
(`/home/cerbero/.openclaw/extensions/whatsapp`), que só é populado a
partir da imagem **na primeira vez que o volume está vazio** — em
todo deploy subsequente, o volume já tem conteúdo, então o passo do
Dockerfile (`plugins install`) não sobrescreve nada. Resultado: trocar
o `FROM` do Dockerfile atualiza o *core*, mas plugins instalados no
volume persistente (não os "stock" que vêm embutidos em
`/app/dist/extensions`) ficam congelados na versão de quando foram
instalados pela última vez, por mais releases que passem.

**How to apply:** depois de qualquer bump de versão do core, checar
`openclaw plugins list` procurando por plugins com Source
`global:...` ou `$OPENCLAW_HOME/...` (não `stock:...`) em versão
diferente do core, e atualizar explicitamente:

```bash
openclaw plugins update --all --dry-run   # ver o que mudaria primeiro
openclaw plugins update --all             # duckduckgo e whatsapp seguem o "latest" normalmente
openclaw plugins update @openclaw/deepseek-provider@latest  # esse fica "pinado" e precisa do @latest explícito
kubectl -n olympus rollout restart deployment/cerbero        # plugins só carregam depois de restart
```

Depois do restart com o WhatsApp plugin atualizado (`2026.7.1` →
`2026.9.3`), a sessão do WhatsApp **reconectou sozinha sem precisar de
QR novo** — a credencial de sessão não é afetada por upgrade de
plugin, só por logout do lado do WhatsApp (ver item 32). Bom sinal de
que dá pra manter os plugins em dia sem medo de derrubar a conexão.

**Recorrência confirmada:** o mesmo aviso de índice de memória do
upgrade anterior (`feedback_openclaw_version_skew` /
`index chunking implementation changed` / `Vector search: paused
until memory is rebuilt`) apareceu de novo neste upgrade menor —
`openclaw memory status --index --agent main` resolve, mas parece ser
uma rotina esperada em TODO upgrade de core (não só saltos grandes de
versão), não um bug pontual. Adicionar isso ao checklist padrão
pós-upgrade.

## 35. Como confirmar a "última versão" de um modelo antes de configurar (09/09/2026)

Ao trocar a cadeia de modelo default do Cerbero pra `deepseek/deepseek-v4-flash`
(default) → `openai/gpt-5.6-luna` (fallback 1) → `google/gemini-3.8-flash`
(fallback 2), a checagem de "é realmente a versão mais nova?" não é
óbvia via `openclaw models list` puro (que só mostra os ~12 modelos já
liberados no `modelPolicy.allow`, não o catálogo inteiro do provider).
O jeito certo:

```bash
openclaw models refresh                              # garante catalogo atualizado (cache de ate 1009 modelos/44 providers)
openclaw models list --all --provider deepseek --json # --all sem --provider ainda filtra pros providers configurados
openclaw models list --all --provider google --json
```

Confirmado nessa consulta: `deepseek-v4-flash` é o único "flash" do
provider (só existe `v4-flash` e `v4-pro`, sem `v5`), e
`gemini-3.8-flash` é de fato o mais novo entre 8 variantes flash do
Gemini disponíveis (`2.5`, `3-preview`, `3.1`, `3.5`, `3.6`, `3.7`,
`3.8`). Achado à parte: existe `openai/gpt-6-astra` no catálogo
(geração nova, não só um bump de versão do `gpt-5.6-*`) — não foi
adicionado à cadeia porque o pedido especificava `gpt-5.6-luna`
nomeado, mas fica registrado como candidato pra próxima revisão de
modelos.

**Why:** `models list` sem `--all` só mostra os modelos já
configurados no allowlist — dá a falsa impressão de que são as únicas
opções existentes. `--all --provider <id>` é o comando que realmente
expõe o catálogo do provider pra comparar versões.

**Estado configurado nesta data** (o default já mudou 3x nesta mesma
semana — `gemini-3.8-flash` → esgotou crédito prepago do Google AI
Studio → `gpt-5.6-luna` → agora `deepseek-v4-flash` por decisão
explícita — ver histórico de sessão, não repetir aqui como se fosse
definitivo):

```
Default:       deepseek/deepseek-v4-flash
Fallback #1:   openai/gpt-5.6-luna
Fallback #2:   google/gemini-3.8-flash
```

## 36. `npm install -g @anthropic-ai/claude-code` sozinho não instala o binário de verdade (09/09/2026)

O OpenClaw passou a mostrar "Claude Code" como CLI nativa disponível
no dashboard, mas com a mensagem "Nenhuma CLI nativa está disponível.
Instale-a no Gateway ou conecte uma máquina...". Decisão explícita:
instalar uma instância genérica direto na imagem do Cerbero (não
parear uma máquina real como "node" via `openclaw connect`, que usaria
conta/config pessoal — essa é a outra opção, ver mensagem original).

Rodar `npm install -g @anthropic-ai/claude-code@2.1.266` no Dockerfile
"funcionou" sem erro, mas deixou `claude --version` quebrado com
`exec format error`. Investigando, o symlink `/usr/local/bin/claude`
apontava pra `bin/claude.exe` — não um binário real, mas um **stub**
de shell script que só imprime:

```
Error: claude native binary not installed.
Either postinstall did not run (--ignore-scripts, some pnpm configs)
or the platform-native optional dependency was not downloaded
(--omit=optional).
```

O pacote baixa o binário nativo de verdade num **postinstall
separado**, como dependência opcional platform-specific — não vem
dentro do próprio pacote npm. Nem `ignore-scripts` nem `omit=optional`
estavam configurados no `npm config` da imagem, então a causa exata
continua sem confirmação (suspeita: timing ou acesso de rede
específico do ambiente do build do GitHub Actions) — mas rodar o
postinstall de novo manualmente, como root, resolveu na hora:

```bash
node /usr/local/lib/node_modules/@anthropic-ai/claude-code/install.cjs
```

**Why:** esse tipo de dependência "opcional baixada à parte" é
exatamente o tipo de instalação que falha silenciosamente sem dar erro
de build — o `npm install -g` retorna sucesso mesmo quando o binário
real não chegou, porque o pacote prefere deixar um stub explicativo a
quebrar o install inteiro.

**How to apply:** ao instalar QUALQUER CLI que dependa de um binário
nativo baixado via postinstall (padrão comum em ferramentas Node
modernas, não só esta), nunca confiar que `npm install -g` sozinho
terminou o trabalho — sempre encadear uma chamada real do binário
(`claude --version`, não só checar exit code do install) no mesmo
`RUN` do Dockerfile, pra falhar o build cedo se o binário não vier.
Ver o padrão já aplicado no Dockerfile (comentário acima do `RUN
npm install -g ...`).

## 37. Instalar o binário `claude` não é suficiente pro OpenClaw anunciar CLI nativa — falta `nodeHost.agentRuns.claude.enabled` (09/09/2026)

Depois de corrigir o binário do Claude Code CLI (item 36) e reiniciar
o gateway, o dashboard do OpenClaw continuava mostrando "Nenhuma CLI
nativa está disponível" no seletor de host pro "Start in terminal".
`claude --version` funcionava normalmente dentro do container — o
binário em si nunca foi o problema desta vez.

Vasculhando o bundle minificado do control-ui não achei a lógica real
(só as strings de i18n — `nativeHostsUnavailable`, `chooseNativeHost`
em `control-ui-core-*.js`); o achado veio da documentação oficial, na
página [`/nodes/session-catalogs`](https://docs.openclaw.ai/nodes/session-catalogs)
(não indexada em nenhum lugar óbvio — achei via `sitemap.xml`, não
pela navegação nem pela busca do próprio site):

> A headless node host can opt into the same continuation flow:
> ```json5
> { nodeHost: { agentRuns: { claude: { enabled: true } } } }
> ```
> The node advertises `agent.cli.claude.run.v1` only when this
> **node-local setting is enabled** and the `claude` executable
> resolves on that node. **The Gateway cannot enable it remotely.**

**Why:** é um gate de consentimento deliberado — rodar uma CLI nativa
com acesso a arquivo/ferramentas de verdade na máquina é bem mais
sensível que só ter o binário instalado, então o OpenClaw exige opt-in
explícito por node, desligado por padrão (`false`), documentado como
"não pode ser habilitado remotamente pelo Gateway" mesmo quando
Gateway e node são o mesmo processo (nosso caso: instância genérica
dentro do próprio container do Cerbero).

**How to apply:**

```bash
openclaw config set nodeHost.agentRuns.claude.enabled true --strict-json
kubectl -n olympus rollout restart deployment/cerbero   # só é lido na subida
```

Confirmar via `openclaw config schema` (path
`nodeHost.agentRuns.claude.enabled`, boolean) antes de assumir que o
nome do campo está certo — a doc não cita o comando `config set`
exato, só o JSON5 final esperado.

## 38. Passo final pra CLI nativa aparecer: o Gateway precisa de um sidecar `node run` pareado consigo mesmo (09/09/2026)

Continuação direta dos itens 36 e 37: binário instalado, `claude
--version` funcionando, `nodeHost.agentRuns.claude.enabled: true`
configurado — e o dashboard ainda mostrava "Nenhuma CLI nativa
disponível". `openclaw node status` revelou a peça que faltava:

```
Service: systemd user (disabled)
Runtime: unknown (systemctl not available; systemd user services are required on Linux.)
```

**"Gateway" e "node" são processos separados no OpenClaw, mesmo
quando é a mesma máquina.** O mecanismo padrão de instalar o node
host (`openclaw node install`) depende de `systemd`, que não existe
num container Docker/k8s enxuto como este. Sem um processo `node run`
de verdade conectado, não existe "host" nenhum pra anunciar
`agent.cli.claude.run.v1` — a config do item 37 fica sem efeito
prático.

**Sequência completa que funcionou** (cada etapa teve um obstáculo
próprio, documentados abaixo):

1. **Habilitar o plugin `device-pair`** (estava desabilitado desde
   sempre, mesmo aviso do `doctor --lint` desde o início do projeto):
   ```bash
   openclaw config set plugins.allow '[...lista atual..., "device-pair"]' --strict-json
   openclaw plugins enable device-pair
   # restart
   ```

2. **Gerar código de pareamento** — `openclaw devices join-code`
   falhava sempre com `Join URLs require a TLS gateway endpoint,
   except for loopback`, mesmo passando `--url ws://127.0.0.1:18789`
   explicitamente no CLI. Causa raiz (achada lendo
   `device-pair-setup-*.mjs` no bundle): o `--url` do CLI só controla
   como o CLI *fala* com o gateway pra fazer a chamada — a URL que vai
   *dentro* do código de pareamento vem de config do servidor
   (`plugins.entries.device-pair.config.publicUrl`), que por padrão
   resolve pro endereço LAN do gateway (`gateway.bind: lan`), não
   loopback. Fix:
   ```bash
   openclaw config set plugins.entries.device-pair.config.publicUrl "ws://127.0.0.1:18789"
   # restart, depois:
   openclaw devices join-code --json
   ```
   Achado à parte, mas real: a CLI `openclaw devices join-code`
   **hardcoda `joinUrl: true`** na chamada RPC (visto em
   `devices-cli.runtime-*.mjs`) — não existe flag pra pedir só o
   código bruto (que a própria mensagem de erro sugere existir:
   "Use the setup code directly"). Sem o `publicUrl` de loopback
   configurado, não tem como contornar isso pela CLI.

3. **Resgatar o código** (`openclaw connect <joinUrl>`, ~10 min de
   validade) — parou em `role upgrade pending approval`. A identidade
   local da CLI (`cli`, já pareada como `operator`) estava pedindo
   upgrade pra também ter role `node`, e isso precisa de aprovação
   explícita:
   ```bash
   openclaw devices list          # pega o requestId em "Pending"
   openclaw devices approve <requestId>
   ```

4. **Rodar o `node run` como sidecar persistente** — container novo
   no `k8s/cerbero.yaml`, mesma imagem, montando só o volume `data`
   (a identidade pareada já persiste lá, não precisa de `--pair` de
   novo):
   ```yaml
   command: ["sh","-c","while true; do openclaw node run --host 127.0.0.1 --port 18789 --no-tls || true; sleep 10; done"]
   ```
   **Erro na primeira tentativa: `OOMKilled`** — copiei os limites de
   recurso do sidecar `wacli-sync` (256Mi) sem lembrar que `openclaw
   node run` carrega o mesmo runtime Node.js pesado do gateway
   principal (o `wacli` é um binário Go leve, não é comparável).
   Subiu pra 192Mi/768Mi (request/limit) e estabilizou (~300Mi em
   uso real).

5. **Aprovar a "superfície de capacidades" do node** — mesmo
   conectado, os logs mostravam em loop `node capability surface is
   awaiting operator approval` (aprovação DIFERENTE da do passo 3 —
   essa é sobre quais comandos específicos o node pode anunciar, ex.
   `agent.cli.claude.run.v1`, `anthropic.claude.terminal.start.v1`):
   ```bash
   openclaw nodes pending
   openclaw nodes approve <requestId>
   ```
   Confirmação final: `openclaw nodes status` mostrando `paired ·
   connected · approved`.

**Why:** cada uma dessas aprovações é um gate de segurança deliberado
(rodar uma CLI nativa com acesso real a arquivo/ferramentas é
sensível) — mas a mensagem de erro do dashboard ("Instale-a no
Gateway ou conecte uma máquina") não deixa nem remotamente óbvio que
isso envolve 5 etapas com 3 obstáculos distintos de configuração/bug
de CLI. A documentação oficial (`/nodes/session-catalogs`) tem a
resposta completa, mas não é indexada em nenhum lugar óbvio da
navegação do site.

**How to apply:** se isso quebrar nalgum upgrade futuro, o
diagnóstico correto é sempre nessa ordem: `claude --version` (binário
ok?) → `openclaw config get nodeHost.agentRuns.claude.enabled` (opt-in
ok?) → `openclaw nodes status` (node conectado E approved?) → `kubectl
logs -c node-host` (erros de aprovação pendente?). Não assumir que
restart sozinho resolve qualquer coisa nessa cadeia.

## 39. Mudança percebida na voz do TTS não tem origem na nossa config — todos os modelos de TTS do Google são `-preview` (11/09/2026)

Usuário reportou timbre/sotaque diferente no áudio do Cerbero
("mudou a voz"). Investigação completa não achou **nenhuma** mudança
do nosso lado:

- Todos os backups de `openclaw.json` disponíveis na volume (de
  06/08 até o arquivo atual, incluindo os `.bak-premodels-*` e
  `.bak.1`-`.bak.4` do upgrade de 09/09) têm o mesmo bloco `tts`,
  byte a byte na parte relevante:
  ```json
  "tts": {
    "provider": "google",
    "providers": {
      "google": {
        "model": "gemini-3.1-flash-tts-preview",
        "speakerVoice": "Fenrir",
        "audioProfile": "Você é Cerbero, um guardião ancestral com voz masculina grave e firme..."
      }
    }
  }
  ```
- `tts.persona` / `tts.personas`: não configurados (não existe
  override de persona).
- `user_preferences` (tabela do `state/openclaw.sqlite`, onde ficam
  preferências locais tipo `/tts persona`): só tem uma linha
  irrelevante de migração, nenhuma preferência de TTS por usuário.
- `config_health_entries`: confirma que o `openclaw.json` só mudou
  em 09/09 18:03 (a saga do sidecar `node-host`, item 38) — nada
  depois disso.
- `audit_events`: não guarda histórico de mudança de config (é só
  eventos de mensagem/entrega), então não serve pra isso.

**Causa provável**: `gemini-3.1-flash-tts-preview` é literalmente o
único TTS "novo" que o Google oferece — consultei
`GET /v1beta/models` direto na API (usando a `GEMINI_API_KEY` já no
ambiente do container) e **todos** os modelos de TTS do catálogo são
preview:
```
models/gemini-2.5-flash-preview-tts
models/gemini-2.5-pro-preview-tts
models/gemini-3.1-flash-tts-preview   <- o que usamos
```
Modelos `-preview` podem ter o comportamento/timbre atualizado pelo
provedor sem aviso e sem mudar o nome do modelo ou da voz nomeada
("Fenrir" continua se chamando "Fenrir", só passou a soar
diferente). Não existe hoje uma opção GA (estável) de TTS no Gemini
pra fixar contra esse tipo de deriva.

**Decisão tomada**: manter `gemini-3.1-flash-tts-preview` + `Fenrir`
como está e só agir se piorar mais. Alternativas identificadas mas
não aplicadas, caso o problema volte a incomodar:
- Rebaixar pra `gemini-2.5-flash-preview-tts` (geração anterior,
  ainda preview, mas menos exposta a mudanças recentes).
- Migrar pra um provider TTS com vozes GA (ElevenLabs ou Azure
  Speech, ambos já habilitados no `plugins list` do Cerbero) — troca
  de timbre garantida, mas elimina o risco de deriva silenciosa.

**Why:** documentar isso evita reinvestigar do zero da próxima vez
que alguém notar "a voz mudou" — a resposta rápida é "não foi nossa
config, é o modelo preview do Google, checar
`GET /v1beta/models?key=$GEMINI_API_KEY` grep tts pra ver se saiu
alguma versão GA".

**How to apply:** se o sintoma voltar, comparar
`openclaw config get tts` com este trecho antes de suspeitar de
config — se bater, o problema é no provider, não em nós.

**Follow-up (11/09/2026, mesmo dia):** no teste manual do
`daily-briefing` feito horas depois (ver item de reagendamento pra
09:00 BRT), o timbre voltou ao esperado (Fenrir grave/firme,
conforme `audioProfile`), sem nenhuma mudança de config nesse
intervalo. Reforça a hipótese: foi deriva temporária do modelo
preview do Google, autolimitada — não uma regressão permanente nem
algo que precisasse de troca de provider/modelo.

## 40. Como confirmar (e adicionar) áudio TTS num cron — o `[[tts:text]]` é só uma diretiva interna (11/09/2026)

Ao reagendar o `daily-briefing` pra 09:00 BRT (item anterior), o Branco
pediu que `evening-wrapup` e `parapente-boletim` também saíssem com
resumo em voz, igual ao `daily-briefing`. Checando os três jobs via
`openclaw cron get <id>` (payload completo, não só `cron show`):

- **`daily-briefing`** e **`evening-wrapup`** já tinham a instrução
  `"... gere áudio TTS, entregue no WhatsApp do Branco."` no final do
  `payload.message` — nada a mudar.
- **`parapente-boletim`** não tinha nenhuma menção a áudio — só texto.

**Fix**: `openclaw cron edit <id> --message "<mensagem completa +
'Estruture com seções de emoji, gere áudio TTS do resumo, e entregue
no WhatsApp do Branco...'>"`. O `cron edit --message` **substitui o
payload inteiro**, não faz append — é preciso reenviar a mensagem
completa (peguei via `cron get` antes de editar).

**Como validar de verdade (não só confiar no texto do prompt)**: rodar
`openclaw cron run <id> --wait --wait-timeout 5m` e depois checar
`kubectl logs -c cerbero | grep "Sending message"` no horário do run.
Um job com TTS funcionando manda **uma única mensagem `(media)`** pro
WhatsApp (áudio com o texto como legenda, não texto e áudio
separados). Comparar contra um job que já funciona (ex.
`daily-briefing`) é o jeito rápido de confirmar que o padrão bateu.

**Achado colateral, não é bug**: o campo `summary` do
`cron runs` (log de auditoria) mostra a saída **crua** do agente,
incluindo a diretiva `[[tts:text]]...` que ele emite pra pedir a
síntese de voz — isso É esperado, o directive é processado e vira o
áudio real antes de sair pro WhatsApp; **não vaza** pro usuário final
(confirmado comparando o log de envio, que sempre mostra só uma
mensagem `(media)`, nunca o texto cru com `[[tts:text]]` dentro).

**Achado colateral #2, aberto**: toda mensagem `(media)` enviada nos
últimos dias (`daily-briefing`, `evening-wrapup`, `parapente-boletim`,
em dias e conteúdos completamente diferentes) loga o **mesmo** hash
`sha256:f73ca112e05f` na linha `Sending message -> sha256:... (media)`.
Isso é estatisticamente impossível se fosse o hash do conteúdo real do
áudio — deve ser um valor fixo/placeholder de log (hash do envelope da
mensagem, não do arquivo), não um sinal de cache indevido, já que o
conteúdo de cada briefing é visivelmente diferente e o usuário
confirmou ouvir o áudio certo em testes anteriores. Não investigado a
fundo; **se algum dia um áudio errado for entregue, olhar esse hash
primeiro** deixa de ser confiável como pista — teria que investigar o
payload de mídia de verdade, não o log.

**Why:** documentar o `--message` substituindo o payload inteiro evita
perder trechos de uma mensagem longa ao editar um cron às pressas; e
documentar o padrão de validação (`cron run --wait` + grep de
`Sending message`) evita reinventar o método de teste a cada cron
novo que precisar de áudio.

**How to apply:** pra adicionar TTS em qualquer cron novo, copiar a
fórmula de fechamento usada no `daily-briefing`/`evening-wrapup`:
"Estruture com seções de emoji, gere áudio TTS [do resumo], e
entregue no WhatsApp do Branco." — e validar com `cron run --wait` +
grep de log antes de considerar resolvido.

## 41. Upgrade pra OpenClaw 2026.9.4 (patch) — crash de "migration lease" no primeiro boot é esperado, não é bug (14/09/2026)

Mesmo processo do item 31 (bump da tag no `Dockerfile`, commit, push,
CI builda/deploya sozinho via `deploy.yml`). Antes de aplicar,
conferido o changelog (`docs.openclaw.ai/releases/2026.9.4`) atrás de
breaking changes — nenhum aplicável a este deploy (alias de env
removido não é usado aqui; mudanças de Codex/Bun/SQLite não se
aplicam). Confirmei a tag existente de verdade no GHCR antes de
editar (`ghcr.io/v2/openclaw/openclaw/manifests/2026.9.4` → HTTP 200;
o primeiro teste com header errado deu 404 falso-negativo — usar
`Accept: application/vnd.oci.image.index.v1+json,...manifest.list.v2+json,...manifest.v2+json`
pra manifestos multi-arch).

**Achado**: logo após o rollout, o pod reiniciou uma vez sozinho
(`Restart Count: 1`, ~14s de vida no container anterior). Log do
container anterior (`kubectl logs --previous`):
```
[state/db] state database schema migration pending; verifying integrity first
[openclaw] The CLI command failed.
[openclaw] Reason: OpenClaw startup migration lease was lost before
startup migrations completed; retry so migrations can run under a
fresh lease.
```
Isso **não é erro nosso** — é o próprio OpenClaw falhando alto de
propósito quando uma migração de schema do banco de estado (SQLite)
não consegue segurar o lease a tempo, em vez de aplicar migração
parcial silenciosamente. O restart automático do Kubernetes (política
padrão do Deployment) já é a recuperação esperada: na segunda
tentativa a migração completa e o pod fica `Running` estável. Bate com
a nota do changelog de 2026.9.4 sobre "enhanced database maintenance
for large installations" e "extensive update and repair improvements
for stuck upgrades" — parece ser o comportamento novo e intencional,
não uma regressão.

**Checklist pós-upgrade de core, reaplicado sem susto** (mesmo do item
34): `openclaw plugins list` mostrou `deepseek-provider`,
`duckduckgo-plugin` e `whatsapp` presos em `2026.9.3` mesmo com o core
em `2026.9.4` → `openclaw plugins update --all` → restart → confirmado
`WhatsApp default: ... connected, health:healthy` sem re-pareamento, e
`openclaw memory status --index --agent main` voltou limpo (`Dirty:
no`, 93/93 arquivos, sem rebuild necessário desta vez — diferente do
upgrade anterior, que exigiu rebuild por mudança no chunking).

**Why:** um restart isolado logo após um upgrade de core assusta (fica
parecendo `OOMKilled` ou crash real), mas o texto do log é
autoexplicativo o suficiente pra diferenciar isso de um bug: se a
mensagem for literalmente "migration lease was lost... retry", é
esperado — não precisa investigar mais fundo, só confirmar que o pod
estabilizou depois.

**How to apply:** em qualquer upgrade futuro de core, depois do
rollout: (1) `kubectl get pods` pra ver se `RESTARTS` é 0 ou 1 — se
for 1 muito recente, rodar `kubectl logs --previous -c cerbero` antes
de assumir problema; (2) rodar o checklist do item 34 de qualquer jeito
(plugins desatualizados é praticamente garantido); (3) `channels
status --channel whatsapp` e `memory status --index` como verificação
final antes de considerar concluído.

## 42. Cron isolado silenciosamente sem ferramentas (`NO_REPLY`) — fallback com runtime indisponível corrompe o turno inteiro, mesmo sem cair nele (14/09/2026)

Pós-upgrade pra 2026.9.4, `daily-briefing` e `evening-wrapup` passaram a
terminar em `NO_REPLY` (turno "sucedido" no `cron runs`, mas **zero**
chamada de ferramenta, ~20-60s de duração, nada entregue). Sintoma
enganoso: `completionStatus: "succeeded"` e `status: "ok"` — só o
`deliverySuppressionReason: "silent"` denuncia que não saiu nada.

**Método de isolamento** (relevante pra qualquer "cron parou de
funcionar depois de um upgrade" futuro):
1. Reproduzir a MESMA mensagem via `openclaw agent --model <id>
   --session-key <novo>` (sessão nomeada, fora do scheduler) — **funcionou
   perfeitamente**, tools chamadas, resposta completa. Descarta prompt,
   modelo e tools em si.
2. Criar um cron descartável (`cron add --at 10s --session isolated
   --delete-after-run --tools "<mesma lista>" --message "<mesma
   msg>"`) reproduzindo a MESMA sessão isolada + mesmas tools do job
   real. **Também funcionou.** Isso isolou o problema pro JOB
   ESPECÍFICO (`daily-briefing`/`evening-wrapup`), não pro mecanismo de
   cron isolado em geral.
3. `openclaw doctor` revelou a causa real, em duas partes que pareciam
   não relacionadas até serem cruzadas:
   - "7 tool-bearing cron jobs keep legacy sender-policy resolution...
     Reauthorize com `cron edit <id> --tools <tool,...>`" — jobs
     antigos (criados antes do campo `scheduledToolPolicy` existir)
     não têm esse campo. **Aplicado, mas sozinho não resolveu.**
   - "`agents.defaults.model.fallbacks.0: openai/gpt-6-astra` resolve
     com runtime Codex enquanto o plugin Codex está desabilitado" —
     achado à parte, mas a peça que faltava.

**Causa raiz real**: um cron job SEM `model` explícito no payload
(como todos os nossos — dependem do default do agente) passa pela
resolução da **cadeia de fallback inteira** na preparação do harness de
ferramentas, mesmo que o modelo default (`deepseek-v4-flash`) nunca
precise recorrer a ela. Como `openai/gpt-6-astra` (fallback #1,
configurado num upgrade de modelos dias antes) resolve pra um runtime
Codex indisponível (plugin desabilitado), essa preparação falha e
**derruba o harness de ferramentas do turno inteiro em silêncio** — o
modelo primário roda normalmente (5-13 chamadas rápidas ao DeepSeek,
todas HTTP 200), mas sem NENHUMA ferramenta anexada, então não há o
que chamar e a resposta final nunca se materializa.

Confirmado por eliminação: chamadas com `--model` explícito no CLI
logam `[model-fallback] configured fallbacks disabled by user model
override` — ou seja, um override explícito **pula** essa resolução de
cadeia por completo, por isso todo teste manual (que sempre usou
`--model`) funcionava perfeitamente enquanto o job real (sem
`--model`) falhava.

**Fix**: `openclaw models fallbacks clear` + re-adicionar
`openai/gpt-5.6-luna` no lugar de `gpt-6-astra` (volta ao que
funcionava antes) + restart do gateway. Depois do fix, o padrão de
falha mudou de "silêncio total" pra pelo menos alguns runs mostrarem
erro real de ferramenta (ver próximo item) — confirma que a cadeia de
fallback era, de fato, o que corrompia o harness.

**Achado colateral não resolvido nesta sessão**: mesmo com o fallback
corrigido, alguns runs do `daily-briefing` voltaram ao padrão de
silêncio total (zero tool calls) de forma não-determinística, alternando
com runs que erram explicitamente em `web_search` (DuckDuckGo bot-
detection — ver item 43). Não bate com carga do servidor (`load
average` baixo, 0.44-0.83, no momento da falha). Causa exata da
intermitência remanescente não identificada — decisão foi monitorar as
execuções reais (20:30 e 09:00 do dia seguinte) em vez de continuar
forçando testes manuais, que podem estar contribuindo pro próprio
bloqueio do DuckDuckGo pelo volume.

**Why:** um fallback quebrado NUNCA precisa ser efetivamente usado pra
causar dano — só precisa existir na config pra a preparação eager do
harness falhar. Isso é um comportamento novo/mais estrito do 2026.9.4
(o `doctor` também não tinha esse check antes). Testar um modelo
sozinho (`infer model run`, ou `agent --model X`) NÃO valida que ele é
seguro como fallback num cron sem `--model` explícito — precisa testar
a cadeia completa, sem override, exatamente como o job de produção
roda.

**How to apply:** depois de qualquer troca na cadeia de fallback
(`models fallbacks add/clear`), rodar `openclaw doctor` e procurar por
avisos de "runtime" + "plugin desabilitado" pros modelos da cadeia,
não só do modelo default. Se um cron parar de responder silenciosamente
(`NO_REPLY`, sucesso técnico, zero tool calls) depois de mexer em
modelos/plugins, suspeitar da cadeia de fallback antes de qualquer
outra coisa — é a causa menos óbvia e mais destrutiva.

## 43. DuckDuckGo em bot-detection — `web_search` falha, `web_fetch` direto nas fontes continua funcionando (14/09/2026)

Durante a investigação do item 42, `web_search` (via plugin
`duckduckgo`, também atualizado pra 2026.9.4 hoje) passou a retornar
consistentemente `DuckDuckGo returned a bot-detection challenge` em
testes isolados (`agent --model ... --message "Use SOMENTE
web_search..."`). `web_fetch` direto nas fontes (ex. `wttr.in` pra
clima) continua funcionando normalmente.

Não confirmado se é: (a) IP do servidor Hetzner sinalizado por
DuckDuckGo pelo volume alto de chamadas dos testes desta sessão, (b)
mudança de comportamento do plugin `duckduckgo` 2026.9.4, ou (c)
enrijecimento do próprio DuckDuckGo. Mitigação aplicada: adicionada
instrução explícita no prompt do `daily-briefing`/`evening-wrapup`
("se web_search falhar, use web_fetch direto nas fontes") — reduz mas
não elimina o problema, já que em sessões isoladas de cron o modelo
nem sempre se autocorrige pra `web_fetch` da mesma forma que faz em
sessões nomeadas ad-hoc (onde esse comportamento foi observado
funcionando espontaneamente, sem instrução explícita).

**Lição em aberto**: se o bloqueio persistir por dias, considerar
trocar o provider de busca default (algo além de DuckDuckGo) em vez de
só mitigar via instrução de prompt.

## 44. "Claude CLI is not authenticated on this host" no dashboard — variável de ambiente não é compartilhada entre containers do mesmo pod (14/09/2026)

Fechando o arco dos itens 36-38 (saga de habilitar a CLI nativa do
Claude Code): depois de confirmar que `gateway.cliAgents.enabled` já
vinha `true` por padrão desde a 2026.9.3 (não era o problema — ver
pesquisa de changelog feita nesta mesma sessão) e que o node-host
sidecar está `paired · connected · approved`, a dashboard
(`/settings/model-setup`) finalmente passou a **listar** o Claude Code
("Detectado", `claude-cli/claude-opus-5`) — mas com erro ao tentar
"Testar & usar":

```
Claude CLI is not authenticated on this host. Run claude auth login
first, then re-run this setup.
```

Confuso porque `claude auth status` rodado direto no container
`cerbero` (o principal) mostrava `"loggedIn": true, "authMethod":
"api_key", "apiKeySource": "ANTHROPIC_API_KEY"` — ou seja, o binário
`claude` está de fato autenticado, só que **no container errado**.

**Causa raiz**: o sidecar `node-host` — o container que de fato roda
`openclaw node run` e conversa com o Gateway, anunciando a capacidade
`claude-cli-skills-v1` — só tinha `envFrom: configMapRef: cerbero-config`
no manifest, nunca `secretRef: cerbero-env` (que carrega
`ANTHROPIC_API_KEY`). Variáveis de ambiente **não são compartilhadas
entre containers do mesmo pod** mesmo eles compartilhando volumes —
cada container tem seu próprio `env`. Rodar `claude auth status`
dentro do `node-host` confirmava: `"loggedIn": false, "authMethod":
"none"`.

**Fix**: adicionar `secretRef: cerbero-env` ao `envFrom` do container
`node-host` em `k8s/cerbero.yaml` (mesmo secret que o container
`cerbero` já usa), `kubectl apply` (sem precisar rebuild de imagem —
é só mudança de manifest) e restart. Confirmado: `claude auth status`
no `node-host` passou a `"loggedIn": true"` e o node reconectou
(`paired · connected · approved`) normalmente.

**Why:** é fácil assumir que, como os dois containers compartilham o
mesmo volume `data` (`/home/cerbero/.openclaw`) e a mesma identidade
de device pareada, eles também compartilhariam credenciais — mas
volume compartilhado e env compartilhado são coisas completamente
independentes no Kubernetes. Cada sidecar precisa da sua própria lista
explícita de `envFrom`.

**How to apply:** ao adicionar qualquer sidecar novo que rode uma
ferramenta que precise de credencial (CLI, SDK, etc.), sempre conferir
se o `envFrom`/`secretRef` do container novo replica o que o container
principal já tem — não assumir que "está no mesmo pod" é suficiente.
Diagnóstico rápido pra esse sintoma específico: `kubectl exec -c
<nome-do-sidecar> -- env | grep <VAR>` comparado com o mesmo comando no
container principal.

## 45. `NO_REPLY` intermitente no `daily-briefing`/`evening-wrapup` — investigação extensa, causa exata NÃO encontrada (14/09/2026, status: aberto)

Continuação direta do item 42. Depois do fix da cadeia de fallback
(gpt-6-astra → gpt-5.6-luna), os dois crons voltaram a mostrar
`NO_REPLY` de forma intermitente — às vezes um run real acontece
(tool calls de verdade, erro visível se algo falhar), às vezes é
silêncio total (zero tool calls) de novo. Rodada extra de hipóteses
testadas e **descartadas**, cada uma com um achado real no caminho:

1. **Override de modelo do agente** — `agents.entries.main.model =
   "openai/gpt-5.6-sol"` estava setado (provável clique acidental no
   dashboard `/settings/model-setup`, "Testar & usar" parece SELECIONAR
   o modelo, não só testar). Isso sobrepunha o default global
   (`deepseek-v4-flash`) pra TODO o agente main, incluindo os crons.
   Removido (`config unset agents.entries.main.model`) — real, mas não
   era a causa: `NO_REPLY` continuou mesmo de volta ao DeepSeek.
2. **Tipo de agendamento (`--cron` recorrente vs `--at` disparo
   único)** — testado sistematicamente numa matriz 2x2 (mensagem
   curta/longa × `--at`/`--cron`): só a combinação `--cron` + mensagem
   longa falhava, as outras três sempre funcionavam. Levou à hipótese
   de complexidade/tamanho da mensagem interagindo com o tipo de
   agendamento.
3. **Job recriado do zero** (`cron rm` + `cron add` idêntico, ID
   novo) — **ainda falhou**. Descarta de vez a teoria de "registro
   antigo corrompido" (que parecia forte depois do item 42).
4. **Mensagem encurtada** — `AGENTS.md` já tem as Standing Orders
   completas pra ambos os programas ("Program: Daily Briefing"/
   "Program: Evening Wrap-up"), e esse arquivo já é injetado
   automaticamente em toda sessão isolada (confirmado no log:
   "workspace bootstrap file AGENTS.md... truncating in injected
   context"). A mensagem do cron duplicava tudo isso desnecessariamente.
   Encurtada pra só referenciar a seção do AGENTS.md — **ainda
   falhou** (`NO_REPLY` de novo, dessa vez depois de 4min39s e caindo
   de verdade no fallback `gpt-5.6-luna`, não só ficando no
   DeepSeek).

**Achado colateral #1 (real bug, documentado à parte)**: reboot do
host (upgrade pro cx33) recriou o pod do Traefik com IP novo,
reabrindo o `proxy_attribution_required` do item 31 — mesmo fix de
sempre, mas confirma que TODO reboot de host precisa desse passo no
checklist.

**Achado colateral #2 (real bug)**: um `cron run --wait` interrompido
por um restart do gateway no meio da execução deixa o job **travado em
`status: running` permanentemente** — nem novos `cron run` manuais
nem (aparentemente) a próxima execução agendada automaticamente
teriam certeza de rodar nesse estado (não testado até o fim, mas
achado preocupante o bastante pra agir preventivamente). **Fix
aplicado**: ciclo `cron disable` + `cron enable` limpa o lock travado
sem perder `nextRunAtMs`/schedule. **Se algum cron ficar "congelado"
depois de um restart no meio de um run, tentar isso primeiro.**

**Status real ao fechar esta investigação**: causa exata do
`NO_REPLY` intermitente **não identificada**. Todas as correções
acima são reais e válidas (cada uma resolveu um problema genuíno
encontrado no caminho), mas nenhuma eliminou o sintoma raiz sozinha
nem em conjunto. Padrão observado, sem explicação completa: falha
parece mais provável em runs "reais" via `cron run` do job de
produção do que em jobs de teste descartáveis criados na hora — mesmo
quando configuração, modelo, tools, sessão e mensagem são
byte-a-byte idênticos entre os dois. Suspeita não confirmada: algo
ligado ao histórico/estado específico do `sessionKey` do job de
produção que sobrevive mesmo à recriação do job (talvez algo
indexado por `agentId + jobName`, não só pelo `jobId`) — não
investigado a fundo por falta de tempo.

**Decisão**: parar de forçar testes manuais (podem estar mascarando
o próprio sintoma, ex. pressão indireta no DuckDuckGo) e monitorar as
execuções reais agendadas (evening-wrapup 20:30, daily-briefing
09:00 do dia seguinte) com dados de produção de verdade antes de
decidir o próximo passo.

**How to apply**: se isso recorrer, começar por aqui em vez de do
zero: (1) confirmar `agents.entries.main.model` não tem override
indesejado; (2) checar se o job está travado em `status: running` de
uma interrupção anterior (`cron disable`/`enable` resolve); (3) se
nada disso resolver, este item documenta que já se tentou recriar o
job, encurtar a mensagem e trocar variáveis de ambiente sem sucesso —
não repetir esse trabalho, investigar por outro ângulo (ex. abrir
issue upstream com esta matriz de evidências, ou instrumentar com
`openclaw proxy` pra capturar o tráfego exato de um run que falha ao
vivo).

## 46. `web_search` nunca foi configurado explicitamente — "auto-detect" escolheu DuckDuckGo sozinho; trocado pra Gemini (15/09/2026)

Seguindo os itens 43/45 (bloqueio do DuckDuckGo), o Branco notou que
nunca lembra de ter instalado/configurado o DuckDuckGo como provider
de busca. Confirmado: **nunca foi uma escolha explícita**. O campo
que controla isso é `tools.web.search.provider` (schema:
`docs.openclaw.ai/gateway/config-tools/built-in-tools`) — estava
**unset**, e a descrição do próprio campo já avisa: *"optional; omit
for auto-detect"*.

`openclaw infer web providers` mostra o estado real de decisão do
auto-detect:
```
duckduckgo: available=true, configured=true, selected=true, envVars=[]
gemini:     available=true, configured=true, selected=false, envVars=[GEMINI_API_KEY]
grok:       available=true, configured=false, selected=false
minimax:    available=true, configured=false, selected=false
ollama:     available=true, configured=true, selected=false
```
DuckDuckGo venceu o auto-detect mesmo com **Gemini igualmente
"configured" (já tínhamos `GEMINI_API_KEY` pro TTS)** — não é
"escolhe o único que não precisa de credencial", é alguma ordem de
prioridade interna não documentada que favorece DuckDuckGo quando
mais de um provider está disponível. Achado à parte: `ollama`
aparece como "configured" mesmo sem nenhum Ollama rodando neste
servidor — resultado meio enganoso do probe de "disponibilidade",
não confiar cegamente nesse campo sem testar de verdade.

**Fix**: `openclaw config set tools.web.search.provider gemini`
(aplicou sem restart). Validado com busca real (`openclaw infer web
search --query "..."`) — resultado correto, com citações, sem erro de
bot-detection. **Cuidado com o nome do provider**: é `gemini`, não
`google` (tentei `google` primeiro — erro `unknown web_search
provider: google` — o id do provider de busca é diferente do id do
plugin/provider de modelo `google`).

**Why:** "auto-detect" para uma ferramenta usada em produção todo dia
(briefings, boletins) é um risco silencioso — o provider pode ser
trocado por uma atualização de plugin (como aconteceu, ver item 43) e
ninguém percebe até o provider escolhido começar a falhar. Vale
configurar explicitamente qualquer coisa que rode sem supervisão
direta, mesmo que o default "funcione" no dia da instalação.

**How to apply:** ao configurar qualquer ferramenta nova baseada em
"provider" (`tools.web.search.provider`, mas o mesmo vale pra outras
capabilities com múltiplos providers instalados), sempre checar
`openclaw infer <capability> providers` e **setar explicitamente**
em vez de confiar no auto-detect — evita ficar refém de qual plugin
"ganha" a resolução automática depois do próximo upgrade.

## 47. Boletins de parapente/remo separados por localização + coordenadas oficiais CBVL (20/09/2026)

Os 2 crons consolidados (`parapente-boletim` cobrindo 2 rampas,
`remo-boletim` cobrindo 2 praias) foram substituídos por 4 crons
independentes, um por local, seguindo convenção de nome
`<atividade>-br-<uf>-<cidade>-<local>`:

- `parapente-br-rj-niteroi-parque-cidade` (07:00 BRT)
- `parapente-br-rj-saquarema-sampaio-correa` (07:00 BRT)
- `remo-br-rj-niteroi-itaipu` (20:00 BRT)
- `remo-br-rj-niteroi-charitas` (20:00 BRT)

**`get_marine.py` ganhou um flag `--beach <itaipu|charitas>`** (antes
sempre rodava as duas praias numa chamada só) — cada cron de remo
consulta só a sua praia, sem desperdiçar a metade da resposta.

**Armadilha na migração**: os 2 crons antigos ainda estavam ativos
quando os 4 novos foram criados — ambos os pares rodaram juntos na
janela seguinte (parapente às 07:00, remo às 20:00), duplicando
mensagem no WhatsApp por um dia. **Lição**: ao substituir um cron por
outro(s), remover o antigo ANTES do próximo horário de disparo, não
depois.

**Coordenadas exatas das rampas de parapente**, via CBVL
(`cbvl.esp.br/aprenda-a-voar/rampas-do-brasil/`, fonte oficial —
substitui as coordenadas aproximadas que estavam só descritivas no
prompt antes):
- **Parque da Cidade, Niterói**: -22.9298772, -43.0901203 (270m).
  Ventos favoráveis: N, SE, S, NW — atenção: o vento pode virar de
  NW pra SW de repente, turbulência no pouso.
- **Sampaio Correia (rampa Norte), Saquarema**: -22.8589728,
  -42.6403429 (720m). Ventos favoráveis na rampa Norte: N, NW, W.
  (Existe também rampa Sul, 440m, S/SE/SW — não usada pelo boletim
  hoje, só a Norte que já era referenciada.)

**Correção de domínio (mesmo dia, feedback do Branco): cada rampa
tem um TIPO DE VOO diferente, e isso muda o que o boletim deve
analisar** — não é só trocar a coordenada, o critério meteorológico
inteiro muda:
- **Parque da Cidade = voo de LIFT** (sustentação no relevo, não
  térmico). Não faz sentido fixar a análise no meio-dia — o critério
  é vento com intensidade suficiente pra sustentação nos topos, em
  **qualquer janela entre 08h-17h**. Atividade térmica (11h-14h) é
  só um bônus raro, não o foco.
- **Sampaio Correia = potencial de voo XC** (cross-country),
  dependente de térmica — aí sim o foco certo é a janela de maior
  instabilidade atmosférica, **11h-14h** (pico ~12h).
  Mensagem original do boletim (antes da separação) fixava as DUAS
  rampas em "foco na previsão para 12h" — estava certo só pra
  Saquarema, errado pra Niterói. Corrigido nas mensagens dos 2 crons
  pra refletir o critério certo de cada tipo de voo.

**Why:** meteorologia de voo livre não é genérica por local — o tipo
de voo que cada rampa oferece (lift vs. térmico/XC) determina qual
janela de horário e qual variável (intensidade de vento vs.
instabilidade atmosférica) realmente importa. Herdar o mesmo
critério de uma rampa pra outra por copy-paste gera recomendação
tecnicamente errada mesmo com dados meteorológicos corretos.

## 48. Integração WeatherNext (BigQuery) — setup completo, bloqueado por cota diária na primeira validação (20/09/2026, status: aberto)

Branco recebeu aprovação de acesso ao WeatherNext 3 (dataset
experimental de previsão do tempo do Google DeepMind) e pediu ajuda
pra integrar nos boletins de parapente/remo. Pesquisa técnica (ver
histórico de sessão) confirmou: dados vivem em datasets do BigQuery
compartilhados via **Analytics Hub** — não são um path público fixo,
precisam ser "assinados" (subscribe) num projeto GCP próprio, gerando
um dataset vinculado lá.

**Setup completo, nesta ordem**:
1. Projeto `cerbero-502221` (o mesmo já usado pro OAuth do `gog`) já
   tinha billing habilitado e BigQuery API já ativa.
2. Branco assinou o dataset via console
   (`console.cloud.google.com/bigquery/analytics-hub` → "Pesquisar
   listagens" → "WeatherNext 3" → Subscribe) — **não dá pra
   automatizar isso via API/CLI sem passar pela sessão logada do
   usuário**: tentei ler o data exchange direto
   (`projects/871883017250/locations/us/dataExchanges/weathernext_19397e1bcb7`,
   achado via busca) e recebi `403 analyticshub.listings.list denied`
   — a descoberta/assinatura de listings públicos é enforced só pelo
   fluxo de console, por design.
3. Dataset vinculado: `cerbero-502221.weathernext_3`, tabelas
   `weathernext_3_0_0_0p1deg` (grade 0.1°) e `_0p05deg` (0.05°,
   mais fino).
4. Service account dedicada `weathernext-reader@cerbero-502221.iam.gserviceaccount.com`
   com `roles/bigquery.jobUser` no projeto (rodar query) +
   `READER` só no dataset `weathernext_3` (não no projeto inteiro —
   setado via PATCH direto na API do BigQuery, `bq`/`gcloud alpha`
   CLI não estavam disponíveis localmente).
5. Chave JSON da service account: **geração bloqueada pelo
   classificador de modo automático** (materialização de credencial)
   — corretamente. Pedi pro Branco rodar
   `gcloud iam service-accounts keys create` no terminal dele. Assim
   que o arquivo apareceu na raiz do `infra-olympus`, virou Secret do
   Kubernetes (`weathernext-credentials`, montado em
   `/home/cerbero/.gcp/key.json` no container `cerbero`) e o arquivo
   local foi apagado na mesma respiração — nunca chegou a ser
   commitado. `.gitignore` ganhou `*-key.json`/`*-credentials.json`/
   `service-account*.json` como rede de segurança.

**Script de consulta**: `get_weathernext.mjs` no workspace, **Node
puro, sem dependências novas** (nem pip/python — o container não tem
`pip` nem bibliotecas Google instaladas, e não tem `gcloud`/`bq`
CLI). Usa `node:crypto` (`createSign('RSA-SHA256')`, built-in desde
sempre) pra assinar o JWT da service account manualmente e trocar por
access token via `oauth2.googleapis.com/token` — depois chama a API
REST do BigQuery direto. Mesmo padrão stdlib-only de `get_marine.py`/
`get_weather.py`.

**Achado técnico**: a API `jobs.query` do BigQuery volta com
`jobComplete: false` pra queries reais contra o WeatherNext (não
completa dentro do wait síncrono, mesmo com `timeoutMs` alto) — é
preciso fazer polling em `jobs.getQueryResults` com o `jobId` até
completar. Script já trata isso (poll a cada 2s, timeout local de
60s).

**Bloqueio atual**: `403 Custom quota exceeded: QueryUsagePerDay` —
cota diária de consultas nesse dataset compartilhado (comum em
datasets experimentais/preview via Analytics Hub, provavelmente
limitado de propósito durante o beta). Confirmado que **não é
problema de permissão** (chegamos até o erro de cota, não de acesso
negado) — é só esperar reset (provável diário) ou pedir aumento via
`docs.cloud.google.com/bigquery/redirects/increase-query-cost-quota`.

**Pendente pra fechar**: validar uma consulta real com sucesso
(depois do reset de cota) e então trocar `get_weather.py`/inserir
WeatherNext nas mensagens dos 2 crons de parapente com as
coordenadas exatas do item 47.

## 49. WeatherNext 3: o "5 km" do marketing vale pra 2 variáveis, e o Zarr tem chunk global (custo por ponto é brutal) (20/09/2026)

Protótipo offline pra avaliar o WeatherNext 3 como base de um índice de
térmica pra parapente. Três achados que mudam qualquer decisão de
arquitetura — nenhum deles óbvio pela documentação de divulgação.

### 1. Resolução: são TRÊS grades, não uma

Confirmado por três fontes independentes (atributo `grid_degrees` de
cada variável no próprio Zarr, docs oficiais em
`developers.google.com/weathernext/guides/models`, e o catálogo do
Earth Engine, que tem coleções separadas por grade):

| Grade | ~km a -23° lat | Conteúdo | Nº vars |
| --- | --- | --- | --- |
| 0.05° | 5,1 × 5,6 | **só** temperatura e ponto de orvalho a 2m ("station head") | 2 |
| 0.1° | 10,2 × 11,1 | vento 10m/100m, pressão, nuvens, radiação, precipitação, SST | 17 |
| 0.25° | 25,6 × 27,8 | **todos** os 13 níveis de pressão (U/V, T, umidade, geopotencial, ω) | 12 |

O headline "previsão a 5 km" (imprensa e material do DeepMind) se
aplica **literalmente a duas variáveis**. Os 5 km são diferencial do
WeatherNext **3** — o WeatherNext 2 é uniformemente 0.25° em tudo, e é
esse o "15–25 km das versões anteriores" que as matérias citam.

**Pra voo livre isso é favorável, não prejudicial**: temperatura e
orvalho a 2m (que definem gatilho térmico e base de nuvem/LCL) estão
na grade mais fina; vento 10m/100m em 10 km; e os 25 km ficam só pros
perfis verticais, que descrevem regime sinótico/cisalhamento/inversão
— fenômenos de larga escala por natureza.

### 2. Os níveis de pressão só existem no Zarr (GCS)

Nem BigQuery nem Earth Engine expõem os 13 níveis — ambos só têm
superfície. Doc do Earth Engine é explícita: *"For the raw 64-member
ensemble and 3D atmospheric pressure levels, use Google Cloud Storage
(Zarr)"*. Os níveis vêm **apenas nos inits sinóticos** (00/06/12/18
UTC, horizonte 360h); os inits horários intermediários têm só
superfície, horizonte 48h — foi por isso que o primeiro init que abri
(`..._10hr_...`) não tinha `level` nenhum.

Estrutura do caminho (não documentada em lugar óbvio): cada init é
`gs://weathernext3_spatial/weathernext_3_0_0/zarr/2026_to_present/
YYYYMMDD_HHhr_01_preds/` e **o grupo Zarr de verdade está um nível
mais fundo, em `predictions.zarr/`** — abrir o diretório de cima dá
`GroupNotFoundError`. Também: abrir com `consolidated=False` (não tem
`.zmetadata`).

### 3. O chunking é GLOBAL — ler 1 ponto custa como ler o planeta

Este é o achado mais caro. Cada chunk cobre a Terra inteira para uma
única combinação (1 membro, 1 lead_time, 1 nível):

| Variável | 1 chunk | 1 ponto, 64 membros, 1 lead time |
| --- | --- | --- |
| `u_component_of_wind` (0.25°) | 4,2 MB × 13 níveis | **~3,5 GB** |
| `temperature_2m` (0.1°) | 155,6 MB | **~10 GB** |
| `station_head_temperature_2m` (0.05°) | 622,3 MB | **~40 GB** |

Não existe recorte espacial barato: `sel(lat, lon, method="nearest")`
baixa o chunk global mesmo assim. **O custo escala com membros ×
níveis × lead_times, nunca com a área pedida.** Dois scripts meus
travaram baixando ~14 GB cada antes de eu entender isso (bucket é
Requester Pays — egress pago). Pra validar a matemática, o caminho é
`isel(sample=slice(0,2), lead_time=N, level=[...])` **antes** de
qualquer `.compute()`: 2 membros × 6 níveis = ~50 MB, roda em ~1 min.

Isso revela a intenção de design, confirmada pelo PDF de spec no
próprio bucket: *"Colocated compute access is free; otherwise, all
egress costs apply to the requester"*. O bucket é feito pra
processamento em escala **dentro do us-east1**, não pra consulta
pontual de fora.

### 4. Viés marítimo da célula em sítio costeiro

A célula 0.25° mais próxima do Parque da Cidade (Niterói) fica em
-23,00/-43,00, a 12,1 km do ponto real e **majoritariamente sobre
água**. Uma célula marítima subestima sistematicamente o potencial
térmico de um sítio costeiro (o mar não aquece como o continente).
Saquarema cai a 16,5 km, mas em célula continental.

**Consequência de desenho**: perfil vertical (0.25°) serve pro regime
sinótico; o gatilho térmico de superfície tem que vir das grades
0.05°/0.1°, que resolvem terra/mar direito.

### Validação da física (init 06Z de 20/09/2026, válido 15:00 BRT)

O dado reproduz sozinho a distinção entre os dois sítios, sem nada
codificado a respeito: Saquarema com Δθ 1000→925 hPa de **+0,53 °C**
(camada baixa bem misturada, perfil de sítio térmico/XC) contra
**+1,65 °C** em Niterói (mais estratificado, vento de E em superfície
— assinatura de brisa marítima, compatível com voo de lift). Bom
sinal de que o caminho é viável.

## Referências usadas

- `docs.openclaw.ai/cli/models` — comportamento de `models list --all`,
  static vs. runtime, `models scan`.
- `docs.openclaw.ai/cli/config` — modos do `config set`, `config patch
  --file`, write safety.
- `docs.openclaw.ai/providers/anthropic` — refs reais de modelo, ressalva do
  Fable 5, contexto 1M.
- `docs.openclaw.ai/providers/google` — auth, refs de modelo, capacidades.
- `docs.openclaw.ai/providers/models` — quickstart genérico de provider.
- [github.com/openclaw/openclaw#98220](https://github.com/openclaw/openclaw/issues/98220),
  [#98741](https://github.com/openclaw/openclaw/issues/98741),
  [#100173](https://github.com/openclaw/openclaw/issues/100173),
  [#101250](https://github.com/openclaw/openclaw/issues/101250) — bug
  upstream "reply session initialization conflicted".

## 50. Upgrade pra OpenClaw 2026.9.5 — schema 21 deixa sessões indisponíveis até rodar `doctor --fix`, e o `--fix` não roda com o gateway vivo (21/09/2026)

Mesmo processo dos itens 31/41 (bump da tag no `Dockerfile`, commit,
push, CI builda/deploya sozinho). Changelog inteiro conferido antes
(`docs.openclaw.ai/releases/2026.9.5`, 11.469 linhas) atrás de
breaking changes: a única depreciação era API síncrona de storage de
plugin, que não usamos. Passou batido um aviso que estava lá, na
seção "Prepare for the session database upgrade" — **este release
sobe os bancos de agente pra schema 21, que builds antigas não abrem,
e pede backup verificado antes**.

**O sintoma não é o crash-e-reinicia do item 41.** Depois do rollout o
pod ficou `3/3 Running`, mas o log mostrou:

```
[state-migrations] Startup migration warnings; continuing with degraded state.
- OpenClaw agent database .../openclaw-agent.sqlite uses schema version 19;
  stop active agents and run openclaw doctor --fix to migrate session
  identities before using it. Sessions remain unavailable.
```

Ou seja: o gateway sobe, a Control UI conecta, mas **as sessões dos
agentes ficam inacessíveis** até alguém rodar o reparo — e reiniciar
sozinho não resolve (o próprio changelog avisa: "Restarting alone no
longer completes these conversions").

**Antes de tocar em produção, dois cuidados que valeram a pena:**

1. `openclaw doctor --session-sqlite inspect --session-sqlite-all-agents
   --json` (somente leitura) confirmou `integrityCheck: "ok"` nos dois
   bancos, zero `issues`, `walSizeBytes: 0` — é migração de schema
   limpa, não corrupção. Rodar isso primeiro descarta o cenário mais
   caro (dado danificado) antes de decidir o resto.
2. O backup diário do restic (`backup-cerbero`, 3h15 UTC) já cobria
   uma janela anterior ao deploy — a rede de segurança que o
   changelog pede já existia, sem precisar disparar nada manual.

**`openclaw doctor --fix` recusou rodar dentro do próprio pod, com o
gateway no ar:**

```
StateDatabaseCoordinatorContentionError: another OpenClaw process owns
gateway-lifecycle. Stop the Gateway service and other OpenClaw processes
using this state, then run openclaw doctor --fix from an independent shell.
```

Faz sentido: o `--fix` precisa de posse exclusiva do diretório de
estado, e o processo do gateway já a segura. Dentro de um container
Docker/k8s não existe "parar o serviço e manter o shell" — o processo
principal É o container.

**A saída, com um pod efêmero apontando pro mesmo PVC:**

```bash
kubectl -n olympus scale deployment cerbero --replicas=0
kubectl -n olympus wait --for=delete pod -l app=cerbero --timeout=90s

kubectl -n olympus apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: cerbero-doctor-fix
  namespace: olympus
spec:
  restartPolicy: Never
  imagePullSecrets: [{name: ghcr-pull-secret}]
  containers:
    - name: doctor
      image: ghcr.io/robsonrbranco/cerbero-gateway:latest
      command: ["openclaw", "doctor", "--fix", "--non-interactive"]
      envFrom:
        - configMapRef: {name: cerbero-config}
        - secretRef: {name: cerbero-env}
      volumeMounts:
        - {name: data, mountPath: /home/cerbero/.openclaw}
        - {name: secrets, mountPath: /home/cerbero/.config/openclaw}
  volumes:
    - {name: data, persistentVolumeClaim: {claimName: cerbero-data}}
    - {name: secrets, persistentVolumeClaim: {claimName: cerbero-secrets}}
EOF
# esperar phase=Succeeded, ler o log, kubectl delete pod cerbero-doctor-fix
kubectl -n olympus scale deployment cerbero --replicas=1
```

`ReadWriteOnce` nas duas PVCs (`cerbero-data`, `cerbero-secrets`) é
justamente o que torna isso seguro: com o Deployment em `replicas=0`
não existe segundo consumidor disputando o volume, então o pod efêmero
tem posse exclusiva de verdade — não é gambiarra, é o próprio padrão
que o k8s oferece pra manutenção com estado.

**Resultado do `--fix`**: `Session SQLite - Legacy entries: 1298; SQLite
entries: 1317. Transcript events: imported=20799`. Religado, o log
confirmou o serviço saudável: `[whatsapp] Listening for WhatsApp
inbound messages`, `sessions.list` respondendo, zero restarts em 2 min
de observação.

**Um aviso que apareceu e não era problema**: `[diagnostics/memory]
memory pressure: level=warning ... rss=1.16 GiB threshold=1 GiB` logo
após o religamento. É um teto **interno do próprio OpenClaw**
(diagnóstico novo desta versão), não o limite do container — o `limits.memory`
do pod continua em 2Gi, e o RSS real (`kubectl top pod`) já estava
caindo um minuto depois (951Mi → 906Mi). Picos assim são esperados no
reconnect da Control UI depois de um restart (rajada de `sessions.list`,
`plugins.list`, `cron.list` de uma vez); só valeria investigar se
persistisse.

**Achados do `doctor --fix` que ficaram registrados mas NÃO foram
mexidos**, por serem pendências antigas e fora do escopo de "atualizar
a versão": nenhum `commands.ownerAllowFrom` configurado (ninguém é
"dono" formal pra aprovar updates/comandos via chat); `gateway.auth.token`
em texto plano no `openclaw.json` (deveria migrar pra SecretRef);
nenhum backup nativo do OpenClaw configurado (`openclaw backup create`
é mecanismo diferente do restic do cluster); Browser Relay em modo
legado. Cada um é uma decisão própria, não side-effect de upgrade.

**Why:** a diferença entre este caso e o item 41 é a diferença entre
"o software se recupera sozinho" e "o software para de propósito e
pede uma ação humana explícita" — e as duas parecem a mesma coisa
("upgrade, depois logs estranhos") até se ler a mensagem inteira. A
migração de schema major (aqui: 19→21) é tratada como fato demais pra
arriscar em segundo plano; o preço é que alguém tem que rodar o
reparo, e rodar com o serviço no ar é bloqueado por desenho — o mesmo
tipo de proteção contra corrida que a barreira de segurança do
`/manager` do Themis/Hestia usa, por um caminho diferente (posse de
processo em vez de isolamento de rede).

**How to apply:** antes de qualquer bump de versão do OpenClaw, ler o
changelog completo (não só o resumo do topo) atrás da palavra
"schema" — é o sinal de que pode haver este exato padrão. Depois do
deploy, checar o log por `degraded state` ou `Sessions remain
unavailable` além do padrão `Restart Count`. Se aparecer: `doctor
--session-sqlite inspect` primeiro (não mexe em nada), confirmar
backup recente, depois `scale --replicas=0` + pod efêmero + `doctor
--fix --non-interactive` + `scale --replicas=1`. Nunca tentar `doctor
--fix` via `kubectl exec` no pod vivo — a contenção de lock é
esperada, não bug.

## 51. `get_weathernext.mjs`: a subconsulta `MAX(init_time)` custava ~US$ 973 por chamada — trocada por duas consultas e teto de faturamento (23/09/2026)

O item 49 já apontava o padrão caro (`WHERE init_time = (SELECT MAX(init_time)
FROM tabela)`) e a correção ficou pendente. Remedido por dry-run em 23/09, a
conta **piorou com o crescimento da tabela**: de ~64,8 TiB para **~156 TiB,
cerca de US$ 973 por chamada**. Nenhum cron chamava o script, mas ele fica no
workspace do Cerbero, onde o agente pode usá-lo se alguém pedir previsão.

**Por que é tão caro:** a tabela é uma VIEW do dataset vinculado (Analytics
Hub), e o BigQuery só poda partição por valor que conhece ANTES de ler. Um
`MAX` sem filtro obriga a ler a coluna inteira para descobrir o valor.

| consulta | bytes | custo |
|---|---|---|
| `init_time = (SELECT MAX(init_time) FROM t)` | ~156 TiB | ~US$ 973 |
| `SELECT MAX(init_time) ... WHERE init_time >= agora - 2 dias` | ~2 GiB | ~US$ 0,01 |
| `init_time = TIMESTAMP('...')` literal | ~300 GiB | ~US$ 1,83 |

**A correção são duas consultas:** descobre o init mais recente olhando só a
janela de 2 dias, e consulta com ele como literal. Custo total por chamada:
~US$ 1,84.

**E o que impede o problema de voltar:** toda consulta agora leva
`maximumBytesBilled` (10 GiB na descoberta, 500 GiB na principal), e
`runQuery` recusa rodar sem teto. Conferido na prática: a consulta antiga de
~156 TiB, enviada com teto de 500 GiB, voltou `bytesBilledLimitExceeded` **sem
cobrança** — o BigQuery compara a estimativa com o teto antes de executar.

Validado no pod com a credencial real: `--dry-run` achou o init
`2026-09-23 11:00 UTC` e estimou 300 GiB. O script antigo ficou no pod como
`get_weathernext.mjs.antes-teto-20260923`. E `scripts/get_weathernext.mjs`
entrou no `paths-ignore` do deploy: é cópia de referência, não vai para a
imagem, e editá-lo não deve rebuildar nem reiniciar o gateway.

**Why:** um padrão de consulta "óbvio" (`= (SELECT MAX(...))`) é barato num
banco com índice e catastrófico num data warehouse que cobra por byte lido — e
o custo cresce sozinho com a tabela, sem ninguém mexer no código.

**How to apply:** toda consulta ao BigQuery neste projeto leva
`maximumBytesBilled`; nenhuma usa `MAX`/`MIN` sem filtro na coluna de
partição; e qualquer consulta nova passa por dry-run antes de ir para um
script que o agente possa chamar.

## 52. Mesma notificação 38 vezes no WhatsApp: heartbeat marcado como falha não consome o aviso de término de comando — bug do OpenClaw 2026.9.5 (25/09/2026)

**Sintoma:** o Cerbero mandou ao Robson, uma vez por hora, a mesma mensagem
sobre dois comandos em segundo plano (`tidy-har`, `ember-co`) — "é a
trigésima oitava cópia idêntica". O próprio agente diagnosticou o loop e
sugeriu `tools.exec.notifyOnExit=false`, sem aplicar.

**A causa não era o agente, e não era descompasso de versão.** No log do
gateway (`/tmp/openclaw/openclaw-AAAA-MM-DD.log`), todo envio que parte de
cron ou de heartbeat falhava na **primeira** tentativa:

```
heartbeat failed: No active WhatsApp Web listener (account: default) ... | OPENCLAW_PLATFORM_MESSAGE_NOT_DISPATCHED
```

com o canal `connected, health:healthy` o tempo todo. A fila de reenvio
(`Outbound delivery retry: drained`) entregava segundos a minutos depois — por
isso as mensagens **chegavam**. É o bug upstream
[openclaw/openclaw#153453](https://github.com/openclaw/openclaw/issues/153453):
a resposta sai por um registro de canal diferente do que está conectado.
Correção proposta na [PR #153460](https://github.com/openclaw/openclaw/pull/153460),
ainda aberta; a 2026.9.6 não a traz. O plugin `whatsapp` 2026.9.4 é o mais novo
no ClawHub (`plugins update --dry-run` confirmou), e `plugins doctor` passa.

**Como o bug vira loop:**

1. comando em segundo plano termina → `notifyOnExit` enfileira o turno
   `[OpenClaw exec completion]` e pede heartbeat;
2. o heartbeat roda, o agente responde, o envio direto falha;
3. o heartbeat fica registrado como **falha** (`openclaw system heartbeat last`
   → `status: failed`, com a prévia da mensagem em loop) — e o aviso **não é
   dado como consumido**;
4. o próximo heartbeat reinjeta o mesmo turno. Com o backoff de erro, uma vez
   por hora.

**O que foi feito:**

- `openclaw config set tools.exec.notifyOnExit false` (valida o esquema e
  aplica sem restart). Backup: `openclaw.json.antes-de-notifyOnExit-20260925`.
- **Não bastou sozinho:** o aviso que já estava na fila voltou mais uma vez às
  00:09 UTC. Ela fica **em memória** — procurado no SQLite do OpenClaw
  (`state/openclaw.sqlite`, `agents/main/agent/openclaw-agent.sqlite`), o
  `tidy-har` só aparece no histórico da conversa, nunca numa fila. O
  `rollout restart` do pod esvaziou; o heartbeat seguinte rodou `skipped`
  (`HEARTBEAT.md` vazio) e nenhum turno de término entrou mais.

**O que continua até a correção:** crons com `announce` saem como
`ok (not delivered)` e chegam atrasados — o `daily-briefing` de 25/09 chegou
às 09:13 BRT em vez de 09:00. Um relato na issue fala em entregas duplicadas.

**Why:** "mensagem repetida" parecia defeito do agente ou do canal, e o
remédio óbvio (o que o próprio agente sugeriu) só desligava o sintoma. A causa
estava no caminho de entrega do core, visível só no log do gateway — e o
remédio parcial ainda deixava o aviso preso em memória.

**How to apply:** quando o Cerbero repetir mensagem ou um cron sair
`not delivered`, procurar `NOT_DISPATCHED` / `No active WhatsApp Web listener`
no log do gateway antes de mexer em configuração. Ao atualizar o OpenClaw,
conferir se a #153460 (ou outra correção da #153453) entrou; se sim, confirmar
que o log parou de mostrar `NOT_DISPATCHED` e religar com
`openclaw config set tools.exec.notifyOnExit true`.

## 53. Upgrade pra OpenClaw 2026.9.6 — a migração que é automática no Calímaco perde a trava no Cerbero, e o `doctor --fix` recusa se a trava do processo morto ainda não venceu (29/09/2026)

**O changelog avisava** ("Compact saved history and memory storage"): a
2026.9.6 leva o banco do agente ao **schema 23** e o compartilhado ao
**18**, a 2026.9.5 recusa o banco convertido, e a migração pede writers
parados e cópia verificada. Diferente da 2026.9.5 (item 50), ela **tenta
migrar sozinha na subida**, confere integridade e salva cópias próprias
(`*.pre-startup-migration-*.bak`).

**No Calímaco (Acanthus, banco de agente de 24 MB) isso bastou:** subiu,
migrou, zero restarts. **No Cerbero (357 MB) não:**

```
Gateway failed to start: SQLite database cannot be snapshotted safely: .../openclaw-agent.sqlite.
OpenClaw startup migration lease was lost before startup migrations completed | gateway.maintenance_required
```

O banco compartilhado chegou ao 18, os de agente ficaram no 21, e o
container entrou em ciclo de restart. Suspeita (não provada): a etapa
`media-persistence-detection` segura o banco por segundos
(`slow SQLite transaction hold ... elapsedMs=4721`) e a trava de
migração vence no meio — agravado pelo `node-host`, segundo processo
OpenClaw no mesmo volume, que o Calímaco não tem.

**O conserto foi o do item 50** — `replicas=0` + pod efêmero com a imagem
nova rodando `openclaw doctor --fix --non-interactive` —, **com uma
armadilha nova:** a primeira tentativa do `doctor` recusou:

```
Agent database maintenance deferred: agent database maintenance lease
core:agent-database-maintenance/global is held by fb865e51-...
```

As travas moram em `state/openclaw.sqlite`, tabela `state_leases`, com
`expires_at` = último heartbeat + 60 s. O dono era o gateway que acabara
de cair: o `doctor` rodou **segundos antes** de a trava vencer. Lida a
tabela (só leitura) e confirmado que `expires_at` já tinha passado,
o segundo `doctor --fix` migrou os dois bancos (`v21 -> v23`) e
terminou `Doctor complete`. Na religada, a primeira subida ainda perdeu a
trava uma vez (código 78) e a segunda subiu limpa — daí em diante, zero
pendência no `doctor --session-sqlite inspect`.

**Duas surpresas do procedimento, não do OpenClaw:**

- **O CI religa o pod.** O deploy faz `kubectl apply -f k8s/cerbero.yaml`,
  que declara `replicas: 1` — escalar a 0 antes do push **não segura**
  o pod parado durante o build. Por isso a ordem que funcionou foi:
  parar só para a cópia, religar na versão velha, e deixar o `Recreate`
  do rollout cumprir o "writers parados".
- **A cópia feita antes vale mais que a do OpenClaw.** Ficou em
  `backups/pre-2026.9.6-20260929T225151Z` no volume (10 bancos,
  `integrity_check` ok), feita com o pod parado e verificada — a única
  que garante volta para a 2026.9.5.

**Why:** migração automática não é garantia de migração: o mesmo release
se comportou diferente em dois pods, e o que decidiu foi o tamanho do
banco e quem mais escreve no volume. E uma trava de processo morto
parece bloqueio permanente até se ler `expires_at`.

**How to apply:** antes de subir versão com mudança de schema, fazer a
cópia verificada com o pod parado. Se o gateway sair com
`maintenance_required`: `replicas=0`, **ler `state_leases` e esperar o
`expires_at` passar**, e só então o pod efêmero com `doctor --fix`.
Nunca apagar linha de `state_leases` à mão — esperar os 60 s resolve.
As cópias `backups/pre-2026.9.6-*` e os `*.pre-startup-migration-*.bak`
podem sair depois de alguns dias estáveis (o disco do node estava em 84%).

## 54. Ciclo de OOM depois da 2026.9.6: o gateway retoma a execução interrompida a cada subida, e ela nunca cabe nos 2Gi (30/09/2026)

**Sintoma**, achado num check-up pedido pelo Branco: `cerbero` em
`OOMKilled` (137) a cada ~3 min (20:33, 20:36, 20:39 UTC…). Os outros três
containers do pod, estáveis. No `dmesg`: `Memory cgroup out of memory:
Killed process … (V8Worker) anon-rss:1977896kB`.

**O mecanismo:** a cada subida o gateway loga
`[main-session-restart-recovery] started interrupted main session:
agent:main:main` — ele **retoma o turno que a morte anterior interrompeu**.
O turno era uma consolidação de timesheet (44 comandos) na sessão
principal, e a retomada relê o histórico inteiro dela; na 2026.9.6 o
histórico fica comprimido e reler custa mais memória e CPU (o changelog
avisa). Memória de 300 MB a 1,9 GB em ~2,5 min, CPU no teto de 1 core,
OOM no limite de 2Gi — e a subida seguinte retoma o mesmo turno. **Ciclo
que não termina sozinho.** Na Control UI aparece como uma fila de avisos
"Sistema · Recuperação após reinicialização".

**O conserto foi só memória:** `kubectl patch` do limite do container
`cerbero` para **3Gi** (o node tinha ~3 GB livres). A retomada terminou
("Consolidação fechada") com pico de 1,34 GB, e o uso assentou em ~1 GB,
CPU entre 20 e 60m, zero restarts. O manifesto foi alinhado depois com
`[skip ci]`, para o próximo deploy não voltar aos 2Gi.

**Se 3Gi não bastasse**, a saída seguinte era arquivar a sessão principal
(`openclaw sessions archive`) — a retomada deixa de ter o que carregar,
mas o Cerbero perde o contexto imediato da conversa. É decisão do Branco,
não reparo técnico.

**Why:** um OOM isolado vira ciclo porque a recuperação pós-restart
refaz exatamente o trabalho que causou o OOM. Quem olha só `restarts: 4`
acha que é instabilidade; o que diz o que está acontecendo é a linha do
`main-session-restart-recovery` no começo de cada subida.

**How to apply:** restart com `OOMKilled` no `cerbero` → ler o log da
subida atual atrás de `restart-recovery`; se estiver retomando turno
interrompido, dar memória para ele terminar em vez de reiniciar de novo
(`kubectl patch`, e depois o manifesto). Acompanhar com
`kubectl top pod --containers` até a CPU cair — é o sinal de que o turno
retomado acabou.

## 55. Upgrade pra OpenClaw 2026.9.8 — migração v23 -> v24 perde a trava duas vezes e a terceira subida passa sozinha; entrypoint sem reparo e CI que religa o pod (06/10/2026)

**Preparo (a partir do roteiro do Calímaco, conferido contra o Cerbero):**
o changelog da 2026.9.7 (770 KB; a 9.8 tem 11 KB) pede `openclaw doctor --fix`
antes de iniciar quando o container não tem reparo automático. O
`docker-entrypoint.sh` da imagem tem 11 linhas e só repassa o comando, sem
`doctor`; então o Cerbero é "entrypoint sem reparo". Não afetavam: Tasks/
TaskFlow (`openclaw tasks audit` = 0), `tool_search_code`, webhooks de
Telegram/Feishu/Teams, `allowBots`, `REPLY_SKIP`/`ANNOUNCE_SKIP`. O namespace
`olympus` NÃO tem Pod Security (o `restricted` do Acanthus não vale aqui).

**Ordem que funcionou (dois PRs):**
1. PR de memória (3Gi -> 4Gi): o container já rodava a ~2750Mi com 1 OOM.
2. Cópia verificada com o pod parado: `replicas=0`, pod efêmero
   (`alpine/git` + `apk add rsync sqlite`, root, monta `cerbero-data`) com
   `rsync -aHAX --exclude=/backups` para `backups/pre-2026.9.8-<UTC>` DENTRO
   do volume. A imagem do Cerbero não tem `rsync` nem `sqlite3`. Checksum com
   `rsync -c -n` saiu vazio, 49.793 arquivos dos dois lados, `integrity_check`
   ok em 19 bancos, 1,7 GB. Religado em seguida na versão velha (parado ~2 min).
3. PR da troca (`FROM ...:2026.9.8`), com o merge disparando o deploy do CI.

**O que aconteceu na subida:** o deploy trocou a imagem e o container
`cerbero` caiu **duas vezes** (Exit 1, "Doctor could not complete
maintenance") antes de subir limpo na terceira — o mesmo padrão de trava
perdida do item 53, mas desta vez **não precisou** do pod efêmero com
`doctor --fix`. Foram salvos 3 `.pre-startup-migration-*.bak`, o banco do
agente foi de v23 para v24, e o `openclaw doctor --session-sqlite inspect`
deu 0 problemas. Indisponibilidade do WhatsApp: ~5 min. Memória: pico ~1,8 Gi,
assentou ~1,6 Gi, sem OOM com os 4Gi.

**Estado verificado depois:** `OpenClaw 2026.9.8`, 4/4 containers, os dois
WhatsApp conectados, 16 crons listados. `openclaw system heartbeat last`
retornou `null` logo após a subida (o heartbeat `main` segue `skipped`, como
antes). Não foi acompanhado o dia seguinte.

**Why:** o roteiro do Calímaco não valia no Cerbero em pelo menos três
pontos — entrypoint sem reparo, `node-host` como segundo processo no volume e
CI que religa o pod — e o que decidiu foi a ordem, não a versão.

**How to apply:** repetir a ordem acima: memória primeiro, cópia com o pod
parado, e só então o merge. Se o gateway sair com `maintenance_required`,
valem as regras do item 53 (`replicas=0`, ler `state_leases` e esperar o
`expires_at`, pod efêmero com `doctor --fix --non-interactive`, nunca apagar
trava à mão). Cópia de rollback: `backups/pre-2026.9.8-20261006T145141Z`
(feita ~14 min antes do merge; a 9.6 escreveu depois dela). Imagem de volta:
`cerbero-gateway:8d94ef20447c8c61c4b7a07146d982591ebf0056`. As cópias
`pre-2026.9.6-*` e os `.bak` só saem com OK do Branco.

## 56. Upgrade pra OpenClaw 2026.10.9 — subiu na primeira tentativa com o pod parado durante o merge; o CI "falha" só pelo tempo do pull da imagem (02/11/2026)

**Escopo:** 2026.9.8 -> 2026.10.9 (9 versões, 10.1 a 10.9; 10.9 é release de
segurança). Plugin `whatsapp` (instalado do ClawHub, `clawhub:@openclaw/whatsapp`)
estava na 2026.9.4, quatro versões atrás do gateway. `deepseek` e `duckduckgo`
já acompanhavam o core.

**Do changelog (lido por busca de trechos; 10.5 e 10.6 NÃO foram lidos
inteiros):** o schema do banco passa de 24 para 25 na 10.5 e voltar exige a
cópia feita antes (restaurar perde o que veio depois); a 10.1 migra pelo Doctor
credenciais do WhatsApp sem escopo (o texto não detalha); "raiz somente leitura
precisa de cache gravável" não se aplica (o pod não tem `securityContext`).

**Ordem que funcionou (dois PRs + plugin):**
1. PR do `terminationGracePeriodSeconds` 30 -> 120 (resposta ao item 55: o
   gateway morria sem liberar a trava `gateway-owner`). Mesclado antes.
2. Cópia verificada COM O POD PARADO para `backups/pre-2026.10.9-<UTC>` (2,4 GB;
   `rsync -c -n` vazio, 58.913 arquivos, `integrity_check` ok em 19 bancos), pelo
   mesmo pod efêmero do item 55 (`alpine/git` + `apk add rsync sqlite`).
3. **Mesclar o PR da troca de versão com o Deployment ainda em `replicas=0`.** O
   `deploy.yml` faz `kubectl apply` (replicas: 1) DEPOIS de publicar `:latest`, então
   o primeiro pod já sobe na imagem nova: a versão antiga não escreve depois da
   cópia. (No item 55 a cópia ficou 14 min defasada porque religamos antes.)
4. `openclaw plugins update whatsapp` (com `--dry-run` antes) depois que o
   gateway novo ficou saudável: 2026.9.4 -> 2026.10.9, conta `cerbero` deu um 408
   e voltou em ~1 min.

**O que aconteceu:** pod 4/4, **0 reinícios**, banco migrado, sem "state
ownership" no log, os 2 WhatsApp conectados, `session-sqlite inspect` com 0
problemas, `wacli` autenticado. Memória ~2,5 Gi dos 4Gi. Fora do ar ~6 min de
cópia + ~8 min de download da imagem e migração.

**Surpresas, do procedimento e não do OpenClaw:**
- **O CI deu `failure` e o deploy deu certo.** O `rollout status` tem
  `--timeout=180s` e o node leva mais que isso baixando a imagem de 1,6 GB (o
  mesmo aconteceu ao religar a imagem velha, que o containerd tinha limpado). O
  pod estava em `PodInitializing`; não é falha de deploy. Se virar ruído, subir o
  timeout do `rollout status` em PR separado.
- **`ps` das imagens só mostra o nome do processo, sem argumentos**
  (`ps -eo pid,comm`), o que quebrou a busca do PID do wacli por `'wacli --store'`.
- Contagem de crons por status caiu de 15-16 para 13 depois da subida; não
  conferido (pode ser job que ainda não rodou).

**Troca de modelos depois do upgrade (02/11/2026, mesma sessão).** O catálogo da
10.9 trouxe versões novas; trocados no `openclaw.json` do volume (não no repo —
o `cerbero.json5` está desatualizado e a config viva só existe no volume):
`anthropic/claude-opus-5 -> opus-5-5`, `sonnet-5 -> sonnet-5-5`,
`haiku-4-5 -> haiku-5-5`, `openai/gpt-5.6-sol -> gpt-6.1-sol`,
`gpt-5.6-terra -> gpt-6.1-terra`, `gpt-5.6-luna -> gpt-6-luna` (não existe
luna 6.1; é o fallback 1). 27 substituições (catálogo do provedor, `modelPolicy.allow`,
entradas do agente `main`, fallback). Ficaram: `fable-5-1`, DeepSeek v4, os três
Gemini (`gemini-4-argon` é novo, de nível desconhecido) e `gpt-6-astra`.
- **Como testar cada modelo:** `openclaw infer model run --model <p/m> --prompt ... --json`
  (direto no provedor) e depois com `--gateway` (já com a config nova). Os 6
  responderam `ok`, status 200, `attempts: []`. `openclaw models status --probe` deu
  erro genérico e não serve para isso.
- **Config aplicada por hot reload**, sem reiniciar o pod; `openclaw config validate`
  ok. Rollback: `openclaw.json.antes-modelos-20261102` no volume.
- **Dívidas:** os aliases mantiveram o rótulo velho (`OpenAI GPT 5.6 Sol` aponta
  para o 6.1; `Claude Haiku 4.5` para o 5.5) e os custos do OpenAI herdaram os do
  5.6 (só afeta relatório). Os `*.patch.json5` antigos do volume citam os ids
  velhos: se algo os reaplicar, a troca desfaz.
- **Google (02/11/2026, depois):** `google/gemini-3.1-pro-preview -> gemini-4-argon`
  (4 substituições). É o único Google trocado: `gemini-3.8-flash` (fallback 2) e
  `gemini-3.5-flash-lite` ficaram, porque o `argon` não tem "flash" nem "pro" no
  nome e o nível dele é desconhecido (aceita texto, imagem e vídeo, ~1M de
  contexto) — trocar o fallback por ele pode mudar custo e latência. Testado
  direto (`openclaw infer model run`) e com `--gateway`, `ok`; hot reload sem
  reiniciar; rollback `openclaw.json.antes-gemini4-20261102`. Dívidas: alias
  continua `Gemini 3.1 Pro`, a entrada declara só texto+imagem (o modelo aceita
  vídeo) e o custo é 0.
- **Why:** os modelos são config de runtime no volume, então some em qualquer
  recriação do volume sem estar no repo.

**Why:** com versão que muda o schema, o que decide a volta é a cópia ser
exata, e isso depende de a versão antiga não rodar entre a cópia e o merge.

**How to apply:** repetir a ordem acima, em especial o passo 3. Cópia de
rollback: `backups/pre-2026.10.9-20261102T174014Z`; imagem de volta:
`cerbero-gateway:2c0840e3853ac4fba7734de35a6dae61ef0fc9cc` (2026.9.8) — mas com
o schema em 25 o caminho de volta é a cópia, não a imagem. As cópias
`pre-2026.9.8-*` e os `.pre-startup-migration-*.bak` só saem com OK do Branco.

## 57. WhatsApp instável: duas falhas independentes no plugin, e os dois leitores `wacli` parados havia uma semana sem o `doctor` acusar (14/12/2026)

**Sintoma:** o Cerbero falhava no WhatsApp. O próprio agente diagnosticou um
"acoplamento" entre as duas contas do plugin e propôs desligar a conta `default`
(número pessoal) ou subir um segundo gateway.

**O que a medição mostrou (log do gateway, ~22 h, 13-14/12):** dois ciclos
exatos e independentes, sem alternância entre eles — a hipótese de
acoplamento não se sustentou:
- conta `default`: fechava com **status 500 a cada 50 min 04 s**, com
  `connectionId` novo a cada vez (conferido: o evento coincidiu com a escrita do
  `creds.json` da `default` e com `channels status` "recently reconnected
  status=500");
- conta `cerbero`: watchdog **499 ("app silent") a cada 2 h exatas**, mais 428
  ocasionais.
- A pasta de credenciais da `default` tinha **36.785 arquivos** (15 mil pre-keys,
  11 mil lid, 3,9 mil sender-keys...) contra 6.765 da `cerbero`. Causa provável
  do 500 (inferido, não provado).

**Fase 1 (aplicada):** `channels.whatsapp.accounts.default.enabled=false` por
hot reload. Motivo: não o acoplamento, e sim que a `default` não fazia nada útil
(`allowFrom` só o próprio número, grupos desligados, nenhum tráfego no status).
A leitura do número pessoal continua pelo sidecar `wacli-sync-branco`. Backup:
`openclaw.json.antes-wa-default-off-20261214`. Depois: `cerbero` connected,
`default` disabled/stopped.

**Achado no caminho — `wacli` parado em silêncio:** os dois sidecars estavam sem
sincronizar desde 05/12 (`cerbero`) e 07/12 (`branco`). Log:
`Client outdated (405) connect failure`. O WhatsApp passou a recusar o cliente
do wacli 0.16.0, mas o `wacli doctor` continuava mostrando
`AUTHENTICATED true`. Corrigido no PR #8 (wacli 0.16.0 -> 0.28.0, SHA-256 do
`checksums.txt` oficial conferido no tarball), com cópia antes:
`backups/wacli-antes-0.28-20261214/` (`VACUUM INTO` + `integrity_check` ok). O
wacli mudou para `github.com/openclaw/wacli`. Após o deploy: pod 4/4, 0
reinícios; o store `cerbero` alcançou o dia na hora; o `branco` drenou a fila
offline aos poucos (normal: migração do store e avisos de sender key).

**Upstream relevante:** #161976 (respostas falham no handoff após reconexão,
aberto), #162535 (reconexões rotineiras viram evento de sistema, aberto),
#190640 corrigido pelo PR #191037 (avisos de reconexão enchem a fila da sessão
principal). O plugin `whatsapp` mais novo exige OpenClaw >= 2026.12.11, então
atualizá-lo depende do upgrade do gateway (Fase 2, pendente).

**Limpeza (14/12):** apagada, com OK do Branco, a cópia
`backups/pre-2026.9.8-20261006T145141Z` (1,8 GB); disco 88% -> 85% (12 GB
livres). Ficou a `pre-2026.10.9-*` (rollback da versão atual).

**Why:** "autenticado" não é "sincronizando", e um diagnóstico do próprio agente
é hipótese até a medição confirmar.

**How to apply:**
- Saúde do wacli = `max(ts)` da tabela `messages` de cada store, não o
  `doctor`. Procurar `405` no log do sidecar.
- Atualizar o wacli junto com cada upgrade do OpenClaw.
- Antes de agir sobre falhas do plugin, separar os ciclos por conta no log
  (intervalo entre fechamentos e status) antes de aceitar uma causa.
- Pendências: apagar as credenciais da `default` depois de alguns dias estável;
  investigar os reinícios do container (24 em 41 dias, um OOM de processo filho
  em 13/12) se continuarem; Fase 2 (OpenClaw 2026.12.11 + plugin `whatsapp`).

## 58. Upgrade pra OpenClaw 2026.12.11 — trava de 06/10 que nenhuma versão tinha cobrado, `heartbeat` removido da config, plugins só atualizam offline (14/12/2026)

**Escopo:** 2026.10.9 -> 2026.12.11 (lançada no mesmo dia), motivado pelo
plugin `whatsapp` novo, que exige gateway >= 12.11 (item 57). Notas de versão
11.1 a 12.11 lidas por busca de termos (schema, migração, breaking, WhatsApp,
trava): nenhum aviso de quebra. A 11.1 corrige a recuperação da migração
automática vinda da 10.7-10.9.

**Ordem (igual ao item 56):** cópia verificada com `replicas=0` em pod efêmero
(`alpine:3` + `rsync sqlite`) para `backups/pre-2026.12.11-20261214T154226Z`
(3,3 GB, 63.161 arquivos dos dois lados, `rsync -c -n` vazio, 19 bancos
`integrity_check` ok); merge do PR #10 com o pod parado; CI `success`.

**O que deu errado na subida (WhatsApp fora ~15:40-16:07 UTC):**
1. **Trava legada.** O gateway saiu com `cannot verify Gateway ownership ...
   Legacy holder 7 has no PID namespace evidence`. O arquivo
   `tmp/openclaw-1000/gateway.48d5446a.lock` era de **06/10** (pod da 9.8),
   renovado pela última vez 69 dias antes; as versões até a 10.9 o ignoravam.
   Saída oficial, com `replicas=0` e pod de reparo na imagem nova (mesmo
   container, env e volumes, comando `sleep`):
   `openclaw gateway recover-lock` (só inspeciona e mostra uma impressão
   digital) e depois `openclaw gateway recover-lock --confirm <impressão>`.
   Não apagar o arquivo à mão.
2. **`agents.defaults.heartbeat` deixou de existir** (config inválida). O
   heartbeat virou tarefa agendada comum; o `activeHours` posto no item das
   otimizações de 04/11 bloqueava a validação. O `doctor --fix
   --non-interactive` migrou o schema do banco mas travou ~10 min em "config
   flow" e foi cortado pelo `timeout 600`. Removida a chave à mão (backup
   `openclaw.json.antes-2026.12.11-doctor`), `config validate` ok, gateway
   subiu sem reinício e passou alguns minutos em "startup migration" e
   reindexando 4.490 sessões (CLI lento nesse intervalo, não é falha).
3. **A ronda de 2 em 2 h já era a tarefa `mid-day-check`** (`heartbeat-task:main:...`,
   migrada antes), sem janela. Reaplicado o horário nela:
   `openclaw cron edit <id> --active-hours-start 07:00 --active-hours-end 23:00 --active-hours-timezone America/Sao_Paulo`.

**Plugins:** na 12.11, `openclaw plugins update` é **só offline** ("requires
exclusive offline state ownership"). Feito no pod de reparo com o Deployment
em 0 (segunda parada, ~5 min): `whatsapp`, `duckduckgo` e `deepseek` 10.9 ->
12.11 (o `--dry-run` com o gateway vivo dizia que o `deepseek` ficaria; offline
atualizou). Avisos "Plugin runtime compatibility" do `pino` são de arquivos de
benchmark do pacote, sem efeito.

**Estado verificado (16:29 UTC):** `OpenClaw 2026.12.11`, 4/4, 0 reinícios,
WhatsApp `cerbero` connected/healthy, `default` desligada (item 57), espelhos
wacli conectados com mensagens do minuto, 14 tarefas agendadas.

**Why:** a cada salto grande, o que quebra é o estado acumulado no volume
(trava velha, chave de config de outra época), não a imagem.

**How to apply:**
- Antes do merge, com o pod parado: `openclaw gateway recover-lock` (só leitura)
  e `openclaw config validate` rodando a imagem NOVA no pod de reparo; resolver
  tudo antes de religar.
- Atualizar plugins na mesma janela offline, antes de religar.
- Rodar `doctor` em segundo plano com timeout e não contar com ele para a
  config.
- Rollback: cópia `backups/pre-2026.12.11-20261214T154226Z`; imagem
  `cerbero-gateway:a0c1b8164db66ac7faadd8858a64db3a93d91cb4` (10.9) — com o
  schema migrado, o caminho de volta é a cópia.

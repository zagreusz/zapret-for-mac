# FORK_NOTES — журнал багов, фиксов и решений форка

Форк: `zagreusz/zapret-for-mac` от `naladwepo/zapret-for-mac` (upstream HEAD `763790e`, tag `v0.2.0`).
Машина разработки/тестов: MacBook Air, macOS 27.0.1 (Darwin 27.0.0, build 26A434), arm64, SIP on.
Go: 1.27.5 (Homebrew, `/opt/homebrew/bin`).

Статусы: **FIXED** — исправлено в этом форке; **OPEN** — воспроизведено/подтверждено, не исправлено; **DOC** — расхождение документации; **PLAN** — задача нашей версии.

---

## 1. Баги апстрима

### F-01 — `make install` падает на свежем macOS без `/usr/local/bin` — FIXED
- **Симптом:** `install: /usr/local/bin/INS@lqj6ZM: No such file or directory`, `make: *** [install] Error 71`.
- **Причина:** `Makefile`, цель `install`: `install -d` создаёт `$(LIBEXEC)`, `$(DATADIR)` и подкаталоги, но не `$(PREFIX)/bin`. На чистом macOS (Homebrew в `/opt/homebrew`) `/usr/local/bin` не существует.
- **Фикс:** в `Makefile` в `install -d` добавлен `"$(PREFIX)/bin"`.
- **Проверка:** повторный `make install` на этой машине (после фикса).

### F-02 — `zaprctl doctor` ложно ругается на anchor при wildcard-схеме — OPEN
- **Симптом:** `[FAIL] Our anchor is not referenced anywhere`, хотя демон грузит правила в `com.apple/zapret-mac`, а `anchor "com.apple/*"` в стоковом `/etc/pf.conf` их вычисляет (подтверждено `zaprctl probe`, стадия 5, macOS 27.0.1).
- **Где:** `internal/diag/doctor.go:959` — проверка ищет только буквальное имя anchor в `pf.conf` / ruleset, не учитывает wildcard `com.apple/*` (и `rdr-anchor`).
- **План:** научить диагностику понимать wildcard-subanchor, как это уже делает `PF.Verify` / `netcfg`.

### F-03 — `internal/transport/divert` использует pflog/BPF, а probe и docs — route-to/utun — OPEN
- **Симптом:** боевой транспорт 0.2.0 в `divert.go` создаёт `pflogN`, ставит `block out log (all, to pflogN) quick ...` (`netcfg.LogDropRules`) и переинжектит через BPF. При этом `cmd/zaprctl/probe.go` проверяет только `route-to (utunN peer)` (стадии 4–9), а README, `docs/limits.md`, `docs/known-issues.md` описывают route-to/utun как основной datapath. `PFLOG_PORT_RU.md` описывает pflog.
- **Последствие:** `zaprctl probe` PASS не доказывает работоспособность реального pflog-транспорта на macOS 27.0.1; документация противоречит коду.
- **План:** добавить в probe стадию проверки pflog-перехвата/инъекции (или отдельный probe-режим) и синхронизировать docs.

### F-04 — `docs/usage.md` пишет «21 стратегия», в `strategies/` их 22 — DOC
- **Где:** `docs/usage.md` (раздел 2), `strategies/*.toml` (22 файла).
- **План:** заменить на актуальное число или не зашивать число.

### F-05 — `packaging/README.md` описывает правку `/etc/pf.conf` как обязательную — DOC
- **Симптом:** «The daemon patches `/etc/pf.conf` once…», хотя по `docs/known-issues.md` (Update) и коду правила идут в `com.apple/zapret-mac` без правки `pf.conf`.
- **План:** переписать под wildcard-subanchor, legacy-режим `ForcePfConfAnchor` упомянуть отдельно.

### F-06 — module path указывает на upstream — PLAN
- **Симптом:** `go.mod`: `module github.com/naladwepo/zapret-for-mac`, импорты по всему дереву.
- **План:** переименовать под `github.com/zagreusz/zapret-for-mac` (или новое имя проекта), заменить импорты, обновить ldflags/доки.

### F-07 — `internal/transport/divert` хранит мёртвое поле `utun` «для совместимости» — PLAN
- **Где:** `divert.go:171` — `utun *utunHandle // legacy field kept for on-disk/API compatibility; unused by pflog transport`.
- **План:** вычистить при рефакторинге, если нет внешних потребителей.

### F-08 — после `zaprctl probe` остаётся «foreign pf anchor zapret-mac-probe» — OPEN
- **Симптом:** `zaprctl status` и лог демона предупреждают: `foreign pf anchors present ...: zapret-mac-probe`; при этом `/etc/pf.conf` чистый (в нём нет упоминаний zapret), а probe в стадии 10 отчитался об успешной чистке.
- **Вероятная причина:** `pfctl -a zapret-mac-probe -F all` очищает правила, но сам anchor остаётся в списке живых анкоров (`liveAnchors`), и `Preflight` не отличает пустой остаточный анкор от чужого. Либо одно из правил probe остаётся в живом ruleset.
- **План:** проверить `pfctl -s Anchors` до/после probe, чистить/удалять анкор (или игнорировать пустые), поправить `Preflight`.

### F-09 — дефолтная `cloud-gaming` не обходит YouTube на сети пользователя — OPEN (наблюдение)
- **Симптом (macOS 27.0.1, сеть пользователя):** при активной `cloud-gaming` Discord (текст + голос) работал, YouTube — нет; часть соединений (в т.ч. чат с AI-сервисом) рвалась. При этом счётчики: flows 162, matched 67, desync fired 444, errors 0, dropped 444 (= in−out), деградаций нет.
- **Гипотезы:** (1) конкретная стратегия ALT3+Game не подходит под ТСПУ/провайдера для YouTube — нужен `autopick`/другая стратегия; (2) одновременно активен Tailscale exit node (`utun9` default route), а pflog-перехват ограничен `on en0` — трафик YouTube в него не попадал; (3) QUIC UDP/443 не блокируется и YouTube идёт по нему.
- **План:** воспроизвести после переустановки с выключенным Tailscale exit node, прогнать `zaprctl test`, `zaprctl autopick`, проверить с `--block-quic`; выяснить причину обрыва AI-сервиса (какой профиль/list сработал).

### F-10 — трафик opencode.ai / models.dev попадает в `ipset-all.txt` и рвётся при desync — FIXED (обход в списках)
- **Симптом:** при активном zapret (и `cloud-gaming`, и `general-alt4`) YouTube/Discord работают, но сессия OpenCode (чат с AI) обрывается: `AI.Error: ECONNRESET`, `Failed to fetch models.dev`, update check timeout. Пользователь видит это как «агент пропал».
- **Причина:** `opencode.ai` резолвится в Cloudflare-адреса `8.47.69.0`, `8.6.112.0` — они попадают в `8.0.0.0/9` из `lists/ipset-all.txt` (32 132 CIDR). `models.dev` → `172.67.220.122`, `104.21.51.36` попадают в `172.67.128.0/17` и `104.21.0.0/17` оттуда же. Профили p6/p7 (udp/tcp 443, `ipset = ipset-all`) считают эти соединения заблокированными и применяют fake/multisplit к TLS ClientHello/QUIC — соединение с Cloudflare рвётся.
- **Фикс:** в `lists/list-exclude-user.txt` добавлены `opencode.ai` (suffix-match покрывает поддомены) и `models.dev`. `hostlist_exclude` проверяется в `MatchFilter` после извлечения SNI из ClientHello (`Classify` → `selectProfile`), поэтому профили p6/p7 исключают эти домены.
- **Проверка:** требует переустановки (`make install` копирует обновлённые списки) и повторного теста чата при активном `general-alt4`.
- **Дополнение (см. F-13):** одних host-исключений недостаточно для уже открытых соединений — у них нет SNI в перехваченном потоке (ClientHello был до старта демона либо flow вытеснен из таблицы). Для них добавлены IP-исключения `8.47.69.0/32`, `8.6.112.0/32` в `lists/ipset-exclude-user.txt` и гейт `any_protocol` в движке.

### F-11 — `general-alt` в `autopick` роняет control-пробы — OPEN
- **Симптом:** `zaprctl autopick`: `strategy "general-alt" scored 0/4 targets ... (INVALID: control probes failed)`, `breaks traffic (controls recovered without it)`; в логе `datapath exited without an error — retrying`, затем автопереключение на `cloud-gaming`.
- **Замечание:** control-адреса (`1.1.1.0/24`, `8.8.8.0/24` и т.п.) сами входят в `ipset-all.txt`, поэтому тоже могут попадать под desync-профили; но `cloud-gaming` их проходит, а `general-alt` — нет.
- **План:** разобрать, какой профиль/оп `general-alt` (fakedsplit/fooling=ts/pattern 0x00) ломает соединения в pflog-транспорте; проверить `zaprctl explain general-alt`.

### F-13 — движок десинкал потоки с неизвестным L7 без `any_protocol` — FIXED
- **Симптом:** даже после добавления `opencode.ai`/`models.dev` в `list-exclude-user.txt` давно открытое соединение с AI-сервисом (и любые другие long-lived TLS-потоки) рвалось сразу после включения zapret.
- **Причина:** `Engine.run` не проверял `--dpi-desync-any-protocol`. Поток, чей TLS ClientHello не наблюдался (открыт до старта демона или вытеснен из flow-таблицы по `flowTTL`), имеет `Host == ""` и `L7 == 0/L7Unknown`. `hostlist_exclude` по пустому хосту не матчится, зато ipset-only профиль (p6/p7 `ipset = ipset-all`, покрывающий `8.0.0.0/9`) матчится, и `fake`/`multisplit` применяется к зашифрованным application-data записям — сервер делает RST (`ECONNRESET`). В nfqws такого нет: без `--dpi-desync-any-protocol` desync для нераспознанного протокола не выполняется.
- **Фикс:** в `internal/engine/engine.go` (`run`) оп пропускается, если `!co.Params.AnyProtocol` и `Flow.L7 == 0 || Flow.L7 == proto.L7Unknown`. Профили игр с `any_protocol = true` (p8/p9) работают как раньше. Дополнительно `8.47.69.0/32`, `8.6.112.0/32` внесены в `lists/ipset-exclude-user.txt` (на случай, если поток всё же распознан как TLS до исключения).
- **Тест:** `TestUnknownProtocolRequiresAnyProtocol` в `internal/engine/engine_test.go` (gated/any_protocol/known TLS). Поправлены тестовые стратегии в `divert_test.go`/`relay_test.go` (добавлен `any_protocol = true`, т.к. они шлют синтетический неизвестный payload) и `lists_test.go` (sentinel-тест использует временный файл вместо репозиторного `ipset-exclude-user.txt`). `CGO_ENABLED=0 go test ./...` — все пакеты `ok`.
- **Цена:** для «старых» потоков без наблюдаемого ClientHello desync не применяется — это компромисс в пользу стабильности; новые соединения (после включения демона) классифицируются по SNI и десинкаются как обычно.
- **Важно:** этот фикс оказался недостаточным — см. F-15: `Flow.L7` липкий, поэтому после ClientHello гейт переставал срабатывать на application data.

### F-15 — десинк применялся к каждому пакету данных, а не к ClientHello; YouTube «прогревался» и грузил 20 МБ фейков наверх — FIXED
- **Симптом:** YouTube-видео долго начинало играть, но после перемотки/буферизации играло быстро; `--block-quic` немного помог, но не устранил. `zaprctl status` после 1.5–3 минут: `matched 10–19`, `desyncs 2273–2863`, `injected 16041–20297`, `bytes_out 16–21 MB` при `bytes_in ~1 MB`.
- **Причина:** `Flow.L7` липкий (нужен для выбора профиля), а гейт `any_protocol` в `Engine.run` из F-13 проверял именно `Flow.L7`. После первого TLS ClientHello поток навсегда считался TLS, поэтому **каждый** исходящий пакет с payload (HTTP/2-запросы, WINDOW_UPDATE, PING, TLS application data) получал 6 фейковых ClientHello (`badseq`) + `multisplit` — до 7–8 пакетов вместо одного. В zapret (`nfq/desync.c`) L7 определяется по **текущему** пакету: `IsTLSClientHello(payload)` ложно для application data → `l7proto = UNKNOWN` → `not applying tampering to unknown protocol` (если нет `any_protocol=1`). Апстрим-порт не повторил это поведение.
- **Фикс:** в `Engine.run` проверка `!co.Params.AnyProtocol && c.Info.Proto == proto.L7Unknown` (информация о текущем пакете, не `Flow.L7`). Профили с `any_protocol = true` (p8/p9 игры) работают как раньше. Тот же эффект исправлен для UDP: последующие датаграммы после QUIC Initial/STUN больше не получают лишние fake-пакеты без `any_protocol`.
- **Тест:** `TestApplicationDataIsNotDesyncedAfterClientHello` (gated/any_protocol) в `internal/engine/engine_test.go`; `CGO_ENABLED=0 go test ./...` — все пакеты `ok`.
- **Проверка на машине:** после переустановки в `zaprctl status` число `desyncs` должно стать сравнимо с `matched` (порядка 1–несколько на соединение), `injected` — десятки/сотни, а не десятки тысяч; видео должно начинаться быстро.
- **Сопутствующее:** в `Makefile` добавлен `BLOCK_QUIC ?= 1` — `make install` теперь ставит демон с `--block-quic` (отключается `BLOCK_QUIC=0`), чтобы Chrome не ждал QUIC-таймаутов.

### F-14 — `zaprctl use`/`make install` печатают «datapath is not running» во время рестарта — OPEN (косметика)
- **Симптом:** сразу после `make install` и `sudo zaprctl use general-alt4` вывод: `datapath restarting ... ! the datapath is not running, so this takes effect when it starts (zaprctl start)`. Через секунду `zaprctl status` показывает `datapath running`, в логе `datapath divert is running`.
- **Причина:** `use` меняет стратегию и перезапускает datapath асинхронно; CLI проверяет статус до завершения рестарта и печатает ложное предупреждение. На работу не влияет.
- **План:** в `zaprctl use`/`install` трактовать состояние `restarting` как штатное и не советовать `zaprctl start`.

### F-12 — дефолт `cloud-gaming` не работает для YouTube на сети пользователя — FIXED (выбором стратегии)
- **Симптом:** `zaprctl test` с `cloud-gaming`: `youtube.com`, `youtubei api`, `googlevideo` — timeout (0 ms); `i.ytimg.com`, `youtu.be`, Discord, Google, Cloudflare — ok.
- **Причина:** профиль p4 `cloud-gaming` для `list-google.txt` использует `fake (fooling=ts)` + `hostfakesplit (fooling=ts)`; на этом провайдере не срабатывает.
- **Фикс:** `zaprctl autopick --suite all` перебрал стратегии: `general-alt4` — 4/4 targets (fake `fooling=badseq` + `multisplit`), остановился досрочно и активировал её. После этого YouTube заработал. В продукте автоподбор должен быть частью первичной настройки, а не ручным шагом.

---

## 2. Результаты проверок на этой машине

### 2026-12-15 — baseline
- `go build ./...` — OK; `CGO_ENABLED=0 go test ./...` — все пакеты `ok` (Go 1.27.5).
- `make build` — `bin/zapretd`, `bin/zaprctl`, `bin/batconv` (v0.2.0, arm64).
- `sudo ./bin/zaprctl probe` — **10/10 PASS**, вердикт `full-parity-possible`, cleanup 9/9 ok, `/etc/pf.conf` sha256/mtime не изменились.
  - **Оговорка:** на момент пробы активен VPN-маршрут по умолчанию `utun9` (Tailscale, `100.92.99.12`, exit node); probe предупредил, что стадии 5–9 мерили VPN-путь. Перед реальными тестами VPN/exit node выключить.
  - `zaprctl vpn status`: `utun9 is not recognised as any known VPN` (Tailscale); `doctor` предупреждает про Tailscale и советует выключить exit node.
- `make install` — первая попытка упала с F-01; после фикса повторяется.

---

## 3. План нашей версии (продукт)

Цель: однокнопочное macOS-приложение с интерфейсом и понятными статусами поверх Go-демона.

- Меню-бар приложение (SwiftUI `MenuBarExtra` / AppKit), иконка состояния: выключено / включено / ошибка.
- Одна кнопка «Включить» / «Выключить» (через control-сокет демона `/var/run/zapret-mac.sock`).
- Панель статуса: активный транспорт, стратегия, счётчики, состояние PF, VPN/Tailscale, DNS-утечки, кнопка «Проверить» (`zaprctl test`).
- Установка в один клик: подписанный и нотаризованный `.dmg` с `.app`; один запрос пароля на установку LaunchDaemon.
- Автоподбор стратегии (`autopick`) и реакция на смену сети/провайдера.
- «Почему не работает» — человекочитаемая диагностика (`doctor`) внутри UI.
- Приватность/антиутечки: DNS/DoH-проверки, поведение при падении демона/VPN, split-routing не только Happ.

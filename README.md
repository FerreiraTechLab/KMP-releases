# KMP releases

Downloads oficiais do **KMP**, o instalador de homebrews para handhelds que distribui os pacotes por BitTorrent a partir de um catálogo assinado. [English below](#english).

> **Alfa fechada.** Estas versões são para um grupo pequeno de testadores. Espere bugs e mudanças sem aviso.

Documentação completa: <https://kpm-ferreiratechlab.web.app>

Código-fonte, sob a GNU GPL 3.0 ou posterior: [Client e daemon](https://github.com/FerreiraTechLab/KMP) e [Publisher](https://github.com/FerreiraTechLab/KMP-Publisher). O [catálogo](https://github.com/FerreiraTechLab/KMP-catalog) usa a licença MIT.

## Downloads

As versões ficam em [Releases](https://github.com/FerreiraTechLab/KMP-releases/releases).

| Aplicativo | Para quem | Arquivo |
| --- | --- | --- |
| **KMP Client** | Quem baixa e instala jogos no console | `KMP-v<versão>.zip` |
| **KMP Publisher** | Quem publica ports no catálogo | `KMP-Publisher-<versão>-linux-x64.AppImage`, `KMP-Publisher-<versão>-windows-x64-setup.exe`, `KMP-Publisher-<versão>-macos-arm64.dmg` (Apple Silicon) ou `KMP-Publisher-<versão>-macos-x64.dmg` (Intel) |

### KMP Client no console

Funciona em firmwares compatíveis com PortMaster em `aarch64` (dArkOS, ArkOS, ROCKNIX, UnofficialOS, muOS e outros).

1. Extraia o ZIP e copie `KMP.sh` e a pasta `KMP/` para a pasta de Ports do cartão. **No muOS**, os dois ficam em pastas diferentes: `KMP.sh` em `ROMS/Ports/` e a pasta `KMP/` em `ports/`, na raiz do cartão. Veja [Instalação por firmware](https://kpm-ferreiratechlab.web.app/docs/client/installation/).
2. Abra **KMP** pelo menu Ports.

O console também semeia o que baixou (até 1 MiB/s por padrão, pausando com bateria abaixo de 30%, a não ser que o carregador esteja ligado), ajudando os próximos a baixar mais rápido. Consoles na mesma rede se encontram sozinhos e trocam os pacotes direto pela rede local.

### KMP Publisher no computador

Os instaladores ainda **não são assinados**, então o sistema avisa na primeira vez:

- **Linux:** `chmod +x KMP-Publisher-<versão>-linux-x64.AppImage` e execute o arquivo.
- **Windows:** no aviso do SmartScreen, clique em **Mais informações → Executar assim mesmo**.
- **macOS:** abra o DMG, arraste o app para Aplicativos e, na primeira abertura, clique com o botão direito no app e escolha **Abrir**.

Com o Publisher aberto, os consoles da mesma rede encontram o computador sozinhos e baixam os pacotes dele direto pela rede local.

## Atualizações

Depois da primeira instalação, as versões novas chegam pelo próprio aplicativo:

- **KMP Client** (a partir da 0.2.55): abra o menu do Client e escolha **Atualizar KMP**.
- **KMP Publisher** (a partir da 0.3.9): um aviso aparece no painel com o botão **Atualizar**. No Linux ele troca o AppImage e reabre; no Windows abre o instalador novo; no Mac abre o DMG para você arrastar para Aplicativos.

## Conferindo os arquivos

Cada release traz `SHA256SUMS.txt`. Confira antes de instalar:

```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

No Windows (PowerShell): `Get-FileHash KMP-Publisher-<versão>-windows-x64-setup.exe` e compare com a linha correspondente.

A partir de dezembro de 2026, o `SHA256SUMS.txt` também vem assinado (`SHA256SUMS.txt.sig`) com a chave de releases do KMP, [`release-signing.pub`](release-signing.pub) neste repositório (impressão digital SHA-256 da chave: `4592090bb3023b4f…`). A assinatura prova que a lista de hashes veio do mantenedor, e não de quem tenha conseguido mexer nas releases:

```bash
openssl pkeyutl -verify -pubin -inkey release-signing.pub -rawin -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig
```

Precisa de OpenSSL 3. O Publisher, a partir da 0.3.13, faz essa conferência sozinho antes de se atualizar.

## Limitações conhecidas da alfa

- Há um único nó público semeando o catálogo; se ele cair, os downloads seguem pelos consoles que já têm os jogos.
- O Publisher precisa ficar aberto até o nó público receber um pacote novo; em conexões lentas isso pode levar quase uma hora para pacotes grandes.
- A cópia opcional de pacotes grandes no Release do fork pode falhar em conexões instáveis; o envio pelo BitTorrent continua mesmo assim.

## Relatando problemas

Abra uma [issue](https://github.com/FerreiraTechLab/KMP-releases/issues) dizendo o aplicativo, a versão, o sistema ou firmware e o que aconteceu. No console, anexe o pacote de diagnóstico gerado pelo KMP.

---

## English

Official downloads of **KMP**, the homebrew installer for handhelds that distributes packages over BitTorrent from a signed catalog.

> **Closed alpha.** These builds are for a small group of testers. Expect bugs and changes without notice.

Full documentation: <https://kpm-ferreiratechlab.web.app/en/docs/>

Source code, under the GNU GPL 3.0 or later: [Client and daemon](https://github.com/FerreiraTechLab/KMP) and [Publisher](https://github.com/FerreiraTechLab/KMP-Publisher). The [catalog](https://github.com/FerreiraTechLab/KMP-catalog) is MIT licensed.

Builds are under [Releases](https://github.com/FerreiraTechLab/KMP-releases/releases).

- **KMP Client** (`KMP-v<version>.zip`): for PortMaster-compatible `aarch64` firmwares. Copy `KMP.sh` and `KMP/` to the Ports folder and open **KMP** from the Ports menu. On **muOS**, `KMP.sh` goes to `ROMS/Ports/` and the `KMP/` folder to `ports/` at the root of the card; see [installation by firmware](https://kpm-ferreiratechlab.web.app/en/docs/client/installation/). The console also seeds what it downloaded (up to 1 MiB/s by default, pausing below 30% battery unless the charger is connected), and consoles on the same network find each other and share packages over the local network.
- **KMP Publisher**: AppImage for Linux, installer for Windows, and DMGs for Apple Silicon (`macos-arm64`) and Intel (`macos-x64`) Macs. The installers are **not signed** yet: on Linux run `chmod +x` first; on Windows choose **More info → Run anyway**; on macOS right-click the app and choose **Open** the first time.

After the first install, updates arrive in the apps themselves: from the Client menu (**Atualizar KMP**, since 0.2.55) and from the Publisher dashboard notice (since 0.3.9).

Verify downloads with `sha256sum -c SHA256SUMS.txt --ignore-missing`. Since December 2026, `SHA256SUMS.txt` is also signed (`SHA256SUMS.txt.sig`) with the KMP release key, [`release-signing.pub`](release-signing.pub); check it with `openssl pkeyutl -verify -pubin -inkey release-signing.pub -rawin -in SHA256SUMS.txt -sigfile SHA256SUMS.txt.sig` (OpenSSL 3). The Publisher checks it by itself from 0.3.13 on. Report problems in [issues](https://github.com/FerreiraTechLab/KMP-releases/issues) with the app, version, system or firmware, and what happened.

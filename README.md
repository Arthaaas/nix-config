# nix-config

Minha configuração NixOS para o desktop de casa e dois notebooks. Uso `nixos-unstable`, Niri com Noctalia v5 e Home Manager integrado ao NixOS. O `flake.lock` fixa as versões das dependências pra que as máquinas usem a mesma base.

## Qual configuração usar?

O nome depois de `.#` é o alvo do flake. Ele nem sempre é igual ao hostname.

| Máquina | Hostname | Alvo do flake | Configuração |
| --- | --- | --- | --- |
| Desktop de casa | `nixos` | `pc` | [`desktop-casa`](modules/hosts/desktop-casa/) |
| Notebook de casa | `nixos-notebook` | `notebook-casa` | [`notebook-casa`](modules/hosts/notebook-casa/) |
| Notebook da KOT | `kot247` | `notebook-kot` | [`notebook-kot`](modules/hosts/notebook-kot/) |

O desktop usa GRUB em UEFI, configuração declarativa dos monitores, NVIDIA e o perfil de jogos. Os dois notebooks usam systemd-boot e compartilham o perfil de trabalho, que inclui as ferramentas de desenvolvimento do ERP. Cada máquina tem seu próprio `hardware.nix`.

## Aplicar mudanças

Mantenha o checkout em `~/nix-config`. O Home Manager usa esse caminho pra criar os links das configurações do Noctalia.

A partir da raiz do repositório, rode **só** o comando da máquina em que você está:

```sh
sudo nixos-rebuild switch --flake .#pc              # Desktop de casa
sudo nixos-rebuild switch --flake .#notebook-casa   # Notebook de casa
sudo nixos-rebuild switch --flake .#notebook-kot    # Notebook da KOT
```

Se quiser só compilar antes de aplicar, troque `switch` por `build`. O modo `test` ativa a configuração na sessão atual sem torná-la padrão no próximo boot. Se adicionar um arquivo Nix novo que o flake usa, inclua esse arquivo no índice do Git antes do rebuild: o Nix não inclui arquivos não rastreados do checkout.

Pra atualizar só uma dependência, passe o nome do input e confira o diff antes de aplicar. Por exemplo, pro Zen:

```sh
nix flake update zen-browser
git diff -- flake.lock
```

## Onde mexer

- [`modules/hosts/`](modules/hosts/): hardware, boot, hostname, usuário, teclado e ajustes de cada máquina.
- [`modules/profiles/`](modules/profiles/): base compartilhada e diferenças entre os perfis de desktop e notebook.
- [`modules/features/`](modules/features/): módulos reutilizáveis de sistema, áudio, desktop, jogos e grupos de pacotes.
- [`modules/home/`](modules/home/) e [`modules/dotfiles/`](modules/dotfiles/): configuração do usuário e arquivos de programas como Fish, Kitty, Neovim, tmux e Noctalia.
- [`modules/archive/vms/`](modules/archive/vms/): configurações antigas de VMs, fora da lista de máquinas ativas.

O [`flake.nix`](flake.nix) declara os inputs e usa `flake-parts` e `import-tree` pra carregar os módulos. O Home Manager faz parte do rebuild do sistema; não precisa rodar `home-manager switch` separado.

## Niri e Noctalia

A configuração do Noctalia v5 fica em [`modules/dotfiles/noctalia-v5/`](modules/dotfiles/noctalia-v5/). O estado visual fica separado por hostname em [`modules/dotfiles/noctalia-v5-hosts/`](modules/dotfiles/noctalia-v5-hosts/). Mudanças feitas na interface podem aparecer direto no Git, porque o estado local é ligado ao checkout.

- `just --list`: lista os comandos disponíveis.
- `just sync-noctalia`: sincroniza as configurações visuais do host atual.
- `just sync-noctalia-common`: usa o estado atual como base pra hosts novos.
- `just sync-noctalia-legacy`: sincroniza a configuração antiga, fora da sessão v5.

Antes de commitar configurações visuais, confira o `git status --short` e deixe de fora arquivos de estado privado, como o histórico de notificações. Nos notebooks, ajustes de monitor feitos pelo `nwg-displays` ficam no `monitor.kdl` local; a configuração dos monitores do desktop vem de [`data/desktop-casa-display-settings.nix`](data/desktop-casa-display-settings.nix). Mais detalhes no [guia de sessões do Niri](docs/niri-shell-sessions.md).

# tvbox-firmwares

Artefatos de firmware **por modelo** de TV box usados na construção das imagens do
[chonOS](https://os.chon.group). Não é uma imagem para gravar: é o conjunto de
arquivos que só existem naquele aparelho — bootloader, script de boot do U-Boot,
DTB e overlays — e que o script de build copia para dentro da imagem.

> English: per-model TV box firmware artifacts (bootloader, U-Boot boot script,
> DTB and overlays) consumed by the [chonOS](https://os.chon.group) image build.
> Folder name must match `TVBOXMODEL` in the build script.

## Quem consome este repositório

| Script (repositório `buildChonOS`) | Pasta lida | Modelos |
| ---------------------------------- | ---------- | ------- |
| `TV-BOX/rk322x/chonos2RK322x.sh` | `.cache/tvboxes/<TVBOXMODEL>` | família Rockchip RK322x |
| `TV-BOX/h6/chonos2H6.sh` | idem, quando houver pasta aqui | família Allwinner H6 (ainda não publicado) |

O `buildChonOS` é um repositório **privado** do grupo; por isso não há link para
ele aqui. Nada neste repositório depende de acesso a ele: o contrato de caminhos
está descrito abaixo e é tudo que o build precisa.

O script clona este repositório em `.cache/tvboxes` (clone raso, com `git pull` a
cada build) e exige que exista uma pasta com o nome exato do `TVBOXMODEL`. Se não
existir, o build aborta com `ERRO: modelo 'X' não encontrado`.


## Estrutura

```text
tvbox-firmwares/
├── README.md
└── rk322x-box/                     ← nome da pasta = TVBOXMODEL no script
    ├── README.md                   ← dados do modelo (fotos, chips, boot)
    ├── boot/                       ← arquivos de boot da placa (usados no build)
    │   ├── armbianEnv.txt
    │   ├── boot.cmd  boot.scr  boot.bmp
    │   ├── dtb-6.18.25-current-rockchip/
    │   │   ├── rk322x-box.dtb
    │   │   └── overlay/*.dtbo
    │   └── config-, System.map-, vmlinuz-, initrd-, uInitrd-6.18.25-current-rockchip
    ├── modules/6.18.25-current-rockchip/   ← legado (ver aviso abaixo)
    └── img/                        ← fotos do aparelho
```

## Contrato com o build

O script lê **apenas** estes caminhos. Nada além disso é copiado para a imagem.

| Caminho no modelo | Obrigatório | Como é usado |
| ----------------- | :---------: | ------------ |
| `u-boot-rockchip.bin` | sim¹ | `dd` em raw, `bs=512 seek=64` |
| `idbloader.img` + `u-boot.img` | alternativa¹ | `dd` em `seek=64` e `seek=16384` |
| `boot/armbianEnv.txt` | sim | vai para `/boot`; `rootdev` é reescrito com o UUID da partição raiz |
| `boot/boot.cmd` e `boot/boot.scr` | sim | script do U-Boot; `boot.scr` é o `boot.cmd` compilado com `mkimage` |
| `boot/boot.bmp` | opcional | splash do U-Boot (usado quando `bootlogo=true`) |
| `boot/dtb-<versão>/<placa>.dtb` | sim | copiado para `/boot/dtb-$kernel/` **e** para `/boot/dtb-$kernel/rockchip/` |
| `boot/dtb-<versão>/overlay/*.dtbo` | opcional | overlays citados em `overlays=` no `armbianEnv.txt` |
| `modules/<versão>/` | não | legado: o kernel passou a ser instalado via `apt` (ver abaixo) |

¹ O bootloader pode estar em `conf/u-boot-rockchip.bin` dentro do `buildChonOS`;
essa cópia tem precedência sobre a do repositório. Hoje `rk322x-box` **não** traz
bootloader aqui, então o build depende do `conf/`.

## Modelos disponíveis

| Pasta | SoC | Arquitetura | Aparelhos atendidos | Referência de kernel |
| ----- | --- | ----------- | ------------------- | -------------------- |
| `rk322x-box` | Rockchip RK3229 (RK322x) | `armhf` (Cortex-A7) | MXQ 4K, MXQ Pro 4K, MXQ Pro 4K 5G, TX2 | 6.18.25-current-rockchip |

Os quatro modelos RK322x compartilham o mesmo DTB (`rk322x-box.dtb`, modelo
*"Generic RK322x Tv Box board"*) e os mesmos arquivos de boot; o que muda entre
unidades é o chip de Wi-Fi — veja [`rk322x-box/README.md`](rk322x-box/README.md).

A família Allwinner H6 (H10, TX8) ainda não tem pasta aqui. O build H6 lê os
dados de `TV-BOX/h6/tvboxes-staging/h6` (bootloader `u-boot-sunxi-with-spl.bin`,
`armbianEnv.txt`, `boot.cmd`, `boot.scr`, `overlay-user/wifi-delay.dtbo` e o DTB
`sun50i-h6-tanix-tx6.dtb`), e o próprio script já prevê migrar para este
repositório. Quando isso acontecer, a pasta deve se chamar `h6`.

## O que o build faz com isso

1. `git clone --depth 1` (ou `git pull --ff-only`) para `.cache/tvboxes`.
2. Confere se existe `.cache/tvboxes/$TVBOXMODEL`; aborta se não existir.
3. Grava o bootloader Rockchip nos setores raw da imagem.
4. Copia `armbianEnv.txt`, `boot.cmd`, `boot.scr` e, se houver, `boot.bmp` para `/boot`.
5. Reescreve `rootdev=` no `armbianEnv.txt` com o UUID real da partição criada.
6. Instala o kernel via `apt` (`linux-image-current-rockchip`) dentro do chroot.
7. Injeta o `.dtb` do modelo em `/boot/dtb-$kernel/`, incluindo o subdiretório
   `rockchip/` que alguns `boot.cmd` procuram.
8. Verifica que `zImage`, `uInitrd` e `dtb` apontam para a versão de kernel
   instalada; se não, aborta antes de gerar a imagem.

## Aviso: kernel e módulos aqui estão desatualizados de propósito

O kernel `6.18.25-current-rockchip`, o `System.map`, o `config-` e toda a árvore
`modules/` são um **retrato** do sistema que deu boot no aparelho quando este
repositório foi criado. O script RK322x deixou de copiá-los: kernel e módulos
agora vêm do `apt`, rastreados pelo `dpkg`, e a versão é verificada durante o
build. Manter isso em dia aqui não muda a imagem — e, se mudar, cria divergência
entre o que está no repositório e o que realmente roda no aparelho.

Ou seja: `modules/` (~79 MB, 1.530 arquivos) é registro histórico e material de
consulta, não insumo de build. O `.dtb` e os overlays, por outro lado, **ainda
são usados** e por isso continuam presos à versão `6.18.25-current-rockchip`.
Ao trocar a versão do kernel no build, o caminho `boot/dtb-<versão>/` precisa ser
renomeado junto, senão a injeção do DTB falha.

## Cuidado ao clonar no Windows

Três armadilhas, todas herdadas do fato de isso ser um retrato de um sistema de
arquivos Linux.

**Symlinks.** `boot/dtb`, `boot/zImage`, `boot/uInitrd` e `modules/<versão>/build`
são symlinks no git (modo `120000`). Sem `core.symlinks=true`, o Windows os
materializa como arquivos de texto com o caminho de destino dentro — e um
`rsync -a` dessa pasta leva lixo para a imagem. O build não depende deles.

**Nomes que diferem só por caixa.** Em `modules/.../net/netfilter/` existem quatro
pares que o kernel gera e que o Windows não consegue representar:
`xt_DSCP.ko`/`xt_dscp.ko`, `xt_HL.ko`/`xt_hl.ko`, `xt_RATEEST.ko`/`xt_rateest.ko`
e `xt_TCPMSS.ko`/`xt_tcpmss.ko`. No checkout, um sobrescreve o outro e o
`git status` acusa arquivo modificado sem que ninguém tenha mexido. **Nunca rode
`git add -A` neste repositório a partir do Windows** — o commit apagaria um dos
lados de cada par.

**Fim de linha.** O `.gitattributes` marca os binários e força LF nos arquivos de
texto; sem ele, `core.autocrlf=true` corrompe `.ko` que o git classifica como
texto. Se um arquivo aparecer com tamanho menor do que no `git show`, foi
conversão de fim de linha, não edição: restaure com
`git -c core.autocrlf=false checkout -- <arquivo>`.

## Como adicionar um modelo

1. Escolha o nome da pasta igual ao valor de `TVBOXMODEL` no script (ex.: `h6`).
2. Pegue o bootloader que comprovadamente dá boot no aparelho:
   `u-boot-rockchip.bin` (RK) ou `u-boot-sunxi-with-spl.bin` (Allwinner).
3. Copie de `/boot` de uma instalação que já boota: `armbianEnv.txt`, `boot.cmd`,
   `boot.scr` e, se houver, `boot.bmp`. Ajuste `overlays=` e `fdtfile=` se o
   aparelho exigir outro conjunto.
4. Copie o DTB para `boot/dtb-<versão-do-kernel>/<placa>.dtb`, mantendo os
   overlays em `overlay/`.
5. Fotografe caixa, embalagem e placa; salve em `img/`.
6. Escreva o `README.md` do modelo com o que muda nele: SoC, memória, chip de
   Wi-Fi, eMMC/NAND, botões, LEDs.
7. Rode o build com `TVBOXMODEL` apontando para a pasta nova e confirme que a
   imagem sobe.

## Documentação relacionada

- [`tv-box-linux`](https://github.com/caioamorimr/tv-box-linux) — identificação de
  hardware, instalação, drivers de Wi-Fi e a família H6.
- `buildChonOS` — scripts que geram as imagens para PC, Raspberry Pi e TV box;
  repositório privado do grupo, sem link público.
- [chonOS](https://os.chon.group) — sistema operacional para sistemas
  multiagentes BDI embarcados.

## Licença e origem

Bootloader (U-Boot) e DTB/overlays derivam do kernel Linux e do U-Boot, ambos
GPL-2.0. As fotos são do projeto. O repositório ainda não tem um arquivo
`LICENSE`; até que tenha, vale tratar o conteúdo como GPL-2.0 para os artefatos
derivados.

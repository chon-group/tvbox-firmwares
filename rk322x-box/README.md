# rk322x-box

Firmware do modelo genérico **RK322x TV box** (Rockchip RK3229) usado pelo
`chonOS` nas unidades MXQ 4K, MXQ Pro 4K, MXQ Pro 4K 5G e TX2.

| Caixa | Embalagem | Placa |
| :---: | :-------: | :---: |
| ![Caixa](./img/foto-modelo.jpeg) | ![Embalagem](./img/foto-modelo-caixa.jpeg) | ![Placa](./img/foto-modelo-hardware.jpeg) |

| Item | Valor |
| ---- | ----- |
| SoC | Rockchip RK3229 (família RK322x), 4× Cortex-A7 |
| Arquitetura | `armhf` (ARMv7) |
| DTB | `rk322x-box.dtb` — *"Generic RK322x Tv Box board"*, `rockchip,rk3229` |
| Kernel de referência | `6.18.25-current-rockchip` |
| Bootloader | Rockchip (não versionado aqui; ver [Bootloader](#bootloader)) |
| `TVBOXMODEL` no build | `rk322x-box` |

Os quatro modelos compartilham o mesmo DTB, o mesmo `boot.cmd` e o mesmo
`armbianEnv.txt`. O que muda de unidade para unidade é o chip de Wi-Fi.

## Conteúdo da pasta

```text
rk322x-box/
├── boot/
│   ├── armbianEnv.txt              variáveis lidas pelo boot.scr
│   ├── boot.cmd / boot.scr         script do U-Boot (fonte e compilado)
│   ├── boot.bmp                    splash do U-Boot
│   ├── dtb-6.18.25-current-rockchip/
│   │   ├── rk322x-box.dtb          DTB injetado no build
│   │   └── overlay/                45 overlays (cpu, ddr3, emmc, led, wifi…)
│   ├── config-6.18.25-current-rockchip
│   ├── System.map-6.18.25-current-rockchip
│   ├── vmlinuz-6.18.25-current-rockchip + zImage (symlink)
│   ├── initrd.img-6.18.25-current-rockchip
│   └── uInitrd-6.18.25-current-rockchip + uInitrd (symlink)
├── modules/6.18.25-current-rockchip/   árvore de módulos (legado)
└── img/                                fotos do aparelho
```

## O que o build usa

Só quatro coisas saem daqui para a imagem:

- `boot/armbianEnv.txt`, `boot/boot.cmd`, `boot/boot.scr` (e `boot.bmp`, se existir);
- `boot/dtb-6.18.25-current-rockchip/rk322x-box.dtb`, copiado para
  `/boot/dtb-$kernel/` e para `/boot/dtb-$kernel/rockchip/`.

O kernel, o initramfs e a árvore `modules/` **não são copiados**: desde a
mudança do script RK322x, o kernel vem do `apt`
(`linux-image-current-rockchip`) e é verificado por `readlink` durante o build.
Se o caminho `boot/dtb-6.18.25-current-rockchip/` não existir para a versão de
kernel instalada, a injeção do DTB falha e o build aborta.

### armbianEnv.txt

```text
verbosity=1
extraargs=coherent_pool=2M      # pool de memória coerente para os drivers de rede
bootlogo=false
overlay_prefix=rk322x
fdtfile=rk322x-box.dtb
rootdev=UUID=...                # reescrito pelo build com o UUID da partição criada
rootfstype=ext4
overlays=cpu-hs emmc led-conf-default
usbstoragequirks=0x2537:0x1066:u,0x2537:0x1068:u
```

Os overlays em uso são três: `cpu-hs` (governor/estabilidade de CPU), `emmc` e
`led-conf-default`. O restante do diretório `overlay/` fica disponível para
ajuste por unidade — `bt-8723cs` (Bluetooth do RTL8723BS), `wlan-alt-wiring`
(inversão dos pinos de SDIO do Wi-Fi), `ddr3-330/528/660/800` (ajuste de
frequência de memória em unidade instável), `emmc-ddr-ph45/ph180`, `nand`,
`ir-wakeup`, `cpu-hs-lv`, `cpu-stability`, `usb-otg-peripheral` e `led-conf1..8`.

### Recuperação por maskrom

O `boot.cmd` deste modelo traz uma rotina de recuperação: se o GPIO 121
(banco 3, pino 25) estiver em nível baixo durante o boot, o U-Boot grava
`0xEF08A53C` no registrador `GRF os_reg[0]` (`0x110005c8`) e reinicia em modo
maskrom — o aparelho passa a aparecer para a ferramenta de gravação Rockchip
sem precisar de curto na eMMC.

```text
if gpio input 121; then
	echo "Resetting into MASKROM mode..."
	mw.l 0x110005c8 0xEF08A53C 1
	reset
fi
```

## Bootloader

Este repositório **não** guarda o bootloader do `rk322x-box`. O build procura,
nesta ordem:

1. `conf/u-boot-rockchip.bin` dentro do `buildChonOS` (é o que o projeto usa hoje);
2. `rk322x-box/u-boot-rockchip.bin` neste repositório;
3. `rk322x-box/idbloader.img` + `rk322x-box/u-boot.img`.

Sem um dos três, o build aborta. Se o bootloader for versionado aqui, precisa ser
o que comprovadamente dá boot nesta placa — o U-Boot do RK322x é sensível a
diferença de DDR entre lotes.

## Wi-Fi

Três variantes de chip aparecem nas unidades RK322x do projeto. Identificar a
variante antes de instalar driver é obrigatório: driver errado deixa o chip mudo,
sem mensagem de erro clara.

| Chip | Driver | Situação |
| ---- | ------ | -------- |
| RSV6200A | `ssv6051` (no kernel) | funciona sem passo extra |
| SSV6X5X / SV6256P | `ssv6x5x` externo (DKMS) | precisa compilar contra o kernel em uso |
| RTL8723BS | `r8723bs` (staging) | módulo de staging + firmware `rtlwifi/rtl8723bs_nic.bin` |

Os módulos correspondentes estão em `modules/6.18.25-current-rockchip/`, mas são
do kernel de referência: para o kernel instalado via `apt`, compile de novo.

Além do módulo, o SSV6X5X precisa de dois arquivos em `/lib/firmware/`:
`ssv6x5x-sw.bin` (firmware) e `ssv6x5x-wifi.cfg` (configuração de RF). Nome ou
caminho diferente do esperado pelo módulo = interface não sobe.

## Referências

**Ferramentas**

- [Multitool RK322x](https://apt.undo.it:7243/multitool-rk322x.xz) — imagem de
  recuperação e gravação para a família RK322x.
- [Armbian: Multitool em MXQ 4K](https://forum.armbian.com/topic/35201-cant-boot-multitool-on-ott-mxq-4k-not-pro-rk3229-box/)
  — relato de boot e uso do Multitool nesses aparelhos.

**Wi-Fi**

- [Armbian: SV6256P no kernel 6.x](https://forum.armbian.com/topic/57960-sv6256p-wifi-now-working-on-linux-6x-armbian-tested/)
  — estado do suporte e sintomas de driver errado.
- [Fonte do driver SV6256P](https://github.com/cdhigh/armbian_sv6256p) — código
  que compila o módulo `ssv6x5x.ko`.

**Documentação do projeto**

- [`tv-box-linux`](https://github.com/caioamorimr/tv-box-linux) — identificação de
  hardware, instalação, drivers e a família H6.

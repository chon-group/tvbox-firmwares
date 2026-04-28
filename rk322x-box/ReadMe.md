# rk322x-box


| Modelo (Exterior) | Caixa / Embalagem | Hardware (Interno) |
| :---: | :---: | :---: |
| ![foto-modelo](./img/foto-modelo.jpeg) | ![foto-modelo-caixa](./img/foto-modelo-caixa.jpeg) | ![foto-modelo-hardware](./img/foto-modelo-hardware.jpeg) |

---

## 🔗 References

### 🛠 Ferramentas e Sistema
* **[Armbian Fórum: Multitool Reference](https://forum.armbian.com/topic/35201-cant-boot-multitool-on-ott-mxq-4k-not-pro-rk3229-box/)** *Documentação sobre boot e uso do Multitool em dispositivos OTT MXQ.*
* **[Multitool Download Link](https://apt.undo.it:7243/multitool-rk322x.xz)** *Link direto para a imagem de recuperação e flash (rk322x).*

### 📶 Wi-Fi Drivers (SV6256P)
* **[Fórum Armbian: Wi-Fi Driver Discussion](https://forum.armbian.com/topic/57960-sv6256p-wifi-now-working-on-linux-6x-armbian-tested/)** *Discussão técnica sobre o suporte ao chip SV6256P no Kernel 6.x.*
* **[GitHub: SV6256P Driver Source](https://github.com/cdhigh/armbian_sv6256p)** *Repositório com o código-fonte necessário para compilar o módulo `ssv6x5x.ko`.*

---
**Nota técnica:** Lembre-se que para o Wi-Fi funcionar, além do driver compilado, os arquivos de firmware (`.bin` e `.cfg`) devem estar em `/lib/firmware/` com a nomenclatura correta esperada pelo kernel.
# KGF Desktop Install — Transforme seu Android em um "computador"

> Guia em português para instalar um **desktop Linux completo no Android** usando Termux + Termux:X11.  
> Baseado no guia original: https://github.com/Ehmunna/Mobile-Convert-Computer  
> O instalador usado é o **Termux Desktop**, de sabamdarif: https://github.com/sabamdarif/termux-desktop

Com isso você abre uma área de trabalho Linux (Xfce, LXQt, etc.) em uma janela no celular, com terminal, navegador, editor e apps Linux — usando o teclado e o toque do próprio aparelho (ou um mouse/teclado Bluetooth).

---

## Requisitos

| Item | Mínimo |
|---|---|
| Android | 8.0 ou superior |
| RAM | 3 GB ou mais (recomendado) |
| Armazenamento livre | 3–4 GB |
| Internet | ~1,5–2 GB de download durante a instalação |

> ⚠️ **Use o Termux do F-Droid ou do GitHub.** O Termux da Play Store está desatualizado e **não funciona** para isso.

---

## Downloads dos apps (espelho neste repositório)

Cópias dos APKs para facilitar (os originais estão nos links oficiais):

| App | Arquivo | Download |
|---|---|---|
| Termux:X11 | `termux-x11.apk` (14,7 MB) | [baixar](https://github.com/Promes101/KGF-descktop-installar/releases/download/apps/termux-x11.apk) |
| ashell | `ashell.apk` (2,2 MB) | [baixar](https://github.com/Promes101/KGF-descktop-installar/releases/download/apps/ashell.apk) |

Página da release: https://github.com/Promes101/KGF-descktop-installar/releases/tag/apps

Conferir integridade (SHA-256):

```
7aaf50be6a2de883f32278cea89abe1be2f02e693eff9e3411271c7736b30976  termux-x11.apk
cf52769d27dc4e715dbfced7e2f3fce52cab09da0645bca83ffc8c66860726f4  ashell.apk
```

> Termux:X11 oficial: https://github.com/termux/termux-x11/releases

---

## Passo a passo

### 1) Instale o Termux

Baixe e instale o Termux de uma fonte oficial:

- F-Droid: https://f-droid.org/packages/com.termux/
- GitHub (APK): https://github.com/termux/termux-app/releases

> Se o Android pedir, permita "instalar apps desconhecidos" para o navegador/gerenciador de arquivos.

### 2) Instale o Termux:X11

O Termux:X11 é o app que mostra a tela do desktop Linux.

- Baixe em: https://github.com/termux/termux-x11/releases
- Instale o APK mais recente (mesma arquitetura do seu aparelho — na dúvida, o `arm64-v8a`).

> O guia original também indica os links do Telegram: https://t.me/ehmunnax/16 (Termux) e https://t.me/ehmunnax/18 (Termux:X11). Prefira sempre as páginas oficiais acima.

### 3) Abra o Termux e atualize os pacotes

No Termux, digite (toque em cada linha e dê Enter):

```bash
apt update -y
apt upgrade -y
```

Se aparecer alguma pergunta durante o `upgrade`, aceite o padrão (geralmente `Y`).

### 4) (Android 12 ou superior) Desative o "Phantom Process Killer"

O Android 12+ pode matar processos do desktop. Antes de instalar, veja como desativar:  
https://github.com/sabamdarif/termux-desktop/blob/main/docs/disable-phantom-process-killing.md

> Se você não sabe fazer isso, pode tentar instalar mesmo assim — mas o desktop pode fechar sozinho em aparelhos mais recentes.

### 5) Rode o instalador do Termux Desktop

Ainda no Termux, execute o comando único:

```bash
bash <(curl -Lf https://raw.githubusercontent.com/sabamdarif/termux-desktop/main/setup-termux-desktop)
```

Durante a instalação:

1. Escolha o ambiente de desktop (por exemplo **Xfce**, o mais leve e recomendado para começar).
2. Escolha o estilo/tema quando perguntado.
3. Aguarde — o download e a instalação demoram bastante (1,5–2 GB).

> Instalação "lite" (sem pacotes opcionais, mais rápida):
> ```bash
> export LITE=true
> bash <(curl -Lf https://raw.githubusercontent.com/sabamdarif/termux-desktop/main/setup-termux-desktop)
> ```

### 6) Inicie o desktop

No Termux:

```bash
tx11start
```

Isso abre o app **Termux:X11** com a sua área de trabalho Linux.

Para parar:

```bash
tx11stop
```

### 7) Dicas de uso

- **Sem aceleração de vídeo / tela com problemas:**
  ```bash
  tx11start --nogpu
  ```
- **Desenho "legado" (compatibilidade):**
  ```bash
  tx11start --legacy
  ```
- **Ver todas as opções:**
  ```bash
  tx11start --help
  ```
- **Reiniciar o desktop do zero:** feche o Termux:X11, rode `tx11stop` e depois `tx11start` de novo.
- **Mouse/teclado:** funciona com mouse e teclado Bluetooth/USB (OTG). No app Termux:X11 há opções de toque simulando mouse.

---

## Problemas comuns

- **`tx11start: command not found`** — o instalador não terminou. Rode o comando do passo 5 novamente e espere até o fim.
- **Termux fecha sozinho / desktop morre** — desative o Phantom Process Killer (passo 4) e, nas configurações do Android, coloque o Termux e o Termux:X11 como **"Sem restrições"** de bateria.
- **Tela preta no Termux:X11** — tente `tx11start --nogpu --legacy`.
- **Falta de espaço** — libere 4 GB ou mais antes de começar.
- **Termux da Play Store não funciona** — desinstale e use o do F-Droid/GitHub (passo 1).

---

## Créditos

- Guia original: **Ehmunna** — https://github.com/Ehmunna/Mobile-Convert-Computer
- Instalador: **sabamdarif/termux-desktop** — https://github.com/sabamdarif/termux-desktop
- Termux: https://termux.dev/ · Termux:X11: https://github.com/termux/termux-x11

Este repositório contém apenas um guia em português (não redistribui os apps nem o instalador). Todo o crédito é dos projetos originais.

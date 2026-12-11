<div align="center">

# 🌌 Bodhi Linux 7.0 — Modern & Lightweight Rice (Moksha)

![Bodhi Linux](https://shields.io)
![WM](https://shields.io)
![Terminal](https://shields.io)
![RAM](https://shields.io)

**Um rice moderno, translúcido e ultraleve para o Bodhi Linux (Moksha Desktop), unindo minimalismo estilo macOS, estética anime e baixíssimo consumo de RAM.**

[📖 Ler o Tutorial Completo](./TUTORIAL.md) • [📸 Ver Screenshots](#-screenshots) • [🛠️ Ferramentas Usadas](#%EF%B8%8F-especificações--ferramentas)

</div>

---

## 📸 Screenshots

### 1. Desktop Limpo + Kitty & Fastfetch Personalizado
![Desktop Principal](./screenshots/shot-2026-12-11_00-25-27.png)

### 2. Streaming de Música Transparente (`ytfzf`) + Visualizador de Áudio (`cava`)
![Player e Visualizador](./screenshots/music.png)

---

## ✨ Destaques deste Rice

* **Transparência Adaptável ao Wallpaper:** Como a barra superior (*Shelf*), a dock (*Plank*) e o terminal (*Kitty*) usam transparência real via compositor, **trocar apenas o papel de parede transforma completamente a paleta visual do sistema**.
* **Baixíssimo Consumo de Memória:** Pensado para hardware modesto (4 GB de RAM), mantendo todo o visual moderno rodando liso sem engasgos.
* **Áudio Online sem Navegador:** Busca e reprodução direta do YouTube e SoundCloud no terminal com fundo 100% transparente (`ytfzf` + `mpv`) acompanhado de ondas sonoras em tempo real (`cava`).

---

## 🛠️ Especificações & Ferramentas

| Componente | Ferramenta / Configuração |
| :--- | :--- |
| **Sistema Operacional** | Bodhi Linux 7.0 (Ubuntu 22.04 LTS base) |
| **Ambiente / WM** | Moksha Desktop (Enlightenment fork / X11) |
| **Tema & Ícones** | `MokshaArcDark` + `Arc-Dark` (GTK) + `Papirus-Dark` |
| **Compositor** | Picom (`moksha-module-compton` com Shelf translúcida) |
| **Dock** | Plank (Tema `Transparent` + `Intellihide`) |
| **Terminal** | Kitty (Opacidade `0.80` + Paleta *Tokyo Night*) |
| **System Fetch** | Fastfetch (`kitty-direct` com imagem customizada + cores ciano) |
| **Música & Áudio** | `ytfzf` (`mpv` + `yt-dlp`) + `cava` |

---

## 📖 Tutorial Completo

Quer reproduzir exatamente esse visual no seu Bodhi Linux do zero?  
👉 **[Clique aqui para acessar o Guia Completo em Texto (`TUTORIAL.md`)](./TUTORIAL.md)**

---

## 📂 Estrutura do Repositório

```text
bodhi_linux_modern_rice/
├── kitty/
│   └── kitty.conf              # Configuração de transparência e cores do Kitty
├── fastfetch/
│   ├── config.jsonc            # Layout em ciano e suporte a imagem no terminal
│   └── anime.png               # Imagem usada no logo do Fastfetch
├── compton/
│   └── compton.conf            # Regra de opacidade (vidro fumê) para a Shelf
├── screenshots/
│   ├── shot-2026-12-11_00-25-27.png             # Print principal do desktop
│   └── music.png               # Print com ytfzf + cava
├── TUTORIAL.md                 # Guia completo passo a passo
└── README.md                   # Apresentação do projeto
```

---

## 📄 Licença

Este projeto está sob a licença **MIT** — sinta-se à vontade para usar, modificar e compartilhar!

# Guia Completo — Rice Moderno, Transparente & Leve no Bodhi Linux 7.0 (Moksha)

**Conceito:** Minimalismo estilo macOS + Transparências Adaptáveis ao Wallpaper + Produtividade + Estética Anime  
**Hardware de referência:** Intel Core i3 (11ª Gen) + 4 GB de RAM

---

## 1. Instalação dos Pacotes Base

```bash
sudo apt update
sudo apt install bodhi-theme-moksha-arc-dark moksha-module-compton plank papirus-icon-theme kitty imagemagick cava mpv jq fzf curl git make python3-pip -y
```

### Instalação do Fastfetch 
```bash
sudo add-apt-repository ppa:zhangsongcui3371/fastfetch -y
sudo apt update
sudo apt install fastfetch
```

---

## 2. Ativando o Tema e o Compositor (Transparências)
1. **Tema do Moksha:** Vá em **Menu Principal > Configurações > Tema**, selecione **MokshaArcDark** e clique em **Aplicar**.
2. **Módulo Compton (Picom):** Vá em **Menu Principal > Configurações > Módulos**, entre na aba **Aparência**, selecione **Compton** e clique em **Carregar**.
3. **Ícones e GTK:** Em **Menu Principal > Configurações > Painel de Configurações > Aparência > Tema das aplicações**, defina **Arc-Dark** para aplicativos GTK e **Papirus-Dark** para ícones.

---

## 3. Barra Superior Translúcida (Shelf Estilo Vidro Fumê)
1. Clique com o botão direito na barra do Moksha > **Shelf > Configurações** e mude a posição para **Topo (Top)**.
2. Edite a configuração do compositor:
   ```bash
   sudo nano /etc/compton.conf
   ```
3. Adicione a regra abaixo ao final do arquivo (ou dentro de `opacity-rule`):
   ```text
    opacity-rule = [
           "75:window_type = 'dock' && class_g != 'Plank'",
    "85:class_g = 'kitty'",
     "95:class_g = 'Chromium'",
     "95:class_g = 'Brave-browser'",
     "95:class_g = 'firefox'",
     "95:class_g = 'Google-chrome'",
    "95:class_g = 'Vivaldi-stable'",
     "95:class_g = 'Midori'",
     "95:class_g = 'Falkon'" //Deixa os navegadores meio transparentes, tire se não quiser
   ]

   ```
4. Reinicie o compositor:
   ```bash
   killall picom && picom --config /etc/compton.conf -b
   ```
5. Se o anterior não fez nada, use esse:
   ```bash
   compton --config /etc/compton.conf -b
   ```
---

## 4. Dock Estilo macOS (Plank)
1. Inicie o **Plank** (`plank &`), segure **`Ctrl` + clique com o botão direito** nele > **Preferências**:
   * **Tema:** `Transparent`
   * **Comportamento:** Ative **Ocultamento inteligente (Intellihide)**
   * **Zoom de ícones:** `130%`–`140%`
2. Adicione `plank` em **Menu Principal > Configurações > Painel de Configurações > Aplicativos > Aplicativos de Inicialização**.

---

## 5. Terminal Kitty (Paleta Tokyo Night + Transparência)
Crie o arquivo de configuração `mkdir -p ~/.config/kitty`
Copie o arquivo [`kitty/kitty.conf`](./kitty/kitty.conf) deste repositório para `nano ~/.config/kitty/kitty.conf`, defina o Kitty como terminal padrão em **Aplicativos Padrão** e crie o atalho `Ctrl + Alt + T` em **Entrada > Atalhos de Teclado**.

---

## 6. Fastfetch Personalizado com Imagem de Anime
Copie o arquivo [`fastfetch/config.jsonc`](./fastfetch/config.jsonc) deste repositório para `fastfetch --gen-config && nano ~/.config/fastfetch/config.jsonc
` e salve sua imagem em `~/Imagens/anime.png`.

---

## 7. Streaming de Música Transparente (`ytfzf`) + Visualizador (`cava`)

```bash
pip install -U "yt-dlp[default]"
git clone https://github.com/pystardust/ytfzf /tmp/ytfzf && cd /tmp/ytfzf && sudo make install doc
```

Adicione ao final do seu `~/.bashrc`:
```bash
export PATH="HOME/.local/bin:PATH"
fastfetch

export FZF_DEFAULT_OPTS="--color=bg+:-1,fg+:cyan,hl:bright-blue,hl+:cyan,info:blue,prompt:cyan,pointer:cyan,marker:bright-blue"
alias musica="ytfzf -m"
alias soundcloud="ytfzf -c S -m"
```

Digite **`musica`** para buscar e tocar áudio do YouTube no fundo 100% transparente do Kitty, e **`cava`** para o visualizador de áudio.

---

## 8. Papel de Parede & OBS Studio (Intel VAAPI)
1. **Wallpaper:** Vá em **Menu Principal > Configurações > Papel de Parede**, desmarque **"Usar papel de parede do tema"** e selecione qualquer arte em 1080p.
2. **OBS Studio:**
   ```bash
   sudo add-apt-repository ppa:obsproject/obs-studio -y
   sudo apt update && sudo apt install ffmpeg obs-studio -y
   ```
   *(Selecione o codificador **`FFmpeg VAAPI H.264`** em **Configurações > Saída > Modo Avançado** para gravar com aceleração por hardware).*

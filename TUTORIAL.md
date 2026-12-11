Rice Moderno, Transparente & Leve no Bodhi Linux 7.0 (Moksha)

Conceito: Minimalismo estilo macOS + Transparências Adaptáveis ao Wallpaper + Produtividade + Estética Anime
Hardware de referência: Intel Core i3 (11ª Gen) + 4 GB de RAM (consumo médio ~2.4 GB com streaming de música, visualizador de áudio e compositor ativos)

1. Instalação dos Pacotes Base

Instalação do tema escuro moderno do Moksha, compositor para transparências reais, dock leve (Plank), ícones modernos, terminal Kitty e visualizador de áudio Cava:
bash
sudo apt update
sudo apt install bodhi-theme-moksha-arc-dark moksha-module-compton plank papirus-icon-theme kitty imagemagick cava mpv jq fzf curl git make python3-pip -y
Use code with caution.

Instalação do Fastfetch (via repositório oficial no GitHub)

bash
wget -O /tmp/fastfetch.deb https://github.com/fastfetch-cli/fastfetch/releases/latest/download/fastfetch-linux-amd64.deb
sudo apt install /tmp/fastfetch.deb -y
Use code with caution.

2. Ativando o Tema e o Compositor (Transparências)

1. Tema do Moksha: Vá em Menu Principal > Configurações > Tema, selecione MokshaArcDark e clique em Aplicar.
2. Módulo Compton (Picom): Vá em Menu Principal > Configurações > Módulos, entre na aba Aparência, selecione Compton e clique em Carregar.
3. Ícones e GTK: Em Menu Principal > Configurações > Painel de Configurações > Aparência > Tema das aplicações, defina Arc-Dark para aplicativos GTK e Papirus-Dark para ícones.

3. Barra Superior Translúcida (Shelf Estilo Vidro Fumê)

1. Clique com o botão direito na barra do Moksha > Shelf > Configurações.
2. Altere a posição para Topo (Top) e ajuste a altura conforme preferir.
3. Para forçar o efeito vidro fumê (75% de opacidade) na barra sem deixar o Plank transparente demais, edite a configuração do compositor:bash
sudo nano /etc/compton.conf
Use code with caution.
4. Adicione a regra abaixo ao final do arquivo (ou dentro de opacity-rule se já existir):text
opacity-rule = [
  "75:window_type = 'dock' && class_g != 'Plank'"
];
Use code with caution.
5. Reinicie o compositor para aplicar na hora:bash
killall picom && picom --config /etc/compton.conf -b
Use code with caution.

4. Dock Estilo macOS (Plank)

1. Inicie o Plank pelo menu ou terminal (plank &).
2. Segure Ctrl + clique com o botão direito na dock e abra as Preferências:
	• Tema: Transparent
	• Comportamento: Ative Ocultamento inteligente (Intellihide) para liberar tela em aplicativos maximizados ou jogos.
	• Zoom de ícones: Ative e ajuste para 130%–140%.
3. Inicialização automática: Adicione o plank em Menu Principal > Configurações > Painel de Configurações > Aplicativos > Aplicativos de Inicialização.
4. (Dica) Para abrir uma segunda janela de um app já aberto pelo Plank, clique com o botão do meio do mouse sobre o ícone ou use Botão Direito > Nova Janela.

5. Terminal Kitty (Paleta Tokyo Night + Transparência)

1. Crie e edite o arquivo de configuração:bash
mkdir -p ~/.config/kitty && nano ~/.config/kitty/kitty.conf
Use code with caution.
2. Cole a configuração abaixo:text
# --- Transparência e Visual ---
background_opacity 0.80
window_padding_width 12
hide_window_decorations no
confirm_os_window_close 0

# --- Fonte e Cursor ---
font_size 11.0
cursor_shape beam
cursor_blink_interval 0.5

# --- Paleta de Cores (Tokyo Night / Cyberpunk) ---
foreground #c0caf5
background #1a1b26
selection_foreground #1a1b26
selection_background #7aa2f7

color0 #15161e
color8 #414868
color1 #f7768e
color9 #f7768e
color2 #9ece6a
color10 #9ece6a
color3 #e0af68
color11 #e0af68
color4 #7aa2f7
color12 #7aa2f7
color5 #bb9af7
color13 #bb9af7
color6 #7dcfff
color14 #7dcfff
color7 #a9b1d6
color15 #c0caf5
Use code with caution.
3. Defina o Kitty como terminal padrão em Menu Principal > Configurações > Painel de Configurações > Aplicativos > Aplicativos Padrão e configure o atalho global Ctrl + Alt + T em Entrada > Atalhos de Teclado apontando para o comando kitty.

6. Fastfetch Personalizado com Imagem de Anime e Cores Ciano

1. Salve uma imagem quadrada ou vertical em ~/Imagens/anime.png.
2. Crie o arquivo ~/.config/fastfetch/config.jsonc:bash
mkdir -p ~/.config/fastfetch
cat << 'EOF' > ~/.config/fastfetch/config.jsonc
{
  "$schema": "https://github.com/fastfetch-cli/fastfetch/raw/dev/doc/json_schema.json",
  "logo": {
    "type": "kitty-direct",
    "source": "~/Imagens/anime.png",
    "width": 28,
    "height": 14,
    "padding": {
      "right": 2
    }
  },
  "display": {
    "color": {
      "keys": "cyan",
      "title": "light_cyan"
    }
  },
  "modules": [
    "title",
    "separator",
    "os",
    "host",
    "kernel",
    "uptime",
    "packages",
    "shell",
    "display",
    "de",
    "wm",
    "theme",
    "icons",
    "terminal",
    "cpu",
    "gpu",
    "memory",
    "swap",
    "disk",
    "localip",
    "battery",
    "break",
    "colors"
  ]
}
EOF
Use code with caution.

7. Streaming de Música Transparente (ytfzf) + Visualizador (cava)

Para ouvir músicas direto do YouTube ou SoundCloud sem fundo sólido (herdando 100% da transparência do Kitty) e acompanhar o ritmo com o cava:
1. Instale o yt-dlp atualizado e o ytfzf:bash
pip install -U yt-dlp
git clone https://github.com/pystardust/ytfzf /tmp/ytfzf && cd /tmp/ytfzf && sudo make install doc
Use code with caution.
2. Configure o PATH, o Fastfetch automático e os atalhos transparentes no ~/.bashrc:bash
cat << 'EOF' >> ~/.bashrc

export PATH="$HOME/.local/bin:$PATH"
fastfetch

# Atalhos transparentes para músicas online (YouTube/SoundCloud)
export FZF_DEFAULT_OPTS="--color=bg+:-1,fg+:cyan,hl:bright-blue,hl+:cyan,info:blue,prompt:cyan,pointer:cyan,marker:bright-blue"
alias musica="ytfzf -m"
alias soundcloud="ytfzf -c S -m"
EOF
source ~/.bashrc
Use code with caution.
3. Como usar:
	• Digite musica para buscar e tocar áudio do YouTube (ou soundcloud para SoundCloud).
	• Rode cava em uma janela ao lado (ou divida o Kitty com Ctrl + Shift + Enter) para exibir as barras de áudio reagindo à música em tempo real.

8. Papel de Parede Adaptável & OBS Studio

1. Wallpaper: Vá em Menu Principal > Configurações > Papel de Parede, desmarque "Usar papel de parede do tema" e selecione qualquer arte em 1080p (como todo o sistema é translúcido, trocar apenas o wallpaper muda completamente a paleta visual do desktop).
2. OBS Studio (Nativo via PPA + Aceleração Intel VAAPI):bash
sudo add-apt-repository ppa:obsproject/obs-studio -y
sudo apt update && sudo apt install ffmpeg obs-studio -y
Use code with caution.
(Em Configurações > Saída > Modo Avançado, selecione o codificador FFmpeg VAAPI H.264 para gravar sem sobrecarregar o processador ou os 4 GB de RAM).
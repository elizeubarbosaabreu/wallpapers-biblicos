# Wallpapers Bíblicos

100 versículos em 10 tamanhos de tela, em formato SVG.

## Estrutura

```
wallpapers-biblicos/
├── 1920x1080/     (monitor Full HD)
├── 2560x1440/     (monitor QHD)
├── 3840x2160/     (monitor 4K)
├── 1366x768/      (notebook comum)
├── 1440x900/      (macBook 14")
├── 1680x1050/     (monitor WSXGA+)
├── 1080x1920/     (celular retrato)
├── 750x1334/      (iPhone 6/7/8)
├── 1125x2436/     (iPhone X/11/12)
└── 1080x2340/     (Android Full HD+)
```

Cada arquivo segue o padrão: `NÚMERO-VERSÍCULO.svg`

## Como usar

### Linux

Usando `rsvg-console` (librsvg) para converter PNG:

```bash
sudo apt install librsvg2-bin   # Debian/Ubuntu
sudo dnf install librsvg2       # Fedora
```

```bash
rsvg-convert -w 1920 -h 1080 1920x1080/001-joão-3_16.svg > wallpaper.png
```

Para definir como papel de parede (GNOME):

```bash
gsettings set org.gnome.desktop.background picture-uri "file://$PWD/1920x1080/001-joão-3_16.svg"
```

No KDE Plasma:

```bash
plasma-apply-wallpaperimage "$PWD/1920x1080/001-joão-3_16.svg"
```

### macOS

Usando `qlmanage` para converter PNG:

```bash
qlmanage -t -s 1920 -o . 1920x1080/001-joão-3_16.svg
```

Ou com Inkscape:

```bash
brew install inkscape
inkscape 1920x1080/001-joão-3_16.svg -w 1920 -h 1080 --export-type=png
```

Para definir como papel de parede:

1. Abra a imagem no Preview
2. `Editar > Selecionar Tudo` (Cmd+A), `Editar > Copiar` (Cmd+C)
3. Abra `Fotos` e cole em um álbum
4. Vá em `Preferências do Sistema > Papel de Parede` e selecione a foto

Ou converta para PNG e use:

```bash
open -a Preview 1920x1080/001-joão-3_16.svg
# Preview > Arquivo > Exportar > PNG
```

### Android

1. Transfira o SVG desejado para o celular (Google Drive, USB, WhatsApp)
2. Instale um app que suporte SVG, como **Wallpaper Galaxy** ou **SVG to PNG**
3. Converta para PNG dentro do app e defina como papel de parede

Ou pelo computador, converta para PNG e envie:

```bash
rsvg-convert 1080x2340/001-joão-3_16.svg > wallpaper.png
adb push wallpaper.png /sdcard/
```

Depois no celular: `Galeria > wallpaper.png > Definir como papel de parede`.

### Conversão geral para PNG

Para converter todos os SVGs de uma resolução para PNG:

```bash
mkdir -p png/1920x1080
for f in 1920x1080/*.svg; do
  out="png/1920x1080/$(basename "$f" .svg).png"
  rsvg-convert "$f" -o "$out"
done
```

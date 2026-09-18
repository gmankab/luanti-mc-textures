### install minecraft textures

```bash
export minetest=$HOME/.var/app/org.luanti.luanti/.minetest
export textures_dir=$minetest/textures/source_mc_to_clonia
mkdir -p $textures_dir
curl -L https://github.com/gmankab/luanti-textures/releases/latest/download/minecraft-vanilla.7z -o /tmp/minecraft-vanilla.7z
7z x /tmp/minecraft-vanilla.7z -o$textures_dir
```

### install minecraft font

```bash
export minetest=$HOME/.var/app/org.luanti.luanti/.minetest
export fonts_dir=$minetest/fonts
mkdir -p $fonts_dir
curl -L https://github.com/IdreesInc/Monocraft/releases/latest/download/Monocraft-ttf.zip -o /tmp/Monocraft-ttf.zip
7z x /tmp/Monocraft-ttf.zip -o$fonts_dir
```

### create minetest.conf

```bash
export minetest=$HOME/.var/app/org.luanti.luanti/.minetest
export fonts_dir=$minetest/fonts/Monocraft-ttf
echo "
texture_path = $minetest/textures/source_mc_to_clonia/
font_path = $fonts_dir/Monocraft.ttf
font_path_bold = $fonts_dir/weights/Monocraft-Bold.ttf
font_path_italic = $fonts_dir/weights/Monocraft-Italic.ttf
font_path_bold_italic = $fonts_dir/weights/Monocraft-Bold-Italic.ttf
mono_font_path = $fonts_dir/Monocraft.ttf
mono_font_path_bold = $fonts_dir/weights/Monocraft-Bold.ttf
mono_font_path_italic = $fonts_dir/weights/Monocraft-Italic.ttf
mono_font_path_bold_italic = $fonts_dir/weights/Monocraft-Bold-Italic.ttf
" | tee -a $minetest/minetest.conf
```

# Bully: Scholarship Edition para Android (recompilação estática)

Port do **Bully: Scholarship Edition** de PC (versão 1.200) para Android ARM64. O jogo não é emulado: o código x86 do
`Bully.exe` foi traduzido para C++ e compilado para ARM64. As partes do Windows que ele usa (Direct3D 9, XACT3,
DirectInput/XInput, arquivos, threads e registro) foram reescritas sobre **Vulkan** (ou OpenGL ES 3.2), FAudio e SDL2.

> **O jogo não vem junto.** Você precisa da sua própria cópia original do Bully: Scholarship Edition de PC
> (`Bully.exe` 1.200) e copia os arquivos dela para o celular.

**[English below](#english)**

## O que tem

- **Vulkan e OpenGL ES**, resolução interna, escala da cena, filtros de ampliação, FXAA e filtro anisotrópico
- **Imagem a 60:** o jogo roda a 30 por trás e a tela mostra 60, mais leve para celular fraco
- **Limite de FPS de 25 a 90**, com a física corrigida acima de 30
- **Sombras em vários níveis**, de "Só o Jimmy" até "Tudo", com qualidade Baixa, Média e Alta
- **Modos prontos:** Celular fraco e Frio (menos calor)
- **Controles na tela** que você move, muda o tamanho e a transparência; controle físico; teclado e mouse
- **Conquistas** do Xbox 360, **salvar sozinho** ao terminar missão e importação de save
- **Trainer** no jogo, com itens, personagens, modo foto e atalhos
- **Mods em Lua**, neblina do Wii, cores do Xbox 360 e outros ajustes visuais
- Launcher em português, inglês e indonésio

## Requisitos

- **Android 10 ou mais novo**, celular de 64 bits (ARM64)
- GPU com Vulkan ou OpenGL ES 3.2
- 4 GB de RAM recomendados
- Bully: Scholarship Edition de PC, **`Bully.exe` versão 1.200** original, com todos os arquivos do jogo

## Como instalar

1. Baixe o APK mais recente em
   **[Releases](https://github.com/KMODs-dev/Bully-Scolarship-Edition-Recompiled-ARM64/releases)** e instale.
2. Copie a pasta do Bully já instalado no PC para o celular, por exemplo `Download/Bully`.
3. Abra o app, toque em **Permitir acesso aos arquivos** e depois em **Escolher pasta**.
4. Escolha as opções e toque em **Jogar**.

**A primeira abertura demora alguns minutos**, porque o app prepara os shaders para a GPU do seu celular. As próximas são
bem mais rápidas.

**Atualizando de uma versão antiga?** Instale por cima, **sem desinstalar**. Faça antes uma cópia dos saves, que ficam em
`userdata/Bully Scholarship Edition`, dentro da pasta do jogo.

## Dicas para celular fraco

1. Comece em **Modos prontos > Celular fraco**.
2. Ligue **Imagem a 60** e, com pouca RAM, **Economizar memória**.
3. Em **Sombras**, use "Só o Jimmy". "Jimmy e cenário" pesa mais, e "Tudo" é a mais pesada.
4. Se o celular esquentar, use o modo **Frio**.

As opções da aba **Experimental** ainda estão em teste e quase todas vêm desligadas.

## Desempenho medido

Moto G24 (Helio G85, Mali-G52 MC2, 4 GB, Android 14), Vulkan, com "Imagem a 60" e sombras em "Jimmy e cenário":

| Lugar | Imagens por segundo |
|---|---|
| Escola | 45 a 58 |
| Bairro rico, trechos comuns | 50 a 59 |
| Bairro rico, trechos pesados | 36 a 48 |

O número muda com o calor do aparelho e com as opções. Este é um celular de entrada; os mais fortes devem ir melhor.

## Deu problema?

1. Ligue **Diagnóstico** no launcher e repita o que causou o problema.
2. Pegue os arquivos da pasta `Documents/BullyPC`: `log.txt`, `log_anterior.txt` e `saidas.txt`.
3. Abra uma [issue](https://github.com/KMODs-dev/Bully-Scolarship-Edition-Recompiled-ARM64/issues) com esses arquivos, o
   modelo do celular e o que você estava fazendo.

Se o jogo fecha ou fica estranho, tente **Modo compatível** ou troque o **Renderizador**.

## Como funciona

| Parte | Onde | O que faz |
|---|---|---|
| Recompilador | `tools/x86rc.py` | Lê o `Bully.exe` e gera uma função C++ para cada função do jogo |
| Runtime Win32 | `rt/rt_win32.cpp`, `rt/rt_core.cpp`, `rt/rt_thread.cpp` | Arquivos, threads, eventos, memória e registro |
| Direct3D 9 | `rt/d3d9.cpp`, `rt/d3dx9_effect.cpp`, `rt/sm_translate.cpp` | Direct3D 9, efeitos D3DX e tradução dos shaders |
| Vídeo | `rt/gfx_vk.cpp`, `rt/gfx_gl.cpp`, `rt/gfx_mt.cpp` | Vulkan e OpenGL ES, com o render em thread própria |
| Partes nativas | `rt/render_nativo.cpp`, `rt/objeto_nativo.cpp`, `rt/anim_nativa.cpp` | Trechos pesados do jogo reescritos em C++ |
| Sombras | `rt/wii_sombras.cpp`, `rt/sombra_guardada.cpp` | Níveis de sombra e mapas reaproveitados |
| Áudio | `rt/xact3.cpp`, `faudio/` | XACT3 sobre FACT/FAudio |
| Vídeos `.wmv` | `ffwmv/` | Leitor mínimo do FFmpeg |
| App | `app/src/main/java/com/kmods/bullypc/` | Launcher e tela do jogo |

Os caminhos `rt/`, `faudio/` e `ffwmv/` ficam em `app/src/main/cpp/`.

## Para desenvolvedores

- O código traduzido do jogo (`app/src/main/cpp/gen/`) **não vai no repositório**, porque sai do `Bully.exe`.
- `tools/x86rc.py` gera a base a partir do seu exe. O `gen/` usado nos APKs ainda tem ajustes manuais: funções trocadas por
  versões nativas ganham o final `_x86`. Por isso, só rodar o recompilador **não** reproduz o APK publicado.
- O SDL2 (2.32.x) é apontado por `bully.sdl2` no `gradle.properties`. O Vulkan precisa do shaderc em
  `app/src/main/cpp/3rdparty/shaderc`.
- Compila no Android Studio ou, no próprio celular, no
  [AndroidIDE](https://github.com/AndroidIDEOfficial/AndroidIDE), com NDK e CMake.

## Créditos

- **@Lawliet7**: port, recompilação e ajustes
- **@morcegow**: testes e muitos dos bugs encontrados
- **Claude**: assistente de IA que ajudou no código

Projetos de outros autores que ajudaram este port: **JB** (correções do jogo, física a 60 FPS e sombras do Wii),
**SilentPatchBully** (CookiePLMonster), **FAudio/FACT**, **SDL2**, **FFmpeg** (LGPL 2.1), **Dear ImGui**, **shaderc/glslang**,
**libadrenotools**, **HWCPipe** (ARM), **Android Frame Pacing** (Google), **SGSR** (Qualcomm), **FSR** (AMD), **etcpak**, **LZ4**, **xxHash** e **Lua 5.0**. Cada um
mantém a própria licença.

**Bully: Scholarship Edition** © Rockstar Games / Take-Two. Projeto de fãs, sem ligação com a Rockstar Games.

---

## English

Android ARM64 port of **Bully: Scholarship Edition** (PC, version 1.200) by static recompilation. It is not emulation: the
x86 code was translated to C++ and compiled for ARM64, with Vulkan or OpenGL ES rendering.

> **The game is not included.** You need your own original PC copy (`Bully.exe` 1.200).

**Requirements:** Android 10 or newer, 64-bit phone, Vulkan or OpenGL ES 3.2, 4 GB of RAM recommended.

**Install**

1. Get the latest APK from
   **[Releases](https://github.com/KMODs-dev/Bully-Scolarship-Edition-Recompiled-ARM64/releases)**.
2. Copy your installed PC game folder to the phone, for example `Download/Bully`.
3. Open the app, allow file access and choose that folder.
4. Pick your options and press **Play**. The first launch takes a few minutes while shaders are prepared.

**Updating:** install over the old version, do not uninstall. Back up `userdata/Bully Scholarship Edition` first.

**Weak phone?** Use **Ready-made modes > Weak phone**, keep shadows on Jimmy only and turn on **60 FPS picture**.

**Problems?** Turn on **Diagnostics**, repeat the problem, and open an issue with `log.txt`, `log_anterior.txt` and
`saidas.txt` from `Documents/BullyPC`, plus your phone model.

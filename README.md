# 💣 Bomberman 3D

Projeto final da disciplina de **Computação Gráfica** (Prof. Laurindo Neto), desenvolvido em **C++** com **OpenGL/GLUT** na IDE **Falcon**.

Uma releitura do clássico *Bomberman* em um ambiente totalmente **3D**: o jogador controla um personagem que precisa posicionar bombas para destruir caixotes (liberando power-ups) e eliminar os oponentes (bots), enquanto acumula pontos em um sistema de score.

## 👥 Integrantes

- Bernardo de Carvalho Cavalcante
- Francisco Rafael Meneses Gonçalves ([@rafaell-mns](https://github.com/rafaell-mns))

## 🎮 Funcionalidades

- **Cenário 3D** construído em uma matriz de mapa com muros, muros musgosos e caixotes destrutíveis
- **Sistema de bombas**: posicionamento, animação de pulsação, explosão e destruição de caixotes em área
- **3 bots inimigos** com movimentação própria, que causam dano ao encostar no jogador e podem ser eliminados por explosões
- **Power-ups**: aumento da quantidade máxima de bombas e de velocidade de movimento
- **Sistema de vidas** e **sistema de pontuação** (destruir caixote, matar bot e perder vida alteram o score)
- **4 ângulos de câmera** alternáveis durante o jogo
- **Telas de vitória e derrota**
- **Trilha sonora dinâmica**, com várias músicas alternáveis em tempo real (músicas não são da nossa autoria)
- Efeitos sonoros de passos, bomba e dano

## 🕹️ Controles

| Comando | Ação |
|---|---|
| `W A S D` | Mover o personagem |
| `Barra de espaço` | Posicionar uma bomba |
| `1` `2` `3` `4` | Alternar câmera |
| `M` | Trocar/desativar a música |
| `R` | Reiniciar o jogo |

### Pontuação

| Ação | Pontos |
|---|---|
| Destruir caixote | +10 |
| Matar bot | +30 |
| Perder vida | -20 |

## 🛠️ Tecnologias

- **C++**
- **OpenGL** (fixed pipeline) + **GLUT**
- **stb_image** para carregamento de texturas
- **Windows Multimedia (`mmsystem.h` / `mciSendString`)** para reprodução de áudio
- IDE **Falcon**

## 📁 Estrutura do projeto

```
Bomberman-3D/
├── audios/              # Trilhas sonoras e efeitos sonoros (.wav)
├── imagens/              # Texturas do jogo (grama, pedra, caixa, ícones de HUD, power-ups...)
├── main.cpp              # Loop principal, lógica de jogo, colisões, HUD, bots e câmeras
├── cenario.h / cenario.cpp   # Funções de desenho e textura do cenário (piso, cubos, iluminação)
├── glut_text.h            # Utilitário para desenho de texto na tela via GLUT
├── stb_image.h            # Biblioteca externa para carregamento de imagens
├── Bomberman.fpj           # Projeto da IDE Falcon
└── README.md
```

> **Nota:** as pastas `audios/` e `imagens/` contêm os assets originais (músicas, efeitos sonoros e texturas) usados pelo jogo e precisam estar presentes no diretório de execução para que o jogo carregue corretamente.

## ▶️ Como executar

1. Clone este repositório.
2. Abra o projeto (`Bomberman.fpj`) na IDE **Falcon**.
3. Garanta que as pastas `audios/` e `imagens/` estejam no mesmo diretório do executável.
4. Compile e execute `main.cpp`.
5. Siga as instruções exibidas no terminal para jogar.


# Noble Config (PT-BR)

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![ROS 2](https://img.shields.io/badge/ROS_2-Jazzy-22314C?style=for-the-badge&logo=ros&logoColor=white)
![Gazebo](https://img.shields.io/badge/Gazebo-Harmonic-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)

Dashboard em Pygame que aplica configurações de desempenho da simulação **diretamente nos arquivos-fonte do robô ROS 2** — URDF, launchs e params do Nav2 — com backup automático e restauração em um clique. E ainda gerencia os processos de toda a stack de simulação.

> Feito para a **NARA**, a primeira cadeira de rodas autônoma desenvolvida no Brasil ([GIPAR/IFBA](https://github.com/GIPAR)). Extraído de [GIPAR/noblenara](https://github.com/GIPAR/noblenara).

## O que ele faz

Quando você clica em um card, o dashboard **edita os arquivos reais do pacote** no seu computador (não é cópia virtual):

| Arquivo editado | O que muda |
|---|---|
| `urdf/narawheelchair.gazebo` | LIDAR (samples, taxa, alcance) · resolução da ZED 2i · taxa da câmera do usuário · nível de qualidade dos sensores (remove sensores no LEVE) · taxas dos plugins DiffDrive / JointState (10/20/30 Hz) |
| `launch/worldmuseum.launch.py` + `worldmuseum_finder.launch.py` | mundo padrão (`museum_light` / `museum_default` / `museum_finder`) |
| `config/nav2_params.yaml` | partículas do AMCL · `batch_size` do MPPI |

### Modelo de segurança

- Antes da primeira edição, salva os originais em `.backup_configurador/`
- Toda alteração parte **do backup original** — idempotente, nunca acumula edição sobre edição
- O botão **RESTAURAR PADRÃO** devolve os arquivos originais em um clique

### Gerenciador de processos

- Sobe/derruba só o mundo do Gazebo (botão `SIM`)
- Spawna **múltiplas cadeiras** — cada uma com seu codinome, prefixo de tópicos (`/noblenara/<prefixo>/...`), offset de spawn, mapa e flags de SLAM/Nav2
- Sobe/derruba Nav2 e RViz por robô; lista e valida mapas; limpa logs na saída

> **Requer `colcon build --symlink-install`** — com symlink, o arquivo que o dashboard edita é o arquivo que o simulador carrega, e a alteração vale na hora, sem rebuild.

## Instalação

Ubuntu 24.04 + ROS 2 Jazzy + Gazebo Harmonic, Python 3, pygame e psutil:

```bash
sudo apt install ros-jazzy-desktop python3-pygame python3-psutil
# ou: pip install pygame psutil
```

## Executar

```bash
python3 noble_config.py
# ou pelo pacote smartwheelchair:
ros2 launch smartwheelchair noble_config.launch.py
```

## Licença

[GPL-3.0](LICENSE) — a mesma do projeto de origem, GIPAR/noblenara.

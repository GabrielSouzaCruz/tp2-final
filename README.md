# TP2 — Replay de futebol com OpenCV e Ultralytics YOLO

Computação Gráfica — IFSULDEMINAS Campus Machado — Prof. Renan
Grupo: Gabriel Cruz, Alisson Henrique e Yasmin Dias

## Como executar
1. Abrir `tp2_replay_futebol.ipynb` no VS Code (extensões Python + Jupyter), com o kernel de um ambiente virtual (`python -m venv .venv`). Roda na CPU.
2. Executar as células em ordem. A etapa 1 instala as dependências e a etapa 4 baixa os vídeos.
3. Os resultados ficam em `resultados/` (replays MP4, figuras, `resultados.csv`, tabela de profundidade).

Instalação local: `pip install -U ultralytics gdown "lap>=0.5.12"` (com Python gerenciado pelo uv: `uv pip install ...`) (Python 3.13.14).

## Versões
| Pacote | Versão |
|---|---|
| ultralytics | 8.4.224 |
| torch | 2.15.0+cpu |
| opencv-python | 5.1.0 |

## Modelos (pesos)
| Tarefa | Peso |
|---|---|
| Detecção/rastreamento de jogadores | `yolo26n.pt` (classes [0]) |
| Detecção da bola | `yolo26n.pt` (classe 32) |
| Pose | `yolo26n-pose.pt` |
| Segmentação | `yolo26n-seg.pt` |
| Profundidade | `yolo26n-depth.pt` |

## Rastreador
`bytetrack.yaml` (modo `track`, `persist=True`), configuração copiada em `resultados/bytetrack.yaml`:
```
tracker_type: bytetrack
track_high_thresh: 0.25
track_low_thresh: 0.1
new_track_thresh: 0.25
track_buffer: 30
match_thresh: 0.8
fuse_score: true
```

## Trechos
| Trecho | Vídeo | Quadros |
|---|---|---|
| ajuste | 0bfacc_0.mp4 | 0–100 |
| avaliacao | 0bfacc_0.mp4 | 375–455 |

## Parâmetros congelados (definidos no trecho de ajuste)
```
IMGSZ_JOGADORES = 960
CONF_JOGADORES = 0.25
IMGSZ_BOLA = 1280
CONF_BOLA = 0.1
MAX_SALTO_BOLA = 120
MAX_LACUNA_INTERP = 8
LIMIAR_POSSE = 0.45
MIN_QUADROS_POSSE = 2
TOLERANCIA_POSSE = 3
MIN_DESLOC_PASSE = 60
VEL_MIN_VOO = 3
ANG_DESVIO_MAX = 35
JANELA_EXTRAP = 12
K_EXTRAP = 4
RAIO_CONTATO = 0.35
MARGEM_SEG = 1.0
JANELA_POSE = 10
OFFSET_MOMENTOS = 5
CONF_KPT = 0.5
MASCARA_NO_REPLAY = False
MASCARA_QUADROS_REPLAY = 12
```

## Entregáveis
- `resultados/avaliacao/replay_avaliacao.mp4` — replay anotado
- `resultados/avaliacao/profundidade_*` e `tabela_profundidade.csv` — três mapas de profundidade + tabela
- `resultados/resultados.csv` — clipe, id_passador, id_recebedor, quadro_saida, quadro_recepcao, duracao_segundos, resultado

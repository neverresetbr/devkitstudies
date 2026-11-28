# devkitstudies

Estudo do **ICONIC**: um port de PC experimental, feito a partir do VIctory-NVIDIA (o tradutor que roda no Windows
um jogo de Xbox Series a partir do dump do próprio usuário). Este repositório guarda **só o estudo**: o que foi
testado, o que foi medido, o que deu certo e o que não deu.

Não tem aqui:
- arquivos, código ou imagens do jogo;
- material da documentação do console (só descrições em palavras próprias do que foi testado no PC);
- binários.

## Onde está
| Defeito | Situação | Detalhe |
|---|---|---|
| Areia / chão preto de perto | **aberto** | pista forte: o pedido de páginas da textura virtual do terreno não volta para o jogo |
| Texturas piscando (mundo e personagem) | **aberto** | duas causas candidatas: máscara de pontilhado ignorada, e placa sem espaço para texturas |
| Veículos e árvores verdes | **aberto** | provável: placa sem espaço para texturas (tapa-buraco no lugar da textura) |
| Tela cinza com pipelines prontos de computação | **resolvido** (mudança desligada) | ver o estudo |

## Medida de base (mesmo save, mesmo lugar, ~9 min)
Series X 1440p, DLSS Performance, geração de quadros 2x, sem limite de fps, tela cheia. Ryzen 7 9800X3D, RTX 5070 12 GB, 32 GB.

| Medida | Valor |
|---|---|
| Quadros desenhados por segundo (mediana) | 20,0 |
| p10 / p90 | 14,6 / 26,8 |
| Memória comprometida (máx.) | 87 % |
| Memória da placa (máx.) | 10,1 GB |

Estudo completo, partida por partida: [estudo/2026-11-28-iconic.md](estudo/2026-11-28-iconic.md).

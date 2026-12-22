# CarPlatooning

Protótipo do trabalho de conclusão de curso (Projeto Final de Curso 1, graduação) sobre comboios de veículos terrestres (*platooning*) em rodovias, construído sobre o simulador [CARLA](https://carla.org/).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/convoy-dark.svg">
  <img src="docs/images/convoy-light.svg" width="560" alt="Três trajetórias paralelas de veículos ao longo do tempo">
</picture>

O desenho ilustra a ideia do comboio, em que cada veículo repete o movimento do anterior. O protótipo ainda não faz esse controle.

**Status:** projeto acadêmico, mantido como arquivo. É um protótipo inicial: `client.py`, `route.py` e `server.py` estão vazios.

## Conteúdo

- `convoy/convoy.py` — conecta ao servidor CARLA em `localhost:2000`, cria um veículo em piloto automático com câmera de profundidade e até dois veículos NPC em piloto automático, espera alguns segundos e remove todos os atores.
- `convoy/autopilot.py` — controle automático de um veículo com HUD em Pygame, baseado no exemplo de controle automático do PythonAPI do CARLA (agentes `Behavior`, `Roaming` ou `Basic`).
- `convoy/client.py`, `convoy/route.py`, `convoy/server.py` — arquivos vazios, reservados para etapas futuras (cliente, rota e servidor).

## Como executar

Requer um servidor CARLA em execução e o PythonAPI do CARLA na mesma versão:

1. Inicie o simulador CARLA (por padrão ele escuta na porta 2000).
2. Instale as dependências: `pip install pygame numpy`.
3. Torne o módulo `carla` e o pacote `agents` (de `PythonAPI/carla/` da distribuição do CARLA) importáveis — os scripts procuram o `.egg` em `../carla/dist/` e o pacote em `../carla/`, ou use o `PYTHONPATH`.
4. A partir de `convoy/`:

```bash
python convoy.py
python autopilot.py --host 127.0.0.1 --port 2000 --agent Behavior --behavior normal
```

Outras opções de `autopilot.py`: `--res 1280x720`, `--filter vehicle.*`, `--loop`, `--seed`, `--gamma`, `-v`.

## Licença

O repositório não declara licença. Partes de `autopilot.py` derivam de exemplos do CARLA, distribuídos sob licença MIT pelo projeto CARLA.

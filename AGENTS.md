# Repository Guidelines

## Project Structure & Module Organization
- `inference.py` and `unified_sampler.py` provide a lightweight inference path for released models.
- `diffusers_patch/` contains patched model components used by the inference script.
- `src/` is the main training codebase:
  - `src/configs/` holds YAML configs for OpenUni, QwenImage, and SD3.5 tasks.
  - `src/data/`, `src/networks/`, `src/methodes/`, `src/steerers/`, `src/services/` contain datasets, model code, algorithms, training flows, and utilities.
  - `src/scripts/` contains training and sampling shell scripts.
- `tutorials/mnist/` hosts the MNIST tutorial implementation.
- `assets/` stores documentation images.

## Build, Test, and Development Commands
- Install the required diffusers version:
  - `pip install git+https://github.com/huggingface/diffusers`
- Run inference demo (from repo root):
  - `python inference.py`
- Train or sample using scripts (run from `src/`):
  - `cd src && scripts/openuni/train_ddp.sh configs/openuni_task/openuni_full.yaml`
  - `cd src && scripts/openuni/sample_demo.sh configs/openuni_task/openuni_full.yaml`
  - `cd src && scripts/qwenimage/train_fsdp.sh configs/qwenimage_task/qwenimage_full.yaml`
- MNIST tutorial:
  - `cd tutorials/mnist && python main.py --using_twinflow --save_dir ./outputs/twinflow`

## Coding Style & Naming Conventions
- Python code uses 4-space indentation, `snake_case` for functions/variables, and `PascalCase` for classes.
- Keep new algorithms under `src/methodes/` (note the spelling) and new networks under `src/networks/`.
- YAML configs live in `src/configs/` and should reference local model paths or env vars.
- No formatter/linter is configured; keep imports grouped and avoid unused dependencies.

## Testing Guidelines
- There is no dedicated automated test suite in this repo.
- Validate changes by running a relevant script (e.g., `inference.py` or a `src/scripts/*` training/sampling command).
- If you add tests, place them under a `tests/` directory and use `test_*.py` naming.

## Commit & Pull Request Guidelines
- Commit messages in history are short and imperative (e.g., `Update README.md`, `update qwen modeling`). Follow that style.
- PRs should include: a concise summary, affected configs or scripts, and any required model paths/env vars.
- If outputs change, attach before/after sample images and note seeds, steps, and hardware.

## Configuration & Artifacts
- Do not commit large checkpoints or datasets. Keep them external and referenced via config paths or environment variables.
- See `src/README.md` for task-specific prerequisites (e.g., OpenUni component paths).

## Agent-Specific Instructions
- Keep edits minimal and targeted; avoid running long training jobs unless explicitly requested.
- If a command is expensive, propose a smaller validation first.

# siemens-battery-allocation

[![ci](https://github.com/sreecharan-desu/siemens-battery-allocation/actions/workflows/ci.yml/badge.svg)](https://github.com/sreecharan-desu/siemens-battery-allocation/actions/workflows/ci.yml)

Classifies light-EV battery packs (safe / degraded / unsafe), scores each 0–100 for suitability, and assigns packs to vehicle requests under safety and priority constraints. I built this for the Siemens Energy / IMechE India 2026 challenge.

From `battery-allocation run --sample --skip-viz` on the official dataset (200 packs, 50 requests) — [raw output](benchmarks/results-2026-10-19/pipeline-run.txt):

| metric | proposed (priority + suitability) | baseline (highest SoC first) |
|---|---|---|
| vehicles served | 36 / 50 | 36 / 50 |
| high/critical-priority served | 73.1% | 69.2% |
| unsafe packs allocated | 0 | 0 |
| avg state of health of allocated packs | 90.4% | 80.5% |
| avg suitability score | 84.5 | 76.8 |

Live docs: https://siemens-battery-allocation.vercel.app/docs · Method: [docs/METHOD.md](docs/METHOD.md)

## Run locally

```bash
python scripts/install.py
.venv/bin/battery-allocation run --sample
.venv/bin/battery-allocation serve   # API on :8000
```

Docker: `docker build -t battery-allocation . && docker run -p 8000:8000 battery-allocation`

## Stack

Python 3.11+ · FastAPI · Typer · pandas · pytest · Docker

## Tests

```bash
pytest --cov=battery_allocation
```

CI also runs Ruff, mypy --strict, and a pipeline smoke test on 3.11 and 3.12. Local load numbers: [benchmarks/README.md](benchmarks/README.md).

## License

MIT — see [LICENSE](LICENSE).

Built by [SreeCharan Desu](https://www.sreecharandesu.in) · [more projects](https://www.sreecharandesu.in/work)

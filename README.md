# Prometheus Quant Engine v2.0: Interactive Python & Colab Examples

[![API Status](https://img.shields.io/badge/API-Online-success?style=for-the-badge&color=059669)](https://prometheusquantengine.com/status)
[![Documentation](https://img.shields.io/badge/Docs-Read-blue?style=for-the-badge)](https://prometheusquantengine.com/web-docs)
[![PyPI SDK](https://img.shields.io/badge/PyPI-prometheus--qengine-cyan?style=for-the-badge)](https://pypi.org/project/prometheus-qengine/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**Prometheus Quant Engine** is a bare-metal **C++20 / AVX2 / OpenMP** cloud compute API for stochastic derivatives pricing across GBM, Heston QE-M / Bates jump-diffusion, and up to 20-asset Cholesky Multi-Asset & Phoenix Autocallable contracts.

This repository provides zero-setup **Google Colab** notebooks powered by the official `prometheus-qengine` v2.0 SDK.

## Interactive Notebooks (Zero Setup)

Start immediately with our **Public Demo Key** (`pmt_live_public_colab_demo`, up to `1,000,000 OPS_eff`) in Notebooks 01 & 05, or register at [prometheusquantengine.com](https://prometheusquantengine.com) to claim **5.00 Free Compute Credits (`500,000,000 OPS_eff`)** — Pay-As-You-Go, never expires.

| Module | Description | Google Colab |
| :--- | :--- | :--- |
| **01. Quickstart & Convergence** | Zero-setup continuous-yield European Call (`< 5e-7` vs. exact BSM), Continuous Brownian-Bridge Barrier, deterministic `seed`, and atomic Redis idempotency. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/01_Prometheus_Quickstart_and_Idempotency.ipynb) |
| **02. Asian Volatility Surface (`/batch`)** | Price a 10-point arithmetic Asian volatility surface in a single atomic `/batch` request (`0.125 Cr`) into Pandas pivot tables. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/02_Asian_Options_Pandas_Volatility_Surface.ipynb) |
| **03. HPC Async Continuous Barrier** | Offload a `163.8M OPS_eff` Brownian-Bridge Down-and-Out Call to AWS SQS / Fargate Spot and audit live against exact **Reiner–Rubinstein (1991)**. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/03_HPC_Asynchronous_Polling_Stress_Test.ipynb) |
| **04. DeFi BTC TWAP & Funding Yield** | Price a 30-day hourly BTC TWAP Call (`72M OPS_eff = 0.72 Cr`) with continuous funding/staking yield `q` under 85% volatility. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/04_DeFi_TWAP_Options_%26_Crypto_Volatility.ipynb) |
| **05. Multi-Asset Autocallable & Heston/Bates** | **v2.0 Flagship:** 3D zero-setup Autocallable, atomic `/batch` Heston QE-M vs. Bates crash-skew, and 5-Asset Phoenix Memory Autocallable with full `5×5` symmetric Cross-Gammas. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/05_MultiAsset_Autocallable_and_Bates_Stochastic_Vol.ipynb) |

## Compute Metering (`OPS_eff`)

All single and `/batch` executions are billed deterministically at **`1.000000 Cr = 100,000,000 OPS_eff`** (hard cap `2B OPS_eff` per request). Workloads `<= 15M OPS_eff` execute synchronously; heavier workloads offload automatically to **AWS SQS / Fargate Spot**.

## Research & Documentation

* **Web Docs (REST v2.0 + SDK):** [prometheusquantengine.com/web-docs](https://prometheusquantengine.com/web-docs)
* **Quantitative Research Papers:** [prometheusquantengine.com/papers](https://prometheusquantengine.com/papers)
* **Disclaimer:** Prometheus Quant Engine provides cloud numerical computation software and is not a registered broker-dealer or investment advisor.

## Support

* `support@prometheusquantengine.com`
* `contact@prometheusquantengine.com`
* `dev@prometheusquantengine.com`

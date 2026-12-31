# Prometheus Quant Engine v2.1: Interactive Python & Colab Examples

[![API Status](https://img.shields.io/badge/API-Online-success?style=for-the-badge&color=059669)](https://prometheusquantengine.com/status)
[![Documentation](https://img.shields.io/badge/Docs-Read-blue?style=for-the-badge)](https://prometheusquantengine.com/web-docs)
[![PyPI SDK](https://img.shields.io/badge/PyPI-prometheus--qengine-cyan?style=for-the-badge)](https://pypi.org/project/prometheus-qengine/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](https://opensource.org/licenses/MIT)

**Prometheus Quant Engine** is a bare-metal **C++20 / AVX2 / OpenMP** cloud compute API covering all **7 quantitative engines**: GBM 1D, Heston QE-M / Bates jump-diffusion, up to 20-asset Cholesky Multi-Asset & Desk-Grade Phoenix Autocallables, up to 100-asset Student-$t$ Portfolio VaR/CVaR (Euler + Stress Testing), and inverse Heston/Bates volatility surface calibration.

This repository provides zero-setup **Google Colab** notebooks powered by the official `prometheus-qengine` v2.1 SDK.

## Interactive Notebooks

Start immediately without an account in **Notebook 01** using the **Public Demo Key** (`pmt_live_public_colab_demo`, strictly 1D GBM `European`/`Asian` up to `100,000 OPS_eff`, `3 req/min` per IP), or register at [prometheusquantengine.com](https://prometheusquantengine.com) to claim **1.00 Free Compute Credit (`100,000,000 OPS_eff`)** — Pay-As-You-Go, never expires. Every notebook below fits comfortably inside the free `1.00 Cr` sandbox.

| Module | Description | Google Colab |
| :--- | :--- | :--- |
| **01. Quickstart & Convergence** | Zero-setup continuous-yield European Call (`< 5e-7` vs. exact BSM), Arithmetic Asian vs. exact Geometric lower bound, deterministic `seed`, and atomic Redis idempotency. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/01_Prometheus_Quickstart_and_Idempotency.ipynb) |
| **02. Asian Volatility Surface (`/batch`)** | Price a 10-point arithmetic Asian volatility surface in a single atomic `/batch` request (`0.125 Cr`, sync) into Pandas pivot tables. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/02_Asian_Options_Pandas_Volatility_Surface.ipynb) |
| **03. HPC Async Continuous Barrier** | Offload a `65.52M OPS_eff` (`0.655 Cr`) Brownian-Bridge Down-and-Out Call to AWS SQS / Fargate Spot and audit live against exact **Reiner–Rubinstein (1991)**. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/03_HPC_Asynchronous_Polling_Stress_Test.ipynb) |
| **04. DeFi BTC TWAP & Funding Yield** | Price a 30-day hourly BTC TWAP Call (`72M OPS_eff = 0.72 Cr`) with continuous funding/staking yield `q` under 85% volatility. | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/04_DeFi_TWAP_Options_%26_Crypto_Volatility.ipynb) |
| **05. Desk-Grade Autocallables & Heston/Bates** | Step-down & non-call 3D Phoenix Autocallable, atomic `/batch` Heston QE-M vs. Bates crash-skew, and 5-Asset Phoenix Memory Autocallable with full `5×5` symmetric Cross-Gammas (`0.295 Cr` total). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/05_MultiAsset_Autocallable_and_Bates_Stochastic_Vol.ipynb) |
| **06. Portfolio VaR/CVaR & Heston Calibration** | **v2.1 Flagship:** 5D Student-$t$ Copula VaR/CVaR with exact Euler decomposition & stress testing, plus 15-quote COS+LM Heston surface calibration chained into Barrier pricing (`0.181 Cr` total). | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Prometheus-Quant-Engineering/prometheus-quant-examples/blob/main/06_Portfolio_VaR_CVaR_and_Heston_Calibration.ipynb) |

## Compute Metering (`OPS_eff`)

All single, `/batch`, risk, and calibration workloads are billed deterministically at **`1.000000 Cr = 100,000,000 OPS_eff`** (hard cap `2B OPS_eff` per request). Workloads `<= 15M OPS_eff` execute synchronously; heavier workloads offload automatically to **AWS SQS / Fargate Spot**.

## Research & Documentation

* **Web Docs (REST v2.1 + SDK + MCP):** [prometheusquantengine.com/web-docs](https://prometheusquantengine.com/web-docs)
* **Quantitative Research Papers:** [prometheusquantengine.com/papers](https://prometheusquantengine.com/papers)
* **Disclaimer:** Prometheus Quant Engine provides cloud numerical computation software and is not a registered broker-dealer or investment advisor.

## Support

* `support@prometheusquantengine.com`
* `contact@prometheusquantengine.com`
* `dev@prometheusquantengine.com`

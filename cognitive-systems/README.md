# Kinora — modular cognitive systems

## Scope
V4.3 implements a hybrid architecture separating behavioural state estimation from language realization. It maintains 12 simulated emotion variables and eight competing conversational hypotheses. These are computational constructs, not measurements of a person's psychological state.

V5.0 is experimental research, not a deployed release. The evaluation compares lightweight text classifiers on KGE-7, an approximate seven-class mapping of English GoEmotions annotations. After cross-split duplicate screening, the mapped test set contains 3,798 examples.

## Historical experimental results

| Model | Accuracy | Macro-F1 | Parameters | ms/text |
|---|---:|---:|---:|---:|
| Existing lexical | 31.46% | 0.2492 | — | — |
| Existing synthetic-trained neural | 23.17% | 0.1629 | — | — |
| TF-IDF + logistic regression | 70.51% | 0.6053 | — | — |
| Character BiGRU | 70.77% | 0.5871 | 181,385 | 3.32 |

Latency is batch size one, one CPU thread, and measures semantic inference only. The BiGRU was trained for six epochs with one seed. Its accuracy advantage over TF-IDF was 0.26 percentage points (paired bootstrap 95% CI: -1.11 to +1.55 points); superiority is not established.

An entropy-gated hybrid fusion experiment achieved 71.41% accuracy, macro-F1 0.5606, NLL 0.8548 and ECE 0.0151. This improved calibration relative to the standalone neural model but reduced macro-F1. Numerical dynamics experiments also evaluated exact integration against RK4, with agreement around floating-point precision for tested cases.

## Limitations
English-only proxy labels; no sarcasm class in this benchmark; speaker-level leakage cannot be ruled out; real multi-turn and acoustic data were unavailable. No verified Raspberry Pi timings, end-to-end engine latency, token savings or inference cost reduction are reported. No claim of human social cognition is supported.

Source: internal V5.0 comparative evaluation report, sections 1–4 and 6–11. Aggregate results only; private implementation and raw data are not distributed.

Background: [GoEmotions (Demszky et al., 2020)](https://aclanthology.org/2020.acl-main.372/).

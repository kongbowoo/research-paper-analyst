# Experiment Evaluation Guide

## Dataset
Record source, collection period, size, labels, class balance, licensing, preprocessing, and split. Check for leakage across users, hosts, sessions, time, and near-duplicates.

## Baselines
Check same data, split, features, threat model, tuning effort, hardware, and resource budget.

## Metrics
Classification: precision, recall, F1, FPR, FNR, PR-AUC, ROC-AUC, confusion matrix.
Systems: throughput, p50/p95/p99 latency, CPU, memory, queue depth, packet loss, scaling.

Record averaging method and per-class reporting where available.

## Validity
Assess internal, external, construct, and operational validity. Look for ablations, temporal holdout, cross-dataset tests, parameter sensitivity, adversarial evasion, workload shifts, and noisy/missing telemetry.

## Reproduction plan
Specify hypothesis, data, preprocessing, split, implementation, parameters, baselines, metrics, environment, seeds, repetitions, artifacts, and acceptance criteria.

Separate paper-reported, independently reproduced, locally measured, and estimated results.

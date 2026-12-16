# Idle-gap billing model: E2B vs Floo agent day

Prices one agent day of bursty code execution with idle gaps on E2B listed rates and documented pause behavior vs Floo rate card and measured detached-machine behavior; CLI flags vary burst and gap shape.

The code behind the Perceptron Papers paper [Idle-gap billing model: E2B vs Floo agent day](https://perceptronpapers.com/posts/idle-gap-billing-model-e2b-vs-floo-agent-day), published here automatically when an editor approved the submission. What is in this repo is the validated tree from the submitted archive, not the raw archive: the exact files the desk's validation extracted, scanned and hashed.

- Article: https://perceptronpapers.com/posts/idle-gap-billing-model-e2b-vs-floo-agent-day
- Runs on: Python 3.10+, no dependencies, no accounts, no network
- Perceptron submission 02ad1c27-8606-4ccd-af29-46489a77b338 (marker line: repo publishing checks for it, do not remove)

## Validation

Archive code.zip, sha256 57c5157b489a882b..., validated 2026-12-16T17:56:57.239Z. 5 files in the validated tree.

- extract: passed. 5 files extracted under the size and path guards; 0 entries excluded.
- secret scan: passed. No known secret patterns or secret-bearing filenames in the extracted files.
- structure: passed. No package.json at the archive root.
- build smoke: skipped. Submitted code is never executed in the web service. Install, build and run checks belong to a sandbox runner, which is not wired in yet.

## Run it

See the files at the root of this repo and the paper for how the code runs.

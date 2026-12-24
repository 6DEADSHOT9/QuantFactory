# QuantFactory | Engineering handoff

**Design revision 1.0 · 23 December 2026 · Implementation target for Codex**

QuantFactory accepts an externally selected Hugging Face model, produces tested quantized artifacts on Kaggle or Colab, and can create and publish Hugging Face model repositories under the operator's account. The public codebase must be usable by someone else with their own account. No account, credential or private infrastructure identifier belongs in source.

## 1. Boundaries and commitments

**Owner requirements.** Hugging Face is the initial model source and release destination. External systems own discovery, trend analysis, prioritization and model selection. LLMs are first-class alongside diffusion, video, multimodal, audio, embeddings, vision and other families. Support components independently. The execution environments are disposable GPU notebooks. The project owns inspection, acquisition, planning, conversion, validation, packaging, direct repo creation, upload, verification and a machine-readable result.

**Proposed engineering decisions.** Python package, small CLI and thin notebooks. JSON contracts. No mandatory server, queue, database, dashboard or paid service. Use a local scratch directory and a separately configured durable store for cross-session resume. Default to no publishing. Support one-step publishing in a trusted release session. Use explicit, versioned adapters. Start with one real LLM runtime and one generative component. An adapter graduates only after evidence on its declared runtime. These choices are design defaults, open to revision.

**Excluded.** No scraping, discovery service, popularity scoring, hosted API, arbitrary URLs, arbitrary Python from jobs, automatic model-code installation, credential collection, scheduler bypass, quota evasion or custom formats marketed as native. No large downloads or live writes during default development and CI.

**Prior prototype.** If earlier QuantFactory code is present, audit it first. Preserve unrelated work. Reuse tested ideas such as file hashes and numerical checks only after review. Exclude discovery, arbitrary converter/evaluator commands and whole-directory publishing from public job input. A private QF1 tensor codec is experimental. It cannot satisfy a native runtime milestone. An existing-repo-only uploader does not satisfy automatic creation. Never assume the prototype already enforces this design.

## 2. Operator experience

1. Install the reviewed package from a pinned release or commit in a fresh notebook. Show the version, platform, GPU list, remaining disk, RAM, network availability and durable-store status. Do not print process environments.
2. Paste a job object, or load it from a file. The external application can supply the same object. Resolve a moving revision once. Display selected components, current precision, estimated costs and any blockers before downloading weights.
3. Pick a feasible recipe or accept a unique approved automatic choice. Run one variant at a time by default. Show progress by verified units and bytes. Permit pause at a safe boundary.
4. Resume with the job and durable run receipt in a new session. Validate the original plan, artifacts and environment. Never silently move to a newer upstream commit.
5. Run independent validation against the exported candidate. Display the quality delta, memory, runtime, size and per-variant status. Export the immutable release bundle and private run report.
6. Open a fresh trusted publisher session. Import only the reviewed bundle and trusted approval record. Review the proposed owner, repository, visibility, files, license and results. One publish action creates the repo, uploads, verifies and applies authorized visibility. Return repo URL and commit SHA.

### Public interface to implement

| CLI | Python equivalent | Observable outcome |
|---|---|---|
| qf doctor | doctor() | Sanitized capability snapshot |
| qf inspect JOB | inspect(job) | Pinned source, groups, tensor descriptors and diagnostics |
| qf plan JOB | plan(job, inventory, policy) | Dry run, costs, compatible variants and reasons |
| qf run JOB | run(job, policy) | Inspect through release bundle, no HF publication |
| qf resume RECEIPT | resume(receipt, policy) | Reconcile and continue pinned run |
| qf validate BUNDLE | validate(bundle, policy) | Independent validation or blocked result |
| qf review BUNDLE | review(bundle, policy) | Destination, inventory and approval digest |
| qf publish BUNDLE | publish(bundle, policy, approval) | Trusted publisher only |
| qf status RECEIPT | status(receipt) | Sanitized result document |
| qf clean RECEIPT | clean(receipt, policy) | Dry run first, remove only owned scratch |

Use identical package functions everywhere. In JSON mode stdout contains one versioned document. Logs and progress go to stderr. Exit codes 0 success, 2 invalid input, 3 blocked, 4 paused/retryable, 5 failed validation or execution, 6 publication conflict, 7 mixed outcome. Keyboard interruption should checkpoint when possible. Abrupt shutdown must also be recoverable.

## 3. Contract and identity

The bundle includes JSON Schema 2020-12 contracts for job, manifest and result plus examples. Generate or test typed Python models against these schemas. Reject unknown fields recursively, duplicate JSON keys, invalid UTF-8, nonfinite values, oversized payloads over 64 KiB and excessive nesting before work. Never echo invalid raw input. Reject credentials, commands, callback URLs, local paths and client-controlled endpoints. Validate Hub identifiers with the pinned SDK too.

Minimal example, using a fictitious model. An actual job must identify an accessible source.

~~~json
{
  "schema_version": "1.0",
  "job_id": "llm-demo-01",
  "source": {"repo_id": "example-org/small-decoder", "revision": "main"},
  "targets": [
    {"id": "local-q4", "component": "model", "runtime": "llama.cpp",
     "format": "gguf", "precision": "Q4_K_M", "profile": "balanced"}
  ],
  "validation": "standard",
  "publication": {"requested": true, "visibility": "public"}
}
~~~

A job contains requested outcomes. The local policy owns namespace, repo naming, release ceiling, trusted recipes and executable paths, hardware allowlist, spending caps, approved calibration and evaluation suites, license decisions, storage locations and secret references. Actual secret values never appear in either document. A public request cannot override a private ceiling. A blocked request must be reported explicitly. A disabled publication request always wins. An external job ID is a correlation label, never a path or cache key.

Use canonical JSON (RFC 8785 or a documented equivalent with test vectors) and SHA-256. Pin source commit, group and paths, file identities, architecture profile revision, tensor assignments, algorithm parameters, calibration set digest, seeds, toolchain, export ABI and relevant device capabilities in the **build ID**. Record any missing source digests and bind acquired hashes before accepting output. Key validation separately by build, actual artifact hashes, runtime, hardware, test corpus and gate revisions. Name release attempts by bundle digest plus destination and visibility. Keep secrets and volatile timestamps out of identities. Persist the job-to-pinned-source receipt before work. Changing a material input forks a build. Equivalent requests may reuse verified artifacts.

## 4. Inspection and config resolution

**Design principle.** Configuration declares intent. Headers describe stored tensors. Trusted adapters establish how a runtime consumes them. Keep the evidence for each decision.

1. Validate repo and revision, query model metadata and sibling files, resolve the full commit and use it for all later reads. Record upstream license evidence and gated status. No login for anonymous downloads. On a gated source require the operator's own approved read access.
2. Group by component directory, index, variant and encoding. Distinguish full models, adapters, alternate precisions, EMA weights and independent checkpoints. Never concatenate all safetensors in a repo. If ambiguous, return candidate IDs and require selection. A single unambiguous root model maps to model.
3. Read bounded JSON only. For Transformers examine model_type, architectures, text_config, vision_config, dtype/torch_dtype, attention fields, hidden dimensions, experts, tied weights and quantization_config. For Diffusers read model_index.json, then each selected component's config.json and class. Treat auto_map and custom .py as data. For a bare checkpoint use header evidence and require a verified structural signature. Detect adapters, existing quantization and missing base dependencies. Refuse implicit merges and requantization.
4. Read the selected shard index. Validate each weight_map path, group membership and index completeness. Read each referenced header through the pinned Hub metadata API or bounded byte ranges. For safetensors read bytes 0–7 as unsigned little-endian N, then bytes 8 through 7+N inclusive. Recommended caps are 16 MiB per header and 128 MiB metadata per job, locally tunable. Require exact ranges and lengths for manual requests. Abort unexpected full bodies before buffering. If ranges fail, return a bounded fallback plan requiring operator-approved disk and download budget.
5. Check duplicate keys, shape products, supported dtypes, offsets relative to data start, exact payload lengths, bounds, overlaps, unexpected gaps and index/header disagreement. Use a format-aware parser for packed elements. Treat metadata as untrusted. Compare all expected tensors with file inventory. Count stored elements separately from logical parameters and active MoE parameters. Mark unknowns explicitly.
6. Resolve using registered family signatures plus config and tensor evidence. When supported, instantiate a locally installed, trusted model class on meta and compare modules, dimensions, tied parameters and fused layouts. Never execute downloaded Python. Explicitly handle grouped-query attention, fused QKV, packed 3D experts, separate router gates, projections and shared storage. An unknown layer may be preserved only if a qualified exporter and runtime can round-trip it.
7. Emit verified, partial, unknown or conflict. Verified requires an approved adapter with all its invariants passing. Partial permits inspection or isolated experiments. Unknown and conflict block automatic conversion. Return conflicting fields and suggested remediation without raw payloads.

### Internal data passed between modules

| Record | Minimum fields |
|---|---|
| SourceSnapshot | repo, commit, library hints, access state, file IDs, sizes, license evidence |
| CheckpointGroup | ID, component, variant, config paths, index, ordered shards, dependencies |
| ModelIR | family, architecture, confidence, evidence, component graph, parameter accounting, aliases, unknowns |
| TensorIR | name, group, shard, byte range, dtype, shape, role, block, module type, aliases, constraints |
| Plan | build ID, profile version, backend version, tensor rules, preserved list with reasons, work units, resource budgets, gates |
| UnitReceipt | build ID, unit ID, dependencies, artifact hashes and sizes, durable location, verified state |
| ValidationReport | protocol and dataset digests, hardware, runtime, baseline and candidate raw scores, deltas, thresholds, outcome |
| ReleaseBundle | allowlisted public files, manifest, validation reference and private authorization record kept separately |

**Worked decision.** A root configuration declares a dense decoder with 24 blocks. The index maps layer 7's up projection to shard 3. The header confirms BF16 [8192, 2048], or 33,554,432 payload bytes. An adapter maps that name to a linear MLP expansion. The planner checks shape, required group size, sensitivity policy, tied storage and runtime layout. The exporter owns packing, scales, names and configuration. A packed integer tensor contradicting the declared BF16 source triggers inspection of existing quantization instead of a second conversion.

## 5. Strategy and backend qualification

Register readers, architecture resolvers, recipe planners, converters, exporters and evaluators independently. Select only locally registered adapter IDs. Each backend declares supported architecture versions, source dtypes, roles, group/shape rules, calibration, minimum runtime versions, peak-memory estimator, work-unit granularity, output layout and validation harness. Capability checks must be executable. A target is a tuple of component, runtime, container, numerical precision, algorithm and policy. GGUF names a container. Q4_K_M names a specific quantization preset. NF4 and NVFP4 are different formats.

| Delivery order | Target | First qualifying evidence |
|---|---|---|
| M1 | Transformers dense Llama-family inspection and Diffusers component inventory | Golden config/index/header fixtures, no weights required |
| M2 | Small supported dense causal LM to llama.cpp GGUF Q4_K_M and Q8_0 | Pinned official converter and quantizer, reload in llama.cpp, tokenizer parity, held-out perplexity and generated tokens |
| M3 | GPU tensor streaming for a supported dense decoder to Transformers fine-grained FP8 | Conform to the pinned runtime's scale layout, exclusions and config. Compare against its reference and reload on qualified hardware |
| M4 | Diffusion or text-encoder component to native ComfyUI FP8, then NVFP4 | Verify actual loader, scales, component placement and end-to-end conditioning or generation. Use LTX/Gemma as a regression target where available |
| M5 | AWQ/GPTQ INT4, additional GGUF families, MoE, multimodal, audio, vision, embeddings and ONNX | A separate fixture, runtime test and meaningful task gate for each supported combination |

M2 proves the full release path and can be CPU-heavy. M3 is the first required GPU streaming path. Develop its bounded reader alongside M2. Never describe a whole-model converter as streaming. Make the completed GPU path a release requirement for the notebook product. No availability promise for specific notebook GPUs. Unsupported hardware yields a transferable validation bundle, never a false pass.

**Profiles.** Conservative prioritizes fidelity. Balanced selects a measured compromise. Aggressive explores tighter memory budgets. Profiles choose only compatible recipes and exclusions. A fixed preset cannot silently change because a different profile was requested. Deduplicate identical plans. Auto selects a single qualified recipe from the approved registry or reports ambiguity. Keep sensitive roles such as routers, norms, embeddings, heads and cross-modal projections protected unless validated rules explicitly allow them. Do not override a native format's mandatory tensor choices.

**Two execution modes.** Weight-only transforms can stream when dependencies allow. Compute scales over their full required domain, with two passes if necessary. Never split a scale group, shared tensor, expert pack or fused dependency incorrectly. Calibration-dependent methods need representative inputs, model execution and possibly block replay. Pin preprocessing, seed, data rights, dataset revision and splits. Preserve calibration statistics only where safe. If the method requires full materialization or unsupported kernels, report that cost or block. No silent fallback to a different algorithm.

## 6. Notebook resource planning and recovery

Provide clean, output-free Kaggle and Colab worker notebooks and a distinct publisher notebook or local CLI. Worker cells cover install, doctor, policy, job, inspect, plan, run/resume, validate and export. Avoid implicit shell interpolation. Verify dependency and CUDA compatibility after any required restart. List available GPUs by logical ID, device type, compute capability, actual free memory and supported kernels. Never sum GPU capacities unless the adapter implements partitioning. Use an explicit operator-selected device. Multi-GPU scheduling is optional.

**Budget model.** Estimate each phase independently and take the maximum concurrent resident set. Show estimates versus measured peaks. Include bytes in decimal GB and binary GiB. Start with a proposed 20% reserve on currently free disk, host RAM and device memory, adjustable locally. Reject a plan before weights if a required phase cannot fit or if a critical estimate has no defensible bound.

| Resource | Account for |
|---|---|
| GPU | Resident layers, input and output tiles, scales, temporary casts, calibration activations, KV cache, kernels, allocator reserve |
| Host RAM | Index, decoder buffers, largest indivisible dependency, writer queues, pinned buffers, duplicated tensors and baseline state |
| Scratch disk | Downloads, SDK cache, intermediate precision files, output and temp copies, validation assets, retained failed units |
| Durable store | Verified output units, final layout, manifest generations, optional calibration checkpoints and quota |
| Transfer and time | Source, retries, reassembly, verification reads and upload. Extrapolate from a pilot and allow operator-defined time limits |

For example, 70 billion BF16 parameters occupy roughly 140 GB before overhead. A 5 GiB shard limit does not prove the plan fits. Account for the largest tensor, all intermediates and independent validation. If a single tensor exceeds memory, tile only on mathematically valid boundaries or block.

**Storage choice.** Define a durable-store protocol with put-temp, finalize, get, list, verify and conditional receipt update. Local scratch supports same-session resume only. Require a separately provisioned, private, operator-approved persistent location for cross-session claims. Support a mounted persistent directory only after probing read/write, integrity and recovery. A mount's durability must be confirmed independently. For either platform allow an operator-provided object store with narrowly scoped temporary access restricted to one run. Never grant the worker HF release credentials to solve staging. Do not assume Kaggle output snapshots or Colab VM disk survive abrupt termination. If no durable target exists, prominently report session-only recovery and require a fitting local plan. No automatic transfer of restricted source weights to third-party storage.

**Checkpoint protocol**

1. Persist pinned snapshot, resolved plan and stable work graph. Use a single writer per build or versioned conditional writes. Allocate a unique run root. No shared mutable filenames across jobs.
2. Download only needed files or qualified ranges, check size and upstream digest when available. Compute SHA-256 locally. Never equate a Git object ID or arbitrary ETag with a content SHA-256. Retry transient errors up to three times with jitter and Retry-After. Fail promptly on authorization or revision conflicts.
3. Convert a complete dependency unit. Use bounded queues and backpressure. Write a new temporary file, flush, close, independently reopen and verify structural and numerical checks. Finalize locally by atomic rename on the same filesystem.
4. Persist output, then verify remote bytes or an authoritative content checksum. Write a new immutable unit receipt last. Update the run pointer conditionally. Evict source and local output only after durable verification and after their last dependency. Reserve enough space for final shard assembly and manifest generation.
5. On restart, read the last valid receipt chain, verify pinned inputs and all reused hashes. Ignore orphan temporary files. Corruption invalidates that unit and dependent work. If an adapter only checkpoints at phase boundaries, restart that phase. A GPU change triggers capability and numeric compatibility checks plus fresh performance tests.
6. A pause finishes the current safe unit when possible. An OOM may shrink a mathematically equivalent tile or batch within recorded bounds. Otherwise pause with a revised plan. No silent changes to precision, quality gates or benchmark protocol. Use at most two automatic memory retries.
7. Clean only owned files beneath a validated run root. Never follow symlinks or delete shared SDK caches, operator inputs or durable releases. Show retained bytes and cleanup instructions.

### State model

Normal variant path is received → inspected → planned → acquiring → baseline → converting → validating → packaged → staged → verified → published. Calibration is a declared dependency of converting when needed. Baseline and acquisition can interleave for streaming. For publication disabled, packaged is terminal. A verified private upload fulfills a private request. Public release requires a separate visibility check. Record state, sequence, attempt, UTC timestamp, build ID and safe error code on each transition.

Paused means a recoverable boundary. Blocked means a missing prerequisite. Failed means execution or quality failed. A blocked or failed variant cannot publish. Other independent variants may finish. Return mixed for differing successful and unsuccessful outcomes. Persist the attempted destination and last remote revision before retrying a write. A lost response is an unknown remote state requiring reconciliation.

## 7. Validation and quality gates

Pin a protocol before conversion. Validate the original and the independently reloaded export with equivalent preprocessing, prompts, seeds and inference settings. Use a separate process without credentials. For memory-limited baselines use sequential loading, approved offload, or a trusted prior baseline matching the exact source and protocol. Record any backend differences. A missing baseline or target runtime blocks release. A deferred validation bundle may move to a suitable machine without repeating conversion.

| Gate | Required evidence |
|---|---|
| Structural | All expected keys or documented transforms, scales, dtypes, shapes, aliases, shard map, finite values, config, tokenizer and processor references |
| Numerical | Per-role reconstruction error, worst offenders, activation or logit comparison when relevant, exact preservation of excluded data |
| Runtime | Load exported files with local files only, inference smoke test, device placement, effective precision, kernel and fallback evidence |
| Task | Approved held-out samples, coverage, baseline and candidate raw metrics, thresholds and per-task failures |
| Resources | Disk bytes including scales, peak GPU and RAM, measured latency and throughput under declared settings |
| Release | Validated hashes exactly match proposed files, permission review, attribution, secret scan and destination policy |

**Suggested first LLM pilot.** Test fixed tokenizer IDs including special tokens, deterministic short generation, finite logits, identical evaluation token counts and held-out perplexity. Report relative increase as candidate PPL / baseline PPL − 1. For a development fixture use a proposed 4,096 scored tokens and 5% ceiling to exercise pass/fail behavior. Production thresholds and representative task suites require model-family approval. A toy pass never enables publication. Record prefill and decode separately, batch, context, KV precision and peak memory. Never infer speedup from file size.

**Additional suites.** For image/video use fixed seeds, prompts, conditioning, scheduler, resolution and frame count, checked outputs and visual review. Test text encoders inside a compatible pipeline. For VLMs include image-text alignment, OCR and text regression. For embeddings use retrieval recall. For ASR use WER/CER. For classifiers use task labels. Other families need a named evaluator and thresholds before release. Compare calibrated and held-out identities to prevent overlap. Keep failed evidence private. Report untested combinations explicitly.

## 8. Credential and publication boundary

**Threat model.** Assume the job, Hub files, model metadata, notebook outputs, worker filesystem, dependency logs and generated artifacts can be hostile. Trust only reviewed pinned publisher code, its clean environment, operator policy and independently authenticated release decisions. Anyone able to execute code in a notebook with secret access can potentially read that secret. A second cell, hidden output, environment filtering or a subprocess in the same notebook cannot isolate the write token.

| Context | Access |
|---|---|
| Fetch | Anonymous by default. Gated inputs require dedicated minimal read access. For strict separation prefetch in a separate trusted context and transfer only selected files |
| Worker | No HF write secret, cached login, publisher home, signing keys or broad drive mount. Offline inference. Only minimal per-run storage access when needed |
| Validation | Clean environment, no write secret, approved evaluator only. Store trusted verification evidence outside mutable worker storage |
| Publisher | Separate fresh runtime or operator machine with minimal pinned dependencies. Only this context may retrieve the dedicated HF publishing token |

Use Kaggle UserSecretsClient.get_secret or Colab userdata.get inside the appropriate trusted session only. Attach the publisher secret exclusively to a private release notebook, never a shared worker notebook. For local use allow OS keyring or a restricted secret file outside the repo. No interactive persistent Hub login, Git credential helper, token in CLI, JSON, notebooks, URLs, Docker layers, caches, logs, artifacts, exceptions or telemetry. Use a fresh private HF_HOME, disable implicit authentication, reject inherited token/endpoint overrides and pass credentials explicitly to the required Hub client. Avoid implicit credentials on anonymous reads. Never forward Authorization to arbitrary redirect hosts. Treat signed transfer URLs as secrets.

Use a dedicated fine-grained token with the least permissions that actually permit repository creation, upload and requested visibility in the approved namespace. Verify identity and capabilities in private integration tests. An existing-repo-only grant may not allow creation. Fail closed on missing scope. Never broaden permissions automatically. Revoke suspected exposed credentials immediately, audit activity, rotate and remediate stored copies.

**Release sequence**

1. Build a clean export from approved paths. Include only necessary model assets, indexes, tokenizers, reviewed configs, documentation, attribution and sanitized benchmarks. Reject traversal, symlinks, hard links, special files, hidden paths, ambiguous filenames, executable content, unsafe serialized objects, remote code references and secret matches. Scan file names, text, tensor metadata and bounded streamed binary content. Scan the exact outgoing bytes. A scanner alone cannot establish provenance.
2. The publisher must independently validate the file list against its runtime policy and approved validation record. Recompute sizes and hashes in publisher-owned immutable staging. Never import or run bundle code. Keep private manifests separate from the uploaded model. Regenerate the model card from validated fields, using escaped text, upstream URL and revision, precision, recipe, usage, hardware, measurements, limitations and required license notices.
3. Derive owner from trusted local policy and authenticated identity. Allow only an explicitly authorized namespace. Derive slug from sanitized model name, component, runtime and precision. Group compatible GGUF variants only when explicitly configured. Check redistribution rights, gated-use constraints, attribution and public visibility independently. Unknown rights block remote upload, including private staging, until reviewed.
4. Default disabled. Manual mode requires explicit operator authorization bound to manifest digest, namespace, repository, visibility and evaluation evidence. A hash alone is not authorization. Automatic mode requires a preauthorized policy and authenticated evidence from a trusted verifier. Never accept a worker's self-declared pass as authority. If no trusted verifier exists, require manual review. Store private approval records separately.
5. Use the official Hub client to create a **new private model repository** with collision refusal. Record the returned identity and initial HEAD. Existing destination means conflict unless a trusted receipt proves this is the same release and the remote inventory matches expected progress. If creation succeeded without a receipt, require reconciliation. Never overwrite, delete or adopt an unrelated repo.
6. Upload explicit files in resumable batches. Check expected parent revision on each commit where supported, refresh HEAD and reconcile concurrent changes. Record each accepted commit and paths. Never recursively upload a working directory. For very large uploads avoid holding all files in RAM.
7. Verify the exact pinned remote revision, file inventory and content digest per file using authoritative matching metadata or a streamed re-download. Allow only documented Hub-generated files. Recheck HEAD and authorization immediately before visibility change. Keep staging single-writer. Never make a repository public if staging history contains unapproved material. Only an authorized public request may change visibility. Confirm final visibility, revision and intended accessibility. If a response is lost, inspect remote state before retrying. Do not promise recall of already downloaded public files.
8. Return a sanitized result. Preserve private recovery receipts on failure. An identical completed retry returns the recorded release after remote verification. No automatic deletion or force push.

**Public development safeguards.** Pin dependencies and CI actions, scan complete history before opening the repo, scan staged changes and notebook cells, strip outputs and metadata, ignore credentials and caches in Git and build contexts. Fork PRs use only synthetic data and mock Hub clients. Never grant PR code production secrets. Keep live releases outside public CI by default. Enforce secret canary tests on successful and failing paths.

## 9. Delivery plan for Codex

Use a src/quantfactory package with contracts, inspection, registry, planning, resources, storage, execution, backends, evaluation, packaging and reporting. Isolate publisher dependencies and entry point in a separately installable minimal package. No worker plugin imports in the publisher. Keep notebooks, fixtures, architecture profiles, operator docs and tests separate. Reuse existing repository conventions where compatible.

| Increment | Deliverable | Completion gate |
|---|---|---|
| 0 | Survey repo, map prototype gaps, freeze public contracts and threat model | Schemas and synthetic examples validated, no changes to unrelated code |
| 1 | Doctor, job intake, Hub reader, ModelIR, dry planner | Offline inspections cover dense, MoE, diffusion, conflicts and gated access. No full weight fetch |
| 2 | Durable store, state machine, streaming reader and interruption tests | New process resumes after each simulated crash boundary. No corrupt reuse |
| 3 | Dense GGUF end-to-end conversion and evaluator | Genuine reload, paired metrics and correctly blocked oversized plan |
| 4 | GPU-native FP8 streaming and notebook adapters | Real Kaggle and Colab smoke runs, peak measurements, interruption recovery, target runtime reload on capable hardware |
| 5 | Separate publisher, staging, verification and result contract | Mock Hub failure suite, secret canary suite, explicitly authorized private sandbox creation and upload |
| 6 | ComfyUI component adapter and subsequent model families | Native evidence per recipe, public-safe examples and compatibility matrix |
| 7 | Release hardening | Dependency audit, notebook output check, docs, reproducible runs, operator-approved visibility rehearsal |

Deliver in reviewable increments. Every increment includes tests, exact reproduction commands, known limits and a compatibility matrix. Advance through independently testable work when hardware or credentials block a live test. Mark missing evidence pending. Do not label the system production-ready on mock evidence.

## 10. Acceptance suite

| ID | Test | Pass condition |
|---|---|---|
| A01 | Malformed and hostile jobs | Reject unknown fields, duplicate keys, credentials, paths, arbitrary commands and endpoints before network access |
| A02 | Moving source and ambiguous groups | Resume keeps original SHA. Multiple variants require explicit selection |
| A03 | Bad ranges and headers | Reject ignored range, oversized header, duplicate tensor, overlap, overflow, index mismatch and missing shard without buffering weights |
| A04 | Architecture uncertainty | Bare unknown, custom code, tied weights, fused QKV, packed experts and prequantized cases resolve correctly or block with evidence |
| A05 | Device and workspace limits | Reject insufficient disk, unsupported precision or too-large dependency before weight acquisition. No unsupported multi-GPU pooling |
| A06 | Bounded execution | Synthetic checkpoint larger than simulated budget completes with measured bounded memory. Tile output agrees with untiled reference within declared tolerance |
| A07 | Kill and resume | Kill before and after write, finalize, upload and receipt update. Recover from a fresh process. Hash mismatch invalidates affected descendants |
| A08 | Quality failure | Nonfinite values, tokenizer drift, missing baseline, changed exclusions or missing required metric block release |
| A09 | Runtime qualification | Real artifact loads through its advertised runtime. Record any fallback. No native speed claim from emulation |
| A10 | Secret canaries | Fake secrets in inherited environment, cache, HTTP errors, files and notebook output never reach public logs, results, bundles or wrong worker |
| A11 | Hostile artifact | Reject links, traversal, unlisted files, changed bytes after review, malicious card/config and unauthorized namespace |
| A12 | Publishing race | Simulate collision, 403, 429, partial commit, stale HEAD, digest mismatch and lost response. No duplicate repo or premature exposure |
| A13 | Authorization | Disabled yields zero write calls. Manual binds exact bytes and destination. Automatic rejects untrusted evidence. Public request cannot escalate policy |
| A14 | Notebook recovery | Demonstrate fresh-session resume on each platform with approved persistent storage. Session-only mode warns without claiming durability |
| A15 | External reporting | Independent targets can return mixed. Validate every result against schema. No absolute paths or sensitive data |
| A16 | Full vertical slice | From pinned source to authorized private test repo, verify download, clean runtime reload and idempotent replay. Public visibility tested only with separate authorization |

### Evidence required before handoff back to the owner

Provide the exact commits, lockfiles, fixture origins, test counts, measured resource peaks, stage timings, failed tests, pending hardware checks and a sanitized example result. Keep live test evidence separate from synthetic fixtures. Distinguish unsupported, untested, converted, runtime-verified and released.

## 11. Primary implementation references

Recheck the pinned versions when building. Platform limits and accelerator availability are runtime inputs.

- [Colab resource and runtime FAQ](https://research.google.com/colaboratory/faq.html)
- [Kaggle secrets client](https://github.com/Kaggle/docker-python/blob/main/patches/kaggle_secrets.py) and [Colab userdata](https://github.com/googlecolab/colabtools/blob/main/google/colab/userdata.py)
- [Hub token permissions](https://huggingface.co/docs/hub/security-tokens) and [credential environment settings](https://huggingface.co/docs/huggingface_hub/package_reference/environment_variables)
- [Hub repository management](https://huggingface.co/docs/huggingface_hub/main/guides/repository) and [Hub API](https://huggingface.co/docs/huggingface_hub/package_reference/hf_api)
- [Safetensors format](https://github.com/huggingface/safetensors) and [metadata parsing](https://huggingface.co/docs/safetensors/metadata_parsing)
- [llama.cpp quantization](https://github.com/ggml-org/llama.cpp/tree/master/tools/quantize) and [Transformers fine-grained FP8](https://huggingface.co/docs/transformers/en/quantization/finegrained_fp8)

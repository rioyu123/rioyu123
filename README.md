# Hi, I'm Rio 👋


A decade of hands-on engineering across enterprise platforms and AI infrastructure. Today I focus on AI agents and the systems that make them work in practice.

---

### Focus

- **AI agents:** Making them reliable, autonomous and useful.
- **Developer infrastructure:** Foundations, runtimes and tooling for building with AI.
- **Open source:** Contributing fixes back to the frameworks and libraries behind this ecosystem.
- **Fintech and value transfer:** Exploring the infrastructure that moves and settles value.

---

### Open-Source Contributions

85 accepted open-source contributions. [Earlier snapshot (October 30, 2026)](https://github.com/rioyu123/rioyu123/blob/ae141badecd9711c6aa5eded45425aff1b412a59/README.md#open-source-contributions).

#### <img src="https://avatars.githubusercontent.com/u/14957082?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;OpenAI

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 1 | [**Orchard**](https://github.com/openai/orchard) | [#533](https://github.com/openai/orchard/pull/533) | Preserved explicitly supplied client credentials when loading the default controller address, so requests use the intended service account. |
| 2 | [**Orchard**](https://github.com/openai/orchard) | [#544](https://github.com/openai/orchard/pull/544) | Corrected the default memory shown by `orchard get worker`, which previously printed the CPU count on both lines. |
| 3 | [**Orchard**](https://github.com/openai/orchard) | [#543](https://github.com/openai/orchard/pull/543) | Required an empty-valued label to be present on a worker before scheduling a VM that requests it. |
| 4 | [**Agents SDK**](https://github.com/openai/openai-agents-python) | [#6579](https://github.com/openai/openai-agents-python/pull/6579) | Co-authored a maintainer's fix that stops the Codex CLI and its stderr reader when a prompt write fails or is canceled. [Co-author credit](https://github.com/openai/openai-agents-python/commit/f3be03cee2d6cfb278cdb31c2c39baf1e44934f4). |
| 5 | [**Tart**](https://github.com/openai/tart) | [#1451](https://github.com/openai/tart/pull/1451) | Fixed Tart’s `PATH` lookup so directories and non-executable files no longer hide working tools such as Docker credential helpers. |
| 6 | [**Tart**](https://github.com/openai/tart) | [#1450](https://github.com/openai/tart/pull/1450) | Gave exact registry hostnames priority in Docker’s `credHelpers` configuration, so Tart consistently selects the registry-specific helper when a wildcard also matches. |
| 7 | [**Agents SDK**](https://github.com/openai/openai-agents-python) | [#4995](https://github.com/openai/openai-agents-python/pull/4995) | Fixed a hang when a transcription session is closed during setup, so transcript consumers can finish. |
| 8 | [**Agents SDK**](https://github.com/openai/openai-agents-python) | [#4982](https://github.com/openai/openai-agents-python/pull/4982) | Counted shell and `apply_patch` calls in session tool-usage statistics, including those in existing records. |
| 9 | [**Agents SDK**](https://github.com/openai/openai-agents-python) | [#4909](https://github.com/openai/openai-agents-python/pull/4909) | Made the encrypted-session quick start work with its documented install, adding explicit session cleanup and PostgreSQL dependencies. |
| 10 | [**Agents SDK**](https://github.com/openai/openai-agents-python) | [#4822](https://github.com/openai/openai-agents-python/pull/4822) | Stopped empty session branches from creating phantom turn-0 usage records, so totals match actual conversation turns. |
| 11 | [**Agents SDK**](https://github.com/openai/openai-agents-python) | [#4743](https://github.com/openai/openai-agents-python/pull/4743) | Clarified the async database driver and authentication dependencies for SQLAlchemy sessions, helping users avoid missing-driver setup errors. |
| 12 | [**Agents SDK**](https://github.com/openai/openai-agents-python) | [#4739](https://github.com/openai/openai-agents-python/pull/4739) | Kept Pydantic `Field` constraints on variadic tool arguments, so their bounds reach the JSON schema and are enforced at runtime. |

#### <img src="https://avatars.githubusercontent.com/u/76263028?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Anthropic

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 13 | [**Buffa**](https://github.com/anthropics/buffa) | [#871](https://github.com/anthropics/buffa/pull/871) | Prevented `buffa-build` from overwriting generated Rust files and creating cyclic `include!` directives by rejecting exact `include_file` path collisions. |
| 14 | [**Buffa**](https://github.com/anthropics/buffa) | [#863](https://github.com/anthropics/buffa/pull/863) | Stopped unnecessary Cargo rebuilds by watching the resolved Protobuf input when `protoc` finds it through an include path. |
| 15 | [**Buffa**](https://github.com/anthropics/buffa) | [#688](https://github.com/anthropics/buffa/pull/688) | Made `DescriptorPool` reject oneofs whose members are split by an outside field in declaration order, matching `protoc`. |
| 16 | [**Buffa**](https://github.com/anthropics/buffa) | [#414](https://github.com/anthropics/buffa/pull/414) | Added fallible generated-to-dynamic message conversion that returns structured errors for missing types and decode failures. |
| 17 | [**Buffa**](https://github.com/anthropics/buffa) | [#442](https://github.com/anthropics/buffa/pull/442) | Let custom string types supply owned storage for Protobuf messages and generated views through explicit copying, alongside their borrowing conversions. |

#### <img src="https://avatars.githubusercontent.com/u/1342004?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Google

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 18 | [**ADK**](https://github.com/google/adk-python) | [#7473](https://github.com/google/adk-python/pull/7473) | Excluded `thought=True` parts from `PreloadMemoryTool`, so the model's earlier reasoning is not injected as past conversation. Integrated into main through Copybara as [b138b5a](https://github.com/google/adk-python/commit/b138b5a6a84762c51b30311a2d9c97ab4713bc93). |
| 19 | [**ADK**](https://github.com/google/adk-python) | [#7400](https://github.com/google/adk-python/pull/7400) | Fixed double-counting of cumulative cache invocation counts across repeated updates. Integrated into main through Copybara as [1492ff7](https://github.com/google/adk-python/commit/1492ff70ddb8ebd5b7fbd1bd4cbef3ac59bb670e). |
| 20 | [**MCP Security**](https://github.com/google/mcp-security) | [#287](https://github.com/google/mcp-security/pull/287) | Exposed alert IDs and triage verdicts so SecOps workflows can run end to end. |

#### <img src="https://avatars.githubusercontent.com/u/6154722?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Microsoft

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 21 | [**Huabu**](https://github.com/microsoft/Huabu) | [#139](https://github.com/microsoft/Huabu/pull/139) | Proposed an ownership check before deleting a Space so a missing stable ID cannot cause another Space's files to be removed. A maintainer adapted the fix and merged it in [#623](https://github.com/microsoft/Huabu/pull/623). |
| 22 | [**Quantum Development Kit**](https://github.com/microsoft/qdk) | [#4443](https://github.com/microsoft/qdk/pull/4443) | Fixed `ApplyUnitary` panics in the sparse simulator when swapping and releasing a qubit left a vacant slot in the state layout. |
| 23 | [**Quantum Development Kit**](https://github.com/microsoft/qdk) | [#4441](https://github.com/microsoft/qdk/pull/4441) | Prevented repeated `PostSelectZ(Zero, q)` calls from amplifying rounding error and distorting measurement probabilities in the sparse simulator. |
| 24 | [**Quantum Development Kit**](https://github.com/microsoft/qdk) | [#4442](https://github.com/microsoft/qdk/pull/4442) | Made noiseless Clifford simulations reject invalid releases of entangled qubits consistently, regardless of the measurement seed. |
| 25 | [**Quantum Development Kit**](https://github.com/microsoft/qdk) | [#4416](https://github.com/microsoft/qdk/pull/4416) | Fixed `PostSelectZ` in the Clifford simulator to map qubit IDs after `Relabel`, preventing wrong-qubit projections and false zero-probability failures. |
| 26 | [**Quantum Development Kit**](https://github.com/microsoft/qdk) | [#4415](https://github.com/microsoft/qdk/pull/4415) | Fixed a sparse simulator bug where `ApplyClassicalFunction` could flip the wrong qubit after `SWAP` or `Relabel`. |
| 27 | [**Quantum Development Kit**](https://github.com/microsoft/qdk) | [#4359](https://github.com/microsoft/qdk/pull/4359) | Prevented parser errors when a sanitized Qiskit circuit name matches a Q# keyword like `if`. Only the internal entry point gets a suffix, so the circuit keeps its original name. |
| 28 | [**Quantum Development Kit**](https://github.com/microsoft/qdk) | [#4360](https://github.com/microsoft/qdk/pull/4360) | Made `IsResourceEstimating()` return `false` on the Q# stabilizer simulator, so programs can check their execution mode without triggering an unknown intrinsic error. |
| 29 | [**Agent Lightning**](https://github.com/microsoft/agent-lightning) | [#583](https://github.com/microsoft/agent-lightning/pull/583) | Gave the local runner a clear native-Windows boundary: it now fails fast before starting workers. |
| 30 | [**Agent Lightning**](https://github.com/microsoft/agent-lightning) | [#573](https://github.com/microsoft/agent-lightning/pull/573) | Stopped requests from being dropped when model providers return missing or malformed token IDs. |
| 31 | [**ONNX Script**](https://microsoft.github.io/onnxscript/) | [#3061](https://github.com/rioyu123/onnxscript/commit/daf4fbb729fa5d14570f36726937350b15f45e8e) | Enabled constant folding for `SplitToSequence` with an omitted split input and known axis size (opset 18+), so downstream sequence indexing can simplify. |
| 32 | [**RAMPART**](https://github.com/microsoft/RAMPART) | [#179](https://github.com/microsoft/RAMPART/pull/179) | Stopped reports with identical timestamps from overwriting each other, using exclusive file creation and collision-safe filenames. |

#### <img src="https://avatars.githubusercontent.com/u/16943930?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Meta

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 33 | [**Faiss**](https://github.com/facebookresearch/faiss) | [#5610](https://github.com/facebookresearch/faiss/pull/5610) | Preserved Panorama storage when cloning `IndexIVFFlatPanorama` so the clone can search independently and return matching IDs and distances ([merged via Meta CodeSync](https://github.com/facebookresearch/faiss/commit/bc8e23c109c0c9eb71753ac2974ff83a420e638b)). |

#### <img src="https://docs.nvidia.com/apple-touch-icon.png" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;NVIDIA

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 34 | [**SkillSpector**](https://github.com/NVIDIA/SkillSpector) | [#467](https://github.com/NVIDIA/SkillSpector/pull/467) | Made recursive scans pipeable: without an output file, combined JSON goes to stdout, status and warnings to stderr. |
| 35 | [**SkillSpector**](https://github.com/NVIDIA/SkillSpector) | [#463](https://github.com/NVIDIA/SkillSpector/pull/463) | Made the Claude, Codex, and Gemini CLI providers honor model-registry overrides. Malformed entries are handled without crashing. |
| 36 | [**SkillEvaluator**](https://github.com/NVIDIA/SkillEvaluator) | [#191](https://github.com/NVIDIA/SkillEvaluator/pull/191) | Fixed embedding-catalog saves rejecting multiline skill descriptions, so line breaks and tabs now save and reload intact. |
| 37 | [**SkillEvaluator**](https://github.com/NVIDIA/SkillEvaluator) | [#129](https://github.com/NVIDIA/SkillEvaluator/pull/129) | Reported malformed or unreadable policy files with clear, path-specific CLI errors, so configuration problems are easy to locate. |
| 38 | [**SkillEvaluator**](https://github.com/NVIDIA/SkillEvaluator) | [#109](https://github.com/NVIDIA/SkillEvaluator/pull/109) | Extended link validation to CommonMark references, HTML anchors, and images, ignoring false positives in comments and code. |
| 39 | [**SkillEvaluator**](https://github.com/NVIDIA/SkillEvaluator) | [#106](https://github.com/NVIDIA/SkillEvaluator/pull/106) | Made Gitleaks checks deterministic and fail-safe on shallow histories, without weakening scheduled repo-wide audits. |
| 40 | [**SkillEvaluator**](https://github.com/NVIDIA/SkillEvaluator) | [#84](https://github.com/NVIDIA/SkillEvaluator/pull/84) | Fixed false agent-runtime failures caused by health checks matching against raw transcript text. |
| 41 | [**SkillEvaluator**](https://github.com/NVIDIA/SkillEvaluator) | [#107](https://github.com/NVIDIA/SkillEvaluator/pull/107) | Closed a gap where PEP 508 environment markers could hide unpinned packages from the dependency check. |
| 42 | [**SkillEvaluator**](https://github.com/NVIDIA/SkillEvaluator) | [#178](https://github.com/NVIDIA/SkillEvaluator/pull/178) | Replaced crashes on non-string YAML keys with readable validation errors in skill, plugin, rule, and workflow files, including nested metadata. |
| 43 | [**NeMo Run**](https://github.com/NVIDIA-NeMo/Run) | [#648](https://github.com/NVIDIA-NeMo/Run/pull/648) | Made local job status report the requested process, so a successful sibling in a job group no longer masks a failed one. |
| 44 | [**NeMo Run**](https://github.com/NVIDIA-NeMo/Run) | [#649](https://github.com/NVIDIA-NeMo/Run/pull/649) | Stopped HTML escaping from altering commands in inline and absolute-path Slurm templates, so quotes and shell operators render as written. |
| 45 | [**NeMo Run**](https://github.com/NVIDIA-NeMo/Run) | [#650](https://github.com/NVIDIA-NeMo/Run/pull/650) | Made `import_executor` honor `call=False`, returning factories uncalled instead of raising `TypeError` when they require arguments. |
| 46 | [**NeMo Run**](https://github.com/NVIDIA-NeMo/Run) | [#646](https://github.com/NVIDIA-NeMo/Run/pull/646) | Fixed `HybridPackager` packaging and cleanup when job directories, archive names, or sub-archive paths contain spaces or apostrophes. |
| 47 | [**NeMo Run**](https://github.com/NVIDIA-NeMo/Run) | [#645](https://github.com/NVIDIA-NeMo/Run/pull/645) | Fixed `GitArchivePackager` packaging and cleanup when repository or output paths contain spaces. |
| 48 | [**NeMo Run**](https://github.com/NVIDIA-NeMo/Run) | [#598](https://github.com/NVIDIA-NeMo/Run/pull/598) | Preserved Windows drive-letter and UNC paths when parsing config section suffixes, so exports and lazy loading open the intended files. |
| 49 | [**NeMo Run**](https://github.com/NVIDIA-NeMo/Run) | [#637](https://github.com/NVIDIA-NeMo/Run/pull/637) | Fixed `PatternPackager` archive creation when the output path contains spaces, with temporary files still cleaned up. |

#### <img src="https://avatars.githubusercontent.com/u/2232217?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;AWS

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 50 | [**AWS SDK for pandas**](https://github.com/aws/aws-sdk-pandas) | [#3584](https://github.com/aws/aws-sdk-pandas/pull/3584) | Fixed `read_sql_query()` failing to parse RDS Data API results when `TIME` or `DATETIME` values included fractional seconds. |
| 51 | [**Amazon Braket SDK**](https://github.com/amazon-braket/amazon-braket-sdk-python) | [#1365](https://github.com/amazon-braket/amazon-braket-sdk-python/pull/1365) | Preserved saved job results and checkpoints when serialization fails, allowing a later save to succeed. |
| 52 | [**AWS SDK for pandas**](https://github.com/aws/aws-sdk-pandas) | [#3497](https://github.com/aws/aws-sdk-pandas/pull/3497) | Preserved Athena decimal precision in Arrow-backed query results, including chunked reads, nulls and empty results. |
| 53 | [**s3transfer**](https://github.com/boto/s3transfer) | [#423](https://github.com/boto/s3transfer/pull/423) | Kept `ReadFileChunk` reads within the chunk, so negative read sizes and reads after seeking past its end no longer return data from beyond the part. |

#### <img src="https://avatars.githubusercontent.com/u/10639145?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Apple

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 54 | [**Core ML Tools**](https://github.com/apple/coremltools) | [#2849](https://github.com/apple/coremltools/pull/2849) | Rejected inverted `RangeDim` bounds at construction when the upper bound is positive, catching invalid input shapes early. |

#### <img src="https://bitcoin.org/img/icons/logo_ios.png" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Bitcoin

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 55 | [**Bitcoin Improvement Proposals**](https://github.com/bitcoin/bips) | [#2380](https://github.com/bitcoin/bips/pull/2380) | Made the BIP 360 reference script exit with status 1 after reporting test vector failures, so automated checks can detect mismatches. |

#### <img src="https://avatars.githubusercontent.com/u/314135?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Cloudflare

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 56 | [**Cloudflare Agents**](https://github.com/cloudflare/agents) | [#2326](https://github.com/cloudflare/agents/pull/2326) | Fixed method-override detection after Agent wraps methods, removing false skills warnings and restoring missing-classifier warnings. I authored the fix; a maintainer rebased it and merged it through their own pull request. |

#### <img src="https://avatars.githubusercontent.com/u/3066035?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Tesla

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 57 | [**Fixed Containers**](https://github.com/teslamotors/fixed-containers) | [#228](https://github.com/teslamotors/fixed-containers/pull/228) | Fixed a compilation error in `OptionalReference::emplace()` where a parameter shadowed an accessor, and used `std::addressof` to handle overloaded address-of operators. |
| 58 | [**Fixed Containers**](https://github.com/teslamotors/fixed-containers) | [#227](https://github.com/teslamotors/fixed-containers/pull/227) | Made empty-range insertion in `FixedList` return the original position, matching standard container semantics. |

#### <img src="https://avatars.githubusercontent.com/u/18461506?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Tencent

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 59 | [**AngelSlim**](https://github.com/Tencent/AngelSlim) | [#433](https://github.com/Tencent/AngelSlim/pull/433) | Fixed a crash on the first forward pass of converted dynamic FP8 models by computing the missing activation scale on each call. |

#### <img src="https://avatars.githubusercontent.com/u/109655068?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Xorbits

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 60 | [**Xinference**](https://github.com/xorbitsai/inference) | [#6745](https://github.com/xorbitsai/inference/pull/6745) | Fixed single-request and chunked sampling in the Transformers backend so `repetition_penalty` values between 0 and 1 boost previously seen tokens. |

#### <img src="https://avatars.githubusercontent.com/u/264091041?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;openJiuwen

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 61 | [**Agent Core**](https://github.com/openJiuwen-ai/agent-core) | [#4277](https://github.com/openJiuwen-ai/agent-core/pull/4277) | Updated `PersonalContextConfig.from_dict()` to name the provider and report its full service count and limit when a single provider exceeds the cap ([integrated via GitCode](https://github.com/openJiuwen-ai/agent-core/commit/071b19c869f4adca04c56a5ca9e8b1c63b8321a5)). |

#### <img src="https://avatars.githubusercontent.com/u/40835596?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;FLA

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 62 | [**Flash Linear Attention**](https://github.com/fla-org/flash-linear-attention) | [#2313](https://github.com/fla-org/flash-linear-attention/pull/2313) | Preserved small target gradients in Ascend `FusedLinearCrossEntropyLoss` when predicted probabilities approach 1 by subtracting the target term in FP32 before rounding to the logits dtype. |
| 63 | [**Flash Linear Attention**](https://github.com/fla-org/flash-linear-attention) | [#2296](https://github.com/fla-org/flash-linear-attention/pull/2296) | Fixed cache writeback for non-contiguous views in FLA’s `ShortConvolution.step` on the Triton backend so each decoding step sees the latest token history. |

#### <img src="https://avatars.githubusercontent.com/u/84374044?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;WeNet Community

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 64 | [**WeNet**](https://github.com/wenet-e2e/wenet) | [#2865](https://github.com/wenet-e2e/wenet/pull/2865) | Reused cached GPU memory between steps in `attention_beam_search`, cutting median search time from 744 to 497 ms in a synthetic benchmark on an RTX 4080 SUPER. |

#### <img src="https://avatars.githubusercontent.com/u/45333109?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;F5-TTS (community project)

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 65 | [**F5-TTS**](https://github.com/SWivid/F5-TTS) | [#1356](https://github.com/SWivid/F5-TTS/pull/1356) | Reused cached text embeddings across ODE steps by checking only the requested DiT cache slot when classifier-free guidance is disabled. |

#### <img src="https://raw.githubusercontent.com/liguobao/ds-harness-remote/987bcd71da8e182893d03fdae8e9f43bc54625dd/packages/app-core/assets/icon.png" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;DSH Remote (community project)

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 66 | [**DeepSeek Harness Remote**](https://github.com/liguobao/ds-harness-remote) | [#1121](https://github.com/liguobao/ds-harness-remote/pull/1121) | Fixed stale session history after reconnects by reading from the server until a fresh snapshot arrives. Offline access still uses the last saved snapshot. |
| 67 | [**DeepSeek Harness Remote**](https://github.com/liguobao/ds-harness-remote) | [#1122](https://github.com/liguobao/ds-harness-remote/pull/1122) | Prevented retries from joining a canceled history request while keeping shared reads active for callers still waiting. |

#### <img src="https://avatars.githubusercontent.com/u/111992358?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Tracel AI

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 68 | [**Burn**](https://github.com/tracel-ai/burn) | [#5494](https://github.com/tracel-ai/burn/pull/5494) | Kept extensionless Burnpack paths as given through atomic saves, overwrite protection, and store round-trips, with no silent `.bpk` fallback. |

#### <img src="https://raw.githubusercontent.com/spesmilo/electrum/397b390ddacdd891c4f7a284ee15598bde53299e/electrum/gui/icons/electrum.png" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Electrum

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 69 | [**Electrum**](https://github.com/spesmilo/electrum) | [#11341](https://github.com/spesmilo/electrum/pull/11341) | Restored Ledger device detection on Bitcoin Testnet4 by mapping Electrum’s `testnet4` network to the Ledger SDK’s test chain. |

#### <img src="https://avatars.githubusercontent.com/u/18730638?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;LAPACK

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 70 | [**LAPACK**](https://github.com/Reference-LAPACK/lapack) | [#1539](https://github.com/Reference-LAPACK/lapack/pull/1539) | Limited `IxAMAX` scans in conservative non-transposed `xLATBS` to the active band when `BIGNUM - XBND == BIGNUM`, reducing repeated scans during `xPBCON` and `xTBCON` condition estimation across all four precisions. |
| 71 | [**LAPACK**](https://github.com/Reference-LAPACK/lapack) | [#1529](https://github.com/Reference-LAPACK/lapack/pull/1529) | Added a dedicated regression-test input for the scalar case of the cosine-sine decomposition (`M=P=Q=1`) in all four precisions. |
| 72 | [**LAPACK**](https://github.com/Reference-LAPACK/lapack) | [#1524](https://github.com/Reference-LAPACK/lapack/pull/1524) | Fixed the row-major LAPACKE `trevc` wrappers so callers can request just left or right eigenvectors and pass a one-element array for the unused side. |
| 73 | [**LAPACK**](https://github.com/Reference-LAPACK/lapack) | [#1525](https://github.com/Reference-LAPACK/lapack/pull/1525) | Row-major LAPACKE `tgevc` wrappers now accept a one-element array for the unused output when computing only left or only right generalized eigenvectors of a matrix pair. |
| 74 | [**LAPACK**](https://github.com/Reference-LAPACK/lapack) | [#1523](https://github.com/Reference-LAPACK/lapack/pull/1523) | Row-major LAPACKE `trsna` wrappers now accept a leading dimension of one for unused eigenvector arrays, matching column-major behavior when estimating eigenvector separation. |
| 75 | [**LAPACK**](https://github.com/Reference-LAPACK/lapack) | [#1433](https://github.com/Reference-LAPACK/lapack/pull/1433) | Corrected zero-pivot column updates in six symmetric and Hermitian factorization routines, so factors of singular matrices reconstruct the input. |

#### <img src="https://avatars.githubusercontent.com/u/2389852?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;h5py

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 76 | [**h5py**](https://github.com/h5py/h5py) | [#2986](https://github.com/h5py/h5py/pull/2986) | Made per-dataset zero cache settings take effect and prevented errors from empty external-file and virtual-dataset prefixes. |

#### <img src="https://avatars.githubusercontent.com/u/332661?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Joblib

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 77 | [**Joblib**](https://github.com/joblib/joblib) | [#1872](https://github.com/joblib/joblib/pull/1872) | Kept reversed memory-mapped array views correct across parallel workers, including writes back to the shared file. |

#### <img src="https://github.githubassets.com/images/icons/emoji/unicode/1f529.png?v8" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Boltons

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 78 | [**Boltons**](https://github.com/mahmoud/boltons) | [#534](https://github.com/mahmoud/boltons/pull/534) | Stopped sorted statistics from reordering the original data, keeping mode results independent of earlier calculations. Reimplemented and credited by the maintainer in [#609](https://github.com/mahmoud/boltons/pull/609). |

#### <img src="https://avatars.githubusercontent.com/u/92825505?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;fsspec

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 79 | [**fsspec**](https://github.com/fsspec/filesystem_spec) | [#2196](https://github.com/fsspec/filesystem_spec/pull/2196) | Made negative start offsets in FTP `cat_file` count back from the end of the file instead of sending an invalid offset. |
| 80 | [**fsspec**](https://github.com/fsspec/filesystem_spec) | [#2197](https://github.com/fsspec/filesystem_spec/pull/2197) | Normalized protocol prefixes and leading slashes in the shared archive `ls`, so ZIP listings return the correct directory contents. |
| 81 | [**fsspec**](https://github.com/fsspec/filesystem_spec) | [#2198](https://github.com/fsspec/filesystem_spec/pull/2198) | Encoded literal GitHub filenames in content API requests, so names with `#`, `?`, or percent escapes resolve to the correct file for reads and deletes. |
| 82 | [**fsspec**](https://github.com/fsspec/filesystem_spec) | [#2127](https://github.com/fsspec/filesystem_spec/pull/2127) | Fixed `DirFileSystem` detailed listings so `glob` and `find` return relative names that read back through the same wrapper. |
| 83 | [**fsspec**](https://github.com/fsspec/filesystem_spec) | [#2221](https://github.com/fsspec/filesystem_spec/pull/2221) | Made direct FTP reads and downloads with full URLs behave like buffered reads by normalizing paths before sending commands. |

#### <img src="https://avatars.githubusercontent.com/u/289122458?s=64" width="20" height="20" align="absmiddle" alt="">&nbsp;&nbsp;Flop Labs

| No. | Project | PR | Impact |
| ---: | :------ | :-- | :----- |
| 84 | [**Technocore**](https://github.com/flop-labs/technocore-chat) | [#135](https://github.com/flop-labs/technocore-chat/pull/135) | Stopped `HEAD` requests from appending messages or burning nonces, so read-only routes stay read-only. |
| 85 | [**Technocore**](https://github.com/flop-labs/technocore-chat) | [#126](https://github.com/flop-labs/technocore-chat/pull/126) | Prevented HTTP 500 errors when the idle reaper removes room or note files during a read; permission errors still surface. |

---

### Tech & Craft

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/) [![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)](https://go.dev/) [![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)](https://www.rust-lang.org/) [![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

Tools change. The interesting part is still getting the moving pieces to fit together.

[Browse all of my pull requests](https://github.com/pulls?q=is%3Apr+author%3Arioyu123).

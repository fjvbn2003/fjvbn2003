# Youngju Kim

I install and run AI models (LLM, OCR, embedding) on customers' own servers and on Kubernetes. Before that I ran HBase at LINE.

AI 모델을 고객사 서버와 Kubernetes에 설치하고 운영합니다.

[TT Lab blog](https://ttlab.hopto.org/blog) · [LinkedIn](https://www.linkedin.com/in/%EC%98%81%EC%A3%BC-%EA%B9%80-2303b8214/) · [Email](mailto:fjvbn2003@gmail.com)

## Open source

I contribute to the projects I run at home, mainly KubeVirt, Kubeflow and CloudNativePG. The list has bug fixes and documentation fixes.

As of December 26, 2026, 66 pull requests are merged in 44 projects and 79 are open. ([search](https://github.com/search?q=is%3Apr+author%3Afjvbn2003+-user%3Afjvbn2003+-org%3Acloudbro-kube-ai+-org%3Akube-ai-dashbaord&type=pullrequests&s=created&o=desc), [how some of them came about](https://ttlab.hopto.org/blog/oss-contributions-01-seaweedfs-mini-help), in Korean)

Some of the bugs:

- KubeVirt [#19499](https://github.com/kubevirt/kubevirt/pull/19499): virt-operator made a request that always failed on every reconcile. My cluster had counted 843,995 of them.
- SeaweedFS [#12259](https://github.com/seaweedfs/seaweedfs/pull/12259): after the leader was cut off, a volume server could take almost a minute to find the new one.
- SeaweedFS [#14434](https://github.com/seaweedfs/seaweedfs/pull/14434): the `acl` setting for backups to S3 had no effect.
- Distribution [#5021](https://github.com/distribution/distribution/pull/5021): a cancelled image upload left a directory that the cleanup never removed.
- Apache HBase [#5927](https://github.com/apache/hbase/pull/5927): a repeated increment request could fail with `RowTooBigException`.

### Merged

<details><summary>Virtualization (12)</summary>

| Project | PR | Change |
|:---|:---|:---|
| KubeVirt | [#19499](https://github.com/kubevirt/kubevirt/pull/19499) | virt-operator: stop GETting a disabled webhook on every reconcile |
| KubeVirt | [#19618](https://github.com/kubevirt/kubevirt/pull/19618) | Docs: name `virtqemud` as the daemon in virt-launcher |
| KubeVirt | [#19617](https://github.com/kubevirt/kubevirt/pull/19617) | virt-handler: close launcher clients during resync |
| KubeVirt CDI | [#4319](https://github.com/kubevirt/containerized-data-importer/pull/4319) | Storage capabilities for `rancher.io/local-path` |
| KubeVirt CDI | [#4318](https://github.com/kubevirt/containerized-data-importer/pull/4318) | Explain how filesystem overhead changes PVC and image size |
| KubeVirt CDI | [#4320](https://github.com/kubevirt/containerized-data-importer/pull/4320) | Log the storage class name instead of its pointer |
| KubeVirt user-guide | [#1040](https://github.com/kubevirt/user-guide/pull/1040) | Mark `spec.running` deprecated in favor of `runStrategy` |
| KubeVirt virt-template | [#137](https://github.com/kubevirt/virt-template/pull/137) | Use `template.kubevirt.io/v1beta1` in README examples |
| kubernetes-mcp-server | [#1518](https://github.com/containers/kubernetes-mcp-server/pull/1518) | KubeVirt toolset: drop deprecated `spec.running` when setting `runStrategy` |
| KubeVirt user-guide | [#1052](https://github.com/kubevirt/user-guide/pull/1052) | Explain how the CPU model affects live migration |
| KubeVirt | [#20302](https://github.com/kubevirt/kubevirt/pull/20302) | Name the existing virtiofs gate in the discontinued feature gate message |
| KubeVirt user-guide | [#1073](https://github.com/kubevirt/user-guide/pull/1073) | Drop `virtctl` flags that no longer exist |

</details>

<details><summary>AI / ML infrastructure (25)</summary>

| Project | PR | Change |
|:---|:---|:---|
| Kubeflow Trainer | [#4334](https://github.com/kubeflow/trainer/pull/4334) | Use v2.3.0 in the installation guide |
| Kubeflow manifests | [#3662](https://github.com/kubeflow/community-distribution/pull/3662) | Docs: fix broken relative links to the release handbook and component documentation |
| KAI Scheduler | [#2532](https://github.com/kai-scheduler/KAI-Scheduler/pull/2532) | Queues: explain that an omitted limit is 0 and fix the example quotas |
| Gemini cookbook | [#1433](https://github.com/google-gemini/cookbook/pull/1433) | Live API WebSocket starter: current `realtime_input` format, flush playback on interruption |
| llm-d | [#2835](https://github.com/llm-d/llm-d/pull/2835) | Replace vLLM metric names that vLLM no longer exports |
| llm-d router | [#3681](https://github.com/llm-d/llm-d-router/pull/3681) | Make the file discovery example run as written |
| llm-d router | [#3682](https://github.com/llm-d/llm-d-router/pull/3682) | Document `prefixMatchInfoProducerName` on the prefix-cache scorer |
| LMCache | [#5814](https://github.com/LMCache/LMCache/pull/5814) | Drop `--disable-log-requests` from `vllm serve` examples |
| LMCache | [#7252](https://github.com/LMCache/LMCache/pull/7252) | Add missing spaces in `--l2-adapter` help text |
| MiniMind | [#889](https://github.com/jingyaogong/minimind/pull/889) | Pick native vs. Transformers loading by directory name |
| models.dev | [#10155](https://github.com/anomalyco/models.dev/pull/10155) | Add Upstage Solar Mini 4 |
| OpenVINO notebooks | [#3820](https://github.com/openvinotoolkit/openvino_notebooks/pull/3820) | DeepSeek-OCR and DeepSeek-VL2: parse model output with `ast.literal_eval` instead of `eval` |
| Kubeflow Spark Operator | [#3364](https://github.com/kubeflow/spark-operator/pull/3364) | Benchmarking guide: fix the Helm value path for job namespaces |
| Kubeflow SDK | [#1048](https://github.com/kubeflow/sdk/pull/1048) | Update the MLX fine-tuning notebook link |
| LMCache | [#7291](https://github.com/LMCache/LMCache/pull/7291) | Add missing spaces in log messages |
| llm-d router | [#5034](https://github.com/llm-d/llm-d-router/pull/5034) | Use vLLM's current name for the shared-storage KV connector |
| NVIDIA go-nvlib | [#129](https://github.com/NVIDIA/go-nvlib/pull/129) | nvpci: do not warn when a GPU has no `vfio-dev` directory, and fix logger formatting |
| AIBrix | [#3844](https://github.com/vllm-project/aibrix/pull/3844) | Use `--kv-events-config` in the KV event sync vLLM examples |
| llm-d | [#3257](https://github.com/llm-d/llm-d/pull/3257) | Observability: add `_total` to the NIXL counter queries |
| llm-d async | [#632](https://github.com/llm-d/llm-d-async/pull/632) | Update the link to the Async Processor Operations Guide |
| llm-d batch gateway | [#860](https://github.com/llm-d/llm-d-batch-gateway/pull/860) | Point processor references at `processor-statefulset.yaml` |
| Kubeflow manifests | [#3699](https://github.com/kubeflow/community-distribution/pull/3699) | Fix the link to the image scanning script in the README |
| Kubeflow Notebooks | [#1696](https://github.com/kubeflow/notebooks/pull/1696) | Fix relative links in the development guide |
| Kubeflow Spark Operator | [#3367](https://github.com/kubeflow/spark-operator/pull/3367) | Chart: use full values paths in the PodMonitor error message |
| LMCache | [#7293](https://github.com/LMCache/LMCache/pull/7293) | Use the full `--l1-size-gb` flag in the observability example |

</details>

<details><summary>Kubernetes, networking and registries (11)</summary>

| Project | PR | Change |
|:---|:---|:---|
| Envoy | [#48408](https://github.com/envoyproxy/envoy/pull/48408) | Explain how route and virtual host rate limits combine |
| Distribution (registry) | [#5021](https://github.com/distribution/distribution/pull/5021) | Do not write hash state when closing a cancelled upload |
| Harbor | [#24164](https://github.com/goharbor/harbor/pull/24164) | Stamp version info into the bundled Trivy adapter |
| Argo Workflows | [#17246](https://github.com/argoproj/argo-workflows/pull/17246) | Quick start: replace the MinIO Helm install with the quick-start S3 server |
| eBPF Docs | [#301](https://github.com/isovalent/ebpf-docs/pull/301) | Add newer `bpf_base_func_proto` helpers |
| Helm docs | [#2307](https://github.com/helm/helm-www/pull/2307) | `lookup` only runs for `template`, `install` and `upgrade` |
| alpine/k8s | [#99](https://github.com/alpine-docker/k8s/pull/99) | Point eksctl and jq downloads at their current repositories |
| python-multipart | [#338](https://github.com/Kludex/python-multipart/pull/338) | Docs: make the In-Depth Example return bytes |
| Keycloak (codecentric) chart | [#939](https://github.com/codecentric/helm-charts/pull/939) | keycloakx: describe proxy values as `KC_PROXY_HEADERS` and drop the `KC_PROXY` example |
| prometheus-fastapi-instrumentator | [#403](https://github.com/trallnag/prometheus-fastapi-instrumentator/pull/403) | README: use `lifespan` instead of the deprecated `on_event` |
| k8s-sidecar | [#661](https://github.com/kiwigrid/k8s-sidecar/pull/661) | Report a busy `HEALTH_PORT` instead of a missing IPv6 stack |

</details>

<details><summary>Observability, storage and IaC (18)</summary>

| Project | PR | Change |
|:---|:---|:---|
| kube-prometheus-stack | [#7384](https://github.com/prometheus-community/helm-charts/pull/7384) | Keep `container_memory_swap` from cAdvisor |
| Grafana Helm chart | [#896](https://github.com/grafana-community/helm-charts/pull/896) | Admin password is only applied on first start |
| OpenSearch docs | [#13346](https://github.com/opensearch-project/documentation-website/pull/13346) | Fix the disk watermark example in ISM error resolutions |
| SeaweedFS | [#11755](https://github.com/seaweedfs/seaweedfs/pull/11755) | `weed mini` help: `mini.options` and Docker `filer.toml` pitfalls |
| SeaweedFS | [#12259](https://github.com/seaweedfs/seaweedfs/pull/12259) | Volume server: after losing the leader, dial the leader the other masters name |
| CloudNativePG barman-cloud | [#1166](https://github.com/cloudnative-pg/plugin-barman-cloud/pull/1166) | Troubleshooting: explain the "no backup section" error |
| ClickHouse | [#126337](https://github.com/ClickHouse/ClickHouse/pull/126337) | Docs: explain what `SYSTEM STOP MERGES` does not cover |
| zstd | [#4847](https://github.com/meta/zstd/pull/4847) | man page: fix default thread counts for `-T#`, `ZSTD_NBTHREADS` and benchmark mode |
| Ansible community.general | [#12997](https://github.com/ansible-collections/community.general/pull/12997) | terraform module: use `state_file` for apply and destroy |
| Apache HBase | [#5927](https://github.com/apache/hbase/pull/5927) | Fix `RowTooBigException` on a duplicate increment RPC ([HBASE-28599](https://issues.apache.org/jira/browse/HBASE-28599)) *(2024)* |
| PX4 Autopilot | [#29271](https://github.com/PX4/PX4-Autopilot/pull/29271) | CI: upload main firmware to S3 again when no seeder runs |
| Prometheus blackbox-exporter chart | [#7707](https://github.com/prometheus-community/helm-charts/pull/7707) | Fix reloader relabelings indentation |
| OpenSearch docs | [#13585](https://github.com/opensearch-project/documentation-website/pull/13585) | Fix value name and deployment name in operator configuration |
| OpenSearch docs | [#13586](https://github.com/opensearch-project/documentation-website/pull/13586) | Fix three request examples that fail as written |
| SeaweedFS | [#13624](https://github.com/seaweedfs/seaweedfs/pull/13624) | `weed mini`: describe the auto-calculated volume size limit in the flag help |
| SeaweedFS | [#14434](https://github.com/seaweedfs/seaweedfs/pull/14434) | `filer.sync` to S3: send the configured ACL with uploads |
| kube-prometheus-stack | [#7708](https://github.com/prometheus-community/helm-charts/pull/7708) | Fix a typo in the kube-scheduler resource relabelings |
| MAVSDK | [#3269](https://github.com/mavlink/MAVSDK/pull/3269) | Docs: message logging is enabled with `MAVSDK_MESSAGE_DEBUGGING` |

</details>

<details><summary>Open pull requests (79)</summary>

- Virtualization: KubeVirt [#19530](https://github.com/kubevirt/kubevirt/pull/19530) [#19889](https://github.com/kubevirt/kubevirt/pull/19889), KubeVirt CDI [#4385](https://github.com/kubevirt/containerized-data-importer/pull/4385), KubeVirt user-guide [#1045](https://github.com/kubevirt/user-guide/pull/1045) [#1051](https://github.com/kubevirt/user-guide/pull/1051) [#1072](https://github.com/kubevirt/user-guide/pull/1072), KubeVirt website [#1054](https://github.com/kubevirt/kubevirt.github.io/pull/1054) [#1063](https://github.com/kubevirt/kubevirt.github.io/pull/1063), macvtap-cni [#160](https://github.com/kubevirt/macvtap-cni/pull/160), NVIDIA kubevirt-gpu-device-plugin [#222](https://github.com/NVIDIA/kubevirt-gpu-device-plugin/pull/222), KubeVirt HCO [#4813](https://github.com/kubevirt/hyperconverged-cluster-operator/pull/4813)
- GPU and AI infrastructure: Kubeflow Trainer [#4356](https://github.com/kubeflow/trainer/pull/4356), NVIDIA GPU Operator [#3086](https://github.com/NVIDIA/gpu-operator/pull/3086), NVIDIA k8s-device-plugin [#2104](https://github.com/NVIDIA/k8s-device-plugin/pull/2104), NVIDIA cloud-native-docs [#524](https://github.com/NVIDIA/cloud-native-docs/pull/524), DCGM Exporter [#760](https://github.com/NVIDIA/dcgm-exporter/pull/760), Dynamo [#17386](https://github.com/ai-dynamo/dynamo/pull/17386) [#19696](https://github.com/ai-dynamo/dynamo/pull/19696) [#20321](https://github.com/ai-dynamo/dynamo/pull/20321) [#20328](https://github.com/ai-dynamo/dynamo/pull/20328) [#20330](https://github.com/ai-dynamo/dynamo/pull/20330), AIPerf [#1804](https://github.com/ai-dynamo/aiperf/pull/1804), LMCache [#7295](https://github.com/LMCache/LMCache/pull/7295) [#7755](https://github.com/LMCache/LMCache/pull/7755) [#7756](https://github.com/LMCache/LMCache/pull/7756), KServe [#6953](https://github.com/kserve/kserve/pull/6953) [#6954](https://github.com/kserve/kserve/pull/6954) [#6955](https://github.com/kserve/kserve/pull/6955), lm-evaluation-harness [#4998](https://github.com/EleutherAI/lm-evaluation-harness/pull/4998) [#4999](https://github.com/EleutherAI/lm-evaluation-harness/pull/4999), SGLang [#56365](https://github.com/sgl-project/sglang/pull/56365) [#56366](https://github.com/sgl-project/sglang/pull/56366) [#57073](https://github.com/sgl-project/sglang/pull/57073), vLLM production-stack [#1147](https://github.com/vllm-project/production-stack/pull/1147) [#1148](https://github.com/vllm-project/production-stack/pull/1148) [#1265](https://github.com/vllm-project/production-stack/pull/1265), Ollama [#20243](https://github.com/ollama/ollama/pull/20243), CoreWeave tensorizer [#211](https://github.com/coreweave/tensorizer/pull/211), NeMo [#16396](https://github.com/NVIDIA-NeMo/Speech/pull/16396), llm-d payload processor [#366](https://github.com/llm-d/llm-d-inference-payload-processor/pull/366)
- Databases and storage: Valkey [#6190](https://github.com/valkey-io/valkey/pull/6190), Patroni [#3893](https://github.com/patroni/patroni/pull/3893), CloudNativePG barman-cloud [#1164](https://github.com/cloudnative-pg/plugin-barman-cloud/pull/1164), RocksDB [#15418](https://github.com/meta/rocksdb/pull/15418), OpenSearch K8s Operator [#1688](https://github.com/opensearch-project/opensearch-k8s-operator/pull/1688), rqlite [#3167](https://github.com/rqlite/rqlite/pull/3167), litecli [#288](https://github.com/dbcli/litecli/pull/288), pgspecial [#171](https://github.com/dbcli/pgspecial/pull/171) [#172](https://github.com/dbcli/pgspecial/pull/172)
- Kubernetes, networking and security: k9s [#4298](https://github.com/derailed/k9s/pull/4298) [#4462](https://github.com/derailed/k9s/pull/4462), MetalLB [#3213](https://github.com/metallb/metallb/pull/3213) [#3214](https://github.com/metallb/metallb/pull/3214), Gatekeeper [#4966](https://github.com/open-policy-agent/gatekeeper/pull/4966), Trivy [#11877](https://github.com/aquasecurity/trivy/pull/11877), CycloneDX gomod [#814](https://github.com/CycloneDX/cyclonedx-gomod/pull/814), Harbor Helm [#2423](https://github.com/goharbor/harbor-helm/pull/2423), kube-vip [#1961](https://github.com/kube-vip/kube-vip/pull/1961), podman-compose [#1585](https://github.com/containers/podman-compose/pull/1585), alpine/k8s [#100](https://github.com/alpine-docker/k8s/pull/100)
- Observability and IaC: kube-prometheus-stack [#7714](https://github.com/prometheus-community/helm-charts/pull/7714) [#7715](https://github.com/prometheus-community/helm-charts/pull/7715), postgres_exporter [#1504](https://github.com/prometheus-community/postgres_exporter/pull/1504), Grafana Tempo chart [#898](https://github.com/grafana-community/helm-charts/pull/898), Ansible docs [#4077](https://github.com/ansible/ansible-documentation/pull/4077) [#4078](https://github.com/ansible/ansible-documentation/pull/4078), Terraform local provider [#533](https://github.com/hashicorp/terraform-provider-local/pull/533)
- AI frameworks and apps: DeepSeek-OCR-2 [#61](https://github.com/deepseek-ai/DeepSeek-OCR-2/pull/61), Baseten truss-examples [#594](https://github.com/basetenlabs/truss-examples/pull/594), LlamaIndex [#23548](https://github.com/run-llama/llama_index/pull/23548), LobeHub [#21026](https://github.com/lobehub/lobehub/pull/21026), Hermes Agent [#140057](https://github.com/NousResearch/hermes-agent/pull/140057) [#174104](https://github.com/NousResearch/hermes-agent/pull/174104), catwalk [#676](https://github.com/charmbracelet/catwalk/pull/676), gptel [#1578](https://github.com/karthink/gptel/pull/1578), MediaPipe [#6381](https://github.com/google-ai-edge/mediapipe/pull/6381)
- Python web and robotics: PX4 Autopilot [#29291](https://github.com/PX4/PX4-Autopilot/pull/29291) [#30317](https://github.com/PX4/PX4-Autopilot/pull/30317), MuJoCo [#4098](https://github.com/google-deepmind/mujoco/pull/4098)

</details>

I use Claude Code as a coding assistant and say so in each pull request as the project's AI policy asks.

## Duet

Small command-line tools for people who have two servers, Podman or Docker, and no Kubernetes. A person decides when to switch. Each tool documents which writes can be lost, and its repository has the test logs.

This is the case they are for, shown with one server taking writes:

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="img/two-servers-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="img/two-servers-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="img/two-servers-dark.svg">
  <img src="img/two-servers-light.svg" alt="Three steps. The app writes to server A and B copies it. The link breaks: A accepts order 2 and B still has order 1. A person stops A and lets B take writes. Order 2 is still only on A.">
</picture>

| Tool | For | What it does |
|:---|:---|:---|
| [pgduet](https://github.com/fjvbn2003/pgduet) | PostgreSQL 16 | Both nodes take writes, logical replication in both directions |
| [mariaduet](https://github.com/fjvbn2003/mariaduet) | MariaDB 11.8 | Both nodes take writes, or one at a time behind a load balancer |
| [valkeyduet](https://github.com/fjvbn2003/valkeyduet) | Valkey 9.2 | Primary and replica, switched by hand |
| [clickduet](https://github.com/fjvbn2003/clickduet) | ClickHouse 26.8 | Replicated tables, one Keeper that votes and one that follows |
| [etcdduet](https://github.com/fjvbn2003/etcdduet) | etcd 3.7 | One voter and one learner, can grow to three voters later |
| [weedduet](https://github.com/fjvbn2003/weedduet) | SeaweedFS 3.85 | Two separate clusters kept in sync by `filer.sync` |
| [sqliteduet](https://github.com/fjvbn2003/sqliteduet) | SQLite | Online backups from one server to the other |
| [couchduet](https://github.com/fjvbn2003/couchduet) | CouchDB | Reviewed one-way copy that keeps revision IDs |
| [natsduet](https://github.com/fjvbn2003/natsduet) | NATS JetStream | Resumes a stream copy at the first missing message |
| [s3duet](https://github.com/fjvbn2003/s3duet) | S3-compatible storage | Adds missing objects and never overwrites one |
| [ociduet](https://github.com/fjvbn2003/ociduet) | OCI registry | Copies an image by digest and checks every layer |
| [gitduet](https://github.com/fjvbn2003/gitduet) | Git | Pulls branches without passing on deletions or force-pushes |

The first six have a v0.1.0 release. [duet-lab](https://github.com/fjvbn2003/duet-lab) replays a cut link between two nodes and shows what each side reads. You can [try it in a browser](https://fjvbn2003.github.io/duet-lab/).

## Home lab

Eight machines at home run one Kubernetes 1.34 cluster. It serves [TT Lab](https://ttlab.hopto.org), my table tennis site with tournaments, rankings and a scoreboard that follows the ball with a phone camera.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="img/home-lab-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="img/home-lab-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="img/home-lab-dark.svg">
  <img src="img/home-lab-light.svg" alt="A phone browser sends camera frames to the TT Lab web servers on nuc1 and nuc2. They pass them to ball tracking on omen and return the score. A pushed change goes from Gitea to Jenkins, Harbor, Argo CD and the web servers.">
</picture>

| Nodes | CPU and memory, each | GPU | Used for |
|:---|:---|:---|:---|
| cubi01, 02, 03 | 4 vCPU, 15 GiB | | Control plane |
| nuc1, nuc2 | 22 vCPU, 30 GiB | RTX 4070 Laptop | Web, database, Git, registry, CI, language models |
| omen | 24 vCPU, 61 GiB | RTX 3090 | Ball tracking and scoring, database |
| loq | 16 vCPU, 14 GiB | RTX 4060 Laptop | Model training and experiments |
| dell | 16 vCPU, 22 GiB | RTX 3060 Laptop | KubeVirt VMs with GPU passthrough |

It runs Cilium, MetalLB, Argo CD, Jenkins, Gitea, Harbor, Keycloak, CloudNativePG, KubeVirt, Kubeflow, Istio, Airflow, Prometheus and Grafana. When it breaks, I write that up on the [blog](https://ttlab.hopto.org/blog).

## Work

**Upstage**, AI DevOps engineer, since November 2024. I have delivered LLM, OCR and early-warning products to more than ten projects in finance, manufacturing, education and the public sector. I write the Helm charts for model serving, split GPUs with NVIDIA MIG, connect SSO and LDAP, set up monitoring and run load tests. I also operated a multi-cloud GPU cluster for an education platform.

**LINE**, software engineer and DBA, November 2021 to November 2024. I led an open-source migration of HBase, from building the clusters to checking the data, and built [HitBaseHandler](https://techblog.lycorp.co.jp/ko/develop-hitbasehandler-to-manage-apache-hbase-cluster), a Django tool that manages them. There is also a [video about the job](https://www.youtube.com/watch?v=30_QyLSZbzY) in Korean.

I also work on [k13d](https://github.com/cloudbro-kube-ai/k13d), a Kubernetes dashboard that takes questions in plain language ([docs](https://cloudbro-kube-ai.github.io/k13d/latest/)).

## Certifications and awards

- [Kubestronaut](https://www.credly.com/badges/81902074-cc4f-4046-b614-2dbcf9783c53/public_url) (CKA, CKAD, CKS, KCNA, KCSA), 2025
- 정보처리기사, 2021
- 빅데이터분석기사, 2023
- 고양시 메이커톤 대상, 2018
- Naver Clova AI-Rush 4th, 2021
- KLUE 뉴스 토픽 분류 AI 경진대회 27/256

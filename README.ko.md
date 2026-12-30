# 김영주

[English](README.md) | 한국어

AI 모델(LLM, OCR, 임베딩)을 고객사 서버와 Kubernetes에 설치하고 운영합니다. 그 전에는 LINE에서 HBase를 운영했습니다.

[TT Lab 블로그](https://ttlab.hopto.org/blog) · [LinkedIn](https://www.linkedin.com/in/%EC%98%81%EC%A3%BC-%EA%B9%80-2303b8214/) · [이메일](mailto:fjvbn2003@gmail.com)

## 오픈소스

집에서 직접 쓰는 프로젝트에 기여합니다. KubeVirt, Kubeflow, CloudNativePG가 중심이고 버그 수정과 문서 수정이 함께 있습니다.

2026년 12월 30일 기준으로 46개 프로젝트에 PR 68건이 병합됐습니다. ([검색](https://github.com/search?q=is%3Apr+is%3Amerged+author%3Afjvbn2003+-user%3Afjvbn2003+-org%3Acloudbro-kube-ai+-org%3Akube-ai-dashbaord&type=pullrequests&s=created&o=desc), [기여하게 된 과정](https://ttlab.hopto.org/blog/oss-contributions-01-seaweedfs-mini-help))

고친 버그 가운데 몇 가지입니다.

- KubeVirt [#19499](https://github.com/kubevirt/kubevirt/pull/19499): virt-operator가 조정할 때마다 항상 실패하는 요청을 보냈습니다. 제 클러스터에는 843,995번 기록돼 있었습니다.
- SeaweedFS [#12259](https://github.com/seaweedfs/seaweedfs/pull/12259): 리더와 연결이 끊기면 볼륨 서버가 새 리더를 찾는 데 1분 가까이 걸렸습니다.
- SeaweedFS [#14434](https://github.com/seaweedfs/seaweedfs/pull/14434): S3 백업의 `acl` 설정이 적용되지 않았습니다.
- redis_exporter [#1254](https://github.com/oliver006/redis_exporter/pull/1254): `--check-keys`에 없는 DB가 하나 있으면 다른 DB의 지표까지 모두 사라졌습니다.
- Distribution [#5021](https://github.com/distribution/distribution/pull/5021): 이미지 업로드를 취소하면 정리되지 않는 폴더가 남았습니다.
- Apache HBase [#5927](https://github.com/apache/hbase/pull/5927): 같은 increment 요청을 다시 보내면 `RowTooBigException`이 날 수 있었습니다.

### 병합된 PR

<details><summary>가상화 (12)</summary>

| 프로젝트 | PR | 내용 |
|:---|:---|:---|
| KubeVirt | [#19499](https://github.com/kubevirt/kubevirt/pull/19499) | virt-operator: 꺼 둔 웹훅을 조정할 때마다 조회하던 것 중단 |
| KubeVirt | [#19618](https://github.com/kubevirt/kubevirt/pull/19618) | 문서: virt-launcher 의 데몬 이름을 `virtqemud` 로 수정 |
| KubeVirt | [#19617](https://github.com/kubevirt/kubevirt/pull/19617) | virt-handler: 재동기화할 때 launcher 연결을 닫음 |
| KubeVirt CDI | [#4319](https://github.com/kubevirt/containerized-data-importer/pull/4319) | `rancher.io/local-path` 의 스토리지 기능 추가 |
| KubeVirt CDI | [#4318](https://github.com/kubevirt/containerized-data-importer/pull/4318) | 파일시스템 여유분이 PVC 와 이미지 크기에 주는 영향 설명 |
| KubeVirt CDI | [#4320](https://github.com/kubevirt/containerized-data-importer/pull/4320) | 로그에 포인터 대신 스토리지 클래스 이름 기록 |
| KubeVirt user-guide | [#1040](https://github.com/kubevirt/user-guide/pull/1040) | `spec.running` 사용 중단 표시, `runStrategy` 안내 |
| KubeVirt virt-template | [#137](https://github.com/kubevirt/virt-template/pull/137) | README 예제를 `template.kubevirt.io/v1beta1` 로 변경 |
| kubernetes-mcp-server | [#1518](https://github.com/containers/kubernetes-mcp-server/pull/1518) | KubeVirt 도구: `runStrategy` 를 설정할 때 `spec.running` 제거 |
| KubeVirt user-guide | [#1052](https://github.com/kubevirt/user-guide/pull/1052) | CPU 모델이 라이브 마이그레이션에 주는 영향 설명 |
| KubeVirt | [#20302](https://github.com/kubevirt/kubevirt/pull/20302) | 사용 중단 안내에 실제로 있는 virtiofs 게이트 이름 표시 |
| KubeVirt user-guide | [#1073](https://github.com/kubevirt/user-guide/pull/1073) | 없어진 `virtctl` 옵션 삭제 |

</details>

<details><summary>AI/ML 인프라 (25)</summary>

| 프로젝트 | PR | 내용 |
|:---|:---|:---|
| Kubeflow Trainer | [#4334](https://github.com/kubeflow/trainer/pull/4334) | 설치 안내를 v2.3.0 으로 변경 |
| Kubeflow manifests | [#3662](https://github.com/kubeflow/community-distribution/pull/3662) | 문서: 릴리스 안내와 구성 요소 문서의 깨진 링크 수정 |
| KAI Scheduler | [#2532](https://github.com/kai-scheduler/KAI-Scheduler/pull/2532) | 큐: 한도를 생략하면 0 이라는 점 설명, 예제 할당량 수정 |
| Gemini cookbook | [#1433](https://github.com/google-gemini/cookbook/pull/1433) | Live API 예제: 현재 `realtime_input` 형식 사용, 끼어들면 재생 버퍼 비움 |
| llm-d | [#2835](https://github.com/llm-d/llm-d/pull/2835) | vLLM 에서 없어진 지표 이름 교체 |
| llm-d router | [#3681](https://github.com/llm-d/llm-d-router/pull/3681) | 파일 탐색 예제가 그대로 실행되게 수정 |
| llm-d router | [#3682](https://github.com/llm-d/llm-d-router/pull/3682) | prefix-cache scorer 의 `prefixMatchInfoProducerName` 문서화 |
| LMCache | [#5814](https://github.com/LMCache/LMCache/pull/5814) | `vllm serve` 예제에서 `--disable-log-requests` 삭제 |
| LMCache | [#7252](https://github.com/LMCache/LMCache/pull/7252) | `--l2-adapter` 도움말의 빠진 공백 추가 |
| MiniMind | [#889](https://github.com/jingyaogong/minimind/pull/889) | 폴더 이름으로 불러오는 방식 선택 |
| models.dev | [#10155](https://github.com/anomalyco/models.dev/pull/10155) | Upstage Solar Mini 4 추가 |
| OpenVINO notebooks | [#3820](https://github.com/openvinotoolkit/openvino_notebooks/pull/3820) | 모델 출력을 `eval` 대신 `ast.literal_eval` 로 해석 |
| Kubeflow Spark Operator | [#3364](https://github.com/kubeflow/spark-operator/pull/3364) | 벤치마크 안내: 작업 네임스페이스의 Helm 값 경로 수정 |
| Kubeflow SDK | [#1048](https://github.com/kubeflow/sdk/pull/1048) | MLX 파인튜닝 노트북 링크 수정 |
| LMCache | [#7291](https://github.com/LMCache/LMCache/pull/7291) | 로그 문구의 빠진 공백 추가 |
| llm-d router | [#5034](https://github.com/llm-d/llm-d-router/pull/5034) | shared-storage KV 커넥터를 vLLM 의 현재 이름으로 변경 |
| NVIDIA go-nvlib | [#129](https://github.com/NVIDIA/go-nvlib/pull/129) | `vfio-dev` 폴더가 없는 GPU 에 경고하지 않음, 로그 형식 수정 |
| AIBrix | [#3844](https://github.com/vllm-project/aibrix/pull/3844) | KV 이벤트 예제에 `--kv-events-config` 사용 |
| llm-d | [#3257](https://github.com/llm-d/llm-d/pull/3257) | NIXL 카운터 쿼리에 `_total` 추가 |
| llm-d async | [#632](https://github.com/llm-d/llm-d-async/pull/632) | 운영 안내 링크 수정 |
| llm-d batch gateway | [#860](https://github.com/llm-d/llm-d-batch-gateway/pull/860) | processor 참조를 `processor-statefulset.yaml` 로 수정 |
| Kubeflow manifests | [#3699](https://github.com/kubeflow/community-distribution/pull/3699) | README 의 이미지 검사 스크립트 링크 수정 |
| Kubeflow Notebooks | [#1696](https://github.com/kubeflow/notebooks/pull/1696) | 개발 안내의 상대 링크 수정 |
| Kubeflow Spark Operator | [#3367](https://github.com/kubeflow/spark-operator/pull/3367) | 차트: PodMonitor 오류 문구에 전체 값 경로 표시 |
| LMCache | [#7293](https://github.com/LMCache/LMCache/pull/7293) | 관측 예제에 `--l1-size-gb` 전체 이름 사용 |

</details>

<details><summary>Kubernetes, 네트워크, 레지스트리 (11)</summary>

| 프로젝트 | PR | 내용 |
|:---|:---|:---|
| Envoy | [#48408](https://github.com/envoyproxy/envoy/pull/48408) | 라우트와 가상 호스트의 속도 제한이 합쳐지는 방식 설명 |
| Distribution (registry) | [#5021](https://github.com/distribution/distribution/pull/5021) | 취소한 업로드를 닫을 때 해시 상태를 쓰지 않음 |
| Harbor | [#24164](https://github.com/goharbor/harbor/pull/24164) | 포함된 Trivy 어댑터에 버전 정보 기록 |
| Argo Workflows | [#17246](https://github.com/argoproj/argo-workflows/pull/17246) | 빠른 시작: MinIO Helm 설치를 기본 S3 서버로 교체 |
| eBPF Docs | [#301](https://github.com/isovalent/ebpf-docs/pull/301) | 새 `bpf_base_func_proto` 헬퍼 추가 |
| Helm docs | [#2307](https://github.com/helm/helm-www/pull/2307) | `lookup` 은 `template`, `install`, `upgrade` 에서만 동작함을 설명 |
| alpine/k8s | [#99](https://github.com/alpine-docker/k8s/pull/99) | eksctl 과 jq 다운로드 주소를 현재 저장소로 변경 |
| python-multipart | [#338](https://github.com/Kludex/python-multipart/pull/338) | 문서: 상세 예제가 바이트를 돌려주게 수정 |
| Keycloak (codecentric) chart | [#939](https://github.com/codecentric/helm-charts/pull/939) | keycloakx: 프록시 값을 `KC_PROXY_HEADERS` 로 설명, `KC_PROXY` 예제 삭제 |
| prometheus-fastapi-instrumentator | [#403](https://github.com/trallnag/prometheus-fastapi-instrumentator/pull/403) | README: 사용 중단된 `on_event` 대신 `lifespan` 사용 |
| k8s-sidecar | [#661](https://github.com/kiwigrid/k8s-sidecar/pull/661) | IPv6 문제가 아니라 `HEALTH_PORT` 가 사용 중이라고 안내 |

</details>

<details><summary>모니터링, 스토리지, IaC (20)</summary>

| 프로젝트 | PR | 내용 |
|:---|:---|:---|
| kube-prometheus-stack | [#7384](https://github.com/prometheus-community/helm-charts/pull/7384) | cAdvisor 의 `container_memory_swap` 유지 |
| Grafana Helm chart | [#896](https://github.com/grafana-community/helm-charts/pull/896) | 관리자 비밀번호는 처음 시작할 때만 적용됨을 설명 |
| OpenSearch docs | [#13346](https://github.com/opensearch-project/documentation-website/pull/13346) | ISM 오류 해결 문서의 디스크 임계값 예제 수정 |
| SeaweedFS | [#11755](https://github.com/seaweedfs/seaweedfs/pull/11755) | `weed mini` 도움말: `mini.options` 와 Docker `filer.toml` 주의점 |
| SeaweedFS | [#12259](https://github.com/seaweedfs/seaweedfs/pull/12259) | 볼륨 서버: 리더를 잃으면 다른 마스터가 알려 준 리더에 연결 |
| CloudNativePG barman-cloud | [#1166](https://github.com/cloudnative-pg/plugin-barman-cloud/pull/1166) | 「no backup section」 오류 설명 |
| ClickHouse | [#126337](https://github.com/ClickHouse/ClickHouse/pull/126337) | 문서: `SYSTEM STOP MERGES` 가 막지 않는 작업 설명 |
| zstd | [#4847](https://github.com/meta/zstd/pull/4847) | man 페이지: `-T#`, `ZSTD_NBTHREADS`, 벤치마크의 기본 스레드 수 수정 |
| Ansible community.general | [#12997](https://github.com/ansible-collections/community.general/pull/12997) | terraform 모듈: apply 와 destroy 에도 `state_file` 사용 |
| Apache HBase | [#5927](https://github.com/apache/hbase/pull/5927) | 같은 increment 요청을 다시 보내면 나는 `RowTooBigException` 수정 ([HBASE-28599](https://issues.apache.org/jira/browse/HBASE-28599)) *(2024)* |
| PX4 Autopilot | [#29271](https://github.com/PX4/PX4-Autopilot/pull/29271) | CI: 시더가 없을 때 main 펌웨어를 S3 에 다시 업로드 |
| Prometheus blackbox-exporter chart | [#7707](https://github.com/prometheus-community/helm-charts/pull/7707) | reloader relabelings 들여쓰기 수정 |
| OpenSearch docs | [#13585](https://github.com/opensearch-project/documentation-website/pull/13585) | 오퍼레이터 설정의 값 이름과 디플로이먼트 이름 수정 |
| OpenSearch docs | [#13586](https://github.com/opensearch-project/documentation-website/pull/13586) | 그대로 실행하면 실패하는 요청 예제 세 개 수정 |
| SeaweedFS | [#13624](https://github.com/seaweedfs/seaweedfs/pull/13624) | `weed mini`: 자동으로 계산하는 볼륨 크기 한도 설명 |
| SeaweedFS | [#14434](https://github.com/seaweedfs/seaweedfs/pull/14434) | S3 로 보내는 `filer.sync`: 설정한 ACL 을 함께 전송 |
| Patroni | [#3893](https://github.com/patroni/patroni/pull/3893) | `patroni_wale_restore`: 백업 시작 LSN 의 끝자리 유지 |
| redis_exporter | [#1254](https://github.com/oliver006/redis_exporter/pull/1254) | DB 하나를 선택할 수 없어도 `--check-keys` 결과 유지 |
| kube-prometheus-stack | [#7708](https://github.com/prometheus-community/helm-charts/pull/7708) | kube-scheduler relabelings 오타 수정 |
| MAVSDK | [#3269](https://github.com/mavlink/MAVSDK/pull/3269) | 문서: 메시지 로그는 `MAVSDK_MESSAGE_DEBUGGING` 으로 켬 |

</details>

코딩에 Claude Code를 쓰고, 프로젝트의 AI 정책에 맞춰 PR마다 밝힙니다.

## Duet

서버가 두 대뿐이고 Podman이나 Docker는 있지만 Kubernetes는 없는 곳을 위한 명령줄 도구입니다. 전환은 사람이 결정합니다. 어떤 쓰기가 유실될 수 있는지 문서에 적었고, 시험 기록은 각 저장소에 있습니다.

한쪽 서버만 쓰기를 받을 때 다음과 같은 상황에 씁니다.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="img/two-servers-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="img/two-servers-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="img/two-servers-dark.svg">
  <img src="img/two-servers-light.svg" alt="세 단계 그림. 앱이 A 서버에 쓰고 B가 복제한다. 연결이 끊기면 A는 주문 2를 받고 B에는 주문 1만 있다. 사람이 A를 멈추고 B가 쓰기를 받게 한다. 주문 2는 A에만 남아 있다.">
</picture>

| 도구 | 대상 | 하는 일 |
|:---|:---|:---|
| [pgduet](https://github.com/fjvbn2003/pgduet) | PostgreSQL 16 | 두 노드 모두 쓰기, 양방향 논리 복제 |
| [mariaduet](https://github.com/fjvbn2003/mariaduet) | MariaDB 11.8 | 두 노드 모두 쓰기, 또는 로드 밸런서 뒤에서 한쪽만 |
| [valkeyduet](https://github.com/fjvbn2003/valkeyduet) | Valkey 9.2 | 주 서버와 복제본, 손으로 전환 |
| [clickduet](https://github.com/fjvbn2003/clickduet) | ClickHouse 26.8 | 복제 테이블, 투표하는 Keeper 하나와 따라가는 Keeper 하나 |
| [etcdduet](https://github.com/fjvbn2003/etcdduet) | etcd 3.7 | 투표 노드 하나와 학습 노드 하나, 나중에 세 노드로 확장 |
| [weedduet](https://github.com/fjvbn2003/weedduet) | SeaweedFS 3.85 | 독립 클러스터 둘을 `filer.sync`로 동기화 |
| [sqliteduet](https://github.com/fjvbn2003/sqliteduet) | SQLite | 실행 중인 DB를 다른 서버로 백업 |
| [couchduet](https://github.com/fjvbn2003/couchduet) | CouchDB | 확인한 뒤 한 방향으로 복사, 리비전 ID 유지 |
| [natsduet](https://github.com/fjvbn2003/natsduet) | NATS JetStream | 빠진 메시지부터 스트림 복사 재개 |
| [s3duet](https://github.com/fjvbn2003/s3duet) | S3 호환 스토리지 | 빠진 객체만 추가, 덮어쓰지 않음 |
| [ociduet](https://github.com/fjvbn2003/ociduet) | OCI 레지스트리 | 다이제스트로 이미지를 복사하고 레이어마다 확인 |
| [gitduet](https://github.com/fjvbn2003/gitduet) | Git | 브랜치를 가져오되 삭제와 강제 푸시는 넘기지 않음 |

위의 여섯 개는 v0.1.0을 릴리스했습니다. [duet-lab](https://github.com/fjvbn2003/duet-lab)에서는 두 노드의 연결이 끊긴 상황을 재현하고 각 노드가 무엇을 읽는지 볼 수 있습니다. [브라우저에서 바로 실행](https://fjvbn2003.github.io/duet-lab/)할 수도 있습니다.

## 홈랩

집에 있는 컴퓨터 여덟 대로 Kubernetes 1.34 클러스터 하나를 운영합니다. 탁구 사이트 [TT Lab](https://ttlab.hopto.org)이 여기서 돌아갑니다. 대회, 랭킹, 그리고 휴대폰 카메라로 공을 따라가는 점수판이 있습니다.

<picture>
  <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="img/home-lab-phone-dark.svg">
  <source media="(max-width: 600px)" srcset="img/home-lab-phone-light.svg">
  <source media="(prefers-color-scheme: dark)" srcset="img/home-lab-dark.svg">
  <img src="img/home-lab-light.svg" alt="휴대폰 브라우저가 카메라 화면을 nuc1과 nuc2의 웹 서버로 보내고, omen에서 공을 추적해 점수를 돌려준다. 푸시한 변경은 Gitea, Jenkins, Harbor, Argo CD를 거쳐 웹 서버에 반영된다.">
</picture>

| 노드 | CPU와 메모리(대당) | GPU | 용도 |
|:---|:---|:---|:---|
| cubi01, 02, 03 | 4 vCPU, 15 GiB | | 컨트롤 플레인 |
| nuc1, nuc2 | 22 vCPU, 30 GiB | RTX 4070 Laptop | 웹, DB, Git, 레지스트리, CI, 언어 모델 |
| omen | 24 vCPU, 61 GiB | RTX 3090 | 공 추적과 점수 판정, DB |
| loq | 16 vCPU, 14 GiB | RTX 4060 Laptop | 모델 학습과 실험 |
| dell | 16 vCPU, 22 GiB | RTX 3060 Laptop | GPU를 직접 쓰는 KubeVirt VM |

Cilium, MetalLB, Argo CD, Jenkins, Gitea, Harbor, Keycloak, CloudNativePG, KubeVirt, Kubeflow, Istio, Airflow, Prometheus, Grafana를 씁니다. 고장이 나면 [블로그](https://ttlab.hopto.org/blog)에 정리합니다.

## 경력

**Upstage**, AI DevOps 엔지니어, 2024년 11월부터. 금융, 제조, 교육, 공공 분야의 프로젝트 열 곳 이상에 LLM, OCR, 조기 경보 제품을 구축했습니다. 모델 서빙용 Helm 차트를 만들고, NVIDIA MIG로 GPU를 나누고, SSO와 LDAP을 연동하고, 모니터링과 부하 시험을 맡습니다. 교육 플랫폼의 멀티 클라우드 GPU 클러스터도 운영했습니다.

**LINE**, 소프트웨어 엔지니어 겸 DBA, 2021년 11월~2024년 11월. HBase를 오픈소스 버전으로 옮기는 일을 클러스터 구축부터 데이터 검증까지 이끌었고, 클러스터를 관리하는 Django 도구 [HitBaseHandler](https://techblog.lycorp.co.jp/ko/develop-hitbasehandler-to-manage-apache-hbase-cluster)를 만들었습니다. [직무 소개 영상](https://www.youtube.com/watch?v=30_QyLSZbzY)도 있습니다.

자연어로 질문할 수 있는 Kubernetes 대시보드 [k13d](https://github.com/cloudbro-kube-ai/k13d)도 함께 만들고 있습니다([문서](https://cloudbro-kube-ai.github.io/k13d/latest/)).

## 자격증과 수상

- [Kubestronaut](https://www.credly.com/badges/81902074-cc4f-4046-b614-2dbcf9783c53/public_url) (CKA, CKAD, CKS, KCNA, KCSA), 2025
- 정보처리기사, 2021
- 빅데이터분석기사, 2023
- 고양시 메이커톤 대상, 2018
- 네이버 Clova AI-Rush 4위, 2021
- KLUE 뉴스 토픽 분류 AI 경진대회 27/256


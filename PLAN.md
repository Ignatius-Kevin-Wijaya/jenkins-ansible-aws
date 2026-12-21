# Project D: Jenkins on Ansible-managed EC2

> File kerja pribadi, tidak ikut ke git (`.gitignore`).
> Sumber: `C:\Projects\roadmap\plans\devops-sre-portfolio-plan.md` §9 (v3.2), plus §13, §16.
> Dibuat 21 Des 2026.

| | |
|---|---|
| **Repo** | `Ignatius-Kevin-Wijaya/jenkins-ansible-aws` (public, `main`) |
| **Jendela** | 4 Jan – 1 Feb 2027 · 4 weekend: 9-10, 16-17, 23-24, 30-31 Jan |
| **Biaya** | ≈ $0.12/jam saat nyala · total ≈ $5-15, dari credits |
| **Batas** | Magang selesai 2 Feb 2027 |
| **Status 21 Des** | Repo baru berisi `README.md`, `LICENSE`, `.gitignore` (template Terraform) |

**Tanda di file ini**

| Tanda | Arti |
|---|---|
| ✅ | Sudah dicek di docs resmi (link di §16) |
| 🔎 | Cek saat build |
| ❓ | Keputusan terbuka, default sudah ditulis |

---

## Daftar isi

1. [Kenapa project ini](#1-kenapa-project-ini)
2. [Arsitektur](#2-arsitektur)
3. [Alur pipeline](#3-alur-pipeline)
4. [Struktur repo](#4-struktur-repo)
5. [Keputusan](#5-keputusan)
6. [Persiapan](#6-persiapan-28-des--8-jan--0)
7. [Jadwal](#7-jadwal)
8. [Fase P1-P6](#8-fase-p1-p6)
9. [Ritual sesi cloud](#9-ritual-sesi-cloud)
10. [Biaya](#10-biaya)
11. [Kalau waktu kurang](#11-kalau-waktu-kurang)
12. [Risiko](#12-risiko)
13. [Dipakai ulang project lain](#13-dipakai-ulang-project-lain)
14. [Selesai jika](#14-selesai-jika)
15. [Hasil untuk CV dan interview](#15-hasil-untuk-cv-dan-interview)
16. [Sumber](#16-sumber)

---

## 1. Kenapa project ini

Ansible dan Jenkins adalah celah keyword terbesar yang tersisa.

| Lowongan cocok (cek 4 kategori) | Sekarang | Setelah D |
|---|---:|---:|
| Semua (dari 44) | 20 | **40** |
| Entry-friendly (dari 8) | 4 | **8** |
| SRE-titled (dari 15) | 9 | **15** |

| Skill | Muncul di lowongan |
|---|---:|
| Linux | 59% (80% SRE-titled) |
| Jenkins | 45% (unggul di entry level) |
| Ansible | 36% |
| Compliance | 27% |
| Hardening | 14% |

Bonus: game day = latihan ronde troubleshooting, dan jawaban jujur untuk "belum pernah on-call".

---

## 2. Arsitektur

```mermaid
flowchart LR
  subgraph LAP["Laptop · WSL2"]
    TF[Terraform]
    AN[Ansible]
    BR[Browser]
  end

  subgraph VPC["AWS us-east-1 · VPC 2 AZ"]
    subgraph PUB["Public subnet · AZ-a"]
      NAT["NAT gateway + EIP"]
    end
    subgraph PRIV["Private subnet · AZ-a"]
      CTL["Controller · t3.medium<br/>Jenkins · Prometheus · Alertmanager"]
      AGT["Agent · t3.small<br/>Docker · Trivy · exporters"]
    end
    S3EP["S3 gateway endpoint"]
    S3[("S3 · file SSM")]
    ECR[("ECR · immutable tags")]
    SM[("Secrets Manager")]
  end

  GH[GitHub]

  AN -->|SSM session| CTL
  AN -->|SSM session| AGT
  BR -->|SSM port-forward| CTL
  CTL -->|SSH dalam VPC| AGT
  CTL -->|scrape 9100 / 9115| AGT
  AGT -->|docker push| ECR
  CTL --> SM
  CTL --> NAT
  AGT --> NAT
  NAT --> GH
  CTL --> S3EP
  AGT --> S3EP
  S3EP --> S3
```

### Jaringan

| Bagian | Nilai | Alasan |
|---|---|---|
| Subnet | 2 public + 2 private, 2 AZ | C2 (EKS) butuh 2 AZ |
| NAT | 1, di public AZ-a | Cukup untuk lab; dihapus tiap sesi |
| Host | Dua-duanya di private AZ-a | Satu AZ dengan NAT: tanpa biaya cross-AZ |
| IP publik di host | Tidak ada | Inti desain |
| S3 gateway endpoint | Ya (gratis) | Layer ECR dan file SSM tidak lewat NAT |
| Tag subnet | Input module | EKS di C2 butuh `kubernetes.io/role/elb` dan `kubernetes.io/role/internal-elb` |

### Security group

| SG | Inbound | Dari |
|---|---|---|
| `controller` | **Tidak ada** | – |
| `agent` | 22/tcp | SG `controller` saja (SSH launcher, ❓ D2) |
| `agent` | 9100, 9115/tcp | SG `controller` saja (scrape) |

Outbound: semua, lewat NAT. Akses UI lewat SSM port-forward, jadi tidak butuh port inbound.

### IAM

| Role | Izin | Untuk |
|---|---|---|
| Controller | `AmazonSSMManagedInstanceCore` + `secretsmanager:GetSecretValue` (secret berawalan `jenkins-`) | SSM, password admin JCasC, token Git (C2) |
| Agent | `AmazonSSMManagedInstanceCore` + `ecr:GetAuthorizationToken` + aksi push ke **satu** repo ECR | Push tanpa key |
| Kamu (laptop) | Lewat `aws login` | Terraform, Ansible, bucket file SSM |

### Setelan instance

| Setelan | Nilai | Alasan |
|---|---|---|
| AMI | Ubuntu 24.04 LTS | SSM Agent sudah terpasang ✅ |
| IMDS | v2 wajib, hop limit **1** | Container build tidak bisa ambil kredensial instance 🔎 |
| CPU credits | `standard` | Default t3 `unlimited` bisa ditagih ekstra |
| Disk root | gp3 20 GiB | Kecil, jadi drill disk penuh cepat |
| Tag | `Project`, `Role` | Dipakai inventory Ansible |

```hcl
associate_public_ip_address = false

metadata_options {
  http_tokens                 = "required"
  http_put_response_hop_limit = 1
}

credit_specification {
  cpu_credits = "standard"
}
```

---

## 3. Alur pipeline

```mermaid
flowchart LR
  A["pollSCM H/5"] --> B["checkout repo ini"]
  B --> C["docker build --target test<br/>ruff · pytest"]
  C --> D["docker build<br/>image akhir"]
  D --> S["smoke test<br/>GET /health"]
  S --> E["Trivy<br/>HIGH/CRITICAL = gagal"]
  E --> F{"tag sudah<br/>ada di ECR?"}
  F -->|tidak| G["push ke ECR"]
  F -->|ya| H["pakai digest lama"]
  G --> H2["catat digest"]
  H --> H2
  H2 -.-> I["C2 (Mar): PR bump digest<br/>lalu Argo CD deploy"]
```

| Aturan | Alasan |
|---|---|
| `pollSCM`, bukan webhook | Tidak ada port inbound, jadi GitHub tidak bisa memanggil Jenkins |
| Tag = `git-<sha12>` | Tag ECR immutable: push ulang commit yang sama akan gagal |
| Jangan pakai `BUILD_NUMBER` di tag | Nomor build mulai dari 1 lagi setelah rebuild drill |
| Push lewat credential helper `ecr-login` | Pakai role instance, tanpa key |
| Test jalan di stage `test` Dockerfile | Base image test = base image rilis. Agent tidak butuh Python sendiri |
| Trivy pakai `--ignore-unfixed` | CVE tanpa perbaikan di Debian tidak memblokir build |
| Trivy satu-satunya gate CVE | Trivy juga membaca paket pip. Kalau `pip-audit` ditaruh di stage test, build berhenti sebelum Trivy |
| Build hanya kalau `app/` berubah | `when { changeset 'app/**' }`. Commit Ansible tidak membuat image baru |

**Service:** `shipping-rate-service` (Python, FastAPI), disalin dari repo tesis. Port `8006`.

| Bagian | Nilai |
|---|---|
| Asal | `k8s-autoscaling-hpa-vs-keda/backend/services/shipping-rate-service`, tag `v2.0.0` (`75bef0490f27`) 🔎 sama dengan `HEAD` |
| Lisensi asal | Apache-2.0, milik sendiri. Tulis asal + SHA di `app/README.md` |
| Base image | `python:3.11-slim@sha256:b7a9e5f6…` (dipin digest) |
| Test | 4 file pytest. Butuh `pytest` + `pytest-asyncio` di `requirements-dev.txt` |
| Library lama | `fastapi==0.109.0`, `starlette==0.35.1`, `python-multipart==0.0.6` |

```dockerfile
FROM python:3.11-slim@sha256:<digest> AS base
WORKDIR /app
COPY requirements.txt constraints.txt ./
RUN pip install --no-cache-dir -r requirements.txt -c constraints.txt

FROM base AS test
COPY requirements-dev.txt ./
RUN pip install --no-cache-dir -r requirements-dev.txt
COPY . .
RUN ruff check . && pytest -q

FROM base AS final
COPY . .
RUN addgroup --system --gid 1001 appgroup && \
    adduser --system --uid 1001 --ingroup appgroup appuser
USER appuser
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8006"]
```

---

## 4. Struktur repo

```text
jenkins-ansible-aws/
├── app/shipping-rate-service/  # salinan dari repo tesis (Python)
├── terraform/
│   ├── modules/vpc/            # dipakai C2 lewat git source + tag
│   ├── stacks/base/            # awet: ECR, bucket file SSM, wadah secret
│   └── stacks/session/         # dihapus tiap sesi: VPC, NAT, endpoint, SG, IAM, EC2
├── ansible/
│   ├── ansible.cfg
│   ├── requirements.yml        # amazon.aws, community.general (versi dipin)
│   ├── inventory/aws_ec2.yml
│   ├── group_vars/all.yml
│   ├── playbooks/site.yml
│   ├── playbooks/drills.yml    # suntik + pulihkan fault game day
│   └── roles/
│       ├── baseline/
│       ├── node_exporter/
│       ├── blackbox_exporter/
│       ├── prometheus/
│       ├── jenkins_controller/
│       └── jenkins_agent/
├── jenkins/
│   ├── casc/jenkins.yaml
│   ├── plugins.txt             # versi dipin
│   ├── shared-library/vars/
│   └── pipelines/shipping-rate.Jenkinsfile
├── docs/
│   ├── adr/
│   ├── runbooks/
│   ├── cis-mapping.md
│   └── cost-log.md
├── .github/workflows/          # lint, molecule, terraform
├── Makefile                    # up · down · site · check-clean
└── README.md
```

---

## 5. Keputusan

### Sudah diputuskan (dari roadmap)

| Keputusan | Alasan singkat |
|---|---|
| Private subnet + NAT, bukan public tanpa NAT | Host tanpa IP publik; NAT per sesi ≈ $0.045/jam |
| Akses hanya SSM | Tanpa bastion, tanpa SSH dari luar |
| Controller t3.medium, agent t3.small | Controller juga menjalankan Prometheus |
| `terraform destroy` tiap sesi | NAT tidak bisa di-stop, hanya dihapus |
| ECR immutable tags | Sama seperti tooling tesis; C deploy dari sini |
| `amazon.aws.aws_ssm` | Ansible lewat SSM, bukan SSH |
| Molecule (Docker) + tag untuk task yang tidak jalan di container | auditd, sysctl, firewall tidak jalan di container |
| JCasC + plugin dipin | Controller bisa dibangun ulang dari kode |
| Push ECR pakai role instance | Tanpa AWS key tersimpan |
| Hand-off GitOps di C2 | Argo CD baru ada di EKS bulan Maret |

### Diputuskan 21 Des 2026

| # | Keputusan | Alasan singkat |
|---|---|---|
| D1 | Service = Python `shipping-rate-service`, disalin ke `app/` | Python bahasa utama sejak first-job plan v1.14 (9 Des). Go baru setelah kerja (tier 3). Repo tesis punya DOI, jadi tidak diubah |
| D6 | Test = pytest yang sudah ada. Library dinaikkan di salinan | Test sudah ada. Library lama jadi latihan gate Trivy: merah dulu, lalu hijau |

Go tetap dikerjakan di C1 (Go API + OpenTelemetry), sesuai roadmap §10.

### Terbuka ❓

Default dipakai kalau tidak diubah.

| # | Pertanyaan | Default | Alternatif | Final paling lambat |
|---|---|---|---|---|
| D2 | Cara agent tersambung | SSH launcher dalam VPC. Yang pindah hanya public key | Inbound agent WebSocket: agent tanpa port, tapi secret agent harus dikirim | P1 (role agent) |
| D3 | State Terraform | Lokal, 2 stack (base + session) | S3 backend + lockfile (dibangun di C2) | W2 |
| D4 | Tes task `no_container` | Di EC2 saat W2 | Multipass. Windows 11 Home tidak punya Hyper-V, jadi butuh VirtualBox 🔎 | P1 |
| D5 | Tujuan alert | UI Alertmanager lewat port-forward + screenshot | Webhook Discord/Slack (secret tambahan) | W4 |
| D7 | Region | `us-east-1` (harga di plan) | `ap-southeast-1` (lebih mahal) | W2 |
| D8 | Versi Python | Tetap 3.11 (sama dengan tesis; EOL Okt 2027 🔎) | 3.12 atau 3.13 | P3 |

**Catatan D6:** OSV (21 Des) menemukan advisory pada `constraints.txt` tesis:

| Paket | Advisory |
|---|---:|
| `python-multipart==0.0.6` | 9 GHSA |
| `starlette==0.35.1` | 7 GHSA |
| `fastapi==0.109.0` | 1 (PYSEC-2024-38) |

9 paket lain yang dicek bersih; 14 paket belum dicek. Run pertama hampir pasti merah. Tingkat severity di Trivy belum dicek 🔎.

### ADR yang ditulis

| ADR | Isi | Wajib |
|---|---|---|
| 001 | Private subnet + NAT vs public tanpa NAT (layout tesis) | Ya (roadmap) |
| 002 | Akses hanya SSM; kenapa bukan bastion | Singkat |
| 003 | Cara agent tersambung (D2) | Singkat |
| 004 | 2 stack Terraform + state lokal (D3) | Singkat |
| 005 | `pollSCM` dan strategi tag image | Singkat |

---

## 6. Persiapan (28 Des – 8 Jan · $0)

### Tools di WSL

Dicek 21 Des 2026.

| Tool | Status | Catatan |
|---|---|---|
| AWS CLI v2 | Belum ada (WSL dan Windows) | ≥ 2.32.0, untuk `aws login` |
| Session Manager plugin | Belum ada | Wajib untuk `aws_ssm` ✅ |
| Terraform | Hanya di Windows | Pasang di WSL: satu toolchain |
| tflint | Belum ada | |
| ansible-core, ansible-lint, Molecule | Belum ada | Lewat venv, lihat di bawah ✅ |
| Python untuk service | Tidak perlu | Test jalan di container (`docker build --target test`) |
| Trivy | Belum ada | Untuk cek image lokal sebelum P3 |
| Docker 29.9.2 | Ada | Biarkan `wsl.exe -e sleep` jalan, agar distro tidak mati |
| Python 3.12.3 | Ada | |

```bash
sudo apt install -y python3-venv python3-pip libssl-dev   # password diketik sendiri
python3 -m venv ~/.venvs/project-d
source ~/.venvs/project-d/bin/activate
pip install ansible-dev-tools "molecule-plugins[docker]"
pip freeze > requirements-dev.txt                        # pin versi
```

### Cek akun AWS

- [ ] `aws login` jalan
- [ ] `aws freetier get-account-plan-state --region us-east-1` → plan benar, `ACTIVE`, credits cukup, kedaluwarsa setelah Feb
- [ ] Budget dengan **credits dikecualikan** sudah ada (alert $10 dan $25). Kalau belum, buat sesuai roadmap §16
- [ ] **Jangan pernah:** AWS Organizations, IAM Identity Center, `aws configure sso`, upgrade plan

### Cek repo

- [ ] Branch protection `main`: wajib PR + required checks (seperti repo B)
- [ ] `.gitignore`: tambah `.venv/`, `.ansible/`, `*.retry`
- [ ] Deskripsi GitHub sudah menyebut "Ansible roles tested with Molecule", padahal belum ada. Biarkan awalan `WIP:` sampai benar
- [ ] Kerangka CI: ansible-lint, `terraform fmt` + `validate`, action dipin ke SHA, `permissions: contents: read`
- [ ] Unduh PDF CIS Ubuntu Linux 24.04 Benchmark (CIS WorkBench, gratis) 🔎

---

## 7. Jadwal

```mermaid
gantt
  title Project D · Jan 2027
  dateFormat YYYY-MM-DD
  axisFormat %d %b
  section Lokal ($0)
  P0 Persiapan              :p0, 2026-12-28, 2027-01-09
  P1 Role monitoring+baseline :p1a, 2027-01-09, 2d
  P1 Role Jenkins (malam)   :p1b, 2027-01-11, 5d
  section Cloud
  P2 Infra + Ansible via SSM :p2, 2027-01-16, 2d
  P3 Jenkins ke ECR + P4 rebuild :p3, 2027-01-23, 2d
  P5 Game day + P6 rilis    :p5, 2027-01-30, 2d
  section Batas
  Magang selesai            :milestone, 2027-02-02, 0d
```

| Kapan | Fase | Tempat | Jam (perkiraan) | Biaya |
|---|---|---|---:|---:|
| 28 Des – 8 Jan | P0 Persiapan | Lokal | ~4 | $0 |
| Sab-Min 9-10 Jan | P1 Role baseline + monitoring | Lokal | ~10 | $0 |
| 11-15 Jan, malam | P1 Role Jenkins | Lokal | ~5 | $0 |
| Sab-Min 16-17 Jan | P2 Terraform + Ansible via SSM | Cloud, 2 × 4 jam | ~10 | ~$1 |
| Sab-Min 23-24 Jan | P3 Jenkins → ECR · P4 rebuild drill | Cloud, 2 × 4 jam | ~10 | ~$1 |
| Sab-Min 30-31 Jan | P5 Game day · P6 CIS, README, tag | Cloud, 2 × 4 jam | ~10 | ~$1 |

Januari juga: renewal gratis AZ-104 (jendela buka ~20 Des) dan AZ-305 (~30 Des).

---

## 8. Fase P1-P6

### P1 · Role Ansible + Molecule (lokal, $0)

**Tujuan:** 6 role hijau di Molecule, lokal dan di CI.

| Role | Isi | Molecule | Tag `no_container` |
|---|---|---|---|
| `baseline` | SSH, firewall, sysctl, auditd, unattended-upgrades, chrony, journald | Sebagian | firewall, sysctl, auditd |
| `node_exporter` | Binary + SHA256, user, unit systemd. Flag `--collector.systemd` dan `--collector.systemd.enable-restarts-metrics` ✅ | Ya | – |
| `blackbox_exporter` | Binary + SHA256; modul `dns` ke `127.0.0.53` | Ya | – |
| `prometheus` | Prometheus + Alertmanager, scrape config, 4 alert game day | Ya | – |
| `jenkins_controller` | Java 21 ✅, repo apt Jenkins LTS, `plugins.txt`, JCasC, setup wizard mati | Ya (berat) | – |
| `jenkins_agent` | Java 21, Docker, `amazon-ecr-credential-helper` (apt) ✅, Trivy + SHA256, user `jenkins` + `authorized_keys` | Sebagian | daemon Docker |

**Isi `baseline`**

| Area | Isi |
|---|---|
| SSH | Root login mati, hanya key, password mati, `AllowUsers`, `MaxAuthTries 3` |
| Firewall | Default tolak inbound; buka hanya port di §2 |
| sysctl | `rp_filter`, redirect mati, syncookies, ASLR = 2, `suid_dumpable` = 0 |
| Pengecualian | Agent butuh `net.ipv4.ip_forward=1` untuk Docker. Catat sebagai pengecualian CIS |
| auditd | File identitas, sudoers, perubahan waktu, event login |
| unattended-upgrades | Security saja, tanpa reboot otomatis |
| Waktu | chrony ke Amazon Time Sync `169.254.169.123` 🔎 |
| journald | Batas `SystemMaxUse` (terkait drill disk penuh) |

**Molecule**

```yaml
platforms:
  - name: ubuntu2404
    image: geerlingguy/docker-ubuntu2404-ansible   # 🔎 pin ke digest
    pre_build_image: true
    privileged: true
    cgroupns_mode: host
    command: ""
    volumes:
      - /sys/fs/cgroup:/sys/fs/cgroup:rw
```

- `verify.yml` cek hasil nyata: port terbuka, `/metrics` berisi metrik yang diharapkan
- Langkah idempotence harus lolos: run kedua `changed=0`
- Task `no_container` dilewati di Molecule, dicek di EC2 saat P2

**Gate P1**

- [ ] `molecule test` hijau untuk 6 role, lokal dan CI
- [ ] ansible-lint bersih
- [ ] Required checks aktif di `main`

---

### P2 · Terraform + Ansible via SSM (cloud)

**Tujuan:** `make up` → `site.yml` hijau → `make down` bersih.

**Terraform**

- [ ] `modules/vpc`: input CIDR, AZ, tag subnet; 1 NAT; S3 gateway endpoint; output ID subnet
- [ ] `stacks/base`:
  - ECR repo `shipping-rate-service`: immutable tags, lifecycle simpan 20 image terakhir
  - Bucket file SSM: versioning **mati** ✅, enkripsi, blokir akses publik, objek kedaluwarsa 1 hari
  - Wadah secret `jenkins-admin-password` tanpa nilai. Nilai diisi sendiri lewat CLI
  - Nama tanpa `/`: aturan nama credential Jenkins hanya `[a-zA-Z0-9_.-]` ✅
- [ ] `stacks/session`: SG, IAM, instance profile, 2 EC2 (setelan §2)
- [ ] `Makefile`: `up`, `down`, `site`, `check-clean`
- [ ] ADR-001

**Ansible lewat SSM**

```yaml
# inventory/aws_ec2.yml
plugin: amazon.aws.aws_ec2
regions: [us-east-1]
filters:
  tag:Project: jenkins-ansible-aws
  instance-state-name: running
keyed_groups:
  - key: tags.Role
    separator: ""
hostnames: [instance-id]
compose:
  ansible_aws_ssm_instance_id: instance_id
```

```yaml
# group_vars/all.yml
ansible_connection: amazon.aws.aws_ssm
ansible_aws_ssm_region: us-east-1
ansible_aws_ssm_bucket_name: "<output stacks/base>"
ansible_become: true
```

| Aturan `aws_ssm` ✅ | Akibat |
|---|---|
| Tidak mendukung `remote_user` | Pakai `become` |
| File modul lewat S3, termasuk argumen | Jangan kirim secret lewat argumen task |
| Instance tidak butuh izin S3 | URL presigned dibuat dari laptop |
| Butuh `curl` di instance | Sudah ada di Ubuntu 24.04 🔎 |

**Buka UI**

```bash
aws ssm start-session --target <instance-id> \
  --document-name AWS-StartPortForwardingSession \
  --parameters '{"portNumber":["9090"],"localPortNumber":["9090"]}'
```

Port: Jenkins `8080`, Prometheus `9090`, Alertmanager `9093`.

**Gate P2**

- [ ] `ansible all -m ping` lewat SSM
- [ ] `site.yml` hijau, termasuk task `no_container`
- [ ] Semua target Prometheus `UP`
- [ ] Tidak ada IP publik di host; tidak ada SG terbuka ke `0.0.0.0/0`
- [ ] `make down` lalu `make check-clean` kosong

---

### P3 · Jenkins → ECR (cloud)

**Tujuan:** Jenkins build, test, scan, push ke ECR, tanpa AWS key.

**JCasC**

- [ ] Admin lokal; password dari Secrets Manager lewat plugin *AWS Secrets Manager SecretSource* ✅
- [ ] Node agent (sesuai D2)
- [ ] Shared library dari repo ini dengan `libraryPath` ✅
- [ ] Job lewat Job DSL, trigger `pollSCM`

```yaml
jenkins:
  securityRealm:
    local:
      allowsSignup: false
      users:
        - id: admin
          password: "${jenkins-admin-password}"   # dari Secrets Manager
unclassified:
  globalLibraries:
    libraries:
      - name: project-d
        defaultVersion: main
        retriever:
          modernSCM:
            libraryPath: jenkins/shared-library/  # 🔎 posisi key
            scm:
              git:
                remote: https://github.com/Ignatius-Kevin-Wijaya/jenkins-ansible-aws.git
```

**Plugin (`plugins.txt`, versi dipin)** 🔎 ID plugin

| Plugin | Untuk |
|---|---|
| `configuration-as-code` | JCasC |
| `job-dsl` | Job dari kode |
| `workflow-aggregator` | Pipeline |
| `git` | Checkout |
| `ssh-slaves` | SSH launcher (D2) |
| `docker-workflow` | Step Docker |
| `aws-secrets-manager-secret-source` | Secret di JCasC |
| `aws-secrets-manager-credentials-provider` | Token Git untuk C2 |

Pasang dengan `jenkins-plugin-cli` sebelum start pertama 🔎.

**Jenkinsfile (tipis, logika di shared lib)**

```groovy
@Library('project-d') _
imagePipeline(
  dir:        'app/shipping-rate-service',
  ecrRepo:    '<akun>.dkr.ecr.us-east-1.amazonaws.com/shipping-rate-service',
  port:       8006,
  healthPath: '/health'
)
```

**Service Python (lokal dulu, $0)**

| Langkah | Isi | Hasil yang diharapkan |
|---|---|---|
| 1 | Salin service dari tag `v2.0.0` apa adanya; catat SHA asal | Commit terpisah, mudah dibandingkan |
| 2 | Tambah stage `test` + `requirements-dev.txt` (`ruff`, `pytest`, `pytest-asyncio`, dipin) | `docker build --target test` hijau di WSL |
| 3 | `trivy image` lokal pada image lama | Merah: bukti awal untuk gate |
| 4 | Run Jenkins pertama dengan library lama | Gate Trivy merah (screenshot) |
| 5 | Naikkan `fastapi`, `starlette`, `python-multipart`; perbarui `constraints.txt` | pytest tetap hijau |
| 6 | Run Jenkins kedua | Gate Trivy hijau (screenshot) |

**Lainnya**

- [ ] Agent: `credHelpers` → `ecr-login` di `~/.docker/config.json` user `jenkins`
- [ ] Token Git untuk C2 di Secrets Manager dengan tag `jenkins:credentials:type` ✅ (boleh ditunda ke C2)
- [ ] Tag **`v0.1.0`** = versi minimum yang layak di-pin. Module VPC sudah bisa dipakai C

**Gate P3**

- [ ] Image `git-<sha12>` muncul di ECR dari build Jenkins
- [ ] Tidak ada AWS key: repo bersih dari `AKIA`, daftar credential Jenkins tanpa AWS key
- [ ] Gate Trivy terbukti: sekali merah, sekali hijau (screenshot)

---

### P4 · Rebuild drill (cloud)

**Tujuan:** ukur waktu pulih controller dari kode.

| Langkah | Perintah / aksi |
|---|---|
| 1. Catat T0 | `date -u` |
| 2. Ganti controller | `terraform apply -replace=aws_instance.controller` |
| 3. Konfigurasi ulang | `ansible-playbook playbooks/site.yml --limit controller` |
| 4. Kunci SSH | Role kirim ulang public key controller ke agent (D2) |
| 5. Buktikan | Login, job jalan hijau, catat T1 |
| 6. Hasil | Waktu pulih = T1 − T0. Ulangi 2×, catat keduanya |

| Kembali dari kode | Hilang |
|---|---|
| Config, plugin, job, shared lib, node agent | Riwayat build, workspace, nomor build |

Hasil: `docs/runbooks/rebuild-controller.md` + angka di README.

---

### P5 · Linux game day di agent (cloud)

**Tujuan:** 4 fault, masing-masing: deteksi → alert → diagnosis → perbaikan → runbook.

```mermaid
flowchart LR
  I["Suntik<br/>drills.yml --tags X"] --> D["Deteksi<br/>metrik"] --> A["Alert<br/>firing"] --> G["Diagnosis"] --> F["Perbaiki"] --> R["Runbook<br/>+ waktu"]
```

| Fault | Cara suntik | Alert (PromQL) | Diagnosis | Perbaikan | Pencegahan |
|---|---|---|---|---|---|
| **Disk penuh** | `fallocate` file besar di `/var/lib/docker` | `node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"} < 0.10` | `df -h`, `du -xh --max-depth=1 /`, `docker system df` | Hapus file, `docker system prune` | Timer prune, batas journald |
| **OOM kill** | Container build dengan `--memory 256m` yang makan RAM | `increase(node_vmstat_oom_kill[5m]) > 0` 🔎 | `journalctl -k \| grep -i oom`, `dmesg -T` | Naikkan limit atau perbaiki build | Limit memori per container |
| **DNS rusak** | nftables drop egress 53 (udp/tcp) | `probe_success{job="dns"} == 0` | `resolvectl status`, `dig @127.0.0.53 github.com`, `nft list ruleset` | Hapus rule | Rule firewall dikelola Ansible |
| **Crash loop** | `/etc/docker/daemon.json` rusak, lalu restart | `increase(node_systemd_service_restart_total{name="docker.service"}[10m]) > 3` atau `node_systemd_unit_state{state="failed"} == 1` | `systemctl status docker`, `journalctl -u docker -b` | Perbaiki JSON, `dockerd --validate` 🔎 | Template + validasi di Ansible |

| Catatan | Alasan |
|---|---|
| Probe DNS ke `127.0.0.53` | Melihat jalur yang sama dengan aplikasi. Probe langsung ke resolver VPC melewati config host |
| OOM di container, bukan di host | Lebih aman: SSM Agent dan exporter tidak ikut mati 🔎 |
| Mode buta (opsional) | Skrip pilih fault acak; catat waktu deteksi dan waktu pulih |

**Template runbook**

```text
# <fault>
Gejala · Alert · Dampak · Cek cepat (perintah) · Penyebab umum
Perbaikan · Pencegahan · Bukti (screenshot, waktu deteksi, waktu pulih)
```

**Gate P5**

- [ ] 4 runbook di `docs/runbooks/`
- [ ] Screenshot alert firing untuk tiap fault
- [ ] Tabel waktu deteksi dan waktu pulih di README

---

### P6 · CIS, README, rilis

**`docs/cis-mapping.md`**

| Task Ansible | ID kontrol CIS | Judul | Level | Status | Cek |
|---|---|---|---|---|---|
| `baseline : ssh root login off` | (dari PDF) | … | L1 | Diterapkan | `sshd -T \| grep permitrootlogin` |
| `baseline : ip_forward` | (dari PDF) | … | L1 | Pengecualian: Docker | `sysctl net.ipv4.ip_forward` |

ID kontrol diambil dari PDF benchmark, jangan ditebak.

- [ ] Opsional: skor Lynis sebelum dan sesudah `baseline` (bukan alat resmi CIS) 🔎
- [ ] README mulai dari hasil: waktu rebuild, tabel game day, ringkasan CIS, log biaya, diagram arsitektur
- [ ] Deskripsi repo benar; hapus `WIP:`
- [ ] Tag **`v1.0.0`**; pin repo di profil GitHub
- [ ] Centang kotak di roadmap (§14)

---

## 9. Ritual sesi cloud

**Mulai**

- [ ] `aws login`
- [ ] `aws freetier get-account-plan-state --region us-east-1`: credits cukup
- [ ] `make up`
- [ ] `ansible-inventory --graph`, lalu `make site`

**Selesai (wajib, tiap sesi)**

```bash
make down
# tiga perintah ini harus kosong:
aws ec2 describe-instances \
  --filters Name=tag:Project,Values=jenkins-ansible-aws \
            Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[].Instances[].InstanceId'
aws ec2 describe-nat-gateways --filter Name=state,Values=pending,available \
  --query 'NatGateways[].NatGatewayId'
aws ec2 describe-addresses --query 'Addresses[].PublicIp'
```

- [ ] Catat durasi dan biaya di `docs/cost-log.md`

---

## 10. Biaya

Harga `us-east-1`, dari roadmap §16.

| Item | $/jam |
|---|---:|
| t3.medium (controller) | 0.0416 |
| t3.small (agent) | 0.0208 |
| NAT gateway | 0.045 (+ 0.045/GB) |
| IPv4 publik (EIP NAT) | 0.005 |
| EBS gp3 40 GiB | ≈ 0.004 |
| **Total** | **≈ 0.117** |

| Skenario | Biaya |
|---|---:|
| 1 sesi 4 jam | ≈ $0.47 + data |
| 6 sesi (W2-W4) | ≈ $3 + data |
| Estimasi roadmap untuk D | $5-15 |
| **Lupa `make down` 1 hari** | **≈ $2.80** |
| **Lupa 1 minggu** | **≈ $20** |

Yang tetap ada di luar sesi: Secrets Manager ≈ $0.40/secret/bulan 🔎, ECR $0.10/GB-bulan, S3 hampir $0.

---

## 11. Kalau waktu kurang

Tesis tetap nomor satu. Urutan potong dari roadmap:

| Urutan | Isi | Hasil |
|---:|---|---|
| 1 | Role + Molecule + Jenkins → ECR | `v0.1.0`, sudah layak di-pin |
| 2 | Rebuild drill + game day | |
| 3 | Tabel CIS | `v1.0.0` |

Kalau Januari penuh: D geser ke Februari, C mundur satu bulan.

---

## 12. Risiko

| Risiko | Dampak | Penangkal |
|---|---|---|
| Lupa hapus resource | ≈ $2.80/hari | Ritual §9 + budget alarm tanpa credits |
| Secret ikut file modul di S3 | Bocor ke bucket | Versioning mati, kedaluwarsa 1 hari, secret tidak lewat argumen |
| Container build ambil role instance | Kredensial ECR bocor | IMDSv2 + hop limit 1 |
| User `jenkins` di grup `docker` | Setara root di agent | Agent dianggap batas kepercayaan; catat di README |
| Agent t3.small kehabisan RAM saat build asli | Build gagal | Limit memori container; naik ke t3.medium (+$0.02/jam) |
| Docker mengubah aturan firewall | Rule host terlewati | Agent tidak publish port; catat di ADR |
| Plugin Jenkins berubah versi | Rebuild beda hasil | `plugins.txt` dipin, update sengaja |
| Molecule + systemd rewel di WSL/CI | P1 molor | Image systemd yang dipin; tes di EC2 sebagai cadangan |
| Default `INTERNAL_GATEWAY_SECRET` di `app/main.py` salinan | Nilai `dev_secret_gateway_key` dikenal publik | Di salinan: wajib dari env, tanpa default. Penting sebelum C deploy |
| Secret di Secrets Manager dihapus | Nama terkunci 7-30 hari | Secret di stack base, tidak dihapus tiap sesi |
| Gelombang interview pertengahan Jan | Waktu habis | Urutan potong §11 |

---

## 13. Dipakai ulang project lain

| Pemakai | Ambil apa | Kapan |
|---|---|---|
| C2 | Module VPC (git source + tag), repo ECR `shipping-rate-service`, pipeline Jenkins + PR bump digest | Mar 2027 |
| E (opsional) | Host D untuk Fluent Bit → OpenSearch | Jul 2027 |
| Latihan CKA (opsional, bayar) | Terraform D + role Ansible `kubeadm` | Des 2027 – Mar 2028 |

```hcl
# contoh pemakaian di C2
module "vpc" {
  source = "git::https://github.com/Ignatius-Kevin-Wijaya/jenkins-ansible-aws.git//terraform/modules/vpc?ref=v1.0.0"
}
```

---

## 14. Selesai jika

Dari roadmap §9 "Done when":

- [ ] Molecule hijau
- [ ] Jenkins build, test, scan, push ke ECR, tanpa key tersimpan
- [ ] Waktu rebuild tercatat
- [ ] 4 runbook game day ada
- [ ] Tabel CIS ada di README

Lalu centang di roadmap:

| File | Kotak |
|---|---|
| `plans/devops-sre-portfolio-plan.md` §9 | Semua item Infrastructure, Ansible, Jenkins, Drills |
| `plans/interview-readiness-checklist.md` | "Project D in full (Jan - Jenkins + Ansible on EC2)" |
| `plans/first-job-plan.md` | "Project D in full (9)" |

Kotak "GitOps hand-off" (§9 Jenkins) baru dicentang di C2.

---

## 15. Hasil untuk CV dan interview

**Angka yang dicatat**

| Angka | Dari |
|---|---|
| Waktu pulih controller | P4 |
| Waktu deteksi dan pulih per fault | P5 |
| Jumlah kontrol CIS diterapkan / pengecualian | P6 |
| Biaya per sesi | `docs/cost-log.md` |

**Aturan framing:** Ansible dan Jenkins baru masuk CV setelah bisa diklik dan terbukti.

**Pertanyaan yang harus siap dijawab**

| Pertanyaan | Inti jawaban |
|---|---|
| Kenapa SSM, bukan bastion? | Tanpa port inbound, tanpa key SSH di laptop, log sesi di AWS |
| Kenapa NAT, padahal lebih mahal? | Host tanpa IP publik; NAT hanya nyala saat sesi |
| Kenapa hop limit 1? | Container build tidak bisa ambil role instance |
| Grup `docker` aman? | Tidak; setara root. Agent diperlakukan sebagai batas kepercayaan |
| Kenapa `pollSCM`? | Tidak ada inbound; trade-off: telat sampai 5 menit |
| Apa yang tidak kembali saat rebuild? | Riwayat build dan workspace |
| Kenapa tag `git-<sha>`? | Tag immutable; nomor build reset setelah rebuild |
| Kenapa test di dalam Docker build? | Python yang dites sama dengan yang dirilis; agent tidak butuh toolchain Python |
| Kenapa Python, bukan Go? | Fokus D adalah Jenkins dan Ansible. Python bahasa utama saya; Go dikerjakan di C |

**Cerita STAR:** game day. Fault → cara tahu → perbaikan → pencegahan → angka.

---

## 16. Sumber

Dicek 21 Des 2026:

- [Jenkins: Java support policy](https://www.jenkins.io/doc/book/platform-information/support-policy-java/): Java 21 atau 25; Java 17 tidak didukung sejak LTS 2.541.3
- [Molecule: installation](https://docs.ansible.com/projects/molecule/installation/): pip; driver Docker di `molecule-plugins`
- [node_exporter README](https://github.com/prometheus/node_exporter) dan [systemd collector](https://github.com/prometheus/node_exporter/blob/master/collector/systemd_linux.go): collector systemd mati default; flag restart metrics
- [SSM Agent preinstalled AMIs](https://docs.aws.amazon.com/systems-manager/latest/userguide/ami-preinstalled-agent.html): termasuk Ubuntu 24.04 LTS
- [Ansible `amazon.aws.aws_ssm`](https://docs.ansible.com/ansible/latest/collections/amazon/aws/aws_ssm_connection.html): bucket S3, plugin, `curl`, versioning mati
- [Ubuntu noble: `amazon-ecr-credential-helper`](https://packages.ubuntu.com/noble/amazon-ecr-credential-helper)
- [Pipeline Groovy Libraries: `libraryPath`](https://github.com/jenkinsci/pipeline-groovy-lib-plugin/blob/master/src/main/java/org/jenkinsci/plugins/workflow/libs/SCMBasedRetriever.java)
- [Jenkins plugin: AWS Secrets Manager SecretSource](https://plugins.jenkins.io/aws-secrets-manager-secret-source/)
- [Jenkins plugin: AWS Secrets Manager Credentials Provider](https://plugins.jenkins.io/aws-secrets-manager-credentials-provider/)
- [EC2: ubah opsi IMDS (hop limit)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/configuring-IMDS-existing-instances.html)
- [OSV API](https://google.github.io/osv.dev/api/): advisory untuk `constraints.txt` service (query batch, 21 Des)
- [Repo tesis: `shipping-rate-service`](https://github.com/Ignatius-Kevin-Wijaya/k8s-autoscaling-hpa-vs-keda/tree/v2.0.0/backend/services/shipping-rate-service): asal salinan

Dari roadmap:

- `plans/first-job-plan.md` v1.14: Python bahasa utama; Go tier 3, "not needed now" (alasan D1)
- `plans/devops-sre-portfolio-plan.md` §10: Go API + OpenTelemetry di C1

Dari roadmap §17 D:

- [Amazon VPC pricing (NAT)](https://aws.amazon.com/vpc/pricing/)
- [t3.small](https://instances.vantage.sh/aws/ec2/t3.small), [t3.medium](https://instances.vantage.sh/aws/ec2/t3.medium)
- [AWS Budgets: `IncludeCredit` default true](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-budgets-budget-costtypes.html)
- [AWS Free Tier terms](https://aws.amazon.com/free/terms)

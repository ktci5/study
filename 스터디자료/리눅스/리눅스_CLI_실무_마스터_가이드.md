# 🐧 리눅스 CLI 실무 마스터 가이드: 기초부터 심화 트러블슈팅까지

> **스터디 및 실무 참조용 종합 가이드 문서**  
> * 웹 인터랙티브 허브: [GitHub Pages 웹사이트](https://krndaun.github.io/ktci5/)  
> * 스터디 공유 드라이브: [Google Drive 폴더](https://drive.google.com/drive/u/0/folders/1PTw0vZFG8aANdsBp7-Nf4cA7cUVNIlwT)

---

## 📑 목차
1. [서론: 현대 인프라와 리눅스 CLI의 가치](#1-서론-현대-인프라와-리눅스-cli의-가치)
2. [리눅스 CLI 5단계 발전 모델 (Foundational to Kernel)](#2-리눅스-cli-5단계-발전-모델)
3. [분야별 실무 명령어 상세 가이드](#3-분야별-실무-명령어-상세-가이드)
   - 3.1 [파일 & 디렉토리 제어](#31-파일--디렉토리-제어)
   - 3.2 [텍스트 처리 & 로그 스트림 파이프라인](#32-텍스트-처리--로그-스트림-파이프라인)
   - 3.3 [프로세스 제어 & 시스템 자원 분석](#33-프로세스-제어--시스템-자원-분석)
   - 3.4 [네트워크 소켓 & 트래픽 패킷 분석](#34-네트워크-소켓--트래픽-패킷-분석)
   - 3.5 [디스크 스토리지, I/O & 파일시스템](#35-디스크-스토리지-io--파일시스템)
   - 3.6 [권한, 보안, 계정 & 접근 제어](#36-권한-보안-계정--접근-제어)
   - 3.7 [Systemd 서비스 & 저널 로그](#37-systemd-서비스--저널-로그)
   - 3.8 [고급 시스템 진단, 커널 트레이싱 & eBPF](#38-고급-시스템-진단-커널-트레이싱--ebpf)
4. [현대적 CLI 도구 치환 맵 (Legacy ➡️ Modern)](#4-현대적-cli-도구-치환-맵)
5. [직군별 실전 트러블슈팅 시나리오 파이프라인](#5-직군별-실전-트러블슈팅-시나리오-파이프라인)
   - 백엔드 개발자 / DevOps 엔지니어 / SRE & 시스템 엔지니어 / 보안 분석가
6. [안전 가이드 (Safety Guard)](#6-안전-가이드-safety-guard)

---

## 1. 서론: 현대 인프라와 리눅스 CLI의 가치
전 세계 클라우드 인프라(AWS, GCP, Azure, 온프레미스 K8s)의 90% 이상과 컨테이너 환경은 GUI가 없는 **Headless 리눅스** 위에서 구동됩니다.
단순한 명령어 암기를 넘어 **"유닉스 철학(Unix Philosophy: 한 가지 일을 잘하는 도구들을 파이프라인으로 연결)"**을 체득하는 것이 엔지니어의 핵심 경쟁력입니다.

---

## 2. 리눅스 CLI 5단계 발전 모델

| 레벨 | 단계명 | 핵심 역량 | 대표 명령어 및 패턴 |
| :--- | :--- | :--- | :--- |
| **L1** | **기초 (Foundational)** | 단일 파일/폴더 이동, 생성, 단순 확인 | `pwd`, `cd`, `ls`, `cat`, `mkdir` |
| **L2** | **기본 (Operational)** | 옵션 조합, 리다이렉션, 기본 파이프 | `ls -lh`, `grep`, `chmod`, `ps -ef`, `>`, `>>`, `\|` |
| **L3** | **중급 (Data Pipeline)** | 데이터 스트림 필터링, 정제, 배치 자동화 | `awk`, `sed`, `xargs`, `find -exec`, `sort`, `uniq -c` |
| **L4** | **고급 (SRE / Troubleshooting)** | 소켓/포트 추적, CPU/메모리/디스크 병목 규명 | `ss`, `lsof`, `strace`, `iostat`, `vmstat`, `journalctl` |
| **L5** | **심화 (Kernel / Observability)** | 커널 시스템 콜, eBPF 프로파일링, 커널 튜닝 | `perf`, `bpftrace`, `/proc`, `/sys`, `sysctl`, `cgroups` |

---

## 3. 분야별 실무 명령어 상세 가이드

### 3.1 파일 & 디렉토리 제어
* **기초 (L1)**: `pwd && ls -la` (현재 절대 경로 확인 및 숨김 파일 포함 목록 조회)
* **기본 (L2)**: `mkdir -p /app/releases/v1.0.0 && ln -sfn /app/releases/v1.0.0 /app/current` (무중단 배포를 위한 심볼릭 링크 원자적 교체)
* **중급 (L3)**: `find /var/log -type f -name "*.log" -mtime +30 -exec gzip {} +` (30일 지난 로그 파일 일괄 압축)
* **고급 (L4)**: `find /tmp/cache -type f -print0 | xargs -0 -P 4 rm -f` (수십만 개 임시 파일을 4코어 병렬로 초고속 삭제)
* **심화 (L5)**: `rsync -avzP --delete -e "ssh -p 2222" /src/ user@remote:/dst/` (SSH 암호화 터널을 통한 원격지 증분 동기화)

### 3.2 텍스트 처리 & 로그 스트림 파이프라인
* **기초 (L1)**: `head -n 20 /etc/nginx/nginx.conf` (설정 파일 상단 확인)
* **기본 (L2)**: `tail -f /var/log/app.log | grep --line-buffered -i "exception"` (실시간 예외 감지)
* **중급 (L3)**: `sed -i.bak "s/legacy-db/new-db/g" /app/config/*.env` (설정 파일 내 도메인 일괄 치환)
* **고급 (L4)**: `awk '$9 >= 500 {print $1, $7, $9}' access.log | sort | uniq -c | sort -nr | head -10` (500 에러 유발 URL Top 10 집계)
* **심화 (L5)**: `tail -n 5000 log.json | jq -r 'select(.level=="ERROR") | [.timestamp, .userId, .msg] | @tsv'` (JSON 구조화 로그 필터링)

### 3.3 프로세스 제어 & 시스템 자원 분석
* **기초 (L1)**: `top` (실시간 시스템 로드 및 CPU/메모리 확인)
* **기본 (L2)**: `ps -ef | grep java | grep -v grep | awk '{print $2}' | xargs kill -15` (안전한 Graceful SIGTERM 종료)
* **중급 (L3)**: `ps -eo pid,ppid,user,%cpu,%mem,cmd --sort=-%cpu | head -n 11` (CPU 최다 점유 Top 10 프로세스 정렬)
* **고급 (L4)**: `lsof -p $(pgrep -f "app.jar") | grep -E "(LISTEN|ESTABLISHED)"` (프로세스 소유 소켓 추적)
* **심화 (L5)**: `strace -p {PID} -c -S time` (응답 지연 프로세스의 커널 시스템 콜 블로킹 시간 프로파일링)

### 3.4 네트워크 소켓 & 트래픽 패킷 분석
* **기초 (L1)**: `ip addr show eth0` (IP 할당 및 인터페이스 상태 확인)
* **기본 (L2)**: `curl -ivk -w "DNS: %{time_namelookup}s | Connect: %{time_connect}s | TTFB: %{time_starttransfer}s | Total: %{time_total}s
" https://api.example.com` (API 지연 구간 밀리초 분해)
* **중급 (L3)**: `nc -zvw 3 db-cluster.internal 3306` (TCP 핸드셰이크 3초 타임아웃 방화벽 오픈 점검)
* **고급 (L4)**: `ss -tan | awk '{print $1}' | sort | uniq -c` (TCP 소켓 상태별 연결 누수 점검)
* **심화 (L5)**: `tcpdump -i any -nn -s0 -A 'tcp port 8080' -c 10` (HTTP 페이로드 패킷 실시간 아스키 캡처)

### 3.5 디스크 스토리지, I/O & 파일시스템
* **기초 (L1)**: `df -h` (디스크 파티션별 사용률 확인)
* **기본 (L2)**: `du -h --max-depth=1 /var | sort -hr | head -n 10` (대용량 디렉토리 하향식 역추적)
* **중급 (L3)**: `df -ih` (Inode 고갈 여부 점검)
* **고급 (L4)**: `iostat -xz 1 5` (디스크별 await 대기시간 및 %util 포화도 측정)
* **심화 (L5)**: `lsof +L1 | grep deleted` ➡️ `truncate -s 0 /proc/{PID}/fd/{FD}` (삭제되었으나 해제되지 않은 유령 파일 즉시 비우기)

### 3.6 권한, 보안, 계정 & 접근 제어
* **기초 (L1)**: `chmod +x deploy.sh && sudo ./deploy.sh`
* **기본 (L2)**: `chown -R www-data:www-data /var/www && chmod 755 /var/www`
* **중급 (L3)**: `grep "Failed password" /var/log/auth.log | awk '{print $(NF-3)}' | sort | uniq -c | sort -nr | head -10` (SSH 무차별 대입 공격 IP 색출)
* **고급 (L4)**: `setfacl -R -m u:deployer:rwx,d:u:deployer:rwx /var/www/shared` (ACL 세부 권한 상속)
* **심화 (L5)**: `chattr +i /etc/resolv.conf` (root도 수정 불가한 불변 파일 락 설정)

### 3.7 Systemd 서비스 & 저널 로그
* **기초 (L1)**: `systemctl restart nginx`
* **기본 (L2)**: `systemctl status nginx && systemctl enable nginx`
* **중급 (L3)**: `journalctl -u api-service -f --since "1 hour ago"`
* **고급 (L4)**: `systemctl list-units --failed && systemctl daemon-reload`
* **심화 (L5)**: `systemd-analyze blame` (부팅 시 병목 유발 서비스 분석)

### 3.8 고급 시스템 진단, 커널 트레이싱 & eBPF
* **vmstat**: `vmstat -w 1 5` (CPU Run Queue, Context Switching `cs` 실시간 점검)
* **bpftrace (eBPF)**: `bpftrace -e 'kprobe:tcp_connect { printf("TCP Connect: PID %d (%s)\n", pid, comm); }'` (0% 오버헤드 커널 추적)
* **sysctl**: `sysctl -w net.core.somaxconn=65535` (대규모 트래픽 대비 백로그 큐 즉시 튜닝)

---

## 4. 현대적 CLI 도구 치환 맵

| 레거시 (구식) | 모던 (현대 표준) | 교체 사유 및 이점 |
| :--- | :--- | :--- |
| `ifconfig` | `ip addr` / `ip link` | `net-tools` 패키지 단종, 가상 인터페이스 및 터널링 완벽 지원 |
| `netstat -tlpn` | `ss -tlpn` | 커널 소켓 다이어그램 직접 조회로 대규모 커넥션 환경에서 100배 고속 |
| `tail -f /var/log/syslog` | `journalctl -u {svc} -f` | 구조화된 바이너리 저널로 부팅별/유닛별/심각도별 즉시 인덱싱 |
| `service {svc} start` | `systemctl start {svc}` | cgroups 기반 자원 격리 및 의존성 자동 해결 |

---

## 5. 직군별 실전 트러블슈팅 시나리오 파이프라인

### 🔹 Scenario 1. 백엔드 개발자: API 500 에러 및 타임아웃 발생 시
```bash
# 1. 최근 10분간의 심각한 Exception 추적
journalctl -u backend-api --since "10 min ago" | grep -A 5 "NullPointerException" | head -n 30

# 2. 해당 포트의 TCP 소켓 연결 누수 확인
ss -ant "( sport = :8080 or dport = :8080 )" | awk "{print \$1}" | sort | uniq -c
```

### 🔹 Scenario 2. DevOps 엔지니어: 빌드 러너 디스크 Full 긴급 조치
```bash
# Docker 미사용 볼륨/이미지 및 14일 이상 경과 임시 워크스페이스 일괄 정리
docker system prune -af --volumes --filter "until=168h"
find /var/lib/jenkins/workspace -maxdepth 2 -type d -mtime +14 -name "*_temp" -print0 | xargs -0 -P 4 -I {} rm -rf "{}"
```

### 🔹 Scenario 3. SRE / 시스템 엔지니어: CPU 100% 급증 원인 프로세스/스레드 진단
```bash
# 1. CPU 최다 소비 프로세스 식별
PID=$(ps -eo pid,%cpu --sort=-%cpu | sed -n "2p" | awk "{print \$1}")

# 2. 해당 프로세스 내부 스레드별 CPU 사용률 점검
ps -mp $PID -o THREAD,tid,time,%cpu | head -n 15

# 3. 해당 스레드가 실행 중인 시스템 콜 지연시간 프로파일링
strace -p $PID -c -S time sleep 3
```

---

## 6. 안전 가이드 (Safety Guard)

> ⚠️ **절대 주의해야 할 실수와 예방책**
> 1. `rm -rf` 사용 시 빈 변수 방지: `rm -rf "${TARGET_DIR:?}/"*` (변수가 비어있으면 스크립트 중단)
> 2. `chmod 777` 금지: 디렉토리는 `755`, 일반 파일은 `644`를 기본으로 최소 권한 원칙 적용
> 3. `kill -9` 남용 금지: 리소스 정리 및 데이터 플러시를 위해 반드시 `kill -15 (SIGTERM)` 먼저 시도

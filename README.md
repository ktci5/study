# 🐧 KT CI5 통합 스터디 & 인프라 운영 포털

> **클라우드 & 엔터프라이즈 환경을 위한 리눅스 CLI 실무 가이드 및 디스코드 / 드라이브 연동 허브**

[![GitHub Pages](https://img.shields.io/badge/Live_Web_Hub-krndaun.github.io%2Fktci5-blue?style=for-the-badge&logo=github)](https://krndaun.github.io/ktci5/)
[![Google Drive](https://img.shields.io/badge/Study_Materials-Google_Drive-green?style=for-the-badge&logo=googledrive)](https://drive.google.com/drive/u/0/folders/1PTw0vZFG8aANdsBp7-Nf4cA7cUVNIlwT)

---

## 🌟 두 가지 형태로 제공되는 리눅스 CLI 학습 자료

본 스터디 자료는 사용자의 목적과 환경에 맞춰 **웹(Web) 인터랙티브 허브**와 **구글 드라이브 문서(Docs/Word)** 두 가지 형태로 모두 제공됩니다.

| 형태 | 바로가기 | 주요 특징 |
| :--- | :--- | :--- |
| **🌐 웹 인터랙티브 포털** | [https://krndaun.github.io/ktci5/](https://krndaun.github.io/ktci5/) | • 실시간 통합 검색 (`⌘K` / `Ctrl+K`)<br>• 분야별 / 난이도별(기초~심화 L5) 필터<br>• 원클릭 명령어 복사 & 토스트 알림<br>• 파이프라인 문법 분해기 & 레거시 치환 맵 |
| **📄 구글 드라이브 문서** | [Google Drive 스터디 폴더](https://drive.google.com/drive/u/0/folders/1PTw0vZFG8aANdsBp7-Nf4cA7cUVNIlwT) | • 구글 닥스(Google Docs) 호환 마크다운 및 Word(`.docx`) 문서<br>• 직군별(백엔드/DevOps/SRE/보안) 실무 시나리오 수록 |

---

## 📁 저장소 구조

```bash
KT_CI5/
├── index.html                   # GitHub Pages 루트 웹 애플리케이션 (SPA)
├── docs/
│   └── index.html               # GitHub Pages docs/ 배포용 웹 애플리케이션
├── README.md                    # 프로젝트 안내 및 로드맵 요약
└── 스터디자료/
    └── 리눅스/
        ├── linux_cli_interactive_hub.html   # 로컬 오프라인 실행용 웹 허브
        ├── 리눅스_CLI_실무_마스터_가이드.md    # 스터디용 종합 마크다운 문서
        ├── NotebookLM Mind Map.png          # 마인드맵 아티팩트
        ├── 리눅스 필수 명령어 분야별 실무 치트 시트 (CLI 가이드).docx
        └── 리눅스, 쉘 스크립트, 도커 및 WSL2 CLI 마스터 실무 가이드 (v2).docx
```

---

## 🚀 GitHub Pages 웹사이트 배포 가이드

저장소의 `main` 브랜치를 GitHub Pages로 활성화하는 방법:

1. [GitHub ktci5 저장소](https://github.com/krndaun/ktci5)로 이동합니다.
2. **Settings** ➡️ **Pages** 메뉴를 클릭합니다.
3. **Build and deployment** 항목의 **Source**를 `Deploy from a branch`로 선택합니다.
4. **Branch**를 `main` / `/(root)` (또는 `/docs`)로 선택하고 **Save**를 누릅니다.
5. 1~2분 후 **`https://krndaun.github.io/ktci5/`** 주소로 인터랙티브 웹사이트가 즉시 서비스됩니다.

---

## 🗺️ 리눅스 CLI 역량 5단계 발전 모델

```
[기초 L1: 단일 조작] ──> [기본 L2: I/O 제어] ──> [중급 L3: 데이터 파이프라인] ──> [고급 L4: SRE/진단] ──> [심화 L5: 커널/eBPF]
 (cd, ls, pwd, cat)     (grep, chmod, ps, >)    (awk, sed, xargs, find)       (ss, lsof, strace, iostat)  (perf, bpftrace, sysctl)
```

---

## 👥 스터디 및 프로젝트 바로가기
- **GitHub Repository**: [https://github.com/krndaun/ktci5](https://github.com/krndaun/ktci5)
- **Google Drive**: [https://drive.google.com/drive/u/0/folders/1PTw0vZFG8aANdsBp7-Nf4cA7cUVNIlwT](https://drive.google.com/drive/u/0/folders/1PTw0vZFG8aANdsBp7-Nf4cA7cUVNIlwT)

# Devops 방명록 프로젝트

## 아키텍처

기존 guestbook 애플리케이션 기반으로 CI/CD 빌드, GitOps 배포, 리소스 모니터링까지 자동화 한 파이프라인

## 기술 스택

- Ubuntu
- Python/Flask
- Git, GitHub
- Docker/ghcr
- Redis
- minikube
- k8s
- ArgoCD
- Grafana

## 실행 방법

```bash

minikube start --driver=docker

gh repo clone 22M-RFT55/devops
cd devops/guestbook

kubectl apply -f k8s/

kubectl get pods	# guestbook Pod 2개, Redis Pod 1개 확인

minikube service guestbook

```

## 배포 절차

1. 새 브랜치에서 코드 수정 및 push, PR 생성
2. GitHub Actions에서 CI 검증 (코드 검사, 테스트, 빌드)
3. ghcr.io 이미지 빌드
4. PR merge하면 ArgoCD가 Git에 싱크

## 설정

- replicas 2개 -> 3개
- 포트 번호 변경
- ConfigMap 사용해서 `APP_TITLE`, `THEME_COLOR` 변경
- livenessProbe 실패 후 원복 해보기

## 트러블슈팅 기록

발표 PPT에...

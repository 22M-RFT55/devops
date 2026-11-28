# 11주차 - 쿠버네티스 설정과 상태 점검

## 오늘 배운 내용

- 설정을 이미지에서 분리해야 하는 이유
- Secret이 암호화가 아닌 인코딩인 사실과 Secret의 한계
- ConfigMap/Secret 생성, Pod에 환경변수로 주입
- liveness/readiness probe 설정, 실패 시 동작 관찰
- 트러블슈팅 루틴 수행

## 트러블슈팅 3단 루틴
```
$ kubectl get pods			# Pod의 STATUS, READY, RESTARTS 등의 상태 확인

$ kubectl describe pod <pod이름>	# 쿠버네티스가 Pod를 생성 / 실행하면서 생기는 문제 확인 (대부분의 원인 확인 가능)
					# 맨 아래 Events에 뜨는 메세지마다 처리 방법이나 해야 할 일이 다름

$ kubectl logs <pod이름>		# Events 메세지로 트러블의 원인을 찾을 수 없을 때 앱 자체의 에러 메세지 확인
$ kubectl logs <pod이름> --previous	# 직전 컨테이너의 로그 확인
```

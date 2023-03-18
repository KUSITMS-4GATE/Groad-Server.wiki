# Infra 구축

## CI/CD Flow 간략 설계
1. feature -> dev PR
2. Merge될 때, 이벤트 감지해서 CI 진행 (CI scripts 필요)
3. Deploy때, Image를 Docker hub로 push
4. EC2 내의 Docker에서, Docker hub의 Image를 pull해서 run (3, 4번 과정을 위한 CD Scripts 필요)

## EC2 Swap을 이용한 용량 증가
https://kth990303.tistory.com/361


## EC2 ↔️ RDS 연결
https://codesyun.tistory.com/303
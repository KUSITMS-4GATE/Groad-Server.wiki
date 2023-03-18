# Infra 구축

## CI/CD Flow 간략 설계
1. feature -> dev PR
2. Merge될 때, 이벤트 감지해서 CI 진행 (CI scripts 필요)
3. Deploy때, Image를 Docker hub로 push
4. EC2 내의 Docker에서, Docker hub의 Image를 pull해서 run (3, 4번 과정을 위한 CD Scripts 필요)

## EC2 Swap을 이용한 용량 증가

### swap file
swap file이란 메모리가 부족할 때 디스크 일부분을 메모리에서 사용하는 방법이다.
더 많은 메모리를 사용할 수 있다는 장점이 있지만, 디스크 공간이기 때문에 성능이 저하된다는 단점이 있다.

#### 1. ec2에 접속 후 swapfile에 메모리를 할당한다.

	sudo dd if=/dev/zero of=/swapfile bs=128M count=16

dd -> 파일 관련 유닉스 명령어
/dev/zero -> 데이터 스토리지 초기화 관련파일
bs -> 블록 크기 지정
count -> 횟수

![](https://velog.velcdn.com/images/goseungwon/post/2f55283d-55bc-464b-acf9-ffde0ecc7558/image.png)

이렇게 총 2.1GB의 스왑파일 생성을 한다.


#### 2. swapfile 접근권한 설정
	
    sudo chmod 600 /swapfile

#### 3. 메모리 파티션 설정

	sudo swapon /swapfile
/swapfile을 스왑 파티션으로 설정하고, 시스템 메모리 부족 상황에서 /swapfile을 스왑 공간으로 사용할 수 있게 설정한다.

#### 4. swapfile 마운트
/etc/fstab 파일에 한 줄을 추가한다.

	/swapfile swap swap defaults 0 0

fstab은 부팅시에 마운트할 파일 시스템과 파티션을 설정하는 파일이다. 

/swapfile을 스왑 파티션으로 설정하고, 부팅시 자동으로 마운트하도록 설정한다.

#### 5. 확인하기

free 명령어를 통해 할당된 메모리를 확인할 수 있다.
![](https://velog.velcdn.com/images/goseungwon/post/0d684df2-7e9a-4d02-8f0e-3d157592c74d/image.png)

이렇게 되면 시스템이 메모리 부족 상황에서 스왑 공간으로 사용된다.

<br>
<br>
<br>
<br>


참고

---

https://kth990303.tistory.com/361

## EC2 ↔️ RDS 연결
https://codesyun.tistory.com/303
### 진행이유
RDS의 Public Access를 불가능하게 설정했으므로, EC2와 RDS간 Access가 가능하도록 보안 그룹이 설정이 필요

### 연결 과정
1. EC2 보안 그룹 생성  
    - 유형: MYSQL/Aurora
    - 소스: 현재 사용하고 있는 인스턴스의 보안그룹 선택
2. RDS 수정
    - RDS의 보안그룹을 생성한 보안그룹으로 설정
    - 즉시 적용

### 결과


### 레퍼런스
- [EC2와 RDS 연결](https://codesyun.tistory.com/303)
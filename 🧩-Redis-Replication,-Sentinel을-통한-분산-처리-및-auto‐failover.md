## 문제 상황

단일 Redis 인스턴스에 과도한 부하가 발생하면 성능 저하 및 가용성 문제가 발생할 수 있고, 데이터 유실 문제가 발생할 수 있다는 점을 인지했습니다.

## 해결 방법

Redis Replication을 통해 마스터-레플리카(slave) 구조를 구축하여 부하를 분산시키기로 했습니다.

- 마스터: 데이터 쓰기 작업 담당
- 레플리카(slave): 마스터로부터 데이터를 복제받아 읽기 작업 담당

또한 센티넬을 사용해 자동으로 failover 할 수 있도록 설정하기로 했습니다.

## 테스트

![image](https://github.com/user-attachments/assets/fc997b24-1cc3-46f0-94df-a511054e7db6)

1. docker ps 입력으로 컨테이너 목록을 확인해보면 띄운 master 레디스와 replicas, 센티넬들이 잘 떠있는 것을 확인할 수 있습니다.

![image](https://github.com/user-attachments/assets/580d3755-9a6a-47e5-baee-f17d3555d075)


1. 현재 센티넬의 상태 보기
    - 포트번호(26379)를 명시해주고 redis-cli로 진입한 후, info sentinel 명령어를 입력하면 현재 sentinel의 정보를 볼 수 있습니다.
        - replica는 2개, sentinel은 3개
        - address IP는 마스터 레디스의 IP
2. auto-failover가 잘 되는지 확인
    
    ```bash
    docker stop redis-master
    ```
    
    - docker stop 명령어로 마스터 레디스를 stop 합니다.
    - info sentinel 명령어로 sentinel 정보를 확인하면, 아까와 다른 address 번호를 확인할 수 있습니다. (auto-failover 한 것)
    
![image](https://github.com/user-attachments/assets/cffb966b-2d17-4334-ace5-2ff94867d706)
3. 마스터 redis의 cli로 들어가 insert 테스트
    
![image](https://github.com/user-attachments/assets/e33cac5e-b2a9-4d4f-b099-4846d7925c19)
    - replica에서는 write 작업을 하지 못한다고 에러를 뱉어내며 마스터 레디스가 replica로 바뀐 걸 알 수 있습니다.
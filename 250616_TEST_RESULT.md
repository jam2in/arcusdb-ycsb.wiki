# arcus YCSB 성능 테스트

# 시험 1(client 1대, server 1대)

## 환경

- client: ncp-4c4-004(4core, 16GB)
- server: ncp-4c4-005(4core, 16GB)
- client 측 설정
    - workloadA 사용 (asyncGet-50%, replace-50%)
    - DataSet
        - 저장된 데이터 크기 : 하나당 크기가 100byte인 field로 10개로 구성된 데이터, 총 1KB
        - update 시, Operation 당 100byte 크기 data Set 사용
    - 미리 10,000개의 데이터를 저장 시킨 뒤, 부하 테스트 진행
    - client 측의 Thread 수는 24개로 설정
        - 004 장비 기준으로 스레드가 24개일 때가 client 측 최대 처리량(50K)으로 부하 가능
- 캐시 서버가 띄워진 장비의 대략적인 Network BandWidth 확인
    - 본 시험과 별개로 Network BandWidth 확인을 위해 load 연산을 가해보면 005 캐시 장비에서 47MB까지도 감당 가능

### Operation 기준 시험 결과

- Operation을 1,000,000개 부터 N배 씩, 늘려가며 부하 테스트 진행
- 1,000,000 Op
    - 초당 5만개 연산 처리량(client)
    - CPU 사용률 : 대략 350% 수준(user + system)
    - Net RX/TX bytes : 대략 초당 9MB 가량 발생
    - 캐시서버의 QOS : max 값이 4ms 수준
- 2,000,000 Op
    - 초당 5만개 연산 처리량(client)
    - CPU 사용률 : 대략 350% 수준(user + system)
    - Net RX/TX bytes : 대략 초당 9MB 가량 발생
    - 캐시서버의 QOS : max 값이 4ms 수준
- 4,000,000 Op
    - 초당 5만개 연산 처리량(client)
    - CPU 사용률 : 대략 350% 이상 (user + system)
    - Net RX/TX bytes : 대략 초당 9MB 가량 발생
    - 캐시서버의 QOS : max 값이 4ms 수준
- 9MB가 최대 bandwidth는 아닌 것으로 판단 → CPU 병목에 의해서 캐시 서버의 최대 성능을 확인하긴 어려운 상태

## 결론

ncp-4c4-004 장비 하나로는 대략 초당 50K의 연산을 보낼 수 있고, 005 장비의 캐시 서버는 이 때는 여유로운 상태이다. ncp-4c4-004의 CPU 바틀넥 때문에 하나의 장비로는 캐시 서버의 최대 성능을 확인하기 어렵다

# 시험 2 (client 2대, server 1대)

## 환경

- 장비 2대
    - ncp-4c4-004(4core, 16GB)
    - ncp-4c4-000(4core, 16GB)
- server: ncp-4c4-005(4core, 16GB)
- client 측 설정
    - workloadA 사용 (asyncGet-50%, replace-50%)
    - DataSet
        - 저장된 데이터 크기 : 하나당 크기가 100byte인 field로 10개로 구성된 데이터, 총 1KB
        - update Operation 당 100byte 크기 data Set 사용
    - 미리 10,000개의 데이터를 저장 시킨 뒤, 부하 테스트 진행
    - client 측의 Thread 수는 24개로 설정 (24개일 때가 client 측 최대 처리량으로 부하 가능)

### Operation 기준 시험 결과

- 각 장비마다 Operation을 20,000,000개를 보내도록 테스트 실시
- 기존에 Load된 데이터는 10,000개
- CPU 사용률(user + systme)
    - 000 장비의 CPU 사용률를 약 310%
    - 004 장비의 CPU 사용률은 약 320%
    - 각각의 장비를 개별로 테스팅 할 때보다 CPU 사용률이 조금씩 떨어지는 현상 발생
- client 요청 처리량
    - 004 장비는 초당 약 45K (약 5K 감소)
    - 000 장비는 초당 약 35K (약 5K 감소)
- 000: TX Bytes 초당 6MB, 004 : TX Bytes 초당 7MB
    - CPU 사용률과 마찬가지로 000 장비와 004 장비 모두 개별로 테스팅 할 때보다 Tx Byte 값 소량 감소
    - 총 13MB 수준으로 005 장비에서 network Bandwidth가 부하가 걸리지는 않았음
- 캐시 서버는 약 80K 정도의 초당 요청량을 처리 중
- 캐시 서버 메트릭
    - KV Op 연산 처리량 초당 80K
    - CPU는 대략 200% 하회하는 수준으로 사용
    - 해당 구간 QOS 및 HB를 보면 캐시서버가 바쁜 상태는 아닌것으로 보임
    
    <img width="1054" height="223" alt="image" src="https://github.com/user-attachments/assets/0d6985f8-31fe-4bc0-a4cc-8824b48aa12d" />

    

## 결론

 CPU 사용률은 client 측 장비들과 캐시 서버 장비도 여유로운 상태이고, Network Bandwidth도 여유롭다고 판단된다. 캐시 서버 메트릭 또한 최대 부하(대략 90K)까지는 감당이 가능한 상태이다. 아마 캐시 서버의 스레드(4개)가 온전히 하나의 client 장비에 의해서만 동작하는 경우에 비해 N개의 client 측 장비에 의해 공유되어서 사용 될 때 좀 더 처리량이 떨어질 수 밖에 없을 것이라고 생각된다.

 최종적인 테스트 결과에 따르면 대략 90K까지는 캐시 서버가 감당 가능한 부하인데, 이를 본 시험환경에서 확인하기 위해 기존 개수인 당 20,000,000개가 아닌 50,000,000개 만큼의 부하와 스레드를 32개로 늘려서 테스트해보았다. 이때 캐시 서버의 처리량이 88K 까지도 증가한다.

결론적으로 본 시험환경에서는 캐시 서버에는 부하를 더 넣을 수 있는 상태이다.

# 시험 3 (client 3대, server 1대)

## 환경

- 장비 3대
    - ncp-4c4-000(4core, 16GB)
    - ncp-4c4-001(4core, 16GB)
    - ncp-4c4-004(4core, 16GB)
- server: ncp-4c4-005(4core, 16GB)
- client 측 설정
    - workloadA 사용 (asyncGet-50%, replace-50%)
    - DataSet
        - 저장된 데이터 크기 : 필드 하나당 크기가 100byte인 field로 10개로 구성된 데이터, 총 1KB
        - update Operation 당 100byte 크기 data Set 사용
    - 미리 10,000개의 데이터를 저장 시킨 뒤, 부하 테스트 진행
    - client 측의 Thread 수는 24개로 설정 (24개일 때가 client 측 최대 처리량으로 부하 가능)

### Operation 기준 시험 결과

- 각 장비마다 Operation을 20,000,000개를 보내도록 테스트 실시
- 기존에 Load된 데이터는 10,000개
- CPU 사용률(user + system) → 000,001 장비는 다른 process들도 다량 구동된 상태
    - 000 장비 : 250%
    - 001 장비 : 280%
    - 004 장비 : 230%
    - 각각의 장비를 개별로 테스팅 할 때보다 CPU 사용률이 조금씩 떨어지는 현상 발생
- client 요청 처리량
    - 000 : 초당 약 28K
    - 001:  초당 약 25K
    - 004 : 초당 약 35K
- Network Bandwidth (TX Bytes)
    - 000 : 5MB
    - 001 : 5MB
    - 004 : 6MB
    - 005 장비(RX Bytes) : 평균적으로 14MB
- 캐시 서버는 약 90K 정도의 초당 요청량을 처리 중
- 캐시 서버 메트릭
    - CPU는 대략 230% 하회하는 수준으로 사용
    - 해당 구간 QOS 및 HB를 보면 캐시서버가 그래도 감당할만한 수준의 부하인것으로 보임
    
    <img width="1054" height="223" alt="image" src="https://github.com/user-attachments/assets/cd5a7ada-d09e-47df-8744-767ce776f152" />


## 결론

QOS 값이 조금씩 튀는것과 HB 값이 불규칙한것으로 미루어 보았을 때, 현재 장비 스펙에서 90K 수준이 캐시 서버 하나가 처리할 수 있는 최대 부하인것으로 추론 가능함

# 시험 4 (client 4대, server 1대)

## 환경

- 장비 4대
    - ncp-4c4-000(4core, 16GB)
    - ncp-4c4-001(4core, 16GB)
    - ncp-4c4-002(4core, 16GB)
    - ncp-4c4-004(4core, 16GB)
- server: ncp-4c4-005(4core, 16GB)
- client 측 설정
    - workloadA 사용 (asyncGet-50%, replace-50%)
    - DataSet
        - 저장된 데이터 크기 : 하나당 크기가 100byte인 field로 10개로 구성된 데이터, 총 1KB
        - update Operation 당 100byte 크기 data Set 사용
    - 미리 10,000개의 데이터를 저장 시킨 뒤, 부하 테스트 진행
    - client 측의 Thread 수는 24개로 설정 (24개일 때가 client 측 최대 처리량으로 부하 가능)

### Operation 기준 시험 결과

- 각 장비마다 Operation을 20,000,000개를 보내도록 테스트 실시
- 기존에 Load된 데이터는 10,000개
- CPU 사용률(user + system) → 004 장비는 제외한 장비들은 다른 process들도 다량 구동된 상태
    - ncp-4c4-000(4core, 16GB) : 200%
    - ncp-4c4-001(4core, 16GB) : 250%
    - ncp-4c4-002(4core, 16GB) : 250%
    - ncp-4c4-004(4core, 16GB) : 190%
- client 요청 처리량
    - 000 : 초당 약 22K
    - 001:  초당 약 21K
    - 001:  초당 약 20K
    - 004 : 초당 약 30Kqq
- Network Bandwidth (TX Bytes)
    - 000 : 4MB
    - 001 : 5MB
    - 002 : 5MB
    - 004 : 5MB
    - 005 장비(RX Bytes) : 평균적으로 14MB
- 캐시 서버는 약 90K 정도의 초당 요청량을 처리 중
- 캐시 서버 메트릭
    - CPU는 대략 230% 하회하는 수준으로 사용
    - 해당 구간 QOS 및 HB를 보면 캐시서버가 굉장히 불규칙적으로 메트릭이 수집되고 있음
    
    <img width="1054" height="223" alt="image" src="https://github.com/user-attachments/assets/1a723478-85e4-4826-bb96-543eebf2cd23" />


## 결론

장비 3개를 통해 부하를 가했을 때와, 장비 4개를 통해 부하를 가했을 때 캐시 서버 장비의 처리량은 대략 90K 수준으로 별반 다르지 않다. 그리고 장비 4개의 시험에서 캐시 서버의 QOS 및 HB 값이 튀는것으로 보아 바쁜상태임을 확인할 수 있다. 결론적으로 현재 장비 스펙에서 대략 90K ~ 100K 사이 정도의 부하를 감당할 수 있는것을 판단된다.
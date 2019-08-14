# Ciruit Breaker

상황별로 구분할 수가 있는지? Egress 로 구분 가능한지?<br>
`virtualService` Service 가 istio 내에서 라우팅되는 규칙을 정의<br>
`destinationRule` virtualservice 라우팅이 발생하고 request 에 적용될 정책 구성. DR의 host는 Service registry 의 name 과 같은데 k8s 는 service의 이름이나 ServiceEntry 로 정의한 값이다. 혼동을 피하기 위해 host는 항상 full feature로 작성한다.<br>

## why istio?
최소한의 변경 혹은 코드 변경 없이 로드밸런싱, 종단 인증, 모니터링, 라우팅을 쉽게 처리한다.

## egress (optional feature)
외부 서비스를 사용하기 위해 Envoy 를 사용하면 timeout, 재시도, 서킷 과 과 같은 Failure recovery 기능을 추가할 수 있다.

istio-enabled 된 서비스의 모든 outbound는 envoy를 통하기 때문에 구성에 따라 트래픽 통과 여부가 결정된다. 

## Traffic Contol
모든 인스턴스에 문제가 생긴다면 503(from upstream) 을 반환하고, 응용프로그램은 적절히 처리해야 한다.

Envoy가 반환한 response code 는 upstream 서비스의 반환값과 구분되지 않는다. 즉, Envoy는 Appl 레벨과 완전히 분리된다. 

## Cuicuit Breaker Sample

서비스를 호출할때 적용될 Circuit 을 Destination Rule 에 설정한다.

> mTLS 설정이 되어 있다면, `mode:ISTIO_MUTUAL` 을 반드시 추가한다.

```bash
$ kubectl apply -f - <<EOF
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: httpbin
spec:
  host: httpbin
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 1				# 동접자 제한
      http:
        http1MaxPendingRequests: 1		# 동접자 제한
        maxRequestsPerConnection: 1
    outlierDetection:
      consecutiveErrors: 1
      interval: 1s
      baseEjectionTime: 3m
      maxEjectionPercent: 100
EOF
```

`fort.io`라는 도구로 부하를 줄 수 있는데, 이건 선택사항이니까..

부하를 넣어보면 동접이 2이상일 경우, 503 code 를 일부 주는 걸 볼 수 있다.

아웃라이어 탐지란 오류나 outlier 를 탐지하는걸 말하는데; 문제가 있는 컨테이너를 아에 제외해 버리는 전략을 쓴다. 

결국 잘 동작하지 않는다 라는 공통적인 문제를 검출한다. 지연에 의한 장애가 전파 되지 않는 것을 기본 목적으로 한다. 

httpMaxRequestsPerConnection 은 컨테이너에 동시 연결 수라고 보면 됨. 발생할 경우 503이 발생 함.

sleepWindow는 얼마간 eject 시킬건지, half-open 에 대한 시간을 나타낸다. 그리고 periodic request 를 발생시킨다. 503 code 에 대한 처리 로직은 Appl. 의 영역으로 반드시 제공해야 합니다. 상황에 따라 다양한 전략을 사용하세요. 때론 아무 처리를 안하는 것이 나을때도 있지만 권장하진 않는다.

maxEjectionPercent 은 outlierDetection 될 경우 최대로 pool에서 제거할 비율이다. 100으로 하면 pool 전부를 제거한다.

minHealthPercent 는 outlierDetection 이 동작할 최소 비율이다. 기본값은 50인데 예를들어 3개의 POD이 있고 2개가 건강하다면 outlierDetection은 동작한다. 여기서 한개가 추가 검출되어 Eject 되었다면 outlierDetection 은 중단되게 된다. 중단 된 이후로는 더이상 eject 되지 않을 것이므로 3개 POD에 다 문제가 있다고 하더라도 요청은 들어가게 된다.

성공률을 가지고도 이상치 탐색이 가능한데,

**enforcing_success_rate** 은 성공률로 이상치 탐지가 되었을때 eject 될 확률이다. 기본값은 100으로 검출시 즉시 eject한다.

**success_rate_minimum_hosts** 은 성공률 이상치 탐지에 필요한 최소 업스트림의 수이다.

**success_rate_request_volume** 은 성공률 이상치 탐지에 필요한 interval동안 최소 요청수이다.





별도 회로 차단기 없이도 모든 pool 에 실패된다면 503을 return 한다. 결론적으로 envoy 이 503 코드는 서비스가 실패했을때의 503 코드와 별도 구분하지 않는다.

outlier 검출은 5xx 코드에 대해 각 개별 호스트별로 작동(api 별 아님) 하게 된다. 



```yaml
spec:
  host: reviews.prod.svc.cluster.local
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100				# 100개의 연결
      http:
        http2MaxRequests: 1000			# http2 동시 요청 1000개
        maxRequestsPerConnection: 10	# 연결당 요청은 10개까지
    outlierDetection:
      interval: 5m						# 5분 동안 모니터링을 해서  
      consecutiveErrors: 7				# 7번 연속 5xx 리턴시에
      baseEjectionTime: 15m				# 15분간 풀 제외(자주 배출될 수록 증가됨)
```
* 코드샘플은 금요일에..

# Application 에서의 Circuit
지금까지는 Istio 입장에서의 Circuit 을 알아보았다. 단순 fail-fast 가 아닌 이상 Appl 레벨의 개발이 필요할 수 밖에 없다. 결국 fallback 은 어떤 식으로 구현하든 503 코드에 대해 작성해주면 된다. 이때, 굳이 맨 앞 단에서 이게 서킷에 의한 응답인지 알 필요가 없다. MSA 는 각 서비스가 독립적이며, 블랙박스이기 때문이다.

예를 들면, A-service 에서 DB에 대한 접속에 문제가 발생하여 서킷이 발생한다면, 그에 대한 처리는 A-service 에서 비어있는 데이터 혹은, 이전에 캐싱되어 있는 데이터, 적절한 에러 메시지(일시적 사용 불가), 에러 코드 정도로 볼 수 있는데, Client 입장에서는 response 를 받았다면 정상 응답인 거고 그에 대해 적절한 판단은 client 몫이기 때문이다.

JWT만으로 인증/인가를 처리한다면 세션 문제에서 자유로워 지며, redis 동기화 문제도 피할 수 있다. 그럼 모든 서비스에서는 JWT 에 대한 복호화가 제공되어야 하며, 토큰 기반 통신을 하게 된다. 이러면 BFF, GW간의 세션 동기화 문제도 해결된다. GW에서 Filter 하는 역할이 인증/인가, routing, rate-limiting 이라면 이는 앞단의 ingresss-gateway 로 가능할 거라 본다.

## 테스트 케이스
여러개의 POD 이 구동중이라고 가정하고 시작한다.

- 전체 POD 에 동일한 에러가 발생했을 때,
- 특정 POD 에만 에러를 발생시킬 때
- Legacy 에 대한 에러가 발생한 경우,(ex. redis)


## envoy response code
- 429: rate limiting
- 504: timeout
- 503: <body> no healthy upstream 클러스터 내에서 host 가 없을떄
- 503: <body>upstream connect error or disconnect/reset before headers. 호스트 응답 없음
- 503: <header>`x-envoy-overloaded: true` 서킷 브레이커 오픈
- 404: 404

5xx는 circuit 대상이므로, 지속 발생시 503으로 서킷이 오픈된다.

---

## 테스트 환경
1. 자체 테스트 환경(response, delay, type)
2. redhat istio-tutorial 환경

## redhat istio-tutorial 기반 테스트
> 자체 구현과 방식은 동일하지만 yml 등이 다를 수 있으므로, 이를 먼저 확인한다. 테스트는 결론이 아닌 가설을 나열하고 순서대로 검증한다.

###  동작 환경
다양한 언어 환경을 제공하지만 springboot 환경만을 사용한다. jaeger 를 사용하는데 Dockerfile 을 사용할 경우, `JAEGER_SERVICE_NAME`이 등록되지만 jib 를 사용할 경우 별도로 넣어주거나 deployment 를 사용하여 주입하도록 한다.

### 호출 순서
gateway를 통해 `/customer`를 호출하면 `preference`, `recommendation`을 호출한다. `recommendation`은 2개 버전을 띄워두고 테스트한다. (기존 소스에서는 버전을 수정하여 새로운 이미지를 생성하는데 deployment의 버전을 가져오도록 수정한다.)

### 테스트 1
> service, deploy 만 배포하고 v1만을 503 return 하도록 변경 테스트

#### 과정
1. `customer` 접근을 위한 `gateway` 와 각 서비스 `deploy`, `service`만을 배포한 후 테스트 한다.
2. while curl 로 반복 호출하여 로그를 확인한다.
3. v1, v2 가 골고루 호출되는 걸 확인한다.
4. v1 을 503 을 리턴하도록 로컬 변수를 업데이트 한다.(`curl http://localhost:8080/misbehave`)
5. v2 호출만 있는 걸 확인한다.

```
customer => preference => recommendation v2 from '6797755677-m2nm5': 1
customer => preference => recommendation v1 from '78b86f996d-vf42n': 1
customer => preference => recommendation v1 from '78b86f996d-vf42n': 2
customer => preference => recommendation v1 from '78b86f996d-vf42n': 3
customer => preference => recommendation v2 from '6797755677-m2nm5': 2

v1> curl http://localhost:8080/misbehave
Next request to / will return a 503

customer => preference => recommendation v2 from '6797755677-m2nm5': 3
customer => preference => recommendation v2 from '6797755677-m2nm5': 4
customer => preference => recommendation v2 from '6797755677-m2nm5': 5
customer => preference => recommendation v2 from '6797755677-m2nm5': 6
customer => preference => recommendation v2 from '6797755677-m2nm5': 7

```
#### 결과에 따른 가설
1. dr,vs 가 없어도 istio-proxy를 호출하며 골고루 호출된다.
2. misbehave 상태는 무조건 503(서버 응답 오류) 를 주게 된다. 곧바로 호출 로그에서 v1을 배제한다. 503을 return하고 retry 하는걸로 보인다. (debug  로그에서 실제 호출됨)

### 테스트 2
> v1, v2 를 둘다 503으로 변경할 경우

#### 결과
아주 빠르게 20번 정도의 retry 를 하는걸로 보임. 더이상 retry 를 못한 상태에서는 503 response 로 전달함

### 테스트 3
> dr, vs 에 circuit 설정을 포함하여 테스트 (v1: 50, v2: 50)

#### 과정
1. `kubectl apply -f virtual-service-recommendation-v1_and_v2_50_50.yml`
2. `kubectl apply -f destination-rule-recommendation_cb_policy_pool_ejection.yml`
```
NAME                                           AGE
gateway.networking.istio.io/customer-gateway   20m

NAME                                                 HOST             AGE
destinationrule.networking.istio.io/recommendation   recommendation   14s

NAME                                                  GATEWAYS             HOSTS              AGE
virtualservice.networking.istio.io/customer-gateway   [customer-gateway]   [*]                20m
virtualservice.networking.istio.io/recommendation                          [recommendation]   30s
```
3. v1 의 misbehave를 호출하여 503을 리턴하도록 한다.
4. 호출하여 로그를 확인한다.

```
customer => preference => recommendation v2 from '6797755677-x5ll4': 6

# 아래는 1회 호출시 v1 에 대한 retry 결과를 보여줌

2019-08-14 06:18:12.773 DEBUG 1 --- [nio-8080-exec-2] c.r.d.d.r.RecommendationController       : recommendation service ready to return
2019-08-14 06:18:12.773 DEBUG 1 --- [nio-8080-exec-2] c.r.d.d.r.RecommendationController       : Misbehaving 11
2019-08-14 06:18:12.788 DEBUG 1 --- [nio-8080-exec-3] c.r.d.d.r.RecommendationController       : recommendation request from 78b86f996d-zb6l6: 12
2019-08-14 06:18:12.788 DEBUG 1 --- [nio-8080-exec-3] c.r.d.d.r.RecommendationController       : recommendation service ready to return
2019-08-14 06:18:12.788 DEBUG 1 --- [nio-8080-exec-3] c.r.d.d.r.RecommendationController       : Misbehaving 12
2019-08-14 06:18:12.849 DEBUG 1 --- [nio-8080-exec-4] c.r.d.d.r.RecommendationController       : recommendation request from 78b86f996d-zb6l6: 13
2019-08-14 06:18:12.849 DEBUG 1 --- [nio-8080-exec-4] c.r.d.d.r.RecommendationController       : recommendation service ready to return
2019-08-14 06:18:12.849 DEBUG 1 --- [nio-8080-exec-4] c.r.d.d.r.RecommendationController       : Misbehaving 13
```

#### 결과에 따른 추론
1. v1을 총 3회 호출(2회 retry)하고, v2를 호출하여 200 정상 return 한다.
2. circuit 에 의해 ejection 된 걸로 보이진 않음

### 테스트 4
> 전발받은 자료와 동일하게 connecionPool 까지 넣어서 테스트 하도록 함 (dr 만 변경)

```
customer => preference => recommendation v2 from '6797755677-x5ll4': 115
customer => preference => recommendation v2 from '6797755677-x5ll4': 116
customer => preference => recommendation v2 from '6797755677-x5ll4': 117
customer => preference => recommendation v2 from '6797755677-x5ll4': 118

v1> behave 200OK 처리

customer => preference => recommendation v1 from '78b86f996d-zb6l6': 353
customer => preference => recommendation v1 from '78b86f996d-zb6l6': 354
customer => preference => recommendation v1 from '78b86f996d-zb6l6': 355
customer => preference => recommendation v1 from '78b86f996d-zb6l6': 356
customer => preference => recommendation v2 from '6797755677-x5ll4': 119
customer => preference => recommendation v2 from '6797755677-x5ll4': 120
customer => preference => recommendation v1 from '78b86f996d-zb6l6': 357
customer => preference => recommendation v2 from '6797755677-x5ll4': 121
customer => preference => recommendation v1 from '78b86f996d-zb6l6': 358
customer => preference => recommendation v2 from '6797755677-x5ll4': 122
customer => preference => recommendation v2 from '6797755677-x5ll4': 123
```

#### 결과에 따른 추론
v1 의 count 가 한참 높은 걸로 v1 이 지속 반복적으로 호출된 걸로 판단된다.

### 결론
1. 503 을 받게 되면 retry 를 한다.
2. 

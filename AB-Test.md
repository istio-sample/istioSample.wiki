A/B Test 환경 구축을 위한 Istio 설정

* Virtual Service
* Destination Rule

# 1. 구현 개요
- index.html 화면에서 사용자 구분을 위한 로그인 mock 버튼 구현
- 로그인시 cookie 에 user-group=A 또는 user-group=B 값이 생성된다.
- 이후 go product page 버튼 클릭시 사용자 별 서로 다른 화면 UI 와 컨텐츠가 보여진다.
- front ms 는 화면 UI 를 담당하고 있으며,
  product ms 는 상품 정보 조회를 담당하고 있다.
- product page 버튼 클릭시 front ms 에서는 product ms 호출하여 상품 정보를 가져오며, 가져온 정보로 화면을 생성 노출 한다.
- ab test e2e (end to end) 테스트를 위하여, front ms 에서는 v1/v2 2개의 pod 가 존재하며 서로 다른 ui를 노출 시킴.
- product ms 또한 v1/v2 2개의 pod 가 존재하며 서로 다른 상품 정보를 return 한다.
- 목표 : <br/>그룹 A (user-group) 사용자 접근시 front v1에 해당하는 ui 와 product v1에 해당하는 상품 정보 노출.
        <br/>그룹 B (user-group) 사용자 접근시 front v2에 해당하는 ui 와 product v2에 해당하는 상품 정보 노출.
        <br/>_위 목표를 위한 별도의 routing 관련 코딩은 제거 혹은 최소화_

# 1. 프로세스 Flow
![](https://user-images.githubusercontent.com/10297110/63013731-e0280800-bec7-11e9-9668-dfdd45c1c096.png)

# 2.상세 설정
* Gateway는 변경 설정 없이 Default 로 사용
## VirtualService - front
    apiVersion: networking.istio.io/v1alpha3
    kind: VirtualService
    metadata:
      name: front
      namespace: foo
    spec:
      hosts:
      - "*"
      gateways:
      - front-gateway
      http:
      - match:
        - uri:
            prefix: /product
          headers:
            cookie:
              regex: "^(.*?;)?(user-group=A)(;.*)?$"
        route:
        - destination:
            port:
              number: 8080
            host: front.foo.svc.cluster.local
            subset : v1
      - route:
        - destination:
            port:
              number: 8080
            host: front.foo.svc.cluster.local
            subset : v2
- cookie 내 user-group=A 값이 있는 경우 subset v1 을 라벨링 하여 front service 로 라우팅
- 그외의 경우 subset v2 을 라벨링 하여 front service 로 라우팅
## DestinationRule - front
    apiVersion: networking.istio.io/v1alpha3
    kind: DestinationRule
    metadata:
      name: front
      namespace: foo
    spec:
      host: front.foo.svc.cluster.local
      subsets:
        - name: v1
          labels:
            version: v1
        - name: v2
          labels:
            version: v2
- Deploy api version v1 / v2 를 service entry 추가하여,
- subset v1 으로 front service 진입시 v1 deploy 로 라우팅
- subset v2 으로 front service 진입시 v2 deploy 로 라우팅
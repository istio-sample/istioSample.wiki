A/B Test 환경 구축을 위한 Istio 설정을 검증함.

# 목차
* [Keyword](https://github.com/istio-sample/istioSample/wiki/AB-Test#keyword)
* [검증 개요](https://github.com/istio-sample/istioSample/wiki/AB-Test#검증-개요)
* [검증 Appl. 프로세스 Flow](https://github.com/istio-sample/istioSample/wiki/AB-Test#검증-appl-프로세스-flow)
* [검증 Appl. 테스트 방법](https://github.com/istio-sample/istioSample/wiki/AB-Test#검증-appl-테스트-방법)
* [상세 설정](https://github.com/istio-sample/istioSample/wiki/AB-Test#상세-설정)
   * [Front 상세 설정](https://github.com/istio-sample/istioSample/wiki/AB-Test#front-상세-설정)
   * [Product 상세 설정](https://github.com/istio-sample/istioSample/wiki/AB-Test#product-상세-설정)
* [Spec.변경 요소 요약](https://github.com/istio-sample/istioSample/wiki/AB-Test#spec변경-요소-요약)
* [A/B Test - Git branch 전략](https://github.com/istio-sample/istioSample/wiki/AB-Test#ab-test---git-branch-전략)
* [추가 검증 필요](https://github.com/istio-sample/istioSample/wiki/AB-Test#추가-검증-필요)
***

# Keyword
* Virtual Service config.
   * match http cookie
   * subset
   * sourceLabels
* Destination Rule config.
   * subset
* reference
   * [istio.traffic-management](https://istio.io/docs/concepts/traffic-management/)
   * [istio.request-routing](https://istio.io/docs/tasks/traffic-management/request-routing/)

# 검증 개요
- index.html 화면에서 사용자 구분을 위한 로그인 mock 버튼 구현
- 로그인시 cookie 에 user-group=A 또는 user-group=B 값이 생성된다.
- 이후 go product page 버튼 클릭시 사용자 별 서로 다른 화면 UI 와 컨텐츠가 보여진다.
- front ms 는 화면 UI 를 담당하고 있으며,
  product ms 는 상품 정보 조회를 담당하고 있다.
- product page 버튼 클릭시 front ms 에서는 product ms 호출하여 상품 정보를 가져오며, 가져온 정보로 화면을 생성 노출 한다.
- ab test e2e (end to end) 테스트를 위하여, front ms 에서는 v1/v2 2개의 pod 가 존재하며 서로 다른 ui를 노출 시킴.
- product ms 또한 v1/v2 2개의 pod 가 존재하며 서로 다른 상품 정보를 return 한다.
- 목표 
   - 그룹 A (user-group) 사용자 접근시 front v1에 해당하는 ui 와 product v1에 해당하는 상품 정보 노출.
   - 그룹 B (user-group) 사용자 접근시 front v2에 해당하는 ui 와 product v2에 해당하는 상품 정보 노출.
   - _위 목표를 위한 별도의 routing 관련 코딩은 제거 혹은 최소화_

# 검증 Appl. 프로세스 Flow
![](https://user-images.githubusercontent.com/10297110/63013731-e0280800-bec7-11e9-9668-dfdd45c1c096.png)

# 검증 Appl. 테스트 방법
* k8s 및 istio 설치 되었다는 가정하에 기술한다.
* 테스트 환경
   * OSX - Mojave v10.14.6
   * Docker - v18.09.2, build 6247962
   * minikube - v0.30.0
   * istio - v1.1.1
1. Front/Product MS : Deployment/Service 배포
```bash
# front v1 용 docker image build 및 배포 (branch : master)
cd ../front/
mvn clean package -e -U -Dmaven.test.skip=true
docker build . --tag mura2393/istio-front # mura23393 > upload 가능한 docker repository 변경 필요
docker push mura2393/istio-front # mura23393 > upload 가능한 docker repository 변경 필요

# front v2 용 docker image build 및 배포 (branch : master-a)
cd ../front/
mvn clean package -e -U -Dmaven.test.skip=true
docker build . --tag mura2393/istio-front-v2 # mura23393 > upload 가능한 docker repository 변경 필요
docker push mura2393/istio-front-v2 # mura23393 > upload 가능한 docker repository 변경 필요

# front v1/v2 용 service/deploymeny 배포 (branch : master-a)
kubectl apply -f ./k8s/choi.sw/front.yml

------------
# product v1 용 docker image build 및 배포 (branch : master)
cd ../product/
mvn clean package -e -U -Dmaven.test.skip=true
docker build . --tag mura2393/istio-product # mura23393 > upload 가능한 docker repository 변경 필요
docker push mura2393/istio-product # mura23393 > upload 가능한 docker repository 변경 필요

# product v2 용 docker image build 및 배포 (branch : master-a)
cd ../product/
mvn clean package -e -U -Dmaven.test.skip=true
docker build . --tag mura2393/istio-product-v2 # mura23393 > upload 가능한 docker repository 변경 필요
docker push mura2393/istio-product-v2 # mura23393 > upload 가능한 docker repository 변경 필요

# product v1/v2 용 service/deploymeny 배포 (branch : master-a)
kubectl apply -f ./k8s/choi.sw/front.yml
```

2. DestinationRule 배포
```bash
# front/product 용 DestinationRule 배포 (branch : master-a)
kubectl apply -f ./k8s/choi.sw/destination_ab.yml # front-DestinationRule
kubectl apply -f ./k8s/choi.sw/destination_ab_product.yml # product-DestinationRule 
```

3. Gateway 및 Virtual Service 배포
```bash
# Gateway 및 front/product 용 Virtual Service 배포 (branch : master-a)
kubectl apply -f ./k8s/choi.sw/gateway_ab.yml
```

4. 브라우저를 통한 테스트
* http://{minikube-ip}:31380/
* CI/CD - A/B TEST E2E 하단 Login 버튼을 통해 usergroup Cookie 설정 가능
   * 설정되는 Cookie 는 브라우저 리소스 탭에서 확인 가능
* usergroup 설정 후 하단 Go Product Page 버튼 클릭을 통해 상품 상세 페이지 이동
   * 설정한 usergroup에 따라 서로 다른 상품 상세 UI (Front 처리) 및 상세 정보 (Product 처리) 확인 가능
   * prodcut v1 용 상품 상세 정보 : product-info version 1 contents
   * prodcut v2 용 상품 상세 정보 : product-info version 2 contents
![](https://github.com/istio-sample/istioSample/blob/master/.wiki/ab_test_capture.png?raw=true)
***
# 상세 설정
* [Front 상세 설정](https://github.com/istio-sample/istioSample/wiki/AB-Test/_edit#front-상세-설정)
* [Product 상세 설정](https://github.com/istio-sample/istioSample/wiki/AB-Test/_edit#product-상세-설정)

# Front 상세 설정
* Gateway는 변경 설정 없이 Default 로 사용
* Service는 변경 설정 없이 Default 로 사용
## VirtualService config. - front
[gateway_ab.yml](https://github.com/istio-sample/istioSample/blob/master-a/k8s/choi.sw/gateway_ab.yml)
- cookie 내 user-group=A 값이 있는 경우 subset v1 을 라벨링 하여 front service 로 라우팅
- 그외의 경우 subset v2 을 라벨링 하여 front service 로 라우팅
```yaml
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
```

## DestinationRule config. - front
- Deploy api version v1 / v2 를 service entry 추가하여,
- subset v1 으로 front service 진입시 v1 deploy 로 라우팅
- subset v2 으로 front service 진입시 v2 deploy 로 라우팅
[destination_ab.yml](https://github.com/istio-sample/istioSample/blob/master-a/k8s/choi.sw/destination_ab.yml)
```yaml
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
```

## Deployment config. - front
- 각기 다른 버전 (v1/v2) 의 deploy 배포.
- deploy 배포시 name은 동일 할 수 없으므로 각각 version명을 붙여서 배포.
- label 내 app 명은 동일하게 작성하되 버전은 배포되는 appl에 따라 버전 병시
- service는 단일 배포 하며 배포된는 deploy는 label(app) 명으로 단일 지정하여 v1/v2 deploy를 모두 바라보게 한다.
- 따라서 service는 바라보는 deploy 가 2개가 되는데, 이는 위 destination rule 내 subset 정의에 의해 실제 라우팅되는 deploy가 결정됨.
[front.yml](https://github.com/istio-sample/istioSample/blob/master-a/k8s/choi.sw/front.yml)
```yaml
#Front - Setvice YAML Spec.
apiVersion: v1
kind: Service
metadata:
  name: front
  namespace: foo
  labels:
    app: front
spec:
  ports:
    - port: 8080
      targetPort: 8080
      name: http
  selector:
    app: front
```
```yaml
#Front v1 - Deployment YAML Spec.
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: front-v1
  namespace: foo
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: front
        version: v1
    spec:
      containers:
        - name: front
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: istio
          image: mura2393/istio-front:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080
```
```yaml
#Front v2 - Deployment YAML Spec.
apiVersion: extensions/v1beta1
kind: Deployment
metadata:
  name: front-v2
  namespace: foo
spec:
  replicas: 1
  template:
    metadata:
      labels:
        app: front
        version: v2
    spec:
      containers:
        - name: front
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: istio
          image: mura2393/istio-front-v2:latest
          imagePullPolicy: Always
          ports:
            - containerPort: 8080

```

# Product 상세 설정
* Product Appl. 은 internal 호출만 제공하므로 Gateway 설정은 안함.
* Front 쪽과 차이가 나는 Virtual serevice spec.에 대해서만 기술한다.
  (유사한 schem 을 사용하는 DestinationRule/Service/Deployment spec은 별도 기술하지 않는다.)
   * Product-Destinationrule Spec. : [destination_ab_product.yml](https://github.com/istio-sample/istioSample/blob/master-a/k8s/choi.sw/destination_ab_product.yml)
   * Product-Service/Deployment Spec. : [product.yml](https://github.com/istio-sample/istioSample/blob/master-a/k8s/choi.sw/product.yml)
## VirtualService config. - product
[gateway_ab.yml](https://github.com/istio-sample/istioSample/blob/master-a/k8s/choi.sw/gateway_ab.yml)
- e2e 라우팅 구현을 위해 sourceLabels 속성 사용
- sourceLabels : product를 호출한 app 의 label에 따라 subset 을 지정. front v1 > product v1 또는 front v2 > product v2 로 라우팅 (버전 형식의 label 사용 안해도 됨.)
```yaml
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: product
  namespace: foo
spec:
  hosts:
  - product.foo.svc.cluster.local
  http:
  - match:
    - sourceLabels:
        app: front
        version: v1
    route:
    - destination:
        port:
          number: 9090
        host: product.foo.svc.cluster.local
        subset : v1
  - route:
    - destination:
        port:
          number: 9090
        host: product.foo.svc.cluster.local
        subset : v2
```
# Spec.변경 요소 요약
* 결론
   * (A/B Test 적용할) MS 별 Destination Rule : A/B Test 종료시 B에 해당하는 라우팅 라벨 변경 (B>A) 필요
   * (A/B Test 적용할) MS 별 Deployment : A/B Test 시작 또는 종료시 배포되는 Appl. 이 해당 하는 라벨 (A or B) 설정 필요
## VirtualService
```yaml
---
# subset 설정 조건
# a/b 테스트의 조건이 되는 쿠키/헤더 내 구분자 - a/b 테스트 요건에 따라 가변형 가능성 높음
    - uri:
        prefix: /product #subset 설정 조건 : uri 한정
      headers:
        cookie:
          regex: "^(.*?;)?(user-group=A)(;.*)?$" #subset 설정 조건 : 쿠키/헤더 내 구분자
---
# subset 값을  a/b 테스트 기간이냐 아니냐에 따라 설정 변경 할 필요는 없어 보임.
# a/b test 안하는 동안은 해당 설정 빼지 않고 default = v1 이라는 개념을 사용하여 default 값 유지.
# header setting logic 에서 v2 에 대한 설정이 없다고 가정하면 v1으로의 유입만 있음 > v2 설정 있다고 해도 라우팅 되지 않음.
# 혹은 header setting logic 을 유지하더라도 destination 설정내 subset 별 라우팅 설정으로 대체 가능해 보임.
    route:
    - destination:
        ...
        subset : v1
  - route:
    - destination:
        ...
        subset : v2
```
## Destination Rule
```yaml
---
# 라벨을 MS의 버전으로 하면 신규 버전 배포시마다 하기 버전 정보도 바꾸어야 함.
# 버전 외에 lebel type : aType/bType 의 상징적인 값으로 한다면 버전 변경에 따른 변경도는 없어 보임.
# but, A/B Test 종료시, v2 쪽 라우팅 되는 라벨은 변경 필요. (v1 이나 v2 가 모두 같은 곳을 바라바야 되므로 (aType)
    - name: v1
      labels:
        version: v1
    - name: v2
      labels:
        version: v2 or v1
```
## Deployment 
```yaml
---
# Destination Rule 은 subset 별 deploy의 label 기준 라우팅 수행하므로,
# 빌드된 이미지 deploy 시 라벨 값을 달리 설정 배포 해야됨.
      labels:
        app: front
        version: v1
        type : aType or bType
```
# A/B Test - Git branch 전략
![](https://github.com/istio-sample/istioSample/blob/master/.wiki/abtest-git.png?raw=true)
# 추가 검증 필요
```diff
- service 라우팅을 위해, 구분자로 v1/v2 와 같은 버전 표현식으로 하고 있지만 꼭 버전일 필요는 없다.
- 명확한 의미전달을 위해서 subset 과 라우팅되는 pod/deploy 의 라벨 (라벨의 명은 임의지정/추가 가능)을 a/b 로 지정 하는게 나을듯 하다.
- VirtualService/Destinationrule 적용시 시간 차가 존재 할 수 있으로 아래 추가 검증 필요
+   VirtualService 에서 subset 을 미할당 한 경우 어떻게 처리되나? (Destination rule 적용/비적용 분기) 에러? 랜덤?
+   Destinationrule 을 미적용한 경우 서비스 엔트리로 등록된 deploy 중 어디로 라우팅 되나? 에러? 랜덤?
- Deployment 배포 시 label 특정 값을 multi value 설정 가능하며, DestinationRule 에서 label multi value 처리 가능한가?
+   위가 가능하다면 A/B 테스트가 종료시킬 때 Deployment 를 (aType, bType) multi 값으로 배포 하여, DestinationRule도 수정 안하게 가능할것으로 보임.
```
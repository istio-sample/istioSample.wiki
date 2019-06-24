Blue/Green 설정

# 1. As-is와 같은 방식의 Blue/Green

Destincation Rule 과 Virtual Service를 설정하여 api gateway 없이 Blue/Green 가능


## Destination Rule
    apiVersion: networking.istio.io/v1alpha3
    kind: DestinationRule
    metadata:
      name: core1
    spec:
      host: core1
      subsets:
        - name: blue
          labels:
            version: v1
        - name: green
          labels:
            version: v2

- subsets으로 deployment의 label의 version 정보로 blue와 green용 pod를 구분한다
- 블루그린 전환시에도 DestinationRule을 변경으로 소스나 다른 부분 수정 없이 변경 가능

ex) 
1) Blue만 있는 환경일 경우 

   subsets blue ==> v1 , green ==> v1

2) Blue와 Green이 같이 있는 경우

   subsets blue ==> v1, green ==> v2

3) Green이었던 Application이 Blue가 될 경우

   subsets blue ==> v2, green ==> v2

## Deployment 설정
    apiVersion: extensions/v1beta1
    kind: Deployment
    metadata:
      name: core1-blue
    spec:
      replicas: 1
      template:
        metadata:
          labels:
            app: core1
            version: v1
        spec:
          containers:
            - name: core1-blue
          env:
            - name: SPRING_PROFILES_ACTIVE
              value: istio
          image: leel2415/istio-core1-blue
          imagePullPolicy: Always
          ports:
            - containerPort: 8090
---
    apiVersion: extensions/v1beta1
    kind: Deployment
    metadata:
      name: core1-green
    spec:
      replicas: 1
      template:
        metadata:
          labels:
            app: core1
            version: v2
        spec:
          containers:
            - name: core1-green
              env:
                - name: SPRING_PROFILES_ACTIVE
                  value: istio
              image: leel2415/istio-core1-green
              imagePullPolicy: Always
              ports:
                - containerPort: 8090
- 위 설정으로 소스 내에서 green용 도메인일 경우 x-env : green 이라는 헤더값을 추가하여 해당 값에 따라 아래의
VirtualService로 분기처리하도록 설정

## VirtualService
    apiVersion: networking.istio.io/v1alpha3
    kind: VirtualService
    metadata:
      name: core1
    spec:
      hosts:
      - core1
      http:
      - match:
        - headers:
            x-env:
             exact: green
        route:
        - destination:
            host: core1
            subset: green
      - route:
        - destination:
            host: core1
            subset: blue
---

# 2. Virtual Service를 이용하여 헤더 추가

소스에서는 앞에서 들어온 헤더값을 뒤에 전달하는 로직만 넣어두고 실제 헤더값은 도메인에 따라 Virtual Service에서 추가.
도메인 구분을 위해서 Gateway 두개, VirtualService 두개를 생성

## Gateway 
    apiVersion: networking.istio.io/v1alpha3
    kind: Gateway
    metadata:
      name: istio-blue-gateway
    spec:
      selector:
        istio: ingressgateway # use istio default controller
      servers:
        - port:
            number: 80
            name: http
            protocol: HTTP
          hosts:
            - blue.istio.com
---
    apiVersion: networking.istio.io/v1alpha3
    kind: Gateway
    metadata:
      name: istio-green-gateway
    spec:
      selector:
        istio: ingressgateway # use istio default controller
      servers:
        - port:
            number: 80
            name: http
            protocol: HTTP
          hosts:
            - green.istio.com
- 각 도메인에 따라 gateway에서만 허용한 도메인만 동작하여 해당 도메인을 통해 Virtual Service로 분기하여 이동하는 방식으로 구현

## Virtual Service
    apiVersion: networking.istio.io/v1alpha3
    kind: VirtualService
    metadata:
      name: front-blue
    spec:
      hosts:
        - blue.istio.com
      gateways:
        - istio-blue-gateway
      http:
        - headers:
            request:
              set:
                x-env: blue
          route:
            - destination:
                host: front
                port:
                  number: 8080
---
    apiVersion: networking.istio.io/v1alpha3
    kind: VirtualService
    metadata:
      name: front-green
    spec:
      hosts:
        - green.istio.com
      gateways:
        - istio-green-gateway
      http:
        - headers:
            request:
              set:
                x-env: green
          route:
            - destination:
                host: front
                port:
                  number: 8080
- Vitual Service 에서 도메인에 따라 유입된 정보에 따라 x-env : 환경 정보의 헤더를 생성하여 넣어줌.
Front에서는 유입된 헤더값 전체를 core1에 전달하는 방식으로 blue/green 구현

minikube에서는 도메인으로 정상적으로 테스트가 되지 않아 curl을 이용하여 테스트
### blue 도메인으로 호출 
    curl -I -HHost:blue.istio.com http://$INGRESS_HOST:$INGRESS_PORT/ab
    2019-06-24 17:21:54.585 DEBUG 1 --- [nio-8080-exec-9] c.i.front.sample.web.SampleController    : resultMap : {test4=test4, choi=sungwook, test5=test5, test6=test6, test7=test7, env=BLUE, lee=jungsuk, park=chulman}


### green 도메인으로 호출
    curl -I -HHost:green.istio.com http://$INGRESS_HOST:$INGRESS_PORT/ab
    2019-06-24 17:22:25.167 DEBUG 1 --- [io-8080-exec-10] c.i.front.sample.web.SampleController    : resultMap : {test4=test4, choi=sungwook, test5=test5, test6=test6, test7=test7, env=GREEN, lee=jungsuk, park=chulman}


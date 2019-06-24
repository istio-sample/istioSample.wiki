상황별로 구분할 수가 있는지? Egress 로 구분 가능한지?
`virtualService` Service 가 istio 내에서 라우팅되는 규칙을 정의
`destinationRule` virtualservice 라우팅이 발생하고 request 에 적용될 정책 구성

## why istio?
최소한의 변경 혹은 코드 변경 없이 로드밸런싱, 종단 인증, 모니터링, 라우팅을 쉽게 처리한다.

## egress (optional feature)
외부 서비스를 사용하기 위해 Envoy 를 사용하면 timeout, 재시도, 서킷 과 과 같은 Failure recovery 기능을 추가할 수 있다.

## Traffic Contol
모든 인스턴스에 문제가 생긴다면 503(from upstream) 을 반환하고, 응용프로그램은 적절히 처리해야 한다.

Envoy가 반환한 response code 는 upstream 서비스의 반환값과 구분되지 않는다. 즉, Envoy는 Appl 레벨과 완전히 분리된다. 


### [개요]
java spring 기반 chatgpt OPEN API 호출 예시 입니다.

**선행작업으로 아래의 사이트 회원가입 후 API Key 발급이 필요합니다.**
1. https://platform.openai.com/ 사이트를 접속하여 회원가입 진행
2. Billing 정보 입력 
3. API Key 발급 - https://platform.openai.com/account/api-keys

***
### [Main Logic]
OPENAI에서 제공하는 /v1/chat/completions API 호출 로직 구현

- 챗봇, 고객 서비스 자동화, 인터랙티브 게임 등 대화형 서비스에 주로 사용
- role (system, user, assistant) 구성
- https://platform.openai.com/docs/overview

v1. webClient
- spring boot 3.2 이하 버전 사용 가능

v2. restClient
- spring boot 3.2 이상 버전 사용 가능

v3. feignClient
- spring에서 제공하는 OpenAiChatClient 사용하는 경우 Bean 설정 충돌
- 관련 라이브러리 (org.springframework.ai:spring-ai-openai-spring-boot-starter)
 

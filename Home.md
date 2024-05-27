java spring 기반 chatgpt-api 호출 예시 입니다.


선행작업으로는 chat-gpt api key 발급이 필요합니다.

1. 아래의 사이트를 접속하여 회원가입을 해준다
   https://platform.openai.com/ 
2. Billing 정보 기입 필요 - 신용카드 정보 기입. 
3. API 발급 메뉴 선택 - 오른쪽 상단 메뉴의 View API Keys 선택 후 key 발급
   https://platform.openai.com/account/api-keys

API 명세는 아래의 웹페이지를 참고 하면 됩니다.
https://platform.openai.com/docs/overview


API 호출 로직

* Ver1 - webClient
* Ver2 - restClient
* Ver3 - feignClient


 
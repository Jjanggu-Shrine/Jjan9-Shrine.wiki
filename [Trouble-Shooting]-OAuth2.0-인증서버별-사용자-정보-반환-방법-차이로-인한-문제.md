## 1. 문제

  Naver로그인은 성공적으로 이루어졌으나, Google로그인은 실패

![스크린샷 2025-02-06 152831](https://github.com/user-attachments/assets/054f5842-0818-4419-89d4-3d3a73034ea2)

## 2. 문제원인 파악

* 인증 서버에서 사용자 정보가 OAuth2User에 잘 반환되는지,
    OAuth2User 클래스의 사용자 정보가 ProviderUser에 잘 맵핑되는지 확인

![스크린샷 2025-02-07 000556](https://github.com/user-attachments/assets/2c3c7e5a-919d-47c0-8fd9-28a1a3574bcc)
![스크린샷 2025-02-07 000622](https://github.com/user-attachments/assets/f2195d19-5ae9-4caa-bc6e-3132ba68b17d)

 OAuth2User에는 사용자 정보가 있으나, ProviderUser에는 null인 상태

![스크린샷 2025-02-07 000922](https://github.com/user-attachments/assets/5b69664c-04db-4bf9-a4d9-9ba9c5fcee77)

3. google의 사용자 정보가 어떻게 반환되는지 확인

  Naver와 Google 소셜 로그인의 응답 구조가 차이가 있음을 확인

```
  Google:
{
  "user": {
    "displayName": "사용자 이름",`
    "email": "이메일"`
  }
}
```

```
Naver:
{
  "resultcode": "00",
  "message": "success",
  "response": {
    "nickname": "닉네임", 
    "email": "이메일",
  }
}
```

## 3. 문제 해결

OAuth2User의 attributes를 Map으로 만들고, 거기서 respose를 Map으로 만든 후,
그 안의 정보들을 get하는 NaverUSer의 getter와 다르게,

OAuth2User의 attributes에서 바로 정보들을 get하는 방식으로 변경

```
Naver:
    private final Map<String, Object> response;

    @SuppressWarnings("unchecked")
    public NaverUser(
            OAuth2User oAuth2User,
            ClientRegistration clientRegistration
    ) {
        super(
                (Map<String, Object>) oAuth2User.getAttributes().get("response"),
                oAuth2User,
                clientRegistration
        );
        this.response = (Map<String, Object>) oAuth2User.getAttributes().get("response");
    }

    @Override
    public String getName() {
        return response.get("name").toString();
    }
```

```
google: 

    @Override
    public String getName() {
        return (String) getAttributes().get("name");
    }

    @Override
    public String getEmail() {
        return (String) getAttributes().get("email");
    }

    @Override
    public void setId(Long id) {
        super.setId(id);
        Map<String, Object> attributes = new HashMap<>(oAuth2User.getAttributes());
        attributes.put("userId", id);
    }
```

## 4. 결과

![스크린샷 2025-02-07 002736](https://github.com/user-attachments/assets/abb79885-e898-4eb7-81b3-e7e21154280a)

![스크린샷 2025-02-07 002918](https://github.com/user-attachments/assets/7ede9284-6791-46e2-b65d-5adfcda2b659)



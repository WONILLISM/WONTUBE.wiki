Today I Learned

# 20230502
`@react-oauth/google` 라이브러리를 이용해서 로그인부터 다시 구현해서 youtube 내 구독 리스트를 받아오는 것까지 성공했다.  
google oauth 는 기본적으로 제공하는 정보가 간단한 프로필 정보다. 그래서 지금은 지원 중단된 `gapi`나 다른 라이브러리를 사용하지 않고   로그인을 구현 했을 때 기본정보는 받아올 수 있어서 사용하는데에 문제는 없다.  
하지만 youtube, google spread sheets 같은 다른 api를 사용하려면 범위 지정을 해야한다.  
유튜브 내 구독리스트를 불러올때 문제가 로그인과정에서 범위지정을 따로 하지 않아서 생기는 문제인듯 하다. 
그렇다면... `@react-oauth/google` 라이브러리를 사용하지 않고도 만들수있지 않을까...?  
라는 생각이 들지만 googla api 문서들은 대체로 다 너무 불친절하다 ...  
언젠간 한 번 도전해봐야지...
  
## Axios
내 구독 리스트를 불러오면서 axios get 요청시 params 매개변수를 객체로 넘기면 요청에 실패하고, path에 직접 쿼리 파라미터를 넘겨주면 요청에 성공하는 상황에 부딪혔다.  
지인을 통해서 물어봤을땐 params는 post 요청시 사용하고 get할 때는 잘 안쓴다. 제대로 받아와지지 않는경우가 많다는 말을 들었다.  
더 이상의 질문은 하지 않았지만 좀 이상하지 않은가 ... 왜지?  

뭔가 좀 이상해서 공식문서를 통해 확인해봤다.  
[Axios 요청 config](https://axios-http.com/kr/docs/req_config)  
자세한 설명은 나와있지 않았지만, 요청시 `paramsSerialize` 함수를 사용하라는 글이 보였다.  

좀 더 구글링해 본 결과, 단순한 형태라면 잘 작동하지만, 중첩된 객체나 배열이 생기는 순간 제대로 stringfy를 처리하지 못한다고 한다.  
그래서 `qs`라이브러리와 axios에서 제공하는 `paramsSerialize`를 이용하면 해결할 수 있다.  
  
내가 보낸 쿼리 파라미터는 `part="snippet", mine:true"` 이게 다라서 복잡하지 않지만, 만약 youtube api를 사용하지 않았더라면 찾아보지도, 해결하지도 못했을 문제인 것 같다.  

# 20230430
구글 로그인을 통해 가져온 access token으로 내 구독리스트를 불러오는데 자꾸 에러가났다.  
토큰없이 불러오는 리스트는 다 되는데 토큰을 이용해서 불러오는 것들은 전부다 에러가났다.    
온갖 방법을 검색해보고 찾아보고 했는데 원인을 모르겠다 ㅠㅜ...  

그래서 `@react-oauth/google` 라이브러리를 이용해서 다시 로그인부터 구현하기로 했다.

우선 승인된 url에 포트가 없는 `http://localhost`도 추가해야한다.

# 20230423

## bug

google 로그인 후 access token parsing 과정에서 타입 에러가 발생했다.

url 객체에서 받아온 hash 값의 타입을 알 수 없어서 나는 것 같았다.

<img width="1096" alt="image" src="https://user-images.githubusercontent.com/47653005/233828570-815916dc-7b09-4b13-9610-c0f799de06a6.png">

```js
import { useEffect } from "react";
import { useNavigate } from "react-router-dom";

const GoogleOAuth = () => {
  const navigate = useNavigate();

  const getAccessToken = () => {
    const url = new URL(window.location.href);
    const hash = url.hash;

    const accessToken = hash.split("=")[1].split("&")[0];
    localStorage.setItem("access-token", accessToken);
  };

  useEffect(() => {
    getAccessToken();
    navigate("/dashboard");
  }, []);
  return <></>;
};

export default GoogleOAuth;

```

마냥 타입에러라기엔 조금 이상해서 디버그를 돌려봤다.  
<img width="1289" alt="image" src="https://user-images.githubusercontent.com/47653005/234492062-dec98e86-c93e-4b61-bc24-e0a87ca76307.png">
  
막상 디버깅을 하니 값이 잘 들어가있다.  
한 함수 씩 디버깅을 진행해보니 에러가 나는 시점은 useEffect에 있는 함수들이 두 번씩 실행되었다.  
  
<img width="1324" alt="image" src="https://user-images.githubusercontent.com/47653005/234492661-04f0d02b-a26d-4bdf-8807-f8ac239a3865.png">

두번째 getAccessToken 함수가 실행되면서 주소는 이미 navigate에 의해서 dashboard로 이동된 url을 파싱해와서 hash값, 자체가 없었던 것이다.

리액트를 공부하면서 알고는 있던 내용이었지만, 그냥 콘솔에 두 번 뜨는구나 정도로만 생각하고있었는데, 이런식으로 에러에 부딪힐줄이야 ..  
분명 예전에도 몇 번씩 겪었긴 했을텐데 다른 방식으로 처리를 하던지 해서 에러를 억지로 막았던것같다.  

# 20230422

## dotenv

dotenv 설정 후 환경변수 값들을 불러올 때 자동완성이 안되는 것이 왜그럴까하는 의문에 찾아보다가 `tsconfig.json` 에 `src/.env.d.ts` 를 추가하여 해결했다. 근데 뭔가 찝찝하다.

공식문서상에서는 `src/.env.d.ts` 에 인터페이스만 설정하면 되는 것 처럼 나와있는데 안된다 ..

이유가 뭘까 ?

결국 내 실수 였다. `src/.env.d.ts` 가 아닌 `src/env.d.ts` 이다.
멍청이 ..

## Google OAuth

OAuth2.0 단계

1. Google Server에 Request Token 요청
2. user 로그인 및 동의
3. Google Server에서 Token 응답
4. Validate Token 전송
5. Validation 응답
6. Token을 사용한 Google API Call


# 20230421

## YOUTUBE API

### 초기 세팅

1. Google Cloud Platform 가입
2. 콘솔로 이동
3. 프로젝트 생성 또는 선택
4. 대시보드로 이동
5. 라이브러리 선택 (youtube data api v3)
6. OAuth 동의화면 생성
   1. 앱 이름, 사용자 지원 이메일, 개발자 이메일 필수
   2. 앱 이름에 WONTUBE가 불가능했다. 아마 YOUTUBE랑 유사해서 그런듯
7. 사용자 인증 정보 만들기
   1. API KEY 생성

## Google OAuth

1. Google Cloud Platform
2. 콘솔로 이동
3. 프로젝트 선택
4. 사용자 인증 정보 만들기
5. OAuth 클라이언트 ID 만들기
   1. 애플리케이션 유형 선택
   2. 이름 작성
   3. 승인된 자바스크립트 원본 uri 주소 추가 (http://localhost:5173)
   4. 승인된 리다이렉트 uri 주소 추가 (http://localhost:5173/redirect)
   5. 만들기

## dotenv

api key 등 숨겨야할 값들을 위한 dotenv

- vite는 dotenv 라이브러리가 필요하지 않다.
- prefix로 `VITE_`를 추가해야 한다.
- https://vitejs-kr.github.io/guide/env-and-mode.html












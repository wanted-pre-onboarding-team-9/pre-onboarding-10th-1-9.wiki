## 1. 사전 과제 결과 공유
<a href="https://github.com/wanted-pre-onboarding-team-9/pre-onboarding-10th-1-9/files/11353906/default.pdf" target="_blank">원티드 프리온보딩 사전 과제 결과 공유 및 리뷰.pdf</a>

## 2. Best Practice 도출

### 2-1. 디렉토리 구조

```javascript
src
- @types
	- response
	...
- apis
- hooks
- pages
- components
	- comp
		- index.ts
		- style.tsx
		- comp1.tsx
		- comp2.tsx
		...
- utils (localstorage, validator, token 관리)
- routes
```
앞으로 프로젝트 진행을 위해 최소한의 디렉토리 구조와 약속을 정했고, @types(타입 관련 파일 관리), apis(api 로직 관리), hooks(custom hook 관리), pages(페이지 단위의 컴포넌트 관리), components(페이지 보다 작은 단위의 컴포넌트 관리), utils(기능 관련 로직 관리)의 폴더로 각 역할에 따라 파일을 관리하기로 했습니다. 프로젝트 별로 더 필요한 디렉토리는 개발 단계에서 추가로 논의하여 생성하기로 결정했습니다.


### 2-2. 기능

- **Api**
    - 로그인 여부 확인 방법
        - Loader
            - route마다 알맞은 loader 설정
            - 최상위에 loader를 만들어 path로 분기 처리
        - hoc
        - layout component
        - **react-router Outlet 사용**
    - api 요청 시 일관되게 성공/실패 여부 알려줄 수 있게 개선
    (api 스펙과 관련된 코드는 api 모듈 내에서만 알고 있게 하면 좋겠다.)
        → 지금은 create 했을 때와 todo 불러올때 status 코드가 다름
    - instance를 만들고 request interceptor 이용해서 Header 추가, response interceptor로 에러 처리

- **Setting**
    - localStorage와 token
        1. localStorage 모듈을 만들고 토큰 키를 상수로 관리하여 사용
        `storage.get(TOKEN_KEY);`
        2. token 모듈을 만들고 localStorage 관련 코드도 함께 작성
        3. **localStorage, token 모듈을 둘 다 만들어 각자 할 일만 하도록 함**
            - localStorage 모듈
            ([참고 소스 코드](https://github.com/ohcmadah/wanted-pre-onboarding-frontend/blob/main/src/common/storage.ts))
            - token 모듈
            ([참고 소스 코드](https://github.com/ohcmadah/wanted-pre-onboarding-frontend/blob/main/src/common/token.ts))

- **회원가입 / 로그인**
    - `/` route에서의 화면
        - **main page 추가**
        - 로그인 페이지를 보여주고 회원가입 링크를 건다
    - 중복 제거를 위해서 컴포넌트화
        - Form 관련 컴포넌트(form, label, emailInput, passwordInput, submitButton) 생성 후 변동 필요한 부분(data-testid, children)은 props로 전달 받는다
    - form 관련 custom hook 제작
        ([참고 소스 코드](https://github.com/ohcmadah/wanted-pre-onboarding-frontend/blob/main/src/hooks/useForm.tsx))
        - email, password 관리를 효율적으로 할 수 있을 것 같다.
        - 유효성 검사
        - onChange
    - 이메일, 패스워드 관련 오류 발생 시 하단에 에러를 띄운다
    
- **Todo**
    - Fetching Loader 제작
    - Todo 수정/삭제 후 동작
        - **낙관적 업데이트, todos를 state로 관리**
        - 비관적 업데이트, 다시 불러온다
    - 수정 모드에서의 체크박스 조작
        - **체크박스 조작 비활성화**
        - 체크박스 클릭 시 수정 모드 종료
        - 제출 시 동시에 업데이트
    - 수정 모드
        - **수정은 동시에 1개 todo만 가능하도록**
        - 동시에 수정 모드를 여러 개 띄울 수 있다
    - useInput custom hook 제작 ([참고 소스 코드](https://github.com/ohcmadah/wanted-pre-onboarding-frontend/blob/main/src/hooks/useInput.tsx))
        
        - useForm처럼 검증, 에러 처리를 하지 않아도 되기 때문에 value, onChange, clear를 가진 useInput을 만들어도 좋을 것 같다.

- **추가 개발 사항**
    - Loading / 에러 메시지
    - Not Found
    
- **디자인**
  - 한나님 결과물 참고 ([참고 소스 코드](https://github.com/Han-Na-05-22/wanted-pre-onboarding-frontend))


- **README 작성**
  - 회의록 기반 Best Practice 선정한 내용을 적자
    - 어떤 선택지들을 기준으로 Practice 선택하게 되었는지 기술되면 좋을 것 같다.
  - 기술 스택
    - TypeScript, Styled component와 같이 기술 스택을 사용한 이유
  - Contributors 이미지
    ([참고 소스 코드](https://github.com/mgechev/github-contributors-list))
  - Test 계정
    - ID
    - PW

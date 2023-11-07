## 폴더구조
```bash
├── src
│   ├── components
│   │   └── shared
│   ├── hooks
│   ├── models
│   ├── pages
│   ├── remote
│   └── styles
└── 
``` 

- React 컴포넌트 파일 이름은 `PascalCase`로 하고 그 외는 `camelCase`로 한다.

## 커밋 컨벤션

Type | 설명
-- | --
feat: | 새로운 기능 추가
fix: | 버그 수정 또는 typo
refactor: | 리팩토링
design: | CSS 등 사용자 UI 디자인 변경
comment: | 필요한 주석 추가 및 변경
style: | 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
test: | 테스트(테스트 코드 추가, 수정, 삭제, 비즈니스 로직에 변경이 없는 경우)
chore: | 위에 걸리지 않는 기타 변경사항(빌드 스크립트 수정, assets image, 패키지 매니저 등)
init: | 프로젝트 초기 생성
rename: | 파일 혹은 폴더명 수정하거나 옮기는 경우
remove: | 파일을 삭제하는 작업만 수행하는 경우
docs: | 문서 파일 추가 및 수정

- 커밋 메세지는 `[#이슈번호] feat: 기능 구현`과 같은 형식을 따른다


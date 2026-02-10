# Workspace & Prettier Setup

참고 사이트: [https://nextjs.org/docs/app/building-your-application/configuring/eslint](https://nextjs.org/docs/app/building-your-application/configuring/eslint)

## 1. Next.js 14 다운그레이드 및 의존성 최적화

- **버전 고정**: 최신 v15에서 발생하는 폰트 의존성 에러 및 최신 기능과의 충돌을 방지하기 위해 `next@14`, `react@18`, `react-dom@18`로 버전을 낮춤.
- **폰트 문제 해결**: v15 전용인 `Geist` 폰트 호출 시 발생하는 컴파일 에러(`no exported member`)를 해결하기 위해 14버전 표준인 `Inter` 폰트로 교체.
- **Yarn Berry (v4) 관리**: `.yarnrc.yml` 파일 내 `nodeLinker: node-modules` 설정을 유지하여 PnP 방식 대신 전통적인 `node_modules` 구조를 강제함. 이는 IDE의 모듈 인식률을 높이고 환경 일관성을 확보하기 위함임.

---

## 2. Workspace Setup (VS Code)

- **공용 설정 관리**: 팀 협업 및 멀티 환경 대응을 위해 에디터 설정을 `User`가 아닌 `Workspace` 단위로 관리함.
- **자동화 적용**: `.vscode/settings.json` 내에 `editor.formatOnSave: true`와 `editor.codeActionsOnSave` 설정을 정의하여, 저장 시점에 ESLint 교정과 Prettier 포맷팅이 즉시 실행되도록 강제함.

```
Settings >> Workspace (공용) >> 원하는 셋업 추가 (font 등등)
```

```
.vscode/setting.json >> 생성된 곳에 설정값 나옴
```

## 3. Prettier Setup: Formatter와 Linter의 공존

- ESLint와 Prettier의 기술적 통합: 충돌 예방 및 규칙 상쇄

### 기술적 충돌의 원인

- **ESLint (Linter)**: 코드 퀄리티(버그 방지, 안 쓰는 변수 체크 등)와 스타일링을 모두 담당함.
- **Prettier (Formatter)**: 코드의 스타일링(줄 바꿈, 괄호 등)만 전문적으로 담당함.
- 두 도구를 동시에 활성화하면 동일한 코드 스타일에 대해 서로 다른 기준을 제시하여 무한 수정 루프나 에러가 발생하는 '규칙 충돌'이 필연적임.

### 해결책: eslint-config-prettier

- **작동 원리**: ESLint의 수많은 규칙 중 스타일과 관련된 모든 항목을 강제로 비활성화(Off) 처리함.
- **결과**: 스타일 교정 권한을 Prettier에 완전히 위임함으로써, ESLint는 코드 로직 검사에만 집중하고 Prettier는 포맷팅만 전담하는 역할 분리를 완성함.

### 설치 및 구성

1. **패키지 설치**: `yarn add --dev --exact prettier eslint-config-prettier`
2. **설정 파일 생성**: `Cmd+Shift+P` -> `Prettier: Create Configuration File` 실행하여 `.prettierrc` 확보.
3. **규칙 연동**: `.eslintrc.json`의 `extends` 배열 최하단에 `"prettier"`를 추가하여 선행되는 스타일 규칙을 상쇄함.

- 참고 사이트

```
prettier.io/docs/en/install
```

- install

```
yarn add --dev --exact prettier
```

- .prettierrc 설정 파일 생성
  VS Code 커맨드 팔레트(Cmd+Shift+P)에서 Prettier: Create Configuration File 실행하여 기본 설정 생성.

```
>Preiiter: Create Configuration File
```

- eslint-config-prettier 추가

```
yarn add --dev eslint-config-prettier
```

## 4. 트러블슈팅: ESLint Server 에러 대응

- **Config File 실종**: `Error: Could not find config file` 발생 시, 프로젝트 루트에 `.eslintrc.json`이 누락되었는지 확인이 필요함.
- **유령 의존성(Ghost Dependency)**: Yarn Berry 환경에서 `ms` 모듈 등을 찾지 못해 서버가 중단되는 경우, 명시적 의존성 추가(`yarn add`) 또는 `ESLint Server Restart`를 통해 런타임 캐시를 갱신함.

---

## 최종 요약

1. **버전 관리**: Next.js 14 + Inter Font로 호환성 확보.
2. **의존성 관리**: Yarn Berry 기반 `node_modules` 구조 강제.
3. **충돌 방지**: `eslint-config-prettier`를 통한 Linter/Formatter 역할 분리.
4. **환경 공유**: `.vscode` 설정을 통한 개발 표준 강제.

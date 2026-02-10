# [Setup](https://github.com/ld5ehom/blog-nextjs/commit/b633f06b577f9eb03b35afa444f7412fea57c237)

## Next.js Install

```
npx create-next-app@latest
```

```
✔ What is your project named? … blog-nextjs
✔ Would you like to use the recommended Next.js defaults? › No, reuse previous settings
Creating a new Next.js app in /Users/teo/Desktop/blog-nextjs.

Using npm.

Initializing project with template: default-tw

Installing dependencies:

- next
- react
- react-dom

Installing devDependencies:

- @tailwindcss/postcss
- @types/node
- @types/react
- @types/react-dom
- eslint
- eslint-config-next
- tailwindcss
- typescript

added 357 packages, and audited 358 packages in 6s

142 packages are looking for funding
run `npm fund` for details

found 0 vulnerabilities

Generating route types...
✓ Types generated successfully

Initialized a git repository.

Success! Created blog-nextjs at /Users/teo/Desktop/blog-nextjs
```

---

## 패키지 매니저 전환 및 락 파일(LOCKFILE) 정리

이 프로젝트는 의존성(Dependencies) 설치 및 버전 고정을 위해 `npm`이 아니라 `yarn`을 패키지 매니저로 사용한다. 패키지 매니저를 하나로 통일하지 않으면, 동일한 `package.json`을 기준으로 설치하더라도 개발자별/환경별로 서로 다른 의존성 트리(Dependency Tree)가 만들어질 수 있고, 그 결과 로컬에서는 정상 동작하지만 CI/배포 환경에서는 실패하는 문제(재현 불가, “works on my machine” 문제)가 발생할 수 있다. 따라서 본 프로젝트는 **패키지 매니저를 `yarn`으로 통일**하고, 이에 맞춰 **락 파일을 `yarn.lock` 하나만 유지**한다.

---

### 1. `package-lock.json`을 삭제한 이유

#### `package-lock.json`은 `npm` 전용 락 파일이다

- `package-lock.json`은 `npm install` 실행 시 생성되는 **`npm`의 공식 락 파일(lockfile)**이다.
- 이 파일에는 단순히 “어떤 패키지를 설치한다” 수준을 넘어, 다음과 같은 정보가 **정확히 고정**되어 기록된다.
    - 설치된 모든 패키지의 정확한 버전(정확한 버전 번호)
    - 하위 의존성(의존성의 의존성)까지 포함한 전체 의존성 트리 구조
    - 패키지 무결성 검증을 위한 해시 정보(integrity)
    - 특정 버전이 선택된 이유(해결된 해상 결과)

즉, `package-lock.json`은 `npm`이 계산한 “정확한 설치 결과”를 고정해두는 파일이며, **`yarn`의 설치 로직과는 별개**로 동작한다.

#### `yarn`은 `package-lock.json`을 사용하지 않는다

- `yarn`은 `npm`의 락 파일(`package-lock.json`)을 설치 기준으로 삼지 않으며,
- 대신 자체 락 파일인 `yarn.lock`을 사용한다.
- 따라서 프로젝트에서 `yarn`을 사용하기로 했다면, `package-lock.json`을 유지할 이유가 없다.

#### 락 파일이 2개면 “의존성 기준이 2개”가 된다

- `package-lock.json`과 `yarn.lock`이 동시에 존재하면, 다음과 같은 문제가 발생하기 쉽다.
    - 누군가는 `npm install`을 실행하고 `package-lock.json`이 업데이트됨
    - 다른 누군가는 `yarn install`을 실행하고 `yarn.lock`이 업데이트됨
    - 결과적으로 동일한 `package.json`을 가지고도 **설치 결과가 달라짐**
    - CI에서 어떤 명령을 쓰느냐에 따라 설치된 버전이 달라져 빌드 실패 가능성이 증가함
    - 디버깅이 어려워지고, “어떤 락 파일이 진짜 기준인지”가 불명확해짐

즉, 락 파일 2개는 “버전 고정 정책이 2개”가 되는 것이고, 프로젝트의 재현성과 안정성을 해친다.

#### 결론: `yarn`을 기준으로 단일 락 파일 정책을 유지한다

- 본 프로젝트는 `yarn`을 패키지 매니저로 사용하므로,
- `npm` 전용 락 파일인 `package-lock.json`을 제거하고,
- `yarn.lock`만을 단일 기준(single source of truth)으로 유지한다.

---

### 2. Yarn을 사용하는 이유

#### 설치 결과의 재현성(Reproducibility)을 보장한다

- 프론트엔드 프로젝트는 의존성 수가 많고, 하위 의존성까지 포함하면 트리가 매우 커진다.
- 이때 `package.json`의 버전 표기는 보통 `^`, `~` 같은 범위를 포함할 수 있어,
  같은 시점이 아니면 서로 다른 하위 버전이 선택될 가능성이 존재한다.
- `yarn`은 `yarn.lock`을 통해 “해결된 의존성 결과(Resolved Versions)”를 고정하여,
  누구나 어떤 환경에서 설치하더라도 동일한 패키지 버전 조합을 재현할 수 있게 만든다.

#### 의존성 충돌 및 환경 차이로 인한 문제를 줄인다

- 의존성 해상(resolution) 과정에서 미세한 차이가 발생하면,
  런타임 오류, 빌드 오류, 타입 오류, 번들링 오류 등이 환경에 따라 다르게 나타날 수 있다.
- `yarn.lock`을 단일 기준으로 삼으면,
  개발자 로컬/CI/배포 환경에서 의존성 버전이 일치해 이런 문제의 발생 확률을 낮출 수 있다.

#### 성능 측면에서 효율적인 설치 경험을 제공한다

- `yarn`은 캐시 활용 및 설치 최적화를 통해,
  반복적인 의존성 설치 과정에서 속도와 효율을 높이는 방향으로 설계되어 있다.
- 특히 의존성이 많은 프로젝트에서 설치 시간이 단축되고,
  CI 환경에서도 설치 과정이 안정적으로 유지되는 데 도움이 된다.

#### 프로젝트 운영 관점에서 “표준화된 설치 방식”을 강제하기 쉽다

- 팀/프로젝트 차원에서 패키지 매니저를 하나로 통일하면,
  설치 명령(`yarn install`)과 실행 명령(`yarn dev`, `yarn build`)이 표준화된다.
- 표준화는 문서화(README), 온보딩, CI 파이프라인 구성, 배포 자동화에서도 이점을 제공한다.
- 결과적으로 “누가 어떤 명령을 썼는지”로 인해 생기는 변수를 줄일 수 있다.

---

### 3. 정리: 이 프로젝트의 의존성 관리 원칙

- 패키지 매니저는 `yarn`만 사용한다.
- 락 파일은 `yarn.lock`만 유지한다.
- `package-lock.json`은 `npm` 전용이므로 유지하지 않는다.
- 단일 락 파일 정책을 통해 의존성 버전의 재현성과 빌드 안정성을 확보한다.

---

### 4. 사용 명령 (프로젝트 표준)

- 의존성 설치: `yarn install`
- 개발 서버 실행: `yarn dev`
- 빌드: `yarn build`

---

## Yarn 설치

```
yarn
```

```
! The local project doesn't define a 'packageManager' field. Corepack will now add one referencing yarn@4.6.0+sha512.5383cc12567a95f1d668fbe762dfe0075c595b4bfff433be478dbbe24e05251a8e8c3eb992a986667c1d53b6c3a9c85b8398c35a960587fbd9fa3a0915406728.
! For more details about this field, consult the documentation at https://nodejs.org/api/packages.html#packagemanager

➤ YN0065: Yarn will periodically gather anonymous telemetry: https://yarnpkg.com/advanced/telemetry
➤ YN0065: Run yarn config set --home enableTelemetry 0 to disable

➤ YN0000: · Yarn 4.6.0
➤ YN0000: ┌ Resolution step
➤ YN0085: │ + @tailwindcss/postcss@npm:4.1.18, @types/node@npm:20.19.30, @types/react-dom@npm:19.2.3, @types/react@npm:19.2.8, eslint-config-next@npm:16.1.3, eslint@npm:9.39.2, next@npm:16.1.3, react-dom@npm:19.2.3, react@npm:19.2.3, tailwindcss@npm:4.1.18, and 416 more.
➤ YN0000: └ Completed in 2s 389ms
➤ YN0000: ┌ Fetch step
➤ YN0013: │ 358 packages were added to the project (+ 393.08 MiB).
➤ YN0000: └ Completed in 3s 411ms
➤ YN0000: ┌ Link step
➤ YN0031: │ One or more node_modules have been detected and will be removed. This operation may take some time.
➤ YN0000: │ ESM support for PnP uses the experimental loader API and is therefore experimental
➤ YN0007: │ unrs-resolver@npm:1.11.1 must be built because it never has been before or the last one failed
➤ YN0007: │ sharp@npm:0.34.5 must be built because it never has been before or the last one failed
➤ YN0000: └ Completed in 2s 588ms
```

---

## 정리

- NextJS 프로젝트 설정 - Pages Router
- Yarm으로 Pacakage Manager 변경

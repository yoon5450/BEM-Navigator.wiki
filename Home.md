# BEM-Navigator VSCode Extension — 테스트 가이드

> 이 문서는 내부 테스트 참여자를 위한 설치 및 사용 안내입니다.

---

## 어떤 Extension인가요?

Vue / Pug / HTML 파일에서 BEM 클래스명을 클릭하면,  
해당 스타일이 정의된 **Stylus(`.styl`) 파일의 정확한 위치로 바로 이동**해주는 Extension입니다.

- 같은 파일 내 `<style lang="stylus">` 블록도 탐색
- 외부 `.styl` 파일도 프로젝트 내에서 자동 인덱싱
- BEM `&` 결합자 중첩 구조 지원

---

## 설치 방법

### 1. 프로젝트 clone

테스트를 위해 해당 extension 프로젝트를 clone 받아야 합니다.
```bash
git clone https://github.com/yoon5450/BEM-Navigator.git
```


### 2. Extension 실행

### 확장 개발 호스트로 실행 ( 로그 확인 가능 )
**프로젝트 루트에서 실행**

1. 프로젝트 dependency 설치
```bash
npm i
```

2. 프로젝트 빌드
```bash
npm run watch:esbuild
```

3. 루트 디렉터리의 extension.ts에서 디버거 실행

4. 개발자 확장 호스트 실행 확인

### VSCode에 설치해 실행

**방법 A — 명령어로 설치**
```bash
code --install-extension bem-navigator-0.0.1.vsix
```

**방법 B — VSCode UI로 설치**
1. VSCode 좌측 Extensions 탭 클릭 (`Ctrl+Shift+X`)
2. 우측 상단 `···` 메뉴 클릭
3. `Install from VSIX...` 선택
4. 루트 디렉터리 내부의 `bem-navigator-0.0.1.vsix` 파일 선택

### 3. 설치 확인

Extensions 목록에서 **BEM-Navigator** 가 활성화되어 있는지 확인하세요.

---

## 사용 방법

### Go to Definition

`.vue`, `.pug`, `.html` 파일에서 BEM 클래스명 위에 커서를 올린 후:

| 방법 | 단축키 / 동작 |
|---|---|
| 키보드 | `F12` |
| 마우스 | 클래스명 위에서 `Ctrl + 클릭` (Mac: `Cmd + 클릭`) |
| 우클릭 | `Go to Definition` 선택 |

정의된 Stylus 파일 및 해당 줄로 즉시 이동합니다.

### 지원 파일 형식

| 탐색 위치 (클릭하는 곳) | 스타일 탐색 대상 |
|---|---|
| `.vue`, `.pug`, `.html` | `.styl` 파일, `<style lang="stylus">` 블록 |

---

## 동작 방식 간단 설명

- Extension이 활성화되면 워크스페이스 내 모든 `.styl` 파일을 **백그라운드에서 자동 인덱싱**합니다.
- 클래스명을 클릭하면 인덱싱된 캐시에서 일치하는 셀렉터를 찾아 이동합니다.
- 현재 파일과 **경로가 가까운 스타일 파일**이 우선 탐색됩니다.
- `.styl` 파일이 수정/생성/삭제되면 캐시가 자동 갱신됩니다.

---

## 피드백 요청 사항

테스트 중 아래 항목을 중점적으로 확인해 주세요.

- [ ] `F12` / `Ctrl+클릭` 시 올바른 위치로 이동하는가
- [ ] 같은 클래스명이 여러 파일에 있을 때 가장 가까운 파일로 이동하는가
- [ ] `.styl` 파일 수정 후 반영이 잘 되는가
- [ ] 이동이 안 되거나 엉뚱한 위치로 가는 경우가 있는가

피드백은 **개인 메세지 또는 이슈 코멘트**로 남겨주시면 감사합니다. 🙏  
재현 가능한 경우 **파일명, 클래스명, 어떤 동작을 했는지** 함께 알려주세요.

---

## 제한 사항

- Stylus 이외의 CSS 전처리기(SCSS, LESS 등)는 현재 미지원
- 콜론(`:`)이 포함된 Stylus 속성값은 선택자가 아닌 것으로 자동 제외됨
- 태그 선택자(`div`, `span` 등)는 일부 누락될 수 있음

---

*내부 테스트 배포용 *

# How to install on local

## Requirement
- [node.js](https://nodejs.org/)
- npm

## Install

`node.js`와 `npm`을 잘 설치하셨다면, `gitbook`의 빌드를 위한 [gitbook-cli](https://www.npmjs.com/package/gitbook-cli)를 설치해야합니다.

```
$ npm install -g gitbook-cli
```

이제 로컬 서버로 `gitbook`을 개발할 준비가 되었습니다.

## Build & Run

빌드하기 전에, 커스텀 플러그인이 제대로 로드될 수 있도록 해주어야 합니다. 심볼릭 링크를 만들어주는 [npm link](https://docs.npmjs.com/cli/link)를 사용합니다.

먼저 추가될 플러그인의 디렉토리로 이동하여 패키지에 링크 합니다. 여기서는 `gitbook-plugin-detail`라는 이름의 플러그인을 추가했습니다.
```
$ cd gitbook-plugin-detail
$ npm link
$ cd ..
$ npm link gitbook-plugin-detail
```

다시 프로젝트 디렉토리로 돌아와 `gitbook`에 필요한 플러그인 등을 설치합니다.
```
$ gitbook install
```

이제 서버를 시작하면 됩니다.
```
$ gitbook serve
```

서버는 별도의 포트를 지정하지 않으면 4000번 포트를 사용합니다. 만약 포트를 지정하고 싶다면 아래와 같이 실행합니다.
```
$ gitbook serve --port 8080
```
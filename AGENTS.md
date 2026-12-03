# AGENTS.md — vibi-bff

vibi 모바일 앱과 Premiere 플러그인이 사용하는 Kotlin/Ktor 서버입니다.
실행·환경 변수·API 안내는 [README.md](README.md), 모듈 구조는 [CLAUDE.md](CLAUDE.md)를 참고합니다.

- JDK 21을 사용합니다. 서버 컴파일은 `./gradlew compileKotlin`, 테스트는 `./gradlew test`로 실행합니다.
- 로컬 실행에 필요한 설정은 `.env.example`을 참고합니다. `.env`, 키, 토큰, 비밀번호와 운영 주소는 저장소에 추가하지 않습니다.
- 검증에는 로컬 환경이나 사용 권한이 있는 테스트 서버를 사용합니다.
- 관련 파일만 변경하고 수행한 빌드와 테스트 결과를 구분해 기록합니다.

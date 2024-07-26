## 프로젝트 과제 제출 방법 (참고용)
> 아래 스크립트 순으로 순차적으로 실행한다.


```
# 코드 스타일 자동 정리 (자동 포맷팅)
./gradlew ktlintFormat
# 코드 스타일 위반 사항 검사
./gradlew ktlintCheck
# 프로젝트 빌드 (메인 함수있는 모듈에 이미 명령어 준비 > 루트에서 실행)
./gradlew clean build
# 프로젝트 jar 파일 실행
java -jar survey-application/build/libs/survey-application.jar
```
## 기획문서 (요구사항 파악)
## 개발문서
- 기술 스택 정의
- API HTTP 응답코드 및 에러코드 명세 
- API 명세서
- 인프라 구조
- ERD
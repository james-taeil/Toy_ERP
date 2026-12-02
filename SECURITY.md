# 보안 정책 / Security Policy

이 프로젝트는 급여, 인사 정보처럼 민감한 데이터를 다루는 것을 목표로 하는 인사 ERP입니다.
This project aims to handle sensitive data such as payroll and personnel records.

## 취약점 신고 / Reporting a vulnerability

- 취약점은 공개 이슈로 올리지 말고, GitHub의 **Security 탭 → Report a vulnerability**(비공개 취약점 신고)로 알려주세요.
- Please do **not** open a public issue. Use **Security → Report a vulnerability** (private vulnerability reporting) on GitHub.
- 신고에는 재현 방법과 영향 범위를 포함해 주세요. / Include steps to reproduce and the impact.

## 저장소에 올리면 안 되는 것 / Never commit

- 비밀 값: 비밀번호, API 키, 토큰, 인증서, DB 접속 정보
  Secrets: passwords, API keys, tokens, certificates, database credentials
- 실제 개인정보: 이름, 연락처, 주민등록번호, 급여 등 실제 인사 데이터 (테스트에는 가짜 데이터만 사용)
  Real personal data: names, contacts, national IDs, salaries (use fake data only for tests)
- 설정 파일의 실제 값은 `.env` 또는 `application-local.yml`에 두며, 이 파일들은 `.gitignore`에 포함되어 있습니다.
  Keep real values in `.env` or `application-local.yml`; both are git-ignored.

실수로 올렸다면 지우는 것으로는 부족합니다. 해당 값을 즉시 폐기(재발급)한 뒤 알려주세요.
If you committed a secret by mistake, deleting it is not enough: revoke or rotate it immediately.

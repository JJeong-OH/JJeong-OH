<div align="center">

# JJeong-OH

**클라우드 · 네트워크 · 서버 인프라 보안**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

</div>

포렌식·클라우드·네트워크·서버 인프라 보안을 공부하는 컴퓨터시스템공학 전공생입니다.
웹 서비스와 클라우드 환경을 직접 구성해 보며, 인프라를 공격자 관점에서 점검하고 안전하게 설계하는 일에 관심이 있습니다.

<br>

### 관심 분야

- **클라우드 보안** — 클라우드 설정 점검 자동화 (CSPM), 계정·권한 관리
- **네트워크 보안** — 트래픽 탐지·차단, 접근 제어
- **서버·인프라 보안** — 서버 보안 설정, 로그 기반 이상 행위 탐지
- **디지털 포렌식** — NTFS 아티팩트(MFT·USN Journal) 분석, 안티포렌식 행위 탐지

<br>

### 연구 · 진행 중

<table>
<tr><th width="18%">주제</th><th>내용</th><th width="14%">상태</th></tr>
<tr>
<td>클라우드 보안 진단 도구 (CSPM)</td>
<td>AWS IAM·S3·보안그룹·CloudTrail 등 16개 항목 자동 점검. 발견한 취약점 중 권한 상승, 퍼블릭 버킷, 민감 포트 공개는 실제 악용 가능 여부를 스크립트로 검증하고, 결과를 개인정보보호법·ISMS-P 항목에 매핑. 역할 기반 접근 제어(RBAC)와 멀티 계정 관리 지원</td>
<td><img src="https://img.shields.io/badge/졸업_캡스톤-진행중-2E8B57" alt="졸업 캡스톤 진행중"/></td>
</tr>
<tr>
<td>안티포렌식 행위 탐지 연구</td>
<td>가상환경에서 타임스톰핑·와이핑 등 5개 시나리오를 30회씩 자동 재현해 MFT·USN Journal 데이터셋(150회차)을 만들고, 100개 피처로 이상 탐지 모델을 비교. 기존 프로세스 수준 탐지 대비 F1 7.37% 향상, 오탐률 절반 감소</td>
<td><img src="https://img.shields.io/badge/학회_투고-예정-556B2F" alt="학회 투고 예정"/></td>
</tr>
</table>

<br>

### 프로젝트

<table>
<tr><th width="16%">프로젝트</th><th>내용</th><th width="22%">사용 기술</th></tr>
<tr>
<td><a href="https://github.com/JJeong-OH/InYou">InYou</a></td>
<td>미추홀구 청소년센터 시설 예약·프로그램 신청·학생 관리 플랫폼 (키오스크, 관리자 페이지, 모바일 앱). 직원분들과 요구사항을 협의해 1인 개발, 시범운영 진행. 이후 개인정보 생명주기와 안전성 확보조치 기준에 맞춰 표시 제한·접속기록·파기를 보완하고 GitHub Actions로 시크릿 스캔·보안 회귀 테스트 자동화</td>
<td>
<img src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white" alt=""/>
<img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt=""/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt=""/>
</td>
</tr>
<tr>
<td><a href="https://github.com/JJeong-OH/mini-waf">mini-waf</a></td>
<td>XSS·SQLi·Path Traversal·Command Injection 탐지 및 IP 자동 차단 시스템. 팀 프로젝트 이후 OWASP Top 10 기준으로 시스템 자체를 점검하고 접근 제어·감사 기록·오탐 문제를 개선</td>
<td>
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt=""/>
<img src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white" alt=""/>
<img src="https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black" alt=""/>
<img src="https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white" alt=""/>
</td>
</tr>
<tr>
<td><a href="https://github.com/JJeong-OH/cloud_security_cspm">CSPM</a></td>
<td>AWS 설정 오류를 7개 영역 18개 체크로 자동 탐지하고, 권한상승·퍼블릭 버킷·민감 포트처럼 오탐 가능성이 있는 항목만 실제로 재현해서 검증. 결과를 ISMS-P 인증기준에 매핑하고, 부서별 보안 점수·RBAC·감사로그까지 지원</td>
<td>
<img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt=""/>
<img src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white" alt=""/>
<img src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white" alt=""/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt=""/>
</td>
</tr>
</table>

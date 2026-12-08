# aloft

Access Log File Tester (v1.1.12)

Apache HTTP Server, nginx, IIS, JEUS 등의 접근 로그를 읽어 요청 통계와 응답시간 분석 결과를 보여주는 도구입니다.

이 저장소는 배포 파일(`aloft.jar`)과 사용 문서를 제공합니다.

## 목차

- [주요 기능](#주요-기능)
- [요구사항](#요구사항)
- [사용법](#사용법)
- [실행 옵션](#실행-옵션)
- [결과](#결과)
- [제한 사항](#제한-사항)
- [변경 이력](#변경-이력)
- [관련 문서](#관련-문서)

## 주요 기능

- 로그 형식을 자동으로 추정해 시간대, IP, URI, HTTP 메서드, 응답 코드, 프로토콜, 클라이언트(OS, 브라우저, 봇)별로 집계합니다.
- Apache common/combined, nginx, NGINX Ingress Controller, IIS W3C 확장 로그, JEUS, 탭으로 구분한 로그를 읽습니다. IPv4와 IPv6 주소, `30/Nov/2026:10:00:01`, `2026.11.30 10:00:01`, ISO 8601 시각을 인식합니다.
- 초당/분당 최대 요청 수(피크)와 1시간 단위 요청 수를 보여 줍니다.
- 응답 바이트 통계와 응답시간 통계, 백분위수(p50/p90/p95/p99), 느린 URI 순위를 제공합니다.
- `--trend`로 시간 구간별 요청 수, 4xx, 5xx, 5xx 비율, 응답시간 p95 추이를 봅니다.
- `--compare-at`이나 `--compare-files`로 배포 전후 같은 두 구간의 5xx 비율을 비교하고, 변화를 URI 자체의 오류율 변화와 요청 구성 변화로 나눠 봅니다.
- `--ip`, `--uri`, `--status`로 특정 클라이언트, 경로, 응답 코드의 요청만 골라 다시 집계합니다.
- `--security`로 .env 파일, .git 디렉터리, 자격 증명 파일, 경로 탐색 같은 스캔 요청을 찾아 상태별 건수, 출처 IP, 확인할 사항을 알려 줍니다.
- 여러 파일과 gzip 파일을 읽고, `--from`/`--to`로 지정한 시간 범위만 분석할 수 있습니다. 파일마다 형식을 따로 정하므로 Apache 로그와 IIS 로그처럼 형식이 다른 파일을 함께 줄 수 있습니다.
- UTC 오프셋이 다른 요청(`+0900`과 `+0000`)이 섞여 있으면 첫 요청의 오프셋으로 시각을 맞춰 집계합니다.
- 콘솔, HTML 파일, JSON 파일로 출력하고, 내장 HTTP 서버로 결과를 브라우저에서 볼 수 있습니다.
- `-fi`로 공인 IP의 국가, 도시, 기관을 조회합니다. 외부 통신은 이 옵션을 쓸 때만 발생합니다.
- 응답 코드가 없거나 잘못된 줄, 빈 줄, `#`이나 `format=`으로 시작하는 머리말은 요청 수에서 빼고, 제외한 줄 수를 경고로 알립니다.

## 요구사항

- Java 5 이상 (외부 라이브러리 불필요, 단일 JAR로 실행)

## 사용법

```sh
java -jar aloft.jar -f /var/log/httpd/access_log

```

`-f`를 생략하면 로그 파일 경로를 물어봅니다. 결과는 아래처럼 파일로 저장할 수 있습니다. 배너와 진행 메시지도 표와 함께 stdout으로 나가므로 파일에 같이 들어가고, 경고와 오류만 stderr로 나갑니다.

```sh
java -jar aloft.jar -f /var/log/httpd/access_log > result.txt

```

표의 최대 행 수는 `-mr`로 지정합니다(기본 30).

```sh
java -jar aloft.jar -f /var/log/httpd/access_log -mr 100

```

여러 파일을 한 번에 분석할 수 있고, 로테이트된 gzip 파일도 그대로 읽습니다. 특정 시간대만 볼 수도 있습니다.

```sh
java -jar aloft.jar /var/log/httpd/access_log*
java -jar aloft.jar -f access_log --from "2026-11-30 09:00" --to "2026-11-30 10:00"

```

형식이 다른 파일을 함께 줘도 됩니다. 파일마다 형식을 따로 정하고, 형식이 섞여 있으면 `NOTE`로 알립니다. 요청이 너무 적어 형식을 정하지 못한 파일은 형식이 판별된 가장 가까운 파일의 형식으로 읽습니다.

```sh
java -jar aloft.jar apache_access.log u_ex261130.log

```

UTC 오프셋이 적힌 시각은 첫 요청(응답 코드가 유효하고 시각을 끝까지 읽은 첫 줄)의 오프셋으로 맞춥니다. `10:00:00 +0900`과 `01:00:00 +0000`은 같은 시각으로 집계되고, 추이, 시간대별 표, 피크, `--from`, `--to`, `--compare-at`이 모두 맞춘 시각을 씁니다. IIS W3C 로그는 UTC로 봅니다. 오프셋을 맞춘 요청이 있으면 기준 오프셋을 `NOTE`로 알리고, 오프셋이 모두 같은 로그의 결과는 달라지지 않습니다.

결과를 HTML이나 JSON 파일로 저장할 수 있습니다. 출력 파일이 입력 로그와 같거나 `--html`과 `--json`이 같은 파일이면 로그를 덮어쓰지 않고 오류로 끝납니다.

```sh
java -jar aloft.jar -f access_log --html report.html --json report.json

```

### 시간 구간별 추이

`--trend N`은 N분 단위로 요청 수, 4xx, 5xx, 5xx 비율, 응답시간 p95를 시간순으로 보여 줍니다. N은 하루를 나누는 값(1, 5, 10, 15, 30, 60, 120 등)이어야 하고, `--trend auto`는 60행 안팎이 되는 간격을 고릅니다. p95 칸은 응답시간이 있는 로그에서만 나오고, 요청이 없는 구간은 표에 나오지 않습니다. 이 표는 `-mr`의 행 수 제한을 받지 않습니다.

```sh
java -jar aloft.jar -f access_log --trend 5
java -jar aloft.jar -f access_log --trend auto

```

```text
  <> Trend by 5 Minutes
| Time             | Requests | 4xx | 5xx | 5xx % |     p95 |
| 2026-12-01 10:00 |       15 |   1 |   0 |  0.00 |   68000 |
| 2026-12-01 10:05 |       25 |   3 |   9 | 36.00 | 2600000 |

```

### 두 구간 비교 (배포 전후)

`--compare-at 시각`은 그 시각보다 앞선 요청(Before)과 그 시각부터의 요청(After)의 5xx 비율을 비교합니다. 시각은 `--from`과 같은 형식(`yyyy-MM-dd[ HH:mm[:ss]]`)이고 로그에 적힌 시각과 그대로 비교합니다. `--compare-files`는 같은 비교를 첫 로그 파일(Before)과 나머지 파일(After)로 합니다. 둘 중 하나만 쓸 수 있습니다.

```sh
java -jar aloft.jar -f access_log --compare-at "2026-12-03 14:00"
java -jar aloft.jar before.log after.log --compare-files
```

전체 보고서는 평소처럼 모든 요청으로 만들고, 끝에 Comparison이 붙습니다.

```text
  - Before requests : 43
  - Before 5xx % : 9.30
  - After requests : 64
  - After 5xx % : 6.25
  - 5xx % change (points) : -3.05
  - 95% range of the change (points) : -13.57 to 7.46
  - Change from the 5xx rate of the same URIs (points) : 3.11
  - Change from the request mix (points) : -6.16
  - Review : The difference is within what chance alone can produce with these request counts. The 5xx rate of the same URIs went up while the total went down: ...

  <> 5xx Change by URI
| URI            | Before | Before 5xx % | After | After 5xx % | By rate | By mix |
| /api/checkout  |     20 |        20.00 |    10 |       30.00 |    3.11 |  -7.72 |
| /api/order/*   |      0 |            - |     2 |       50.00 |    0.00 |   1.56 |
```

- `5xx % change`는 After 비율에서 Before 비율을 뺀 값(퍼센트포인트)이고, `95% range`는 요청 수를 감안한 그 값의 범위입니다. 범위가 0을 포함하면 우연으로도 나올 수 있는 차이입니다.
- 변화는 두 부분으로 나뉘고, 둘을 더하면 전체 변화와 같습니다. `Change from the 5xx rate of the same URIs`는 같은 URI의 오류율이 달라져서 생긴 부분이고, `Change from the request mix`는 오류가 많은 URI와 적은 URI의 요청 비중이 달라져서 생긴 부분입니다.
- 위 예처럼 전체 비율은 내려갔는데 같은 URI의 오류율은 올라갔다면, 헬스 체크처럼 오류가 없는 요청이 늘어 전체 숫자가 좋아 보이는 것입니다. 이런 경우와 변화의 대부분이 요청 구성에서 온 경우를 Review가 알려 줍니다.
- `5xx Change by URI` 표는 변화에 크게 기여한 URI를 보여 줍니다(`-mr`의 행 수 제한 적용). By rate와 By mix는 그 URI가 전체 변화에 더한 값입니다. 한쪽에만 있는 URI는 전부 By mix로 셉니다.
- URI는 쿼리 문자열을 떼고, 숫자이거나 16자 이상의 16진수인 경로 조각을 `*`로 묶습니다(`/order/123`은 `/order/*`).
- `--ip`, `--uri`, `--from`, `--to`를 함께 주면 그 조건을 통과한 요청만 비교합니다. `--status`와는 함께 쓸 수 없습니다. 시각을 읽지 못한 요청은 `--compare-at`에서 빠지고 그 건수가 표시됩니다.
- 0.1보다 작은 값은 소수 넷째 자리까지 표시합니다.

### 특정 요청만 골라 보기

`--ip`, `--uri`, `--status`를 주면 조건에 맞는 요청만으로 전체 보고서를 다시 만듭니다. 여러 개를 주면 모두 맞는 요청만 남습니다.

| 옵션 | 맞는 조건 |
|---|---|
| `--ip 203.0.113.5` | 클라이언트 IP가 정확히 일치 |
| `--ip 203.0.113.` | `.`이나 `:`로 끝나면 그 값으로 시작하는 IP |
| `--uri /api/` | URI가 그 값으로 시작 (쿼리 문자열 포함) |
| `--uri '*.env'` | `*`로 시작하면 `*` 뒤의 글자가 URI에 포함 |
| `--status 404` | 응답 코드가 일치 |
| `--status 5xx` | 응답 코드 분류(1xx~5xx)가 일치 |

```sh
java -jar aloft.jar -f access_log --ip 203.0.113.5
java -jar aloft.jar -f access_log --uri /api/ --status 5xx --trend 5

```

### 보안 점검

`--security`는 스캐너가 흔히 찾는 경로의 요청을 모아 Security Findings에 표시합니다.

| 유형 | 찾는 요청 |
|---|---|
| Environment file | `.env`와 `.env.bak`, `.env.local`, `.env.production` 같은 변형 |
| Git metadata | `.git` 디렉터리 (`/.git/config`, `/.git/HEAD` 등) |
| Credential file | `.aws`, `.azure`, `.config/gcloud`, `.docker`, `.kube`, `.ssh` 아래의 파일 |
| Directory metadata | `.DS_Store`, `.svn`, `.hg`, `.bzr` |
| Path traversal | `../`가 들어간 요청. 쿼리 문자열(`/?file=../../.env`), `%2e`, 이중 인코딩, 역슬래시도 봅니다 |
| WordPress login | `wp-login.php` |

유형마다 다음을 보여 줍니다.

- 요청 수와 HTTP 상태별 건수
- 요청이 많은 출처 IP 3개
- 2xx 응답 중 평소 첫 화면(`/`의 200 응답에서 가장 흔한 크기)과 크기가 같은 건수. 모두 같으면 첫 화면이 나간 것으로 보인다고 안내합니다.
- 확인할 사항. 2xx 응답이 있으면 실제 응답 내용을, 3xx 응답이 있으면 리다이렉트 대상(예: HTTPS 사이트)의 응답을 확인하도록 안내합니다.

경로의 대소문자와 `%2e` 같은 URL 인코딩은 구분하지 않습니다.

```sh
java -jar aloft.jar -f access_log --security
java -jar aloft.jar -f access_log --security --status 2xx

```

### 읽을 수 있는 로그 예

아래 형식들로 테스트했습니다. 칸 순서가 달라도 형식을 추정합니다. 형식은 파일마다 따로 정하므로 파일끼리는 달라도 되지만, 한 파일 안에서는 형식이 같아야 합니다.

```text
# Apache combined
192.168.0.10 - - [30/Nov/2026:10:00:01 +0900] "GET /index.html HTTP/1.1" 200 1024 "-" "Mozilla/5.0 ..."
# JEUS (처리시간 포함)
10.10.1.5 "GET /index.jsp HTTP/1.1" 200 1500 [2016.07.28 09:00:01] 12ms
# nginx ($request_time 포함, 소수 응답시간)
203.0.113.9 - - [30/Nov/2026:10:00:01 +0900] "GET /api/list HTTP/1.1" 200 512 "-" "curl/8.0" 0.125
# NGINX Ingress Controller (숫자 칸이 여러 개이면 응답 코드 뒤의 첫 소수 칸인 $request_time을 응답시간으로 씁니다)
192.0.2.1 - - [07/Feb/2026:11:49:15 +0000] "GET /products/42 HTTP/1.1" 200 59 "-" "curl/8.4.0" 91 0.012 [default-web-8080] [] 172.17.0.5:8080 59 0.011 200 68fa971ce4dfce685fdc01c877bfa645
# IIS W3C 확장 로그 (#Fields: 머리말의 칸 이름으로 위치를 정합니다. 머리말이 다시 나오면 그때부터 새 위치를 씁니다)
#Fields: date time cs-method cs-uri-stem cs-uri-query c-ip cs(User-Agent) sc-status sc-bytes time-taken
2026-11-30 01:00:00 GET /default.aspx id=1 203.0.113.9 Mozilla/5.0+(Windows+NT+10.0) 200 1500 15
# ISO 8601 시각, IPv6 주소
2001:db8::1 - - [2026-11-30T10:00:00+09:00] "GET / HTTP/1.1" 200 593

```

형식을 읽는 방식에서 알아둘 점입니다.

- 응답시간 칸 후보가 여러 개이면 응답 코드 뒤에서 처음 나오는 소수 칸을 쓰고, 그렇게 골랐다는 것을 `NOTE`로 알립니다.
- `PATCHp /products/42 HTTP/1.1`처럼 메서드만 잘못된 요청은 URI와 프로토콜을 그대로 집계하고, 메서드는 로그에 적힌 대로 보여 줍니다. `"quit"`처럼 요청 형태가 아닌 줄은 메서드, URI, 프로토콜을 `-`로 셉니다.
- IIS의 `#Fields:` 머리말은 그 파일 안에서만 적용합니다.
- 날짜와 시간이 따로 있는 칸(`2026-11-30 10:00:00+09:00`)에 붙은 오프셋도 읽습니다. 날짜 표기가 다른 파일을 함께 읽으면 첫 요청의 표기로 통일해 보여 줍니다.
- IIS 로그에서 새 `#Fields:` 없이 다른 칸 구성의 줄이 이어지면, 앞서 나온 머리말 중 칸 수가 같은 것으로 읽습니다. 맞는 머리말이 없으면 그 줄은 제외하고 경고합니다.

### 웹으로 보기

```sh
java -jar aloft.jar -f /var/log/httpd/access_log -s -p 8080

```

브라우저에서 `http://127.0.0.1:8080/`을 열면 같은 결과를 HTML 표로 볼 수 있습니다. 기본 바인딩 주소는 `127.0.0.1`입니다. 다른 PC의 접속을 허용하려면 `-b 0.0.0.0`을 지정합니다. 인증 기능이 없으므로 신뢰할 수 있는 네트워크에서 사용해야 합니다.

`-fi`를 함께 주면 공인 IP의 국가, 도시, 기관을 `http://ip-api.com`에서 조회해 표시합니다. 이때 로그의 IP 주소가 외부 서비스로 전송됩니다.

## 실행 옵션

| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-v`, `--version` | 버전 출력 |
| `-f`, `--filename` | 접근 로그 파일. 여러 번 쓰거나 `-f` 없이 파일 이름만 나열해도 됩니다. gzip 파일도 읽습니다 |
| `-e`, `--encoding` | 로그 파일 문자셋 (예: `UTF-8`, 기본: JVM 기본값) |
| `--from`, `--to` | 이 로그 시각 범위만 분석 (`yyyy-MM-dd[ HH:mm[:ss]]`, 양 끝 포함) |
| `--html` | 결과를 HTML 파일로 저장 |
| `--json` | 결과를 JSON 파일로 저장 |
| `--trend` | N분 단위의 요청 수, 4xx, 5xx, 5xx 비율, 응답시간 p95 추이. N은 하루를 나누는 분(1, 5, 10, 15, 30, 60 등)이나 `auto` |
| `--compare-at` | 이 시각(`yyyy-MM-dd[ HH:mm[:ss]]`) 앞과 뒤의 5xx 비율을 비교하고, 변화를 URI 자체의 변화와 요청 구성 변화로 나눠 표시 |
| `--compare-files` | 같은 비교를 첫 로그 파일과 나머지 로그 파일로 수행 |
| `--ip` | 이 클라이언트 IP의 요청만 분석. `.`이나 `:`로 끝나면 접두어 |
| `--uri` | URI가 이 값으로 시작하는 요청만 분석. `*`로 시작하면 포함 검색 |
| `--status` | 이 응답 코드(`404`)나 분류(`5xx`)의 요청만 분석 |
| `--security` | .env 파일, .git 디렉터리, 자격 증명 파일, 디렉터리 메타데이터, 경로 탐색(`../`), WordPress 로그인 경로 요청을 찾아 Security Findings에 표시 |
| `-s`, `--server` | 결과를 HTML로 제공 |
| `-b`, `--bind` | 서버 바인딩 주소 (기본 `127.0.0.1`) |
| `-p`, `--port` | 서버 포트 (기본 `8080`) |
| `-fi`, `--findip` | 공인 IP 정보 조회 (HTML 결과, ip-api.com) |
| `-mr`, `--maxrows` | 표마다 최대 행 수 (기본 30) |
| `-d`, `--debug` / `-dl`, `--debuglevel` | 디버그 로그 / 레벨(1~3) |
| `-o`, `--output` | v1.0.7 호환용, 무시됨 |

### 종료 코드

| 코드 | 의미 |
|---|---|
| 0 | 정상 |
| 1 | 로그 파일 없음, 입력 없음, 로그를 읽거나 결과 파일을 쓰다가 난 오류 |
| 2 | 잘못된 옵션, 잘못된 옵션 값, 함께 쓸 수 없는 옵션, 출력 파일이 입력 로그와 같음 |

## 결과

- Time Summary: 시작, 종료 시각, 기간, 초당 요청 수, 초당/분당 최대 요청 수(피크). 기간은 실행하는 컴퓨터의 시간대나 서머타임과 관계없이 계산합니다.
- Time: 1시간 단위 요청 수, `--trend`를 주면 시간 구간별 추이(요청 수, 4xx, 5xx, 5xx 비율, p95)
- IP Address: 전체, C 클래스별, 사설 IP
- HTTP Method, HTTP Response Code, HTTP Protocol
- URI: 전체, GET 파라미터 제외, 동적 요청만, 확장자별, 200/403/404/5xx 요청, CGI 관련 요청
- Client: OS, 브라우저, 봇 (User-Agent가 있는 경우)
- Response Bytes: 합계, 평균, 최소, 최대 (값이 있는 경우)
- Duration: 합계, 평균, 최소, 최대, p50/p90/p95/p99, 총 시간과 평균 시간 기준의 느린 URI 순위 (응답시간 칸이 있는 경우). 형식이 다른 파일의 단위가 섞이면 Unit에 `mixed, not converted`로 표시합니다.
- Comparison: 두 구간의 요청 수와 5xx 비율, 변화와 95% 범위, URI 자체의 변화와 요청 구성 변화, 변화에 크게 기여한 URI 표 (`--compare-at`이나 `--compare-files`를 준 경우)
- Security Findings: 유형별 요청 수, 상태별 건수, 출처 IP, 확인할 사항 (`--security`를 준 경우)

JSON 출력에는 같은 내용이 `summary`와 `tables`로 들어가고, 필터를 쓴 경우 `filter`에 조건이 기록됩니다.

## 제한 사항

- 로그 형식을 파일마다 몇 줄의 샘플로 추정하므로, 한 파일 안에 형식이 섞인 로그에서는 칸을 잘못 잡을 수 있습니다.
- URI와 IP를 메모리에 저장하므로 대용량 로그는 `java -Xmx1g -jar aloft.jar ...`처럼 힙을 늘려야 할 수 있습니다.
- 로그 파일은 JVM 기본 문자셋으로 읽습니다. 한글 URI 등이 깨지면 `-e UTF-8`처럼 문자셋을 지정합니다.
- 응답시간 단위는 로그에 적힌 그대로입니다(`ms` 접미사가 있으면 ms, Apache `%D`는 마이크로초, `%T`는 초). 형식이 다른 파일을 함께 읽어도 단위를 환산하지 않으므로, 단위가 다르면 Duration 통계는 파일별로 따로 봐야 합니다.
- `--from`, `--to`, `--compare-at`의 시각은 첫 요청의 오프셋 기준입니다. 오프셋이 없는 시각(JEUS 등)은 적힌 그대로 쓰므로, 시간대가 다른 서버의 오프셋 없는 로그를 함께 읽으면 시각이 어긋납니다. 오프셋을 맞춘 요청은 표시에서 오프셋 글자가 빠집니다.
- 응답시간 칸을 여러 후보 중에서 고른 경우(`NOTE` 출력)는 추정입니다. `$request_time`보다 업스트림 시간을 앞에 둔 사용자 정의 형식에서는 다른 칸이 잡힐 수 있습니다.
- `--security`는 정해진 경로 유형만 세고, 2xx 응답의 실제 내용은 알 수 없습니다. 첫 화면과 크기가 같다는 표시는 추정이므로 의심스러우면 직접 요청해 확인해야 합니다. 문서 루트 안에서 끝나는 정상적인 `../` 링크도 Path traversal로 셉니다.
- `--ip`, `--uri`, `--status`를 쓰면 기간과 초당 요청 수도 맞는 요청만으로 계산합니다.
- `--trend`는 응답시간이 있는 로그에서 요청마다 메모리를 조금 더 씁니다.
- 두 구간 비교의 95% 범위는 요청이 서로 독립이라고 보고 계산합니다. 장애 때는 오류가 몰려 나오므로 실제 불확실성은 더 큽니다. 비교 대상은 5xx 비율뿐이고 응답시간은 비교하지 않습니다.
- 상시 로그 수집, 대시보드, 실시간 모니터링은 지원하지 않습니다.
- 내장 HTTP 서버에는 인증 기능이 없습니다. `-fi`를 사용하면 로그의 공인 IP 주소가 외부 서비스로 전송됩니다.

## 변경 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v1.1.12 | 2026-12-08 | 형식이 다른 파일을 함께 읽을 때 요청이 빠지던 문제, UTC 오프셋이 다른 시각 맞춤, 서머타임을 걸친 로그의 기간 계산, 단위가 섞인 응답시간 표시 |
| v1.1.11 | 2026-12-04 | `--compare-at`, `--compare-files`: 두 구간의 5xx 비율 비교와 변화 분해 |
| v1.1.10 | 2026-12-03 | 메서드만 잘못된 요청의 URI와 프로토콜 집계, NGINX Ingress 형식의 응답시간, IIS에서 머리말 없이 칸 구성이 바뀌는 줄 |
| v1.1.9 | 2026-12-03 | `--trend` 추이, `--ip`/`--uri`/`--status` 필터, 보안 항목의 출처 IP, 출력 파일이 입력 로그를 덮어쓰던 문제, IIS `#Fields:` 재등장, 빈 줄 집계 |
| v1.1.8 | 2026-12-03 | `--security`: 자격 증명 파일, 디렉터리 메타데이터, 경로 탐색 집계, 첫 화면과 같은 크기의 2xx 표시, 3xx 안내 |
| v1.1.7 | 2026-12-03 | `--security` 옵션: .env, .git, WordPress 로그인 경로 요청 집계와 확인할 사항 안내 |
| v1.1.6 | 2026-12-02 | 목록에 없던 응답 코드만 있는 로그의 코드 표, 제외한 줄이 다른 통계에 남던 문제, `format=` 머리말, 파일 저장 오류 처리 |
| v1.1.5 | 2026-12-02 | v1.1.4의 메모리 부족과 응답 코드 누락 수정, IPv6, ISO 8601 시각, IIS W3C, 탭 구분 로그, 로캘 소수점 |
| v1.1.4 | 2026-12-01 | PATCH 등 메서드 지원, 시간 순서가 섞인 로그의 기간과 피크, 잘못된 줄 경고, 정적 요청 분류, 날짜 옵션 검증, 응답시간 소수 |
| v1.1.3 | 2026-12-01 | LG Smart TV OS 판별, xml 요청을 정적 요청으로 분류 |
| v1.1.2 | 2026-11-30 | 칸 나누기와 형식 감지 개선, 응답시간 백분위수와 느린 URI, 5xx 표, 피크, User-Agent 판별, 여러 파일과 gzip, 시간 범위, HTML/JSON 파일 출력 |
| v1.1.1 | 2026-11-30 | 프로토콜 없는 요청이나 URI 공백으로 칸이 밀리던 문제, 시간대별 Per 값 수정, 대용량 로그 속도 개선 |
| v1.1.0 | 2026-11-30 | Java 5 지원, Jetty 제거, HTML 이스케이프, 서버 기본 `127.0.0.1:8080`, ip-api 조회는 `-fi`일 때만, 집계 버그 수정 |
| v1.0.7 | 2016-08-17 | 최초 배포 (Java 6 이상, Jetty 내장, 서버 기본 `0.0.0.0:80`) |

변경 내역은 [RELEASE_NOTES.md](RELEASE_NOTES.md)에 있습니다. 이전 버전의 jar는 [Releases](https://github.com/sarcio/aloft/releases)와 버전별 태그에서 받을 수 있습니다.

### v1.0.7에서 바뀐 동작

- 서버 기본값이 `0.0.0.0:80`에서 `127.0.0.1:8080`으로 바뀌었습니다.
- 서버 모드에서 IP 정보를 자동으로 조회하지 않습니다(`-fi` 필요).
- 알 수 없는 옵션은 오류로 종료합니다. 로그 파일이 없으면 종료 코드 1입니다.
- 같은 건수의 행은 값 순으로 정렬됩니다. 확장자 표가 실제 확장자(html, jsp, ...)로 집계됩니다.

## 관련 문서

- [배포 파일](https://github.com/sarcio/aloft): `aloft.jar`
- [소스 저장소](https://github.com/sarcio/aloft-src)
- [릴리스 노트](RELEASE_NOTES.md)

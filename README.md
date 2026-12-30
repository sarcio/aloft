# aloft

Access Log File Tester (v1.1.34)

Apache HTTP Server, nginx, IIS, JEUS, AWS ALB 등의 접근 로그를 읽어 요청 통계와 응답시간 분석 결과를 보여주는 도구입니다.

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
- Apache common/combined, nginx, NGINX Ingress Controller, IIS W3C 확장 로그, JEUS, 탭으로 구분한 로그, AWS Application Load Balancer 로그, 한 줄에 JSON 객체 하나인 로그(JSON lines)를 읽습니다. IPv4와 IPv6 주소, `30/Nov/2026:10:00:01`, `2026.11.30 10:00:01`, ISO 8601 시각을 인식합니다. 시각의 숫자는 전각(`２０２６`) 같은 ASCII가 아닌 숫자도 ASCII 숫자로 읽습니다(`--from`, `--to`, `--compare-at`도 같음).
- 초당/분당 최대 요청 수(피크)와 1시간 단위 요청 수를 보여 줍니다.
- 응답 바이트 통계와 응답시간 통계, 백분위수(p50/p90/p95/p99), 느린 URI 순위를 제공합니다.
- `--trend`로 시간 구간별 요청 수, 4xx, 5xx, 5xx 비율, 응답시간 p95 추이를 봅니다.
- `--slo 500ms`로 응답시간이 한도 안에 든 요청의 비율을 전체, URI별, 추이 구간별로 보고, 한도를 넘은 요청이 한 URI나 한 시기에 몰렸는지, 타임아웃처럼 같은 값에 몰렸는지, 부하를 따라가는지를 Findings로 알려 주며, `--latency`로 응답시간의 구간별 분포와 가장 느린 개별 요청(원본 파일과 줄 번호)을 봅니다.
- `--compare-at`이나 `--compare-files`로 배포 전후 같은 두 구간의 5xx 비율을 비교하고, 변화를 URI 자체의 오류율 변화와 요청 구성 변화로 나눠 봅니다.
- `--ip`, `--uri`, `--status`로 특정 클라이언트, 경로, 응답 코드의 요청만 골라 다시 집계합니다.
- `--security`로 .env 파일, .git 디렉터리, 자격 증명 파일, 경로 탐색 같은 스캔 요청을 찾아 상태별 건수, 출처 IP, 확인할 사항을 알려 줍니다.
- `--incident`로 시간을 지정하지 않고 로그 전체에서 404, 429, 5xx, 느린 응답이 평소보다 두드러지게 많은 구간을 찾고, 그 증가가 몰린 경로, 볼 원본 줄(파일과 줄 번호), 같은 조건을 다시 보는 명령을 맨 앞에 요약합니다. 요청이 하나도 없는 시간(관측 공백)과, 404 경로마다 그 링크가 있는 페이지(Referer)도 알려 줍니다.
- `--incident`는 실패가 경로 밖의 칸(클라이언트 대역, User-Agent, 메서드, 응답 코드, 파일)에서 한 값에 몰렸는지도 찾고, 실패 비율이 어느 시각부터 올라가거나 내려가 그대로인 변화 시점을 찾아 그 앞뒤를 비교하는 명령을 알려 줍니다.
- `--fail-if "5xx% > 1"`처럼 결과에 대한 조건을 주면, 조건이 참일 때 종료 코드 3으로 끝나 cron이나 CI에서 바로 쓸 수 있습니다.
- 여러 파일과 gzip 파일, 표준 입력(`-`)을 읽고, `--from`/`--to`로 지정한 시간 범위만 분석할 수 있습니다. 파일마다 형식을 따로 정하므로 Apache 로그와 IIS 로그처럼 형식이 다른 파일을 함께 줄 수 있습니다.
- UTC 오프셋이 다른 요청(`+0900`과 `+0000`)이 섞여 있으면 첫 요청의 오프셋으로 시각을 맞춰 집계합니다.
- 콘솔, HTML 파일, JSON 파일로 출력하고, 내장 HTTP 서버로 결과를 브라우저에서 볼 수 있습니다.
- `-fi`로 공인 IP의 국가, 도시, 기관을 조회합니다. 외부 통신은 이 옵션을 쓸 때만 발생합니다.
- 응답 코드가 없거나 잘못된 줄, 빈 줄, `#`이나 `format=`으로 시작하는 머리말은 요청 수에서 빼고, 제외한 줄 수를 경고로 알립니다.
- 시간, 클라이언트 IP, 응답 코드 칸을 찾지 못하면 경고하고, 접근 로그가 아닌 파일이나 응답 코드 키가 없는 JSON 로그는 오류(종료 코드 1)로 알려 잘못 읽은 결과를 정상처럼 보이지 않게 합니다.
- JSON 출력은 고정된 camelCase 키와 숫자 값을 써서 스크립트에서 바로 읽을 수 있습니다.
- 고유 URI나 IP가 아주 많은 로그는 `--maxkeys` 상한으로 드문 값을 버려 메모리를 일정하게 유지합니다.

## 요구사항

- Java 5 이상 (외부 라이브러리 불필요, 단일 JAR로 실행)

## 사용법

```sh
java -jar aloft.jar -f /var/log/httpd/access_log

```

`-f`를 생략하면 로그 파일 경로를 물어봅니다. 경로를 따옴표째 붙여 넣어도 따옴표를 벗겨 읽고, `~/access.log`처럼 `~`로 시작하는 경로는 홈 폴더로 풀어 읽습니다. 없는 파일이나 디렉터리이면 이유를 알리고 다시 묻고, `h`(또는 `help`)는 도움말, `q`(또는 `quit`)는 종료(코드 0)입니다. 빈 줄이나 입력 끝은 `no file name given`과 종료 코드 1입니다. 결과는 아래처럼 파일로 저장할 수 있습니다. 배너와 진행 메시지도 표와 함께 stdout으로 나가므로 파일에 같이 들어가고, 경고와 오류만 stderr로 나갑니다.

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

파일 이름 대신 `-`를 주면 표준 입력을 읽습니다. gzip도 그대로 받습니다. 표준 입력은 한 번만 읽을 수 있으므로, 형식을 정하는 데 쓴 앞부분(빈 줄이 아닌 5000줄)을 기억해 두었다가 이어서 분석합니다. `-`는 한 번만 줄 수 있고, 다른 파일과 함께 줄 수 있습니다.

```sh
zcat access_log.*.gz | java -jar aloft.jar -
kubectl logs deploy/ingress-nginx-controller | java -jar aloft.jar -f -
java -jar aloft.jar before.log - --compare-files < after.log

```

형식이 다른 파일을 함께 줘도 됩니다. 파일마다 형식을 따로 정하고, 형식이 섞여 있으면 `NOTE`로 알립니다. 요청이 너무 적어 형식을 정하지 못한 파일은 형식이 판별된 가장 가까운 파일의 형식으로 읽습니다. IIS의 `#Fields:` 머리말이 있는 파일은 첫 머리말에 `sc-status`가 없어도 다른 파일의 형식을 빌리지 않고 자기 머리말로 읽습니다.

```sh
java -jar aloft.jar apache_access.log u_ex261130.log

```

UTC 오프셋이 적힌 시각은 첫 요청(응답 코드가 유효하고 시각을 끝까지 읽은 첫 줄)의 오프셋으로 맞춥니다. `10:00:00 +0900`과 `01:00:00 +0000`은 같은 시각으로 집계되고, 추이, 시간대별 표, 피크, `--from`, `--to`, `--compare-at`이 모두 맞춘 시각을 씁니다. IIS W3C 로그는 UTC로 봅니다. 따로 적힌 날짜와 시각(IIS의 `date`, `time` 칸)은 달력만 검사하므로, JVM의 시간대가 건너뛴 날짜(`Pacific/Apia`의 2011-12-30)나 서머타임으로 없는 시각도 그대로 읽습니다. 오프셋을 맞춘 요청이 있으면 기준 오프셋을 `NOTE`로 알리고, 오프셋이 모두 같은 로그의 결과는 달라지지 않습니다.

달력에 없는 시각(2월 30일, 평년 2월 29일, 4월 31일, 13월, 24시, 60분이나 60초)은 가까운 시각으로 바꾸지 않고 시각이 없는 요청으로 읽습니다. 요청 수와 상태별 건수에는 들어가지만 시작과 끝 시각, 시간대별 표, 피크, 추이, `--incident`의 구간에는 들어가지 않고, `--compare-at`에서는 시각을 읽지 못한 요청으로 빠지며, `--from`이나 `--to`를 주면 범위 밖으로 봅니다. 그런 요청의 수와 첫 요청의 파일과 줄 번호를 `WARNING`으로 알립니다. 범위를 벗어난 UTC 오프셋(`+09:60`, `+24:00`, `-00:60`, 별도 칸의 `+0960`처럼 시가 23, 분이 59를 넘는 것)도 다른 오프셋으로 환산하지 않고 같은 방식으로 시각이 없는 요청으로 읽으며, 따로 `WARNING`으로 알립니다. 이런 요청은 기준 오프셋을 정하지 않습니다.

결과를 HTML이나 JSON 파일로 저장할 수 있습니다. 출력 파일이 입력 로그와 같거나 `--html`과 `--json`이 같은 파일이면 로그를 덮어쓰지 않고 오류로 끝납니다. macOS처럼 대소문자를 구분하지 않는 파일시스템에서 아직 없는 `NewReport.out`과 `newreport.out`도 같은 파일로 알아보고 분석 전에 오류(종료 코드 2)로 끝납니다. 이미 있는 출력 파일은 같은 폴더의 임시 파일에 끝까지 쓴 뒤 교체하므로 쓰는 도중 실패해도 기존 파일이 남고, 로그의 다른 이름(하드 링크)으로 써도 로그는 그대로입니다. 쓸 수 없는 파일(읽기 전용)은 오류(종료 코드 1)로 거부합니다. 폴더에 파일을 만들 권한이 없어 임시 파일을 만들 수 없으면, 파일 자체는 쓸 수 있어도 그 자리에 덮어쓰지 않고 오류(종료 코드 1)로 거부합니다. 그 파일이 로그의 하드 링크일 수 있기 때문입니다. `/dev/stdout`처럼 `/dev/`, `/proc/` 아래의 대상만 바로 씁니다.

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

`--compare-at 시각`은 그 시각보다 앞선 요청(Before)과 그 시각부터의 요청(After)의 5xx 비율을 비교합니다. 시각은 `--from`과 같은 형식(`yyyy-MM-dd[ HH:mm[:ss]]`)이고 로그에 적힌 시각과 그대로 비교합니다. `--from`, `--to`, `--compare-at`의 날짜 구분자는 `-`, `/`, `.` 중 같은 것을 두 번 쓰고, 시각 앞에는 공백 한 칸이나 `T`를 씁니다. 숫자만 쓴 `yyyyMMdd[HHmm[ss]]`도 받습니다. 그 밖의 형식(`09::00`, `0:900`, 끝에 붙은 `/` 등)은 시각을 추측하지 않고 종료 코드 2로 거부합니다. `--compare-files`는 같은 비교를 첫 로그 파일(Before)과 나머지 파일(After)로 합니다. 둘 중 하나만 쓸 수 있습니다.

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
  - 95% range of the change (points) : -15.92 to 7.35
  - Change from the 5xx rate of the same URIs (points) : 3.11
  - Change from the request mix (points) : -6.16
  - Review : The difference is within what chance alone can produce with these request counts. The 5xx rate of the same URIs went up while the total went down: ...

  <> 5xx Change by URI
| URI            | Before | Before 5xx % | After | After 5xx % | By rate | By mix |
| /api/checkout  |     20 |        20.00 |    10 |       30.00 |    3.11 |  -7.72 |
| /api/order/*   |      0 |            - |     2 |       50.00 |    0.00 |   1.56 |
```

- `5xx % change`는 After 비율에서 Before 비율을 뺀 값(퍼센트포인트)이고, `95% range`는 요청 수를 감안한 그 값의 범위입니다(양쪽 비율의 Wilson 구간으로 만드는 Newcombe 방식). 범위가 0을 포함하면 우연으로도 나올 수 있는 차이입니다. 요청이 몇 건뿐이거나 한쪽 비율이 0%나 100%여도 범위의 폭이 0이 되지 않으므로, 1건 대 1건의 차이를 뚜렷한 악화로 판정하지 않습니다.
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
- 요청이 많은 출처 IP 3개. 유형마다 출처를 10000개까지 기억하고, 넘으면 요청이 가장 적은 출처부터 버립니다(`--maxkeys`와는 따로입니다). 늦게 나와 요청이 많아진 출처도 잡히지만, 버린 출처가 있으면 순위에서 빠지거나 건수가 적게 나올 수 있으므로 `sources` 줄과 JSON의 `topSourcesApproximate`로 알립니다. 유형별 요청 수와 상태별 건수는 언제나 정확합니다.
- 2xx 응답 중 평소 첫 화면(`/`의 200 응답에서 가장 흔한 크기)과 크기가 같은 건수. 모두 같으면 첫 화면이 나간 것으로 보인다고 안내합니다. 2xx 응답 크기는 유형마다 10000가지까지 기억하고, 넘으면(요청마다 크기가 다른 응답) 가장 드문 크기부터 버립니다. 이때는 같은 크기 건수를 `at least`로 적고(실제보다 적을 수는 있어도 많지는 않습니다) `2xx sizes` 줄과 JSON의 `sizesApproximate`로 알립니다. 평소 첫 화면 크기를 정하는 `/`의 200 응답 크기도 10000가지까지 기억하고, 넘으면 가장 드문 크기부터 버려 늦게 나온 흔한 크기도 셉니다. 버린 크기가 있으면 `front page size` 줄과 JSON의 `frontPageSize`로 알리고, 가장 흔한 크기가 버린 크기를 고려해도 확실할 때만 비교합니다. 확실하지 않으면 크기를 비교하지 않고 확인할 사항만 안내합니다. 크기는 표기와 관계없이 같은 값으로 비교하고 적습니다. `01000`, 전각 숫자 `１０００`, `1000`은 모두 1000바이트이고 `-0`은 0바이트입니다.
- 확인할 사항. 2xx 응답이 있으면 실제 응답 내용을, 3xx 응답이 있으면 리다이렉트 대상(예: HTTPS 사이트)의 응답을 확인하도록 안내합니다.

경로의 대소문자와 `%2e` 같은 URL 인코딩은 구분하지 않습니다.

```sh
java -jar aloft.jar -f access_log --security
java -jar aloft.jar -f access_log --security --status 2xx

```

### 장애 구간 찾기

`--incident`는 시간을 지정하지 않아도 로그 전체를 5분 구간(`--trend N`을 주면 N분)으로 나눠, 404, 429, 5xx, 느린 응답이 기준보다 두드러지게 많은 구간을 찾습니다. 결과의 맨 앞(콘솔, HTML, JSON 모두)에 "언제 시작됐나, 어느 요청에 몰렸나, 어느 줄을 볼까"를 요약하고, 자세한 내용은 뒤쪽의 Incident Analysis에 둡니다.

```sh
java -jar aloft.jar -f access_log --incident
java -jar aloft.jar access_log.1 access_log --incident --baseline day
zcat access_log.*.gz | java -jar aloft.jar --incident -

```

`--interactive`를 주면(`--incident`도 함께 켜집니다) 보고서를 모두 출력한 뒤 번호로 탐색하는 화면이 이어집니다. 이미 모은 결과를 펼쳐 볼 뿐이라 로그를 다시 읽지 않고, 시간, 상태 코드, URI를 다시 입력하거나 재현 명령을 복사할 필요 없이 구간에서 경로, 원본 줄까지 내려갈 수 있습니다.

```sh
java -jar aloft.jar -f access_log --interactive
```

- 구간 목록에서 번호를 고르면 그 구간의 요약(기준과의 차이, 몰린 경로, 클라이언트 수, 재현 명령)과 경로 목록이 나옵니다.
- 경로 번호를 고르면 그 경로의 구간 안 실패 건수와 기준 구간의 건수, 파일 이름과 줄 번호가 붙은 예시 줄(가림 처리됨, 경로당 최대 3줄), 그 경로만 보는 재현 명령이 나옵니다.
- `c`는 구간의 재현 명령, `l`은 구간의 볼 줄, `b`(또는 `back`)는 구간 목록으로 돌아가기, `q`(또는 `quit`)나 입력 끝은 종료, `h`(또는 `help`)는 도움말입니다. 대소문자와 앞뒤 공백은 무시하고, 잘못된 입력은 이유를 알리고 다시 묻습니다.
- 두드러진 구간이 없으면 전체 요청 수와 응답 코드만 보여 주고 끝납니다.
- 로그를 표준 입력(`-`)으로 주면 키를 읽을 수 없고, `--server`와는 함께 쓸 수 없고, 로그 파일을 주지 않으면 파일 이름을 묻지 않으므로 모두 종료 코드 2입니다.
- 이번 버전은 이미 모은 결과를 탐색만 합니다. 조건을 바꿔 다시 분석하는 기능은 없습니다.

```text
##### Incident Summary
  - Worst window : 1995-07-12 10:20 ~ 10:24, 404 responses 41 of 441 requests (9.30%), baseline 0.28% in the previous 60 minutes (1995-07-12 09:20 ~ 10:19): 39.8 more than the baseline rate gives
  - Started : 1995-07-12 10:20 (the windows next to it do not stand out)
  - Concentrated on : /icons/ (4 paths, 38 of the 41 404 responses)
  - Clients : 3 clients; one client sent 38 of the 41
  - Other columns : client network *.ksc.nasa.gov (92.68% of the failures, 7.12% of the baseline requests)
  - Look at : NASA_access_log_Jul95.gz:820671
  - Reproduce : java -jar aloft.jar --from "1995-07-12 10:20" --to "1995-07-12 10:24" --status 404 --uri /icons/ --trend 1 NASA_access_log_Jul95.gz
  - Other windows that stand out : 334 (the next 4 are in Incident Analysis)
  - Level changes : none (no failure rate moved and stayed for 60 minutes or more)
  - Observation gaps : 1, the longest 1995-07-13 19:50 ~ 20:09 (no request for 20m, about 1001 expected)
  - Broken links : the log has no Referer column, so the pages that link to missing paths are unknown
```

- 기준(`--baseline`): `previous`(기본, 직전 60분), `day`(다른 날의 같은 시간 구간), `weekday`(다른 주의 같은 요일, 같은 시간 구간). 기준의 요청이 20건보다 적으면(로그의 처음, 다른 날이 없는 로그 등) 로그 전체에서 그 구간을 뺀 것을 기준으로 쓰고 이유를 적습니다.
- 느린 응답: 로그 전체 응답시간의 95번째 백분위수를 1, 2, 5에 10의 거듭제곱을 곱한 값으로 올린 기준(예: 50000, 0.5) 이상인 응답입니다. 응답시간 칸이 없으면 404, 429, 5xx만 봅니다.
- 두드러진 구간: 실패가 5건 이상이고, 기준 비율로 예상한 건수보다 3건 이상, 그리고 표준편차의 3배 이상 많은 구간입니다. 예상보다 더 실패한 건수(초과 실패 건수, Excess) 순으로 5개까지 보여 주고, 나머지는 개수만 알려 줍니다. `Started`는 같은 종류로 두드러진 구간이 이어질 때 그 처음입니다.
- 구간마다 경로별로 실패 건수, 요청 수, 기준 구간의 실패율, 초과 실패 건수를 보여 줍니다. 초과 실패 건수는 `--compare-at`과 같은 방법으로 경로 자체의 실패율 변화(By rate)와 요청 구성 변화(By mix)로 나누고, 모든 경로의 값을 더하면 구간의 초과 실패 건수가 됩니다. 경로는 쿼리 문자열을 떼고 숫자 id를 `*`로 묶습니다(`/api/order/*`).
- 한 디렉터리의 경로 두 개 이상이나 경로 하나가 실패의 절반을 넘으면 `Concentrated on`에 묶어서 보여 주고, 재현 명령의 `--uri`에 씁니다. 기준 구간에서 실패한 적이 없고 요청이 3건 이하인 경로의 실패는 "요청이 적은 경로의 첫 실패"로 따로 셉니다(스캐너나 깨진 링크 여러 개에서 흔함).
- `Clients`는 실패를 보낸 클라이언트 수입니다. 한 클라이언트가 대부분이면 서비스 장애보다 한 사용자나 도구의 요청일 가능성이 큽니다. 구간마다 클라이언트를 1000개까지 셉니다. 더 많으면 `more than 1000 clients`로 보이고, 가장 적게 센 클라이언트 자리를 새 클라이언트에 넘겨 늦게 몰린 클라이언트도 찾습니다. 이때 최다 건수는 확실히 보낸 건수의 하한이라 `at least`를 붙입니다(JSON은 `moreThan`이 `true`일 때 `top`이 하한). 주소가 없는 실패(주소 키가 없거나, 앞뒤 공백을 떼면 빈 값이나 `-`이거나, `,`, `" , "`, `-, -`처럼 쉼표로 나눈 조각이 모두 그런 목록)는 클라이언트로 세지 않고 `(450 without a client address)`처럼 따로 알립니다. 실패 모두에 주소가 없으면 `no client address in the 500 failures, so the clients are not known`으로 보이고, 한 사용자나 도구라고 판단하지 않습니다.
- `Other columns`: 경로 밖의 칸 중 클라이언트 대역(IPv4는 `a.b.c.0/24`, IPv6는 앞 세 묶음 `/48`(`::` 생략, 앞자리 0, 대소문자, `[주소]:포트`, `%zone`, IPv4 꼬리를 풀어 같은 대역은 표기가 달라도 하나로 셈), 호스트 이름은 `*.도메인`), User-Agent, 메서드, 응답 코드, 파일(여러 파일일 때)에서 실패의 절반을 넘게 차지하고, 기준 구간의 요청에서 차지하는 비율보다 2배 이상인 값입니다. 응답 코드는 기준 구간의 실패 안에서의 비율과 비교합니다(5xx 코드는 전체 요청에서 늘 드물기 때문). 평소에 없던 값이 먼저 나옵니다. 예를 들어 Elastic 예제 로그에서는 404 구간의 93%가 평소 요청에 없던 `144.76.95.0/24`와 `MJ12bot` User-Agent에서 왔다고 알려 줍니다. 가장 큰 경로와 첫 값이 함께 실패의 절반을 넘으면 `Together`에 그 건수를 적습니다. 구간 상세에는 칸, 값, 실패 건수, 실패 중 비율, 기준 비율, 그 값의 실패율과 기준 실패율 표가 나옵니다.
- `Level changes`(변화 시점): 404, 429, 5xx, 느린 응답의 비율이 어느 시각부터 2배 이상 높아지거나 낮아져 60분 이상 그대로인 때입니다. 5분 구간으로는 두드러지지 않는 "배포 뒤 조금씩 계속 나빠진" 경우를 잡습니다. 비율이 다른 곳에서 나누는 이진 분할로 찾은 뒤, 앞뒤 차이가 10건 이상이고 통계적으로 뚜렷하며(로그우도비 15 이상), 앞뒤를 각각 반으로 나눠도 네 부분 모두 제 편에 있는 경우만 남기므로 짧은 급증은 변화 시점이 되지 않습니다. 요약에는 가장 큰 변화(`5xx responses 1.11% -> 10.00% from 2026-12-05 11:00, stayed until the end of the log (3h 0m)`)와 그 앞뒤를 보는 명령(5xx는 `--from`, `--to`, `--compare-at`, 나머지는 `--trend`)이 나오고, Incident Analysis의 Level Changes 표에 10개까지 나옵니다.
- 볼 줄: 몰린 경로마다 실패한 요청 두 줄을 파일 이름과 줄 번호(`파일:줄`, 표준 입력은 `standard input:줄`)로 보여 줍니다. 예시 줄은 클라이언트 주소(IPv4 끝자리, IPv6는 앞 두 묶음만, 호스트 이름은 첫 부분), 다른 IPv4 주소의 끝자리, common 로그의 사용자 이름, 쿼리 문자열의 값을 가립니다.
- 재현 명령은 그 구간과 응답 코드, 경로로 좁힌 aloft 명령입니다(`--trend 1`로 분 단위 추이). `--ip` 필터를 줬으면 그대로 붙습니다. `--uri`, `--from`, `--to`를 줬으면 처음 분석보다 넓어지지 않게 합니다. 시간은 구간과 한도가 겹치는 범위를 초까지 쓰고, `--uri`는 쿼리가 붙었거나 `*` 포함 조건이면 그대로, 경로가 더 좁은 접두어면 경로를 씁니다. `-e`로 준 문자셋도 붙습니다. 입력 파일은 처음 준 순서대로 붙이고, 이름이 `-`로 시작하는 파일(`-capture.log`, `--help`)은 옵션으로 읽히지 않게 `-f`를 앞에 붙입니다(표준 입력 `-`는 그대로). 경로별 재현 명령과 변화 시점의 앞뒤 명령도 같습니다. 경로가 없는 요청(메서드 없는 이상 요청, URI 키가 없는 JSON 줄)은 경로 `-`로 보이지만 `--uri`로 고를 수 없으므로, 그런 요청에 몰린 구간의 명령에는 `--uri`를 넣지 않습니다. 같은 구간에 다른 경로의 실패도 있으면 명령이 그것까지 고른다는 `Reproduce note`(JSON `commandNote`)를 붙입니다. URI가 정말 `-`인 요청(`GET - HTTP/1.1`)은 전처럼 `--uri -`를 씁니다.
- 관측 공백: 요청이 하나도 없는 구간이 두 개 이상 이어지고, 직전 60분의 요청 수로 보면 그동안 10건 이상 있었어야 하는 시간입니다. 로그 수집이 멈췄거나 서버가 응답하지 못한 시간일 수 있습니다. 긴 순서로 5개까지 보여 줍니다.
- 깨진 링크: 404 경로(쿼리 문자열 제외)마다 Referer를 셉니다. 한 페이지가 절반 넘게(2건 이상) 보냈으면 `page to fix`(그 페이지의 링크를 고칠 후보), Referer가 빈 요청이 절반을 넘으면 `direct`(외부 링크, 북마크, 직접 입력, 도구)입니다. 건수가 많은 경로 10개와 처음 나온 줄을 보여 줍니다. Referer 칸은 combined 형식(User-Agent 바로 앞의 따옴표 칸), IIS의 `cs(Referer)`, JSON lines의 `http_referer`, `referer`, `referrer` 키에서 읽습니다. AWS ALB 로그와 common 로그에는 Referer가 없습니다. Referer는 경로마다 20개까지 기억하고, 넘으면 건수가 가장 적은 것을 새 Referer로 바꾸며 새 Referer는 그 건수부터 셉니다. 그래서 늦게 나와도 절반 넘게 보낸 페이지는 입력 순서와 관계없이 남습니다. 이때 표의 Top Referer 건수는 그 페이지가 적어도 보낸 건수이고, `NOTE` 줄과 JSON의 `referersApproximate`, `topRefererCountMax`(많아야 보낸 건수), `refererLimit`으로 알립니다. 적어도 보낸 건수로 절반이 넘어야 `page to fix`이고, 많아야 보낸 건수로만 절반이 넘으면 `uncertain`(`Possibly a page to fix` 줄)입니다. Referer 칸이 있는 로그와 없는 로그를 함께 읽으면, Referer 칸이 없는 로그의 요청은 빈 Referer로 세지 않고 판정에서 뺍니다. 그런 경로는 요약과 안내 줄에 `judged on the 2 from logs with a Referer column, 8 from logs without one`처럼 판정에 쓴 요청 수와 뺀 요청 수를 적고, `NOTE` 줄과 JSON의 `noRefererColumn`(뺀 수), `judgedOn`(판정에 쓴 수)으로 알립니다.
- 로그를 두 번 읽습니다. 처음 읽을 때 구간마다 건수와 응답시간 분포를, 404 경로마다 Referer를 세고, 두 번째에는 보여 줄 구간과 그 기준 구간의 요청만 경로별로 셉니다. 예시 줄은 경로마다 3줄까지만 보관하므로 메모리는 로그 크기에 비례하지 않습니다. 표준 입력은 처음 읽을 때 임시 파일(gzip)에 복사해 두었다가 두 번째에 읽고, 끝나면 지웁니다.
- `--ip`, `--uri`, `--from`, `--to`와 함께 쓰면 조건을 통과한 요청만 봅니다. `--status`와는 함께 쓸 수 없습니다(골라낸 요청의 응답 코드가 모두 같아짐).

### 응답시간 한도와 분포

`--slo`는 응답시간이 한도 이하인 요청의 비율을 보여 주고, `--latency`는 응답시간이 어느 구간에 몰려 있는지와 가장 느린 요청을 보여 줍니다. 둘 다 백분위수의 표본이 아니라 읽은 응답시간 전부를 셉니다.

```sh
java -jar aloft.jar -f access_log --slo 500ms --trend 5 --fail-if "slo% < 99"
java -jar aloft.jar -f access_log --slo 500ms:99
java -jar aloft.jar -f access_log --latency --maxrows 10
```

```text
  <> Response Times within the Limit (--slo 500ms)
  - Limit            : 500 ms
  - Within the limit : 66.67% (8/12)
  - Over the limit   : 4

  <> Requests over the Limit by URI
| Value                                              |        Count |         Over |     Within % |
| /static/a.css                                      |            4 |            2 |        50.00 |

  <> Response Time Distribution
| Range                                              |        Count |            % | Cumulative % |
| 200 ~ 500                                          |            2 |        16.67 |        66.67 |
| 500 ~ 1000                                         |            2 |        16.67 |        83.33 |

  <> Slowest Requests
| URI             |     Duration |       Status |       Method |       Client |                Time |       Source |
| /static/a.css   |        12000 |          504 |          GET |   192.0.2.11 | 2026-12-29 12:01:11 |  access_log:11 |
```

- `--slo`의 한도는 `500ms`, `0.5s`, 또는 단위 없는 숫자입니다. 뒤에 `:99`처럼 목표 비율(0 초과 100 이하, 퍼센트)을 붙일 수 있습니다. `--slo`를 여러 번 주면 마지막 것만 쓰고, 앞 인자의 목표 비율은 남지 않습니다. `ms`와 `s`는 단위를 아는 로그(`ms` 접미사, IIS의 `time-taken`, JSON의 `_ms` 키, ALB의 초)에서 로그의 단위로 바꿉니다. Apache `%D`처럼 적힌 그대로인 로그는 단위 없이 그 로그의 숫자로 줍니다(`--slo 500000`). 단위를 모르는 로그에 `ms`나 `s`를 주면 바꿀 수 없다고 알립니다.
- 한도와 같은 응답시간은 한도 안입니다(500은 안, 500.001은 밖). 한도와 응답시간이 같은 부동소수점 값이 되는 긴 소수(`500.00000000000001`과 `500`)는 로그와 인자에 적힌 십진수로 비교하고, 분포의 구간 경계도 같습니다.
- Duration 아래에 한도 안의 비율과 건수, 한도를 넘은 요청이 많은 URI 순위(쿼리 문자열을 뺀 URI, `--maxrows`까지)가 나옵니다. `--trend`와 함께 주면 추이 표에 구간별 `Within SLO %` 칸이 붙습니다.
- `--fail-if "slo% < 99"`로 한도 안의 비율을 조건으로 쓸 수 있습니다. 다른 비율 조건처럼 반올림 전의 비율로 판정하고 `--slo`가 있어야 합니다.
- `--slo` 결과 끝의 Findings는 한도를 넘은 응답시간의 공통점을 숫자와 함께 짚고, 확인할 곳을 알려 줍니다. 접근 로그로는 원인을 알 수 없으므로 관찰한 사실과 볼 곳만 적습니다. 한도 초과가 20건 미만이면 집중 여부를, 응답시간이 100건 미만이면 전체 모양을 판단하지 않고, 해당하는 것이 없으면 `Nothing stands out`이라고 적습니다.

| Findings 줄 | 나오는 조건 | 볼 곳 |
|---|---|---|
| `Error budget` | `--slo 500ms:99`처럼 한도 뒤에 목표 비율을 줬을 때. 목표가 허용하는 초과 건수(전체 x (100 - 목표) / 100, 내림)와 실제 초과 건수, 그 배수나 사용률 | 목표를 지켰는지 |
| `Concentrated` | 초과의 절반 이상이 한 URI | 그 URI부터 |
| `Spread` | 초과의 절반을 가진 URI가 없고, URI가 없는 요청의 초과를 가장 많은 URI에 모두 더해도 절반이 안 됨 | 한 URI가 아니라 URI들이 함께 쓰는 것 |
| `URI unknown` | URI가 없는 요청의 초과가 많아 집중인지 분산인지 말할 수 없음. 미확인 건수와 확인 건수를 적음 | 로그에 URI가 왜 없는지 |
| `Slow as a whole` | 한도를 넘은 응답시간이 전체의 절반보다 많음(표본이 아니라 전부를 센 건수) | 용량이나 모든 요청이 거치는 것 |
| `Slow tail` | 위에 해당하지 않고 p99가 p50의 10배 이상(정확히 10배 포함, 십진수로 비교). 백분위수가 표본 추정이면 표본 크기를 함께 적음 | 일부 요청이 기다리는 것(잠금, 타임아웃, 다른 서버 호출) |
| `Same longest time` | 초과가 20건 이상이고, 가장 느린 100건 가운데 한도를 넘은 요청의 절반 이상이 최댓값의 2% 안(최댓값의 98% 이상, 로그의 십진수로 비교)에 몰림. 그중 5xx나 499의 건수도 적음 | 실패가 있으면 타임아웃 설정과 그 뒤의 서버, 없으면 고정 대기 |
| `One period` | 초과의 절반 이상이 한 15분 구간. 그 구간을 다시 보는 `--from`, `--to`, `--incident` 인자를 함께 적음 | 그 시각의 배포나 배치 작업 |
| `Slower under load` | 요청(응답시간이 없는 요청도 포함)이 가장 많은 5분 구간 상위 10%의 한도 안 비율이 나머지보다 5포인트 이상 낮음. 차이는 나누지 않고 정확히 비교하고, 한쪽에 응답시간이 없으면 판단하지 않음 | 용량, 또는 늘어난 요청 자체가 느린 요청인지 |
| `Not from load` | 위 두 무리의 차이가 1포인트 미만 | 요청 수와 무관한 원인 |

- `--latency`의 구간은 1, 2, 5에 10의 거듭제곱을 곱한 값(…, 100, 200, 500, 1000, …)으로 나누고 로그의 단위 그대로입니다. 구간은 아래 값 초과, 위 값 이하라서 정확히 500은 `200 ~ 500`에 들어갑니다. 응답시간 0은 `0` 행에 따로 세고, 값이 있는 첫 구간부터 마지막 구간까지 빈 구간도 보여 줍니다.
- 가장 느린 요청은 `--maxrows`건(최대 100건)이고, 쿼리 문자열을 포함한 URI, 응답시간, 응답 코드, 메서드, 클라이언트, 시각, 원본 파일과 줄 번호가 나옵니다. 응답시간이 같으면 먼저 읽은 요청이 앞입니다. 같은 부동소수점 값이 되는 긴 소수(`500.00000000000001`과 `500`)는 로그의 십진수로 순서를 정하고, 응답시간도 로그의 자릿수 그대로 적습니다.
- 필터(`--ip`, `--uri`, `--status`, `--from`, `--to`)를 주면 통과한 요청만 셉니다. 응답시간이 없는 로그에서는 보여 줄 것이 없다고 알리고, JSON의 `slo`에는 준 한도(`given`)와 이유(`reason`)를 남깁니다.

### 조건으로 실패 처리 (cron, CI)

`--fail-if`는 결과에 대한 조건이 참이면 결과와 보고서 파일을 다 쓴 뒤 `FAIL-IF`와 함께 종료 코드 3으로 끝냅니다. 여러 번 줄 수 있고, 하나라도 참이면 3입니다. 결과 끝의 Checks에 조건마다 참과 거짓, 실제 값이 나옵니다. 응답시간 값은 요약처럼 소수 셋째 자리로 반올림하지 않고 비교한 값 그대로(100.0004 ms, 0.0004 ms) 적습니다.

```sh
java -jar aloft.jar -f access_log --fail-if "5xx% > 1" --fail-if "p95 > 500ms" || echo "check failed: $?"
java -jar aloft.jar -f access_log --from "2026-12-23 09:00" --fail-if "changes > 0"

```

```text
##### Checks (--fail-if)
  - 5xx% > 1 : TRUE (5xx% = 5.56%, 60/1080)
  - requests < 10 : false (requests = 1080)

  FAIL-IF: 5xx% > 1 (5xx% = 5.56%, 60/1080)
```

- 형식은 `지표 비교 숫자`이고 비교는 `>`, `>=`, `<`, `<=`, `==`, `!=`입니다. 공백은 있어도 없어도 됩니다.
- 건수 조건(`requests`, `404`, `5xx`, `incidents`, `changes`)은 건수와 한도를 십진수로 비교합니다. 2건은 `1.99999999999999999`보다 크고 `2.00000000000000001`과 같지 않습니다.
- 지표: `requests`(요청 수), `404`나 `5xx` 같은 응답 코드나 분류의 건수, 그 뒤에 `%`를 붙인 요청 중 비율(`5xx%`), 응답시간 `p50`, `p90`, `p95`, `p99`, `avg`, `max`, `--slo` 한도 안에 든 응답시간의 비율 `slo%`, `--incident`의 두드러진 구간 수 `incidents`와 변화 시점 수 `changes`(이 둘은 `--incident`를 켭니다).
- 비율 조건은 반올림하기 전의 비율로 판정하고, 값 옆에 해당 요청 수와 전체 요청 수(`60/1080`)를 함께 적습니다. 3건 중 1건은 `33.33%`로 보이지만 `5xx% > 33.33`은 참입니다. 나누지 않고 해당 요청 수에 100을 곱한 값을 한도와 전체 요청 수의 곱과 십진수로 비교하므로, `11.11111111111111`처럼 긴 소수 한도도 그대로 판정합니다(9건 중 1건은 이 한도보다 큽니다).
- 응답시간에 `ms`나 `s`를 붙이면 로그의 단위로 바꿔 비교합니다. 십진수로 바꾸므로 `1.001s`와 `1001ms`는 언제나 같은 판정입니다. 단위를 아는 로그(`ms` 접미사, IIS의 `time-taken`, JSON의 `_ms` 키, ALB의 초)에서만 되고, Apache `%D`처럼 적힌 그대로인 로그는 단위 없이 그 로그의 숫자로 줍니다. 단위는 집계한 응답시간으로만 정하므로, 필터로 빠진 파일의 IIS 머리말이나 `ms` 접미사는 남은 요청의 단위를 바꾸지 않습니다.
- `avg` 조건은 로그에 적힌 응답시간을 십진수 그대로 더한 합계를 한도와 건수의 곱과 비교합니다. 요청 순서가 달라도 판정이 같고, 0.1, 0.2, 0.3ms의 평균은 정확히 0.2ms라서 `avg > 0.2ms`는 거짓, `avg == 0.2ms`는 참입니다. 값은 십진수로 나눈 평균(유효 숫자 16자리까지)이고, JSON의 `checks`에는 `sum`과 `count`가 함께 나옵니다.
- 필터(`--ip`, `--uri`, `--status`, `--from`, `--to`)를 주면 통과한 요청으로 계산합니다.
- 응답시간이 없는 로그의 응답시간 조건, 단위를 모르는 로그에 `ms`나 `s`를 준 조건은 확인할 수 없으므로 종료 코드 1입니다. 형식이 틀린 조건과 모르는 지표, `--server`나 `--interactive`와 함께 쓰는 것은 종료 코드 2입니다.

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
# AWS Application Load Balancer
https 2026-12-01T01:00:01.123456Z app/my-lb/50dc6c495c0c9188 203.0.113.1:45671 10.0.0.5:80 0.001 0.021 0.000 200 200 34 366 "GET https://www.example.com:443/api/a1?x=1 HTTP/1.1" "curl/7.46.0" ...
# JSON lines (nginx log_format escape=json, 쿠버네티스 등)
{"time":"2026-12-01T10:00:01+09:00","remote_addr":"203.0.113.1","request":"GET /api/a1 HTTP/1.1","status":200,"body_bytes_sent":123,"request_time":0.011}

```

형식을 읽는 방식에서 알아둘 점입니다.

- 응답시간 칸 후보가 여러 개이면 응답 코드 뒤에서 처음 나오는 소수 칸을 쓰고, 그렇게 골랐다는 것을 `NOTE`로 알립니다.
- `PATCHp /products/42 HTTP/1.1`처럼 메서드만 잘못된 요청은 URI와 프로토콜을 그대로 집계하고, 메서드는 로그에 적힌 대로 보여 줍니다. `"quit"`처럼 요청 형태가 아닌 줄은 메서드, URI, 프로토콜을 `-`로 셉니다.
- IIS의 `#Fields:` 머리말은 그 파일 안에서만 적용합니다. 파일 중간의 머리말이 `date`와 `time` 칸을 더하거나 빼면 시각도 그 줄부터 새 머리말대로 읽습니다(두 칸이 모두 있는 머리말 아래 요청만 시각이 있고, 나머지는 시각 없는 요청으로 셉니다).
- 날짜와 시간이 따로 있는 칸(`2026-11-30 10:00:00+09:00`)에 붙은 오프셋도 읽습니다. 날짜 표기가 다른 파일을 함께 읽으면 첫 요청의 표기로 통일해 보여 줍니다.
- IIS 로그에서 새 `#Fields:` 없이 다른 칸 구성의 줄이 이어지면, 앞서 나온 머리말 중 칸 수가 같은 것으로 읽습니다. 맞는 머리말이 없으면 상태 코드 자리에 숫자가 있어도 그 줄은 요청으로 세지 않고, 그런 줄의 수와 첫 줄의 파일과 줄 번호를 경고합니다(줄 내용은 적지 않습니다). `500`만 남은 한 칸짜리 줄도 같은 규칙으로 대조합니다.
- 공백으로 나눈 칸은 앞 칸이 쉼표로 끝나고 양쪽이 모두 IP 주소(또는 `-`, `unknown`)일 때만 `203.0.113.1, 10.0.0.9` 같은 주소 목록 한 칸으로 합칩니다. `/api/test,`처럼 쉼표로 끝나는 URI, 쿼리, User-Agent는 뒤 칸과 합치지 않습니다. IIS의 `#Fields:` 머리말 아래 줄은 머리말이 모든 칸을 정하므로 `unknown,`, `192.0.2.8,` 같은 값도 합치지 않습니다.
- IIS의 `#Fields:` 머리말에 `sc-status`가 없으면 그 머리말 아래 줄은 응답 코드가 없는 줄처럼 요청에서 빼고(요청 수, 바이트, 응답시간, 추이, 비교, 필터, `--fail-if`의 분모 모두), 그런 줄의 수와 첫 줄의 파일과 줄 번호를 경고합니다. 뒤에서 정상 머리말이 다시 나오면 그 아래 줄부터 다시 셉니다. 모든 줄이 그렇다면 응답 코드 칸이 없다는 오류(종료 코드 1)입니다.
- AWS ALB 로그는 `클라이언트:포트`에서 IP만 쓰고(IPv6 포함), 응답 코드는 `elb_status_code`(대상에 닿지 못한 502도 셉니다), 바이트는 `sent_bytes`, 응답시간은 `request_processing_time`, `target_processing_time`, `response_processing_time`의 합(초)입니다. 셋 중 `-1`이 있는 요청은 응답시간에서 뺍니다. URI는 `https://호스트:포트`를 떼고 경로와 쿼리만 씁니다. 읽기 시작할 때 `AWS ALB access log`라고 표시합니다.
- JSON lines는 흔한 키 이름으로 칸을 정하고, 무엇을 어느 키로 읽는지 시작할 때 표시합니다. 키 이름은 대소문자를 구분하지 않고(한 파일 안에서 `status`와 `STATUS`가 섞여도 같은 키로 세고 읽습니다. 한 줄에 두 표기가 함께 있으면 시작할 때 표시한 표기의 값을 씁니다. 그 표기의 값이 null이나 객체여도 다른 표기로 대신 읽지 않습니다), 중첩된 객체는 `request.method`처럼 이어 붙인 키의 마지막 이름으로도 찾습니다. 각 항목은 샘플 줄의 절반 넘게 가진 키 중 아래 표에서 앞에 있는 것을 씁니다.

| 항목 | 찾는 키 (앞에 있는 것 우선) |
|---|---|
| 클라이언트 IP | `remote_addr`, `client_ip`, `clientip`, `clientIP`, `client_addr`, `remote_ip`, `remoteIp`, `ip`, `client` |
| 시각 | `time`, `timestamp`, `@timestamp`, `time_local`, `time_iso8601`, `datetime`, `date`, `ts`, `msec`. ISO 8601, `01/Dec/2026:10:00:01 +0900`, epoch 초나 밀리초(UTC로 바꿈). 따옴표 없는 숫자 epoch는 `1798189200000.0`, `17981892e2`처럼 소수점이나 지수로 써도 같은 값의 일반 숫자로 읽고, 정수이면 일반 숫자처럼 자릿수로 초와 밀리초를 가립니다. 소수 초는 밀리초 아래를 버리므로(반올림하지 않음) `1798502399.9999`는 다음 초로 넘어가지 않고 23:59:59.999입니다. 바꾼 시각은 JVM의 지역 설정(언어와 국가)과 관계없이 서력과 ASCII 숫자로 씁니다. 값 앞뒤의 공백과 탭은 버리고, 시각과 오프셋 사이의 공백 여러 칸이나 탭은 한 칸으로 읽습니다 |
| 요청 | `request`(`GET /a HTTP/1.1`), 또는 메서드 `method`, `request_method`, `http_method`, `verb`와 URI `request_uri`, `uri`, `path`, `url`, `request_path`, `requestUri`, 쿼리 `args`, `query_string`, `query`, `querystring`, 프로토콜 `protocol`, `server_protocol`, `http_version`, `proto`. `request`는 텍스트 로그의 요청 칸처럼 나눕니다. 마지막 단어가 `HTTP/`로 시작할 때만 프로토콜이고, 메서드와 그 사이의 단어는 모두 URI이며 공백은 `%20`이 됩니다(`GET /api/a b HTTP/1.1`은 `/api/a%20b`와 `HTTP/1.1`). 별도 메서드, URI, 프로토콜 키가 있으면 그 값이 `request`보다 우선하고, 빠진 것만 `request`에서 채웁니다(메서드와 URI 키만 있으면 프로토콜은 `request`에서). 첫 단어도 텍스트 로그와 같이 검사해, 메서드가 아닌 `request`(`/api/only HTTP/1.1`, `-`)는 메서드, URI, 프로토콜이 `-`인 요청으로 세고 `HTTP/1.1`을 경로로 쓰지 않습니다 |
| 응답 코드 | `status`, `status_code`, `statusCode`, `response_status`, `http_status`, `response_code`, `code` (숫자나 문자열). 따옴표 없는 숫자는 `5e2`, `500.0`처럼 써도 정수이고 100에서 599 사이면 같은 코드로 읽습니다(`500.5`, `6e2`는 상태 없는 줄) |
| 바이트 | `body_bytes_sent`, `bytes_sent`, `bytes`, `response_size`, `size`, `bytes_out`, `sent_bytes`. 따옴표 없는 숫자는 `1e3`, `1000.0`처럼 써도 정수이면 같은 크기로 읽고, 소수(`1000.5`), 음수, long 범위를 넘는 크기는 그 크기만 빼고 `WARNING`으로 알립니다. 지수가 아주 커도(`0e2147483648`, `1e2147483648`) 같은 규칙을 따라 0은 세고 나머지는 경고합니다 |
| 응답시간 | `request_time`, `duration`, `upstream_response_time`, `response_time`, `latency`, `elapsed`, `request_duration`, `duration_ms`, `latency_ms`, `elapsed_ms`, `response_time_ms`, `took`. 키 이름이 `ms`로 끝나면 ms, 그 밖에는 적힌 그대로. 지수 표기(`1e3`, `1E+2`, `2.5e1`)도 같은 값으로 읽음 |
| User-Agent | `http_user_agent`, `user_agent`, `userAgent`, `agent`, `ua` |

- JSON lines에서 응답 코드 키나 요청(`request`나 URI) 키를 찾지 못하면, 로그에 있는 키 이름을 보여 주고 종료 코드 1로 끝납니다. JSON이 아닌 줄이나 깨진 줄은 응답 코드 없는 줄처럼 요청 수에서 빼고 경고합니다. 객체 뒤에 다른 내용이 붙은 줄(` garbage`, 한 줄에 객체 두 개)도 깨진 줄입니다. 객체 뒤의 공백은 괜찮습니다. 객체 안도 쓰지 않는 키까지 JSON 문법으로 검사해, 따옴표 없는 단어(`oops`), `01` 같은 숫자, 쉼표나 괄호가 틀린 배열(`[1 2]`, `[1,]`, `[1,2}`), 문자열 안의 원시 탭 같은 제어 문자, 모르는 이스케이프(`\q`), `\u` 뒤가 ASCII 16진수 네 자리가 아닌 이스케이프(`\u+061`, `\u-001`, 전각 숫자)가 있으면 깨진 줄입니다. 따옴표 없는 `-`는 예외로 받아 값이 없는 것으로 봅니다(nginx에서 `$upstream_response_time`을 따옴표 없이 쓰면 나옴). 문자열의 이스케이프(`\"`, `\\`, `\/`, `\u00e9`, nginx의 `\x22`)를 풉니다. nginx의 `\x`는 뒤가 ASCII 16진수 두 자리일 때만 풀고, 아니면(`\x+1`) 글자 그대로 둡니다. 한 객체에 같은 키가 여러 번 나오면 값의 종류와 관계없이 마지막 값을 씁니다. `"status": 500, "status": null`이나 `"status": 500, "status": {}`은 상태가 없는 줄이고, 중첩 객체를 다시 쓰면(`"edge": {"status": 500}, "edge": null`) 앞 객체 안의 값을 모두 버립니다. 이름에 점이 든 키(`"edge.status"`)는 중첩 객체와 따로 다룹니다. 배열과 객체의 중첩 깊이에는 상한이 없습니다. 쓰지 않는 메타데이터가 수천 단계로 중첩된 줄도 JVM 스택 크기와 관계없이 다른 줄처럼 읽고, 깨졌으면 그 줄만 뺍니다.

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
| `-f`, `--filename` | 접근 로그 파일. 여러 번 쓰거나 `-f` 없이 파일 이름만 나열해도 됩니다. gzip 파일도 읽습니다. `-`는 표준 입력(한 번만) |
| `-e`, `--encoding` | 로그 파일 문자셋 (예: `UTF-8`, 기본: JVM 기본값) |
| `--from`, `--to` | 이 로그 시각 범위만 분석 (`yyyy-MM-dd[ HH:mm[:ss]]`, 양 끝 포함) |
| `--html` | 결과를 HTML 파일로 저장 |
| `--json` | 결과를 JSON 파일로 저장 (키는 아래 "JSON 출력") |
| `--trend` | N분 단위의 요청 수, 4xx, 5xx, 5xx 비율, 응답시간 p95 추이. N은 하루를 나누는 분(1, 5, 10, 15, 30, 60 등)이나 `auto` |
| `--slo` | 응답시간이 이 한도(`500ms`, `0.5s`, 단위 없는 숫자, 뒤에 `:99`로 목표 비율) 이하인 요청의 비율을 전체, URI별, `--trend` 구간별로 표시하고, 한도 초과의 공통점(Findings)을 알려 줌 (위 "응답시간 한도와 분포") |
| `--latency` | 응답시간의 구간별 분포와 가장 느린 개별 요청(원본 파일과 줄 번호)을 표시 |
| `--compare-at` | 이 시각(`yyyy-MM-dd[ HH:mm[:ss]]`) 앞과 뒤의 5xx 비율을 비교하고, 변화를 URI 자체의 변화와 요청 구성 변화로 나눠 표시 |
| `--compare-files` | 같은 비교를 첫 로그 파일과 나머지 로그 파일로 수행 |
| `--ip` | 이 클라이언트 IP의 요청만 분석. `.`이나 `:`로 끝나면 접두어 |
| `--uri` | URI가 이 값으로 시작하는 요청만 분석. `*`로 시작하면 포함 검색 |
| `--status` | 이 응답 코드(`404`)나 분류(`5xx`)의 요청만 분석 |
| `--incident` | 404, 429, 5xx, 느린 응답이 기준보다 두드러지게 많은 구간과 그 경로, 볼 원본 줄, 재현 명령, 관측 공백, 404 경로의 Referer를 결과 맨 앞의 Incident Summary와 Incident Analysis에 표시 (위 "장애 구간 찾기") |
| `--interactive` | 보고서를 출력한 뒤 `--incident`의 구간, 경로, 예시 줄을 번호로 탐색합니다(`b` 뒤로, `c` 재현 명령, `l` 볼 줄, `h` 도움말, `q` 종료). `--incident`도 켜지며 표준 입력 로그(`-`), `--server`, 파일 없음과는 쓸 수 없습니다 |
| `--fail-if` | 이 조건(`"5xx% > 1"`, `"p95 > 500ms"` 등)이 참이면 결과를 다 쓴 뒤 종료 코드 3. 여러 번 줄 수 있음 (위 "조건으로 실패 처리") |
| `--baseline` | `--incident`의 기준: `previous`(직전 60분, 기본), `day`(다른 날의 같은 시간), `weekday`(다른 주의 같은 요일과 시간). 주면 `--incident`도 켜집니다 |
| `--security` | .env 파일, .git 디렉터리, 자격 증명 파일, 디렉터리 메타데이터, 경로 탐색(`../`), WordPress 로그인 경로 요청을 찾아 Security Findings에 표시 |
| `-s`, `--server` | 결과를 HTML로 제공 |
| `-b`, `--bind` | 서버 바인딩 주소 (기본 `127.0.0.1`) |
| `-p`, `--port` | 서버 포트 (기본 `8080`) |
| `-fi`, `--findip` | 공인 IP 정보 조회 (HTML 결과, ip-api.com) |
| `-mr`, `--maxrows` | 표마다 최대 행 수 (기본 30) |
| `-mk`, `--maxkeys` | 읽는 동안 표마다 보관할 고유 값(URI, IP 등)의 최대 개수. 넘으면 드물게 나온 값부터 버립니다(구간 비교의 URI 묶음은 버리지 않고 넘는 것을 `(other URIs)` 한 줄에 모읍니다). 기본값은 힙 크기에 따라 100,000에서 1,000,000 사이이고, 응답시간은 이 값의 10배까지 보관합니다 |
| `-d`, `--debug` / `-dl`, `--debuglevel` | 디버그 로그 / 레벨(1~3) |
| `-o`, `--output` | v1.0.7 호환용, 무시됨 |

### 종료 코드

요청을 찾지 못했거나 응답 코드 칸을 못 찾았거나 응답 코드가 없는 줄이 요청보다 많으면(응답 코드 칸은 읽은 요청으로 판단하므로, 로그 끝에 요청 없이 `sc-status` 없는 `#Fields:` 머리말만 있어도 앞서 읽은 요청은 정상으로 봅니다), 결과를 출력하고 결과 파일까지 쓴 뒤 `ERROR`와 함께 종료 코드 1로 끝납니다(`-s`도 서버를 띄우지 않음). 스크립트에서 쓸 때 잘못 읽은 결과를 정상으로 넘기지 않기 위해서입니다.

| 코드 | 의미 |
|---|---|
| 0 | 정상 |
| 1 | 로그 파일 없음, 디렉터리를 줌, 입력 없음, 응답 코드나 요청 키를 찾지 못한 JSON 로그, 요청을 하나도 찾지 못함, 응답 코드가 없는 줄이 요청보다 많음(접근 로그가 아니거나 읽지 못하는 형식), 메모리 부족, 로그를 읽거나 결과 파일을 쓰다가 난 오류 |
| 2 | 잘못된 옵션, 잘못된 옵션 값, 함께 쓸 수 없는 옵션(`--compare-at`과 `--compare-files`, 비교나 `--incident`와 `--status`, `--fail-if`와 `--server`나 `--interactive` 등), 출력 파일이 입력 로그와 같음, 표준 입력(`-`)을 두 번 줌, `--interactive`를 표준 입력 로그, `--server`, 파일 없이 줌, `--fail-if`의 형식이 틀리거나 모르는 지표 |
| 3 | `--fail-if`의 조건 중 하나 이상이 참 (결과와 보고서 파일은 모두 씀) |

`--fail-if`의 조건을 확인할 수 없으면(응답시간 없음 등) 종료 코드 1입니다. 종료 코드 1의 다른 이유가 있으면 그것이 먼저입니다.

## 결과

- Incident Summary: 가장 나쁜 구간, 시작 시각, 몰린 경로, 클라이언트 수, 몰린 다른 칸의 값과 경로와의 짝, 볼 줄, 재현 명령, 다른 구간 수, 가장 큰 변화 시점과 그 앞뒤를 보는 명령, 관측 공백, 깨진 링크 요약 (`--incident`를 준 경우, 맨 앞)
- Time Summary: 시작, 종료 시각, 기간, 초당 요청 수, 초당/분당 최대 요청 수(피크). 기간은 실행하는 컴퓨터의 시간대나 서머타임과 관계없이 계산합니다.
- Time: 1시간 단위 요청 수, `--trend`를 주면 시간 구간별 추이(요청 수, 4xx, 5xx, 5xx 비율, p95)
- IP Address: 전체, C 클래스별, 사설 IP(IPv4는 10/8, 172.16/12, 192.168/16, IPv6는 루프백, `fc00::/7`, `fe80::/10`. IPv6는 `0:0:0:0:0:0:0:1`, `::1%lo0`처럼 표기가 달라도 주소로 풀어 판정합니다)
- HTTP Method, HTTP Response Code, HTTP Protocol
- URI: 전체, GET 파라미터 제외, 동적 요청만, 확장자별, 200/403/404/5xx 요청, CGI 관련 요청
- Client: OS, 브라우저, 봇 (User-Agent가 있는 경우)
- Response Bytes: 합계, 평균, 최소, 최대 (센 크기가 하나라도 있는 경우. 센 크기가 모두 0이면 네 값을 0으로 적고, 304 응답의 0은 `-0`, `00`처럼 써도 세지 않습니다). 0부터 9223372036854775807까지의 정수만 크기로 세고, 음수나 그보다 큰 크기는 그 크기만 빼고(줄의 다른 칸은 그대로 셈) 수와 첫 줄의 파일과 줄 번호를 경고합니다. 합계가 이 범위를 넘으면 정확한 큰 정수로 적습니다.
- Duration: 합계, 평균, 최소, 최대, p50/p90/p95/p99, 총 시간과 평균 시간 기준의 느린 URI 순위 (응답시간 칸이 있는 경우). 형식이 다른 파일의 단위가 섞이면 Unit에 `mixed, not converted`로 표시합니다. 1e100보다 큰 응답시간(무한대로 읽히는 값 포함)은 세지 않고 수와 첫 줄을 경고하므로, 합계와 평균이 무한대가 되어 조건을 잘못 판정하지 않습니다. 큰 정수 값은 9223372036854775807에서 자르지 않고 그대로 적습니다.
- Comparison: 두 구간의 요청 수와 5xx 비율, 변화와 95% 범위, URI 자체의 변화와 요청 구성 변화, 변화에 크게 기여한 URI 표 (`--compare-at`이나 `--compare-files`를 준 경우)
- Incident Analysis: 구간 판정 기준, 두드러진 구간 표, 구간마다 기준과 초과 실패 건수, 경로별 기여, 몰린 다른 칸의 값 표, 가린 예시 줄, 변화 시점 표와 명령, 관측 공백 표, 404 경로별 Referer 표 (`--incident`를 준 경우)
- Security Findings: 유형별 요청 수, 상태별 건수, 출처 IP, 확인할 사항 (`--security`를 준 경우)
- Checks: 조건마다 참과 거짓, 실제 값, 비율 조건은 요청 수도 (`--fail-if`를 준 경우, 맨 끝)

### JSON 출력

`--json`은 같은 내용을 고정된 키로 씁니다. 키는 화면 문구나 단위에 따라 바뀌지 않고, 숫자는 JSON 숫자로 씁니다. 값이 없으면(`-`) `null`입니다. v1.1.14에서 키가 바뀌었습니다(아래 "v1.1.13 이전과 다른 점").

```json
{
  "aloft": "1.1.34",
  "files": ["access.log"],
  "filter": {"ip": null, "uri": "/api/", "status": "5xx"},
  "maxKeysReached": 100000,
  "totalLines": 7,
  "perUnit": "second",
  "summary": {
    "time": {
      "start": "30/Nov/2026:10:00:01",
      "end": "30/Nov/2026:10:00:07",
      "totalSecs": 6,
      "requestsPerSec": 1.1667,
      "peakPerSecond": {"count": 1, "at": "30/Nov/2026:10:00:01"},
      "peakPerMinute": {"count": 7, "at": "30/Nov/2026:10:00"}
    },
    "bytes": {"total": 3892, "average": 778, "min": 120, "max": 2048},
    "duration": {"total": 31244300, "average": 4463471.429, "min": 500, "max": 30000000,
                 "p50": 15000, "p90": 30000000, "p95": 30000000, "p99": 30000000,
                 "percentileSample": {"size": 1000000, "of": 1891714}, "unit": "asLogged"},
    "comparison": {...},
    "security": [...],
    "checks": [...]
  },
  "tables": [
    {"id": "ip.all", "title": "IP Address / All IP Address", "rows": [
        {"value": "10.0.0.1", "count": 2, "perUnit": 0.3333}
      ]},
    {"id": "status", "title": "HTTP Response Code / All Response Code", "rows": [
        {"value": "200", "name": "OK", "count": 4, "perUnit": 0.6667}
      ]}
  ]
}

```

- `incident`는 `--incident`를 줬을 때만 `summary` 앞에 들어갑니다(아래 표). 다른 키는 `--incident`가 있어도 같습니다.
- `filter`는 필터를 줬을 때만, `skippedLines`는 응답 코드가 없어 뺀 줄(경고의 skipped와 같은 수)이 있을 때만, `maxKeysReached`는 드문 값을 버렸을 때만, `summary.comparison`의 `uriGroupLimit`과 `otherUriRequests`는 비교의 URI 묶음이 `--maxkeys`를 넘었을 때만, `percentileSample`은 백분위수를 표본으로 추정했을 때만 들어갑니다. `summary`의 `bytes`, `duration`, `comparison`, `security`, `checks`는 그 결과가 있을 때만 들어갑니다.
- `perUnit`은 표의 `perUnit` 열의 단위로 `second`, `minute`, `hour` 중 하나입니다(로그 기간과 요청 수에 따라 정해짐). 콘솔의 `Per Secs`/`Per Mins`/`Per Hrs`와 같습니다.
- `duration.unit`: `ms`, `seconds`(AWS ALB), `asLogged`(로그에 적힌 그대로: Apache `%D`는 마이크로초, `%T`와 nginx `$request_time`은 초), `mixed`(형식이 다른 파일의 단위가 섞임, 환산하지 않음)
- `time.start`, `time.end`, `peak*.at`은 로그에 적힌 표기 그대로입니다.

| `summary` 키 | 들어가는 값 |
|---|---|
| `time` | `start`, `end`, `totalSecs`, `requestsPerSec`, `peakPerSecond`/`peakPerMinute`의 `count`와 `at` |
| `bytes` | `total`, `average`, `min`, `max` |
| `duration` | `total`, `average`, `min`, `max`, `p50`, `p90`, `p95`, `p99`, `percentileSample`의 `size`와 `of`, `unit` |
| `slo` (`--slo`) | `given`(준 그대로), `limit`(로그의 단위로 바꾼 한도), `unit`, `within`, `over`, `total`, `percentWithin`. 보여 줄 수 없으면 `given`과 `reason` |
| `sloFindings` (`--slo`) | Findings마다 객체 하나: `kind`(`errorBudget`, `concentratedUri`, `spreadUris`, `uriUnknown`, `slowAsAWhole`, `slowTail`, `sameLongestTime`, `onePeriod`, `slowerUnderLoad`, `notFromLoad`), 그 판단에 쓴 숫자(`errorBudget`은 `targetPercent`, `allowedOver`, `over`, `met`), `text`(화면의 문장). 해당하는 것이 없으면 빈 배열 |
| `comparison` | `at`(`--compare-at`) 또는 `beforeFile`과 `afterFiles`(`--compare-files`), `requestsWithoutTime`, `beforeRequests`, `before5xx`, `before5xxPercent`, `afterRequests`, `after5xx`, `after5xxPercent`, `change5xxPoints`, `changeRange95`의 `low`와 `high`, `byRatePoints`, `byMixPoints`, `review` |
| `security` | 유형마다 객체 하나: `finding`(유형 이름), `requests`, `statuses`(응답 코드별 건수), `topSources`(`ip`, `count`), `topSourcesApproximate`와 `sourceLimit`(출처를 버렸을 때만), `frontPageSize`(`/`의 200 응답 크기를 버렸을 때만: `certain`, 확실하면 `bytes`와 `countAtLeast`, `responses`, `sizeLimit`), `frontPageSize2xx`(`bytes`, `count`, 크기를 버렸으면 `countIsMinimum`), `sizesApproximate`와 `sizeLimit`(크기를 버렸을 때만), `review` |
| `checks` | 조건마다 객체 하나: `condition`(준 그대로), `met`(`true`, `false`, 확인할 수 없으면 `null`), `value`(숫자, 단위 없이, 응답시간은 비교한 값 그대로, 비율은 소수 둘째 자리까지 반올림) 또는 `reason`(확인할 수 없는 이유), 비율 조건(`5xx%`)에는 `matchedRequests`(해당 요청 수)와 `totalRequests`(필터를 통과한 전체 요청 수), `avg` 조건에는 `sum`(응답시간의 십진 합계)과 `count`(응답시간이 있는 요청 수) |

| 표 `id` | 열 |
|---|---|
| `time.byHour`, `ip.all`, `ip.cClass`, `ip.private`, `method`, `uri.all`, `uri.withoutQuery`, `uri.dynamic`, `uri.extension`, `uri.status200`, `uri.status403`, `uri.status404`, `uri.status5xx`, `uri.cgi`, `protocol`, `client.os`, `client.browser` | `value`, `count`, `perUnit` |
| `status` | `value`(응답 코드), `name`(이름), `count`, `perUnit` |
| `time.trend` (`--trend`) | `time`, `requests`, `status4xx`, `status5xx`, `percent5xx`, `p95`(응답시간이 있을 때), `percentWithinSlo`(`--slo`를 줬을 때) |
| `comparison.byUri` | `uri`, `beforeRequests`, `before5xxPercent`, `afterRequests`, `after5xxPercent`, `byRatePoints`, `byMixPoints` |
| `duration.slowestByTotal`, `duration.slowestByAverage` | `uri`, `count`, `total`, `average`, `max` |
| `slo.urisOver` (`--slo`) | `uri`, `count`, `over`, `percentWithin` |
| `duration.distribution` (`--latency`) | `range`, `over`(이 값 초과, 0 행은 `null`), `upTo`(이 값 이하, 마지막 열린 구간은 `null`), `count`, `percent`, `cumulativePercent` |
| `duration.slowestRequests` (`--latency`) | `uri`, `duration`, `status`, `method`, `client`, `time`, `file`, `line` |

`title`은 화면의 표 제목이라 바뀔 수 있으니, 표는 `id`로 찾습니다.

| `incident` 키 | 들어가는 값 |
|---|---|
| `summary` | 맨 앞 요약의 줄(문자열 배열) |
| `interval`, `baseline`, `slowThreshold`, `windowsStandingOut` | 구간 길이(분), 기준(`previous`, `day`, `weekday`), 느린 응답 기준(없으면 `null`), 두드러진 구간 수 |
| `windows` | 구간마다 객체 하나(초과 실패 건수 순, 5개까지): `kind`(`404`, `429`, `5xx`, `slow`), `start`, `end`, `startedAt`, `requests`, `failures`, `percent`, `baseline`(`type`: `previous`, `day`, `weekday`, `whole`, `from`과 `to`(`previous`일 때), `requests`, `failures`, `percent`), `expected`, `excess`, `concentratedOn`(`path`, `paths`, `failures` 또는 `null`), `clients`(`distinct`, `moreThan`, `top`: `moreThan`이 `true`면 하한, `noAddress`: 주소 없는 실패 수), `rarePaths`(`paths`, `failures`), `paths`(`path`, `failures`, `requests`, `baselinePercent`, `excess`, `byRate`, `byMix`), `columns`(`column`, `value`, `failures`, `failureShare`, `baselineShare`, `baselineOf`: `requests`나 `failures`, `percent`, `baselinePercent`), `together`(`path`, `column`, `value`, `failures` 또는 `null`), `lines`(`file`, `line`, `text`: 가린 줄), `command` |
| `levelChanges` | 변화 시점마다 객체 하나(시각 순, 10개까지): `kind`, `at`, `before`(`from`, `requests`, `failures`, `percent`), `after`(`to`, `toEndOfLog`, `requests`, `failures`, `percent`), `command` |
| `gapCount`, `gaps` | 관측 공백 수와 긴 순서 5개: `start`, `end`, `minutes`, `expectedRequests` |
| `brokenLinks` | `refererColumn`, `paths`, `responses`, `rows`(`path`, `count`, `noReferer`, `topReferer`, `topRefererCount`, `source`: `fix`, `direct`, `mixed`, `uncertain`, `unknown`, `firstFile`, `firstLine`, Referer를 바꿨을 때만 `referersApproximate`, `topRefererCountMax`, `refererLimit`, Referer 칸이 없는 로그의 요청이 있을 때만 `noRefererColumn`, `judgedOn`) |

#### v1.1.13 이전과 다른 점

호환되지 않는 변경입니다. 이전 JSON을 읽던 스크립트는 키를 바꿔야 합니다.

| v1.1.13 이전 | v1.1.14 |
|---|---|
| `"perUnit": "Secs"`, `"Mins"`, `"Hrs"` | `"second"`, `"minute"`, `"hour"` |
| 표 행의 `perSecs`, `perMins`, `perHrs` | `perUnit` |
| `summary."Time Summary"."Start time"` 등 화면 문구 | `summary.time.start` 등 고정 키 |
| `"Peak per second": "1 (30/Nov/2026:10:00:01)"` | `"peakPerSecond": {"count": 1, "at": "30/Nov/2026:10:00:01"}` |
| `summary."Response Bytes"."Total Bytes"` | `summary.bytes.total` |
| `summary.Duration."Total Duration"`, `"Unit": "as logged (...)"` | `summary.duration.total`, `"unit": "asLogged"` |
| `summary.Comparison`의 `"Before 5xx %"`, `"95% range of the change (points)": "-15.92 to 7.35"` 등 | `summary.comparison.before5xxPercent`, `"changeRange95": {"low": -15.92, "high": 7.35}` 등 |
| `summary."Security Findings"."Environment file HTTP 404"` 등 한 줄씩 | `summary.security` 배열의 유형별 객체 |
| 응답 코드 표의 `"value": "200 (OK)"` | `"value": "200", "name": "OK"` |
| 추이 표의 `4xx`, `5xx`, `5xxPercent` | `status4xx`, `status5xx`, `percent5xx` |
| 비교 표의 `byRate`, `byMix` | `byRatePoints`, `byMixPoints` |
| 느린 URI 표의 `value` | `uri` |
| 표에 `id` 없음 | 모든 표에 `id` |
| 값이 `-`이면 문자열 `"-"` | `null` |

## 제한 사항

- 로그 형식을 파일마다 몇 줄의 샘플로 추정하므로, 한 파일 안에 형식이 섞인 로그에서는 칸을 잘못 잡을 수 있습니다.
- 형식을 추정하다가 시간, 클라이언트 IP, 응답 코드 칸 중 찾지 못한 것이 있으면 파일마다 `WARNING`으로 알립니다. 이때 그 칸을 쓰는 결과는 비어 있거나 틀립니다. HAProxy, Squid 로그와 `2026/12/01` 같은 슬래시 날짜는 아직 읽지 못합니다.
- JSON lines는 위 표의 키 이름만 압니다. 다른 이름을 쓰는 로그는 키를 못 찾았다는 오류나 경고가 나옵니다. 한 키에 여러 값이 든 경우(`upstream_response_time`의 `0.010, 0.002` 등)는 그 요청의 응답시간을 빼고, 같은 키가 숫자인 요청만 셉니다. JSON lines는 같은 로그의 텍스트 형식보다 30% 정도 느립니다.
- 표준 입력은 앞부분 5000줄로 형식을 정합니다(파일은 파일 전체에서 고른 샘플이고, 빈 줄은 샘플 후보로 세지 않으므로 빈 줄이 몰린 위치에 따라 샘플이 치우치지 않습니다). 그래서 앞부분과 뒷부분의 형식이 다르면 칸을 잘못 잡을 수 있습니다. 표준 입력을 읽을 때는 `Total Line Count`가 분석이 끝난 뒤에 나옵니다.
- 고유 URI나 IP가 `--maxkeys`보다 많으면(쿼리에 토큰이 붙은 URI 등) 메모리를 일정하게 유지하려고 읽는 동안 드물게 나온 값을 버리고 `NOTE`로 알립니다. 버린 값은 표에서 빠지고, 버린 뒤 다시 나온 값은 그때부터 새로 세므로 나중에 자주 나온 값이라도 건수가 적게 나오고 URI별 응답시간(합계, 평균, 최대)은 남은 요청만의 값일 수 있습니다. 전체 요청 수, 상태별 건수, 전체 응답시간 요약과 `--fail-if` 값은 영향을 받지 않습니다. 이때 JSON에는 `maxKeysReached`가 들어갑니다. 구간 비교(`--compare-at`, `--compare-files`)의 URI 묶음이 `--maxkeys`보다 많으면 그 뒤의 묶음은 `(other URIs)` 한 줄에 합쳐 셉니다. 전후 요청 수와 5xx 수, 비율 변화와 구성 변화의 합은 정확하고, 합친 경로들만 하나로 나뉘어 보입니다. 이때 `URI groups` 줄로 알립니다. 응답시간이 보관 한도보다 많으면 백분위수는 무작위 표본으로 추정하고 Percentile 줄에 표본 크기를 표시합니다(합계, 평균, 최소, 최대는 모든 요청으로 계산).
- 그래도 메모리가 부족하면 `ERROR: out of memory`로 종료 코드 1이 됩니다. `java -Xmx1g -jar aloft.jar ...`처럼 힙을 늘리거나 `--maxkeys`를 낮춥니다. 고유 URI 300만 개인 로그는 힙 256MB로 처리됩니다.
- 로그 파일은 JVM 기본 문자셋으로 읽습니다. 한글 URI 등이 깨지면 `-e UTF-8`처럼 문자셋을 지정합니다. 편집기나 내보내기 도구가 파일 맨 앞에 붙인 UTF-8 BOM은 문자셋을 지정하지 않았거나 UTF-8일 때 파일마다(gzip은 압축을 푼 뒤, 표준 입력 포함) 한 번 떼고 읽어, 첫 요청을 빠뜨리지 않습니다. 둘째 줄 이후나 값 안의 BOM 문자는 그대로 둡니다.
- 응답시간 단위는 로그에 적힌 그대로입니다(`ms` 접미사가 있으면 ms, Apache `%D`는 마이크로초, `%T`는 초). 형식이 다른 파일을 함께 읽어도 단위를 환산하지 않으므로, 단위가 다르면 Duration 통계는 파일별로 따로 봐야 합니다.
- `--from`, `--to`, `--compare-at`의 시각은 첫 요청의 오프셋 기준입니다. 오프셋이 없는 시각(JEUS 등)은 적힌 그대로 쓰므로, 시간대가 다른 서버의 오프셋 없는 로그를 함께 읽으면 시각이 어긋납니다. 오프셋을 맞춘 요청은 표시에서 오프셋 글자가 빠집니다.
- 응답시간 칸을 여러 후보 중에서 고른 경우(`NOTE` 출력)는 추정입니다. `$request_time`보다 업스트림 시간을 앞에 둔 사용자 정의 형식에서는 다른 칸이 잡힐 수 있습니다.
- `--security`는 정해진 경로 유형만 세고, 2xx 응답의 실제 내용은 알 수 없습니다. 첫 화면과 크기가 같다는 표시는 추정이므로 의심스러우면 직접 요청해 확인해야 합니다. 문서 루트 안에서 끝나는 정상적인 `../` 링크도 Path traversal로 셉니다.
- `--ip`, `--uri`, `--status`를 쓰면 기간과 초당 요청 수도 맞는 요청만으로 계산합니다.
- `--trend`는 응답시간이 있는 로그에서 요청마다 메모리를 조금 더 씁니다.
- `--incident`는 로그를 두 번 읽으므로 시간이 더 걸립니다(NASA 로그 189만 줄, 힙 64MB에서 27초가 40초). 두드러진 구간의 판정은 요청이 서로 독립이라고 본 통계 기준이라, 한 클라이언트가 몰아서 보낸 요청도 구간으로 잡힙니다(`Clients`로 구분). 예시 줄의 가리기는 정해진 값(주소, 사용자 이름, 쿼리 값)만 가리므로, 경로나 쿠키, 헤더에 든 개인정보는 남을 수 있습니다. 시각을 읽지 못하는 로그에서는 깨진 링크만 볼 수 있습니다.
- `Other columns`는 칸마다 실패가 가장 많은 값 하나만 봅니다. 두 값이 실패를 반씩 나눈 경우나, 두 칸의 조합(예: 특정 대역의 특정 User-Agent)에만 몰린 경우는 따로 찾지 않습니다. 칸마다 값은 2000개까지 세고 나머지는 `(other values)`로 묶습니다. 두 번째 읽기에서 칸 값을 더 세므로 `--incident`의 실행 시간이 7% 정도 늘었습니다.
- 변화 시점은 양쪽이 60분 이상(구간 4개 이상)이어야 하고, 기준이 엄격하므로 작은 변화(2배 미만)나 요청이 적은 로그의 변화는 잡지 않습니다. 요청이 없는 구간은 건너뛰고 이어 붙여 계산합니다. 요청 수 자체의 변화는 보지 않습니다.
- `--fail-if`는 결과 전체에 대한 조건만 봅니다. 구간별 조건(예: 어느 5분이라도 5xx가 5%를 넘으면)은 `incidents`나 `changes`로 대신합니다.
- 두 구간 비교의 95% 범위는 요청이 서로 독립이라고 보고 계산합니다. 장애 때는 오류가 몰려 나오므로 실제 불확실성은 더 큽니다. 비교 대상은 5xx 비율뿐이고 응답시간은 비교하지 않습니다.
- 상시 로그 수집, 대시보드, 실시간 모니터링은 지원하지 않습니다.
- 내장 HTTP 서버에는 인증 기능이 없습니다. `-fi`를 사용하면 로그의 공인 IP 주소가 외부 서비스로 전송됩니다.

## 변경 이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v1.1.34 | 2026-12-30 | JSON lines 한 줄에 `status`가 null이나 객체이고 `STATUS`에 값이 있으면 다른 표기의 값을 대신 읽던 문제. 점이 든 키 `edge.status`와 중첩 객체 `edge`의 `status`가 한 줄에 함께 있다가 `edge`가 다시 쓰이면 점이 든 키의 값까지 지우던 문제. 이름이 빈 키나 이름에 널 문자가 든 키가 뒤에 오면 다른 경로의 값을 지워 그 줄을 빼던 문제 |
| v1.1.33 | 2026-12-29 | 한 JSON lines 파일에서 키의 대소문자가 줄마다 다르면(`status`와 `STATUS`) 다른 표기의 줄에서 응답 코드, 시각, 응답시간을 읽지 못해 5xx와 장애 구간을 놓치던 문제. `--slo` Findings의 `Slow tail`이 p99가 p50의 정확히 10배일 때, `Same longest time`이 최댓값보다 정확히 2% 짧은 요청에서 빠지던 문제 |
| v1.1.32 | 2026-12-29 | `--slo`: 응답시간이 한도 안에 든 요청의 비율을 전체, URI별, 추이 구간별로 표시하고 `--fail-if "slo% < 99"`로 판정. 한도 초과의 공통점을 짚는 Findings(한 URI 집중, 느린 꼬리, 같은 최장 시간, 한 시기 집중, 부하와의 관계, `--slo 500ms:99`의 에러 예산). `--latency`: 응답시간의 구간별 분포와 가장 느린 개별 요청. 필터로 빠진 IIS 파일의 `time-taken` 머리말 때문에 단위를 모르는 응답시간을 밀리초로 보아 `--fail-if "p95 > 500ms"`가 참이 되던 문제. `--fail-if`의 건수 조건이 긴 소수 한도(`requests > 1.99999999999999999`)를 정수와 같은 값으로 보던 문제 |
| v1.1.31 | 2026-12-29 | IIS 파일 중간의 `#Fields:` 머리말이 `date`와 `time`을 더해도 그 뒤 요청의 시각을 읽지 못해 시간 범위, 추이, 비교, 장애 분석에서 빠지던 문제. IIS의 한 칸짜리 잘린 줄(`500`)을 머리말과 대조하지 않고 요청으로 세던 문제. `--fail-if`의 `avg` 조건이 요청 순서에 따라 참과 거짓이 바뀌던 문제. 첫 `#Fields:`에 `sc-status`가 없는 IIS 파일을 JSON 등 다른 형식의 파일과 함께 주면 그 파일의 요청이 모두 빠지던 문제. JSON의 epoch 소수 초를 반올림해 자정 직전(`1798502399.9999`)의 요청이 다음 초로 넘어가던 문제. JVM의 지역 설정이 `th_TH`나 `ar_EG`이면 epoch 시각과 다른 오프셋에서 옮긴 시각이 달라져 시간 범위에서 요청이 빠지던 문제. JVM의 시간대가 건너뛴 날짜(`Pacific/Apia`의 2011-12-30)의 IIS 요청이 시각 없는 요청이 되어 시간 범위와 비교에서 빠지던 문제. `--fail-if`의 비율 조건이 긴 소수 한도(`5xx% > 11.11111111111111`)를 비율과 같은 값으로 보아 초과를 놓치던 문제 |
| v1.1.30 | 2026-12-28 | IIS에서 주소 조각처럼 보이는 쿼리(`unknown,`, `192.0.2.8,`, `-,`, `,`)를 뒤 칸과 합쳐 그 줄을 빼거나, 앞선 다른 `#Fields:` 머리말로 읽어 500을 100으로 세던 문제 |
| v1.1.29 | 2026-12-28 | IIS에서 쉼표로 끝나는 URI(`/api/test,`), 쿼리, User-Agent를 주소 목록처럼 뒤 칸과 합쳐 그 줄을 칸 수 불일치로 빼던 문제(그 줄의 500이 빠져 `5xx > 0`이 거짓) |
| v1.1.28 | 2026-12-28 | `--incident`의 `Clients`가 조각이 모두 빈 값이나 `-`인 주소 목록(`,`, `" , "`, `-, -`)을 한 클라이언트로 세어 한 사용자나 도구의 문제라고 안내하던 문제 |
| v1.1.27 | 2026-12-28 | `--incident`의 `Clients`가 주소 없는 실패(공백뿐인 주소 포함)를 한 클라이언트로 묶어 한 사용자나 도구의 문제라고 안내하던 문제. `--incident`의 `Clients`가 서로 다른 클라이언트 1000개 뒤에 실패를 몰아 보낸 클라이언트를 놓치고 최다 1건으로 보이던 문제. IPv6 루프백을 `::1`로 쓴 것만 사설 IP로 세고 `0:0:0:0:0:0:0:1`, `::1%lo0` 같은 표기는 빠뜨리던 문제. `--incident`의 `Other columns`에서 같은 IPv6 대역을 표기(`2001:db8:1::1`, `2001:0db8:0001:0:0:0:0:1`)에 따라 다른 대역으로 세어 집중을 놓치고, 앞쪽이 압축된 주소(`2001::abcd:1:2:3:4:5`)를 다른 `/48`(`2001:0:0::/48`)로 보이던 문제. 파일 맨 앞에 UTF-8 BOM이 있으면 JSON lines의 첫 요청을 빼고(첫 줄만 500이면 `5xx > 0`이 거짓), 한 줄뿐인 파일은 형식을 판별하지 못하던 문제. 대소문자를 구분하지 않는 파일시스템에서 대소문자만 다른 두 새 출력 이름(`--html NewReport.out --json newreport.out`)을 다른 파일로 보고 HTML을 JSON으로 덮어쓰던 문제. 이름이 `-`로 시작하는 로그 파일의 `--incident` 재현 명령이 파일을 옵션으로 읽어 실패하거나 도움말만 보이던 문제. IIS에서 `sc-status`가 없는 `#Fields:` 머리말 아래 줄을 상태 없는 요청으로 세어 비율 조건의 분모를 키우던 문제와, 요청 없이 그런 머리말만 로그 끝에 있으면 정상 분석이 종료 코드 1이 되던 문제. `--maxkeys`로 값을 버린 뒤 다시 늘어난 URI도 건수와 응답시간이 일부일 수 있는데 `NOTE`가 자주 나온 값은 정확하다고 보장하던 문제. 경로 없는 요청에 몰린 장애의 재현 명령에 아무것도 고르지 못하는 `--uri -`가 들어가던 문제. JSON에 별도 메서드와 URI 키가 있으면 `request`의 프로토콜을 읽지 않던 문제. 메서드 없는 JSON `request`(`/api/only HTTP/1.1`)의 `HTTP/1.1`을 URI로 써 `--uri HTTP/1.1`로 골라지던 문제. JSON의 `request`에 공백이 든 URI(`GET /api/a b HTTP/1.1`)를 `/api/a`로 자르고 프로토콜을 잃어, `--uri /api/a%20b`로 고르지 못하던 문제. JSON 줄의 객체가 수천 단계로 중첩되면 스택 오류로 분석 전체가 멈추던 문제. JSON의 같은 키를 null이나 객체로 다시 써도 앞의 상태 코드와 응답시간이 남던 문제. JSON 문자열의 `\u` 뒤가 ASCII 16진수가 아니어도(`\u+061`, 전각 숫자) 정상 요청으로 세던 문제. `--security`에서 같은 응답 크기를 표기(`01000`, `1000`, `-0`과 `0`)에 따라 다른 크기로 비교해 첫 화면 크기 일치를 놓치고, `01000`을 JSON에 그대로 써 보고서 JSON이 깨지던 문제. JSON 바이트의 지수가 아주 크면(`0e2147483648`) 0을 버리고 잘못된 크기도 경고하지 않던 문제. JSON lines의 따옴표 없는 숫자를 소수점이나 지수로 쓴 상태 코드(`5e2`, `500.0`)를 깨진 줄로 빼고, 크기(`1e3`)를 경고 없이 버리고, epoch(`1798189200000.0`)를 시각 없는 요청으로 읽던 문제. JSON lines의 지수 표기 응답시간(`1e3`)을 버려 느린 요청 조건이 거짓으로 끝나던 문제. `--from`, `--to`, `--compare-at`에서 `0:900`, `09::00`처럼 구분자가 틀린 한도를 구분자를 버리고 다른 시각으로 받던 문제. 전각 숫자가 섞인 시각을 유효한 날짜로 받으면서 다른 날짜처럼 비교해, 같은 분의 요청이 추이에서 나뉘고 시간 필터와 비교에서 빠지던 문제. 범위를 벗어난 UTC 오프셋(`+09:60`, `+24:00`)을 다른 오프셋으로 환산해 시간 필터와 조건에 쓰던 문제. 5000줄 넘는 파일에서 중간의 빈 줄 때문에 형식 판별 샘플이 앞쪽으로 치우쳐 뒤쪽의 응답시간 키를 놓치던 문제. JSON lines의 시각 값 끝에 공백이 있으면(`"25/Dec/2026:09:00:01 "`) 그 줄의 상태, 응답시간 등이 통째로 집계에서 빠져 `5xx > 0`이 거짓으로 끝나던 문제. Referer 칸이 없는 로그의 404를 숨긴 채 일부 요청만으로 깨진 링크의 출처를 전체 과반처럼 안내하던 문제. JSON 객체 안의 잘못된 값, 배열, 문자열을 정상 요청으로 세던 문제. Checks의 응답시간 값을 소수 셋째 자리로 반올림해 적어, 비교한 값과 달라 보이던 문제(100.0004ms가 100으로 보여 `p95 > 100ms`가 참인 이유를 알 수 없음) |
| v1.1.26 | 2026-12-24 | 음수나 범위를 넘는 응답 바이트가 합계를 망가뜨리거나 Response Bytes를 숨기던 문제. 큰 응답시간을 9223372036854775807로 적고, 무한대가 된 합계로 평균 조건을 참으로 판정하던 문제. 센 응답 바이트가 모두 0이면 Response Bytes가 사라지던 문제 |
| v1.1.25 | 2026-12-24 | `--security`: 2xx 응답 크기마다 다른 로그에서 메모리가 부족하던 문제. 달력에 없는 날짜(2월 30일 등)를 정상 시각으로 써 시간 범위, 비교, 추이에 넣던 문제. 첫 화면 크기와 깨진 링크의 Referer가 후보 상한 뒤에 나온 최다값을 놓치던 문제 |
| v1.1.24 | 2026-12-24 | `--fail-if`: `1.001s`처럼 초로 쓴 한도가 밀리초로 쓴 같은 한도와 다르게 판정되던 문제, 비율 조건에 해당 요청 수와 전체 요청 수 표시. JSON lines 객체 뒤의 쓰레기를 깨진 줄로 처리, 뺀 줄 수를 JSON(`skippedLines`)과 HTML에 표시. `--incident` 재현 명령이 처음의 `--uri`, `--from`, `--to`보다 넓어지던 문제와 `-e`가 빠지던 문제. 구간 비교의 95% 범위를 Newcombe 방식으로 바꿔, 요청이 적거나 비율이 0%, 100%일 때 폭이 0이던 문제. 쓰기 권한이 없는 폴더에서 보고서 파일을 그 자리에 덮어써, 로그의 하드 링크이면 로그가 바뀌던 문제. 구간 비교의 URI 묶음이 `--maxkeys`를 지키지 않아 고유 경로가 많은 로그에서 메모리가 부족하던 문제. IIS에서 어느 머리말과도 칸 수가 맞지 않는 줄을 요청으로 세던 문제. `--security`의 상위 출처에서 늦게 나온 출처가 빠지던 문제 |
| v1.1.23 | 2026-12-23 | `--incident`: 실패가 몰린 다른 칸의 값(클라이언트 대역, User-Agent 등)과 변화 시점, `--fail-if`: 조건이 참이면 종료 코드 3 |
| v1.1.22 | 2026-12-16 | 표준 출력을 파일로 돌렸을 때 `--html /dev/stdout`, `--json /dev/stdout`이 실패하던 문제 |
| v1.1.21 | 2026-12-15 | 파일 이름 질문: `~/` 경로를 홈 폴더로 읽기, 디렉터리를 넣었을 때의 안내 |
| v1.1.20 | 2026-12-14 | 읽기 전용 보고서 파일을 교체하지 않고 오류로 거부 |
| v1.1.19 | 2026-12-11 | 로그의 하드 링크로 보고서를 써도 로그가 덮어써지지 않음, JSON URI 쿼리 중복, `--from`의 시간대 의존, 12자리 epoch 밀리초, 정수 응답시간 평균의 소수부 |
| v1.1.18 | 2026-12-10 | 응답 코드 칸을 못 찾은 파일은 오류와 종료 코드 1, `--incident`에서 404가 없을 때의 깨진 링크 문구 |
| v1.1.17 | 2026-12-09 | 인자 없이 시작했을 때의 파일 이름 질문: 따옴표 제거, 없는 파일은 다시 묻기, `h` 도움말, `q` 종료 |
| v1.1.16 | 2026-12-09 | `--interactive`: `--incident` 결과를 구간, 경로, 예시 줄 순으로 번호로 탐색 |
| v1.1.15 | 2026-12-09 | `--incident`: 이상 구간 탐지와 경로별 기여, 원본 줄 번호와 가린 예시 줄, 재현 명령, 관측 공백, 404 경로의 Referer, `--baseline` |
| v1.1.14 | 2026-12-09 | JSON lines 로그, AWS ALB 로그, 표준 입력(`-`) 읽기, JSON 출력의 고정 키(호환되지 않는 변경) |
| v1.1.13 | 2026-12-08 | 형식을 읽지 못하면 경고하고 종료 코드 1, JSON 로그와 디렉터리 입력 오류, 고유 URI가 아주 많은 로그의 메모리 상한(`--maxkeys`), 메모리 부족 안내 |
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

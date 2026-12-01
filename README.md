# aloft

Access Log File Tester (v1.1.3)

Apache, JEUS 등 웹/WAS 접근 로그의 형식을 자동으로 추정해 시간대, IP, URI, 응답 코드, 클라이언트별 통계와 응답시간 분석을 표로 보여주는 도구입니다.
이 저장소에는 실행 파일(`aloft.jar`)만 있습니다.

## 요구사항
- Java 5 이상 (외부 라이브러리 불필요, jar 하나로 실행)

## 실행
```
java -jar aloft.jar -f /var/log/httpd/access_log
```
`-f`를 생략하면 로그 파일 경로를 물어봅니다. 결과는 아래처럼 파일로 저장할 수 있습니다. 배너와 진행 메시지도 표와 함께 stdout으로 나가므로 파일에 같이 들어가고, 경고와 오류만 stderr로 나갑니다.

```
java -jar aloft.jar -f /var/log/httpd/access_log > result.txt
```

표의 행이 부족하면 `-mr`로 늘립니다(기본 30).
```
java -jar aloft.jar -f /var/log/httpd/access_log -mr 100
```

여러 파일을 한 번에 분석할 수 있고, 로테이트된 gzip 파일도 그대로 읽습니다. 특정 시간대만 볼 수도 있습니다.
```
java -jar aloft.jar /var/log/httpd/access_log*
java -jar aloft.jar -f access_log --from "2026-11-30 09:00" --to "2026-11-30 10:00"
```

결과를 HTML이나 JSON 파일로 저장할 수 있습니다.
```
java -jar aloft.jar -f access_log --html report.html --json report.json
```

### 읽을 수 있는 로그 예
아래 형식들로 테스트했습니다. 칸 순서가 달라도 형식을 추정하지만, 한 파일 안에서는 형식이 같아야 합니다.
```
# Apache combined
192.168.0.10 - - [30/Nov/2026:10:00:01 +0900] "GET /index.html HTTP/1.1" 200 1024 "-" "Mozilla/5.0 ..."
# JEUS (처리시간 포함)
10.10.1.5 "GET /index.jsp HTTP/1.1" 200 1500 [2016.07.28 09:00:01] 12ms
```

### 웹으로 보기
```
java -jar aloft.jar -f /var/log/httpd/access_log -s -p 8080
```
브라우저에서 `http://127.0.0.1:8080/`을 열면 같은 결과를 HTML 표로 볼 수 있습니다. 기본적으로 **이 서버에서만 접속**됩니다.
다른 PC에서 봐야 하면 `-b 0.0.0.0`을 지정하세요. 인증이 없으므로 신뢰할 수 있는 네트워크에서만 사용하세요.

`-fi`를 함께 주면 공인 IP의 국가, 도시, 기관을 `http://ip-api.com`에서 조회해 표시합니다. 이때 로그의 IP 주소가 외부 서비스로 전송됩니다.

## 옵션
| 옵션 | 설명 |
|---|---|
| `-h`, `--help` | 도움말 |
| `-v`, `--version` | 버전 출력 |
| `-f`, `--filename` | 접근 로그 파일. 여러 번 쓰거나 `-f` 없이 파일 이름만 나열해도 됩니다. gzip 파일도 읽습니다 |
| `-e`, `--encoding` | 로그 파일 문자셋 (예: `UTF-8`, 기본: JVM 기본값) |
| `--from`, `--to` | 이 로그 시각 범위만 분석 (`yyyy-MM-dd[ HH:mm[:ss]]`, 양 끝 포함) |
| `--html` | 결과를 HTML 파일로 저장 |
| `--json` | 결과를 JSON 파일로 저장 |
| `-s`, `--server` | 결과를 HTML로 서빙 |
| `-b`, `--bind` | 서버 바인딩 주소 (기본 `127.0.0.1`) |
| `-p`, `--port` | 서버 포트 (기본 `8080`) |
| `-fi`, `--findip` | 공인 IP 정보 조회 (HTML 결과, ip-api.com) |
| `-mr`, `--maxrows` | 표마다 최대 행 수 (기본 30) |
| `-d`, `--debug` / `-dl`, `--debuglevel` | 디버그 로그 / 레벨(1~3) |
| `-o`, `--output` | v1.0.7 호환용, 무시됨 |

## 결과 항목
- Time Summary: 시작, 종료 시각, 기간, 초당 요청 수, 초당/분당 최대 요청 수(피크)
- Time: 1시간 단위 요청 수
- IP Address: 전체, C 클래스별, 사설 IP
- HTTP Method, HTTP Response Code, HTTP Protocol
- URI: 전체, GET 파라미터 제외, 동적 요청만, 확장자별, 200/403/404/5xx 요청, CGI 관련 요청
- Client: OS, 브라우저, 봇 (User-Agent가 있는 경우)
- Response Bytes: 합계, 평균, 최소, 최대 (값이 있는 경우)
- Duration: 합계, 평균, 최소, 최대, p50/p90/p95/p99, 총 시간과 평균 시간 기준의 느린 URI 순위 (응답시간 칸이 있는 경우)

## 종료 코드
| 코드 | 의미 |
|---|---|
| 0 | 정상 |
| 1 | 로그 파일 없음, 입력 없음 |
| 2 | 잘못된 옵션 |

## 주의
- 로그 형식을 몇 줄의 샘플로 추정하므로, 형식이 섞인 로그에서는 칸을 잘못 잡을 수 있습니다.
- 모든 URI, IP를 메모리에 모으므로 아주 큰 로그는 `java -Xmx1g -jar aloft.jar ...`처럼 힙을 늘려야 할 수 있습니다.
- 로그 파일은 JVM 기본 문자셋으로 읽습니다. 한글 URI 등이 깨지면 `-e UTF-8`처럼 문자셋을 지정하세요.
- 응답시간 단위는 로그에 적힌 그대로입니다(`ms` 접미사가 있으면 ms, Apache `%D`는 마이크로초, `%T`는 초).
- `--from`/`--to`는 로그에 적힌 시각을 그대로 비교합니다(시간대 표기는 고려하지 않음).

## 버전
| 버전 | 날짜 | 내용 |
|---|---|---|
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

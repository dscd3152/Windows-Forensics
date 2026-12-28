# Chrome 방문 기록과 다운로드 기록은 어디에 남았나

[전체 조사 결과](../README.md) · 원 보고서 15–25쪽

WinPrefetchView에서 확인한 Chrome 실행 횟수는 **766회**였습니다. 이 수치만으로 웹사이트 방문 횟수나 파일 저장 여부는 알 수 없어 History 데이터베이스와 캐시를 따로 조사했습니다.

![Chrome Prefetch의 실행 횟수와 마지막 실행 시각](images/chrome.png)

## History 데이터베이스

DB Browser for SQLite에서 Chrome의 `History` 파일을 열었습니다. 아래 화면은 방문 주소와 다운로드 경로가 노출되지 않도록 열 이름만 발췌했습니다.

### 방문 기록

![urls 테이블의 id, url, title 열](images/urls.png)

`urls` 테이블에서 웹 주소와 제목을 확인했습니다. 주소가 남았다는 사실만으로 사용자가 해당 페이지의 내용을 읽었거나 특정 버튼을 눌렀다고 판단할 수는 없습니다.

### 다운로드 기록

![downloads 테이블의 경로, 시작 시각, 전송량 관련 열](images/downloads.png)

`downloads`에서 다운로드 파일명과 경로, 시작 시각, 크기와 상태를 확인했습니다. 화면에는 `current_path`와 `target_path`, `received_bytes`와 `total_bytes`가 따로 표시됐습니다. 다운로드한 프로그램의 실행 여부는 이 기록만으로 판단하지 않았습니다.

## 캐시 조사

Process Monitor에서 Chrome의 `Cache_Data` 접근을 관찰하고 폴더에서 `data_0`부터 `data_3`까지의 파일과 `f_`로 시작하는 파일을 확인했습니다.

![ChromeCacheView의 콘텐츠 유형, 마지막 접근 및 생성 시각 열](images/cache.png)

ChromeCacheView에서는 URL과 콘텐츠 유형, 마지막 접근 시각과 레코드 생성 시각을 확인했습니다. 캐시에는 웹페이지를 구성하는 리소스도 포함되므로 캐시 항목 하나를 사용자의 직접 방문 한 건으로 세지 않았습니다.

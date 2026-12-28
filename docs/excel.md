# Excel 실행과 문서 열람은 어떻게 구분했나

[전체 조사 결과](../README.md) · 원 보고서 5–14쪽

## 실행 시각 확인

Process Monitor에서 `Process Name is EXCEL.EXE` 조건으로 파일 접근을 추적했습니다. Prefetch 경로에 대한 `CreateFile`, `ReadFile`, `QueryEAFile`, `CloseFile` 동작을 관찰한 뒤 해당 파일을 WinPrefetchView에서 열었습니다.

![Excel의 실행 횟수 2회와 최근 실행 시각 두 건](images/excel.png)

2026년 5월 4일의 실행 시각은 **18:36:54와 18:41:44**였습니다. Prefetch 파일의 생성 시각은 18:36:59, 수정 시각은 18:41:49였습니다. 두 실행 기록만으로 열었던 통합 문서의 이름은 알 수 없었습니다.

## 최근 문서 조사

| 확인 위치 | 실습에서 관찰한 내용 |
| --- | --- |
| Office Recent | Excel이 `index.dat`에 접근했습니다. 파일 안에 최근 사용한 Office 문서 목록이 있었습니다. |
| Windows RecentDocs | 레지스트리의 `.xlsx` 항목에서 최근 문서 기록을 확인했습니다. |
| 최근 문서 바로가기 | 바로가기 파일의 생성 시각과 수정 시각을 확인했습니다. |
| Excel 문서 정보 | 작성자, 마지막 저장 사용자, 콘텐츠 작성일과 마지막 저장일을 확인했습니다. |
| 이벤트 뷰어 | Excel 실행 시간대와 가까운 시점에 Microsoft Office Alerts 기록이 있었습니다. |

보고서의 Office Recent 목록에는 Excel 문서와 PowerPoint 문서가 함께 있었습니다. 따라서 목록 전체를 Excel 사용 내역으로 계산하지 않았습니다. Office Alerts도 시각이 가깝다는 사실만으로 특정 문서의 열람을 입증하지는 않습니다.

실행 기록 두 건을 개별 문서와 일대일로 연결할 근거는 확인하지 못했습니다.

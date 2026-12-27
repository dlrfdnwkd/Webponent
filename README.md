<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="엑셀을 차트로. 특허 엑셀을 읽어 웹 화면에 차트로. Java · Spring MVC · jQuery" width="100%">
</picture>

# 엑셀 데이터를 차트로 보여 주기

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring](https://img.shields.io/badge/Spring-6DB33F?style=flat-square&logo=spring&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)

특허 정보가 담긴 엑셀을 읽어 웹 화면에 차트로 그리는 스프링 MVC 프로젝트입니다. 2019년 7월에 만들었습니다. 차트는 [Webponent](https://solution.cyber-i.com/products/ui/chart_summary.htm) 컴포넌트를 씁니다.

```mermaid
flowchart LR
    A[특허 엑셀 파일] --> B[ExcelFileDAO Apache POI로 읽기] --> C[HomeController JSON 응답] --> D[chartPage.jsp 차트]
```

## 주소

| 메서드 | 주소 | 하는 일 |
|---|---|---|
| `GET` | `/chartPage` | 차트 화면 |
| `POST` | `/getExcelData` | 고른 엑셀의 특허 목록을 JSON으로 (`excelIndex`) |

한 건에는 출원번호, 발명 명칭, 상태, 분류, 대리인, 발명자, 출원·등록·공개 번호와 날짜가 들어 있습니다.

## 실행하려면
Java 8, Maven, 서블릿 컨테이너가 필요합니다. 프로젝트는 `Webponent/` 폴더에 있고, 전자정부프레임워크 개발환경(eGovFrameDev 3.8.0)에서 만들었습니다.

MySQL도 필요합니다. `excel` 테이블(`file_index`, `file_name`, `file_path`)에 `.xls` 파일의 경로를 넣고, 접속 주소와 사용자는 `jdbc.properties`에서 바꿉니다. DB 비밀번호는 파일에 적지 않고 환경 변수 `DB_PASSWORD`로 넣습니다. 서블릿 컨테이너(또는 이클립스)를 켜기 전에 설정해야 하고, 없으면 앱이 시작되지 않습니다. 테이블을 만드는 SQL은 저장소에 없습니다.

## 라이선스
이 저장소는 [Apache-2.0](LICENSE)입니다. 함께 쓴 것은 각자의 라이선스를 따릅니다.

- [Apache Batik](https://xmlgraphics.apache.org/batik/), [Apache POI](https://poi.apache.org/): Apache License
- [jxl](http://jexcelapi.sourceforge.net/): GNU
- [Mockito](http://mockito.org/), jQuery: MIT
- [PhantomJS 2.0+](http://phantomjs.org/)

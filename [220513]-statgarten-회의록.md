# statgarten 1차 회의록

- 날짜: 22.05.13 09:00 - 12:00
- 장소: 선릉 저스트코 타워

### 참가자

- phi: 김유성, 서웅국, 유병엽, 채화성
- 차라투: 김진섭, 김진환
- 연세대: 유승찬
- 앤틀러: 나영준

### Tools

- Task manage: **github project** . Public이라 비용 고려하지 않아도 됨.
- team 을 무료 / 유료 ?
    - public이면 유료기능 사용가능
- 예시: [https://github.com/OHDS
I/OncologyWG/projects/2](https://github.com/OHDSI/OncologyWG/projects/2)
    <img width="500" alt="스크린샷 2022-05-13 오후 1 48 31" src="https://user-images.githubusercontent.com/6457691/168215540-f35d5af2-cdbe-41f5-b545-7a2586a54e38.png">
    

- 기록: ***notion + 연구노트***
- 메신저: ***slack***

### 회의 주제

- organizaion name → ***statgarten***  ([https://github.com/statgarten](https://github.com/statgarten))
- 어떤 패키지 만들건지
    - + 어떻게 만들건지
        
        [[128번 차라투]발표자료.pdf](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/80c111bc-77eb-419d-8505-338e4d4ecf03/128번_차라투발표자료.pdf)
        

### 계획

- 1년차 (올해) 구성 패키지 개발 우선, 2년차부터 클라우드 운영
    - 2년차는 어렵지 않을 예정.
    - 회원가입 정도 (필수 아님)
    - 클라우드 예산? 고려 하지 않아도 됨. 테스트 정도만
    - GPU 등을 고려 하면 클라우드는 제한적으로 사용하게 하고, 코드를 올려서 필요하면 각자 로컬에서 쓰게
        
        
- AutoML
    
    [공개SW기반의클라우드통계패키지SW개발_PHI_220511.pptx](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4453d6e2-a464-4e22-a94c-e11144c247c8/공개SW기반의클라우드통계패키지SW개발_PHI_220511.pptx)
    

### 패키지 구성

- 전체 패키지에 들어가야 하는 요소들
    - Import
        - Load, 전처리
    - EDA / Vis
    - ML (PHI)
    - Report (추후 고민 더 필요)
        - Word, PPT 등의 형태로
        
- 패키지는 standalone shiny module 형태로 사용 가능하도록
    
<img width="500" alt="스크린샷 2022-05-13 오후 2 00 10" src="https://user-images.githubusercontent.com/6457691/168215703-4120d9eb-6faf-426e-9eee-224a4b374d17.png">
    

### Data type

- ***sqlite*** (tabular)
    - python 연동가능
    - open source
    - JSON & XML → 앤틀러에서 tabluar로 변경 작업 예정
- Image 는 추후 고려 (비정형. 2년차) ex) 헬스케어 x-ray
- Voice / Video 는 고려 대상 아님. (반정형 log도 고민 필요)

### Reference

- web-r
    - [https://cardiomoon.shinyapps.io/reg1/](https://cardiomoon.shinyapps.io/reg1/)
    - [https://cardiomoon.shinyapps.io/ggplot2new/](https://cardiomoon.shinyapps.io/ggplot2new/)
    - [https://cardiomoon.shinyapps.io/psmatching/](https://cardiomoon.shinyapps.io/psmatching/)
- Bitstat
    - [https://github.com/bit2r/BitStat](https://github.com/bit2r/BitStat)
    
- Azure ML
    - [https://azure.microsoft.com/ko-kr/services/machine-learning/](https://azure.microsoft.com/ko-kr/services/machine-learning/)
        
        ![Untitled](https://user-images.githubusercontent.com/6457691/168215644-940e2812-f081-4b2e-8375-3f4b822c802a.png)        



- IBM
    - [https://machinelearningforkids.co.uk/](https://machinelearningforkids.co.uk/)

### 디자인 시스템 (Theme)

- 앤틀러에서 담당. 추후 공유
- 데이터 패키지의 경우 → 각 데이터를 다운로드 받을 수 있는 홈페이지 + description 정도의 작업

### 기타

- 8월까지 각자 작업 진행 하고 중간보고 겸 align
- 홍보 → 컨퍼런스..? (미정)
    - 8개 패키지 교통정리 및 확정 필요.
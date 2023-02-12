```bash
📂 src
 └── 📂 main         
      ├── 📂 java          			
      |    └── 📂 com.example.demo           		
      |         ├── 📂 config
      |         |    ├── 📂 secret  
      |         |    |    └── 📄 Secret.java   #jwt 키, SMS 알림 관련 개인정보 저장 
      |         |    ├── 📄 BaseException.java                       
      |         |    ├── 📄 BaseResponse.java  
      |         |    ├── 📄 BaseResponseStatus.java  
      |         |    └── 📄 Constant.java  
      |         ├── 📂 src
      |         |    ├── 📂 alertkeyword  
      |         |    |    ├── 📂 model   #DTO 클래스
      |         |    |    |    ├── 📄 GetAlertkeywardRes.java 
      |         |    |    |    ├── 📄 GetAlertPrductRes.java 
      |         |    |    |    ├── 📄 GetAlertRegionRes.java 
      |         |    |    |    ├── 📄 GetALLAlertProductRes.java 
      |         |    |    |    ├── 📄 Keyword.java 
      |         |    |    |    ├── 📄 PatchAlertKeywordReq.java 
      |         |    |    |    ├── 📄 PostAlertKeywordReq.java 
      |         |    |    |    └── 📄 PostAlertKeywordRes.java 
      |         |    |    ├── 📄 AlertKeywordController.java   #알림 키워드 도메인 컨트롤러 계층
      |         |    |    ├── 📄 AlertKeywordDao.java          #알림 키워드 데이터 관리 계층
      |         |    |    ├── 📄 AlertKeywordProvider.java     #알림 키워드 프로바이더 계층
      |         |    |    └── 📄 AlertKeywordService.java      #알림 키워드 서비스 계층
      |         |    ├── 📂 category #(생략) 카테고리 도메인
      |         |    ├── 📂 chat     #(생략) 채팅 도메인
      |         |    ├── 📂 comment  #(생략) 댓글 도메인
      |         |    ├── 📂 gather   #(생략) 모아보기 도메인
      |         |    ├── 📂 lookup   #(생략) 상품 조회 도메인
      |         |    ├── 📂 product  #(생략) 상품 도메인  
      |         |    ├── 📂 region   #(생략) 지역 도메인
      |         |    ├── 📂 review   #(생략) 리뷰 도메인
      |         |    ├── 📂 search   #(생략) 검색 도메인
      |         |    ├── 📂 sympathy #(생략) 공감 도메인
      |         |    ├── 📂 townActivity #(생략) 동네생활 게시글 도메인
      |         |    └── 📂 user (생략) #(생략) 사용자 도메인
      |         ├── 📂 utils   
      |         |    ├── 📄 JwtService.java        #jwt 토큰 발급 & 토큰 만료 확인
      |         |    └── 📄 ValidationRegex.java   #정규표현식 메서드 관리
      └── 📂 resources
           └── 📄 applicaiton.yml
📄 .gitignore    
📄 build.gradle              
📄 DepthREADME.md   #뎁스의 개발일지                                                       
📄 README.md
```




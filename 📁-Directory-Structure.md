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
      |         |    |    |    ├── GetAlertkeywardRes
      |         |    |    |    ├── GetAlertPrductRes
      |         |    |    |    ├── GetAlertRegionRes
      |         |    |    |    ├── GetALLAlertProductRes
      |         |    |    |    ├── Keyword
      |         |    |    |    ├── PatchAlertKeywordReq
      |         |    |    |    ├── PostAlertKeywordReq
      |         |    |    |    └── PostAlertKeywordRes
      |         |    |    ├── 📄 AlertKeywordController.java   #알림 키워드 도메인 컨트롤러 계층
      |         |    |    ├── 📄 AlertKeywordDao.java          #알림 키워드 데이터 관리 계층
      |         |    |    ├── 📄 AlertKeywordProvider.java     #알림 키워드 프로바이더 계층
      |         |    |    └── 📄 AlertKeywordService.java      #알림 키워드 서비스 계층
      |         |    ├── 📂 category (생략)
      |         |    ├── 📂 category (생략)
      |         |    ├── 📂 category (생략)
      |         |    ├── 📂 category (생략)












      |               ├── 📂 util   
      |               |    ├── 📄 AwsS3Service.java
      |               |    ├── 📄 JwtService.java
      |               |    └── 📄 TodayFruitApplication.java















      └── 📂 resources
           ├── 📄 applicaiton.yml
           ├── 📄 application-depth.yml
           └── 📄 application-steve.yml
📄 .gitignore    
📄 build.gradle              
📄 DepthREADME.md   #뎁스의 개발일지                                                       
📄 README.md
```




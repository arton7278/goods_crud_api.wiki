## 상품 등록/조회 API
#### 기술 스택
- Java8
- SpringBoot
- QueryDsl
- H2Base
#### 패키지 구조
- goods_crud
	- goods_api
		- aspect
		- common
		- config
		- controller
		- domain
		- dot
		- exception
		- repository
			- impl
		- service

#### 공통 기능
- ApiCustomException
	- ValidatoinCheck : 정리한 ValidatoinError 코드로 오류 메시지 보내도록 처리
	- ApiException : 정리한 Error코드로 오류 메시지 보내도록 처리 
- MethodRunTimeCheck : 메소드별 처리 시간 측정하는 AOP
- GoodsChangeLogging : 상품의 변경사항을 로깅 처리하는 AOP (현재는 로그만 찍고 있습니다.)

#### 기능
- 상품 등록
	- 필수입력 사항 체크
	- 중복 등록 체크
- 상품 수정
	- 중복 등록 체크
- 상품 조회
	- 목록
	- 상세

#### 테스트
- 등록
	- 정상 저장
	- 유효성 검사 예외처리
	- 중복상품 예외처리
- 조회
	- 정상 조회
	- 존재 하지 않는 상품 조회

#### 생성쿼리
`CREATE TABLE `goods` (
  `goods_no` int PRIMARY KEY,
  `com_id` varchar(255),
  `category_no` int NOT NULL,
  `discount_rate` int,
  `gender_type` varchar(10) NOT NULL,
  `goods_cont` varchar(1024),
  `goods_nm` varchar(200) NOT NULL,
  `goods_price` int NOT NULL,
  `goods_type` varchar(10),
  `is_show` boolean,
  `part_number` varchar(255),
  `reg_dm` timestamp,
  `reg_user_id` varchar(255),
  `upd_dm` timestamp,
  `upd_user_id` varchar(255)
);

CREATE TABLE `company` (
  `com_no` int PRIMARY KEY,
  `com_id` varchar(512) NOT NULL,
  `com_nm` varchar(100) NOT NULL,
  `reg_dm` timestamp,
  `reg_user_id` varchar(100),
  `upd_dm` timestamp,
  `upd_user_id` varchar(100)
);

ALTER TABLE `goods` ADD FOREIGN KEY (`com_id`) REFERENCES `company` (`com_id`);

CREATE INDEX `com_id_idx` ON `goods` (`com_id`);

CREATE INDEX `category_no_idx` ON `goods` (`category_no`);

CREATE INDEX `gender_type_idx` ON `goods` (`gender_type`);

CREATE INDEX `discount_rate` ON `goods` (`discount_rate`);

CREATE INDEX `goods_reg_dm_idx` ON `goods` (`reg_dm`);

CREATE UNIQUE INDEX `goods_index_5` ON `goods` (`com_id`);

CREATE INDEX `com_id_idx` ON `company` (`com_id`);

CREATE INDEX `goods_reg_dm_idx` ON `company` (`reg_dm`);

CREATE UNIQUE INDEX `company_index_8` ON `company` (`com_id`);
`

### 기타 설명
- 프로젝트에 임의로 개발 편의성을 위해 InitDb 라는것을 Application 실행 할 때
- 테스트 데이터 넣도록 처리 해두었습니다.
- 사용을 안하시면 @Componet 어노테이션을 주석 처리 해주시면 됩니다.

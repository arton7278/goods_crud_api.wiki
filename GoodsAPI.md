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
		- dto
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
- V1
``` sql
CREATE TABLE `goods` (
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
```

- V1dbdiagram
``` sql

Table goods as G {
       goods_no int [pk]
       com_id varchar  [ref: > C.com_id]
       category_no int [not null]
       discount_rate int
       gender_type varchar(10) [not null]
       goods_cont varchar(1024)
       goods_nm varchar(200) [not null]
       goods_price int [not null]
       goods_type varchar(10)
       is_show boolean
       part_number varchar(255)
       reg_dm timestamp
       reg_user_id varchar(255)
       upd_dm timestamp
       upd_user_id varchar(255)
         Indexes {
    (com_id) [name:'com_id_idx']
    (category_no) [name: 'category_no_idx']
    (gender_type) [name: 'gender_type_idx']
    (discount_rate) [name: 'discount_rate']
    (reg_dm) [name: 'goods_reg_dm_idx']
    
    com_id [unique]
  }
}

Table company as C {
  com_no int [pk]
  com_id varchar(512) [not null]
  com_nm varchar(100) [not null]
  reg_dm timestamp
  reg_user_id varchar(100)
  upd_dm timestamp
  upd_user_id varchar(100)
 
  Indexes {
    (com_id) [name:'com_id_idx']
    (reg_dm) [name: 'company_reg_dm_idx']
    com_id [unique]
  }
}



```

- V2
``` sql
CREATE TABLE `category` (
  `category_srl` int PRIMARY KEY,
  `parent_category_no` int,
  `category_no` int,
  `category_nm` varcha(200),
  `reg_dm` timestamp,
  `reg_user_id` varchar(255),
  `upd_dm` timestamp,
  `upd_user_id` varchar(255)
);

CREATE TABLE `goods_price` (
  `goods_price_no` int PRIMARY KEY,
  `goods_no` int,
  `goods_price` bigint NOT NULL,
  `discount_rate` int,
  `goods_type` varchar(255),
  `reg_dm` timestamp,
  `reg_user_id` varchar(255),
  `upd_dm` timestamp,
  `upd_user_id` varchar(255)
);

CREATE TABLE `goods` (
  `goods_no` int PRIMARY KEY,
  `com_id` varchar(255),
  `category_no` int,
  `gender_type` varchar(10) NOT NULL,
  `goods_cont` varchar(1024),
  `goods_nm` varchar(200) NOT NULL,
  `part_number` varchar(255),
  `is_show` boolean,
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

ALTER TABLE `goods_price` ADD FOREIGN KEY (`goods_no`) REFERENCES `goods` (`goods_no`);

ALTER TABLE `goods` ADD FOREIGN KEY (`com_id`) REFERENCES `company` (`com_id`);

ALTER TABLE `goods` ADD FOREIGN KEY (`category_no`) REFERENCES `category` (`category_no`);

ALTER TABLE `category` ADD FOREIGN KEY (`category_no`) REFERENCES `category` (`parent_category_no`);

CREATE INDEX `parent_category_no_idx` ON `category` (`parent_category_no`);

CREATE INDEX `category_no_idx` ON `category` (`category_no`);

CREATE INDEX `category_idx` ON `category` (`parent_category_no`, `category_no`);

CREATE INDEX `goods_no_idx` ON `goods_price` (`goods_no`);

CREATE INDEX `goods_price_idx` ON `goods_price` (`goods_price`);

CREATE INDEX `discount_rate_idx` ON `goods_price` (`discount_rate`);

CREATE INDEX `com_id_idx` ON `goods` (`com_id`);

CREATE INDEX `category_no_idx` ON `goods` (`category_no`);

CREATE INDEX `gender_type_idx` ON `goods` (`gender_type`);

CREATE INDEX `goods_reg_dm_idx` ON `goods` (`reg_dm`);

CREATE UNIQUE INDEX `goods_index_10` ON `goods` (`com_id`);

CREATE INDEX `com_id_idx` ON `company` (`com_id`);

CREATE INDEX `goods_reg_dm_idx` ON `company` (`reg_dm`);

CREATE UNIQUE INDEX `company_index_13` ON `company` (`com_id`);

```

- V2dbdiagram
``` sql

Table category as cy {
  category_srl int [pk]
  parent_category_no int
  category_no int 
  category_nm varcha(200)
  reg_dm timestamp
  reg_user_id varchar(255)
  upd_dm timestamp
  upd_user_id varchar(255)
  
   Indexes {
    (parent_category_no) [name: 'parent_category_no_idx']
    (category_no) [name: 'category_no_idx']
    (parent_category_no, category_no) [name: 'category_idx']
  } 
}

Table goods_price as gp {
  goods_price_no int [pk]
  goods_no int [ref: > g.goods_no]
  goods_price bigint [not null]
  discount_rate int
  goods_type varchar
  reg_dm timestamp
  reg_user_id varchar(255)
  upd_dm timestamp
  upd_user_id varchar(255)
  
   Indexes {
    (goods_no) [name: 'goods_no_idx']
    (goods_price) [name: 'goods_price_idx']
    (discount_rate) [name: 'discount_rate_idx']
  } 
  
}


Table goods as g {
       goods_no int [pk]
       com_id varchar  [ref: > c.com_id]
       category_no int [ref: > cy.category_no] 
       gender_type varchar(10) [not null]
       goods_cont varchar(1024)
       goods_nm varchar(200) [not null]
       part_number varchar(255)
       is_show boolean
       reg_dm timestamp
       reg_user_id varchar(255)
       upd_dm timestamp
       upd_user_id varchar(255)
         Indexes {
    (com_id) [name:'com_id_idx']
    (category_no) [name: 'category_no_idx']
    (gender_type) [name: 'gender_type_idx']
    (reg_dm) [name: 'goods_reg_dm_idx']
    
    com_id [unique]
  }
}

Table company as c {
  com_no int [pk]
  com_id varchar(512) [not null]
  com_nm varchar(100) [not null]
  reg_dm timestamp
  reg_user_id varchar(100)
  upd_dm timestamp
  upd_user_id varchar(100)
 
  Indexes {
    (com_id) [name:'com_id_idx']
    (reg_dm) [name: 'goods_reg_dm_idx']
    com_id [unique]
  }
}



Ref: "category"."parent_category_no" < "category"."category_no"
```


### 기타 설명
- 프로젝트에 임의로 개발 편의성을 위해 InitDb 라는것을 Application 실행 할 때
- 테스트 데이터 넣도록 처리 해두었습니다.
- 사용을 안하시면 @Componet 어노테이션을 주석 처리 해주시면 됩니다.
- dbdiagram 스크립트는 https://dbdiagram.io/ 다이어그램 사이트에 스크립트 넣어주시면 다이어 그램이 보입니다.


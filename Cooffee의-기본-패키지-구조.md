이 위키는 메모장 역할을 대신 합니다.

Hexagonal Architecture를 따라갑니다.

(현재 구상 중으로 Product 서비스를 예시로 하며 커피 원두와 커피 용품 두 상품이 있다는 전제로 한다.)
# 기본 패키지 구조

## 1. Application Layer
Application 레이어는 상품 관련 웹 요청을 처리하는 컨트롤러와 비즈니스 로직을 처리하는 서비스 클래스를 포함한다.

### Package Structure
- `com.coffeeshop.application.product.controller`
- `com.coffeeshop.application.product.service`
- `com.coffeeshop.application.product.bean.service`
- `com.coffeeshop.application.product.goods.service`

## 2. Domain Layer
Domain 레이어는 상품, 커피 원두, 커피 용품에 대한 도메인 모델과 도메인 리포지토리 인터페이스를 포함한다.
### Package Structure
- `com.coffeeshop.domain.product.model`
- `com.coffeeshop.domain.product.repository`
- `com.coffeeshop.domain.product.bean.model`
- `com.coffeeshop.domain.product.goods.model`

## 3. Infrastructure Layer
Infrastructure 레이어는 상품, 커피 원두, 커피 용품 관련 데이터베이스와 관련된 코드, 리포지토리 구현체 등을 포함한다.
persistence에는 Databasse관련 코드가 들어간다.

### Package Structure
- `com.coffeeshop.infrastructure.product.persistence`
- `com.coffeeshop.infrastructure.product.bean.persistence`
- `com.coffeeshop.infrastructure.product.goods.persistence`

## # 
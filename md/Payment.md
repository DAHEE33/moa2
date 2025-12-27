# 결제(Payment) 관련 테이블 생성 쿼리

## ERD (Entity Relationship Diagram)

```erDiagram
    %% User -> Reservation (단방향, Reservation이 User를 참조)
    USERS ||--o{ RESERVATIONS : makes
    
    %% Schedule -> Reservation (단방향)
    SHOW_SCHEDULES ||--o{ RESERVATIONS : booked_for
    
    %% Reservation -> ReservationSeat (단방향, ReservationSeat이 부모를 참조)
    RESERVATIONS ||--|{ RESERVATION_SEATS : contains
    
    %% Physical Seat -> ReservationSeat (단방향)
    SEATS ||--o{ RESERVATION_SEATS : booked_as
    
    %% Reservation -> Payment (1:1, Payment가 Reservation을 참조)
    RESERVATIONS ||--|| PAYMENTS : paid_by
```

## Payments (결제) 테이블

```sql
-- 예매와 1:1 관계. 예매 생성 시 함께 생성(PENDING)됩니다.
CREATE TABLE payments (
    id BIGSERIAL PRIMARY KEY,
    
    reservation_id BIGINT NOT NULL UNIQUE, -- 예매 1건당 결제 1건
    
    -- 토스 페이먼츠 필수 데이터
    order_id VARCHAR(100) NOT NULL UNIQUE, -- 주문 ID (멱등성 보장)
    payment_key VARCHAR(200), -- 결제 승인 후 발급
    
    amount INTEGER NOT NULL, -- 결제할 금액
    payment_method VARCHAR(20), -- CARD, EASY_PAY 등
    
    -- 상태: PENDING -> COMPLETED / FAILED / CANCELLED
    status VARCHAR(20) DEFAULT 'PENDING', 
    failure_reason VARCHAR(255),
    
    requested_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- 요청 시간
    approved_at TIMESTAMP, -- 승인 시간
    
    CONSTRAINT fk_payment_reservation FOREIGN KEY (reservation_id) REFERENCES reservations (id) ON DELETE CASCADE
);

-- 인덱스: 토스 웹훅이나 승인 처리 시 order_id로 조회
CREATE INDEX idx_payments_order_id ON payments (order_id);
```

## 테이블 관계도

```
Reservation (예매)
  └─ Payment (결제)
```

## 관계 설명

- **Reservation ↔ Payment**: 하나의 예매에 하나의 결제가 존재 (OneToOne, 단방향 - Payment가 Reservation을 참조)
  - `reservation_id`에 UNIQUE 제약조건을 걸어 1:1 관계를 보장
  - 예매가 삭제되면 결제도 함께 삭제됨 (ON DELETE CASCADE)

## 결제 상태 및 수단

### PaymentStatus (결제 상태)
- `PENDING`: 결제 요청 중
- `COMPLETED`: 결제 승인 완료
- `FAILED`: 결제 실패
- `CANCELLED`: 결제 취소 (환불)

### PaymentMethod (결제 수단)
- `CARD`: 카드
- `EASY_PAY`: 간편결제
- `VIRTUAL_ACCOUNT`: 가상계좌 (이번 프로젝트 범위에선 제외될 수 있음)
- `TOSS`: 토스페이


# 예매(Reservation) 관련 테이블 생성 쿼리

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

## 1. Reservations (예매) 테이블

```sql
-- Redis 락 획득 성공 시 INSERT 되는 테이블
-- status가 'PENDING'이면 아직 결제 전(좌석 선점 중)임을 의미합니다.
CREATE TABLE reservations (
    id BIGSERIAL PRIMARY KEY,
    
    -- 연관 관계 (단방향)
    user_id BIGINT NOT NULL,
    schedule_id BIGINT NOT NULL,
    
    -- 예매 번호 (사용자 표시용 UUID)
    reservation_number VARCHAR(50) NOT NULL UNIQUE, 
    
    -- 금액 및 수량
    total_amount INTEGER NOT NULL, 
    seat_count INTEGER NOT NULL, 
    
    -- 예매자 정보 스냅샷 (회원 정보가 바뀌어도 예매 당시 정보 유지)
    booker_name VARCHAR(50) NOT NULL,
    booker_phone VARCHAR(20) NOT NULL,
    booker_email VARCHAR(100) NOT NULL,
    
    -- 상태: PENDING(선점/결제대기) -> CONFIRMED(확정) -> CANCELLED(취소)
    status VARCHAR(20) DEFAULT 'PENDING', 
    
    -- 시간 정보 (배치 작업에서 created_at 기준 5분 경과 체크)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, 
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    cancelled_at TIMESTAMP,
    
    CONSTRAINT fk_reservation_user FOREIGN KEY (user_id) REFERENCES users (id),
    CONSTRAINT fk_reservation_schedule FOREIGN KEY (schedule_id) REFERENCES show_schedules (id)
);

-- 인덱스: 내 예매 목록 조회, 특정 회차 예매 조회, 미결제 건 조회(배치용)
CREATE INDEX idx_reservations_user ON reservations (user_id);
CREATE INDEX idx_reservations_schedule ON reservations (schedule_id);
CREATE INDEX idx_reservations_status_created ON reservations (status, created_at);
```

## 2. 예매 좌석 (Reservation Seats) 테이블

```sql
-- "이 예매에는 A1, A2 좌석이 포함된다"를 저장
CREATE TABLE reservation_seats (
    id BIGSERIAL PRIMARY KEY,
    
    reservation_id BIGINT NOT NULL,
    seat_id BIGINT NOT NULL, -- 물리적 좌석 ID (Seats 테이블)
    
    price INTEGER NOT NULL, -- 예매 당시 가격 (할인 정책 등 대비 스냅샷)
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_res_seat_reservation FOREIGN KEY (reservation_id) REFERENCES reservations (id) ON DELETE CASCADE,
    CONSTRAINT fk_res_seat_physical_seat FOREIGN KEY (seat_id) REFERENCES seats (id)
);

-- 인덱스: 특정 좌석의 판매 여부 확인 용도
CREATE INDEX idx_res_seats_seat_id ON reservation_seats (seat_id);
```

## 테이블 관계도

```
User (사용자)
  └─ Reservation (예매)
       ├─ ReservationSeat (예매 좌석)
       │    └─ Seat (물리적 좌석)
       └─ Payment (결제)

Schedule (공연 일정)
  └─ Reservation (예매)
```

## 관계 설명

- **User ↔ Reservation**: 하나의 사용자가 여러 예매를 할 수 있음 (OneToMany, 단방향 - Reservation이 User를 참조)
- **Schedule ↔ Reservation**: 하나의 공연 일정에 여러 예매가 존재할 수 있음 (OneToMany, 단방향 - Reservation이 Schedule을 참조)
- **Reservation ↔ ReservationSeat**: 하나의 예매에 여러 좌석이 포함될 수 있음 (OneToMany, 단방향 - ReservationSeat이 Reservation을 참조)
- **Seat ↔ ReservationSeat**: 하나의 물리적 좌석이 여러 예매에 포함될 수 있음 (OneToMany, 단방향 - ReservationSeat이 Seat을 참조)
- **Reservation ↔ Payment**: 하나의 예매에 하나의 결제가 존재 (OneToOne, 단방향 - Payment가 Reservation을 참조)


# 공연장(Venue) 관련 테이블 생성 쿼리

## 1. Venues (공연장) 테이블

```sql
CREATE TABLE venues (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    address VARCHAR(255) NOT NULL,
    latitude DOUBLE PRECISION,
    longitude DOUBLE PRECISION,
    total_seats INTEGER DEFAULT 0,
    seat_layout_image_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 2. Venue Seat Sections (구역) 테이블

```sql
-- 예: VIP석, R석 구역
CREATE TABLE venue_seat_sections (
    id BIGSERIAL PRIMARY KEY,
    venue_id BIGINT NOT NULL,
    name VARCHAR(50) NOT NULL, -- 구역명 (A구역, VIP구역 등)
    display_order INTEGER DEFAULT 0, -- 화면 노출 순서
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_venue_section FOREIGN KEY (venue_id) REFERENCES venues (id) ON DELETE CASCADE
);
```

## 3. Seats (물리적 좌석) 테이블

```sql
-- 상태(LOCKED/SOLD)나 가격 정보 없음. 순수 위치 정보.
CREATE TABLE seats (
    id BIGSERIAL PRIMARY KEY,
    venue_id BIGINT NOT NULL,
    section_id BIGINT NOT NULL,
    
    seat_row VARCHAR(10), -- 행
    seat_number INTEGER NOT NULL, -- 번호
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_seat_venue FOREIGN KEY (venue_id) REFERENCES venues (id) ON DELETE CASCADE,
    CONSTRAINT fk_seat_section FOREIGN KEY (section_id) REFERENCES venue_seat_sections (id) ON DELETE CASCADE
);
CREATE INDEX idx_seats_venue_section ON seats (venue_id, section_id);
```

## 테이블 관계도

```
Venue (공연장)
  ├─ VenueSeatSection (구역)
  │    └─ Seat (좌석)
  └─ Seat (좌석)
```

## 관계 설명

- **Venue ↔ VenueSeatSection**: 하나의 공연장에 여러 구역이 존재할 수 있음 (OneToMany)
- **Venue ↔ Seat**: 하나의 공연장에 여러 좌석이 존재할 수 있음 (OneToMany)
- **VenueSeatSection ↔ Seat**: 하나의 구역에 여러 좌석이 존재할 수 있음 (OneToMany)

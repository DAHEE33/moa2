# 공연(Show) 관련 테이블 생성 쿼리

## 1. Shows (공연) 테이블

```sql
CREATE TABLE shows (
    id BIGSERIAL PRIMARY KEY,
    venue_id BIGINT NOT NULL, -- 공연장 참조
    
    title VARCHAR(200) NOT NULL,
    genre VARCHAR(50) NOT NULL, -- ENUM: MUSICAL, CONCERT 등
    age_rating VARCHAR(20) NOT NULL, -- ENUM: ALL, 7, 12, 15, 19
    running_time INTEGER NOT NULL, -- 분 단위
    
    poster_url VARCHAR(500),
    detail_image_urls TEXT[], -- 이미지 URL 배열
    
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    
    status VARCHAR(20) DEFAULT 'WAITING', -- WAITING, ON_SALE, SOLD_OUT, ENDED
    sale_status VARCHAR(20) DEFAULT 'ALLOWED', -- 관리자 판매 허용 여부
    
    view_count BIGINT DEFAULT 0, -- 조회수 (찜하기 count는 삭제함)
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_show_venue FOREIGN KEY (venue_id) REFERENCES venues (id)
);
CREATE INDEX idx_shows_status_genre ON shows (status, genre);
```

## 2. Show Schedules (공연 일정) 테이블

```sql
-- 공연 일정 (회차)
CREATE TABLE show_schedules (
    id BIGSERIAL PRIMARY KEY,
    show_id BIGINT NOT NULL,
    
    show_date DATE NOT NULL,
    show_time TIME NOT NULL,
    ticket_open_time TIMESTAMP NOT NULL, -- 예매 오픈 시간 (카운트다운 기준)
    
    status VARCHAR(20) DEFAULT 'BEFORE_OPEN', -- BEFORE_OPEN, OPEN, SOLD_OUT, CANCELLED
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_schedule_show FOREIGN KEY (show_id) REFERENCES shows (id) ON DELETE CASCADE
);
CREATE INDEX idx_schedules_show_date ON show_schedules (show_id, show_date);
```

## 3. Casts (출연진) 테이블

```sql
CREATE TABLE casts (
    id BIGSERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    profile_image_url VARCHAR(500),
    birth_date DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

## 4. Show Casts (공연-출연진 매핑) 테이블

```sql
CREATE TABLE show_casts (
    id BIGSERIAL PRIMARY KEY,
    show_id BIGINT NOT NULL,
    cast_id BIGINT NOT NULL,
    role_name VARCHAR(100), -- 배역 이름
    
    CONSTRAINT fk_show_cast_show FOREIGN KEY (show_id) REFERENCES shows (id) ON DELETE CASCADE,
    CONSTRAINT fk_show_cast_cast FOREIGN KEY (cast_id) REFERENCES casts (id) ON DELETE CASCADE
);
```

## 5. Show Seat Grades (공연별 구역 가격) 테이블

```sql
-- 특정 공연의 특정 구역 가격 정의
CREATE TABLE show_seat_grades (
    id BIGSERIAL PRIMARY KEY,
    show_id BIGINT NOT NULL,
    section_id BIGINT NOT NULL,
    price INTEGER NOT NULL,
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_grade_show FOREIGN KEY (show_id) REFERENCES shows (id) ON DELETE CASCADE,
    CONSTRAINT fk_grade_section FOREIGN KEY (section_id) REFERENCES venue_seat_sections (id)
);
```

## 테이블 관계도

```
Venue (공연장)
  └─ Show (공연)
       ├─ ShowSchedule (공연 일정)
       ├─ ShowCast (공연-출연진)
       │    └─ Cast (출연진)
       └─ ShowSeatGrade (공연별 구역 가격)
            └─ VenueSeatSection (구역)
```

## 관계 설명

- **Venue ↔ Show**: 하나의 공연장에 여러 공연이 존재할 수 있음 (OneToMany)
- **Show ↔ ShowSchedule**: 하나의 공연에 여러 일정이 존재할 수 있음 (OneToMany)
- **Show ↔ ShowCast**: 하나의 공연에 여러 출연진이 존재할 수 있음 (OneToMany)
- **Cast ↔ ShowCast**: 하나의 출연진이 여러 공연에 출연할 수 있음 (OneToMany)
- **Show ↔ ShowSeatGrade**: 하나의 공연에 여러 구역 가격이 존재할 수 있음 (OneToMany)
- **VenueSeatSection ↔ ShowSeatGrade**: 하나의 구역이 여러 공연의 가격 정보에 사용될 수 있음 (OneToMany)

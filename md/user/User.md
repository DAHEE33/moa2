# User 테이블 생성 쿼리

```sql
-- 1. 회원 (Users)
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    
    -- 소셜 로그인 식별 데이터
    email VARCHAR(100) NOT NULL,
    social_provider VARCHAR(20) NOT NULL, -- ENUM: KAKAO, NAVER, GOOGLE
    provider_id VARCHAR(100), -- 소셜 서비스 측의 유니크 ID (선택사항, 중복 가입 방지용)
    
    -- 사용자 기본 정보
    name VARCHAR(50) NOT NULL, -- 본인인증 전엔 닉네임, 후엔 실명
    phone VARCHAR(20), -- 본인인증 후 저장
    gender VARCHAR(10), -- ENUM: MALE, FEMALE, OTHER (본인인증 또는 소셜 정보)
    birth_date DATE, -- 연령대 통계 계산용 (관리자 API 요건)
    
    -- 권한 및 상태
    role VARCHAR(20) DEFAULT 'USER', -- ENUM: USER, ADMIN
    is_verified BOOLEAN DEFAULT FALSE, -- 본인 인증 여부
    
    status VARCHAR(20) DEFAULT 'ACTIVE', -- ENUM: ACTIVE, DELETED, SUSPENDED
    
    -- 시간 정보
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    deleted_at TIMESTAMP, -- 탈퇴 시간 (Soft Delete)
    
    -- 이메일 + 소셜 제공자 조합은 유일해야 함
    CONSTRAINT uq_user_email_provider UNIQUE (email, social_provider)
);

-- 인덱스: 이메일 로그인 조회, 관리자 회원 조회용
CREATE INDEX idx_users_email ON users (email);
```

## 관계 설명

- **User ↔ Reservation**: 하나의 사용자가 여러 예매를 할 수 있음 (OneToMany)
- **User ↔ Payment**: 간접적으로 예매를 통해 결제와 연결됨

## Enum 설명

### SocialProvider (소셜 로그인 제공자)
- `KAKAO`: 카카오 로그인
- `NAVER`: 네이버 로그인
- `GOOGLE`: 구글 로그인

### UserRole (사용자 권한)
- `USER`: 일반 사용자
- `ADMIN`: 관리자

### UserStatus (사용자 상태)
- `ACTIVE`: 활성 상태
- `DELETED`: 탈퇴 (Soft Delete)
- `SUSPENDED`: 정지 상태

### Gender (성별)
- `MALE`: 남성
- `FEMALE`: 여성
- `OTHER`: 기타

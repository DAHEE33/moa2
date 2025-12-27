# 관리자 활동 로그(Admin Log) 관련 테이블 생성 쿼리

## Admin Logs (관리자 활동 로그) 테이블

```sql
-- 관리자가 수행한 민감한 작업(강제 취소, 삭제 등)을 기록합니다.
CREATE TABLE admin_logs (
    id BIGSERIAL PRIMARY KEY,
    
    admin_id BIGINT NOT NULL, -- 작업을 수행한 관리자 (users 테이블 id)
    
    target_type VARCHAR(50) NOT NULL, -- 대상 도메인 (USER, SHOW, RESERVATION, PAYMENT)
    target_id BIGINT NOT NULL, -- 대상의 PK ID
    
    action VARCHAR(50) NOT NULL, -- 수행한 작업 (FORCE_CANCEL, FORCE_WITHDRAWAL, UPDATE_SHOW...)
    
    reason TEXT, -- 작업 사유 (강제 취소 사유 등)
    client_ip VARCHAR(50), -- 접속 IP (보안 감사용, 선택사항)
    
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    
    CONSTRAINT fk_admin_log_user FOREIGN KEY (admin_id) REFERENCES users (id)
);

-- 인덱스: 특정 관리자의 활동 조회, 특정 대상에 대한 조치 이력 조회
CREATE INDEX idx_admin_logs_admin ON admin_logs (admin_id);
CREATE INDEX idx_admin_logs_target ON admin_logs (target_type, target_id);
```

## 테이블 관계도

```
User (관리자)
  └─ AdminLog (관리자 활동 로그)
```

## 관계 설명

- **User ↔ AdminLog**: 하나의 관리자가 여러 활동 로그를 남길 수 있음 (OneToMany, 단방향 - AdminLog이 User를 참조)

## Enum 설명

### TargetType (대상 타입)
- `USER`: 회원
- `SHOW`: 공연
- `SCHEDULE`: 공연 일정
- `RESERVATION`: 예매
- `PAYMENT`: 결제

### AdminAction (관리자 작업)
- `CREATE`: 생성
- `UPDATE`: 수정
- `DELETE`: 삭제
- `FORCE_WITHDRAWAL`: 회원 강제 탈퇴
- `FORCE_CANCEL`: 예매 강제 취소
- `RESTORE`: 회원 복구


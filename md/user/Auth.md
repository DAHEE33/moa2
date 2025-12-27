[로그인]
- JWT 발급
- Redis 사용 안 함

[본인 인증 요청]
- JWT 검증 (서명만)
- verificationId 생성 -> 본인 인증 1건을 식별하는 임시 키
String verificationId = UUID.randomUUID().toString();
- Redis에 저장 (TTL 5분)
#저장 예시
key   : verification:550e8400-e29b-41d4-a716-446655440000
value :
{
  userId: 123,
  phone: "01012345678",
  status: REQUESTED
}
TTL : 300초


[본인 인증 확인]
- verificationId로 Redis 조회
- 성공 → User DB 업데이트
- Redis 삭제


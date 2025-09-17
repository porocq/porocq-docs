# 결제 라이프사이클

1. **Prepare**: 고객이 토큰 **approve(spender=결제사 컨트랙트)**  
2. **Check**: 허용량 충족 여부 확인(`ok | insufficient`)  
3. **Execute**: 결제 트랜잭션 데이터 생성 → **결제사 개인키로 서명/송신**  
4. **Confirm**: 체인 확정 시 `payment.confirmed` 이벤트(결제ID 포함)  
5. **Refund**: 환불 트랜잭션 데이터 생성 → **PG 키로 실행**

> 이벤트는 멱등키 기반으로 중복 안전하게 소비되도록 설계합니다.

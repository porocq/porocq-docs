# 아키텍처 개요

```mermaid
flowchart LR
  C[고객 지갑] -- approve --> PGc[결제사 컨트랙트]
  P[PorocQ] -- tx build --> PGc
  PGk[PG 키(HSM/MPC)] -- sign+send --> P[PorocQ] --> Chain[(Blockchain)]
  Chain -- events --> P
  P -- webhook/poll --> PG백엔드

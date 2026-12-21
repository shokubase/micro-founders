# 리드 백로그 — 발견됐으나 아직 1차 출처 미판독

Stage 1에서 잡혔지만 Stage 2 추출까지 못 간 리드. 다음 실행은 여기부터 시작한다.
읽고 나면 후보 파일로 승격하거나 기각 사유를 적고 이 목록에서 제거할 것.

## 2026-12-21 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (15주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** `get_environment` 재확인: `Default` 환경,
`network.type: limited`, `allowed_hosts: []` — 변경 없음. 직접 재현도 동일:

- `curl`로 5개 도메인(`www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
  `trustmrr.com`) 전부 `CONNECT tunnel failed, response 403` (`connect_rejected`)
- `WebFetch`로 `www.indiehackers.com/tech` → `getaddrinfo ENOTFOUND` (15주째 동일 증상)
- `WebSearch`는 서버사이드라 정상 동작하나 결과가 애그리게이터·블로그 요약뿐이고
  (`agentmarketcap.ai`, `blink.new`, `awesomeagents.ai` 등 전부 2차 가공물),
  Stage 3 필수인 창업자 1인칭 원문은 하나도 열지 못했다. 검색 중 `post-bridge-jack-friks`가
  재등장했으나 이미 기존 후보 파일로 적재돼 있어 신규 아님.

**이번엔 과거 13주와 달리 `update_environment`로 직접 수정을 시도했다** (필요 호스트 8개:
indiehackers/starterstory/disquiet.io/trustmrr.com/x.com/acquire.com). 결과: 서버가
명시적으로 거부 — *"nobody is present on this routine run"*, 재시도 금지, 그 대신
**"Run now"로 라이브 실행해서 그때 승인하거나, 사용자가 직접 환경 설정에서 바꾸라"**는
안내를 받음. 즉 스케줄 자동 실행 구조상 이 세션은 네트워크를 절대 넓힐 수 없다는 게
이번에 1차 확인됐다 (추정이 아니라 서버 응답으로 확정).

이월 과제(wrestle-ai·lunair는 이미 `merged`, shiftnex는 스코프 fail 확정)도 이번에도
손대지 않았다. 신규 후보 0건.

**15주 연속 100% 차단** (09-14~12-21, 허용 호스트 목록이 계속 비어 있음). 이번 실행도
알림을 보낸다. **다음 조치는 리서치가 아니라 설정이다** — 사용자가 Default 환경에
위 8개 호스트를 허용하거나, 이 scheduled task를 "Run now"로 한 번 띄워 그 안에서
`update_environment` 승인 프롬프트에 답해야 한다.

## 2026-12-14 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (14주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** `get_environment` 재확인: `Default` 환경,
`network.type: limited`, `allowed_hosts: []` — 지난주와 동일, 변경 없음. 직접 재현:

- `curl`로 `www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
  `trustmrr.com` 5개 도메인 테스트 — 전부 `CONNECT tunnel failed, response 403`
  (agent-proxy `connect_rejected`, "this session's network settings don't allow this host")
- `WebFetch`로 `www.indiehackers.com/tech` → `getaddrinfo ENOTFOUND` (동일 증상 14주째)
- `WebSearch`는 서버사이드라 정상 동작하나 `site:` 필터 불안정 + 결과가 애그리게이터·
  구독 전용 요약·프로필 활동 피드뿐 — 창업자 1인칭 원문 단 하나도 열지 못함 (Stage 3
  판정에 필수인 1차 출처 원문 확보가 구조적으로 불가능)

이월 과제(wrestle-ai·lunair는 이미 `merged`, shiftnex는 스코프 fail 확정)도 이번에도
손대지 않았다. 신규 후보 0건. `update_environment` 재시도는 전주들과 동일하게 하지
않았다 — 스케줄 자동 실행에는 승인자가 없어 거부된다는 구조적 한계가 이미 확정됨.

**14주 연속 100% 차단** (09-14~12-14, 허용 호스트 목록이 계속 비어 있음). 이번 실행도
알림을 보낸다.

## 2026-12-07 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (13주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** `get_environment`로 확인한 현재 환경(`Default`,
`network.type: limited`, `allowed_hosts: []`)이 지난주와 동일. 직접 재현:

- `curl`로 `www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
  `trustmrr.com` 5개 도메인 각각 테스트 — 전부 `CONNECT tunnel failed, response 403`
  (에이전트 프록시 `connect_rejected`, "host is not allowed for this session")
- `WebFetch`로 `www.indiehackers.com/tech` → `getaddrinfo ENOTFOUND` (지난주와 동일 증상)
- `ToolSearch`로 playwright/브라우저 계열 툴 재확인 — 이번 세션 종류에도 없음
- `WebSearch`(`"vibe coded" OR "Claude Code" MRR site:indiehackers.com 2026`)는 정상
  동작(서버사이드)하나 `site:` 필터가 안 먹고 결과가 애그리게이터·구독 전용 요약·
  프로필 활동 피드뿐 — 창업자 1인칭 원문을 단 하나도 열지 못했다

이월 과제(wrestle-ai·lunair는 이미 `merged`, shiftnex는 스코프 fail 확정으로 재작업
대상 아님)도 이번에도 손대지 않았다. 신규 후보 0건.

`update_environment`를 통한 자동 허용 요청은 2026-11-09에 "스케줄 자동 실행엔 승인자가
없어 거부됨" 구조적 한계가 확정돼 있어 이번 주도 재시도하지 않았다 — 같은 결과를
반복 확인하는 것은 자원 낭비다.

**13주 연속 100% 차단** (09-14~12-07, 허용 호스트 목록이 계속 비어 있음). **이번 실행은
알림을 보낸다** — 12주째 같은 기록만으로는 설정이 바뀌지 않았다. 사람이 "Run now"로
이 스케줄을 직접 띄워 환경 허용 승인 프롬프트에 응답하거나, claude.ai 환경 설정
(`Default` 환경)에서 `indiehackers.com`·`www.indiehackers.com`·`starterstory.com`·
`www.starterstory.com`·`x.com`·`disquiet.io`·`trustmrr.com`를 허용 호스트로 직접
추가할 것. **13주간 신규 후보 0건으로 자원만 썼다 — 이 스케줄을 계속 돌릴지, 환경을
고칠지, 비활성화할지 결정이 필요하다.**

## 2026-11-30 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (12주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** `get_environment`로 확인한 현재 환경(`Default`,
`network.type: limited`, `allowed_hosts: []`)이 지난주와 동일. 직접 재현:

- `curl`로 `www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
  `trustmrr.com` 5개 도메인 각각 테스트 — 전부 `CONNECT tunnel failed, response 403`
  (에이전트 프록시 `connect_rejected`, "host is not allowed for this session")
- `WebFetch`로 `www.indiehackers.com/tech` → `getaddrinfo ENOTFOUND` (지난주와 동일 증상)
- `ToolSearch`로 playwright/브라우저 계열 툴 재확인 — 이번 세션 종류에도 없음
- `WebSearch`는 정상 동작(서버사이드)하나 결과가 애그리게이터·3인칭 요약·블로그
  재유통물뿐이고 `site:indiehackers.com` 필터도 안 먹는다 — 창업자 1인칭 원문을 단
  하나도 열지 못했다

이월 과제(wrestle-ai·lunair는 이미 `merged`, shiftnex는 스코프 fail 확정으로 재작업
대상 아님)도 이번에도 손대지 않았다. 신규 후보 0건.

**12주 연속 100% 차단** (09-14~11-30, 허용 호스트 목록이 계속 비어 있음). 지난주
기록대로 `update_environment`를 통한 자동 요청은 "스케줄 자동 실행엔 승인자가 없어
거부됨" 구조적 한계가 확인돼 있어 이번 주도 재시도하지 않았다.

**조치가 필요하다(반복 제안, 12회째).** 11주째 알림을 보낸다고 적었는데도 설정이
바뀌지 않았다. 사람이 "Run now"로 이 스케줄을 직접 띄워 환경 허용 승인 프롬프트에
응답하거나, claude.ai 환경 설정(`Default` 환경)에서 `indiehackers.com`·
`www.indiehackers.com`·`starterstory.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
`trustmrr.com`를 허용 호스트로 직접 추가할 것. **12주간 신규 후보 0건으로 자원만
썼다 — 이 스케줄을 계속 돌릴지, 환경을 고칠지, 비활성화할지 결정이 필요하다.**

## 2026-11-23 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (11주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** `get_environment`로 확인한 현재 환경(`Default`,
`network.type: limited`, `allowed_hosts: []`)이 지난주와 동일. 직접 재현:

- `curl`로 `www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
  `trustmrr.com` 5개 도메인 각각 테스트 — 전부 `CONNECT tunnel failed, response 403`
  (에이전트 프록시 `connect_rejected`, "host is not allowed for this session")
- `WebFetch`로 `www.indiehackers.com/tech` → `getaddrinfo ENOTFOUND` (허용 목록 밖
  호스트는 DNS조차 안 풀림, 지난주와 동일 증상)
- `WebSearch`는 정상 동작(서버사이드)하나 결과가 애그리게이터·3인칭 요약·블로그
  재유통물뿐이고 `site:indiehackers.com` 필터도 안 먹는다 — 창업자 1인칭 원문을 단
  하나도 열지 못했다. SKILL.md Stage 2 필수 규칙("원문 1인칭 발화만 수치로 채택")과
  파이프라인 핵심 원칙("요약을 출처로 쓰지 마라" — caret 10배 오류 선례)을 지키려면
  이 상태에서 후보를 만들 수 없다

이월 과제(wrestle-ai·lunair는 이미 `merged`, shiftnex는 스코프 fail 확정으로 재작업
대상 아님)도 이번에도 손대지 않았다 — 재검증에 바로 이 차단된 1차 출처 경로가
필요하다. 신규 후보 0건.

**11주 연속 100% 차단** (09-14~11-23, 허용 호스트 목록이 계속 비어 있음). 지난주
기록대로 `update_environment`를 통한 자동 요청은 "스케줄 자동 실행엔 승인자가 없어
거부됨" 구조적 한계가 확인돼 있어 이번 주도 재시도하지 않았다.

**조치가 필요하다(반복 제안, 11회째) — 이번엔 알림을 보낸다.** 10주간 같은 문서
기록만으로는 설정이 바뀌지 않았다. 사람이 "Run now"로 이 스케줄을 직접 띄워 환경
허용 승인 프롬프트에 응답하거나, claude.ai 환경 설정(`Default` 환경)에서
`indiehackers.com`·`www.indiehackers.com`·`starterstory.com`·`www.starterstory.com`·
`x.com`·`disquiet.io`·`trustmrr.com`를 허용 호스트로 직접 추가할 것. 그 전까지 이
스케줄은 매주 신규 후보 0건으로 자원만 쓴다 — 계속 돌릴지, 환경을 고칠지,
비활성화할지 결정이 필요하다.

## 2026-11-16 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (10주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** `get_environment`로 확인한 현재 환경(`Default`,
`network.type: limited`, `allowed_hosts: []`)이 지난주와 동일 — 패키지 매니저·MCP 서버만
허용되고 연구 소스 호스트는 전부 비어 있다. 직접 재현:

- `curl https://www.indiehackers.com/tech` → `CONNECT tunnel failed, response 403`
  (에이전트 프록시: `connect_rejected`, "host is not allowed for this session")
- `curl https://www.starterstory.com` → 동일 403 / `connect_rejected`
- `WebFetch`로 `www.indiehackers.com`, 그리고 연구 소스가 아닌 임의 도메인
  (`iamjohnellison.substack.com`)까지 시도 → 둘 다 `getaddrinfo ENOTFOUND` (허용 목록
  밖 호스트는 DNS조차 안 풀림). **임의 도메인도 막히는 걸로 봐서 차단이 연구 소스
  목록이 아니라 "허용 목록이 비어 있다" 그 자체다.**
- `WebSearch`는 이번에도 정상 동작(서버사이드라 이 세션의 아웃바운드 프록시를 타지
  않음) — 리드 발견은 가능하나 Stage 2(1차 출처 본문 추출)·Stage 3(판독)로 넘어갈
  수단이 없다. 검색 결과 자체도 애그리게이터·요약 사이트 위주라 Stage 2 필수 규칙
  (원문 1인칭 발화 확보)을 만족 못 함.

이월 과제(wrestle-ai 관련은 이미 `merged`, shiftnex는 스코프 fail 확정)도 손대지
않았다 — 재검증에 바로 이 차단된 1차 출처 경로가 필요하다. 신규 후보 0건.

**10주 연속 100% 차단** (09-14~11-16, 허용 호스트 목록이 계속 비어 있음). 지난주
`update_environment`로 직접 허용을 요청했으나 "스케줄 자동 실행엔 승인자가 없어
거부됨"으로 확인된 구조적 한계라 이번 주는 재시도하지 않았다 — 반복해도 같은 결과만
또 만들 뿐이다.

**조치가 필요하다(반복 제안, 10회째):** 사람이 "Run now"로 이 스케줄을 직접 띄워
환경 허용 승인 프롬프트에 응답하거나, claude.ai 환경 설정(`Default` 환경)에서
`indiehackers.com`·`www.indiehackers.com`·`starterstory.com`·`www.starterstory.com`·
`x.com`·`disquiet.io`·`trustmrr.com`를 허용 호스트로 직접 추가할 것. 그 전까지 이
스케줄은 매주 신규 후보 0건으로 자원만 쓴다 — 계속 돌릴지, 환경을 고칠지,
비활성화할지 결정이 필요하다.

## 2026-11-09 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (9주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** 09-14부터 9회 연속 완전 동일 재현:
`curl`로 `www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
`trustmrr.com` 5개 도메인 각각 테스트 — 전부 `curl: (56) CONNECT tunnel failed,
response 403`. 에이전트 프록시도 5개 전부 `connect_rejected`(gateway 403,
"policy denial or upstream failure")로 응답.

**이번엔 문서 기록에 더해 `update_environment` 툴로 직접 네트워크 허용을 요청해봤다**
(이전 8주는 이 백로그 문서에만 적었을 뿐 실제로 환경 변경을 요청한 적이 없었다).
결과: "nobody is present on this routine run" — 스케줄 실행에는 승인자가 없어 자동
거부됨. 즉 **이 요청은 "Run now"로 사람이 직접 띄운 세션에서만 승인받을 수 있다.**
스케줄 자동 실행으로는 영구히 뚫을 수 없는 구조적 한계다.

이월 과제(wrestle-ai/shiftnex/lunair)도 이번에도 손대지 않았다 — wrestle-ai·lunair는
이미 `merged`, shiftnex는 스코프 fail 확정(팀 11명)이고, 재검증하려면 바로 이 차단된
1차 출처 경로가 필요해서 이번에도 수단이 없었다. 신규 후보 0건.

**9주 연속 100% 차단, 8주 연속 완전 동일 재현** (09-14~11-09, 도메인·에러 코드 불변).
**다음 조치 제안: 사람이 "Run now"로 이 스케줄을 한 번 직접 띄워서 환경 허용 승인
프롬프트에 응답하거나, claude.ai 환경 설정에서 `indiehackers.com`·`www.indiehackers.com`·
`starterstory.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·`trustmrr.com`를
허용 호스트로 직접 추가할 것. 그 전까지 이 스케줄은 매주 아무 결과 없이 자원만 쓴다 —
계속 돌릴지, 환경을 고칠지, 비활성화할지 결정이 필요하다.**

## 2026-11-02 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (8주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** 09-14부터 8회 연속 완전 동일 재현:
`curl`로 `www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
`trustmrr.com` 5개 도메인 각각 테스트 — 전부 `curl: (56) CONNECT tunnel failed,
response 403`. 에이전트 프록시도 5개 전부 `connect_rejected`(gateway 403,
"policy denial or upstream failure")로 응답. `ToolSearch`로 브라우저/playwright
계열 툴을 다시 찾아봤으나 이번 세션 종류에도 없음 — Stage 3.0이 전제하는
오케스트레이터 브라우저 수집 경로가 여전히 구조적으로 불가능하다. `WebSearch`는
정상 동작하나 `site:indiehackers.com` 필터가 안 먹고 서드랑 요약·통계 사이트
(bigideasdb.com 등)만 반환 — 창업자 1차 발화 없음.

이월 과제(wrestle-ai/shiftnex/lunair)도 이번에도 손대지 않았다 — wrestle-ai·lunair는
이미 `merged`, shiftnex는 스코프 fail 확정(팀 11명)이고, 재검증하려면 바로 이 차단된
1차 출처 경로가 필요해서 이번에도 수단이 없었다. 신규 후보 0건.

**8주 연속 100% 차단, 7주 연속 완전 동일 재현** (09-14~11-02, 도메인·에러 코드 불변).
7주째 같은 알림을 보냈는데도 네트워크 설정이 바뀌지 않았다. 이 스케줄은 지금 상태로는
매주 아무 결과 없이 자원만 쓰고 있다 — 사용자에게 다시 한번 명확히 알린다
(환경 네트워크 정책을 Indie Hackers/Starter Story/x.com/disquiet.io/TrustMRR 허용으로
바꾸거나, 고치지 않을 거면 이 스케줄을 비활성화할 것).

## 2026-10-26 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (7주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** 09-14부터 7회 연속 완전 동일 재현:
`curl`로 `www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
`trustmrr.com` 5개 도메인 각각 테스트 — 전부 `CONNECT tunnel failed, response 403`.
에이전트 프록시 `recentRelayFailures`에도 5개 전부 `connect_rejected`(gateway 403,
"policy denial or upstream failure")로 동일 타임스탬프(`2026-10-26T00:09:04.0xx`) 기록.
`WebFetch`로 `www.indiehackers.com/tech`를 열면 `ENOTFOUND` (지난 3주와 동일 증상).
`WebSearch`는 이번에도 정상 동작하나 `site:indiehackers.com` 필터가 먹지 않고
서드파티 요약·통계 사이트(bigideasdb.com 등)·블로그만 반환됨 — 창업자 1차 발화는
하나도 없음. `ToolSearch`로 브라우저/playwright 계열 툴을 다시 찾아봤으나 이번
세션 종류에도 없음 — Stage 3.0이 전제하는 오케스트레이터 브라우저 수집 경로가
여전히 구조적으로 불가능하다.

이월 과제(wrestle-ai/shiftnex/lunair)는 이번에도 손대지 않았다 — wrestle-ai·lunair는
이미 `merged`, shiftnex는 스코프 fail 확정이고, 어느 쪽이든 1차 출처 접근이 이번에도
불가능해 재검증 수단이 없었다. 신규 후보 0건.

**7주 연속 100% 차단, 6주 연속 완전 동일 재현.** 09-07(부분 우회) → 09-14 → 09-21 →
09-28 → 10-05 → 10-12 → 10-19 → 10-26(전부 전면 차단, 도메인·에러 코드 거의 불변). 이
스케줄의 네트워크 egress 정책이 연구 소스 도메인을 구조적으로 막고 있고, 지난 6주
동일 알림을 보냈는데도 설정이 바뀌지 않았다. 이번엔 알림에 "설정을 바꾸거나, 바꾸지
않을 거면 이 스케줄을 일시정지해 매주 반복 알림을 끄라"는 제안을 덧붙여 보고한다.

## 2026-10-19 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (6주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** 09-14부터 6회 연속 완전 동일 재현:
`curl`로 `www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·
`trustmrr.com` 5개 도메인 각각 테스트 — 전부 `CONNECT tunnel failed, response 403`.
에이전트 프록시 `recentRelayFailures`에도 5개 전부 `connect_rejected`(gateway 403,
"policy denial or upstream failure")로 동일 타임스탬프(`2026-10-19T00:14:1x`) 기록.
`WebFetch`로 `www.indiehackers.com/tech`를 열면 `ENOTFOUND` (10-12와 동일 증상).
`WebSearch`는 이번에도 정상 동작하나 `site:indiehackers.com` 필터가 먹지 않고
서드파티 요약·통계 사이트(bigideasdb.com, questera.ai 등)만 반환됨 — 창업자 1차
발화는 하나도 없음. `ToolSearch`로 브라우저/playwright 계열 툴을 다시 찾아봤으나
이번 세션 종류에도 없음 — Stage 3.0이 전제하는 오케스트레이터 브라우저 수집 경로가
여전히 구조적으로 불가능하다.

이월 과제(wrestle-ai/shiftnex/lunair)는 이번에도 손대지 않았다 — wrestle-ai·lunair는
이미 `merged`, shiftnex는 스코프 fail 확정이고, 어느 쪽이든 1차 출처 접근이 이번에도
불가능해 재검증 수단이 없었다. 신규 후보 0건.

**6주 연속 100% 차단, 5주 연속 완전 동일 재현.** 09-07(부분 우회) → 09-14 → 09-21 →
09-28 → 10-05 → 10-12 → 10-19(전부 전면 차단, 도메인·에러 코드 거의 불변). 이 스케줄의
네트워크 egress 정책이 연구 소스 도메인을 구조적으로 막고 있다 — 사용자가 환경 설정의
Network access(클라우드 환경 메뉴 → Edit, Custom allowed domains에 위 도메인 추가 또는
더 넓은 접근 레벨로 변경, https://code.claude.com/docs/en/cloud-environments#network-access)를
직접 바꾸지 않으면 이 스케줄은 계속 공전한다. 알림으로 다시 보고함.

## 2026-10-12 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (5주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** 09-14부터 5회 연속 완전 동일 재현:
`WebFetch`로 `www.indiehackers.com`을 열면 `ENOTFOUND`(이번엔 EGRESS_BLOCKED 대신
DNS 실패 메시지로 바뀌었으나 결과는 동일한 전면 차단). `curl`로
`www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·`trustmrr.com`
5개 도메인 각각 테스트 — 전부 `CONNECT tunnel failed, response 403`. 에이전트 프록시
`recentRelayFailures`에도 5개 전부 `connect_rejected`(gateway 403, organization
policy 추정)로 동일 타임스탬프(`2026-10-12T00:14:1x`) 기록. `WebSearch`는 이번에도
정상 동작(`"vibe coded" site:indiehackers.com MRR 2026` 테스트 쿼리 — `site:` 필터가
먹지 않고 다른 도메인 결과가 섞여 반환됨, indiehackers.com 결과는 1건뿐이고 매출
수치 없음). `ToolSearch`로 브라우저/playwright 계열 툴을 다시 찾아봤으나 이번
세션 종류에도 없음 — Stage 3.0이 전제하는 오케스트레이터 브라우저 수집 경로가
여전히 구조적으로 불가능하다.

이월 과제(wrestle-ai/shiftnex/lunair 1차 출처 역추적)는 손대지 않았다 — wrestle-ai·
lunair는 이미 `merged`, shiftnex는 스코프 fail 확정으로 재작업 대상이 아니고, 어느
쪽이든 1차 출처 접근 자체가 이번에도 불가능해 재검증을 시도할 수단이 없었다.
신규 후보 0건.

**5주 연속 100% 차단, 4주 연속 완전 동일 재현(도메인·에러 코드 거의 불변 — 이번에
`EGRESS_BLOCKED` 문구가 `ENOTFOUND`로 바뀐 것만 차이).** 09-07(부분 우회) → 09-14 →
09-21 → 09-28 → 10-05 → 10-12(전부 전면 차단). 이 스케줄의 네트워크 egress 정책이
연구 소스 도메인을 구조적으로 막고 있고, **매주 재확인은 더 이상 새로운 정보를 주지
않는다** — 이번 주에도 다시 확인한 것은 직전 실행과 환경이 바뀌었을 가능성을
배제하기 위함이었다(바뀌지 않았음을 확인). 환경 설정의 Network access(클라우드 환경
메뉴 → Edit, Custom allowed domains에 위 도메인 추가 또는 더 넓은 접근 레벨로 변경,
https://code.claude.com/docs/en/cloud-environments#network-access)를 사용자가 직접
바꿔야 풀리는 문제라 알림으로 다시 보고함.

## 2026-10-05 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (4주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** 09-14·09-21·09-28과 완전히 동일한 증상
4회차 재현: `WebFetch`로 `www.indiehackers.com`을 열면 `EGRESS_BLOCKED`. 직접 `curl`로
`www.indiehackers.com`·`www.starterstory.com`·`x.com`·`disquiet.io`·`trustmrr.com`
5개 도메인을 각각 테스트 — 전부 `CONNECT tunnel failed, response 403`, 에이전트 프록시
`recentRelayFailures`에도 5개 전부 `connect_rejected — organization policy`로 동일
타임스탬프 기록. `WebSearch`는 이번에도 정상 동작(테스트 쿼리 1건 확인, 결과는 리드
발견 신호로만 쓸 수 있고 출처로 쓸 수 없음 — SKILL.md 원칙). `ToolSearch`로 브라우저/
playwright 계열 툴을 다시 찾아봤으나 이번 세션 종류에도 없음 — Stage 3.0이 전제하는
오케스트레이터 브라우저 수집 경로가 여전히 구조적으로 불가능하다.

이월 과제(wrestle-ai/shiftnex/lunair 1차 출처 역추적)는 손대지 않았다 — wrestle-ai·
lunair는 이미 `merged`(09-28 확인 그대로), shiftnex는 스코프 fail 확정으로 재작업
대상이 아니다. 신규 후보 0건.

**4주 연속 100% 차단, 3주 연속 완전 동일 재현(도메인·에러 코드 불변).** 09-07(부분
우회) → 09-14 → 09-21 → 09-28 → 10-05(전부 전면 차단, 매번 같은 5개 도메인 같은
에러). 이 스케줄(정기 리서치 트리거로 자동 실행되는 세션 종류)의 네트워크 egress
정책이 연구 소스 도메인을 구조적으로 막고 있다 — 매 실행 재확인은 더 이상 새로운
정보를 주지 않는다. 환경 설정의 Network access(클라우드 환경 메뉴 → Edit, Custom
allowed domains에 위 도메인 추가 또는 더 넓은 접근 레벨로 변경,
https://code.claude.com/docs/en/cloud-environments#network-access)를 사용자가 직접
바꿔야 풀리는 문제라 알림으로 보고함 — 다음 실행도 같은 정책이면 또 빈손일 것이다.

## 2026-09-28 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (3주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** 09-14·09-21과 동일한 증상 재현: `WebFetch`로
`www.indiehackers.com`, `www.starterstory.com`, `x.com`, `disquiet.io`를 각각 열어봤고
전부 `EGRESS_BLOCKED`. 직접 `curl`도 `indiehackers.com`·`starterstory.com`·`x.com`·
`disquiet.io`·`trustmrr.com` 5개 도메인 전부 `CONNECT tunnel failed, response 403`
(에이전트 프록시 `recentRelayFailures`에 `connect_rejected — organization policy`로
동일 시각 기록). `WebSearch`는 정상 동작(테스트 쿼리 1건 확인). `ToolSearch`로 브라우저/
playwright 계열 툴을 찾아봤으나 이 세션 종류에는 없음 — SKILL.md Stage 3.0이 전제하는
"오케스트레이터가 브라우저로 1차 출처 직접 수집" 경로가 이번에도 구조적으로 불가능했다.

이월 후보 재확인: `wrestle-ai`·`lunair`는 candidates 상태가 여전히 `merged`(이번 실행
프롬프트가 이 둘을 "rejected"로 지칭한 건 오기 — 실제로는 2026-08-10/08-13에 이미
반영됐다), `shiftnex`는 `rejected` 유지 — 기각 사유가 "원문 발화 미확보"가 아니라
**스코프 fail**(팀 약 11명, 회사 공식 About 명단으로 확정된 사실관계라 원문 발화를
추가로 찾아도 뒤집히지 않음)이라 1차 출처 역추적 대상이 아님. 09-14 판단 그대로 유효.

**3주 연속 100% 차단, 2주 연속 완전 동일 재현.** 09-07(부분 우회) → 09-14(전면 차단) →
09-21(전면 차단) → 09-28(전면 차단, 도메인·에러 유형 완전 동일). 이 스케줄(정기 리서치
트리거로 자동 실행되는 세션)의 네트워크 egress 정책을 바꾸지 않는 한 매 실행이 빈손으로
끝나는 구조적 문제다. 환경의 Network access 설정(세션 타이틀바의 클라우드 환경 메뉴 →
Edit)에서 접근 범위를 넓히거나 위 도메인들을 허용 목록에 추가해야 한다 — 사용자 판단 필요,
별도 알림으로 보고함.

## 2026-09-21 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가 (2주 연속)

**이번 실행도 후보 큐를 건드리지 않았다.** 2026-09-14와 동일한 증상을 재확인했다:
`indiehackers.com`, `starterstory.com`, `x.com`에 대해 `WebFetch`와 직접 `curl` 양쪽 모두
게이트웨이 `403 connect_rejected`(egress 프록시 `organization policy` 거부)를 받았다.
`curl -sS $PROXY/__agentproxy/status`의 `recentRelayFailures`에도 세 도메인 전부가
같은 타임스탬프로 기록됐다 — 일시적 네트워크 오류가 아니라 **이 세션 종류(스케줄
자동 실행)에 적용되는 egress 정책 자체가 연구 소스 도메인을 막고 있다**는 뜻이다.
`WebSearch`는 정상 동작했다(테스트 쿼리 1건 확인).

Stage 3.0 사전 수집에 필요한 playwright 브라우저 툴도 이 환경의 사용 가능 툴 목록에
없었다(`ToolSearch`로 확인) — 애초에 SKILL.md가 전제하는 "오케스트레이터가 브라우저로
1차 출처를 직접 수집" 경로 자체가 이 세션 종류에서는 불가능하다.

파이프라인 핵심 원칙("검색 요약을 출처로 쓰지 마라" — caret 10배 오류, artmvstd 화자
오귀속 등 §RESEARCH_PIPELINE.md 실증)에 따라 WebSearch 요약만으로 Stage 2/3을 강행하지
않았다. 신규 후보 0건, 이월 후보(wrestle-ai/lunair 이미 merged, shiftnex 스코프 fail
확정) 재작업 불필요 재확인 — 09-14 판단 그대로 유효.

**2주 연속 100% 차단.** 09-07(부분 우회 가능) → 09-14(전면 차단) → 09-21(전면 차단,
동일 재현). 네트워크 정책을 바꾸지 않는 한 이 스케줄 실행은 구조적으로 매번 빈손이다.
사용자 판단이 필요한 사안으로 별도 보고함.

## 2026-09-14 정기 리서치 — 세션 전체 네트워크 정책으로 Stage 2/3 진행 불가

**이번 실행은 후보 큐를 건드리지 않았다.** 이유: 이 세션의 네트워크 egress 정책이
`WebFetch`·직접 `curl` 양쪽에서 **연구 소스 도메인 전부를 게이트웨이 403으로 차단**했다
(`indiehackers.com`, `x.com`, `disquiet.io`, `starterstory.com`, `lovable.dev`,
`trustmrr.com`, `note.com`, `producthunt.com`, `dev.to`, `medium.com`, `web.archive.org`,
`r.jina.ai` 전부 `EGRESS_BLOCKED`/`403`). 허용된 건 `github.com`류 개발 인프라 도메인과
`WebSearch`뿐이었다 — 2026-09-07 실행이 기록한 것과 같은 유형이지만 이번엔 **한 도메인도
안 열렸다**(그때는 WebSearch로 우회해 잠정 판정이라도 냈다).

이 파이프라인은 "검색 요약을 출처로 쓰지 마라"가 핵심 원칙이다(§RESEARCH_PIPELINE.md
"요약 fetch가 숫자를 바꾼다" — caret 10배 오류, artmvstd 화자 오귀속 등 실증 다수).
WebFetch/브라우저 없이 WebSearch 요약만으로 Stage 3 검증을 강행하면 정확히 그 실패
패턴을 재현하는 것이므로, **이번 실행은 신규 후보를 verified/rejected로 올리지 않았다.**
대신 아래는 WebSearch만으로 훑은 결과이며 전부 "발견 신호"일 뿐 출처 확인 안 됨:

- David Attias 앱 포트폴리오, Jason Zook(Solo Content Studio) — 둘 다 기존 백로그(아래)에
  이미 있던 리드. 이번 검색도 같은 정보 이상은 못 얻음(원문 미열람 그대로)
- JP 개인 블로그 수익보고 시계열 직접 순회 — 여전히 미실행(브라우저/WebFetch 필요, 이번도 차단)
- ES/PT/KR 신규 쿼리 — 마케팅 리스티클(`aibusiness.vc` "Marcus $18K MRR" 류 익명 합성
  사례 등)만 걸림. 1차 출처 아님, 후보화 안 함
- 이월 과제(carryover) 확인: `wrestle-ai`·`lunair`는 **이미 merged**(2026-08-10),
  `shiftnex`는 기각 사유가 원문 발화 미확보가 아니라 **스코프 fail(팀 약 11명, 회사 공식
  About 명단으로 확정)**이라 원문을 추가로 찾아도 뒤집히지 않음 — 재작업 불필요로 판단하고
  건드리지 않았다

**다음 실행 권장:** 이 저장소 세션의 네트워크 정책을 연구 소스 도메인이 열리는 환경으로
바꾸거나(예: 대화형 세션·다른 egress 정책의 환경), 최소한 WebFetch가 `indiehackers.com`
하나라도 뚫리는 세션에서 재시도할 것. 그 전까지는 정기 스케줄 실행이 매번 빈손이 된다.

## 현재 백로그 (2026-09-07 정기 리서치 — weak 신호, 다음 실행 우선 판독)

이번 실행에서 Stage 2로 승격한 5건(payout-connor-burd, profit-pulse-jack, post-bridge-jack-friks,
gift-my-book-yoav-hornung, liu-xiaopai-portfolio)은 이미 후보 파일로 존재. 아래는 `weak: true`로
표시됐거나 수익화 근거가 약해 이번엔 후보화하지 않은 리드들.

### 이번 세션 최대 발견 — 환경 제약
**WebFetch가 이 세션 내내 거의 모든 도메인(indiehackers.com, x.com, starterstory.com,
disquiet.io, threads.com, gpters.org, linkedin.com 등)에서 `EGRESS_BLOCKED`였다.**
이건 x.com 특유의 402와 다른, 세션 전반의 프록시 차단이었다 — WebSearch로 우회했지만
raw HTML 직접 대조가 거의 불가능해 다수 판정이 "잠정(fetch_requests 있음)"으로 남았다.
**다음 실행이 브라우저/WebFetch 접근이 정상인 세션이라면 이번 회차의 fetch_requests부터
처리할 가치가 크다** — 특히 payout-connor-burd(수치), post-bridge-jack-friks(존재 확정),
liu-xiaopai-portfolio(재심 가능성 높음, 아래 참조).

### EN — 강한 신호였으나 이번엔 후보화 안 함 (다음 우선)
| 리드 | 창업자 | 신호 | 비고 |
|---|---|---|---|
| David Attias 앱 포트폴리오 | David Attias | 월 $10K, Figma MCP+Cursor+Firebase 구체적 도구 체인 | IH 글, 개별 앱명 미확인 — 다음 실행에서 Stage 2 승격 검토 |
| Solo Content Studio | Jason Zook (@jasondoesstuff) | MRR $1,907→코호트 $13K, Lovable→Claude Code Opus 전환 서술 | x.com 원문 미확인 |

### EN — weak (수익화 근거 약함/도구 미확인, 추적용만)
Northstone(덴마크 AI 회계, $2.8K MRR), WhatsScale($0 MRR), Angel Match/Rashid Khasanov(포트폴리오
$42K MRR, 도구 미확인), Sequenzy+BlogToPin/Nic Polotnianko($16K MRR, 도구 미확인), Max Artemov
30-앱 포트폴리오($22K/mo, 도구 미확인), AI Flow Chat/Starpop($20K MRR 합산, 도구 미확인),
35개 마이크로 SaaS/@ridark_eth($77K/월, 익명 핸들·미검증), Gramms(Claude, 수익화 전),
Inithouse/Jakub(Lovable 주력, 14개 SaaS, 매출 미확인), Quiqlog.com(Claude Code+Cursor, 수익화 전),
VoxDuru Media/Berk Eryaprak(Cursor, 매출 수치 없음), Pashu E-Chaara(Bolt.new, $3.7K/mo, 창업자
실명 미상), HERD(Cursor, 비영리 성격), WP Linker/Tatsuya Mizuno(Claude AI, 매출 소액),
RizzGPT/Umax(Blake Anderson·Zach Yadegari — cal-ai와 동일 클러스터, 도구 불명확, 중복 위험).

### KR — weak
심심이 사내 AI 캐릭터챗(김윤하+WOO, MRR 1억+ 주장이나 인트라프레너십에 가까워 스코프 불확실,
도구 미확인), 후디 hoodi_ux Claude 앱(Threads, "월천만원", threads.com 차단으로 미확인),
Vooster.ai/최수민(바이브코딩 도구 자체를 만든 창업자 — 도구 사용자가 아니라 도구 제작자,
매출 미확인), 릴리스AI(Lilys AI, 이미 투자 유치해 성장, AI 코딩 도구 사용 여부 불명 — 참고: 기존
cases.json의 `relic-ai`와 동일 실체인지 대조 필요, 이름이 유사해 혼동 주의).

### 미개척 층 재확인
- **중국어권: 첫 실행 완료(liu-xiaopai-portfolio, 실존 확정·rejected — 매출 수치 재조사 필요).**
  다음 실행에서 위 fetch_requests 3건 처리 시 재심 유력. 추가로 CNY 환산 레이트가
  CLAUDE.md에 아직 없음 — 재심 전 레이트 정의 논의 필요
- 스페인어권, 포르투갈어권: 여전히 0건
- 일본어권: 이번 실행에서도 재시도 안 함(KR 에이전트가 부수적으로 살짝 건드림) — 개인
  블로그·note 정기 수익보고 시계열 직접 순회 여전히 미실행

`indiehackers.com/tech` 피드 2026-06-27 ~ 2026-08-11 구간(20건)은 **전부 판독 완료**
(2026-08-12). 처리 결과는 아래 참조.

## 처리 완료 — indiehackers.com/tech 피드 1페이지 (2026-08-12)

피드 20건 = 재포획 3건 + 신규 17건. 신규 17건의 처분:

### 후보 적재 (pending_verification, 12건)

| id | 창업자 | 수치 | 도구 근거 |
|---|---|---|---|
| `faceless-video` | Jacob Seeger | 월 $83K / 10개월 ARR $1M | Bubble 노코드 (my-askai 선례) |
| `thirstysprout` | David Stepania | 월 $208K+ / 연 $2.5M+ | Claude·Claude Code 명시 (팀 규모 쟁점) |
| `ninjapear` | Steven Goh | 월 $15K | **Claude Code 명시** — 2주 제작 |
| `erik-aronesty-portfolio` | Erik Aronesty | 월 약 $15K | 스택에 Codex·Claude (용도 구분 필요) |
| `sergiu-chiriac-portfolio` | Sergiu Chiriac | 월 $10K+ / 최고 $15.7K | AI 코딩 사용 긍정 발화, 도구명 없음 |
| `rightblogger` | Ryan Robinson | ARR $350K / MRR $29K | 없음 (borderline) |
| `ai-toolbox` | Adi Leviim 외 1 | 월 $10K+ | 없음 (borderline) |
| `klipy` | Jung Hong Kim | 월 $10K+ | 없음 (borderline) |
| `bazzly` | Filip Panoski | 월 $7.5K | AI 활용 긍정 발화, 도구명 없음 |
| `ramsri-portfolio` | Ramsri Goutham Golla | 월 $6~7K | **Claude Code 명시** (단 제품은 도구 이전 제작) |
| `jonathan-geiger-portfolio` | Jonathan Geiger | MRR $6.4K | "Claude is my team, from writing code…" |
| `jobric` | Erik Chavez | MRR $3.3K | 없음 (borderline) |
| `leadverse` | Jakub Mužík | MRR $3.3K | 없음 (borderline) |

### 스코프 기각 (rejected, 4건)

| id | 창업자 | 기각 사유 |
|---|---|---|
| `pckgr` | Thomas Mahony | **본인 명시적 부정** — "This was before AI tools like Claude Code and Cursor were available" |
| `superpower-chatgpt` | Saeed Ezzati | 2022년 말 제작 (스코프 창 이전) + 도구 언급 없음 |
| `laravel-shift` | Jason McCreary | 2015-12-23 창업 — 7년 이상 앞섬 |
| `savvycal` | Derrick Reimer | 2020년 창업 + 도구 언급 없음 |

### 재포획 (기존 항목, 3건)
`lancer`(Ivan Nedelkovski) / `appalchemy`(Diego Roshardt) / `zigpoll`(Jason Zigelbaum, 기각됨)

## 다음에 열 것

- **IH 피드 "Load More"** — 2026-06-27 이전 구간은 아직 안 훑었다. 같은 방식이 그대로 통한다
- 중국어권 (0건), 스페인어권 (0건), 포르투갈어권 (0건)
- 일본어권은 1회 실행했으나 검색 경로가 막힘 — 개인 블로그 정기 수익보고 시계열
  직접 순회로 재시도할 것 (RESEARCH_PIPELINE.md JP 층 실측 참조)

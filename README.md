# FolderStore

Roblox DataStore를 편하게 쓰는 데이터 저장 모듈(FolderStore)과, 게임 안에서 데이터를 보고 고치는 관리자 패널(FolderPanel)입니다. 안내 문구와 오류 메시지는 한국어입니다.

Copyright 2026 F8LDR Folder · Apache License 2.0

## FolderStore

- 세션 잠금, 3분 자동 저장, 퇴장·서버 종료 시 저장
- 값 규칙(최소값, 정수, 한 번에 늘어나는 한도)과 순위표 자동 연결
- 클라이언트에서 값을 읽고 변화를 감지하는 FolderClient
- 개발자 상품 지급 기록으로 같은 구매의 중복 지급 방지
- Spend, Increment, 유저 사이의 Transaction
- 접속하지 않은 유저의 데이터 수정과 메시지 보내기
- 시간 단위 이전 버전 확인·복구, 복구 취소
- 기존 DataStore, ProfileStore 데이터를 처음 접속할 때 옮겨 오기
- 전체 저장: `playerData:Save()`, `FolderStore.Save()`

## FolderPanel

- 채팅 명령어 27개(한국어 이름 지원). 대상은 me, all, others, random, 닉네임, UserId, 접속하지 않은 유저
- 데이터 탭: 유저 데이터 조회와 수정
- 버전 탭: 이전 버전 보기와 복구, 복구 취소
- 백업 탭: 전체 백업, 전체 복구, 삭제
- 로그 탭: 성공한 명령 기록, 디스코드 웹훅(선택)
- 위험한 명령은 "진짜 하시겠습니까?" 확인 창
- Tab·Enter 자동완성, 모바일 지원
- 등급 4단계(모더레이터, 관리자, 총관리자, 소유자)와 등급별 명령어 설정
- 모든 설정은 FolderPanel 안 Settings 한 곳에서 변경

## 설치

1. `FolderStore.rbxm`을 받아 Studio의 `ServerStorage`에서 오른쪽 클릭 → Insert from File로 넣습니다.
2. `ServerScriptService에 넣기` 안의 `FolderStore`와 `FolderPanel`을 `ServerScriptService`로 옮깁니다.
3. `ReplicatedStorage에 넣기` 안의 `FolderClient`를 `ReplicatedStorage`로 옮깁니다.
4. `FolderPanel`(관리자 패널)은 옮기기만 하면 따로 코드 없이 자동으로 켜집니다. 게임을 만든 사람이 소유자입니다. 다른 사람에게 등급을 주려면 `FolderPanel.Settings`에 UserId를 적습니다.
5. 서버 스크립트에서 저장소를 만듭니다. 패널은 처음 만든 저장소에 자동으로 연결됩니다.

```lua
local ServerScriptService = game:GetService("ServerScriptService")

local FolderStore = require(ServerScriptService.FolderStore)

local playerData = FolderStore.new("PlayerData", {
	Currency = { Coins = 0 },
}, {
	studio = "Test",
	leaderstats = {
		["코인"] = "Currency.Coins",
	},
})
```

6. Studio에서 테스트하려면 게임 설정의 **Studio의 API 서비스 접근 허용**을 켭니다.

자세한 사용법과 오류 코드는 [사용법.md](사용법.md)에 있습니다. `LeaderboardExample`은 예제이니 필요 없으면 지워도 됩니다.

## 알아둘 점

- 밴과 내보내기 명령은 Studio에서도 실제로 실행됩니다.
- 이전 버전 복구는 유저가 나간 상태에서만 되고, Roblox가 이전 버전을 1시간 단위로만 남깁니다.
- 다른 서버에 접속 중인 유저의 변경은 그 서버가 저장할 때 적용됩니다.
- 디스코드 웹훅은 Discord가 Roblox의 요청을 막으면 중계 주소가 필요할 수 있습니다.
- 여러 서버 동작, 웹훅 전송, 큰 게임에서의 전체 백업은 직접 확인하지 못했습니다. 먼저 테스트 서버에서 확인한 뒤 사용해 주세요.

## 라이선스

Apache License 2.0, Copyright 2026 F8LDR Folder

자유롭게 쓰고 고칠 수 있으며, 다시 배포할 때는 라이선스와 작자 표시를 남겨 주세요. 전문은 `LICENSE`에 있습니다.

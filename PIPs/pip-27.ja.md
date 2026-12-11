---
pip: 27
title: Polygon PCE as a Bridged Representation of the New PCE
proposer: CHIBA Masahiro (@nihen)
status: Draft
type: Core
created: 2026-12-11
requires: [23, 26]
replaces: []
---

## PIP-27: Polygon PCE as a Bridged Representation of the New PCE（Polygon PCE を新PCEのブリッジ版にする）

> **ドラフトの未確定値。** `[TBD: ...]` の値は未決定である。Draft を抜ける前に値を埋め、この注記を削除しなければならない（MUST）。

### Abstract（概要）

この提案は、Ethereum の新PCE（PIP-23）を源泉とし、Polygon の既存PCEをそのブリッジ版にする。Polygon のアドレスは変えず、コミュニティトークンも移し替えない。Polygon で焼いたPCEと同量を Ethereum で発行し、Ethereum で焼いたPCEと同量を Polygon で発行する。ブリッジの発行量にはDAOが設定するレート制限を設ける。PIP-26 の追加発行と `closeDistribution()` は、ブリッジの初期化前に完了しなければならない（MUST）。本アップグレードで `distribute` を恒久無効化し、以後は両チェーンともブリッジだけが発行できる。

### Motivation（動機）

1. **2つのPCEに関係がない。** Polygon のPCE（`0xA4807a8C34353A5EA51aF073175950Cb6248dA7E`）では、コミュニティ・コミュニティトークン・ARIGATO CREATION が動いている。しかしその供給量は Ethereum のPCEと関係がない。PIP-23 はこれをテスト発行として扱い、ブリッジを別PIPに委ねた（PIP-23 Backwards Compatibility）。
2. **Polygon で生まれた価値が Ethereum に届かない。** 保有者が Polygon で得たPCEは、新PCEに移せない。ARIGATO CREATION で価値が増えたコミュニティトークンからPCEに戻した分も同様である。DAO投票と市場は新PCE側にある。
3. **Polygon の発行に制限がない。** Polygon PCE には owner 専用の `mint` と、`polygonChainManager` が呼べる `deposit` がある。2026-10-27 に、人為的な発行は塞ぐと決定した。Polygon PCE を1対1でブリッジすると、Polygon で不正に発行されたPCEが Ethereum の新PCEになる。これを塞ぐ必要がある（2026-10-27 打ち合わせ）。

### Specification（仕様）

"MUST"、"MUST NOT"、"SHOULD"、"MAY" は RFC 2119 に従って解釈する。

#### 1. 用語

- **新PCE**: Ethereum の `0x403F8367d6a00218C9d966DA65adC37e06a188D4`（PIP-23）。owner は Ethereum Timelock `0x208983f723245C765b4F9E57FAaB2633c9DDaC6B`。
- **Polygon PCE**: Polygon PoS の `0xA4807a8C34353A5EA51aF073175950Cb6248dA7E`。UUPS プロキシ（`PCEToken`）で、owner は Polygon Timelock `0x8B62168e92E47AACfD5ae01b2f29cf9EFDBdA3E7` である。Wormhole と `GovernanceReceiver` で中継された Ethereum のDAO決定を実行する。
- **ブリッジ**: 各チェーンで、チェーン間移動のためにPCEの発行と焼却を許されたコントラクト。第一候補は Wormhole Native Token Transfers（NTT）を両チェーンで burning mode で使う構成である。DAOは Polygon へのガバナンス中継に既に Wormhole を使っているためである。最終的な選択は、監査を経て可決された提案で確定する。
- **DAO**: Ethereum の Governor と Timelock。Polygon では `GovernanceReceiver` を通じて動く。

#### 2. トークンの変更

両トークンをアドレスを変えずにアップグレードする。残高・allowance・コミュニティトークンの登録・預け入れは変えない。両トークンは次のNTT互換ABIを実装しなければならない（MUST）。

```solidity
interface IBridgeablePCE {
    function initializeBridge(address manager) external;
    function mint(address to, uint256 amount) external;
    function burn(uint256 amount) external;

    function setMinter(address newMinter) external;
    function setBridgeLimits(uint128 mintLimit, uint128 burnLimit) external;
    function setPauser(address newPauser) external;
    function pauseBridge() external;

    function minter() external view returns (address);
    function pauser() external view returns (address);
    function BRIDGE_REFILL_PERIOD() external view returns (uint256);
    function bridgeLimits() external view returns (
        uint256 mintLimit, uint256 mintAvailable,
        uint256 burnLimit, uint256 burnAvailable
    );

    event NewMinter(address previousMinter, address newMinter);
    event BridgeLimitsChanged(uint128 mintLimit, uint128 burnLimit);
    event NewPauser(address previousPauser, address newPauser);
    event BridgePaused(address caller);

    error BridgeNotInitialized();
    error CallerNotMinter(address caller);
    error InvalidBridgeManager(address manager);
    error BridgeRateLimitExceeded(bool minting, uint256 requested, uint256 available);
    error ZeroBridgeAmount();
}
```

- `initializeBridge` は owner 専用の `reinitializer(2)` とし、`upgradeToAndCall` で原子的に呼ばなければならない（MUST）。両上限は `0`、初期 pauser はゼロアドレスである。
- 初期化前の `mint` と `burn` は `BridgeNotInitialized` で revert しなければならない（MUST）。初期化後の `mint` と `burn` は、ゼロでない `minter` からの直接呼び出しだけを受け付け、それ以外は `CallerNotMinter(msg.sender)` で revert しなければならない（MUST）。Polygon でも、ブリッジ認可には生の `msg.sender` を使い、`NativeMetaTransaction` の末尾アドレスや `_msgSender()` を使ってはならない（MUST NOT）。
- 利用者の送金では、Manager は利用者の allowance を使って `transferFrom(user, manager, amount)` を行い、その後 `burn(amount)` で自身の残高を焼却しなければならない（MUST）。トークンに `bridgeBurn(from, amount)` はない。
- ゼロ数量は `ZeroBridgeAmount` で revert しなければならない（MUST）。発行または焼却の利用可能枠を超える数量は、`BridgeRateLimitExceeded(minting, requested, available)` で revert しなければならない（MUST）。
- `setMinter`、`setBridgeLimits`、`setPauser` は owner（各チェーンのDAO Timelock）専用でなければならない（MUST）。ゼロでない Manager はトークン自身とは異なるコントラクトとし、`token()` が対象トークン、`mode() == 1`（burning）でなければならない（MUST）。ゼロを設定すると minter を失効する。ABI検査だけではコードや peer の安全性を証明しない。Manager は別途監査を受け、DAO所有としなければならない（MUST）。
- DAOは `setPauser` で停止専用ロールを任命・交代・失効する。ゼロは失効を表す。`pauseBridge()` は owner または pauser が呼び、**両方**の上限をゼロにする。pauser の認証には生の `msg.sender` を使わなければならない（MUST）。このロールには、発行・焼却・アップグレード・ロール変更・上限変更・再開の権限はない。再開できるのは `setBridgeLimits` を呼ぶ owner だけである。
- 新しい状態は ERC-7201 の名前空間付きストレージに置かなければならない（MUST）。各アップグレードは現行実装に対して OpenZeppelin upgrades validator を通らなければならない（MUST）。pauser の状態は、既存バケットの配置を変えず末尾に追加しなければならない（MUST）。
- 発行・焼却は、ゼロアドレスを送信元・送信先とする標準ERC-20の `Transfer` を発生させる。`BridgeMinted` と `BridgeBurned` は存在しない。監視では `NewMinter`、`BridgeLimitsChanged`、`NewPauser`、`BridgePaused` も追跡しなければならない（MUST）。

**レート制限。** 発行と焼却には独立したトークンバケットを設ける。数量は18桁PCEの最小単位で扱う。`BRIDGE_REFILL_PERIOD` は86,400秒で固定する。上限 `L` はバースト容量であり、24時間あたり `L` が直線的に回復する。**任意の24時間の累積量を `L` 以下に抑える方式ではない。** 満杯から時間 `t` に処理できる量は最大 `L + L × t / 24時間` であり、24時間では最大 `2L` になる。整数の切り捨てで実際の上限は減りうる。上限ゼロはその方向の停止を表し、回復も止まる。焼却で発行枠を戻してはならない（MUST NOT）。Manager交代、同値設定、上限引下げ、停止・再開でも未回復使用量を保持しなければならない（MUST）。上限変更時には旧レートで回復量を確定する。送信キュー取消時の返金も送信元の発行枠を使う。

**設定の整合。** 稼働中は両方向について、`source.burnLimit <= destination.mintLimit` と `source.burnLimit <= source.mintLimit` を満たさなければならない（MUST）。1回の転送量が着金・返金の上限を超えると、待つだけでは完了しない。停止を表すゼロ上限は該当する比較の例外とするが、送金可能と扱ってはならない（MUST NOT）。再開前には、予定する4つの正の上限、未完了転送、両チェーンの実設定を確認しなければならない（MUST）。NTT受信上限はトークンの発行上限以下にするべきである（SHOULD）。NTT送信設定とキュー処理も、トークンの焼却・返金上限と整合させなければならない（MUST）。これらは単一転送量の検査であり、その時点の利用可能枠や着金・返金の同時需要を保証しない。

#### 3. Polygon PCE：ほかの発行経路を塞ぐ

Polygon PCE のアップグレードでは、owner 専用の `mint(address,uint256)` を上記のブリッジ専用 `mint` に置き換えなければならない（MUST）。owner に直接の発行権限はない。

`deposit(address,bytes)`、`withdraw(uint256)`、`burnFrom(address,uint256)` は、常に `LegacyBridgeDisabled` で revert しなければならない（MUST）。ストレージの互換性のため `polygonChainManager` の値は保持するが、deposit の権限は失う。`burn(uint256)` はブリッジ専用とし、一般保有者による直接の焼却は認めない。

アップグレード後、Polygon PCE の総供給量を増やす手段は、登録したManagerが呼ぶ `mint` だけになる。コミュニティトークンとの間のPCEの出し入れ（`swapToLocalToken`、`swapFromLocalToken` とその派生）は既存のPCEを動かすだけであり、変更しない。

#### 4. 新PCE（Ethereum）

新PCEをアップグレードし、`IBridgeablePCE` を実装する。PIP-26を最後の人為的な追加発行とする2026-10-27の決定に従い、PIP-26の実行と `closeDistribution()` はブリッジ初期化前に完了しなければならない（MUST）。配布が開いていれば `initializeBridge` は `DistributionMustBeClosed` で revert する。本アップグレードは `distribute` を恒久無効化し、DAOからの呼び出しも常に `DistributionIsClosed` で revert させる。`mint` を呼べるのは登録したManagerだけである。`mint` と `burn` は ERC-5805 の投票チェックポイントを更新しなければならない（MUST）。投票、permit nonce、既存残高は保持する。

既存の Polygon 供給量を裏付けるための新PCEの一括発行は行わない。新PCEは、Polygon でPCEが焼かれたときだけ発行される。

#### 5. 移動の流れ

- **Polygon → Ethereum。** 保有者は Polygon のブリッジで `amount` を送る。ブリッジは Polygon PCE を `amount` 焼く。メッセージが証明されたあと、Ethereum のブリッジが新PCEの `mint(recipient, amount)` を呼ぶ。
- **Ethereum → Polygon。** ブリッジは Ethereum で新PCEを `amount` 焼き、Polygon PCE の `mint(recipient, amount)` を呼ぶ。
- 両トークンは18桁だが、NTTは転送量を最大**小数8桁**で表す。送金額は、トークンの `10^10 wei`（`0.00000001 PCE`）の正の整数倍でなければならない（MUST）。確認したNTT版は端数を含む送金を `TransferAmountHasDust` で拒否し、焼却を含む送信元トランザクション全体を revert する。UIは送信前の明示的な切り捨てを提供してよい（MAY）。その場合、未送信の端数は利用者のウォレットに残す。どちらの側も発行額を切り上げてはならない。[TrimmedAmount](https://github.com/wormhole-foundation/native-token-transfers/blob/5e56c0a0bfce0b3705cc2c1beaffca83dfec5341/evm/src/libraries/TrimmedAmount.sol) と [NttManager](https://github.com/wormhole-foundation/native-token-transfers/blob/5e56c0a0bfce0b3705cc2c1beaffca83dfec5341/evm/src/NttManager/NttManager.sol) を参照。
- レート制限で止まった移動は回収可能でなければならない（MUST）。送信元トークンの焼却失敗では送金全体を revert しなければならない（MUST）。送信元で焼却した後に宛先の `mint` が失敗した場合、宛先トランザクションはメッセージやキュー項目を消費せず revert し、再試行を可能にしなければならない（MUST）。送信元の処理を遡って revert することはできない。採用するNTT版でキューと送信取消時の返金を試験しなければならない（MUST）。返金も送信元の発行枠の回復を待つことがある。
- Polygon で得たPCEは、入手方法を問わずブリッジしてよい（MAY）。ARIGATO CREATION のあとにコミュニティトークンから戻したPCEも含む。

#### 6. パラメータ

すべてDAOが設定する。ロールと上限を変更できるのはDAOだけである。ただし、任命したトークンの pauser は `pauseBridge()` で両上限をゼロにすることだけができる。

| パラメータ | チェーン | 値 |
|---|---|---|
| ブリッジ実装 | 両方 | `[TBD: 監査済みWormhole NTTのリリース/commit、burning mode]` |
| `mintLimit`（Ethereum） | Ethereum | バースト容量 `[TBD]` PCE。24時間で同量回復 |
| `burnLimit`（Ethereum） | Ethereum | バースト容量 `[TBD]` PCE。24時間で同量回復 |
| `mintLimit`（Polygon） | Polygon | バースト容量 `[TBD]` PCE。24時間で同量回復 |
| `burnLimit`（Polygon） | Polygon | バースト容量 `[TBD]` PCE。24時間で同量回復 |
| トークンの回復期間 | 両方 | 86,400秒（固定） |
| ブリッジの送信・受信上限 | 両方 | `[TBD]`。トークン上限と送金精度に整合させる |
| トークンの pauser（停止専用） | 各チェーン | `[TBD: 指名したマルチシグのアドレス]`。有効化前に任命 |

#### 7. 実行

1. 配布を閉じる前にPIP-26の追加発行を実行しなければならない（MUST）。アップグレード後の実装とブリッジをデプロイ・検証し、`[TBD: 監査者]` の監査を受けなければならない（MUST）。ブリッジのDAO提案作成前に監査報告を公開する。提案準備時には、対象チェーンの実装ランタイムを、UUPSのimmutableを含めてレビュー済みビルド成果物と照合しなければならない（MUST）。今回のPolygon実装の `version()` は `1.0.19` でなければならない（MUST）。旧Polygonアップグレードスクリプトは、ブリッジproxyを `PCEToken` で上書きせず、拒否しなければならない（MUST）。
2. 設定用提案は、両チェーンを**発行・焼却上限ともゼロ**でアップグレードする。Ethereumでは `closeDistribution()` を先に実行し、その後 `upgradeToAndCall(..., initializeBridge(...))` を呼ぶ。PIP-26の完了後なら、同じローカルTimelockバッチ内で順に実行してよい。各チェーンにManagerとpauserを設定する。Polygonは既存の Sender → Wormhole → Receiver → Polygon Timelock 経路で実行する。1つのEthereum提案でも両チェーンの実行は原子的ではない。この提案でゼロを超える上限を有効にしてはならない（MUST NOT）。
3. **両チェーン**のオンチェーン状態で、実装、旧経路の封鎖、配布閉鎖、DAO所有者、Manager、pauser、相互peer、finality、トークン上限ゼロを確認する。Polygonの中継・Timelock実行が未完了または失敗なら、有効化を止めなければならない（MUST）。
4. 確認後にだけ、**別段階の有効化**を始める。予定する4つの上限を仕様2で検証する。まず両チェーンの焼却上限をゼロに保ったまま発行枠を有効にし、両側の受信設定をオンチェーンで確認する。その後、各DAO実行者でレビュー済みの焼却上限を有効にする。両側の検証完了まで利用者の送金を公開しない。有効化も非同期であるため、提案の可決やEthereum側の実行だけで準備完了と判断してはならない（MUST NOT）。以後の上限変更時と緊急停止後にも、上限と未完了転送を再確認する。

### Rationale（設計根拠）

- **アドレスを変えずにアップグレードし、トークンを移し替えない。** コミュニティトークンはPCEを預かっており、Polygon PCE に登録されている。トークンを置き換えると、すべての預け入れと登録を移す必要がある。アップグレードならアドレスと全状態を保てる。
- **Ethereum を源泉にする。** DAO投票と市場は新PCEを使い、PIP-23 で新PCEは既にDAOの管理下にある。
- **両側で burn & mint とし、ロックボックスを使わない。** Ethereum にロックボックスを置くと、Polygon の供給量を賄う新PCEを先に発行する必要がある。burn & mint では、Polygon PCE が消えたときだけ新PCEが生まれる。そのため、ブリッジによって両チェーンの合計は増えない。
- **一括の追加発行をしない。** 既存の Polygon 供給量は PIP-23 でテスト発行として扱われ、どの配布にも数えていない。保有者がブリッジしたときだけ、レート制限の範囲で新PCEになる。
- **発行にレート制限を設ける。** 1対1のブリッジでは、Polygon での不正発行、ブリッジの欠陥、偽造メッセージがそのまま新PCEの発行になる。バースト容量と継続的な回復が抑えるのは発行速度であり、累積損失ではない。24時間で最大 `2L` となることを含め、停止が効くまでの発行量から上限を決める。上限はDAOのパラメータなので、利用の増加に合わせて引き上げられる。
- **Wormhole NTT を第一候補にする。** DAOは Polygon のガバナンスで既に Wormhole Guardian を信頼している。NTT を使っても新たな信頼先は増えない。NTT は burning mode と、キュー付きのトークンバケット式レート制限を備える。他のブリッジは排除しない。監査と投票で決める。
- **人為的な発行を塞ぐ。** 2026-10-27の決定である。Polygonのowner発行を廃止する。Ethereumの `distribute` はPIP-26と配布閉鎖の完了後に恒久無効化する。これにより旧来の人為的な発行経路がブリッジ上限を迂回することを防ぐ。

### Backwards Compatibility（後方互換性）

- **Polygon PCE。** アドレス・残高・コミュニティトークン・スワップ・ARIGATO CREATION は変わらない。`mint` のセレクタは残るがManager専用になる。`burn` もManager専用になる。`deposit`、`withdraw`、`burnFrom` は常に revert する。これらに依存する既存連携は更新しなければならない（MUST）。旧 `polygonChainManager` の値が非ゼロでも権限は残らない。
- **新PCE。** `distribute` は恒久無効化する。`closeDistribution` の閉鎖状態を維持し、投票と `permit` は保持する。総供給量はManager専用の `mint` と `burn` で変わる。
- **PIP-23。** PIP-23 は Polygon PCE をテスト発行として扱った。この PIP は PIP-23 の配布を変えない。Polygon PCE はブリッジを通じてだけ、1対1で新PCEになる。`closeDistribution()`（PIP-23）が閉じるのは `distribute` だけであり、その後もブリッジの発行は続く。
- **追加発行（PIP-26、ドラフト）。** PIP-26は `distribute` で新PCEを発行する。本アップグレードと `closeDistribution()` より先に完了しなければならない（MUST）。したがって両提案の実行順序には依存関係がある。PIP-26で示す供給量では、ブリッジ由来の供給を別に扱うことを明記するべきである（SHOULD）。
- **ARIGATO CREATION の繰り越し（ドラフト、番号未割当）。** 繰り越しは、Polygon で生まれるコミュニティトークンの価値の量を変える。その価値が Ethereum に届く経路はこのブリッジだけなので、届く速さもブリッジのレート制限で抑えられる。
- **ガバナンス中継。** `GovernanceSender` と `GovernanceReceiver` は変えない。NTT は独自のコントラクトと emitter を使う。

### Test Cases（テストケース）

特記しない限り、トークンの4つの上限を `L` = 1,000,000 PCE とする。これは試験値であり、本番の提案値ではない。`mintAvailable` と `burnAvailable` は `bridgeLimits()` が返す。トークン単体試験では1 weiを使ってよいが、NTT統合試験では送金単位に揃えた数量を使わなければならない（MUST）。

1. 保有者が Polygon で 100 PCE を焼く。証明後、受取人の新PCE残高と `totalSupply()` はちょうど `100e18` 増える。Polygon の `totalSupply()` は `100e18` 減る。
2. 100 PCE を逆向きに移すと、両チェーンの総供給量は元に戻る。
3. 満杯の枠で `L` の移動は成功する。直後の `10^10 wei` の移動は枠を超え、失われずに失敗またはキュー待ちとなる。宛先トークンの revert 後も、メッセージ・キュー項目を再実行できなければならない（MUST）。
4. `L` を使って12時間後、`mintAvailable` は `L/2` になる。24時間後には `L` になる。最初のバーストと回復分で合計 `2L` を処理でき、`L` だけには制限されない。
5. Manager以外からの `mint` と `burn` は、ownerを含め `CallerNotMinter` で revert する。PolygonのメタトランザクションでManagerやpauserになりすませない。
6. Polygonの `deposit`、`withdraw`、`burnFrom` は、保存された旧managerやallowanceを持つ利用者を含め、全呼出者で revert する。登録Managerの上限内の `mint` と `burn` は成功する。
7. owner以外の `setMinter`、`setBridgeLimits`、`setPauser` は `OwnableUnauthorizedAccount` で revert する。ゼロでないManagerについて、トークン違い、モード違い、コードなし、トークン自身のアドレスを拒否する。
8. pauserまたはownerの `pauseBridge()` は両上限をゼロにし、以後の発行・焼却を拒否する。無関係なアカウントは停止できない。pauserは再開・上限引上げ・ロール変更・発行・焼却・アップグレードができない。交代・失効後の旧pauserには権限が残らない。
9. 配布閉鎖前のブリッジ初期化は原子的に失敗する。PIP-26と `closeDistribution()` の後なら初期化できる。`distribute` は常に失敗し、有効な上限内でのManager発行は成功する。
10. 自己委任済みの受取人は、Ethereumの `getVotes` がブリッジ量だけ増える。permit nonceと過去の投票チェックポイントはアップグレード後も残る。
11. Polygon のフォークで、コミュニティトークンへのPCE預け入れ、`swapToLocalToken`、`swapFromLocalToken`、ARIGATO CREATION の結果がアップグレード前後で一致する。
12. ブリッジが証明していない偽造メッセージでは、どちらのチェーンでも発行されない。トークン呼出用harnessだけでなく、採用した実NTT版でpeer・replay・キューを検証する。
13. 両方向で `10^10 wei` と `100e18` は同量が届く。`1 wei`、`10^10 - 1 wei`、`10^10 + 1 wei` は端数として拒否され、残高・供給・バケットは変わらない。UIで丸める場合は、単位に揃えた量だけを送信し、端数を未送信のまま残す。
14. 焼却で発行枠は回復しない。ロール交代、上限引下げ、同値設定、停止・再開でも使用量を保持する。停止期間は回復しない。送信取消の返金は発行枠を使い、枯渇時も再試行できる。
15. 提案準備では、別チェーン用・旧版・version違い・ランタイム不一致の実装を拒否する。旧アップグレード入口は、鍵の読み取りやbroadcast前にブリッジproxyを拒否する。
16. どちらの方向も、正の `burnLimit` が正の送信元・宛先発行上限を超えたら拒否する。ゼロによる緊急停止は認めるが準備完了と報告しない。再開前には4つの正の上限を確認する。
17. Polygonの設定実行を遅延・失敗させ、有効化が保留されることを確認する。有効化時は両側の発行枠を確認するまで両焼却上限をゼロに保ち、全検証が通るまで利用者の送金を有効にしない。

### Security Considerations（セキュリティ上の考慮事項）

- **Polygonでの不正発行。** ownerの発行権限と旧deposit権限の封鎖は、ブリッジのアップグレードに含めなければならない（MUST）。上限はバーストと回復を含め、停止が効くまでに許容できる最大発行量から決めなければならない（MUST）。
- **ブリッジの侵害。** 一定の発行上限 `L` について、満杯から時間 `t` に発行できる量の保守的な上限は `L + L × t / 24時間` となる。24時間なら最大 `2L`、6日なら最大 `7L` である。これは速度制限であり、累積供給上限ではない。ゼロアドレスを含む標準の `Transfer` を送信元の焼却・NTTメッセージIDと照合し、ロール・上限・停止の変更も監視する。DAOは有効化前にトークンの停止専用pauserを指名しなければならない（MUST）。停止時にDAO投票・Timelock・クロスチェーン中継を待たないためである。pauserは `pauseBridge()` で両方向を止めることだけができる。以前と同じ上限や、それより低い正の上限への再開も含め、**すべての再開**にはownerを要する。各チェーンを別々に停止し、両側の完了を確認する。発行停止は処理中の転送や返金も遅らせるため、再開時には枠とキューを確認する。
- **アップグレード権限。** DAOは両トークンをアップグレードでき、ブリッジを変更できる。信頼の前提は PIP-23 と同じである。
- **片側だけの設定。** 仕様7では、両側の設定完了後に別段階で有効化し、受信上限の確認後に送信上限を有効にする。1つの提案やEthereumの実行結果だけでは、Polygonの完了を証明しない。
- **投票権。** ブリッジしたPCEは Ethereum の投票権になる。既存の Polygon 供給分を含め、ブリッジ経由で投票権が増える速さもレート制限で抑えられる。
- **監査。** トークンのアップグレードとブリッジの設定は、DAO提案の前に監査を受けなければならない（MUST）。

### Notes（補足）

- **実装。** peacecoin-protocol/core のブランチ `feature/polygon-pce-bridge` の `PCETokenBridge`、`PCEMainnetTokenBridge`、`NTTBridgeControl`。coreの試験はトークン側と呼出順序用harnessを対象とする。実NTTのメッセージ・キュー・精度の統合試験は、デプロイ前に別途必要である。
- **根拠。** 2026-10-27 打ち合わせ（人為的な発行を塞ぐ。Polygon での不正発行から1対1ブリッジの保証を守る）。2026-11-18 打ち合わせ（Polygon PCE は新PCEの配布で考慮しない）。
- **スコープ外。** 上限の具体値（DAOに委ねる）、他チェーンへのブリッジ、Polygon の流動性、コミュニティトークンからPCEに戻す割合の上限。

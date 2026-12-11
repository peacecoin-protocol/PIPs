---
pip: 27
title: Polygon PCE as a Bridged Representation of the New PCE
proposer: CHIBA Masahiro (@nihen)
status: Draft
type: Core
created: 2026-12-11
requires: [23]
replaces: []
---

## PIP-27: Polygon PCE as a Bridged Representation of the New PCE（Polygon PCE を新PCEのブリッジ版にする）

> **ドラフトの未確定値。** `[TBD: ...]` の値は未決定である。Draft を抜ける前に値を埋め、この注記を削除しなければならない（MUST）。

### Abstract（概要）

この提案は、Ethereum の新PCE（PIP-23）を源泉とし、Polygon の既存PCEをそのブリッジ版にする。Polygon のアドレスは変えず、コミュニティトークンも移し替えない。Polygon で焼いたPCEと同量を Ethereum で発行し、Ethereum で焼いたPCEと同量を Polygon で発行する。ブリッジの発行量にはDAOが設定するレート制限を設ける。Polygon ではブリッジ以外の発行経路をすべて塞ぎ、Ethereum で発行できるのはブリッジと可決されたDAO提案だけとする。

### Motivation（動機）

1. **2つのPCEに関係がない。** Polygon のPCE（`0xA4807a8C34353A5EA51aF073175950Cb6248dA7E`）では、コミュニティ・コミュニティトークン・ARIGATO CREATION が動いている。しかしその供給量は Ethereum のPCEと関係がない。PIP-23 はこれをテスト発行として扱い、ブリッジを別PIPに委ねた（PIP-23 Backwards Compatibility）。
2. **Polygon で生まれた価値が Ethereum に届かない。** 保有者が Polygon で得たPCEは、新PCEに移せない。ARIGATO CREATION で価値が増えたコミュニティトークンからPCEに戻した分も同様である。DAO投票と市場は新PCE側にある。
3. **Polygon の発行に制限がない。** Polygon PCE には owner 専用の `mint` と、`polygonChainManager` が呼べる `deposit` がある。2026-10-27 に、人為的な発行は塞ぐと決定した。Polygon PCE を1対1でブリッジすると、Polygon で不正に発行されたPCEが Ethereum の新PCEになる。これを塞ぐ必要がある（2026-10-27 打ち合わせ）。

### Specification（仕様）

"MUST"、"MUST NOT"、"SHOULD"、"MAY" は RFC 2119 に従って解釈する。

#### 1. 用語

- **新PCE**: Ethereum の `0x403F8367d6a00218C9d966DA65adC37e06a188D4`（PIP-23）。owner は Ethereum Timelock `0x208983f723245C765b4F9E57FAaB2633c9DDaC6B`。
- **Polygon PCE**: Polygon PoS の `0xA4807a8C34353A5EA51aF073175950Cb6248dA7E`。UUPS プロキシ（`PCEToken`）で、owner は Polygon 上のDAO実行者である。DAO実行者は、Wormhole で中継された Ethereum のDAO決定を実行する（`GovernanceReceiver`）。
- **ブリッジ**: 各チェーンで、チェーン間移動のためにPCEの発行と焼却を許されたコントラクト。第一候補は Wormhole Native Token Transfers（NTT）を両チェーンで burning mode で使う構成である。DAOは Polygon へのガバナンス中継に既に Wormhole を使っているためである。最終的な選択は、監査を経て可決された提案で確定する。
- **DAO**: Ethereum の Governor と Timelock。Polygon では `GovernanceReceiver` を通じて動く。

#### 2. トークンの変更

両トークンをアドレスを変えずにアップグレードする。残高・allowance・コミュニティトークンの登録・預け入れは変えない。両トークンは次を実装しなければならない（MUST）。

```solidity
interface IBridgeablePCE {
    /// @notice Mints `amount` to `to`. Only the bridge. Subject to the mint rate limit.
    function bridgeMint(address to, uint256 amount) external;

    /// @notice Burns `amount` from `from`. Only the bridge, which MUST hold an allowance
    ///         from `from` or be `from`'s caller as defined by the bridge.
    function bridgeBurn(address from, uint256 amount) external;

    /// @notice Sets the bridge. onlyOwner (DAO).
    function setBridge(address newBridge) external;

    /// @notice Sets the mint rate limit. onlyOwner (DAO).
    function setMintLimit(uint256 limitPerWindow) external;

    function bridge() external view returns (address);
    function mintLimit() external view returns (uint256);
    /// @notice Amount the bridge can still mint now.
    function availableMint() external view returns (uint256);

    event BridgeSet(address indexed oldBridge, address indexed newBridge);
    event MintLimitSet(uint256 oldLimit, uint256 newLimit);
    event BridgeMinted(address indexed to, uint256 amount);
    event BridgeBurned(address indexed from, uint256 amount);

    error NotBridge();
    error MintLimitExceeded(uint256 requested, uint256 available);
}
```

- `bridgeMint` と `bridgeBurn` は、`msg.sender == bridge()` でなければ `NotBridge()` で revert しなければならない（MUST）。
- `bridgeMint` は、`amount > availableMint()` なら `MintLimitExceeded` で revert しなければならない（MUST）。
- `setBridge` と `setMintLimit` は onlyOwner でなければならない（MUST）。owner は各チェーンのDAOである。他のアカウントがこれらの権限を持ってはならない（MUST NOT）。
- 新しい状態は ERC-7201 の名前空間付きストレージに置かなければならない（MUST）。各アップグレードは、現行実装に対して OpenZeppelin upgrades validator を通らなければならない（MUST）。
- 選んだブリッジが別の関数名を要する場合（例: NTT の `mint(address,uint256)` と `burn(uint256)`）、トークンはその名前で公開してよい（MAY）。アクセス制御と制限は同じとする。

**レート制限。** 発行上限は `[TBD: WINDOW、例: 24時間]` のローリングウィンドウで管理する。`availableMint()` は、使った量からウィンドウの長さをかけて `mintLimit()` まで直線的に回復する（NTT のレートリミッタと同じ方式）。`mintLimit() == 0` でブリッジの発行は止まる。ブリッジ自体が受信側のレート制限を持つ場合は両方を適用し、どちらもDAOが設定する。

#### 3. Polygon PCE：ほかの発行経路を塞ぐ

Polygon PCE のアップグレードでは、次を削除するか、常に revert させなければならない（MUST）。

1. `mint(address,uint256)`（owner による人為的な発行）
2. `deposit(address,bytes)`（旧 `polygonChainManager` 経路）。`polygonChainManager` は消去しなければならない（MUST）。

アップグレード後、Polygon PCE の総供給量を増やす手段は `bridgeMint` だけになる。コミュニティトークンとの間のPCEの出し入れ（`swapToLocalToken`、`swapFromLocalToken` とその派生）は既存のPCEを動かすだけであり、変更しない。`withdraw(uint256)` は単純な焼却として残してよい（MAY）。

#### 4. 新PCE（Ethereum）

新PCEをアップグレードし、`IBridgeablePCE` を実装する。`distribute`（PIP-23）は残し、引き続き可決されたDAO提案を要する。この PIP 以降、新PCEを発行できるのは `distribute` と `bridgeMint` だけである。`bridgeMint` と `bridgeBurn` は、ほかの発行・焼却と同様に ERC-5805 の投票チェックポイントを更新しなければならない（MUST）。

既存の Polygon 供給量を裏付けるための新PCEの一括発行は行わない。新PCEは、Polygon でPCEが焼かれたときだけ発行される。

#### 5. 移動の流れ

- **Polygon → Ethereum。** 保有者は Polygon のブリッジで `amount` を送る。ブリッジは Polygon PCE を `amount` 焼く。メッセージが証明されたあと、Ethereum のブリッジが新PCEの `bridgeMint(recipient, amount)` を呼ぶ。
- **Ethereum → Polygon。** ブリッジは Ethereum で新PCEを `amount` 焼き、Polygon PCE の `bridgeMint(recipient, amount)` を呼ぶ。
- 量は最小単位で扱う。両トークンとも decimals は 18 であり、換算も端数も生じない。送り先の上限を超えた移動は失われてはならない（MUST NOT）。ブリッジがキューに入れるか、送り元で revert する。利用者はその移動を完了または回収できなければならない（MUST）。
- Polygon で得たPCEは、入手方法を問わずブリッジしてよい（MAY）。ARIGATO CREATION のあとにコミュニティトークンから戻したPCEも含む。

#### 6. パラメータ

すべてDAOが設定し、DAO提案でだけ変更する。

| パラメータ | チェーン | 値 |
|---|---|---|
| ブリッジ実装 | 両方 | `[TBD: Wormhole NTT、burning mode、監査後]` |
| `mintLimit`（Ethereum） | Ethereum | ウィンドウあたり `[TBD]` PCE |
| `mintLimit`（Polygon） | Polygon | ウィンドウあたり `[TBD]` PCE |
| ウィンドウ | 両方 | `[TBD]` |
| ブリッジの送信・受信上限 | 両方 | `[TBD]` |
| ブリッジの停止役（停止のみ、発行不可） | 両方 | `[TBD: なし、または指名したマルチシグ]` |

#### 7. 実行

1. アップグレード後の実装とブリッジのコントラクトをデプロイ・検証し、`[TBD: 監査者]` が監査する。監査報告は、DAO提案の作成前に公開しなければならない（MUST）。
2. Ethereum の1つのDAO提案で、(a) 新PCEをアップグレードしてブリッジと上限を設定し、(b) Wormhole のガバナンスメッセージを送って Polygon PCE をアップグレードし、仕様3の経路を塞ぎ、ブリッジと上限を設定する。
3. 両チェーンの設定が揃うまで、両チェーンの `mintLimit` は `0` でなければならない（MUST）。片側だけ設定された状態でブリッジ発行が起きないようにするためである。同じ提案で両側を設定する場合に限り、その提案で上限を引き上げてよい（MAY）。

### Rationale（設計根拠）

- **アドレスを変えずにアップグレードし、トークンを移し替えない。** コミュニティトークンはPCEを預かっており、Polygon PCE に登録されている。トークンを置き換えると、すべての預け入れと登録を移す必要がある。アップグレードならアドレスと全状態を保てる。
- **Ethereum を源泉にする。** DAO投票と市場は新PCEを使い、PIP-23 で新PCEは既にDAOの管理下にある。
- **両側で burn & mint とし、ロックボックスを使わない。** Ethereum にロックボックスを置くと、Polygon の供給量を賄う新PCEを先に発行する必要がある。burn & mint では、Polygon PCE が消えたときだけ新PCEが生まれる。そのため、ブリッジによって両チェーンの合計は増えない。
- **一括の追加発行をしない。** 既存の Polygon 供給量は PIP-23 でテスト発行として扱われ、どの配布にも数えていない。保有者がブリッジしたときだけ、レート制限の範囲で新PCEになる。
- **発行にレート制限を設ける。** 1対1のブリッジでは、Polygon での不正発行、ブリッジの欠陥、偽造メッセージがそのまま新PCEの発行になる。ウィンドウあたりの上限は損失を抑え、DAOが対応する時間を確保する。上限はDAOのパラメータなので、利用の増加に合わせて引き上げられる。
- **Wormhole NTT を第一候補にする。** DAOは Polygon のガバナンスで既に Wormhole Guardian を信頼している。NTT を使っても新たな信頼先は増えない。NTT は burning mode と、キュー付きのウィンドウ単位レート制限を備える。他のブリッジは排除しない。監査と投票で決める。
- **人為的な発行を塞ぐ。** 2026-10-27 の決定である。塞がなければ、Polygon での owner の発行に対する防御はレート制限だけになる。

### Backwards Compatibility（後方互換性）

- **Polygon PCE。** アドレス・残高・コミュニティトークン・スワップ・ARIGATO CREATION は変わらない。`mint` と `deposit` は使えなくなる。人為的な発行以外に、これらに依存する本番の処理はない。これらを呼ぶオフチェーンのツールは更新しなければならない（MUST）。
- **新PCE。** `distribute`、`closeDistribution`、投票、`permit` は変わらない。総供給量は `bridgeMint` と `bridgeBurn` でも変わるようになる。
- **PIP-23。** PIP-23 は Polygon PCE をテスト発行として扱った。この PIP は PIP-23 の配布を変えない。Polygon PCE はブリッジを通じてだけ、1対1で新PCEになる。`closeDistribution()`（PIP-23）が閉じるのは `distribute` だけであり、その後もブリッジの発行は続く。
- **追加発行（PIP-26、ドラフト）。** PIP-26 は `distribute` で新PCEを発行する。両者は独立している。PIP-26 で示す供給量では、ブリッジ由来の供給を別に扱うことを明記するべきである（SHOULD）。
- **ARIGATO CREATION の繰り越し（ドラフト、番号未割当）。** 繰り越しは、Polygon で生まれるコミュニティトークンの価値の量を変える。その価値が Ethereum に届く経路はこのブリッジだけなので、届く速さもブリッジのレート制限で抑えられる。
- **ガバナンス中継。** `GovernanceSender` と `GovernanceReceiver` は変えない。NTT は独自のコントラクトと emitter を使う。

### Test Cases（テストケース）

以下では Ethereum の `mintLimit` を `L` = 1,000,000 PCE とする。

1. 保有者が Polygon で 100 PCE を焼く。証明後、受取人の新PCE残高と `totalSupply()` はちょうど `100e18` 増える。Polygon の `totalSupply()` は `100e18` 減る。
2. 100 PCE を逆向きに移すと、両チェーンの総供給量は元に戻る。
3. `availableMint() == L` のとき、`L` の移動は成功する。直後の 1 wei の移動は上限を超え、キューに入るか revert する。いずれの場合も失われない。
4. ウィンドウの半分が経過すると、`availableMint()` は `L/2` になる（直線回復）。
5. ブリッジ以外のアカウントからの `bridgeMint` は、owner を含めて `NotBridge()` で revert する。
6. アップグレード後の Polygon PCE では、`mint(to, x)` と `deposit(user, data)` は誰が呼んでも revert する。
7. owner 以外のアカウントからの `setBridge` と `setMintLimit` は `OwnableUnauthorizedAccount` で revert する。
8. `setMintLimit(0)` のあと、すべての `bridgeMint` は revert する。
9. `closeDistribution()` のあと、`distribute` は revert し、上限内の `bridgeMint` は成功する。
10. 自分に委任済みの受取人は、Ethereum で `getVotes` がブリッジした量だけ増える。
11. Polygon のフォークで、コミュニティトークンへのPCE預け入れ、`swapToLocalToken`、`swapFromLocalToken`、ARIGATO CREATION の結果がアップグレード前後で一致する。
12. ブリッジが証明していない偽造メッセージでは、どちらのチェーンでも発行されない。

### Security Considerations（セキュリティ上の考慮事項）

- **Polygon での不正発行。** `mint` と `deposit` を塞ぐ変更は、ブリッジを有効にするアップグレードと同じアップグレードに含めなければならない（MUST）。レート制限は、1ウィンドウ分の損失をDAOが許容できる値に設定しなければならない（MUST）。
- **ブリッジの侵害。** ブリッジまたはその証明者が侵害されると、各チェーンでウィンドウあたり上限までPCEが発行されうる。送り元の焼却と `BridgeMinted` を照合する監視を置くべきである（SHOULD）。DAOは上限を `0` にして停止できるべきである（SHOULD）。Ethereum Timelock は取り消しができず、実行まで約6日かかる。そのため、停止だけができる役割を指名したマルチシグに与えてよい（MAY）。その役割は、発行・より高い上限での再開・アップグレードができてはならない（MUST NOT）。
- **アップグレード権限。** DAOは両トークンをアップグレードでき、ブリッジを変更できる。信頼の前提は PIP-23 と同じである。
- **片側だけの設定。** 仕様7.3により、片側で発行でき、もう片側で焼却できない状態を防ぐ。
- **投票権。** ブリッジしたPCEは Ethereum の投票権になる。既存の Polygon 供給分を含め、ブリッジ経由で投票権が増える速さもレート制限で抑えられる。
- **監査。** トークンのアップグレードとブリッジの設定は、DAO提案の前に監査を受けなければならない（MUST）。

### Notes（補足）

- **実装。** peacecoin-protocol/core のブランチ `feature/polygon-pce-bridge`（作業中）。
- **根拠。** 2026-10-27 打ち合わせ（人為的な発行を塞ぐ。Polygon での不正発行から1対1ブリッジの保証を守る）。2026-11-18 打ち合わせ（Polygon PCE は新PCEの配布で考慮しない）。
- **スコープ外。** 上限の具体値（DAOに委ねる）、他チェーンへのブリッジ、Polygon の流動性、コミュニティトークンからPCEに戻す割合の上限。

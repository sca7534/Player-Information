Custom ID Viewer v2.0 — iPhone / Static PWA

使い方:
1. このフォルダの中身をHTTPS対応の静的ホスティング（GitHub Pages / Netlify / Cloudflare Pages等）へアップロード。
2. iPhone SafariでURLを開く。
3. 共有ボタン → ホーム画面に追加。
4. 自分が管理するアカウントのCustom IDを入力し「ログインしてSessionTicket取得」。
5. Player IDを入力してSearch。

実装:
- PlayFab Client/LoginWithCustomID によるログイン（TitleId=E95E9、CreateAccount=false）
- SessionTicket / Player IDの取得
- 明示操作によるSession Dataのローカル保存・削除
- SearchFriendプロフィール検索（ゲーム側の相互フォロー条件はそのまま）
- 複数PlayFab IDの検索、Recent、Favorites
- Tree表示、Raw JSON、Copy Profile、TXT保存
- GetUserReadOnlyData（SeasonList / PresetList / PresetIndex）
- GetCurrentSeasonId / GetMissionGroupStats / GetUserData(FriendInfoUpdatedDateTime)

注意:
- Custom IDはログイン資格情報として扱ってください。自分が管理するアカウントのものだけ使用してください。
- SessionTicketは「Session Dataを保存」を押した場合のみ、このブラウザのlocalStorageに保存されます。共有端末では保存しないでください。
- SearchFriendはゲーム側の相互フォロー条件を維持します。
- ブラウザからPlayFab APIへの直接通信はCORS設定等により失敗する場合があります。
- サイトに表示されるAccess Keyの検証はサイト運営者側の仕組みであり、検証APIやキーが提供されていないため再現していません。

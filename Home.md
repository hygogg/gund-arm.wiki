Welcome to the gund-arm wiki!
sequenceDiagram
    autonumber
    participant Client          as 顧客
    participant BatchService    as 受託バッチ処理
    participant NormAPI         as 住所正規化API
    participant GeoAPI          as ジオコーディングAPI
    participant LandDB          as 地価DB（住所＋緯度経度＋地価）
    participant CSVOutput       as 出力CSV生成

    %% 1. 依頼開始
    Client->>BatchService: 住所一覧CSVアップロード
    BatchService->>BatchService: CSVを行単位でループ

    %% 2. 各行処理—正規化
    loop 各住所レコード
        BatchService->>NormAPI: 住所文字列を送信\n（正規化リクエスト）
        NormAPI-->>BatchService: 正規化済み住所
        alt 完全一致あり
            BatchService->>LandDB: 正規化住所で検索
            LandDB-->>BatchService: 緯度経度・地価
        else 完全一致なし
            %% 3. ジオコーディングで近似検索
            BatchService->>GeoAPI: 元住所を送信\n（ジオコーディング）
            GeoAPI-->>BatchService: 推定緯度経度
            BatchService->>LandDB: 緯度経度近傍検索（最近傍住所）
            LandDB-->>BatchService: 近似住所・地価
        end
        %% 4. 出力行作成
        BatchService->>CSVOutput: 住所＋地価を書き込み
    end

    %% 5. 完了
    CSVOutput-->>BatchService: 地価付与済みCSV
    BatchService-->>Client: 完成CSVダウンロードリンク／メール送付

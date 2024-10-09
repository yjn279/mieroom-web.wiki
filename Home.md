# プロジェクト概要

## 背景

近年、大規模災害の発生頻度が増加しており、効果的な避難所管理の重要性が高まっています。しかし、災害時にはインターネットや携帯電話網が機能しなくなることが多く、避難所の状況把握や適切な支援の提供が困難になっています。この課題に対応するため、オフライン環境下でも機能する革新的な避難所管理システム「みえるーむ」の開発プロジェクトを立ち上げました。

## 目的

本プロジェクトの目的は、災害発生時における市民動態の可視化および避難所運営を効果的に支援するシステムを構築することです。具体的には以下の課題解決を目指します：

- インターネット不通時の情報共有問題の解決
- 避難所状況のリアルタイム把握
- 避難者管理と資源配分の効率化
- 要配慮者への迅速な支援提供
- 家族・知人の安否確認の迅速化

## 主要機能

「みえるーむ」システムは以下の主要機能を提供します：

1. QRコードによる避難者チェックイン
2. Bluetooth Low Energy (BLE) を活用したオフラインデータ同期
3. リアルタイムビジュアライゼーションダッシュボード
4. 物資管理システム（在庫管理、需要予測）
5. 要配慮者管理機能
6. 家族・知人安否確認システム
7. 災害情報配信機能

## 期待される効果

- 避難所運営の効率化と質の向上
- 迅速な意思決定と適切な資源配分
- 避難者の不安軽減と二次被害リスクの低減
- 要配慮者への適切かつ迅速な支援提供
- 災害対応力の全体的な向上
- 復興プロセスの加速

## 現状プロセスと改善後プロセスの比較

### 現状プロセス（システムなし）

現在の避難所管理プロセスには以下の課題があります：

- 情報伝達の遅延（主に電話やFAXに依存）
- 手動作業の多さによる時間とリソースの浪費
- 情報の分断と全体像把握の困難さ
- リアルタイムでの状況把握の欠如
- 安否確認の非効率性
- 特別なニーズへの対応の遅れ
- 効率的な資源配分の困難さ

### 改善後プロセス（「みえるーむ」導入後）

「みえるーむ」導入後は以下の改善が期待されます：

- QRコードによる迅速なチェックインと自動データ記録
- BLEを利用したオフラインでのリアルタイムデータ同期
- 避難所状況や物資在庫のリアルタイム更新と可視化
- 避難者数の自動集計と報告
- 物資の在庫管理と低在庫アラートの自動化
- 要配慮者リストの自動更新と管理
- リアルタイムダッシュボードによる全体状況の即時把握
- データに基づく迅速な資源配分計画の策定と通知
- アプリを通じた避難指示の迅速な伝達
- 自動化された安否確認プロセス

## 技術的特徴

- オフライン対応：インターネット接続なしで動作
- 低消費電力設計：バッテリー長時間利用を実現
- セキュリティ対策：ローカルでのデータ暗号化
- 拡張性：API経由で他システムとの連携が可能

## まとめ

「みえるーむ」プロジェクトは、最新のテクノロジーを活用して災害時の避難所管理を革新し、市民の安全と安心を確保することを目指しています。オフライン環境下でも機能する独自の設計により、災害時の情報遮断という課題を解決し、迅速かつ効果的な災害対応を可能にします。このシステムの導入により、災害に強い社会の実現に貢献することが期待されます。

# 業務プロセスモデル

## As-Isモデル

```mermaid
sequenceDiagram
actor citizen as 避難者
participant shelter as 避難所運営
participant headquarters as 災害対策本部
participant warehouse as 備蓄倉庫

Note over citizen, warehouse: 1.0 避難者の受付
loop 避難者
  citizen->>+shelter: 1.1 避難所に到着
  shelter-->>citizen: 1.2 避難者情報の記入を依頼
  citizen->>shelter: 1.3 避難者情報を記入
  shelter-->>citizen: 1.4 避難スペースを割り当て
  citizen->>shelter: 1.5 特記事項を申告
  shelter->>shelter: 1.6 特記事項を管理・共有
  shelter-->>citizen: 1.7 特記事項に対応
end
shelter->>-shelter: 1.8 全避難者の情報を集計

Note over citizen, warehouse: 2.0 入退室の記録
loop 入退室者
  citizen->>+shelter: 2.1 退室を申請
  shelter-->>citizen: 2.2 退室を許可
  shelter->>shelter: 2.3 退室を記録
  citizen->>shelter: 2.4 入室を申請
  shelter-->>citizen: 2.5 入室を許可
  shelter->>shelter: 2.6 入室を記録
end
shelter->>-shelter: 2.7 入退室記録の異常を確認

Note over citizen, warehouse: 3.0 物資の分配
shelter->>+headquarters: 3.1 集計した避難者情報を報告
headquarters->>headquarters: 3.2 全避難所の情報を集計
headquarters->>headquarters: 3.3 物資配分を最適化
headquarters->>-warehouse: 3.4 物資の配送を依頼
warehouse-->>+shelter: 3.5 物資を配送
shelter-->>-citizen: 3.6 物資を配布
citizen->>+shelter: 3.7 物資を追加申請
shelter->>shelter: 3.8 物資の在庫を確認
shelter->>+headquarters: 3.9 不足物資を報告
headquarters->>headquarters: 3.10 物資配分を調整
headquarters->>-warehouse: 3.11 物資の配送を依頼
warehouse-->>shelter: 3.12 物資を配送
shelter-->>-citizen: 3.13 物資を配布

Note over citizen, warehouse: 4.0 家族の安否確認
loop 安否不明の避難者家族
  citizen->>+shelter: 4.1 家族の安否確認を依頼
  shelter->>+headquarters: 4.2 避難者家族の安否情報を問い合わせ
  headquarters->>headquarters: 4.3 全避難所の安否情報を確認
  headquarters-->>-shelter: 4.4 避難者家族の安否情報を回答
  shelter-->>-citizen: 4.5 避難者家族の安否情報を回答
end

```

## To-Beモデル

```mermaid
sequenceDiagram
actor citizen as 避難者
participant mobile as みえるーむ（スマホアプリ）
participant shelter as 避難所運営
participant web as みえるーむ（Webアプリ）
participant headquarters as 災害対策本部
participant warehouse as 備蓄倉庫

Note over citizen, warehouse: 0.0 避難者情報の事前登録
citizen->>mobile: 0.1 みえるーむのインストール
mobile-->>citizen: 0.2 避難者情報の入力を依頼
citizen->>mobile: 0.3 避難者情報を入力
mobile-->>citizen: 0.4 入力した避難者情報を表示

Note over citizen, warehouse: 1.0 避難者の受付
loop 避難者
  citizen->>+shelter: 1.1 避難所に到着
  shelter-->>-citizen: 1.2 QRコードの読み取りを依頼
  citizen->>mobile: 1.3 QRコードを読み取り
  mobile->>web: 1.4 BLEで避難者情報/特記事項を送信
  web->>+shelter: 1.5 避難者情報/特記事項を表示
  shelter-->>citizen: 1.6 避難スペースを割り当て
  shelter-->>-citizen: 1.7 特記事項に対応
end
web->>web: 1.8 全避難者の情報を集計

Note over citizen, warehouse: 2.0 入退室の記録
loop 入退室者
  citizen->>+shelter: 2.1 退室を申請
  shelter-->>citizen: 2.2 退室を許可
  shelter->>-web: 2.3 退室を記録
  citizen->>+shelter: 2.4 入室を申請
  shelter-->>citizen: 2.5 入室を許可
  shelter->>-web: 2.6 入室を記録
end
web->>web: 2.7 入退室記録の異常を確認

Note over citizen, warehouse: 3.0 物資の分配
web->>web: 3.1 全避難所の情報を集計
web->>web: 3.2 物資配分を最適化
web->>+headquarters: 3.3 集計した避難者/避難所の情報を表示
web->>headquarters: 3.4 最適化した物資配分を表示
headquarters->>-warehouse: 3.5 物資の配送を依頼
warehouse-->>+shelter: 3.6 物資を配送
shelter-->>-citizen: 3.7 物資を配布
citizen->>+shelter: 3.8 物資を追加申請
shelter->>shelter: 3.9 物資の在庫を確認
shelter->>-web: 3.10 不足物資を入力
web->>web: 3.11 全避難所の不足物資を集計
web->>+headquarters: 3.12 集計した不足物資を表示
headquarters->>-warehouse: 3.12 物資の配送を依頼
warehouse-->>+shelter: 3.13 物資を配送
shelter-->>-citizen: 3.14 物資を配布

Note over citizen, warehouse: 4.0 家族の安否確認
loop 安否不明の避難者家族
  citizen->>mobile: 4.1 家族の安否を確認
  mobile->>web:  4.2 避難者家族の安否情報を要求
  web-->mobile: 4.3 避難者家族の安否情報を返却
  mobile->>citizen: 4.4 避難者家族の安否情報を表示
end

```

# 要件定義

## 1. はじめに

### 1.1 プロジェクト概要

「みえるーむ」は、オフライン環境下でも機能する革新的な避難所管理システムです。本システムは、大規模災害発生時における市民動態の可視化および避難所運営を効果的に支援することを目的としています。

### 1.2 目的

本プロジェクトの主な目的は以下の通りです：

- インターネット不通時の情報共有問題の解決
- 避難所状況のリアルタイム把握
- 避難者管理と資源配分の効率化
- 要配慮者への迅速な支援提供
- 家族・知人の安否確認の迅速化

## 2. 機能要件

### 2.1 避難者管理機能

- QRコードによる避難者チェックイン
- 避難者情報の登録、更新、削除
- 避難者の入退室管理
- 要配慮者の識別と特別対応

### 2.2 データ同期機能

- Bluetooth Low Energy (BLE) を活用したオフラインデータ同期
- 避難所間でのデータ共有
- 災害対策本部とのデータ同期

### 2.3 可視化機能

- リアルタイムビジュアライゼーションダッシュボード
- 避難所ごとの状況表示
- 全体的な避難状況の俯瞰表示

### 2.4 物資管理機能

- 物資の在庫管理
- 物資配分の最適化
- 不足物資のアラート機能

### 2.5 安否確認機能

- 家族・知人の安否確認システム
- 避難者の避難先管理

## 4. システム構成

```mermaid
graph LR
    citizen["モバイルアプリ
    （避難者）"]
    shelter["Webアプリ
    （避難所運営）"]
    headquarters["Webアプリ
    （災害対策本部）"]
    db[(データベース)]

    citizen --"Bluetooth Low Energy"--> shelter
    shelter <--"インターネット"--> headquarters
    shelter <--"インターネット"--> db
    headquarters <--"インターネット"--> db
```

### 4.1 クライアントアプリケーション

- モバイルアプリ：避難者用
- Webアプリ：避難所運営・災害対策本部用

### 4.2 通信プロトコル

- HTTPS（Webアプリ同士の通信）
- Bluetooth Low Energy（モバイルアプリ-Webアプリ間の通信）

# 基本設計

## 画面遷移図

```mermaid
graph TD
    sign-in["**sign-in/**<br>サインイン"] --> user{"ユーザー種別"}

    user -->|東京都| head["**tokyo/**<br>災害対策本部<br>ダッシュボード"]
    head --> head-evacuees["**tokyo/evacuees/**<br>避難者一覧"]
    head --> head-supplies["**tokyo/supplies/**<br>物資一覧"]
    head --> city

    user -->|市区町村| city["**tokyo/cities/[city]/**<br>市区町村<br>ダッシュボード"]
    city --> city-evacuees["**.../evacuees/**<br>市区町村別の避難者一覧"]
    city --> city-supplies["**.../supplies/**<br>市区町村別の物資一覧"]
    city --> shelter

    user -->|避難所運営| shelter["**.../shelters/[shelterId]/**<br>避難所ダッシュボード"]
    shelter --> shelter-evacuees["**.../evacuees/**<br>避難所別の避難者一覧"]
    shelter --> shelter-supplies["**.../supplies/**<br>避難所別の物資一覧"]
    shelter --> reception["**.../reception/**<br>QRコード表示"]
    shelter --> access["**.../accesses/**<br>入退履歴一覧"]
```

## 画面設計（Webアプリ・編集中）

## データモデル

```mermaid
erDiagram
    evacuee_list ||--o{ my_number : has
    evacuee_list ||--o{ shelter_list : is_assigned_to
    shelter_list ||--o{ category : has
    shelter_list ||--o{ supplies : has
    category ||--o{ supplies : includes

    evacuee_list {
        string evacuee_id PK
        int age
        string sex
        string emergency_contact
        datetime evacuation_at
        string health_condition
        boolean availability_support_flag
        string family_member
        boolean safety_flag
        string allergy
        string remarks
        datetime create_at
        datetime update_at
        string prefectures
        string municipalities
        string address
        string post_code
        string shelter_id FK
        string relationship
    }

    my_number {
        string my_number PK
    }

    shelter_list {
        string shelter_id PK
        string prefectures
        string municipalities
        string address
        int capacity
        int evacuees_number
        string accommodation_rate
        string disaster
        datetime create_at
        datetime update_at
    }

    category {
        string category_id PK
        string category_name
        string category_type
        int stock
        float category_consumption_pace
        date category_stock_date
        date latest_order_date
        int total_order_quantity
        date latest_estimated_delivery_date
        date latest_delivery_date
        string shelter_id FK
        datetime create_at
        datetime update_at
        boolean stock_flag
    }

    supplies {
        string supplies_id PK
        string category_name
        string category_type
        int stock
        float consumption_pace
        date stock_date
        date order_date
        int order_quantity
        date estimated_delivery_date
        date delivery_date
        string allergy
        string url
        string product_name
        string shelter_id FK
        string category_id FK
        datetime create_at
        datetime update_at
    }
```

## 画面設計（モバイルアプリ）

### 画面フロー

```mermaid
flowchart TD
    a[ホーム画面] --> b[QRコードリーダー画面]
    b --> a
    a --> c[プロフィール確認画面]
    c --> d[プロフィール設定画面]
    d --> c
    c --> a
```

### 機能一覧

#### 基本機能

- ホーム機能
    - 現在の状態（避難所にいるか否か）が表示される。
    - 自分の安否情報を設定できる。
    - 家族の安否情報が表示される。
    
    ```mermaid
    sequenceDiagram
        actor evacuees as 避難者
        participant mobile as モバイルアプリ
        participant storage as ローカルストレージ
        participant web as Webアプリ
    
        evacuees->>mobile: アプリを開く
        mobile->>storage: 現在の状態を取得
        storage-->>mobile: 状態データ
        mobile->>storage: 自分の安否情報を取得
        storage-->>mobile: 安否情報
        mobile->>storage: 家族の安否情報を取得
        storage-->>mobile: 家族の安否情報
        mobile-->>evacuees: 情報を表示
    
        opt インターネット接続がある場合
            mobile->>web: 最新の家族の安否情報を要求
            web-->>mobile: 更新された家族の安否情報
            mobile->>storage: 更新情報を保存
            mobile-->>evacuees: 更新された情報を表示
        end
    
        opt 安否情報を更新
            evacuees->>mobile: 新しい安否情報を入力
            mobile->>storage: 新しい安否情報を保存
            opt インターネット接続がある場合
                mobile->>web: 新しい安否情報を送信
                web-->>mobile: 更新完了通知
            end
            mobile-->>evacuees: 更新完了を表示
        end
    ```
    

#### プロフィール機能

- プロフィール確認機能
    - 自分のマイナンバーが表示されている。
    - 家族のマイナンバーが表示されている。
    - 自分の特記事項（要配慮事項）が表示されている。
    - プロフィール設定画面に遷移できる。
    - プロフィールを削除できる。
    
    ```mermaid
    sequenceDiagram
        actor evacuees as 避難者
        participant mobile as モバイルアプリ
        participant storage as ローカルストレージ
    
        evacuees->>mobile: プロフィール確認画面を開く
        mobile->>storage: プロフィール情報を取得
        storage-->>mobile: プロフィールデータ
        mobile-->>evacuees: プロフィール情報を表示
    
        alt プロフィール編集
            evacuees->>mobile: 編集ボタンをタップ
            mobile-->>evacuees: プロフィール設定画面を表示
        else プロフィール削除
            evacuees->>mobile: 削除ボタンをタップ
            mobile-->>evacuees: 削除確認を表示
            evacuees->>mobile: 削除を確認
            mobile->>storage: プロフィールを削除
            mobile-->>evacuees: プロフィール設定画面に遷移
        end
    ```
    
- プロフィール設定機能
    - 自分のマイナンバーを入力できる。
    - 家族のマイナンバーを複数入力できる。
    - 自分の特記事項（要配慮事項）を入力できる。
    - プロフィールの設定を完了できる。
    - プロフィールの設定を中止できる。
    
    ```mermaid
    sequenceDiagram
        actor evacuees as 避難者
        participant mobile as モバイルアプリ
        participant storage as ローカルストレージ
        participant web as Webアプリ
    
        evacuees->>mobile: プロフィール設定画面を開く
        
        alt 既存のプロフィールがある場合
            mobile->>storage: 既存のプロフィール情報を取得
            storage-->>mobile: プロフィールデータ
            mobile-->>evacuees: 既存の情報を表示
        end
    
        evacuees->>mobile: マイナンバーを入力
        evacuees->>mobile: 家族のマイナンバーを入力
        evacuees->>mobile: 特記事項を入力
        evacuees->>mobile: 設定完了ボタンをタップ
        mobile-->>evacuees: 設定内容の確認を表示
        evacuees->>mobile: 設定を確認
        mobile->>storage: 新しいプロフィール情報を保存
        
        alt インターネット接続がある場合
            mobile->>web: 新しいプロフィール情報を保存
            web-->>mobile: 保存の成功通知
        end
        
        mobile-->>evacuees: 設定完了を表示
        mobile-->>evacuees: ホーム画面に遷移
    
        alt 設定中止
            evacuees->>mobile: 中止ボタンをタップ
            mobile-->>evacuees: 中止確認を表示
            evacuees->>mobile: 中止を確認
            mobile-->>evacuees: ホーム画面に遷移
        end
    ```
    
- プロフィール送信機能
    - カメラアプリでQRコードを読み込み後、アプリが起動する。
    - アプリ起動後、WebアプリとのBLE接続が確立される。
    - BLE接続後、プロフィールがサーバーに送信される。
    
    ```mermaid
    sequenceDiagram
        actor evacuees as 避難者
        participant mobile as モバイルアプリ
        participant storage as ローカルストレージ
        participant web as Webアプリ
    
        evacuees->>evacuees: カメラアプリを起動
        evacuees->>mobile: QRコードをスキャン
        mobile->>mobile: アプリが起動
        mobile->>mobile: QRコードを解析
        mobile->>storage: プロフィール情報を取得
        storage-->>mobile: プロフィールデータ
        mobile->>web: プロフィール情報を送信
        web-->>mobile: 送信の成功を通知
        mobile-->>evacuees: ホーム画面を表示
    ```

## データモデル

```mermaid
erDiagram
    evacuee_list ||--o{ my_number : has
    evacuee_list ||--o{ shelter_list : is_assigned_to
    shelter_list ||--o{ category : has
    shelter_list ||--o{ supplies : has
    category ||--o{ supplies : includes

    evacuee_list {
        string evacuee_id PK
        int age
        string sex
        string emergency_contact
        datetime evacuation_at
        string health_condition
        boolean availability_support_flag
        string family_member
        boolean safety_flag
        string allergy
        string remarks
        datetime create_at
        datetime update_at
        string prefectures
        string municipalities
        string address
        string post_code
        string shelter_id FK
        string relationship
    }

    my_number {
        string my_number PK
    }

    shelter_list {
        string shelter_id PK
        string prefectures
        string municipalities
        string address
        int capacity
        int evacuees_number
        string accommodation_rate
        string disaster
        datetime create_at
        datetime update_at
    }

    category {
        string category_id PK
        string category_name
        string category_type
        int stock
        float category_consumption_pace
        date category_stock_date
        date latest_order_date
        int total_order_quantity
        date latest_estimated_delivery_date
        date latest_delivery_date
        string shelter_id FK
        datetime create_at
        datetime update_at
        boolean stock_flag
    }

    supplies {
        string supplies_id PK
        string category_name
        string category_type
        int stock
        float consumption_pace
        date stock_date
        date order_date
        int order_quantity
        date estimated_delivery_date
        date delivery_date
        string allergy
        string url
        string product_name
        string shelter_id FK
        string category_id FK
        datetime create_at
        datetime update_at
    }
```


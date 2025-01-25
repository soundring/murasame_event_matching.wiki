
### ER 図

Userテーブルはdeviseが作るものを除く

```mermaid
erDiagram
    User ||--o{ EventGroup : "creates"
    User ||--o{ Comment : "creates"
    User ||--o{ Participation : "participates_in"
    User ||--o{ Favorite : "has"
    User ||--o{ EventRole : "has"
    User ||--o{ Event : "create"
    Role ||--o{ EventRole : "assigned_to"
    EventGroup ||--o{ Event : "has"
    User ||--o{ EventGroupAdmin : "is_admin_of"
    EventGroup ||--o{ EventGroupAdmin : "has"
    EventGroup ||--o{ Event : "has"
    Event ||--o{ Comment : "has"
    Event ||--o{ Participation : "has"
    Event ||--o{ Favorite : "has"
    
    User {
        int id PK "ユーザーID"
        string name "ユーザー名"
        string profile_picture_url "プロフィール画像URL"
    }
    
    Role {
       int id PK "ロールID"
       string name "ロール名"
    }
    
    EventRole {
        int id PK "イベントロールID"
        int user_id "ユーザーID (外部キー)"
        int event_id "イベントID (外部キー)"
        int role_id "ロールID (外部キー)"
    }

    Event {
        int id PK "イベントID"
        int eventable_id "作成者ID(ポリモーフィック)"
        int eventable_type "作成者のタイプ(ポリモーフィック)"
        string title "タイトル"
        string subtitle "サブタイトル"
        string description "説明"
        string image_url "イベント画像URL"
        datetime event_start_at  "イベント開始日時"
        datetime event_end_at    "イベント終了日時"
        datetime recruitment_start_at    "募集開始日時"
        datetime recruitment_closed_at
        string location "場所"
        int max_participants "定員"
        int status "公開状況"
    }

    
    EventGroup {
        int id "グループID"
        string name "グループ名"
        int user_id "作成者のユーザーID (外部キー)"
        string description "グループの説明"
        string group_picture_url "グループ画像URL(後回し)"
    }

    EventGroupAdmin {
        int event_group_id "イベントグループID (外部キー)"
        int user_id "ユーザーID (外部キー)"
    }

    Comment {
        int id PK "コメントID"
        string text "テキスト"
        int user_id FK "コメントしたユーザーのID (外部キー)"
        int event_id FK "コメント先のイベントID (外部キー)"
        datetime created_at "作成日時"
    }

    Participation {
        int id PK "参加情報ID"
        int user_id FK "ユーザーID (外部キー)"
        int event_id FK "イベントID (外部キー)"
        string status "参加状態(承認/補欠)"
    }

    Favorite {
        int id PK "お気に入りID"
        int user_id FK "ユーザーID (外部キー)"
        int event_id FK "イベントID (外部キー)"
        datetime created_at "登録日時"
    }
```
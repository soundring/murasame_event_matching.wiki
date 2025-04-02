## ER 図

### 主要エンティティの説明
User
ユーザー情報を管理するテーブル。ユーザー認証情報は、Deviseで自動生成されるフィールドに格納される。

Event
イベントの基本情報を管理するテーブル。ポリモーフィック関連を使用して、個人またはグループが作成したイベントを表現する。

EventGroup
イベントをグループ化するための情報を管理するテーブル。

EventGroupAdmin
イベントグループの管理者情報を管理するテーブル。

EventParticipant
イベント参加者情報を管理するテーブル。

EventWaitlist
イベント補欠者情報を管理するテーブル。

Userテーブルはdeviseが作るものを除く

```mermaid
erDiagram
    User ||--o{ EventGroup : "creates"
    User ||--o{ Comment : "creates"
    User ||--o{ EventParticipant : "participates_in"
    User ||--o{ EventWaitlist : "waitlists_in"
    User ||--o{ Favorite : "has"
    User ||--o{ EventRegistrationRequest : "requests_for"
    User ||--o{ Event : "create"
    EventGroup ||--o{ Event : "has"
    EventGroupAdmin ||--|| EventGroup : "admin_of"
    EventGroupAdmin ||--|| User : "is_admin_of"
    Event ||--o{ Comment : "has"
    Event ||--o{ EventParticipant : "has"
    Event ||--o{ EventWaitlist : "has"
    Event ||--o{ EventRegistrationRequest : "has"
    Event ||--o{ Favorite : "has"
    
    User {
        int id PK "ユーザーID"
        string name "ユーザー名"
        string profile_picture_url "プロフィール画像URL"
    }
    
    Event {
        int id PK "イベントID"
        int eventable_id "作成者ID(ポリモーフィック)"
        string eventable_type "作成者のタイプ(ポリモーフィック)"
        string title "タイトル"
        string subtitle "サブタイトル"
        string description "説明"
        string image_url "イベント画像URL"
        datetime event_start_at  "イベント開始日時"
        datetime event_end_at    "イベント終了日時"
        datetime recruitment_start_at    "募集開始日時"
        datetime recruitment_closed_at "募集終了日時"
        string location "場所"
        int max_participants "定員"
        string status "公開状況"
    }

    EventGroup {
        int id PK "グループID"
        string name "グループ名"
        int user_id "作成者のユーザーID (外部キー)"
        string description "グループの説明"
        string group_picture_url "グループ画像URL(後回し)"
    }

    EventGroupAdmin {
        int id PK "管理者ID"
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

    EventParticipant {
        int id PK "参加者ID"
        int user_id FK "ユーザーID (外部キー)"
        int event_id FK "イベントID (外部キー)"
        datetime created_at "参加登録日時"
    }

    EventWaitlist {
        int id PK "補欠リストID"
        int user_id FK "ユーザーID (外部キー)"
        int event_id FK "イベントID (外部キー)"
        datetime created_at "補欠登録日時"
    }

    EventRegistrationRequest {
        int id PK "参加申請ID"
        int user_id FK "ユーザーID (外部キー)"
        int event_id FK "イベントID (外部キー)"
        datetime requested_at "申請日時"
    }

    Favorite {
        int id PK "お気に入りID"
        int user_id FK "ユーザーID (外部キー)"
        int event_id FK "イベントID (外部キー)"
        datetime created_at "登録日時"
    }
```
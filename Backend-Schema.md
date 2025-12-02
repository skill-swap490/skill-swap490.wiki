erDiagram
    users ||--o{ userSkills : has
    users ||--o{ offers : creates
    users ||--o{ swaps : "participates in"
    users ||--o{ messages : sends
    users ||--o{ reviews : writes
    users ||--o{ reviews : receives
    
    skills ||--o{ userSkills : "categorized as"
    skills ||--o{ offers : "offered/sought"
    
    offers ||--|| swaps : "matched to"
    
    swaps ||--o{ messages : contains
    swaps ||--o{ reviews : "generates"

    users {
        string id PK
        string email
        string displayName
        string firstName
        string lastName
        timestamp createdAt
        string profileImage
        string bio
        string location
    }
    
    skills {
        string id PK
        string name
        string category
        string description
        timestamp createdAt
    }
    
    userSkills {
        string id PK
        string userId FK
        string skillId FK
        string proficiencyLevel
        number yearsExperience
        boolean isOffering
        boolean isSeeking
        timestamp createdAt
    }
    
    offers {
        string id PK
        string userId FK
        string offeringSkillId FK
        string seekingSkillId FK
        string category
        string description
        string status
        timestamp createdAt
    }
    
    swaps {
        string id PK
        string offerId FK
        string user1Id FK
        string user2Id FK
        string user1SkillId FK
        string user2SkillId FK
        string status
        timestamp scheduledAt
        timestamp createdAt
        timestamp completedAt
    }
    
    messages {
        string id PK
        string swapId FK
        string senderId FK
        string receiverId FK
        string content
        timestamp createdAt
        boolean read
    }
    
    reviews {
        string id PK
        string swapId FK
        string reviewerId FK
        string reviewedUserId FK
        number rating
        string comment
        timestamp createdAt
    }
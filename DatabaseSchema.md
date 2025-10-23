# Database Schema

Firestore is a NoSQL document-based database.  

---

## Collections

### users
- `uid: string`  
- `displayName: string`  
- `email: string`  
- `photoUrl: string`  
- `bio: string`  
- `location: GeoPoint`  
- `skillsOffered: string[]`  
- `skillsNeeded: string[]`  
- `rating: number`  
- `createdAt: Timestamp`  

### listings
- `userId: string`  
- `skillTitle: string`  
- `type: "offer" | "seek"`  
- `description: string`  
- `pricePerHour?: number`  
- `active: bool`  
- `createdAt: Timestamp`  

### matches
- `userA: string`  
- `userB: string`  
- `score: number`  
- `status: "new" | "accepted" | "rejected"`  

### threads
- `participantIds: string[]`  
- `lastMessage: string`  
- `lastAt: Timestamp`  

**messages (subcollection)**  
- `senderId: string`  
- `text?: string`  
- `imageUrl?: string`  
- `createdAt: Timestamp`  

### reviews
- `reviewerId: string`  
- `revieweeId: string`  
- `rating: number`  
- `comment: string`  
- `createdAt: Timestamp`  

### notifications
- `userId: string`  
- `type: "match" | "message" | "system"`  
- `read: bool`  
- `createdAt: Timestamp`  

# DB Schema 
## 1/29/2021

### Users

| column | type | constraints | | 
|---|---|---|---|
| email | string | Not Null | Unique
| hashedPassword | string | Not Null |
| username | string | Not Null | Unique |
| role | enum | Not Null | default 0 |
| createdAt | datetime | Not Null | |
| updatedAt | datetime | Not Null | |

### Questions
| column | type | constraints | | 
|---|---|---|---|
| body | text | Not Null | |
| userId | INT | Not Null | foreignKey:users |
| createdAt | datetime | Not Null | |
| updatedAt | datetime | Not Null | |

### Answers
| column | type | constraints | | 
|---|---|---|---|
| body | text | Not Null | |
| questionId | Int | Not Null | foreignKey:Questions |
| instructorId | Int | Not Null | foreignKey:users:Instructor |
| createdAt | datetime | Not Null | |
| updatedAt | datetime | Not Null | |

### Comments
| column | type | constraints | | 
|---|---|---|---|
| body | text | Not Null | |
| userId | Int | Not Null | foreignKey:users |
| commentableType | string |  Not Null | polymorphic:Questions/Answers/Comments |
| commentableId | Int | Not Null | foreignKey:questions/answers/comments
| createdAt | datetime | Not Null | |
| updatedAt | datetime | Not Null | |

### Votes
| column | type | constraints | | 
|---|---|---|---|
| value | int | Not Null | 1 or -1 |
| userId | Int | Not Null | foreignKey:users |
| voteableType | string |  Not Null | polymorphic:Questions/Answers/Comments |
| voteableId | Int | Not Null | foreignKey:questions/answers/comments
| createdAt | datetime | Not Null | |
| updatedAt | datetime | Not Null | |

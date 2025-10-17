Miro:

![alt text](image.png)




Users:

{
  "_id": "user123",
  "email": "john@example.com",
  "password": "hashed_password",
  "firstName": "John",
  "lastName": "Doe",
  "profilePictureURL": "http://example.com/pic.jpg",
  "dob": "1990-01-01",
  "role": "admin"
}


Posts:

{
  "title": "My First Blog Post",
  "description": "This is the content of the blog post.",
  "imageURL": "http://example.com/image.jpg",
  "status": "published",
  "userId": "user123", 
  "createdAt": { "$date": "2025-10-17T12:00:00Z" }
}

Likes:

{
  "postId": { "$oid": "652b1c4f93e4b70b6d4a1f20" },
  "userId": "user123",
  "likeStatus": true,
  "createdAt": { "$date": "2025-10-17T15:00:00Z" }
}

Comments:

{
  "postId": { "$oid": "652b1c4f93e4b70b6d4a1f20" },
  "userId": "user123",
  "comment": "This is a great post! Thanks for sharing.",
  "createdAt": { "$date": "2025-10-17T14:30:00Z" }
}
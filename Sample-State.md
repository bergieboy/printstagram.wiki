# Sample State

    `{
      entities: {
        photos: {
          1: {
            id: 1,
            imageUrl: "photo001.svg",
            authorId: 1,
            likesCount: 240,
            userLikes: [1, 2, 3],
            // currentUserLikes allows us to know whether to post or delete a user's like!
            currentUserLikes: false
          },
          2: {
            id: 2,
            imageUrl: "photo002.svg",
            authorId: 1,
            likesCount: 123,
            userLikes: [1, 2, 3],
            currentUserLikes: false
          },
          3: {
            id: 3,
            imageUrl: "photo003.svg",
            authorId: 3,
            likesCount: 60,
            userLikes: [1, 2, 3],
            currentUserLikes: true
          }
        },
        comments: {
          1: {
            id: 1,
            imageId: 2,
            authorId: 3,
            likes: 1,
            currentUserLikes: true
          },
          2: {
            id: 2,
            imageId: 3,
            authorId: 1,
            likes: 3,
            currentUserLikes: true
          },
          3: {
            id: 3,
            imageId: 4,
            authorId: 4,
            likes: 25,
            currentUserLikes: true
          }
        },
        users: {
          1: {
            id: 1,
            username: "bergieboy",
            profileImgUrl: "photo004.svg"
            likedPhotoIds: [1, 2, 3]
          }
          2: {
            id: 2,
            username: "lizzie",
            profileImgUrl: "photo005.svg"
            likedPhotoIds: [1, 2, 3],
          },
          3: {
            id: 3,
            username: "ssmac",
            profileImgUrl: "photo006.svg"
            likedPhotoIds: [1, 2, 3]
          }
        }
      },
      ui: {
        loading: true/false
      },
      errors: {
        login: ["Incorrect username/password combination"],
        photoForm: ["You must choose a photo to upload"],
      },
      session: {
        // NOTE: This user is not stored in the users slice as well
        // If we do want to store it there, we only need an ID here
        // For example: `currentUserId: 1`
        currentUser: {
          id: 1,
          username: "bergieboy",
          imgUrl: "photo004.svg"
        }
      }
    }`
```
{
  **entities:** {
    **Spots:** {
      1: {
        id: 1,
        address: "7283 Lafayette Ave. Sloansville, NY 12160",
        hostId: 10,
      },
      2: {
        id: 2,
        address: "93 S. Marvon Rd. Brooklyn, NY 11216",
        hostId: 11,
      },
      3: {
        id: 3,
        address: "1785 Glendale Avenue, Los Angeles, CA 90017",
        hostId: 13,
      },
      4: {
        id: 4, 
        address: "323A Pulaski St. Brooklyn, NY 11206",
        hostId: 10
      }
    },
    **users:** {
      10: {
        id: 10,
        name: "Ara Cho",
        email: "happyara@gmail.com",
        spotIds: [1, 4]       
      },
      11: {
        id: 11,
        name: "Jason Pyon",
        email: "jasonjason@gmail.com",
        spotIds: [2]       
      },
      13: {
        id: 13,
        name: "Aileen White",
        email: "happyara@gmail.com",
        spotIds: [3]       
      },
      25: {
        id: 25,
        name: "Shavana Smiley",
        email: "shavanathesmiley@gmail.com",
        reservationId: [],
        reviewIds: []
      }
    },
    **Reservations:** {
      10: {
        spotId: 4,
        guestId: 13
      },
      11: {
        spotId: 4,
        guestId: 25
      },
      12: {
        spotId: 3,
        guestId: 11
      },
      13: {
        spotId: 2,
        guestId: 10
      }
    },
   **Reviews:** {
      15: {
        spotId: 4,
        authorId: 13,
        body: "Such a great accommodating!"
      },
      16: {
        spotId: 4,
        authorId: 25,
        body: "The host was really nice! Happy staying"
      },
      17: {
        spotId: 3,
        authorId: 11,
        body: "Great location! I loved staying here."
      }
    },
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    chirpForm: ["Chirp body cannot be blank"],
  },
  session: { currentUserId: 25 }
}

```
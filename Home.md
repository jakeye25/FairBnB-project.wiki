Welcome to the aa-AirBnB-project wiki!

**Backend API Readme:**

[Project Backend API Document](https://github.com/jakeye25/aa-AirBnB-backend-project/blob/main/backend/AirBnB_backend_api_doc.md)

**Database Schema:**

[Database Schema Image with Relationship](https://github.com/jakeye25/aa-AirBnB-backend-project/wiki/Database-Schema-Image-with-Relationships)

**Pseudocode of your Redux State Shape:**

<!-- store = {
    session: {},
    spots: {
        ...normalizedData, optionalOrderedList: []
        },
    reviewsForOneSpot: {
        ...normalizedData, optionalOrderedList: []
        },
    bookings: {
        ...normalizedData, optionalOrderedList: []
        },
    images: {
        ...normalizedData, optionalOrderedList: []
        }
} -->
```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        optionalOrderedList: []
    }
}
```
**Features List:**

[CRUD List](https://github.com/jakeye25/aa-AirBnB-backend-project/wiki/Features-List)

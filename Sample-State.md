# Sample Data

***
    entities: {

        users: {
            1: {
                id: 1,
                firstName: "Xiao",
                lastName: "Chen",
                username: 'xiaoxiao1002',
                email: "Xiaochen@gmail.com",
                birthday: 10-02-1980,
                zip_code: 11223
            },
            2: {
                id: 2,
                first_name: "Tommy",
                last_name: "Falcon",
                username: 'FalconX2021',
                email: "TomFal@hotmail.com",
                birthday: 09-10-1990,
                zip_code: 90255
            },
            3: {
                id: 3,
                first_name: "Warren",
                last_name: "Buffet",
                username: 'wealthiestman',
                email: 'WarrenB@gmail.com',
                zip_code: 11220,
            },
        },
        businesses: {
        1: {
            id: 1,
            name: "Thai Leaf",
            address: "611 86th St, Brooklyn, NY 11209",
            state: "NY",
            city: "Brooklyn",
            zip: 11209,
            category: "Restaurant",
            phone_number: 7188332103,
            website: "thaileafbrooklyn.com",
        },
        2: {
            id: 2,
            name: "Popeyes Louisiana Kitchen",
            address: "2532 S Figueroa St",
            state: "CA",
            city: "Los Angeles",
            zip: 94111,
            category: "Restaurant",
            phone_number: 2132616658,
            website: "popeyes.com"
        }
        },
        3: {
            id: 3,
            name: "Chipotle Mexican Grill",
            address: "185 7th Ave",
            state: "NY",
            city: "Brooklyn",
            zip: 11215,
            category: "Restaurant",
            phone_number: 3477254450,
            website: "chipotle.com"
        }
    },
        reviews: {
        1: {
            id: 1,
            body: "The pad thai was really good",
            rating: 5,
            user_id: 1,
            business_id: 1
        },
        2: {
            id: 2,
            body: "Best fried chicken in town",
            rating: 5,
            user_id: 2,
            business_id: 2
        },
        3: {
            id: 3,
            body: "sandwich was too spicy",
            rating: 3,
            user_id: 3,
            business_id: 2
        }
    }

***
    errors: {

        session: []
   }
***
    session: {

        id: 1
   }
***
    ui: {  }


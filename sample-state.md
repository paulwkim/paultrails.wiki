``` json
{
    entities: {
        users: {
            30: {
                id: 30,
                email: "chefcurry@gmail.com",
                firstName: "Steph",
                lastName: "Curry",
            },
            11: {
                id: 11,
                email: "klay@gmail.com",
                firstName: "Klay",
                lastName: "Thompson",
            },
        },
        parks: {
            1: {
                id: 1,
                name: "Zion National Park",
                description: "Zion National Park is a unique landscape with high cliffs, narrow gorges and a beautiful view. The park has many famous walks. Angels Landing is an intense switchback trail with truly spectacular views from the top of the canyon. Another famous trail is the unique Narrows, a very long trail through a river that lies between a steep gorge.",
                lat: 47.91,
                long: -11.2,
            },
            7: {
                id: 7,
                name: "Redwood National Park",
                description: "Redwood National Park is co-managed with the state parks of California to protect nearly half of all remaining tallest trees on Earth, the Coastal Redwoods. In this extremely seismically active area, there are 37 miles of untouched coastline and praire and forest inland. There is an abundance of plant and wildlife both on the coast an inland including elk and mountain lions.",
                lat: 123.11,
                long: -52.4,
            },
        },
        trails: {
            1: {
                id: 1,
                name: "Angels Landing Trail",
                summary: "Angels Landing Trail is a 4.4 mile heavily trafficked out and back trail located near Springdale, Utah that features a river and is rated as difficult. The trail is primarily used for hiking and nature trips and is best used from February until October.",
                description: "Throughout spring, summer, fall, and the holiday season, the free Zion Park Shuttle will be required to access this trail, as private vehicles are not allowed to enter the Zion Canyon Scenic Drive.",
                difficulty: "hard",
                length: 4.4,
                elevationGain: 1604,
                routeType: "Out & Back",
                lat: -112.49,
                long: 37.26,
                parkId: 1
            },
            8: {
                id: 8,
                name: "The Zion Narrows Riverside Walk",
                summary: "The Zion Narrows Riverside Walk is a 1.9 mile heavily trafficked out and back trail located near Springdale, Utah that features a waterfall and is good for all skill levels. The trail is primarily used for hiking, walking, running, and nature trips and is best used from March until October.",
                description: "Throughout spring, summer, fall, and the holiday season, the free Zion Park Shuttle will be required to access this trail, as private vehicles are not allowed to enter the Zion Canyon Scenic Drive. ",
                difficulty: "easy",
                length: 1.9,
                elevationGain: 193,
                routeType: "Out & Back",
                lat: -112.49,
                long: 37.26,
                parkId: 1
            },
        },
        reviews: {
            21: {
                id: 21,
                rating: 5,
                activityDate: "2021-06-30",
                reviewDescription: "One of the best trails I've ever been on!",
                userId: 30,
                trailId: 1
            }
        },
        photos: {
            130: {
                id: 130,
                photoDate: "2021-06-30"
                caption: "View from the top",
                userId: 30,
                trailId: 1
            }
        },
    },
    ui: {
        loading: true/false
    },
    errors: {
        session: ["Incorrect username or password"],
        reviewForm: ["Review text cannot be blank"]
    },
    session: { 
        currentUserId: 10000
    }
}
```
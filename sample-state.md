``` json
{
  entities: {
      users: {
          30: {
              id: 30,
              email: "chefcurry@gmail.com",
              first_name: "Stephen",
              lastname: "Curry",
          },
          11: {
              id: 11,
              email: "klay@gmail.com",
              first_name: "Klay",
              lastname: "Thompson",
          },
          23: {
              id: 23,
              email: "dray@gmail.com",
              first_name: "Draymond",
              lastname: "Green",
          },
      },
      parks: {
          1: {
              id: 1,
              name: "Zion National Park",
              description: "Zion National Park is a unique landscape with high cliffs, narrow gorges and a beautiful view. The park has many famous walks. Angels Landing is an intense switchback trail with truly spectacular views from the top of the canyon. Another famous hike is the unique Narrows, a very long hike through a river that lies between a steep gorge.",
          },
          7: {
              id: 7,
              name: "Redwood National Park",
              description: "Redwood National Park is co-managed with the state parks of California to protect nearly half of all remaining tallest trees on Earth, the Coastal Redwoods. In this extremely seismically active area, there are 37 miles of untouched coastline and praire and forest inland. There is an abundance of plant and wildlife both on the coast an inland including elk and mountain lions.",
          },
      },
      trails: {
          1: {
              id: 1,
              name: "Angels Landing Trail",
              description: "The Angels Landing Trail is a strenuous route in Zion National Park with steep drop-offs and very narrow sections. The technical route and incredible views of Zion Canyon make this hike the most popular in Zion.",
              difficulty: "hard",
              length: 4.4,
              parkId: 1
          },
          12: {
              id: 12,
              name: "Tall Trees Grove Loop Trail",
              description: "Nice hike through a pretty remote part of Redwood National Park. To gain access to the trailhead you need to stop by the Kuchel visitor center on the coast to get a pass and the combination to the lock on the access gate.",
              difficulty: "easy",
              length: 2.2,
              parkId: 7
          },
      },
      reviews: {
          3: {
              id: 3,
              rating: 5,
              date: "2021-05-11",
              description: "Great hike! A little difficult but worth it",
              user_id: 12,
              hike_id: 5,
          },
          21: {
              id: 21,
              rating: 1,
              date: "2020-11-11",
              description: "Avoid at all costs, no definitive path",
              user_id: 3,
              hike_id: 9,
          },
      }, 
      photos: {
          89: {
              id: 89,
              date: "2021-06-01",
              caption: "view from Angels Landing",
              user_id: 11,
              hike_id: 21
          }
      }
  },
}
```
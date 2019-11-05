```javascript
{
  entities:{
     users:{
      1:{
        id: 1,
        email: "person1@email.com",
        favoriteBreweryIds: [2, 3]
      },
      2:{
        id: 2,
        email: "person2@email.com",
        favoriteBreweryIds: [1]
      },
      3:{
        id: 3,
        email: "person3@email.com",
        favoriteBreweryIds: [1, 2, 3]
      }
    },
    cities:{
       1:{
        id: 1,
        name: "Boston",
        state: "Massachusetts"
      },
      2:{
        id: 2,
        name: "San Francisco",
        state: "California"
      },
      3:{
        id: 3,
        name: "Kalamazoo",
        state: "Michigan"
      }
    },
    breweries:{
      1:{
        id: 1,
        name: "Lord Hobo Brewing Company",
        address: "5 Draper St, Woburn, MA 01801",
        lat: 42.476323,
        lng: -71.128895,
        website: lordhobobrewing.com
        cityId: 1,
        guideId: 1
      },
      2:{
        id: 2,
        name: "Bell's Brewery",
        address: "355 E Kalamazoo Ave, Kalamazoo, MI 49007",
        lat: 42.295153,
        lng: -85.578998,
        website: bellsbeer.com
        cityId: 3,
        guideId: 3
      },
      3:{
        id: 3,
        name: "Lamplighter Brewing Co.",
        address: "284 Broadway, Cambridge, MA 02139",
        lat: 42.368241,
        lng: -71.097918,
        website: lamplighterbrewing.com
        cityId: 1,
        guideId: 1
      }
    },
    guides:{
      1:{
        id: 1,
        title: "Best Breweries in Cambridge"
        body: "..."
        cityId: 1
      },
      2:{
        id: 2,
        title: "Best Breweries in San Francisco"
        body: "..."
        cityId: 2
      }
    }
  },
  session: {
    id: 1
  },
  errors: {
    session: []
  }
}
```
# GoodGames Sample State

```js
    {
        entities: {
            Games: {
                1: {
                    id: 1,
                    title: Overwatch,
                    developer: blizzard,
                    img_url: https://static-cdn.jtvnw.net/ttv-boxart/Overwatch-285x380.jpg,
                    platforms: ["PS4", "XB1", "PC"],
                    description: "Overwatch is a highly stylized team-based shooter set on earth in the near future. Every match is an intense multiplayer showdown pitting a diverse cast of soldiers, mercenaries, scientists, adventurers, and oddities against each other in an epic, globe-spanning conflict.",
                    amazon_url: "https://www.amazon.com/Overwatch-Game-Year-PlayStation-4/dp/B0733HQQQP/",
                    release_date: "May 23, 2016",
                    genres: ["first person shooter", "team shooter", "eSports"]
                    status: "played"
            },
            Collections: {
                1: {
                    id: 1,
                    title: "My Favorite Games",
                    user: 1,
                    games: [1]
                }
            },
            Reviews: {
                1: {
                    id: 1,
                    user_id: 1,
                    game_id: 1,
                    score: 5,
                    body: "this game is awesome!"
                }
            },
            users: {
            1: {
                id: 1.
                username: Mandarinez,
                shelves: [1]
            }
        },
        ui: {
            loading: true/false,
            modal: "signup"/"login",
            sidebarCollectionForm: true/false
        }
        errors: {
            login: ["Incorrect username/password combination"],
            review: ["Review body cannot be blank"],
        },
        session: {
            id: 1,
            username: "Mandarinez",
        }
    }
```
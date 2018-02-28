```javascript
{
    entities: {
        restaurants: {
            1: {
                id: 1,
                name: "Dig Inn - 275 Madison",
                img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
                address: 275 Madison Ave,
                phone_number: 6469271480
                rating: 4,
                delivery_minimum: 12,
                delivery_fee: 0
            },
            2: {
                id: 1,
                name: "Just Salad (37th St)",
                img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
                address: 134 W 37 th St,
                phone_number: 9179990713
                rating: 4,
                delivery_minimum: 10,
                delivery_fee: 0
            },
            3: {
                id: 1,
                name: "Chopt Creative Salad Co.",
                img_url: "http://maxpixel.freegreatpicture.com/static/photo/1x/Wildlife-Tropical-Pet-Colorful-Macaw-Parrot-Bird-410144.jpg",
                address: 350 Fifth Ave,
                phone_number: 9292731656
                rating: 4,
                delivery_minimum: 15,
                delivery_fee: 2.99
            }
        },
        menu - items {
            1: {
                name: 'Charred Chicken',
                description: 'Charred chicken marinated with lemon, fennel seeds and mustard seeds.',
                price: 12.54
            },
            2: {
                name: 'Happy Valley Meatballs',
                description: 'Local beef and chicken meatball w/ dried apricot and tomato chutney. Gluten-free, contains egg. Now comes w/ 3 meatballs. Add an extra one for $1.06. Includes choice of grains or greens, and 2 sides.',
                price: 12.54
            },
            3: {
                name: 'Wild Alaskan Salmon',
                description: 'Wild Alaskan Salmon, lemon thyme, tarragon mustard.',
                price: 14.65
            }
        },
        order_items: {
            1: {
                name: 'Charred Chicken',
                description: '',
                quantity: 1,
                price: 12.54,
                options: {
                    base: 'brown rice',
                    side: 'sauteed broccoli'
                },
                special_instructions: 'Press buzzer twice.'
            }
        }
    },
    ui: {
        loading: true / false
    },
    errors: {
        login: ["Incorrect username/password combination"],
        menuItem: ["Must select at least one option"],
    },
    session: {
        id: 14,
        email: "seamless_user@seamless.com",
    }
}
```
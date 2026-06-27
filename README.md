[Hotels Reviews Scraper](https://apify.com/autosoldier/hotels-reviews-scraper?fpr=data)

# Hotels/Resorts reviews scraper from multi-sites

This Apify Actor is a high-performance scraper designed to extract **Hotels/Resorts** reviews. It scrapes **all review pages until the very last review** is reached, ensuring a 100% complete dataset regardless of the total review count.

## 📥 Input Configuration

| Field | Type | Description |
| --- | --- | --- |
| **search_term** | `String` | **Required.** The name of the hotel or the resort. |
| **provider** | `Array` | **Required.** The name of the target site e.g **Expedia, Booing.com**. |
| **paginate** | `Boolean` | Decide weather to get all reviews at once or to get a specific page |
| **page** | `Integer` | The page number to start from (Default: 1). |
| **max_pages** | `Integer` | The total number of pages to scrape (50 reviews per page). |

### Example input

```
{
  "status": "success",
  "data": {
    "location": {
      "placeName": "Makedonia Palace",
      "placeLocationFullName": "Makedonia Palace, Thessaloniki, Thessaloniki, Central Macedonia, Greece",
      "placeLocation": "Thessaloniki, Thessaloniki, Central Macedonia, Greece",
      "lat": 40.61849,
      "long": 22.95311
    },
    "reviews": [
      {
        "id": "69847d5c7b8cc373c273b7a9",
        "reviewAuthor": "Angelos",
        "reviewText": "Awesome staff, in an excellent state and amazing food in the restaurant ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Feb 5, 2026",
        "tripSummary": "Stayed 3 nights in Feb 2026"
      },
      {
        "id": "6978c313bafcef1873d8228b",
        "reviewAuthor": "Theofania",
        "reviewText": "Courteous staff, clean room, amazing amenities ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jan 27, 2026",
        "tripSummary": "Stayed 4 nights in Jan 2026"
      },
      {
        "id": "695fb22f4f31fe10df90241b",
        "reviewAuthor": "Doncho",
        "reviewText": "Excellent staff",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jan 8, 2026",
        "tripSummary": "Stayed 5 nights in Jan 2026"
      },
      {
        "id": "6918842aa4a858594a968647",
        "reviewAuthor": "Kevina",
        "reviewText": "Great place ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Nov 16, 2025",
        "tripSummary": "Stayed 2 nights in Nov 2025"
      },
      {
        "id": "696e1c46c12eda358f54d98a",
        "reviewAuthor": "Doncho",
        "reviewText": "Spasias room",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jan 19, 2026",
        "tripSummary": "Stayed 2 nights in Jan 2026"
      },
      {
        "id": "6900a89d5edc47623cc8ff5f",
        "reviewAuthor": "william",
        "reviewText": "Staff was amazing,  hotel amenities excellent.  Loved my stay",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Oct 28, 2025",
        "tripSummary": "Stayed 4 nights in Oct 2025"
      },
      {
        "id": "6938ae3a755763532e3dbbf0",
        "reviewAuthor": "pericles",
        "reviewText": "very nice and updated rooms",
        "reviewRating": "8/10 Good",
        "reviewDate": "Dec 10, 2025",
        "tripSummary": "Stayed 1 night in Dec 2025"
      },
      {
        "id": "694684c3d4d0dc6c19c46f22",
        "reviewAuthor": "Shlomo",
        "reviewText": "Room was clean. Service was great. So as the breakfast. A little bit off the centre but in walkng distance",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Dec 20, 2025",
        "tripSummary": "Stayed 4 nights in Dec 2025"
      },
      {
        "id": "690faf64501ce7046dc74795",
        "reviewAuthor": "Eveline",
        "reviewText": "Beautifully designed building and rooms. Professional services.  The only place one should stay in Thessaloniki",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Nov 8, 2025",
        "tripSummary": "Stayed 1 night in Nov 2025"
      },
      {
        "id": "690a9dfcb597505ae5f6db2d",
        "reviewAuthor": "Denys",
        "reviewText": "The best",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Nov 5, 2025",
        "tripSummary": "Stayed 2 nights in Sep 2025"
      },
      {
        "id": "68d71a40ac02a713a842ed84",
        "reviewAuthor": "Kyork",
        "reviewText": "I mean it’s a perfect location clean spotless on and on and on. I enjoy every minute I spend in that gorgeous hotel ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Sep 26, 2025",
        "tripSummary": "Stayed 2 nights in Sep 2025"
      },
      {
        "id": "6846aa133af9390160accff7",
        "reviewAuthor": "Verified traveler",
        "reviewText": "Great hotel!",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jun 9, 2025",
        "tripSummary": "Stayed 3 nights in Jun 2025"
      },
      {
        "id": "68db51cd261a4e66e993cbab",
        "reviewAuthor": "NIKOLAOS",
        "reviewText": "Makedonia Palace is the queen of Thessaloniki\nSuch a nice property ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Sep 30, 2025",
        "tripSummary": "Stayed 2 nights in Sep 2025"
      },
      {
        "id": "68e43ad207b2480c95213001",
        "reviewAuthor": "MELI",
        "reviewText": "The balcony view was breathtaking",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Oct 6, 2025",
        "tripSummary": "Stayed 3 nights in Sep 2025"
      },
      {
        "id": "6953fcb2715635662dd027ab",
        "reviewAuthor": "Ioannis",
        "reviewText": "*****",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Dec 30, 2025",
        "tripSummary": "Stayed 1 night in Dec 2025"
      },
      {
        "id": "68b564ceeb5adc43ffac504f",
        "reviewAuthor": "Olga",
        "reviewText": "Very welcoming reception staff very helpful and accommodating beautiful spot location Superb",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Sep 1, 2025",
        "tripSummary": "Stayed 4 nights in Aug 2025"
      },
      {
        "id": "68748e23107e910179f234ae",
        "reviewAuthor": "Angelos",
        "reviewText": "Consistently one of the best hotels in Europe",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 14, 2025",
        "tripSummary": "Stayed 1 night in Jul 2025"
      },
      {
        "id": "68973bd87bc89e5a5af4f562",
        "reviewAuthor": "Oluwaseun",
        "reviewText": "Excellent customer service and friendly staffs.",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 9, 2025",
        "tripSummary": "Stayed 2 nights in Aug 2025"
      },
      {
        "id": "688c9f7074b5d25f59c0cc86",
        "reviewAuthor": "Apostolos",
        "reviewText": "The best hotel in Thessaloniki by far and the best hotel in all of Northern Greece",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 1, 2025",
        "tripSummary": "Stayed 1 night in Jul 2025"
      },
      {
        "id": "689ace947a414a3ef2265330",
        "reviewAuthor": "Mitko",
        "reviewText": "Location, amenities ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 22, 2025",
        "tripSummary": "Stayed 1 night in Aug 2025"
      },
      {
        "id": "685c10a147f6ba65b2fd4620",
        "reviewAuthor": "mohammad",
        "reviewText": "Excellent hospitality and wonderful team… walkable to surroundings really close…",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jun 25, 2025",
        "tripSummary": "Stayed 5 nights in Jun 2025"
      },
      {
        "id": "688a980217f18f52711c7c4c",
        "reviewAuthor": "Greg",
        "reviewText": "Beautifully situated hotel, at walking distance from downtown, gorgeous pool, excellent restaurant, but, above all - very kind and forthcoming staff. It was a pleasure to stay at Makedonia Palace.",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 30, 2025",
        "tripSummary": "Stayed 1 night in Jul 2025"
      },
      {
        "id": "688bafb74aa6855246758c62",
        "reviewAuthor": "Kuzey",
        "reviewText": "Good hotel. Staff friendly. ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 31, 2025",
        "tripSummary": "Stayed 1 night in Jul 2025"
      },
      {
        "id": "689a07024acf7448d99a9a1d",
        "reviewAuthor": "Desislava Kostadinova",
        "reviewText": "Great location. Breakfast was excellent. The rooms were functional and clean. The hotel is at the waterfront. \n ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 17, 2025",
        "tripSummary": "Stayed 1 night in Aug 2025"
      },
      {
        "id": "688d79b76438a123cfc8a8ba",
        "reviewAuthor": "Tania",
        "reviewText": "The breakfast buffet was delicious and had plenty of options.  The rooms were a good size and the hallways were quiet.",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 2, 2025",
        "tripSummary": "Stayed 2 nights in Jul 2025"
      },
      {
        "id": "6891c99c407517513ffef8e3",
        "reviewAuthor": "AthanaSia",
        "reviewText": "Makedonia Palace is in the center and heart of the beautiful city of Thessaloniki. Wonderful accommodations superior quality enjoyed every day of my stay here.",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 5, 2025",
        "tripSummary": "Stayed 13 nights in Jul 2025"
      },
      {
        "id": "686c49fe4eae190616db38d4",
        "reviewAuthor": "Li",
        "reviewText": "Free valet parking, great breakfast with many choices, friendly staff. Love the sea view!",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 7, 2025",
        "tripSummary": "Stayed 1 night in Jun 2025"
      },
      {
        "id": "6895e3ab1bb04a54ad720291",
        "reviewAuthor": "Kostas",
        "reviewText": "The best hotel in Thessaloniki.\nThey are all professionals from the time you check in to check out .",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 8, 2025",
        "tripSummary": "Stayed 4 nights in Aug 2025"
      },
      {
        "id": "6890d02bd8ff4e5c38c4c645",
        "reviewAuthor": "Rina",
        "reviewText": "It was very nice.\nThe service  the room  thd pool the food",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 4, 2025",
        "tripSummary": "Stayed 5 nights in Jul 2025"
      },
      {
        "id": "6878debc749fd032e622cc09",
        "reviewAuthor": "Mariana",
        "reviewText": "A very relaxing and comfortable stay. Breakfast buffet was delicious and had a variety of options. Convenient location with a stunning view of Thessaloniki port. The rooms were very clean and the staff were all incredibly friendly. Looking forward to our next stay! ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 17, 2025",
        "tripSummary": "Stayed 2 nights in Jul 2025"
      },
      {
        "id": "68d975c193fbf44f843c1662",
        "reviewAuthor": "Kuzey",
        "reviewText": "I did not use Spa. Hotel is close to the city center.",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Sep 28, 2025",
        "tripSummary": "Stayed 1 night in Aug 2025"
      },
      {
        "id": "68959fa42be4f2040000a647",
        "reviewAuthor": "Oluwaseun",
        "reviewText": "It is calm, peaceful and have that family oriented vibes. We will come back when we visit again",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 8, 2025",
        "tripSummary": "Stayed 3 nights in Aug 2025"
      },
      {
        "id": "6867ab7d5976c41bf091fa00",
        "reviewAuthor": "Angelica",
        "reviewText": "Amazing hotel! Friendly staff and all the amenities were incredible. Rooms are massive for Greece. 100% will be returning and recommending to family members ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 15, 2025",
        "tripSummary": "Stayed 3 nights in Jul 2025"
      },
      {
        "id": "68026c675d0dd750a4e90b99",
        "reviewAuthor": "Marjan",
        "reviewText": "Great staff and very clean ! ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Apr 18, 2025",
        "tripSummary": "Stayed 4 nights in Apr 2025"
      },
      {
        "id": "68df927bb79d16248f1e5016",
        "reviewAuthor": "GEORGIOS",
        "reviewText": "Good hotel , friendly staff , the location is ideal for exploring the city ! Housekeeping needs some training as they failed to stock on tea and remove dirty glasses.  Found a dirty spoon on the coffee tray too.  Small details make a difference but overall it’s a very good hotel.  ",
        "reviewRating": "8/10 Good",
        "reviewDate": "Oct 4, 2025",
        "tripSummary": "Stayed 3 nights in Sep 2025"
      },
      {
        "id": "68e8a3826a4e527f3dd06892",
        "reviewAuthor": "John",
        "reviewText": "I",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Oct 11, 2025",
        "tripSummary": "Stayed 2 nights in Oct 2025"
      },
      {
        "id": "66d6df86465339147592b85b",
        "reviewAuthor": "Alex",
        "reviewText": "Great place, location, service and breakfast!",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Sep 3, 2024",
        "tripSummary": "Stayed 3 nights in Aug 2024"
      },
      {
        "id": "689495a92be4f20400ee8786",
        "reviewAuthor": "Mehmet Volkan",
        "reviewText": "Everything including staff, bed comfort, internet access etc",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Aug 7, 2025",
        "tripSummary": "Stayed 2 nights in Jul 2025"
      },
      {
        "id": "686508c8d232d9051a7aad4b",
        "reviewAuthor": "Irene",
        "reviewText": "This property is absolutely beautiful . From the time you arrive to the time you leave luxury surrounds you. The atmosphere/ decor beautiful and elegant, inviting and amazing staff , excellent restaurants, fantastic food and beautiful relaxing pool. I would definitely stay here again .. ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 2, 2025",
        "tripSummary": "Stayed 6 nights in Jun 2025"
      },
      {
        "id": "68b2c435fdedd619d80badab",
        "reviewAuthor": "Periannan",
        "reviewText": "Sea view was awesome.\nShouldn't they provide daily coffee pods and drinking water for free to the guests, esp for the highclass rooms?\n",
        "reviewRating": "8/10 Good",
        "reviewDate": "Aug 30, 2025",
        "tripSummary": "Stayed 7 nights in Aug 2025"
      },
      {
        "id": "67b10d3afda63c6c69c4860d",
        "reviewAuthor": "Slavcho",
        "reviewText": "superb hotel near the sea. the food in the restaurant was great.",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Feb 15, 2025",
        "tripSummary": "Stayed 1 night in Feb 2025"
      },
      {
        "id": "687d4fab6502ed6a5563275a",
        "reviewAuthor": "jim",
        "reviewText": "Just perfect cant fault the place.\nMany thanks",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 21, 2025",
        "tripSummary": "Stayed 3 nights in Jul 2025"
      },
      {
        "id": "681fb82ab94fd94fb6394111",
        "reviewAuthor": "Stella",
        "reviewText": "5 star, relaxing",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "May 10, 2025",
        "tripSummary": "Stayed 2 nights in Apr 2025"
      },
      {
        "id": "687bb4c8f9cb662303e74323",
        "reviewAuthor": "Christina",
        "reviewText": "Highly recommend this hotel. One of the best experiences, period, full stop! Can’t wait up go back. ",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jul 19, 2025",
        "tripSummary": "Stayed 3 nights in Jul 2025"
      },
      {
        "id": "67eddd667e53601914429f27",
        "reviewAuthor": "Lawrence",
        "reviewText": "One of the best (if not THE best) hotel in Thessaloniki.  Large hallways & rooms with great service.",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Apr 3, 2025",
        "tripSummary": "Stayed 6 nights in Mar 2025"
      },
      {
        "id": "6856ee29f687d02e3705ee4a",
        "reviewAuthor": "Dimitrios",
        "reviewText": "One of the top hotels in Greece, and we’ve been to all of them.  Well done!",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jun 21, 2025",
        "tripSummary": "Stayed 1 night in Jun 2025"
      },
      {
        "id": "66efebb3363e9322b6a3fe69",
        "reviewAuthor": "Denys",
        "reviewText": "Excellent hotel",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Sep 22, 2024",
        "tripSummary": "Stayed 1 night in Sep 2024"
      },
      {
        "id": "672ff48b6347e93ede272a40",
        "reviewAuthor": "Sheryl",
        "reviewText": "Absolutely wonderful and breakfast was amazing!",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Nov 16, 2024",
        "tripSummary": "Stayed 4 nights in Oct 2024"
      },
      {
        "id": "68b922e37e32b705146a772c",
        "reviewAuthor": "Tammy",
        "reviewText": "People\nWere nice.  Nice location.  Spa on-site.  But emailed offered discount not yet honored.  Room was nice and spacey.  Sheets were rough, but mattress and pillows were great.  ",
        "reviewRating": "6/10 Okay",
        "reviewDate": "Sep 4, 2025",
        "tripSummary": "Stayed 1 night in Sep 2025"
      },
      {
        "id": "6788fef3845b040eeb0eed70",
        "reviewAuthor": "Timothy",
        "reviewText": "Great location with many dining options within walking distance.",
        "reviewRating": "10/10 Excellent",
        "reviewDate": "Jan 16, 2025",
        "tripSummary": "Stayed 3 nights in Sep 2024"
      }
    ]
  }
}
```
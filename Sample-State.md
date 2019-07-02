```js
{
  entities: {
    users: {
      14: {
        id: 14,
        username: "mallow",
        email: "mallow@gmail.com",
        subscribedFeeds: [3],
        readArticles: [52, 105]
      },
      36: {
        id: 36,
        username: "luigi",
        email: "weegee@hotmail.com",
        subscribedFeeds: [8],
        readArticles: [105]
      }
    },
    feeds: {
      3: {
        id: 3,
        name: "Technology",
        sourceIds: [
          7
        ]
      },
      8: {
        id: 8,
        name: "Games",
        sourceIds: [
          13
        ]
      }
    },
    sources: {
      7: {
        id: 7,
        name: "Engadget",
        description: "Engadget is the original home for technology news and reviews. Since its founding in 2004, we've grown from an exhaustive source for consumer tech news to a global multimedia organization covering the intersection of technology, gaming and entertainment.",
        source_url: "https://www.engadget.com/",
        icon_url: "https://s.blogsmithmedia.com/www.engadget.com/assets-haaf1fcb25d47db73e80843ffd103c7a5/images/eng-e-558.png?h=e46e7a1510fad56707bc442189dbb7bd",
        articles: [
          52
        ]
      },
      13: {
        id: 13,
        name: "Polygon",
        description: "Polygon is a gaming website in partnership with Vox Media. Our culture focused site covers games, their creators, the fans, trending stories and entertainment news.",
        source_url: "https://www.polygon.com/",
        icon_url: "https://cdn.vox-cdn.com/uploads/hub/sbnu_logo_minimal/405/touch_icon_ipad_retina_1000x1000.7014.png",
        articles: [
          105
        ]
      }
    },
    articles: {
      52: {
        id: 52,
        title: "Famed Apple designer Jony Ive is leaving to start his own firm",
        body: "In an interview with the Financial Times, Jony Ive announced that after more than two decades of making Apple products look and feel the way they do, he's leaving the company. His new venture is called LoveFrom, and it will have Apple as its first client. His role with Apple has shifted slightly over the last few years, although as recently as 2017 Apple stated that his focus remained \"purely on design.\"",
        article_url: "https://www.engadget.com/2019/06/27/jony-ive-lovefrom/",
        image_url: "https://o.aolcdn.com/images/dims?resize=2000%2C2000%2Cshrink&image_uri=https%3A%2F%2Fs.yimg.com%2Fos%2Fcreatr-images%2F2019-06%2F6c0eab00-991e-11e9-97bf-8ad5fdc3b017&client=a1acac3e1b3290917d92&signature=cc191fa98effc40b11b7a03139226645a28a45de"
      },
      105: {
        id: 105,
        title: "Steam’s summer sale game is confusing, and Valve’s trying to fix it",
        body: "Along with this year’s Steam Summer Sale came the “Steam Grand Prix.” It’s a racing-themed metagame that rewards customers for buying and playing games through Valve’s online marketplace. Trouble is that for the first two days it didn’t work right. Making matters worse, confusing rules appear to have hurt some developers.",
        article_url: "https://www.polygon.com/2019/6/27/18761637/steam-summer-sale-grand-prix-bugs-corgi-wishlist-update-indie-devs",
        image_url: "https://cdn.vox-cdn.com/thumbor/PI5vmfKNulG8gNXZAdpuDCnNBQ8=/0x0:2460x1384/620x413/filters:focal(1034x496:1426x888):format(webp)/cdn.vox-cdn.com/uploads/chorus_image/image/64143806/corgi_copy.0.jpg"
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    signupForm: ["Password cannot be blank"],
    feedForm: ["Feed name cannot be blank"],
    sourceForm: ["This feed is already following this source"],
  },
  session: { 
    currentUserId: 36 
  }
}

```
Welcome to the Portfolio-gatsby.js wiki!

Anytime you update `gatsby-config.js` make sure to run `npm i` then `gatsby develop`

clearing the local cache `gatsby clean`

graphql: In the `gatsby-config.js` add `gatsby-transformer-json (also available for yaml)
   *dont have it ? `npm i -s `gatsby-transformer-json`
``` 'gatsby-transformer-json',
    {
      resolve: 'gatsby-source-filesystem',
      options: {
        name: 'pages',
        path: '${__dirname}/src/pages'
      }
    }, ```
Welcome to the Portfolio-gatsby.js wiki!
NOTES: In this file all code snippets gatsby uses back-ticks ( ` ), I haver replaced them all with ( ' )
if you so choose to use any of this code as a reference keep that in mind.


Anytime you update `gatsby-config.js` make sure to run `npm i` then `gatsby develop`

clearing the local cache `gatsby clean`

graphql: 
In the `gatsby-config.js` add `gatsby-transformer-json` (also available for yaml)
   
*dont have it ? 
   `npm i -s gatsby-transformer-json`

What the gatsby-config.js 
``` 
module,exoirts = {
   siteMetadata: { /* static data*/
   },
   plugins:[
       'gatsby-transformer-json',
       {
        resolve: 'gatsby-source-filesystem',
        options: {
           name: 'pages',
           path: '${__dirname}/src/pages'
           }
        }
     ]
}
 ```

you add the `gatsby-source-filesystem` with the required options in this case pages (this can also be used for 
generating pages ...)
    * NOTE: you can add `ignore` to the options i.e. `'**/node_modules'`
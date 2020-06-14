# cross-music wiki

The basic idea behind this pet project is to convert music urls from Apple Music to Spotify and vice versa.
Say, you want to share a music link from your favourite music app (Spotify) to a friend that only uses a different streaming app (Apple Music or iTunes), this tool will convert your link (viewable on Spotify) to the relevant target link (viewable on Apple Music).

## Setting up the frontend build pipeline

The aim here is to set up a simple pipeline to help transpile(from typescript to javascript, for instance) and bundle all asset files (mostly just [*.js, *.ts, *.css] files into static bundles that can then be placed in the head section of the web page html files.

To achieve this aim, the following steps are necessary:

- Initialize your package.json to help with package management (I used `yarn`)

`yarn init`

- Install `webpack` to help with the bundling and module resolution

`yarn add -D webpack webpack-cli`

for a more detailed instruction on setting up `webpack`, check [this link](https://webpack.js.org/guides/getting-started).

- Install the different webpack loaders necessary for the project. In this case, I need the `css-loader`, `postcss-loader`, `style-loader`.

`yarn add -D css-loader postcss-loader style-loader`

- Integrate support for typescript 

`yarn add -D typescript ts-loader`

- Set up webpack rules to handle typescript files/modules

Checkout [this link](https://webpack.js.org/guides/typescript/)

- Create an entry file, in this case, I created `src/main/resources/static/index.ts` and be sure to make that the entry file in the webpack config as well.

- Make sure to import the entry `css` file from the entry index file.

- Install `tailwindcss` using the instructions [here](https://tailwindcss.com/docs/installation)

- Point the output of the webpack bundling to a file inside the resource `static` folder to make it available for linking into the necessary `*.html` files.

- Run `npx webpack` to build the bundle

## The necessary APIs:

- [Apple Music API](https://developer.apple.com/documentation/applemusicapi)
- [Spotify API](https://developer.spotify.com/console/get-track/?id=11dFghVXANMlKmJXsNCbNl&market=ES)


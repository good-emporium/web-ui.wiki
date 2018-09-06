## Front-End Stack

This app uses the following (please install the latest version):
* React
* Node
* Webpack
* Bootstrap
* Sass
     - After installing Sass, open **web-ui/webpack-common.js** and add this:  

```module.exports = {  
  module: {  
    rules: [ 
      {
       test: /\.scss$/,
        use: [{
          loader: "style-loader"
        }, {
          loader: "css-loader"
        }, {
          loader: "sass-loader"
        }]
      }
    ]
  }
}
```
   - Run this command in the **web-ui/src** folder: **_sass --watch scss:css_**

## File Structure

* **scripts/Pages** – For main site pages and components
* **scripts/Components** – For reusable components, ones that will appear globally or on multiple pages 
* **scss** – Put all your main and responsive styles here, and use _**sass --watch scss:css**_ to compile

## Naming Conventions: Classes and IDs

* Use camelCase for IDs (example: **id=”mainContainer”**)
* Use lower-case-dashed for classes (example: **class=”page-section”**)
* ***Note about React**: Use IDs for page and section containers only. Do not use IDs on components and subcomponents that will be reused to avoid duplicate IDs on a page. [Use refs instead](https://www.javascriptstuff.com/use-refs-not-ids/).

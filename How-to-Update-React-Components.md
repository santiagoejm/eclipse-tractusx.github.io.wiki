Some of our content is been developed making use of `React` [documentation here](https://reactjs.org/docs/getting-started.html) as it is a big part of `Docusaurus`. In this `wiki` we want to give you a hint on where are we using it and if you are not familiar with it, hopefully you'll feel more confident to make changes after going though this page.

## Where it has been used?

following the default `docusaurus` structure, we have developed 3 of our main pages with `React`, those are:

- ### Home

In our folder structure this page is developed in `./src/pages/index.js` as it is the entry point of our website. 

This `index.js` is defined as a `React` component which content is being imported from other `React` components located in the folder `./src/components`, those are:
- ##### HomePageHeader `./src/components/HomePageHeader/index.js`
  - ##### NewsTicker `.src/components/Newsticker/index.js`
- ##### AboutUsCard `./src/components/AboutUsCard/index.js`
- ##### CarouselComponent `./src/components/CarouselComponent/index.js`
- ##### FAQsComponent `./src/components/FAQsComponent/index.js`

For that reason if you want to make any change to the `Home` page, be sure you are making modifications to the right component among the last ones named.

- ### AboutUs

In our folder structure this page is developed in `./src/pages/AboutUs/index.js` 

This `index.js` is defined as a `React` component which content is being imported from other `React` components located in the folder `./src/components`, those are:
- ##### AboutUsHeader `./src/components/AboutUsHeader/index.js`
- ##### AboutUsContent `./src/components/AboutUsContent/index.js`

For that reason if you want to make any change to the `AboutUs` page, be sure you are making modifications to the right component among the last ones named.

- ### Developer

In our folder structure this page is developed in `./src/pages/Developer/index.js` 

This `index.js` is defined as a `React` component which content is being imported from other `React` components located in the folder `./src/components`, those are:
- ##### DeveloperHeader `./src/components/DeveloperHeader/index.js`
- ##### DeveloperContent `./src/components/DeveloperContent/index.js`
- ##### KitsGallery `./src/components/KitsGallery/index.js`

For that reason if you want to make any change to the `Developer` page, be sure you are making modifications to the right component among the last ones named.


## How to Modify the Content?

The content of each `React` component is fairly intuitive once you compare the code and what is been display in the UI, so we are confident that adding or removing text-based information in these components will not be too complicated. 

However there are some components that make use of some external design libraries that will require more knowledge of `React`, those are the `<CarouselComponent />` (developed with [Slick-Carousel](https://www.npmjs.com/package/react-slick)) and the `<FAQsComponent />` (developed with [MaterialUI Accordion](https://mui.com/material-ui/react-accordion/))




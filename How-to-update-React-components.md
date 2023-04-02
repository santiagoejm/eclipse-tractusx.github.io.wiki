Some of our content was developed using `React` [documentation here](https://reactjs.org/docs/getting-started.html), as it is a big part of `Docusaurus`. In this `wiki`, we want to give you instructions on how and where we use it. If you are not familiar with React, hopefully you'll feel more confident to make changes after reading this page.

## Where is React used?

Following the default `docusaurus` structure, we have developed 3 of our main pages with `React`. They are:

### Home

In our folder structure, this page is developed in `./src/pages/index.js` as it is the entry point of our website. 

This `index.js` is defined as a `React` component. Its content is being imported from other `React` components located in the folder `./src/components`. They are:
- ##### HomePageHeader `./src/components/HomePageHeader/index.js`
  - ##### NewsTicker `.src/components/Newsticker/index.js`
- ##### AboutUsCard `./src/components/AboutUsCard/index.js`
- ##### CarouselComponent `./src/components/CarouselComponent/index.js`
- ##### FAQsComponent `./src/components/FAQsComponent/index.js`

If you want to make any change to the `Home` page, make sure you modify the right component of the ones named above.

### AboutUs

In our folder structure, this page is developed in `./src/pages/AboutUs/index.js` 

This `index.js` is defined as a `React` component. Its content is being imported from other `React` components located in the folder `./src/components`. They are:
- ##### AboutUsHeader `./src/components/AboutUsHeader/index.js`
- ##### AboutUsContent `./src/components/AboutUsContent/index.js`

If you want to make any change to the `AboutUs` page, make sure you modify the right component of the ones named above.

### Developer

In our folder structure, this page is developed in `./src/pages/Developer/index.js` 

This `index.js` is defined as a `React` component. Its content is imported from other `React` components located in the folder `./src/components`. They are:
- ##### DeveloperHeader `./src/components/DeveloperHeader/index.js`
- ##### DeveloperContent `./src/components/DeveloperContent/index.js`
- ##### KitsGallery `./src/components/KitsGallery/index.js` (2 instances)
- ##### KitsCard `./src/components/KitsCard/index.js`

If you want to make any change to the `Developer` page, make sure you modify the right component of the ones named above.

### Community

In our folder structure, this page is developed in `./src/pages/community.mdx`, it's content is defined in this file and the `products` section is imported from other `React` components located in the folder `./src/components`. They are:
- ##### ProductOverview `./src/components/ProductOverview/index.js`
  - ##### ProductOverviewCard `./src/components/ProductOverviewCard/index.js`

## How to modify the content?

The content of each `React` component is fairly intuitive once you compare the code to what is displayed in the UI. Adding or removing text-based information in these components is not complicated.

**Note** in the `Home` page are 3 components which content (not behaviour) is defined in the `./utils` folder, so if your intention is to add/delete/modify their content but keeping their current behaviour, below you will find a list of these components and their respective `array` in the `./utils` folder:

- `NewsTicker` Component: content defined in the `./utils/newsTitles.js`
- `CarouselComponent` Component: content defined in the `./utils/carouselKits.js`
- `FAQsComponent` Component: content defined in the `./utils/faqsContent.js` 

**Note** in the `Developer` page is 1 component (`KitsGallery` component is used 2 times) which content (not behaviour) is defined in the `./utils` folder, so if your intention is to add/delete/modify it's content but keeping it's current behaviour, below you will find a list of the component and it's respective `array` in the `./utils` folder:

- `KitsGallery` Component (**Our Kits** section): content defined in the `./utils/galleryKits.js`
- `KitsGallery` Component (**Preview of Our Kits** section): content defined in the `./utils/previewKits.js`

**Note** in the `Community` page is 1 component which content (not behaviour) is defined in the `./utils` folder, so if your intention is to add/delete/modify it's content but keeping it's current behaviour, below you will find a list of the component and it's respective `array` in the `./utils` folder:

- `ProductOverview` Component: content defined in the `./utils/products.js`



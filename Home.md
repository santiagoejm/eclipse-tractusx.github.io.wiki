# Welcome to the eclipse-tractusx.github.io wiki!

#### What is Eclipse Tractus-X?
#### What problems does Eclipse Tractus-X solve?
#### How does Catena Tractus-X accomplish its Goals?

## A brief description of our Documentation Web Site [https://eclipse-tractusx.github.io/](https://eclipse-tractusx.github.io/)

Our documentation web site is developed with [Docusaurus 2.0](https://docusaurus.io/) for the simplicity and benefits it offers for maintenance, upgrades and contributions that can be performed in a simple and intuitive manner.

### How to Add/Update Documentation

As an allowed user, you'll have 2 possible scenarios on which you'll likely modify the documentation of the project. The ways to do it according to the scenario you are facing are:

- #### Adding/Modifying `.md` files in the `docs/` folder

One of the benefits of [Docusaurus 2.0](https://docusaurus.io/) is that [creating a doc](https://docusaurus.io/docs/create-doc) is made simple by just adding a `.md` &/or `.mdx` file under the `/docs` folder, automatically a page will be generated according to our theme. For more information about [configuration](https://docusaurus.io/docs/configuration), [styling](https://docusaurus.io/docs/styling-layout) and [advanced topics](https://docusaurus.io/docs/advanced) please consult the documentation. 

_**Tip**_ If you don't want to display the content of an `.md` file as page and thus you want to keep its content away from been generated as a `sidebar` item ([sidebar](https://docusaurus.io/docs/sidebar)) you should prefix the name of the file with an underscore key (_), that way *Docusaurus* will ignore this file and will not generate a Docs page for its content. 
*Example:* `_example.md` 

- #### Generate openAPI based Documentation from `.yaml` files






### MaterialUI Components

In the development of this project we have used [MaterialUI](https://mui.com/) for the creation of the components detailed below: 

- #### FAQs Component

The `<FAQsComponent />` makes use of a [Basic Accordion](https://mui.com/material-ui/react-accordion/#basic-accordion), to toggled the answers to the frequently asked questions that we receive about the use of this application.

It makes use and it's been imported as detailed in its documentation as follows: 

    import Accordion from '@mui/material/Accordion';
    import AccordionSummary from '@mui/material/AccordionSummary';
    import AccordionDetails from '@mui/material/AccordionDetails';
    import Typography from '@mui/material/Typography';
    import ExpandMoreIcon from '@mui/icons-material/ExpandMore';


- #### React-Slick Carousel

Our `<CarouselComponent />` is developed with the help of `React-slick:"^0.29.0"` and its `Slick-Carousel:"^1.8.1"`. 

For its installation and use you can follow one of the following links:

[NPM](https://www.npmjs.com/package/react-slick)
[GittHub](https://github.com/akiran/react-slick)
[DOCS](https://react-slick.neostack.com/docs/get-started)

In our project we use it to create a nice display of all our KITS from the `homepage`.

### Plugins

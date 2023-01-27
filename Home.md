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

In the [Plugins](#Plugins) section we are describing the plugins involved in the `.yaml` files retrieval process that describe the endpoints and methods of the various applications documented on our site. As well as the generation of documents in the form of pages that present the  `.yaml` content in a clear and interactive way.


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

- #### Docusaurus-Plugin-Remote-Content [GitHub Repo](https://github.com/rdilweb/docusaurus-plugin-remote-content)

With this plugin we are able to retrieve from any site/repository (GitHub or not) files containing the `yaml` definitions of the methods of each endpoint we are interested in, making a local copy that we can manipulate and store as we see fit.

its configuration and use is relatively simple, as described [here](https://github.com/rdilweb/docusaurus-plugin-remote-content#alright-so-how-do-i-use-this)

_**Note**_ In our project we are using `npm` as our package manager. The documentation of the plugin use `yarn`, be aware to change the `command line` changing the declaration, for example: `npm install docusaurus-plugin-remote-content` instead of `yarn add docusaurus-plugin-remote-content`

For example, is we want to retrieve and have a local copy of `example.yaml` located in `https://my-page.com/folder1/subfolder1.1/example.yaml`, in our local `docusaurus.config.js` in the `plugins` object we should add the next declaration:

```javascript
module.exports = {
    // ...
    plugins: [
        [
            "docusaurus-plugin-remote-content",
            {
                // options here
                name: "my-example", // used by CLI, must be path safe
                sourceBaseUrl: "https://my-page.com/folder1/subfolder1.1/", // the base url for the markdown (gets prepended to all of the documents when fetching)
                outDir: "openApi/example", // the base directory to output to.
                documents: ["example.yaml"], // the file names to download, if other file share the `sourceBaseUrl`, you can add it here without the need of create another instance of the plugin
            },
        ],
        [
        // ...another instance of the plugin
        ]
    ],
}
```

_**Important:**_ if the `sourceBaseUrl` from where you retrieve data is not a live page, you must provide the `raw` link as a source.

For more information regarding the options of this plugin, check [here](https://github.com/rdilweb/docusaurus-plugin-remote-content#options)

- #### Docusaurus-OpenApi-Docs [GitHub Repo](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs)

Once we have the `yaml` file with the methods definitions, either obtained making use of the previous plugin or because the file were defined locally in our project, than we can generate documentation pages taking advantage of the `Docusaurus` features and this plugin, which functionality is to generate `.mdx` files that located in the `docs` folder will be parse in a beautiful UI.

For example, out of this `yaml` definition: 

```yaml
/api/catena/sites/{bpn}:
    get:
      tags:
        - site-controller
      summary: Get site partners by bpn
      description: Get business partners of type site by bpn-s ignoring case.
      operationId: getSite
      parameters:
        - name: bpn
          in: path
          description: Bpn value
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Found site with specified bpn
          content:
            '*/*':
              schema:
                $ref: '#/components/schemas/SitePartnerSearchResponse'
        '400':
          description: On malformed request parameters
        '404':
          description: No site found under specified bpn
```

This UI is generated:

![example](https://user-images.githubusercontent.com/68547995/215060661-43fcacfc-feaf-42fc-854b-3e2d303aab2b.png)

Its use is quite straight forward and well documented, please check the [documentation](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs#docusaurus-openapi-doc-generator), but here we highlight some of the main things to consider:

- [configuration of docusaurus.config for adding more instances](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs#configuring-docusaurusconfigjs-plugin-and-theme-usage)
- [plugin options to generate docs](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs#plugin-configuration-options)
- [generate docs](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs#generating-openapi-docs)
- [cleaning docs](https://github.com/PaloAltoNetworks/docusaurus-openapi-docs#cleaning-api-docs)

_**Note**_ In our project we are using `npm` as our package manager. The documentation of the plugin use `yarn`, be aware to change the `command line` changing the declaration, for example: `npm run docusaurus gen-api-docs all` instead of `yarn docusaurus gen-api-docs all`



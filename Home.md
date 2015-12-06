# ProjetSigma-frontend

The client for Sigma is made with Angular2 (currently the latest alpha release). It uses Typescript for declaring Angular2 classes.

## Structure

We use a distinction between components and services to structure the files. A component is used to display something on a part of a web page, whereas a service provides information to the components or is used for client internal mechanism.

The file tree is in the `app/` folder: 
* `components/`
  * `component_name/`
    * `component_name.ts` (the Angular2 class)
    * `component_name.html` (the associated template)
* `services/`
  * `group_of_services/`
    * `service.ts`
Angular is the recommended front-end framework for web apps developed at the CDMC. Below you can find many resources to help with Angular Development:

## Learn:
* [Angular Tutorial](https://angular.io/tutorial)
* [Angular: Getting Started](https://app.pluralsight.com/library/courses/angular-2-getting-started-update/table-of-contents)
* [Angular Routing](https://app.pluralsight.com/library/courses/angular-routing/table-of-contents)
* [Angular Best Practices](https://app.pluralsight.com/library/courses/best-practices-angular/table-of-contents)
* [Angular Pipes](https://angular.io/guide/pipes)

## Commonly Used Packages
* [@angular/cli](https://cli.angular.io/)
* [@angular/material](https://github.com/angular/material2)
* [@angular/flex-layout](https://github.com/angular/flex-layout)
* [@angular/pwa](https://www.npmjs.com/package/@angular/pwa)

## Helpful Resources
* [Angular Flex Layout](https://tburleson-layouts-demos.firebaseapp.com/#/docs)
* [Material Icons](https://material.io/tools/icons/?style=baseline)
* [Angular Components](https://material.angular.io/components/categories)
* [Angular Built-In Pipes](https://angular.io/api?type=pipe)


## FAQs
* How do I connect to the CDMC Package Feed?
* [How do I deploy to an Azure App Service?](https://github.com/ChicagoDMC/development/wiki/Angular-%3A-Deploying-to-an-App-Service)
<details>
  <summary>Why is the generator making css files instead of scss files?</summary>
  You will need to update the generators schematics. In Angular 6, that will look like this

```
"schematics": {
    "@schematics/angular:component": {
      "styleext": "scss"
    }
  }
```

</details>
<details>
  <summary>Why is `fxLayout="column"` not working on IE?</summary>
  This is a known problem with IE. In order to fix it you should take one of the following steps

- Use `fxFlex="auto"` to indicate to IE to format the element properly
- Give a width to the element (such as `width: 100px`)
</details>
# :iphone: [Progressive Web Application](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)


## [Getting started with service workers](https://angular.io/guide/service-worker-getting-started)


### Adding a service worker to your project 

```bash 
  ng add @angular/pwa --project *project-name*
```
 -  project-name as it stands in package.json ("name": "bike-shop")


### Build the App in production mode

```bash 
 ng build --prod
```
 -  will create a dist folder 


### Install [http-server](https://www.npmjs.com/package/http-server) 

```bash 
 npm i http-server
```
 
### Update package.json and the following script

```json
 "build:prod": "ng build --prod && cd dist/bike-shop && http-server -p 8080"
```
 

### Open browser on port

```json
http://localhost:8080/
```




### App [Updeate notification](https://angular.io/api/service-worker/SwUpdate)

```js
import { SwUpdate } from '@angular/service-worker';

@Injectable()
export class PromptUpdateService {

  constructor(updates: SwUpdate) {
    updates.available.subscribe(event => {
      if (promptUser(event)) {
        updates.activateUpdate().then(() => document.location.reload());
      }
    });
  }
}
```






















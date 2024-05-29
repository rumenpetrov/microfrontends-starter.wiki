### (Why) Reasons and motivations behind the strategy
* Provide more flexibility when embedding applications inside another application - iframes replacement
* iframe content is limited to only the boundaries of the iframe element, which is bad in case we want to trigger dialog windows
* iframes are treated as a separate document which is not part of the current page
* iframes don't have direct access to the host router/URLs
* Navigation is happening inside the iframe
* Limited communication between the embedded content and the host (send down properties or use the postMessage bus)
* Security and cors concerns (we have to be careful what domain each application is working on)

### (What) Goals and objectives the strategy is intended to achieve
* The whole application is sliced to different self-sustained pieces which are responsible for dedicated functionality. These blocks are microfrontends. They could be viewed as extension, integration, external module or plugin. (E.g. news, DAM, blog, a tool for tracking time, external login/register, rich editor...)
* There is one host/shell application which combines all the embedded applications (microfrontends)
* The host application could use importmaps or full URLs (absolute import path) to load the embedded applications or shared dependencies like react
* The host application could use meta framework like AstroJS (or not) to provide easy access to other frameworks, native browser features and inline scripts
* Every embedded app runs in the context of the host document, it's not a separate document like it is in an iframe
* Every embedded app is build/bundled to native ES module (single JS file)
* Every embedded app could run on its own, outside the host application
* Every embedded app could have its own
  * repository
  * build setup
  * CI/CD setup
  * hosting setup
* Any valid piece of JS code, which could be exported, could be shared, not only applications
  * E.g. component library, shared utility functions, API helpers, auth logic and so on...
* Host application supports loading different library versions for different embedded applications
* Every embedded app is encapsulated with a Shadow DOM in order not to have style conflicts
* Every embedded app has access to the host routing (they share the server and client-side routing)
* Every embedded app has access to the full viewport of the host
* Every embedded app could communicate with other parts of the application using
  * Native JS custom events
  * Nanostores
  * Signals
  * Observables / Subjects (rxjs)
  * Any other pub/sub event emitter system

### (Who) People who are benefiting from this
* Projects with multiple teams which have dedicated non-overlapping responsibilities
  * E.g. One team is building one embedded app, another is building other embedded app
* Teams which value having control over the build setup of their own embedded app
* Teams which value having control over the deployment of their own embedded app
* Teams which prefer to structure their backend using microservice architecture
* Projects which benefit from having some of their pages or parts of the pages be static (better performance and SEO) and other being dynamic
* Project which benefit from exposing specific functionality from their application as widget or web component (editor, map, player), not the whole application (iframe is better for this)

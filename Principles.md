I try to uphold the following principles in the design of the kittenlang.org website.

## Static

The site should be static by default. It should never *require* JavaScript to function for any basic task. JavaScript should only be employed to add enhancements such as analytics and interactive code snippets. No JavaScript application frameworks (Angular, React) or large libraries (jQuery) should ever need to be included, because the site is not an application. Forms should point to a `GET` or `POST` endpoint and links should be `<a>` tags; these may be *enhanced* with JavaScript (e.g., to avoid needless full-page reloads) but should never require it.

## Catfooded

The site should be built with a static site generator written in Kitten. Server-side executables, if necessary, should also be written in Kitten. This helps ensure that Kitten’s feature set remains (not un)suitable for web programming. Ideally, if the site ever employs any nontrivial JavaScript, it should be compiled from Kitten sources.

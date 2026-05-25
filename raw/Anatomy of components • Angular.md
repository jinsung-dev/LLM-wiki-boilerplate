---
title: "Anatomy of components • Angular"
source: "https://angular.dev/guide/components"
author:
  - "[[Angular Team]]"
published:
created: 2026-05-26
description: "The web development framework for building modern apps."
tags:
  - "clippings"
ingested: false
ingested_at: 
ingested_to: 
---
Every component must have:

- A TypeScript class with *behaviors* such as handling user input and fetching data from a server
- An HTML template that controls what renders into the DOM
- A [CSS selector](https://developer.mozilla.org/docs/Learn/CSS/Building_blocks/Selectors) that defines how the component is used in HTML

You provide Angular-specific information for a component by adding a [`@Component`](https://angular.dev/api/core/Component) [decorator](https://www.typescriptlang.org/docs/handbook/decorators.html) on top of the TypeScript class:

```
@Component({
  selector: 'profile-photo',
  template: \`<img src="profile-photo.jpg" alt="Your profile photo" />\`,
})
export class ProfilePhoto {}
```

For full details on writing Angular templates, including data binding, event handling, and control flow, see the [Templates guide](https://angular.dev/guide/templates).

The object passed to the [`@Component`](https://angular.dev/api/core/Component) decorator is called the component's **metadata**. This includes the `selector`, `template`, and other properties described throughout this guide.

Components can optionally include a list of CSS styles that apply to that component's DOM:

```
@Component({
  selector: 'profile-photo',
  template: \`<img src="profile-photo.jpg" alt="Your profile photo" />\`,
  styles: \`
    img {
      border-radius: 50%;
    }
  \`,
})
export class ProfilePhoto {}
```

By default, a component's styles only affect elements defined in that component's template. See [Styling Components](https://angular.dev/guide/components/styling) for details on Angular's approach to styling.

You can alternatively choose to write your template and styles in separate files:

```
@Component({
  selector: 'profile-photo',
  templateUrl: 'profile-photo.html',
  styleUrl: 'profile-photo.css',
})
export class ProfilePhoto {}
```

This can help separate the concerns of *presentation* from *behavior* in your project. You can choose one approach for your entire project, or you can decide which to use for each component.

Both `templateUrl` and `styleUrl` are relative to the directory in which the component resides.

## Using components

### Imports in the @Component decorator

To use a component, [directive](https://angular.dev/guide/directives), or [pipe](https://angular.dev/guide/templates/pipes), you must add it to the `imports` array in the [`@Component`](https://angular.dev/api/core/Component) decorator:

```
import {ProfilePhoto} from './profile-photo';

@Component({
  // Import the \`ProfilePhoto\` component in
  // order to use it in this component's template.
  imports: [ProfilePhoto],
  /* ... */
})
export class UserProfile {}
```

By default, Angular components are *standalone*, meaning that you can directly add them to the `imports` array of other components. Components created with an earlier version of Angular may instead specify `standalone: false` in their [`@Component`](https://angular.dev/api/core/Component) decorator. For these components, you instead import the [`NgModule`](https://angular.dev/api/core/NgModule) in which the component is defined. See the full [`NgModule`](https://angular.dev/api/core/NgModule) guide for details.

### Showing components in a template

Every component defines a [CSS selector](https://developer.mozilla.org/docs/Learn/CSS/Building_blocks/Selectors):

```
@Component({
  selector: 'profile-photo',
  ...
})
export class ProfilePhoto { }
```

See [Component Selectors](https://angular.dev/guide/components/selectors) for details about which types of selectors Angular supports and guidance on choosing a selector.

You show a component by creating a matching HTML element in the template of *other* components:

```
@Component({
  selector: 'profile-photo',
})
export class ProfilePhoto {}

@Component({
  imports: [ProfilePhoto],
  template: \`<profile-photo />\`,
})
export class UserProfile {}
```

Angular creates an instance of the component for every matching HTML element it encounters. The DOM element that matches a component's selector is referred to as that component's **host element**. The contents of a component's template are rendered inside its host element.

The DOM rendered by a component, corresponding to that component's template, is called that component's **view**.

In composing components in this way, **you can think of your Angular application as a tree of components**.

<svg id="mermaid-generated-diagram" width="100%" xmlns="http://www.w3.org/2000/svg" style="max-width: 435.30859375px;" viewBox="0 0 435.30859375 278" role="graphics-document document" aria-roledescription="flowchart-v2"><g><marker id="mermaid-generated-diagram_flowchart-v2-pointEnd" viewBox="0 0 10 10" refX="5" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto"><path d="M 0 0 L 10 5 L 0 10 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker id="mermaid-generated-diagram_flowchart-v2-pointStart" viewBox="0 0 10 10" refX="4.5" refY="5" markerUnits="userSpaceOnUse" markerWidth="8" markerHeight="8" orient="auto"><path d="M 0 5 L 10 10 L 10 0 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker id="mermaid-generated-diagram_flowchart-v2-circleEnd" viewBox="0 0 10 10" refX="11" refY="5" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><circle cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker id="mermaid-generated-diagram_flowchart-v2-circleStart" viewBox="0 0 10 10" refX="-1" refY="5" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><circle cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker id="mermaid-generated-diagram_flowchart-v2-crossEnd" viewBox="0 0 11 11" refX="12" refY="5.2" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><path d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker id="mermaid-generated-diagram_flowchart-v2-crossStart" viewBox="0 0 11 11" refX="-1" refY="5.2" markerUnits="userSpaceOnUse" markerWidth="11" markerHeight="11" orient="auto"><path d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><g><g></g><g><path d="M204.661,62L196.869,66.167C189.078,70.333,173.494,78.667,165.702,86.333C157.91,94,157.91,101,157.91,104.5L157.91,108" id="L_A_B_0" style=";" data-edge="true" data-et="edge" data-id="L_A_B_0" data-points="W3sieCI6MjA0LjY2MTIwNzkzMjY5MjMyLCJ5Ijo2Mn0seyJ4IjoxNTcuOTEwMTU2MjUsInkiOjg3fSx7IngiOjE1Ny45MTAxNTYyNSwieSI6MTEyfV0=" marker-end="url(#mermaid-generated-diagram_flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M305.643,62L313.435,66.167C321.227,70.333,336.811,78.667,344.603,86.333C352.395,94,352.395,101,352.395,104.5L352.395,108" id="L_A_C_0" style=";" data-edge="true" data-et="edge" data-id="L_A_C_0" data-points="W3sieCI6MzA1LjY0MzQ3OTU2NzMwNzcsInkiOjYyfSx7IngiOjM1Mi4zOTQ1MzEyNSwieSI6ODd9LHsieCI6MzUyLjM5NDUzMTI1LCJ5IjoxMTJ9XQ==" marker-end="url(#mermaid-generated-diagram_flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M113.193,166L106.293,170.167C99.392,174.333,85.591,182.667,78.69,190.333C71.789,198,71.789,205,71.789,208.5L71.789,212" id="L_B_D_0" style=";" data-edge="true" data-et="edge" data-id="L_B_D_0" data-points="W3sieCI6MTEzLjE5MzQzNDQ5NTE5MjMsInkiOjE2Nn0seyJ4Ijo3MS43ODkwNjI1LCJ5IjoxOTF9LHsieCI6NzEuNzg5MDYyNSwieSI6MjE2fV0=" marker-end="url(#mermaid-generated-diagram_flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path><path d="M202.627,166L209.528,170.167C216.428,174.333,230.23,182.667,237.131,190.333C244.031,198,244.031,205,244.031,208.5L244.031,212" id="L_B_E_0" style=";" data-edge="true" data-et="edge" data-id="L_B_E_0" data-points="W3sieCI6MjAyLjYyNjg3ODAwNDgwNzY4LCJ5IjoxNjZ9LHsieCI6MjQ0LjAzMTI1LCJ5IjoxOTF9LHsieCI6MjQ0LjAzMTI1LCJ5IjoyMTZ9XQ==" marker-end="url(#mermaid-generated-diagram_flowchart-v2-pointEnd)" fill="none" stroke="currentColor"></path></g><g><g><g data-id="L_A_B_0" transform="translate(0, 0)"></g></g><g><g data-id="L_A_C_0" transform="translate(0, 0)"></g></g><g><g data-id="L_B_D_0" transform="translate(0, 0)"></g></g><g><g data-id="L_B_E_0" transform="translate(0, 0)"></g></g></g><g><g id="flowchart-A-0" transform="translate(255.15234375, 35)"><rect style="" x="-87.8125" y="-27" width="175.625" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-57.8125, -12)"><rect></rect><foreignObject width="115.625" height="24"><p>AccountSettings</p></foreignObject></g></g><g id="flowchart-B-1" transform="translate(157.91015625, 139)"><rect style="" x="-69.5703125" y="-27" width="139.140625" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-39.5703125, -12)"><rect></rect><foreignObject width="79.140625" height="24"><p>UserProfile</p></foreignObject></g></g><g id="flowchart-C-3" transform="translate(352.39453125, 139)"><rect style="" x="-74.9140625" y="-27" width="149.828125" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-44.9140625, -12)"><rect></rect><foreignObject width="89.828125" height="24"><p>PaymentInfo</p></foreignObject></g></g><g id="flowchart-D-5" transform="translate(71.7890625, 243)"><rect style="" x="-63.7890625" y="-27" width="127.578125" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-33.7890625, -12)"><rect></rect><foreignObject width="67.578125" height="24"><p>ProfilePic</p></foreignObject></g></g><g id="flowchart-E-7" transform="translate(244.03125, 243)"><rect style="" x="-58.453125" y="-27" width="116.90625" height="54" fill="none" stroke="currentColor"></rect><g style="" transform="translate(-28.453125, -12)"><rect></rect><foreignObject width="56.90625" height="24"><p>UserBio</p></foreignObject></g></g></g></g></g></svg>

This tree structure is important to understanding several other Angular concepts, including [dependency injection](https://angular.dev/guide/di) and [child queries](https://angular.dev/guide/components/queries).
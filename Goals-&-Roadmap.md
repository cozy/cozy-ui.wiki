# Cozy-UI Roadmap

CSS UI aims to become a full-frontend framework to help developers to create easily Cozy apps without pain by assembling ready-to-use frontend components.

It is developed to be as flexible as possible. We use *Stylus* as a preprocessor and made `$placeholders` instead of classes so you can import them smartly. That way you can:
- If you're using ReactJS for you app, just import our included ready-to-use components
- If you're using any other JS framework: 
  - import those placeholders with [CSS-modules](https://github.com/css-modules/css-modules)
  - create your own CSS classes and importing those placeholders within
- build your own vanilla CSS library with every classes exported and load this CSS file in you document's `<head>`

## React components

There is several React components available, from the the simpliest ones like `<Button />` to the more complex ones like `<Modal />`.
Just like [Brad Frost's Atomic Design](http://bradfrost.com/blog/post/atomic-web-design/), those simple components are assembled to make the biggest functionnal part possible and make it easier for you to use.

Those available components are listed on a dedicated [styleguidist](https://cozy.github.io/cozy-ui/react/).

The goal here is to import strictly what you need to build your app while setting you free from UX development.

As time goes, the library shall grow.

## The road so far…

For the near future, the first goal is to stabilise the library, document it and make it grow with more and more components with style always apart from JS components

- [ ] Document everything carefully to ease the use of the library from external developers
- [ ] Fix the bugs, extend and enhance already existing components
- [ ] Add more components to the library
  - [ ] `<Layout />` component
  - [ ] `<OnBoarding />` component
  - [ ] `<Tile />` component
  - [ ] `<Hero />` component
  - [ ] `<Form />` component
  - [ ] `<Field />` component
  - [ ] `<Label />` component
  - [ ] `<Input />` component
  - [ ] SVG icons everywhere

## Alternatively…
If you can't or won't use React, as there is no CSS classes at all, you can just create you own classes and `@import` the components you need, with or without [CSS-modules](https://github.com/css-modules/css-modules).

``` stylus
.my-button-class {
   @extend $button
}
```
📌 Only what you `@extend` will be added to the output CSS, what you don't use and don't need will stay in the library.

If you prefer vanilla CSS over Stylus, a stylesheet is also available and ready to load :
```
<link media="all" rel="stylesheet" href="styles/cozy-ui.min.css" />
```
You can then apply the classes you need.
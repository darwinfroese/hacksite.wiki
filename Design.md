# Design Guidelines

Below are guidelines for the Design of Aigera.

## Typography

#### Fonts

Aigera uses the [Lato](https://fonts.google.com/specimen/Lato) font family with `sans-serif` fonts as fallback.

#### Font Sizes

Aigera uses the scale defined on [typecast](http://typecast.com/blog/a-more-modern-scale-for-web-typography) which is as follows:

| Element Type | Font Size |
|--------------|-----------|
| H1 | 48px |
| H2 | 36px |
| H3 | 28px |
| H4 | 18px |
| everything else | 16px |

## Colors

* The primary color for Aigera (Dark blue) is: `#116B7D`
* The secondary color for Aigera (Light blue) is: `#ABCBD6`

## Layout

* `View` components are the main container to a page and routed to by the `Vue-Router`
* `Element` components are individual elements that can be shared between `views` and will be as minimal as possible so they are as reusable as possible
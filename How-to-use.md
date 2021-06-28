### Basic

Add `gatsby-remark-image-attributes` as plugin to [gatsby-transformer-remark](https://github.com/gatsbyjs/gatsby/tree/master/packages/gatsby-transformer-remark) in _gatsby-config.js_

```js
plugins: [
  {
    resolve: `gatsby-transformer-remark`,
    options: {
      plugins: [
        {
          resolve: `gatsby-remark-image-attributes`,
          options: {
            // ?Boolean=false
            //   If true, all attributes that
            //   aren't styleAttributes, will be
            //   added as data-* attributes to the
            //   image.
            dataAttributes: false
          }
        }
      ]
    }
  }
],
```

```md
                                                 ┌─────────── styleAttributes ───────────┐          reserved for image title
                                                 │ ▼           ▼           ▼             │                ▼
![satisfied](https://foomoji.com/satisfied.png '#width=32px;height=32px;position=absolute;lightbox=true;title=Image Title')
                                                ▲                                             ▲
                                            Leading #                                   dataAttribute
```

yields

```html
<img
  src="https://foomoji.com/satisfied.png"
  alt="satisfied"
  title="Image Title"
  style="width: 32px; height:32px; position: absolute;"
  data-lightbox="true"
  class="gatsby-img-attributes"
/>
```

### gatsby-remark-images

This setup is [used by the demo](https://github.com/rbeer/gatsby-remark-image-attributes-demo/blob/0788176a5dc61b565cff33c4af93f14652e7f1a1/gatsby-config.js#L32-L35).

_gatsby-config.js_

```js
plugins: [
  {
    resolve: `gatsby-transformer-remark`,
    options: {
      plugins: [
        {
          resolve: 'gatsby-remark-images',
          options: {
            backgroundColor: 'none',
            disableBgImage: true
          }
        },
        {
          resolve: `gatsby-remark-image-attributes`,
          options: {
            dataAttributes: true
          }
        }
      ]
    }
  }
]
```

and

```md
![party](./images/emojis/party.png '#box-shadow=2px 2px 6px 0px;float=right;foo=bar;title=\o/')
```

generate

```html
<span
  style="display:block; box-shadow: 2px 2px 6px 0px; float: right;"
  class="gatsby-img-attributes"
>
  <span class="gatsby-resp-image-wrapper" ...>
    <span class="gatsby-resp-image-background-image" ...></span>
    <img
      class="gatsby-resp-image-image"
      alt="party"
      title="\o/"
      src="/static/4d415e7127c0f88799cd9f357aabc732/b7060/party.png"
      data-foo="bar"
      ...
  /></span>
</span>
```

`styleAttributes` and `class="gatsby-img-attributes"` have been applied to the wrapping `<span>` rather than the `<img>`, here. `dataAttributes`, on the other hand, are _always_ applied to the `<img>`.

See [demo#positioning](https://remark-image-attributes.netlify.app/#positioning) and this [issue comment](https://github.com/rbeer/gatsby-remark-image-attributes/issues/5#issuecomment-690301135) for why that is.

#### `showCaptions` option

When using gatsby-remark-images' option `showCaptions`, the plugin produces `<figure>` markup. This requires us to wrap in a `div` instead of a `span`.

Using `showCaptions` will also break the inline functionality, but solving that is out of scope of this plugin as that is an issue (actually adhering to HTML spec) with remark itself.

This is what we would need to make inline `<figure>`s work
```html
<p>
  Simple text node
  <figure>...</figure>
</p>
```

while this is correct according to HTML spec and what remark produces
```html
<p> <!-- accepts only 'Phrasing Content', like <img>, <b>, <abbr>... -->
  Simple text node
  <span>e.g. image-attributes wrapper</span> <!-- also of type 'Phrasing', that's why it ends up separate and in the <p> -->
</p>
<figure>...</figure> <!-- figures are type Flow Content -->
```

[Phrasing Content](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Content_categories#phrasing_content) vs. [Flow Content](https://developer.mozilla.org/en-US/docs/Web/Guide/HTML/Content_categories#flow_content)

### gatsby-plugin-mdx

Add `gatsby-remark-image-attributes` to [`options.gatsbyRemarkPlugins`](https://www.gatsbyjs.com/plugins/gatsby-plugin-mdx/#gatsby-remark-plugins) of `gatsby-plugin-mdx`.

_gatsby-config.js_
```js
plugins: [
  {
    resolve: "gatsby-plugin-mdx",
    options: {
      extensions: [".mdx", ".md"],
      gatsbyRemarkPlugins: [
        {
          resolve: "gatsby-remark-copy-linked-files",
          options: {
            ignoreFileExtensions: ["png", "jpg", "jpeg"]
          }
        },
        {
          resolve: "gatsby-remark-images",
          options: {
            backgroundColor: "none",
            disableBgImage: true,
            linkImagesToOriginal: false
          }
        },
        {
          resolve: "gatsby-remark-image-attributes",
          options: {
            // dataAttributes: false
          }
        }
      ]
    }
  }
],
```

### Other plugins

This plugin can generally handle already processed images (type: 'html'), as long as the node object contains a `url` field and the `value` an `<img>` or `<figure>` tag.

Keep in mind that order of plugin declaration matters. Results of other plugins - like `gatsby-remark-images` - can only be wrapped, if this plugin is declared _after_ those other plugins.

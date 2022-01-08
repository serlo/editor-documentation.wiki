# The basic idea behind the plugin system

Let's take the following [article about the difference quotient](https://de.serlo.org/community/234893/differenzenquotient-nur-hauptinhalt) as an example:

![main-content](https://raw.githubusercontent.com/serlo/editor-documentation/main/images/src/main-content-screenshot.png)

The content can be separated in a list of logical subelements like "text", "equation" or "GeoGebra applet" in the above example. More elements like "multiple choice exercise", "video" or "definition" are imaginable. We call these logical elements of a content "plugins". Each plugin is described in JSON in the form:

```js
{
  "plugin": "..." // name of the plugin
  "state":  ...   // necessary information to describe the plugin
}
```

Each plugin defines the form of its state. For example for rendering a GeoGebra applet we only need its ID and thus only a `string`. In the above example we have the [GeoGebra applet with ID `nnrmthf4`](https://www.geogebra.org/material/iframe/id/nnrmthf4) and thus we describe the applet integration with the JSON:

```json
{
  "plugin": "geogebra",
  "state": "nnrmthf4"
}
```

In this form we can describe the whole content. We get a list of plugins which we unite in a s called `rows` plugin. The `rows` plugin describes semantically an arbitrary list of plugins from a list of possible plugin types. In the above example we end with the following JSON:

![content with plugin system](https://raw.githubusercontent.com/serlo/editor-documentation/main/images/output/main-content.png) 


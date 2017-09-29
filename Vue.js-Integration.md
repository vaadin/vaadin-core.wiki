[Vue.js](https://vuejs.org/) is a library for building interactive web interfaces with JavaScript.

Vue’s components can be [loosely compared](https://vuejs.org/v2/guide/comparison.html#Polymer) to Vaadin Elements and both provide a very similar development style.


## Installing

Before installing Vaadin Elements, you first have to install and initialize your application with Bower. Vaadin Elements uses link:http://bower.io/[Bower] for package management.


```
$ npm install bower -g
$ bower init
```

By default, Bower installs dependencies to the `bower_components` directory. But if you are using Webpack or Vue CLI, it expects static files to be in the `static` directory. Thus, create the `.bowerrc` file in the root directory, with the following content:

```javascript
// .bowerrc
{
  "directory" : "static/bower_components"
}
```

Now, you can install all the Vaadin elements that you need in your application. For instance, to install [vaadin-date-picker](https://vaadin.com/elements/vaadin-date-picker) element, run the following:

```
$ bower install --save vaadin/vaadin-date-picker
```

## Using Vaadin elements in a Vue component

Now you can import and use Vaadin Elements in your Vue Component.

```html
<!-- src/components/DateSelect.vue -->
<template>
  <div class="date-select">
    <link rel="import" href="static/bower_components/vaadin-date-picker/vaadin-date-picker.html">
    <vaadin-date-picker
        :label="label"
        :value="date"
        v-on:value-changed="onDateChange">
    </vaadin-date-picker>
  </div>
</template>

<script>
export default {
  data () {
    return {
      label: 'Select a date',
      date: '2016-12-31'
    }
  },
  methods: {
    onDateChange: function (e) {
      console.log('date changed: ' + e.detail.value)
    }
  }
}
</script>
```

> ### NOTE
> Importing elements directly in the component causes them to be loaded lazily, and they are imported only when they are actually used. Otherwise, you might import the element in your `index.html`.

### Browser support

For better browser support, you need to add the Web Components polyfill loader to the `<head>` section of your `index.html`. This will allow the use of Vaadin Elements in all evergreen browsers.

```html
<script src="static/bower_components/webcomponentsjs/webcomponents-loader.min.js"></script>
```
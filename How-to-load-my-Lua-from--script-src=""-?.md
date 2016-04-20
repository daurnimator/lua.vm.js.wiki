``<script type="text/lua" src="/static/lua/app.lua"></script>`` cannot be supported, as browsers always interpret the content as Javascript. Instead, in lua.vm.js, require has a HTTP searcher. Insert into the page:

```html
<script type="text/lua">
  require ".static.lua.app".start()
</script>
```

(assuming your "app.lua" exports a ``start`` function).

To load your script from an absolute URL, start your module name with ``http://`` or ``https://``:

```html
<script type="text/lua">
  require "http://example.com/static.lua.app".start()
</script>
```

[Credit](https://github.com/kripken/lua.vm.js/issues/40#issuecomment-164356286).
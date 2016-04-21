Sadly `<script type="text/lua" src="/static/lua/app.lua"></script>` cannot be supported, as browsers always interpret the content as Javascript.

Instead, use lua.vm.js' built in HTTP searcher for `require`. As in normal lua, `.` will be converted into `/`, and `.lua` will be appended. So to run the code at relative HTTP url `/static/mycode.lua`, insert into the page:

```html
<script type="text/lua">
  require ".static.mycode"
</script>
```

You can also use an absolute URL:

```html
<script type="text/lua">
  require "http://example.com/static/mycode"
</script>
```

[Credit](https://github.com/kripken/lua.vm.js/issues/40#issuecomment-164356286).